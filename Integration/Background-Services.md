# Background Services

The packages do not start any background work on their own: nothing initializes the printer, polls its status or closes the fiscal day automatically. If you want any of that, run it from your application – typically with a .NET `BackgroundService`.

This page shows:

1. initializing the printer at startup,
2. refreshing the status periodically,
3. app-level reactions such as an automatic Z report or handling `SalesOver24Hours`,
4. correct scoping and cancellation.

All classes on this page are **application code**.

## Service lifetimes

| Registration | Lifetime | Consequence for background services |
|---|---|---|
| `IFiscalPrinterService` | Transient | Do not inject it into a singleton `BackgroundService` constructor and keep it forever. Resolve it from `IServiceProvider` (ideally inside a scope) when you need it. |
| `IPrinterContext` | Singleton | Safe to inject directly; it holds the shared state (`State`, `Status`, `Initialized`, output type). |

Creating a scope per unit of work also keeps you safe if any of *your* dependencies used by the printer pipeline are scoped (for example an initialization plugin that depends on `IOptionsSnapshot<T>`).

## Initialization + periodic status refresh

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Interfaces;

public sealed class PrinterStatusWorker(
    IServiceScopeFactory scopeFactory,
    IPrinterContext printerContext,
    ILogger<PrinterStatusWorker> logger) : BackgroundService
{
    private static readonly TimeSpan Interval = TimeSpan.FromSeconds(30); // app choice

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // 1. Initialize once.
        await using (var scope = scopeFactory.CreateAsyncScope())
        {
            var printer = scope.ServiceProvider.GetRequiredService<IFiscalPrinterService>();
            try
            {
                await printer.InitializeAsync(stoppingToken);
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                return;
            }
            catch (Exception ex)
            {
                // eFP rethrows unexpected exceptions after marking initialization as failed.
                logger.LogError(ex, "Printer initialization threw");
            }
        }

        if (!printerContext.Initialized)
            logger.LogWarning("Printer initialization failed, state: {State}", printerContext.State);

        // 2. Refresh the status periodically.
        using var timer = new PeriodicTimer(Interval);
        try
        {
            while (await timer.WaitForNextTickAsync(stoppingToken))
            {
                await using var scope = scopeFactory.CreateAsyncScope();
                var printer = scope.ServiceProvider.GetRequiredService<IFiscalPrinterService>();

                if (!printerContext.Initialized)
                {
                    // Retry; returns immediately if initialization already succeeded or is running.
                    try
                    {
                        await printer.InitializeAsync(stoppingToken);
                    }
                    catch (Exception ex) when (ex is not OperationCanceledException)
                    {
                        logger.LogError(ex, "Printer initialization threw");
                    }
                }

                var result = await printer.RefreshStatusAsync(stoppingToken);
                if (result.IsFailed)
                    logger.LogWarning("Status refresh failed: {Errors}", result.Errors);
            }
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
        {
            // normal shutdown
        }
    }
}
```

```csharp
builder.Services.AddHostedService<PrinterStatusWorker>();
```

What `RefreshStatusAsync` does:

- It reads the printer status and writes it into `IPrinterContext` via `SetStatus`. `State` becomes `Warning` if any problem flag is set (paper, cover, `SalesOver24Hours`, low battery, ...), otherwise `Usable`. A `PrinterStateChangedEvent` is published when the status value changed.
- If the status read fails, the context is put into the `Error` state and the result is failed.
- eFP only: if initialization has not completed yet, a successful refresh completes it.
- `RefreshStatusAsync(CancellationToken)` has **no default** for the token – always pass one.

Choose the interval yourself; there is no recommended value in the library. Keep in mind each refresh is an HTTP request to the printer endpoint (30-second client timeout), and that operations also update the status as a side effect (legacy AEE reads the status before most operations; eFP updates it after closing a document).

### Do not refresh in the middle of a document

The packages do not serialize calls. A status read sent while your app is in the middle of an open/print sequence on the same printer is an extra command on the same device. If your app has a lock around document printing (recommended, see [Best Practices](Best-Practices)), take the same lock for the refresh, or skip the tick while a document is in progress:

```csharp
// Application code: a singleton gate shared with the code that prints documents.
public sealed class PrinterGate
{
    public SemaphoreSlim Lock { get; } = new(1, 1);
}

// inside the loop
if (!await gate.Lock.WaitAsync(TimeSpan.Zero, stoppingToken))
    continue; // a document is being printed – skip this tick
try
{
    await printer.RefreshStatusAsync(stoppingToken);
}
finally
{
    gate.Lock.Release();
}
```

## App-level: reacting to `SalesOver24Hours`

Fiscal printers set `PrinterStatus.SalesOver24Hours` when the fiscal day has been open for more than 24 hours. The legacy AEE implementation then refuses to open receipts/invoices with `SalesOver24HoursError`. The day has to be closed with a Z report (`PrintCloseDayAsync`) and reopened.

The library does **not** do this automatically. Whether to close the day unattended is a business decision; the following is only an example of how an app *could* do it.

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Interfaces;

// Application code – example only.
public sealed class AutoDayCloseWorker(
    IServiceScopeFactory scopeFactory,
    IPrinterContext printerContext,
    PrinterGate gate,
    ILogger<AutoDayCloseWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(5));
        try
        {
            while (await timer.WaitForNextTickAsync(stoppingToken))
            {
                if (printerContext.Status is not { SalesOver24Hours: true, DayOpened: true })
                    continue;

                await gate.Lock.WaitAsync(stoppingToken);
                try
                {
                    await using var scope = scopeFactory.CreateAsyncScope();
                    var printer = scope.ServiceProvider.GetRequiredService<IFiscalPrinterService>();

                    var z = await printer.PrintCloseDayAsync(stoppingToken);   // Z report
                    if (z.IsFailed)
                    {
                        logger.LogError("Automatic Z report failed: {Errors}", z.Errors);
                        continue;
                    }

                    logger.LogInformation("Fiscal day closed automatically (open > 24 h)");
                    await printer.RefreshStatusAsync(stoppingToken);
                }
                finally
                {
                    gate.Lock.Release();
                }
            }
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
        {
        }
    }
}
```

Notes:

- `PrinterContext.Status` is only as fresh as the last status read – combine this with the periodic refresh above.
- Reopening the day needs opening cash amounts (tenders) and is usually done by the operator: on eFP a pay-in (`PayInReceiptAsync`) opens a closed day; `ReOpenDayAsync(tenders)` behaves differently per implementation (legacy AEE closes the open day and opens a new one, eFP only sends the open-day command). See [Cash Operations](Cash-Operations) and [Reporting and Compliance](Reporting-and-Compliance).
- Do not trigger the Z report from inside the event publisher callback; events are delivered synchronously and may be raised while the context holds a lock. Let a background loop or a queue pick it up (see [Event-Driven Architecture](Event-Driven-Architecture)).

## App-level: scheduled Z report

A scheduled end-of-day close follows the same pattern – the library only provides `PrintCloseDayAsync`:

```csharp
// Application code – example only: close the day at a configured local time.
var closeAt = new TimeOnly(23, 30);
while (!stoppingToken.IsCancellationRequested)
{
    var now = DateTime.Now;
    var next = now.Date + closeAt.ToTimeSpan();
    if (next <= now) next = next.AddDays(1);

    await Task.Delay(next - now, stoppingToken);

    if (printerContext.Status?.DayOpened != true)
        continue;

    await using var scope = scopeFactory.CreateAsyncScope();
    var printer = scope.ServiceProvider.GetRequiredService<IFiscalPrinterService>();
    var result = await printer.PrintCloseDayAsync(stoppingToken);
    if (result.IsFailed)
        logger.LogError("Scheduled Z report failed: {Errors}", result.Errors);
}
```

Make sure no document is open at that moment (use the same gate as for printing).

## Cancellation

- Every service method takes a `CancellationToken` (all but `RefreshStatusAsync` default it). Pass `stoppingToken` so shutdown is not delayed by a printer that does not answer.
- Cancelling an operation stops waiting for the HTTP response; it does not undo a command the printer already executed. If you cancel between opening and closing a document, an open document may remain on the printer. The next open call deals with it (both implementations cancel a leftover open receipt before opening a new one; see [Sales Receipts](Sales-Receipts)).
- `InitializeAsync`: if it is cancelled, initialization is marked failed and `OperationCanceledException` is rethrown; a later call can retry.
- Catch exceptions inside your loop: by default an unhandled exception in a `BackgroundService` stops the whole host (`BackgroundServiceExceptionBehavior.StopHost`).
- `IPrinterContext.UntilInitialized(token)` completes when initialization succeeds **or** fails; check `Initialized` afterwards.

## Waiting for initialization elsewhere

Other services that must not print before the printer is ready:

```csharp
await printerContext.UntilInitialized(stoppingToken);
if (!printerContext.Initialized)
{
    // initialization failed – report and retry later
}
```

## See also

- [Status Monitoring](Status-Monitoring)
- [Reporting and Compliance](Reporting-and-Compliance)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Error Handling](Error-Handling)
