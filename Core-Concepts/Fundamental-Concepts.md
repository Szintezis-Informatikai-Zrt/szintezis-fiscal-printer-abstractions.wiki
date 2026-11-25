# Fundamental Concepts

This page explains the ideas every integration relies on: the fiscal day, document types and numbers, the open → print flow and how to retry it safely, paper vs. electronic output, VAT codes, and the `Result` pattern used by every call.

Behaviour that differs between the two implementations (`Szintezis.FisCat.Aee`, the legacy AEE implementation, and `Szintezis.FisCat.Aee.eFP`) is called out explicitly. See [Printer Implementations](Printer-Implementations) for the full comparison.

## The fiscal day

Sales can only be registered while a **fiscal day** is open. A day is opened with an opening cash amount and closed with a **Z report** (daily closing report).

```mermaid
graph LR
    A[Day closed] -->|PayInReceiptAsync| B[Day open]
    B -->|sales, returns, cash operations, X reports| B
    B -->|PrintCloseDayAsync = Z report| A
```

| Step | Method | Notes |
|---|---|---|
| Open the day | `PayInReceiptAsync(tenders, note)` | If the day is **closed**, both implementations open it with the given tenders instead of printing a pay-in. Non-card tenders are summed per `PaidMode` and used as the opening amount (a zero `LocalCash` amount if there are none); `CreditCard` tenders are paid in separately after the day is open. |
| Interim report | `PrintCashierReportAsync()` | X report; does not close the day. |
| Close the day | `PrintCloseDayAsync()` | Z report. |
| Close and reopen | `ReOpenDayAsync(tenders)` | See below. |

The current day state is available as `IPrinterContext.Status?.DayOpened` after a status read (`RefreshStatusAsync`, or any operation that reads status).

```csharp
// Open the day with 20 000 HUF opening cash (only opens if the day is closed).
Result<string> open = await printer.PayInReceiptAsync(
    [new Tender { PaidMode = PaidMode.LocalCash, Amount = 20000m }],
    note: null,
    cancellationToken);

// ... sales ...

Result close = await printer.PrintCloseDayAsync(cancellationToken);
```

### `ReOpenDayAsync`

| | Legacy AEE | eFP |
|---|---|---|
| Behaviour | Requires an open day (`DayClosedError` otherwise), prints the Z report, then opens a new day with `tenders` | Sends only the "open fiscal day" command with `tenders`; no Z report is printed by the library |

A sequence that behaves the same on both implementations is `PrintCloseDayAsync()` followed by `PayInReceiptAsync(tenders, null)`.

### Sales over 24 hours

A fiscal day may not stay open indefinitely. When the printer reports it, `PrinterStatus.SalesOver24Hours` is `true` and `IPrinterContext.State` becomes `Warning`. The day must be closed with a Z report (and reopened) before selling again.

- Legacy AEE: receipt, invoice, empties ticket, return, storno and change-payment operations check this before printing and fail with `SalesOver24HoursError` (for example, `PrintReceiptOpenAsync` checks the status flag, and `PrintReceiptAsync` checks whether the printer clock is more than 25.5 hours past the last day opening).
- eFP: the library does not check this itself; the printer rejects the command and the failure is returned as a `CommandError` (see [Error Handling](Error-Handling)).

### Configuration requires a closed day

Receipt/invoice limits, the Euro rate, custom currencies and custom payment names must be written while the day is **closed**. The legacy AEE implementation checks this and returns `DayOpenedError`; on eFP the printer decides. See [System Configuration](System-Configuration).

## Document types

`PrintResponse.DocumentType` (enum `DocumentType`, formerly `ReceiptType`) tells you what was printed.

| Value | Int | Produced by |
|---|---|---|
| `Normal` | 0 | `PrintReceiptOpenAsync`, `PrintReceiptAsync` |
| `Invoice` | 1 | `PrintInvoiceOpenAsync`, `PrintInvoiceAsync` (simplified invoice) |
| `Recycle` | 2 | not returned by either implementation |
| `Return` | 3 | `PrintReturnOpenAsync`, `PrintReturnAsync` |
| `Storno` | 4 | `PrintStornoAsync` |
| `Pharmacy` | 5 | not returned |
| `Restaurant` | 6 | not returned |
| `FreeStorno` | 7 | not returned |
| `FreeReturn` | 8 | not returned |
| `Cash` | 9 | `PrintChangePaymentReceiptCommandAsync` |
| `NonFiscal` | 10 | `PrintNonFiscalAsync`, `AddNonFiscalAsync` |
| `EmptiesTicket` | 11 | `PrintEmptiesTicketOpenAsync`, `PrintEmptiesTicketAsync` |

Pay-in / pay-out methods (`PayInReceiptAsync`, `PayOutReceiptAsync`, `OtherPayInReceiptAsync`, `OtherPayOutReceiptAsync`, `ReOpenDayAsync`) return `Result<string>` (the printer's response data), not a `PrintResponse`.

## Document identification

`PrintResponse` carries the identifiers of a fiscal document:

| Property | Meaning |
|---|---|
| `ApNumber` | The printer's AP number (apparatus / device registration number). Also returned by `ReadDiagnAsync` as key `"ApNum"`. |
| `DocumentNumber` | `"CCCC/RRRRR"`: closure (Z) number `CCCC` and document number `RRRRR` within that closure, e.g. `"0042/00017"`. |
| `InvoiceNo` | Invoice number, set for invoices (`DocumentType.Invoice`). |

`ReadDocument` (used by `ReadDocumentAsync`, `IsDocumentCanceledAsync`, `IsDocumentSuccessfullyPrintedAsync`) takes the two parts as integers:

```csharp
static ReadDocument ToReadDocument(string documentNumber, DocumentReadMode mode,
    OriginalDocumentType? type = null)
{
    var parts = documentNumber.Split('/');
    return new ReadDocument
    {
        DocumentMode = mode,                 // Sale, MoneyMovement, Return, Storno
        OriginalDocumentType = type,         // FiscalReceipt or SimplifiedInvoice
        ClosureNumber = int.Parse(parts[0]),
        DocumentNumber = int.Parse(parts[1]),
    };
}

Result<bool> printed = await printer.IsDocumentSuccessfullyPrintedAsync(
    ToReadDocument("0042/00017", DocumentReadMode.Sale), cancellationToken);
```

References to earlier documents (returns, storno) use the same values: `OriginalDocument.APNumber`, `OriginalDocument.ReceiptNo` (`"CCCC/RRRRR"`), `ReceiptDate` and `OriginalDocumentType`. See [Returns and Storno](Returns-and-Storno).

## Open → print flow and retries

Receipts, invoices and empties tickets are printed in two calls:

1. `PrintReceiptOpenAsync(receiptNo: null)` opens the document and returns its `DocumentNumber`.
2. **Persist** that number together with your sale.
3. `PrintReceiptAsync(receipt, receiptNo: open.Value.DocumentNumber)` sends items, discounts, payments and closes the document.

If anything fails before close, the implementation cancels the open fiscal receipt on the printer and returns the errors.

```csharp
var open = await printer.PrintReceiptOpenAsync(receiptNo: savedDocumentNumber, cancellationToken: ct);
if (open.HasError<AlreadyPrintedError>())
{
    // The document with savedDocumentNumber was completed earlier: treat the sale as done.
    return;
}
if (open.IsFailed) { /* show errors, let the operator retry */ return; }

savedDocumentNumber = open.Value.DocumentNumber;   // persist before printing
var printed = await printer.PrintReceiptAsync(receipt, savedDocumentNumber, cancellationToken: ct);
```

When **retrying** a sale, pass the previously saved number to the open call. What happens then:

| | Legacy AEE | eFP |
|---|---|---|
| Open fiscal receipt found on the printer | Cancelled (if cancelling fails: `AutomaticCancellationFailedError`); an open non-fiscal document is cancelled too | If the receipt was interrupted it is closed, otherwise cancelled |
| `receiptNo` passed | The document is looked up; if it completed: `AlreadyPrintedError` | After the open receipt (if any) has been handled, the document is looked up; if it completed: `AlreadyPrintedError`. The number must be in `CCCC/RRRRR` form, otherwise no lookup is made |
| Close fails in `PrintReceiptAsync` / `PrintInvoiceAsync` | If `receiptNo` was passed and the document reads as completed, the call returns `Ok`; otherwise the receipt is cancelled and the error returned | Error returned; retry replays the whole document (cancelling an open eFP receipt causes no fiscal discrepancy) |

Returns follow a different, stricter resume model on eFP (a return can only be continued by the same service instance). See [Returns and Storno](Returns-and-Storno).

### `documentCanceled`

`PrintReceiptOpenAsync`, `PrintReceiptAsync`, `PrintInvoiceOpenAsync` and `PrintInvoiceAsync` accept `documentCanceled` for sales that were voided in the POS but still have to be handled:

- Legacy AEE: the document is opened and filled as usual, then cancelled on the printer instead of being closed (a cancelled fiscal document exists).
- eFP: both calls return `Ok` immediately without contacting the printer; no document is produced.

`IPrinterContext.OpenDrawerForCanceledDocuments` (AEE `true`, eFP `false`) tells you whether to open the drawer for such documents.

## Output type: paper or electronic

`IPrinterContext.OutputType` (`DocumentOutputType.Paper` or `Electronic`, default `Electronic`) selects how sales receipts and invoices are issued. Change it with `SetOutputType(...)` or `SwapOutputType()`; a change publishes `DocumentOutputTypeChangedEvent`.

| | Legacy AEE | eFP |
|---|---|---|
| `SupportsElectronicReceipts` | `false`: always paper, `OutputType` is ignored | `true` |
| Sales receipts, invoices | paper | `OutputType` at the time the document is opened |
| Returns, storno, empties tickets | paper | always paper |
| Pay-in / pay-out / change payment | paper | `EfpPrinterOptions.PaymentMovementReceiptOutputType` (see [Hardware Settings](Hardware-Settings)) |

```csharp
if (context.SupportsElectronicReceipts)
    context.SetOutputType(customerWantsPaper ? DocumentOutputType.Paper : DocumentOutputType.Electronic);
```

On eFP, a paper sales receipt or invoice that closed while the printer reported a paper or cover problem returns `PrintResponse.ManualReprintRequired = true`. See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint).

## VAT codes

Items carry a VAT **letter** (`Receipt.Item.VatCode`, `Invoice.Item.VatCode`, `ReturnReceipt.Item.VatCode`, `EmptiesTicket.Item.VatCode`; `TaxDiscount.TaxLetter`). The rate behind each letter is configured **in the fiscal printer**, not by this library; the library never sends or calculates rates. Item prices are gross (VAT-inclusive) amounts.

- Legacy AEE: accepts only `"A"`–`"E"`. Receipts with another letter on an item or tax discount, and invoices with another letter on a tax discount, fail with `InvalidVatCodeError` before anything is sent.
- eFP: letters are passed through; the printer validates them.

Use the letters and rates your printer is configured with. (For orientation only: Hungarian VAT rates are 27 %, 18 % and 5 %, plus exempt categories. Which letter maps to which rate depends on the printer's setup.)

## Amounts and currency

All amounts are `decimal`. Unless a foreign-currency `PaidMode` is used, they are in the local currency (HUF). See [Payment Methods](Payment-Methods) and [Currency Handling](Currency-Handling).

## The Result pattern

Every operation returns a [FluentResults](https://github.com/altmann/FluentResults) `Result` or `Result<T>` (FluentResults 4.0); exceptions are not used for printer errors. Library errors derive from `ErrorBase` (namespace `CronisNext.FiscalPrinter.ErrorResults`), which exposes an `ErrorCode` string (the class name) and stores it in the `"ErrorCode"` metadata.

Errors from the printer are often wrapped: a `ClientError` whose `Reasons` contain a `CommandError` with the printer's `ResponseCode` and `ResponseMessage`. `HasError<T>()` searches nested reasons, so you don't have to unwrap them yourself.

```csharp
Result<PrintResponse> result = await printer.PrintReceiptAsync(receipt, documentNumber, cancellationToken: ct);

if (result.IsSuccess)
{
    PrintResponse response = result.Value;
    Console.WriteLine($"{response.ApNumber} {response.DocumentNumber}");
}
else if (result.HasError<DayClosedError>())
{
    // open the day first
}
else if (result.HasError<CommandError>(out var commandErrors))
{
    foreach (var e in commandErrors)
        Console.WriteLine($"Printer error {e.ResponseCode}: {e.ResponseMessage}");
}
```

Which error a given failure produces is implementation-specific. See [Error Handling](Error-Handling).

## Related pages

- [Core Architecture](Core-Architecture)
- [Printer Implementations](Printer-Implementations)
- [Sales Receipts](Sales-Receipts)
- [Status Monitoring](Status-Monitoring)
- [Error Handling](Error-Handling)
