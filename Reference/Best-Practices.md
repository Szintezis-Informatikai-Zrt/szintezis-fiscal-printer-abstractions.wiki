# Best Practices

Practical rules for using the fiscal printer packages correctly. Each item is based on how the current abstractions and both implementations (`Szintezis.FisCat.Aee`, `Szintezis.FisCat.Aee.eFP`) actually behave.

## 1. Always check the `Result`

Every operation returns a FluentResults `Result` / `Result<T>` (wrapped in a `ValueTask`). Printer problems are reported as failed results, not exceptions – an unchecked result silently loses the error.

```csharp
var result = await printer.PrintReceiptAsync(receipt, documentNumber, cancellationToken: ct);
if (result.IsFailed)
{
    logger.LogError("Printing failed: {Errors}", result.Errors);
    return result.ToResult();
}
var printed = result.Value; // only access Value on success
```

- Errors are frequently nested: a printer-level `CommandError` is often wrapped in a `ClientError`. Use `result.HasError<T>()`, which searches nested reasons, instead of inspecting `result.Errors[0]`.
- Which concrete error a failure produces is implementation-specific. Branch on the few errors you can act on (`AlreadyPrintedError`, `DayClosedError`, `SalesOver24HoursError`, `DisplayDisconnectedError`, ...) and treat the rest generically. See [Error Handling](Error-Handling).
- `await` each `ValueTask` exactly once; never call `.Result` on it.

## 2. Persist the document number between open and print

A sales document is printed in two steps: open (`PrintReceiptOpenAsync`, `PrintInvoiceOpenAsync`, `PrintEmptiesTicketOpenAsync`, `PrintReturnOpenAsync`) and print/close (`PrintReceiptAsync`, ...). The open call returns `PrintResponse.DocumentNumber` (format `CCCC/RRRRR`).

Store that number durably **before** printing. If the app crashes, or the print call fails or times out, the outcome on the printer may be unknown. Before printing the sale again:

1. If you have a saved number, ask the printer whether that document was completed (`IsDocumentSuccessfullyPrintedAsync`, or rely on `AlreadyPrintedError` from the open call, see below). If it was, treat the sale as done and do **not** print again.
2. Otherwise call the open method again (passing the saved number) and replay the whole document. A leftover open document is cleaned up by the open call (cancelled; on eFP an interrupted receipt is closed).

How the open call uses the saved number differs:

| | Legacy AEE | eFP |
|---|---|---|
| `PrintReceiptOpenAsync(savedNumber)` / `PrintInvoiceOpenAsync(savedNumber, ...)` | Looks the number up on every call; fails with `AlreadyPrintedError` if that document was completed | First closes (interrupted) or cancels a fiscal receipt still open on the printer, then looks the number up; fails with `AlreadyPrintedError` if that document was completed |

Both implementations need the number in `CCCC/RRRRR` form, exactly as returned in `PrintResponse.DocumentNumber`. An explicit check before re-printing makes the decision visible in your own code:

```csharp
// Application code
async Task<Result> PrintSaleAsync(Receipt receipt, string? savedDocumentNumber, CancellationToken ct)
{
    if (savedDocumentNumber is not null && TryParseNumber(savedDocumentNumber, out var closure, out var number))
    {
        var done = await printer.IsDocumentSuccessfullyPrintedAsync(new ReadDocument
        {
            DocumentMode = DocumentReadMode.Sale,
            OriginalDocumentType = OriginalDocumentType.FiscalReceipt, // required by eFP for this lookup
            ClosureNumber = closure,
            DocumentNumber = number,
        }, ct);
        if (done.IsSuccess && done.Value)
            return Result.Ok();                      // printed during an earlier attempt
    }

    var open = await printer.PrintReceiptOpenAsync(savedDocumentNumber, cancellationToken: ct);
    if (open.HasError<AlreadyPrintedError>())
        return Result.Ok();                          // also "already done"
    if (open.IsFailed)
        return open.ToResult();

    await store.SaveDocumentNumberAsync(open.Value.DocumentNumber, ct); // your persistence

    var print = await printer.PrintReceiptAsync(receipt, open.Value.DocumentNumber, cancellationToken: ct);
    return print.ToResult();                        // on failure: retry later with the saved number
}

// "CCCC/RRRRR" -> closure number, document number (application helper)
static bool TryParseNumber(string value, out int closure, out int number)
{
    closure = number = 0;
    var parts = value.Split('/');
    return parts.Length == 2 && int.TryParse(parts[0], out closure) && int.TryParse(parts[1], out number);
}
```

Always treat `AlreadyPrintedError` as "the document exists", never as an error to show the customer. For invoices use `OriginalDocumentType.SimplifiedInvoice` in the lookup.

Returns on eFP can only be resumed in the same service instance that opened them; see [Returns and Storno](Returns-and-Storno).

## 3. Write configuration only while the fiscal day is closed

Receipt/invoice limits, the Euro rate, custom foreign currencies and custom payment names (`SetPropertiesAsync`, `SetReceiptLimitAsync`, `SetInvoiceLimitAsync`, `SetEuroRateAsync`, `SetCustomForeignCurrencyAsync`, `WriteCustomPaymentNameAsync`) must be written with the day closed. The legacy AEE implementation checks this itself and rejects `SetPropertiesAsync`, limit, Euro-rate and currency writes with `DayOpenedError`. Do configuration right after a Z report (`PrintCloseDayAsync`) and before the day is opened.

Custom payment slot U1 is reserved for `"AFR"`; use `GetMaxCustomPaymentCount()` instead of hard-coding the number of configurable slots. See [Payment Configuration](Payment-Configuration).

## 4. Keep service and context from the same registration

`IFiscalPrinterService` (transient) and `IPrinterContext` (singleton) work as a pair. Each registration (`AddFisCatPrinter` / `AddEfpPrinter`) creates its own context.

- Register **one** implementation without a key, or
- register both with **distinct `serviceKey`s** and resolve service and context with the **same key**.

Registering both implementations without keys gives you the last-registered service but the first-registered context – a mismatched pair. See [Printer Implementations](Printer-Implementations).

## 5. Keep event handlers fast and non-blocking

Events are delivered synchronously to the `Action<object>` from `eventPublisherConfiguration`, sometimes while the context holds an internal lock. In the handler: no blocking waits, no synchronous UI dispatch, no printer calls, no unhandled exceptions. Queue or schedule the work instead. See [Event-Driven Architecture](Event-Driven-Architecture).

## 6. Check capabilities, not implementation types

Do not test which implementation is registered. Ask the context:

| Use | Instead of |
|---|---|
| `printerContext.SupportsElectronicReceipts` | "is this the eFP printer?" before showing the paper/electronic toggle |
| `printerContext.CanReprint` | "is reprint supported?" before enabling a reprint button |
| `printerContext.OpenDrawerForCanceledDocuments` | per-implementation drawer logic |

`CanReprint` becomes `true` only after **your app** calls `printerContext.EnableReprint()` (typically after a successfully completed sales document); on eFP any `SetOutputType`/`SwapOutputType` call clears it, and on legacy AEE it is always `false`. If you call `ReprintLastOutputAsync` or `RedisplayReceiptQrCodeAsync` anyway, handle `ReceiptReprintNotSupportedError` / `ReceiptQrCodeRedisplayNotSupportedError`. See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint).

## 7. Handle `ManualReprintRequired`

On eFP, a paper document whose close hit a paper or cover problem is fiscally complete, but the paper copy may be missing. The result is then **successful** with `PrintResponse.ManualReprintRequired == true` and `PrintResponse.PrinterStatus` describing the problem (`PaperError`, `PrinterCover`).

```csharp
if (print.Value.ManualReprintRequired)
{
    // Do NOT print the document again – it exists fiscally.
    // Ask the operator to fix paper/cover, then offer ReprintLastOutputAsync.
    printerContext.EnableReprint();
}
```

Legacy AEE always returns `false` here.

## 8. Open the drawer for cancelled documents only when the context says so

Printing a sales document does not open the cash drawer; call `OpenDrawerAsync` yourself. For documents printed with `documentCanceled: true`, the implementations differ: legacy AEE prints the document and then cancels it on the printer, eFP produces no fiscal document at all. Use the context flag:

```csharp
if (!documentCanceled || printerContext.OpenDrawerForCanceledDocuments)
{
    var drawer = await printer.OpenDrawerAsync(ct);
    if (drawer.IsFailed) return drawer;
}
```

## 9. Initialize once and wait for it before printing

Nothing initializes the printer automatically. Call `InitializeAsync` once at startup (repeated calls return immediately if initialization succeeded or is running; after a failure a new call retries). Code that prints should wait for the outcome:

```csharp
await printerContext.UntilInitialized(ct);   // completes on success OR failure
if (!printerContext.Initialized)
    return Result.Fail("Fiscal printer is not available");
```

Remember that initialization plugins run only on legacy AEE, and that the eFP implementation contacts the printer during initialization while legacy AEE does not. See [Initialization Plugins](Initialization-Plugins).

## 10. Refresh the status periodically if you display it

`IPrinterContext.State` / `Status` change only when something reads the printer status. If the UI shows printer state, call `RefreshStatusAsync(ct)` on a timer (it has no default token – pass one). Check `Status.SalesOver24Hours` and `Status.DayOpened` before starting a sale so the operator can close/open the day first. See [Background Services](Background-Services) and [Status Monitoring](Status-Monitoring).

## 11. Serialize document operations

The packages do not serialize calls. A document is a multi-step sequence on one physical device; two concurrent sequences (two users, a background job, a status refresh in the middle) interleave commands on the printer. Put one app-level lock (e.g. a singleton `SemaphoreSlim`) around each complete document flow and around background jobs that talk to the printer.

## 12. Resolve `IFiscalPrinterService` per unit of work

The service is transient. Inject it into components, controllers and handlers normally; in singletons and `BackgroundService`s resolve it from a scope when needed instead of capturing one instance forever.

## 13. Respect the eFP output rules

On eFP, `OutputType` applies to sales receipts and invoices only. Empties tickets, returns and storno documents are always paper; pay-in/pay-out and similar cash documents use `EfpPrinterOptions.PaymentMovementReceiptOutputType`. The output type lives in the singleton context, so it is shared by all users of that registration – set it explicitly before each sale if different users want different outputs.

## 14. Enable logging and tracing

- Both implementations log through `ILogger<T>`; make sure logging is registered (`services.AddLogging()`, done by the generic host).
- Both emit OpenTelemetry-compatible `Activity` traces for every service call. Add your own OpenTelemetry SDK/exporter packages and subscribe to the sources:

```csharp
using CronisNext.Core.Telemetry;      // AddFisCatInstrumentation (legacy AEE)
using Szintezis.FisCat.Aee.Efp;       // EfpServiceExtensions.ActivitySourceName

builder.Services.AddOpenTelemetry().WithTracing(tracing => tracing
    .AddFisCatInstrumentation()                            // source "Szintezis.FisCat.Aee"
    .AddSource(EfpServiceExtensions.ActivitySourceName)    // source "Szintezis.FisCat.Aee.Efp"
    .AddOtlpExporter());
```

Include the `DocumentNumber` and `ApNumber` from `PrintResponse` in your own logs – they are what you need to find a document on the printer later (`ReadDocumentAsync`, `IsDocumentSuccessfullyPrintedAsync`).

## 15. Test against the interfaces

`IFiscalPrinterService` and `IPrinterContext` are interfaces, so application logic can be unit-tested with any mocking library. Construct results with FluentResults (`Result.Ok(new PrintResponse { DocumentNumber = "0001/00001" })`, `Result.Fail(new AlreadyPrintedError())`) to cover the retry and error paths above.

## See also

- [Error Handling](Error-Handling)
- [Troubleshooting Guide](Troubleshooting-Guide)
- [API Reference](API-Reference)
- [Sales Receipts](Sales-Receipts)
