# Core Architecture

How the library is structured and how the public pieces interact. Only behaviour that applications can observe is described here; the implementations are closed source.

## Layers

```mermaid
flowchart TD
    App[Your application] --> Svc[IFiscalPrinterService]
    App --> Ctx[IPrinterContext]
    Svc --> Impl[Implementation: Szintezis.FisCat.Aee or Szintezis.FisCat.Aee.eFP]
    Impl --> Ctx
    Ctx --> Pub[Action of object: your event handler]
    Impl --> Http[HttpClient, 30 s timeout]
    Http --> Dev[FisCat AEE service / eFP endpoint]
```

| Layer | Package | Contents |
|---|---|---|
| Abstractions | `CronisNext.FiscalPrinter.Abstractions` (open source) | `IFiscalPrinterService`, `IPrinterContext`, `IPrinterInitializationPlugin`, models, enums, error types, events |
| Implementations | `Szintezis.FisCat.Aee` (legacy), `Szintezis.FisCat.Aee.eFP` (closed source) | The service, the context, HTTP transport, telemetry, a DI registration extension |

Applications program against the abstractions only. The implementation is chosen at registration time (see [Printer Implementations](Printer-Implementations)).

Namespaces in the Abstractions assembly:

| Namespace | Types |
|---|---|
| `CronisNext.FiscalPrinter.Interfaces` | `IFiscalPrinterService` |
| `CronisNext.FiscalPrinter.Contexts` | `IPrinterContext` |
| `CronisNext.FiscalPrinter.Plugins` | `IPrinterInitializationPlugin` |
| `CronisNext.FiscalPrinter.Models` | Documents, responses, status, display models |
| `CronisNext.FiscalPrinter.Enums` | All enums except `PrinterStatusType` |
| `CronisNext.Enums` | `PrinterStatusType` |
| `CronisNext.FiscalPrinter.Events` | `PrinterStateChangedEvent`, `PrinterWarningEvent`, `DocumentOutputTypeChangedEvent` |
| `CronisNext.FiscalPrinter.ErrorResults` | Error types |

## IFiscalPrinterService: the operations

`IFiscalPrinterService` contains every printer operation: initialization and status, configuration, sales receipts, invoices, empties tickets, returns and storno, non-fiscal documents, cash movements, reports and document reading, reprint and QR code redisplay, and customer display. The full list is in the [API Reference](API-Reference).

Conventions:

- All operations except `InitializeAsync` and `GetMaxCustomPaymentCount` return `ValueTask<Result>` or `ValueTask<Result<T>>` (FluentResults).
- All operations take a `CancellationToken`. It is optional everywhere except `RefreshStatusAsync(CancellationToken cancellationToken)`.
- Document operations return a `PrintResponse` (`ApNumber`, `DocumentNumber` in `"CCCC/RRRRR"` form, `InvoiceNo`, `DocumentType`, `ManualReprintRequired`, `PrinterStatus`).

Lifetime and state:

- Registered as **transient**. Each resolution is a new telemetry proxy around a new service instance.
- The legacy AEE service keeps no state between calls; it reads the printer status at the start of most operations.
- The eFP service keeps some per-document state in the instance: the output type of the document it opened (used to compute `ManualReprintRequired`) and a return it opened (a return can only be resumed by the instance that opened it). **Use the same `IFiscalPrinterService` instance for the open and print calls of one document.**
- The printer is a single device. Serialize printer operations in your application; the library does not queue concurrent calls.

## IPrinterContext: the shared state

`IPrinterContext` is a **singleton** per registration. It holds the state shared by all service instances and publishes events.

| Member | Purpose |
|---|---|
| `bool Initialized` | Initialization succeeded and a status is present. |
| `PrinterStatusType State` | `Initializing`, `Usable`, `Warning` or `Error`. |
| `PrinterStatus? Status` | Last known printer status flags. |
| `Task UntilInitialized(CancellationToken)` | Completes when initialization finishes, successfully **or not**. Check `Initialized` afterwards. |
| `DocumentOutputType OutputType` | Output for sales receipts and invoices (eFP). Default `Electronic`. |
| `void SetOutputType(DocumentOutputType)`, `void SwapOutputType()` | Change the output type; publishes `DocumentOutputTypeChangedEvent` when the value changes. |
| `bool SupportsElectronicReceipts` | `false` on legacy AEE, `true` on eFP. |
| `bool OpenDrawerForCanceledDocuments` | `true` on legacy AEE, `false` on eFP. A hint for the application. |
| `bool CanReprint`, `void EnableReprint()` | An application-maintained "reprint allowed" flag. Always `false` on legacy AEE; on eFP set by `EnableReprint()` and cleared by every `SetOutputType` call. |
| `void PushWarning(string)` | Publishes a `PrinterWarningEvent`. |
| `TryBeginInitialization()`, `CompleteInitialization()`, `FailInitialization()`, `SetErrorState()`, `SetStatus(PrinterStatus?)` | Used by implementations and [initialization plugins](Initialization-Plugins). Applications normally don't call them. |

### State machine

```mermaid
stateDiagram-v2
    [*] --> Initializing
    Initializing --> Usable: CompleteInitialization / SetStatus (no problem flags)
    Initializing --> Error: FailInitialization / SetErrorState
    Usable --> Warning: SetStatus (problem flag set)
    Warning --> Usable: SetStatus (no problem flags)
    Usable --> Error: SetErrorState
    Warning --> Error: SetErrorState
    Error --> Usable: SetStatus (no problem flags)
    Error --> Warning: SetStatus (problem flag set)
```

- `SetStatus` sets `Warning` if any of these is true: `VfdDisplayDisconnected` (unless `SelfServiceMode`), `PrinterCover`, `PaperError`, `SalesOver24Hours`, `LowBattery`, `PrintingMechanismFailure`, `UserSuspend`, `ErrorComm`. Otherwise `Usable`. It publishes `PrinterStateChangedEvent` only when the status value actually changed, so a state change without a status change (for example `Error` back to `Usable` when the new flags equal the placeholder status stored by `SetErrorState`) is not announced. Read `State` after `RefreshStatusAsync` instead of relying only on events.
- `SetErrorState` sets `Error` and always publishes. The eFP context also sets `Status.ErrorComm = true`; the legacy context leaves it `false`.
- Both implementations call `SetStatus` from `RefreshStatusAsync`, and `SetErrorState` when a status read fails. The legacy AEE service also updates the status before most operations; the eFP service after closing a document.
- **Nothing polls automatically.** If you want a live status, call `RefreshStatusAsync` periodically (see [Background Services](Background-Services)).

### Initialization

`IFiscalPrinterService.InitializeAsync` drives initialization through the context:

| | Legacy AEE | eFP |
|---|---|---|
| What it does | Runs registered `IPrinterInitializationPlugin`s in `Order`; does not contact the printer | Reads the printer status |
| Success | All plugins returned `true` (or none registered) | Status read succeeded; status stored |
| Failure | A plugin returned `false` or threw: `FailInitialization` (state `Error`), remaining plugins skipped | Status read failed: `FailInitialization` (state `Error`) |
| Repeated calls | Return immediately while in progress or after success; a failed initialization can be retried | Same |

On eFP, a successful `RefreshStatusAsync` also completes initialization if it has not completed yet.

## Events

Events are records published by the context through the `Action<object>` you return from `eventPublisherConfiguration` at registration:

| Event | Published when |
|---|---|
| `PrinterStateChangedEvent(PrinterStatusType State, PrinterStatus Status)` | Initialization starts, the status value changes, or the error state is set |
| `PrinterWarningEvent(string Message)` | `PushWarning` is called (for example by a plugin) |
| `DocumentOutputTypeChangedEvent(DocumentOutputType OutputType)` | The output type changes |

No other events exist. The action is called synchronously, possibly while the context holds a lock: keep it short, don't block, and don't call the printer from it. See [Event-Driven Architecture](Event-Driven-Architecture).

## Results and errors

The library uses [FluentResults](https://github.com/altmann/FluentResults). Expected failures are returned, not thrown:

- Error types derive from `ErrorBase : FluentResults.Error` and carry an `ErrorCode` metadata entry (the class name).
- Lower-level errors are frequently wrapped in a `ClientError`; printer error codes arrive as `CommandError(ResponseCode, ResponseMessage)`. Use `result.HasError<T>()`, which searches nested reasons.
- `ReceiptReprintNotSupportedError` and `ReceiptQrCodeRedisplayNotSupportedError` signal unsupported features (legacy AEE).

Exceptions remain for invalid arguments and cancellation. Details: [Error Handling](Error-Handling).

## Initialization plugins

`IPrinterInitializationPlugin` (`int Order`, `Task<bool> InitializeAsync(IPrinterContext, CancellationToken)`) lets the host run platform-specific setup, such as initializing a USB driver on Android, before the printer is used. Plugins are registered in DI and resolved as `IEnumerable<IPrinterInitializationPlugin>`. **Only the legacy AEE implementation runs them.** See [Initialization Plugins](Initialization-Plugins).

## Telemetry

The `IFiscalPrinterService` registered in DI is a proxy that wraps each call in an `Activity`.

| Implementation | Activity source | Subscribe with |
|---|---|---|
| Legacy AEE | `Szintezis.FisCat.Aee` | `tracing.AddFisCatInstrumentation()` (namespace `CronisNext.Core.Telemetry`) |
| eFP | `Szintezis.FisCat.Aee.Efp` | `tracing.AddSource(EfpServiceExtensions.ActivitySourceName)` |

The OpenTelemetry SDK and exporters are not included; add them to your host.

## Registration and keys

`AddEfpPrinter` / `AddFisCatPrinter` register:

| Service | Lifetime |
|---|---|
| `IFiscalPrinterService` | Transient |
| `IPrinterContext` | Singleton (`TryAdd`) |
| Typed `HttpClient` | 30 s timeout |

With `serviceKey: null` these are ordinary registrations; with a key they are keyed services (`[FromKeyedServices(key)]`, `GetRequiredKeyedService<T>(key)`). A service and the context it uses always share the same key. When both implementations live in one container they must have distinct keys. See [Installation & Setup](Installation-and-Setup#registering-both-implementations).

## Related pages

- [Printer Implementations](Printer-Implementations)
- [Fundamental Concepts](Fundamental-Concepts)
- [Status Monitoring](Status-Monitoring)
- [API Reference](API-Reference)
