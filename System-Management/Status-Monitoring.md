# Status Monitoring

Printer state lives in `IPrinterContext`, a singleton registered together with each implementation. The service (`IFiscalPrinterService`) updates it when it reads the printer status. The context publishes events whenever the state changes. This page covers the context state machine, the `PrinterStatus` flags, initialization, status refresh, diagnostics and the "display disconnected" blocking rule.

> Nothing polls the printer automatically. The context changes only when your code calls `RefreshStatusAsync`, `InitializeAsync`, or a printing operation that reads the status. If you need live status, poll it yourself (see [Polling the status](#polling-the-status)).

## IPrinterContext

Namespace `CronisNext.FiscalPrinter.Contexts`.

```csharp
public interface IPrinterContext
{
    // Output selection and reprint (see Electronic-Receipts-and-Reprint)
    DocumentOutputType OutputType { get; }
    bool SupportsElectronicReceipts { get; }
    bool OpenDrawerForCanceledDocuments { get; }
    bool CanReprint { get; }
    void SetOutputType(DocumentOutputType outputType);
    void SwapOutputType();
    void EnableReprint();

    // State
    bool Initialized { get; }
    PrinterStatusType State { get; }
    PrinterStatus? Status { get; }
    Task UntilInitialized(CancellationToken cancellationToken);

    // Used by implementations and initialization plugins
    bool TryBeginInitialization();
    void CompleteInitialization();
    void FailInitialization();
    void SetErrorState();
    void SetStatus(PrinterStatus? status);
    void PushWarning(string message);
}
```

Applications normally **read** `Initialized`, `State` and `Status`, await `UntilInitialized`, and handle the events. `TryBeginInitialization`, `CompleteInitialization`, `FailInitialization`, `SetErrorState` and `SetStatus` are called by the implementations, and `SetErrorState`/`PushWarning` also by [initialization plugins](Initialization-Plugins). Calling them from application code changes the state the whole application sees.

### PrinterStatusType

`PrinterStatusType` is in namespace **`CronisNext.Enums`**. It ships in the Abstractions assembly but does not use the `CronisNext.FiscalPrinter.*` namespace.

| Value | Meaning |
|---|---|
| `Initializing` | Initial value, and the value while initialization is in progress |
| `Usable` | Last status read showed no warning flag |
| `Warning` | Last status read showed at least one warning flag (see below) |
| `Error` | Initialization failed, or the last status read failed |

### State machine

```mermaid
stateDiagram-v2
    [*] --> Initializing
    Initializing --> Usable: CompleteInitialization
    Initializing --> Error: FailInitialization
    Initializing --> Warning: SetStatus (warning flag set)
    Usable --> Warning: SetStatus (warning flag set)
    Warning --> Usable: SetStatus (no warning flag)
    Usable --> Error: SetErrorState
    Warning --> Error: SetErrorState
    Error --> Usable: SetStatus (no warning flag)
    Error --> Warning: SetStatus (warning flag set)
    Error --> Initializing: TryBeginInitialization (retry)
```

The rules (identical in both implementations):

- `TryBeginInitialization()` returns `false` if initialization already succeeded or is in progress. Otherwise it sets `State = Initializing`, publishes `PrinterStateChangedEvent` and returns `true`.
- `CompleteInitialization()` marks initialization as succeeded and calls `SetStatus` with an all-`false` status, which makes the state `Usable`.
- `FailInitialization()` marks initialization as failed and calls `SetErrorState()`.
- `SetErrorState()` replaces `Status` with an all-`false` status, sets `State = Error` and always publishes `PrinterStateChangedEvent`. On eFP that status has `ErrorComm = true`; on the legacy Aee implementation every flag is `false`.
- `SetStatus(status)` sets `State` to `Warning` if any of the following is true, otherwise to `Usable`:
  - `VfdDisplayDisconnected && !SelfServiceMode`
  - `PrinterCover`, `PaperError`, `SalesOver24Hours`, `LowBattery`, `PrintingMechanismFailure`, `UserSuspend`, `ErrorComm`

  `PrinterStateChangedEvent` is published **only when the status value changed**. `PrinterStatus` implements `IEquatable<PrinterStatus>` and compares all ten flags. On the legacy implementation the error status is all `false`. If the next status read after an error is also all `false`, `State` silently returns to `Usable` and no event is published. Read `State` again after a refresh rather than relying only on events.
- `Initialized` is `true` only when initialization succeeded **and** `Status` is not `null`.
- `UntilInitialized(ct)` completes when the **first** initialization attempt finishes, whether it succeeded **or failed**. Always check `Initialized` after awaiting it. A later successful retry does not complete it again, because it has already completed.

## PrinterStatus

Namespace `CronisNext.FiscalPrinter.Models`. All flags except `ErrorComm` are `required`.

| Property | Meaning | Makes `State` = `Warning` |
|---|---|---|
| `VfdDisplayDisconnected` | Customer display (VFD) not connected | yes, unless `SelfServiceMode` |
| `PrinterCover` | Printer cover open | yes |
| `PaperError` | No paper, paper fetched or paper jammed | yes |
| `SalesOver24Hours` | Fiscal day open for more than 24 hours. Close the day (Z report) | yes |
| `PrintingMechanismFailure` | Print mechanism failure | yes |
| `LowBattery` | Low battery | yes |
| `UserSuspend` | Suspended by the user | yes |
| `DayOpened` | Fiscal day is open | no (information only) |
| `SelfServiceMode` | Printer is in self-service mode (no customer display needed) | no (it cancels the display warning) |
| `ErrorComm` | Communication or command error reported by the printer | yes |

`ErrorComm` is set only by the eFP implementation: when the status is invalid, when the printer reports a command or data error, or in `SetErrorState`. The legacy Aee implementation never sets it.

## Initialization

```csharp
Task InitializeAsync(CancellationToken cancellationToken = default);   // IFiscalPrinterService
```

`InitializeAsync` never returns a `Result`. Read the outcome from the context:

```csharp
await printer.InitializeAsync(ct);
await context.UntilInitialized(ct);

if (!context.Initialized)
{
    // State == Error. Retry later: InitializeAsync may be called again after a failure.
}
```

| | Legacy `Szintezis.FisCat.Aee` | `Szintezis.FisCat.Aee.eFP` |
|---|---|---|
| What it does | Runs the registered [initialization plugins](Initialization-Plugins) in `Order`. It does **not** contact the printer. | Sends one status read to the printer |
| Success | All plugins return `true` (or none are registered). Then `CompleteInitialization`, and the status is all `false` until the first real status read | `CompleteInitialization`, then `SetStatus` with the status the printer returned |
| Failure | A plugin returns `false` or throws → `FailInitialization` | Status read fails → `FailInitialization` |
| Cancellation | `FailInitialization`, then `OperationCanceledException` is rethrown | Same |
| Already initialized / in progress | Returns immediately | Returns immediately |

On the legacy implementation, call `RefreshStatusAsync` after `InitializeAsync` to get the real hardware status.

## RefreshStatusAsync

```csharp
ValueTask<Result> RefreshStatusAsync(CancellationToken cancellationToken);   // no default value
```

It reads the printer status and calls `SetStatus`. If the read fails, it calls `SetErrorState` and returns a failed result.

- **eFP:** if the context is not yet `Initialized`, a successful refresh also calls `CompleteInitialization`. A refresh can therefore recover from a failed initialization.
- **Aee:** a refresh updates `State`/`Status` but never completes initialization. Only `InitializeAsync` does that.

Status is also refreshed during normal operations. The legacy implementation reads the status before most operations. The eFP implementation updates the context from the status returned when a receipt, invoice, return, storno or empties ticket is closed (also exposed as `PrintResponse.PrinterStatus`).

### Polling the status

Polling is application code. The example below uses a hosted service (`Microsoft.Extensions.Hosting`). Choose the interval yourself. Each call is an HTTP request to the printer service.

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Interfaces;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

public sealed class PrinterStatusPoller(
    IFiscalPrinterService printer,
    IPrinterContext context,
    ILogger<PrinterStatusPoller> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await printer.InitializeAsync(stoppingToken);

        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(10)); // example interval
        do
        {
            var result = await printer.RefreshStatusAsync(stoppingToken);
            if (result.IsFailed)
                logger.LogWarning("Status refresh failed: {Errors}", result.Errors);
            else
                logger.LogDebug("Printer state {State}, day opened: {DayOpened}",
                    context.State, context.Status?.DayOpened);
        }
        while (await timer.WaitForNextTickAsync(stoppingToken));
    }
}
```

Register it with `services.AddHostedService<PrinterStatusPoller>()`. `IFiscalPrinterService` is transient, but the poller is a singleton, so it keeps one service instance for its whole lifetime. That is fine because all service instances share the same `IPrinterContext`. Avoid polling while a long operation (for example a receipt) is running on the same printer if your printer service cannot handle requests in parallel. Many applications pause the poller around printing. See [Background Services](Background-Services).

## Events

Events reach the application through the `Action<object>` returned by the `eventPublisherConfiguration` delegate you pass at registration (see [Installation and Setup](Installation-and-Setup)). Namespace `CronisNext.FiscalPrinter.Events`:

```csharp
public sealed record PrinterStateChangedEvent(PrinterStatusType State, PrinterStatus Status);
public sealed record PrinterWarningEvent(string Message);
```

- `PrinterStateChangedEvent` is published by `TryBeginInitialization`, by `SetErrorState`, and by `SetStatus` when the status changed. `Status` is never `null`. Before any real status is known, it is an all-`false` status.
- `PrinterWarningEvent` is published only by `IPrinterContext.PushWarning(message)`. Neither implementation calls it. It exists for [initialization plugins](Initialization-Plugins) and application code.

```csharp
services.AddEfpPrinter(sp => evt =>
{
    switch (evt)
    {
        case PrinterStateChangedEvent changed:
            // Called synchronously, possibly while the context holds its lock:
            // do not block and do not call the printer from here.
            Console.WriteLine($"Printer: {changed.State}, paper error: {changed.Status.PaperError}");
            break;
        case PrinterWarningEvent warning:
            Console.WriteLine($"Printer warning: {warning.Message}");
            break;
    }
});
```

Marshal to the UI thread yourself. See [Event-Driven Architecture](Event-Driven-Architecture).

## Diagnostics: ReadDiagnAsync

```csharp
ValueTask<Result<IReadOnlyDictionary<string, object>>> ReadDiagnAsync(CancellationToken cancellationToken = default);
```

Returns the printer's diagnostic data. The keys depend on the implementation.

| Implementation | Keys |
|---|---|
| Legacy Aee | Fixed set: `ModalName`, `SwVersion`, `HwVersion`, `CheckSum`, `EuroDuplexKft`, `FiscalTime`, `LastRegisterTime`, `SerialNumber`, `ApNum`, `Imei`, `Imsi`, `Iccid`, `LastZ`, `LastZTime`, `CurrentZ`, `CurrentTime`, `Status`, `TaxNumber`, `Irs`, `Company`, `Address`, `FileSize`, `PollTime`, `LastSendXmlNumber`, `TotalXmlNumber`, `LastSendXmlDate`, `LastOpendayDate`, `Gt` (case-sensitive) |
| eFP | One entry for each data element the printer returns in its diagnostics response. The element name is the key (case-insensitive lookup) and the element text is a `string` value. The set of keys is defined by the printer firmware. The library itself relies only on `ApNum` (the AP number). |

```csharp
var diag = await printer.ReadDiagnAsync(ct);
if (diag.IsFailed)
    return;

if (diag.Value.TryGetValue("ApNum", out var apNumber))
    Console.WriteLine($"AP number: {apNumber}");
```

Use `TryGetValue` and treat the values as untyped (`object`). Only `ApNum` is present in both implementations.

## Display-disconnected blocking

When the printer reports `VfdDisplayDisconnected` and is **not** in `SelfServiceMode`, operations are refused with `DisplayDisconnectedError` (namespace `CronisNext.FiscalPrinter.ErrorResults`):

| Implementation | What is blocked |
|---|---|
| Legacy Aee | The status check run before opening or printing receipts, invoices, empties tickets, returns and storno. `DisplayItemAsync` also fails with this error if the display is reported disconnected after the item was sent. Other operations (cash movements, reports, other display calls) are not blocked. |
| eFP | **Every** command except reads (status, diagnostics, drawer data, document read, report data, custom payment names). The check uses the status the printer returned for the previous command sent through the same service instance. It also uses the status returned with the command's own response: in that case the command has already been executed but the call still returns `DisplayDisconnectedError`. |

Reconnect the display (or switch the printer to self-service mode), call `RefreshStatusAsync`, then retry.

```csharp
var open = await printer.PrintReceiptOpenAsync(receiptNo: null, cancellationToken: ct);
if (open.HasError<DisplayDisconnectedError>())
{
    // Ask the operator to reconnect the customer display, then refresh and retry.
}
```

## Implementation notes

| | Legacy Aee | eFP |
|---|---|---|
| `InitializeAsync` contacts printer | no (plugins only) | yes (status read) |
| `RefreshStatusAsync` completes initialization | no | yes |
| `ErrorComm` ever `true` | no | yes |
| Status updated automatically | before most operations | after document close |
| `DisplayDisconnectedError` | document open/print checks, `DisplayItemAsync` | all non-read commands |

## Related pages

- [Initialization Plugins](Initialization-Plugins)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Background Services](Background-Services)
- [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)
- [Error Handling](Error-Handling)
- [Troubleshooting Guide](Troubleshooting-Guide)
