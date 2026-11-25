# Migration Guide

This page lists every public change between the previous public version of `CronisNext.FiscalPrinter.Abstractions` (the initial upload of this repository) and the current version **2.0.0**, with before/after code.

The changes are breaking at compile time: most of them surface as build errors, which makes them easy to find. Numeric enum values did not change, so persisted enum values remain valid.

## Framework and dependencies

| | Previous | Current |
|---|---|---|
| Target framework | `net9.0` | `net10.0` |
| FluentResults | 3.16.0 | 4.0.0 |
| `PrinterStatusType` | Separate `CronisNext.Enums` project | Inside the Abstractions assembly, namespace still `CronisNext.Enums` |
| Package | - | `CronisNext.FiscalPrinter.Abstractions` 2.0.0 on GitHub Packages, with XML docs |

Update your projects to `net10.0`. If you referenced a separate assembly that also defines `CronisNext.Enums.PrinterStatusType`, remove it to avoid duplicate type errors. Package setup: [Installation & Setup](Installation-and-Setup).

## Rename table

| Kind | Previous | Current |
|---|---|---|
| Enum | `ReceiptType` | `DocumentType` |
| Enum member | `ReceiptType.FreeStrono` | `DocumentType.FreeStorno` (value 7 unchanged) |
| Enum | `ReceiptModes` | `DocumentReadMode` |
| Enum members | `SaleReceipt`, `MoneyMovementReceipt`, `ReturnReceipt`, `StornoReceipt` | `Sale`, `MoneyMovement`, `Return`, `Storno` (values 1-4 unchanged) |
| Enum | `OriginalReceiptType` | `OriginalDocumentType` (members `FiscalReceipt`, `SimplifiedInvoice` unchanged) |
| Property | `OriginalDocument.OriginalReceiptType` | `OriginalDocument.OriginalDocumentType` |
| Property | `StornoReceipt.OriginalReceiptType` | `StornoReceipt.OriginalDocumentType` |
| Model | `ReadReceipt` | `ReadDocument` |
| Property | `ReadReceipt.ReceiptMode` (`ReceiptModes`) | `ReadDocument.DocumentMode` (`DocumentReadMode`) |
| Property | `ReadReceipt.ReceiptNumber` | `ReadDocument.DocumentNumber` |
| Method | `ReadReceiptCommandAsync(ReadReceipt)` | `ReadDocumentAsync(ReadDocument)` |
| Method | `IsReceiptCanceledAsync(ReadReceipt)` | `IsDocumentCanceledAsync(ReadDocument)` |
| Parameter type | `IsDocumentSuccessfullyPrintedAsync(ReadReceipt)` | `IsDocumentSuccessfullyPrintedAsync(ReadDocument)` |
| Property | `PrintResponse.ReceiptNo` | `PrintResponse.DocumentNumber` |
| Property | `PrintResponse.ReceiptType` (`ReceiptType`) | `PrintResponse.DocumentType` (`DocumentType`) |
| Parameter | `canceled` | `documentCanceled` |
| Error class | `SubTotalMisMatchError` | `SubTotalMismatchError` (the `ErrorCode` string is still `"SubTotalMisMatchError"`) |

## Method signature changes

| Method | Previous | Current |
|---|---|---|
| `PrintReceiptOpenAsync` | `(string? receiptNo, CancellationToken)` | `(string? receiptNo, bool documentCanceled = false, CancellationToken)` |
| `PrintReceiptAsync` | `(Receipt, string? receiptNo, bool canceled = false, CancellationToken)` | `(Receipt, string? receiptNo, bool documentCanceled = false, CancellationToken)` |
| `PrintInvoiceOpenAsync` | `(string? receiptNo, Customer, CancellationToken)` | `(string? receiptNo, Customer, bool documentCanceled = false, CancellationToken)` |
| `PrintInvoiceAsync` | `(Invoice, string? receiptNo, bool canceled = false, CancellationToken)` | `(Invoice, string? receiptNo, string? invoiceNo, bool documentCanceled = false, CancellationToken)` |
| `PrintEmptiesTicketAsync` | `(EmptiesTicket, string? receiptNo, bool canceled = false, CancellationToken)` | `(EmptiesTicket, string? receiptNo, CancellationToken)` |
| `PrintReturnAsync` | `(ReturnReceipt, string? receiptNo, bool canceled = false, CancellationToken)` | `(ReturnReceipt, string? receiptNo, CancellationToken)` |
| `ReadReceiptCommandAsync` | `(ReadReceipt, CancellationToken)` | renamed `ReadDocumentAsync(ReadDocument, CancellationToken)` |
| `IsReceiptCanceledAsync` | `(ReadReceipt, CancellationToken)` | renamed `IsDocumentCanceledAsync(ReadDocument, CancellationToken)` |
| `IsDocumentSuccessfullyPrintedAsync` | `(ReadReceipt, CancellationToken)` | `(ReadDocument, CancellationToken)` |

Every `CancellationToken` parameter still defaults to `default`, except `RefreshStatusAsync(CancellationToken cancellationToken)` (unchanged).

### Invoices: new `invoiceNo` parameter

A positional `bool` in the third position no longer compiles:

```csharp
// Before
var result = await printer.PrintInvoiceAsync(invoice, receiptNo, false, ct);

// After
var result = await printer.PrintInvoiceAsync(invoice, receiptNo, invoiceNo: null, documentCanceled: false, cancellationToken: ct);
```

Pass the invoice number returned by `PrintInvoiceOpenAsync` (`PrintResponse.InvoiceNo`) or `null`. See [Business Invoices](Business-Invoices).

### Empties tickets and returns: `canceled` removed

```csharp
// Before
await printer.PrintEmptiesTicketAsync(ticket, receiptNo, false, ct);
await printer.PrintReturnAsync(returnReceipt, receiptNo, false, ct);

// After
await printer.PrintEmptiesTicketAsync(ticket, receiptNo, ct);
await printer.PrintReturnAsync(returnReceipt, receiptNo, ct);
```

### Reading documents

```csharp
// Before
var canceled = await printer.IsReceiptCanceledAsync(new ReadReceipt
{
    ReceiptMode = ReceiptModes.SaleReceipt,
    ClosureNumber = 12,
    ReceiptNumber = 345,
}, ct);

// After
var canceled = await printer.IsDocumentCanceledAsync(new ReadDocument
{
    DocumentMode = DocumentReadMode.Sale,
    ClosureNumber = 12,
    DocumentNumber = 345,
    // optional: OriginalDocumentType = OriginalDocumentType.FiscalReceipt,
}, ct);
```

`ReadDocument` has a new optional `OriginalDocumentType? OriginalDocumentType`. See [Reporting and Compliance](Reporting-and-Compliance).

### Print responses

```csharp
// Before
var number = response.Value.ReceiptNo;
if (response.Value.ReceiptType == ReceiptType.Invoice) { /* ... */ }

// After
var number = response.Value.DocumentNumber;
if (response.Value.DocumentType == DocumentType.Invoice) { /* ... */ }
```

## Initialization

`IPrinterContext.Initialize()` was removed. Initialization is started by the service:

```csharp
// Before
printerContext.Initialize();
await printerContext.UntilInitialized(ct);

// After
await printer.InitializeAsync(ct);
await printerContext.UntilInitialized(ct);
if (!printerContext.Initialized)
{
    // initialization failed; printerContext.State == PrinterStatusType.Error
}
```

`UntilInitialized` completes when initialization succeeds **or fails**, so check `Initialized` afterwards. The context gained `TryBeginInitialization()`, `CompleteInitialization()` and `FailInitialization()`, which are used by implementations and plugins. What `InitializeAsync` does depends on the implementation (plugins on legacy AEE, a status read on eFP): see [Printer Implementations](Printer-Implementations).

## Model changes

### StornoReceipt

`Amount` was removed. Storno now carries tenders, items, tax discounts and non-fiscal rows:

```csharp
// Before
var storno = new StornoReceipt
{
    ApNumber = "A12345678",
    ReceiptNo = "0012/00345",
    Amount = 1_500m,
    Customer = new Customer(),
};

// After
var storno = new StornoReceipt
{
    ApNumber = "A12345678",
    ReceiptNo = "0012/00345",
    OriginalDocumentType = OriginalDocumentType.FiscalReceipt,   // renamed property, default FiscalReceipt
    Customer = new Customer(),
    Items =
    [
        new Invoice.Item
        {
            ShortName = "Coffee",
            SalesUnitTypeCode = "db",
            ProductCode = "1001",
            VatCode = "C",
            Quantity = 3,
            GrossPrice = 500m,
            GrossValue = 1_500m,
        },
    ],
    Tenders = [new Tender { PaidMode = PaidMode.LocalCash, Amount = 1_500m }],
};
```

See [Returns and Storno](Returns-and-Storno).

### Other model changes

| Type | Change |
|---|---|
| `Receipt`, `Invoice` | New `decimal Rounding` |
| `ReturnReceipt` | New `decimal Rounding`, new `List<NonFiscalLine> NonFiscalRows` |
| `ReturnReceipt.Item` | `Index` removed |
| `OriginalDocument` | `OriginalReceiptType` renamed to `OriginalDocumentType` (still `required`) |
| `Customer` | `ToString()` override removed (it produced a newline-separated customer string); `ToString()` now returns the type name |
| `PrintResponse` | New `bool ManualReprintRequired`, new `PrinterStatus? PrinterStatus` |
| `PrinterStatus` | New **required** `bool SelfServiceMode` (included in equality) |
| `StornoDocument` | New model; currently not consumed by `IFiscalPrinterService` |

Object initializers that create a `PrinterStatus` (for example in tests or fakes) must now set `SelfServiceMode`.

## Events

`PrinterStateChangedEvent` gained the status:

```csharp
// Before
public sealed record PrinterStateChangedEvent(PrinterStatusType State);

// After
public sealed record PrinterStateChangedEvent(PrinterStatusType State, PrinterStatus Status);
```

Positional patterns must be updated:

```csharp
// Before
if (evt is PrinterStateChangedEvent(var state)) { /* ... */ }

// After
if (evt is PrinterStateChangedEvent(var state, var status)) { /* ... */ }
```

New event: `DocumentOutputTypeChangedEvent(DocumentOutputType OutputType)`. See [Event-Driven Architecture](Event-Driven-Architecture).

## Errors

| Change | Notes |
|---|---|
| `SubTotalMisMatchError` renamed to `SubTotalMismatchError` | `ErrorCode` stays `"SubTotalMisMatchError"`; the message now starts with "Subtotal mismatch" |
| `ClientError(IList<IError>)` | Now `ClientError(IReadOnlyList<IError>)` |
| `ErrorBase` | `Message` is now an abstract property that derived errors override. `ErrorBase` returns it when the error is read as `IError` and from `ToString()`. Custom subclasses of `ErrorBase` must override `Message`. |
| New | `AutomaticCancellationFailedError`, `ReceiptReprintNotSupportedError`, `ReceiptQrCodeRedisplayNotSupportedError` |

`IError.Message` (for example `result.Errors[0].Message`) now returns the error text for every error type; previously it returned `null`. If you worked around this by casting to the concrete type, the cast still works but is no longer needed. `CommandError`'s message now also contains the printer's response message. See [Error Handling](Error-Handling).

## Enum extension methods

The generated enum extensions (for `DiscountMode`, `OriginalDocumentType`, `PaidMode`, `ReadReportType`, `TaxDiscountMode`) now come from a newer version of the NetEscapades.EnumGenerators source generator with `MetadataSource.DisplayAttribute`. In the current version, `ToStringFast(true)` returns the printer code from the `[Display(Name = ...)]` attribute (for example `"P"` for `PaidMode.LocalCash`). If you used the generated methods to obtain printer codes, re-check those calls.

## New members

`IFiscalPrinterService`:

| Member | Purpose |
|---|---|
| `Task InitializeAsync(CancellationToken = default)` | Starts initialization |
| `ValueTask<Result> ReprintLastOutputAsync(CancellationToken = default)` | Reprints the last output (eFP) |
| `ValueTask<Result> RedisplayReceiptQrCodeAsync(CancellationToken = default)` | Shows the last receipt's QR code again (eFP) |
| `ValueTask<Result<IReadOnlyDictionary<string, object>>> ReadDiagnAsync(CancellationToken = default)` | Printer diagnostics |
| `ValueTask<Result> ClearCustomerDisplayAsync(CancellationToken = default)` | Clears the customer display |
| `ValueTask<Result<PrintResponse>> AddNonFiscalAsync(NonFiscal, CancellationToken = default)` | Adds lines and barcode to an already open non-fiscal document |
| `int GetMaxCustomPaymentCount()` | Number of configurable custom payment slots |

`IPrinterContext`: `OutputType`, `SupportsElectronicReceipts`, `OpenDrawerForCanceledDocuments`, `CanReprint`, `SetOutputType`, `SwapOutputType`, `EnableReprint`, `TryBeginInitialization`, `CompleteInitialization`, `FailInitialization`.

Other new types: `IPrinterInitializationPlugin` (namespace `CronisNext.FiscalPrinter.Plugins`), `DocumentOutputType` (`Paper = 0`, `Electronic = 1`), `DocumentOutputTypeChangedEvent`, `StornoDocument`.

If you have your own implementations or test fakes of `IFiscalPrinterService` or `IPrinterContext`, add these members.

## Registration

The registration methods of the implementations are not part of the Abstractions, but older documentation showed a call like `AddFisCatPrinter(fisCatUri: ..., eventPublisherConfiguration: ...)`. The current signature is:

```csharp
services.AddFisCatPrinter(
    eventPublisherConfiguration: sp => evt => { /* ... */ },
    configureAction: (options, sp) => options.BaseAddress = new Uri("http://127.0.0.1:15000"));
```

The address can also come from the `FisCatPrinterOptions` configuration section. The eFP implementation is registered with `AddEfpPrinter`. See [Installation & Setup](Installation-and-Setup).

## Behaviour notes

- **Output type.** `IPrinterContext.OutputType` defaults to `Electronic`. Implementations that support electronic receipts (eFP) issue sales receipts and invoices electronically unless you call `SetOutputType(DocumentOutputType.Paper)`. The legacy implementation always prints on paper.
- **Cancelled documents.** `documentCanceled: true` behaves differently per implementation: legacy AEE prints and then cancels a fiscal document; eFP returns `Ok` without contacting the printer. Check `IPrinterContext.OpenDrawerForCanceledDocuments` instead of assuming one behaviour.
- **Manual reprint.** Check `PrintResponse.ManualReprintRequired` after printing; on eFP it signals a fiscally closed document whose paper copy failed.

## Checklist

1. Retarget to `net10.0`; reference the NuGet packages.
2. Apply the renames from the [rename table](#rename-table).
3. Fix calls to `PrintInvoiceAsync`, `PrintEmptiesTicketAsync`, `PrintReturnAsync` and named `canceled:` arguments.
4. Replace `IPrinterContext.Initialize()` with `IFiscalPrinterService.InitializeAsync()`, then check `Initialized`.
5. Rewrite `StornoReceipt` construction with `Tenders` and `Items`.
6. Update `PrinterStateChangedEvent` patterns and `PrinterStatus` initializers.
7. Add the new members to your own implementations or fakes.
8. Decide on the output type (paper or electronic) and handle `ManualReprintRequired`, `ReceiptReprintNotSupportedError` and `ReceiptQrCodeRedisplayNotSupportedError`.
