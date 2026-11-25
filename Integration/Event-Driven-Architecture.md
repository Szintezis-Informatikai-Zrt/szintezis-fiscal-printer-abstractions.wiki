# Event-Driven Architecture

The printer context (`IPrinterContext`) publishes a small number of events when printer state changes. This page describes exactly which events exist, how they are delivered, and how to bridge them into your application's own messaging (event aggregator, `Channel<T>`, MediatR-style notifications).

The library has **no event bus, aggregator, handler interface or subscription API** of its own. There is just one callback per registration.

## The events

All three are `sealed record`s in namespace `CronisNext.FiscalPrinter.Events`. There are no other events.

| Event | Published by | When |
|---|---|---|
| `PrinterStateChangedEvent(PrinterStatusType State, PrinterStatus Status)` | `TryBeginInitialization`, `CompleteInitialization`, `FailInitialization`, `SetErrorState`, `SetStatus` | Initialization starts (`Initializing`), succeeds, fails / error state is set (`Error`), or `SetStatus` receives a status whose value differs from the current one (`Usable` / `Warning`) |
| `PrinterWarningEvent(string Message)` | `PushWarning` | Whenever anyone calls `IPrinterContext.PushWarning` – e.g. an [initialization plugin](Initialization-Plugins) or your own code |
| `DocumentOutputTypeChangedEvent(DocumentOutputType OutputType)` | `SetOutputType`, `SwapOutputType` | The output type actually changes (setting the same value again publishes nothing) |

`PrinterStatusType` (`Usable`, `Error`, `Warning`, `Initializing`) lives in namespace `CronisNext.Enums`; `PrinterStatus` in `CronisNext.FiscalPrinter.Models`.

Things worth knowing:

- `SetStatus` publishes only when the `PrinterStatus` **value** changed (`PrinterStatus` implements `IEquatable<PrinterStatus>`). `State` is recalculated on every call, so in rare cases `State` can change without an event. Treat the event as a "something changed" signal and read current values from `IPrinterContext`.
- Status is updated only when something reads it: `RefreshStatusAsync`, `InitializeAsync` (eFP), and as a side effect of operations (legacy AEE reads the status before most operations; eFP after closing a document). Nothing polls by itself – see [Background Services](Background-Services).
- `CanReprint` / `EnableReprint` raise no event.

## Delivery: the `eventPublisherConfiguration` callback

Both registration methods take a factory that returns an `Action<object>`:

```csharp
// Szintezis.FisCat.Aee.Extensions
services.AddFisCatPrinter(eventPublisherConfiguration: sp => evt => { /* ... */ });

// Szintezis.FisCat.Aee.Efp
services.AddEfpPrinter(eventPublisherConfiguration: sp => evt => { /* ... */ });
```

- The factory is invoked **once**, when the singleton `IPrinterContext` is created, with the **root** `IServiceProvider`. Resolve only singletons there (resolving a scoped service from the root provider fails under scope validation or captures it forever).
- The returned `Action<object>` receives every event object; pattern-match on the type.
- It is called **synchronously** on the thread that changed the state (an HTTP continuation, a timer, a UI click handler, a plugin's driver callback, ...).
- Some events are published **while the context holds its internal lock** (output-type changes and initialization transitions).
- An exception thrown from the callback propagates to whoever triggered the change – for example into `SetOutputType` or into a printer operation that updated the status.

Rules that follow from this:

1. **Keep the handler fast** – copy the event into a queue or raise an in-memory .NET event, then return.
2. **Never block** – no `.Wait()`, `.Result`, synchronous UI dispatch, or synchronous I/O.
3. **Do not call back into the printer from the handler.** Starting a printer operation (e.g. a Z report) from inside the callback runs it on a thread that may hold the context lock. Queue the work instead.
4. **Catch exceptions** inside the handler.
5. **Marshal to the UI thread yourself** (`InvokeAsync(StateHasChanged)` in Blazor, `MainThread.BeginInvokeOnMainThread` in MAUI, `Dispatcher.BeginInvoke` in WPF).

## Minimal handler

```csharp
using CronisNext.FiscalPrinter.Events;

services.AddEfpPrinter(eventPublisherConfiguration: sp =>
{
    var logger = sp.GetRequiredService<ILoggerFactory>().CreateLogger("FiscalPrinter");
    return evt =>
    {
        switch (evt)
        {
            case PrinterStateChangedEvent e:
                logger.LogInformation("Printer state {State}, paper error {Paper}", e.State, e.Status.PaperError);
                break;
            case PrinterWarningEvent w:
                logger.LogWarning("Printer warning: {Message}", w.Message);
                break;
            case DocumentOutputTypeChangedEvent o:
                logger.LogInformation("Output type is now {OutputType}", o.OutputType);
                break;
        }
    };
});
```

## Bridging patterns (application code)

### In-memory notifier (UI subscribers)

The simplest bridge: a singleton that re-raises a .NET event. Components subscribe and unsubscribe. Shown in full in [Blazor Integration](Blazor-Integration) and [MAUI Integration](MAUI-Integration).

```csharp
public sealed class PrinterEventNotifier
{
    public event Action<object>? EventReceived;

    public void Publish(object evt)
    {
        try { EventReceived?.Invoke(evt); }
        catch { /* subscribers must not break printer operations */ }
    }
}

services.AddSingleton<PrinterEventNotifier>();
services.AddEfpPrinter(sp =>
{
    var notifier = sp.GetRequiredService<PrinterEventNotifier>();
    return notifier.Publish;
});
```

Subscribers still run synchronously in the publisher's call, so they must also be fast and only schedule UI work.

### `Channel<T>` (decoupled, asynchronous processing)

Use a channel when handlers do slow work (database writes, HTTP calls, starting other printer operations). `TryWrite` on an unbounded channel never blocks.

```csharp
using System.Threading.Channels;

public sealed class PrinterEventChannel
{
    private readonly Channel<object> _channel = Channel.CreateUnbounded<object>(
        new UnboundedChannelOptions { SingleReader = true });

    public void Publish(object evt) => _channel.Writer.TryWrite(evt);

    public IAsyncEnumerable<object> ReadAllAsync(CancellationToken ct) => _channel.Reader.ReadAllAsync(ct);
}

services.AddSingleton<PrinterEventChannel>();
services.AddEfpPrinter(sp => sp.GetRequiredService<PrinterEventChannel>().Publish);
services.AddHostedService<PrinterEventProcessor>();

public sealed class PrinterEventProcessor(PrinterEventChannel channel, IServiceScopeFactory scopes) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var evt in channel.ReadAllAsync(stoppingToken))
        {
            try
            {
                await using var scope = scopes.CreateAsyncScope();
                // Slow work is fine here, including calls to IFiscalPrinterService.
                if (evt is PrinterStateChangedEvent { Status.SalesOver24Hours: true })
                {
                    // e.g. notify an operator, schedule a day close, ...
                }
            }
            catch (Exception)
            {
                // log and keep processing
            }
        }
    }
}
```

### Event aggregator / MediatR-style notifications

If your app already has an aggregator or a mediator, forward into it from the callback. Do not `await` the publish inside the callback; fire-and-forget or (better) go through a channel as above so ordering is preserved.

```csharp
// IEventAggregator is your application's abstraction, not a library type.
services.AddEfpPrinter(sp =>
{
    var aggregator = sp.GetRequiredService<IEventAggregator>();
    return evt => aggregator.Publish(evt); // must be non-blocking
});
```

With a MediatR-style library, wrap the event in your own notification type and publish it from a channel reader (the `Publish` methods of such libraries are asynchronous and must not be blocked on inside the callback).

## Keyed registrations

When you register with a `serviceKey` (e.g. both implementations side by side), **each key gets its own `IPrinterContext` and its own callback** (the factory is called when that keyed context is created). The event objects do not say which printer they came from, so include the key yourself if you need to tell them apart:

```csharp
services.AddFisCatPrinter(sp => evt => sp.GetRequiredService<PrinterEventChannel>().Publish(("aee", evt)), serviceKey: "aee");
services.AddEfpPrinter   (sp => evt => sp.GetRequiredService<PrinterEventChannel>().Publish(("efp", evt)), serviceKey: "efp");
```

(Resolve the channel once outside the lambda in real code; shown inline for brevity.) Remember that with two registrations you must also resolve the service and context with the same key – see [Printer Implementations](Printer-Implementations).

## Sequence: a status change reaching the UI

```mermaid
sequenceDiagram
    participant App as App code
    participant Svc as IFiscalPrinterService
    participant Ctx as IPrinterContext
    participant Cb as Event callback
    participant UI as UI component
    App->>Svc: RefreshStatusAsync(ct)
    Svc->>Ctx: SetStatus(status)
    Ctx->>Cb: PrinterStateChangedEvent (synchronous)
    Cb->>UI: schedule re-render (InvokeAsync / MainThread)
    Cb-->>Ctx: return immediately
    Svc-->>App: Result
    UI->>Ctx: read State / Status while rendering
```

## See also

- [Status Monitoring](Status-Monitoring)
- [Core Architecture](Core-Architecture)
- [Blazor Integration](Blazor-Integration)
- [MAUI Integration](MAUI-Integration)
- [Background Services](Background-Services)
