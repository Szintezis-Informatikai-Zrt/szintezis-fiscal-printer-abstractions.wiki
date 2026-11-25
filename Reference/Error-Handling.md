# Error Handling

Every `IFiscalPrinterService` operation reports failure through a [FluentResults](https://github.com/altmann/FluentResults) `Result` or `Result<T>` (FluentResults 4.0.0). It does not throw for printer or business errors. A few situations still throw exceptions; they are listed in [Exceptions that can still be thrown](#exceptions-that-can-still-be-thrown).

The error classes and their constructors are listed in the [API Reference](API-Reference). This page explains how to inspect errors and which conditions produce each error **in the current implementations**.

## Inspecting a result

```csharp
using CronisNext.FiscalPrinter.ErrorResults;
using FluentResults;

Result<PrintResponse> result = await printer.PrintReceiptAsync(receipt, receiptNo);

if (result.IsFailed)
{
    foreach (IError error in result.Errors)
    {
        // ErrorBase adds its ErrorCode as metadata; other errors fall back to the type name
        var code = error.Metadata.TryGetValue("ErrorCode", out var c) ? c : error.GetType().Name;
        logger.LogError("Printer error {Code}: {Message}", code, error.Message);
    }
    return;
}

PrintResponse response = result.Value; // read Value only after checking IsSuccess / IsFailed
```

Key points:

- **`ErrorBase`** derives from `FluentResults.Error`. It has an abstract `ErrorCode` (the class name, except `SubTotalMismatchError`, whose code is `"SubTotalMisMatchError"`), and its constructor adds the same value as metadata `"ErrorCode"`.
- **`Message` is the same everywhere.** `IError.Message`, `ErrorBase.Message` and the concrete type's `Message` return the same text, so `result.Errors[0].Message` can be shown or logged directly. For `CommandError` the text contains both the printer's code and message; they are also available as the `ResponseCode` and `ResponseMessage` properties.
- **Errors are nested.** Lower-level errors are usually wrapped in a `ClientError`, whose `Reasons` contain the original errors. `HasError<T>()` and `HasError<T>(out IEnumerable<T> errors)` search nested reasons recursively, so you don't have to unwrap them yourself:

```csharp
if (result.HasError<AlreadyPrintedError>())
{
    // already done, see the retry pattern below
}

if (result.HasError<CommandError>(out var commandErrors))
{
    foreach (var ce in commandErrors)
        logger.LogWarning("Printer code {Code}: {Text}", ce.ResponseCode, ce.ResponseMessage);
}
```

- **Not every failure is an `ErrorBase`.** Some failures are plain `FluentResults.Error` instances with a descriptive message (see [Plain errors](#plain-errors-without-an-errorcode)), and `ResponseParseError` derives from `Error` directly. Always keep a generic fallback branch.

## ClientError and CommandError

`ClientError(IReadOnlyList<IError> reasons)` is the general wrapper for "the printer or the transport reported a problem". `CommandError(string responseCode, string responseMessage)` carries the code and text returned by the printer or produced by the transport layer. The code is available as a property and as metadata `"ResponseCode"`; the text as `ResponseMessage` and metadata `"ResponseMessage"`.

| Source | `CommandError.ResponseCode` values you can see |
|---|---|
| Legacy AEE, printer response | the printer's error code (any code other than `F000`) |
| Legacy AEE, status pre-check | `"E234"` (message `"PrinterCoverError"`) when the cover is open; `"E224"` (message `"PaperError"`) when paper is out, fetched or jammed. These are produced before most document and cash operations, without sending the operation to the printer. |
| Legacy AEE, transport | `"TIMEOUT"` when the HTTP request was cancelled or timed out; `"ERROR"` for any other transport failure (connection refused, non-success HTTP status, …) |
| eFP, printer response | the printer's error code (for example `F224` for paper or `F234` for cover). The wrapping `ClientError` has metadata `"Status"` with the raw printer status string. |
| eFP, transport | `"Timeout"` (the 30 s `HttpClient` timeout elapsed), `"ConnectionError"` (an `HttpRequestException`, for example the printer service is not reachable), `"HTTP<status>"` such as `"HTTP404"` for a non-success HTTP response (`ResponseMessage` holds the response body) |
| eFP, `ReprintLastOutputAsync` | `"Status"` when the status read reports a communication error |

Example: detecting a paper problem on either implementation.

```csharp
static bool IsPaperOrCover(ResultBase result) =>
    result.HasError<CommandError>(e => e.ResponseCode is "E224" or "E234" or "F224" or "F234");
```

The four codes above are the only ones confirmed in the source. Other printer codes come from the printer firmware and are not listed by this library.

## Errors and when they occur

This table only lists conditions found in the current implementations. "—" means the implementation never creates the error.

| Error | Legacy `Szintezis.FisCat.Aee` | `Szintezis.FisCat.Aee.eFP` |
|---|---|---|
| `AlreadyPrintedError` | `PrintReceiptOpenAsync`, `PrintInvoiceOpenAsync` and `PrintEmptiesTicketOpenAsync` when `receiptNo` is passed and that document has already completed successfully | the same three open methods, when `receiptNo` is passed and that document completed (checked after any open receipt has been closed or cancelled). Also `PrintReturnOpenAsync` when a saved `receiptNo` is passed and that return completed. |
| `AutomaticCancellationFailedError` | the open methods for receipt, invoice and empties ticket, `PrintReturnOpenAsync` and `PrintStornoAsync`: a fiscal receipt was still open and cancelling it failed. `Reasons` hold the cancel errors. | — |
| `BadAPNumberError` | `PrintStornoAsync`: `StornoReceipt.ApNumber` differs from the printer's AP number | — |
| `BadReceiptNoError` | `PrintStornoAsync`: `ReceiptNo` is not 10 characters with `/` at position 5 (`CCCC/RRRRR`) | — |
| `ReceiptNumberError` | `PrintStornoAsync`: the parts of `ReceiptNo` cannot be parsed as numbers (the message says which) | — |
| `ClientError` | wraps every printer or transport failure | wraps every printer or transport failure |
| `CommandError` | inside `ClientError` (see above) | inside `ClientError` (see above) |
| `CustomPaymentNameTooLongError` | `WriteCustomPaymentNameAsync`: a name longer than 13 characters | — (names are truncated) |
| `FirstCustomPaymentNameError` | `WriteCustomPaymentNameAsync`: the list is not empty and its first name is not `"AFR"` | — (`"AFR"` is inserted) |
| `TooManyCustomPaymentNamesError` | `WriteCustomPaymentNameAsync`: more than 8 names | — (only the first 8 are used) |
| `TooManyCurrenciesError` | `SetCustomForeignCurrencyAsync` and `SetPropertiesAsync`: more than 5 currencies | — |
| `DayOpenedError` | `SetPropertiesAsync`, `SetReceiptLimitAsync`, `SetInvoiceLimitAsync`, `SetEuroRateAsync`, `SetCustomForeignCurrencyAsync` while the fiscal day is open | — |
| `DayClosedError` | document, cash, report and non-fiscal operations (receipt, invoice, empties, return, storno, change payment, other pay-in/out, pay-out, non-fiscal, X/Z report, `ReOpenDayAsync`) while no fiscal day is open | — |
| `DisplayDisconnectedError` | open and print methods (receipt, invoice, empties, return, storno) and `DisplayItemAsync`, when the VFD customer display is disconnected and the printer is not in self-service mode | **every** command except read-only ones (status, diagnostics, drawer data, document, report data, custom payment names) under the same condition. The error is also returned if the condition appears in the response to a command, in which case the printer has already executed the command. |
| `DisplayTextError` | `DisplayTextAsync(string, …)` with an empty string; `DisplayTextAsync(DisplayText)` with `Line1` longer than 19 or `Line2` longer than 20 characters | `DisplayTextAsync(string, …)` with an empty string |
| `FiscalReceiptNotOpenedError` | `PrintReceiptAsync`, `PrintInvoiceAsync`, `PrintEmptiesTicketAsync`, `PrintReturnAsync` when no fiscal document is open (call the matching `…OpenAsync` first) | — |
| `FiscalReceiptOpenedError` | other pay-in/out, change payment, `PrintNonFiscalAsync`, `AddNonFiscalAsync`, `PrintCloseDayAsync`, `PrintCashierReportAsync` while a fiscal receipt is open | — |
| `NonFiscalReceiptOpenedError` | the print methods (receipt, invoice, empties, return), other pay-in/out, change payment, `PrintNonFiscalAsync`, `AddNonFiscalAsync`, X/Z report while a non-fiscal document is open | — |
| `InvalidVatCodeError` | `PrintReceiptAsync`, `PrintInvoiceAsync`: an item `VatCode` or a `TaxDiscount.TaxLetter` is not one of `A`–`E` | — |
| `SubTotalMismatchError` | `PrintReceiptAsync`, `PrintInvoiceAsync`, `PrintEmptiesTicketAsync`, `PrintReturnAsync`: the printer's subtotal differs from `TotalAmount`. The document is cancelled first. `Expected` = your total, `Actual` = the printer's. | — |
| `SalesOver24HoursError` | open and print methods, storno and change payment, when the fiscal day has been open too long (the printer's 24-hour flag, or for some operations the printer clock is more than 25.5 h after the day was opened) | — |
| `PrintInterruptedError` | `PrintChangePaymentReceiptCommandAsync`: the printer reports `F081` while the result is being checked | — |
| `ReceiptReprintNotSupportedError` | always, from `ReprintLastOutputAsync` | — |
| `ReceiptQrCodeRedisplayNotSupportedError` | always, from `RedisplayReceiptQrCodeAsync` | — |
| `ResponseParseError` | inside `ClientError`, when a printer response cannot be parsed | — |

### Defined but not raised by the current implementations

`BadClosureNumberError`, `DepositTicketAlreadyExistsError`, `DrawerContentError`, `PaperError`, `PrinterCoverError` and `ReceiptAlreadyExistsError` exist in the package, but neither implementation creates them. In particular, paper and cover problems arrive as `ClientError` + `CommandError` with the codes shown above, **not** as `PaperError`/`PrinterCoverError`. Handle them by code, and keep your `PaperError`/`PrinterCoverError` branches only if you want to be ready for future implementations.

### Plain errors without an ErrorCode

These failures are plain `FluentResults.Error` instances. Match them by type (`Error`, not `ErrorBase`) and log the message.

- eFP returns: `"The return receipt cannot be safely resumed. The return receipt was not sent."` (a return can only be continued in the service instance that opened it), `"The saved return receipt number is invalid."`, `"The fiscal printer did not return the return receipt number. The return receipt was not sent again."`
- eFP opens: `"The fiscal printer did not return its apparatus number."` (empties ticket and unreferenced return), `"The open fiscal receipt remained open after cleanup."`, `"The fiscal printer returned an invalid status value."`
- Legacy AEE change payment: `"The change payment receipt has not been printed yet."`

## Retrying after a failure: AlreadyPrintedError

A sales document is printed in two calls: `…OpenAsync` returns `PrintResponse.DocumentNumber`, then `Print…Async` prints and closes. If the second call fails (timeout, paper out, app crash), the document may or may not have been completed on the printer. **Persist the `DocumentNumber` from the open call** and pass it on the retry:

```csharp
// receiptNo: the DocumentNumber saved from the first PrintReceiptOpenAsync, or null on the first attempt
async Task<bool> PrintWithRetryAsync(IFiscalPrinterService printer, Receipt receipt, string? receiptNo, CancellationToken ct)
{
    var open = await printer.PrintReceiptOpenAsync(receiptNo, cancellationToken: ct);
    if (open.HasError<AlreadyPrintedError>())
        return true;                          // the previous attempt completed; don't print it again

    if (open.IsFailed)
        return false;                         // show the error, let the operator fix it and retry

    var newNo = open.Value.DocumentNumber;    // persist this before printing
    var print = await printer.PrintReceiptAsync(receipt, newNo, cancellationToken: ct);
    return print.IsSuccess;
}
```

Implementation notes:

- **Legacy AEE**: the open method cancels any receipt that is still open (`AutomaticCancellationFailedError` if that fails), then checks whether `receiptNo` already completed. If you pass `receiptNo` to `PrintReceiptAsync`/`PrintInvoiceAsync` and the close command fails, the service checks the document and returns success if it did complete. Otherwise it cancels the receipt and returns the error.
- **eFP**: if a fiscal receipt is still open, an interrupted one is closed and any other one is cancelled; on eFP this causes no fiscal discrepancy, so a retry replays the whole document. Then, if `receiptNo` is passed, that document is looked up (`AlreadyPrintedError` if it completed); otherwise the open call starts a new document. To be certain before re-printing, you can also ask the printer directly:

```csharp
var parts = savedNo.Split('/');           // "CCCC/RRRRR"
var check = await printer.IsDocumentSuccessfullyPrintedAsync(new ReadDocument
{
    DocumentMode = DocumentReadMode.Sale,
    OriginalDocumentType = OriginalDocumentType.FiscalReceipt,
    ClosureNumber = int.Parse(parts[0]),
    DocumentNumber = int.Parse(parts[1]),
});
bool alreadyDone = check.IsSuccess && check.Value;
```

When `AlreadyPrintedError` is returned, no `PrintResponse` is available, so use the number you saved. Returns, storno and empties tickets behave differently: see [Returns and Storno](Returns-and-Storno). On eFP, some paper problems are reported as **success** with `PrintResponse.ManualReprintRequired = true`, meaning the document is fiscally complete and only its paper output must be reprinted. This happens for a paper sales receipt or invoice that closes while the printer reports a paper or cover problem, and for a return, storno or empties ticket whose close fails with `F224`/`F234`. See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint).

Use the **same `IFiscalPrinterService` instance** for the open call and the print call of one document. The service is registered as transient, and eFP keeps per-document state (the selected output type, an opened return) in the instance.

## AutomaticCancellationFailedError

This error is legacy AEE only. Before opening a receipt, invoice, empties ticket, return or storno, the service cancels a fiscal receipt that was left open. If that cancel fails, the open call returns `AutomaticCancellationFailedError`, and its `Reasons` hold the cancel errors (typically a `ClientError`/`CommandError`). Fix the printer condition (paper, cover, connection), call `ReceiptCancelAsync`, then retry.

## "Not supported" errors

`ReceiptReprintNotSupportedError` and `ReceiptQrCodeRedisplayNotSupportedError` are returned by the legacy AEE implementation, which has no reprint or QR code features. Check the capability first instead of relying on the error:

```csharp
if (printerContext.SupportsElectronicReceipts && printerContext.CanReprint)
    await printer.ReprintLastOutputAsync();
```

## Exceptions that can still be thrown

| Exception | When |
|---|---|
| `OperationCanceledException` (`TaskCanceledException`) | eFP: your `CancellationToken` is cancelled during a request. Both: `IPrinterContext.UntilInitialized(token)` when the token is cancelled; `InitializeAsync` when cancelled (the context is put into the error state first). Legacy AEE: `PrintChangePaymentReceiptCommandAsync` while it waits (5 s steps) for a paper or cover problem to be fixed. Legacy AEE does **not** throw for a cancelled HTTP request; it returns `CommandError` `"TIMEOUT"`. |
| Any exception from `InitializeAsync` | eFP rethrows unexpected exceptions after failing initialization. Legacy AEE catches them (and exceptions thrown by plugins), fails initialization and returns normally. |
| `ArgumentException` (eFP) | a serialized printer command is 4096 characters or longer (for example a very long list of lines); `ReturnReceipt.ReturnReason` is not a `ReturnReason` name, a code `1`–`3`, empty, or `3` followed by text; `ReturnReceipt.OriginalDocument.ReceiptNo` is not in `CCCC/RRRRR` form; a customer tax reference cannot fit into the 250-character comment field |
| `ArgumentOutOfRangeException` (eFP) | an undefined enum value (for example a cast integer) for `DiscountMode`, `TaxDiscountMode`, `ReadReportType` or the original document type of a return |
| `FormatException` / `XmlException` (eFP) | the printer returns malformed data for `ReadDiagnAsync`, `ReadXDataAsync` or `ReadCustomPaymentNameAsync` |

The telemetry proxies in front of both services log such exceptions and rethrow them unchanged. If a UI action calls the printer, wrap it in `try`/`catch` for these cases in addition to checking the result.

## Related pages

- [API Reference](API-Reference): error classes, constructors and metadata
- [Troubleshooting Guide](Troubleshooting-Guide): symptoms, causes and fixes
- [Status Monitoring](Status-Monitoring): avoiding errors by watching `IPrinterContext`
- [Printer Implementations](Printer-Implementations): behaviour differences
