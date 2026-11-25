# Returns and Storno

Two fiscal documents correct earlier sales:

| | Return (`DocumentType.Return`) | Storno (`DocumentType.Storno`) |
|---|---|---|
| Model | `ReturnReceipt` | `StornoReceipt` |
| Methods | `PrintReturnOpenAsync` + `PrintReturnAsync` | `PrintStornoAsync` (single call) |
| Reference to the original document | Optional (`OriginalDocument`); without it an unreferenced return is opened | Required (`ApNumber`, `ReceiptDate`, `ReceiptNo`, `OriginalDocumentType`) |
| Reason | `string ReturnReason` | `string StornoReason` (default `"Other"`) |
| Refund | `Tenders` | `Tenders` |

Both are always printed on **paper**, on eFP as well.

## Methods

```csharp
ValueTask<Result<PrintResponse>> PrintReturnOpenAsync(
    string? receiptNo, ReturnReceipt returnReceipt, CancellationToken cancellationToken = default);

ValueTask<Result<PrintResponse>> PrintReturnAsync(
    ReturnReceipt returnReceipt, string? receiptNo, CancellationToken cancellationToken = default);

ValueTask<Result<PrintResponse>> PrintStornoAsync(
    StornoReceipt stornoReceipt, CancellationToken cancellationToken = default);
```

Note the parameter order: `PrintReturnOpenAsync(receiptNo, returnReceipt)` but `PrintReturnAsync(returnReceipt, receiptNo)`.

## Models

### `ReturnReceipt`

| Property | Type | Notes |
|---|---|---|
| `TotalAmount` | `decimal` | **required** |
| `ReturnReason` | `string` | **required** (see [Reasons](#reasons)) |
| `Customer` | `Customer` | **required**; sent in the return header |
| `OriginalDocument` | `OriginalDocument?` | Reference to the sale being returned; `null` = unreferenced return |
| `Items` | `List<ReturnReceipt.Item>` | Returned items |
| `Tenders` | `List<Tender>` | How the refund is paid (`PaidMode`, `Amount`) |
| `Rounding` | `decimal` | Used by Aee only |
| `NonFiscalRows` | `List<NonFiscalLine>` | Printed by Aee only |

`ReturnReceipt.Item`: `required ShortName`, `required SalesUnitTypeCode`, `Quantity`, `GrossPrice`, `required ProductCode`, `required VatCode`. Use positive quantities and prices; the implementations print them as return lines.

### `OriginalDocument`

| Property | Type |
|---|---|
| `APNumber` | `string`, **required** – AP number of the printer that issued the original |
| `ReceiptDate` | `DateOnly`, **required** |
| `OriginalDocumentType` | `OriginalDocumentType`, **required** – `FiscalReceipt` or `SimplifiedInvoice` |
| `ReceiptNo` | `string`, **required** – `"CCCC/RRRRR"` (closure / receipt number) |

### `StornoReceipt`

| Property | Type | Notes |
|---|---|---|
| `ApNumber` | `string` | **required** – AP number of the original document |
| `ReceiptNo` | `string` | **required** – `"CCCC/RRRRR"` |
| `ReceiptDate` | `DateOnly` | Default: today |
| `OriginalDocumentType` | `OriginalDocumentType` | Default: `FiscalReceipt` |
| `StornoReason` | `string` | Default `"Other"` |
| `Customer` | `Customer` | **required** |
| `Tenders` | `List<Tender>` | Refund payments (replaces the removed `Amount` property) |
| `Items` | `List<Invoice.Item>` | Lines being reversed (eFP only) |
| `TaxDiscounts` | `List<TaxDiscount>` | eFP only |
| `NonFiscalRows` | `List<NonFiscalLine>` | Aee only |

## Reasons

`ReturnReceipt.ReturnReason` and `StornoReceipt.StornoReason` are strings. The enums `ReturnReason` (`FaultyGoods` 1, `PurchaseCanceled` 2, `Other` 3) and `StornoReason` (`Other` 0, `PurchaseCanceled` 1, `BadInput` 2, `BadPayment` 3, `ProductOutOfStock` 4, `BadDocumentType` 5, `AbortPaying` 6, `BadCustomerData` 7, `TestPurchases` 8) define the values the printer understands. Pass the enum name, e.g. `nameof(ReturnReason.FaultyGoods)` or `StornoReason.BadInput.ToString()`, or its number.

| Input | Aee | eFP |
|---|---|---|
| Enum name (any case) or number | Used | Used |
| Empty | `Other` | `Other` |
| Any other text | `Other` | Return: text starting with `3` followed by free text is sent as is, anything else throws `ArgumentException`. Storno: text starting with `0` is sent as is, other text is sent as `Other` (`0`) followed by the text. |

## Return flow

```csharp
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;

public static async Task<Result<PrintResponse>> PrintReturnAsync(
    IFiscalPrinterService printer, CancellationToken ct)
{
    var returnReceipt = new ReturnReceipt
    {
        TotalAmount = 900m,
        ReturnReason = nameof(ReturnReason.FaultyGoods),
        Customer = new Customer { CustomerName = "Kiss Anna", PostCode = "1111", City = "Budapest" },
        OriginalDocument = new OriginalDocument
        {
            APNumber = "A12345678",
            ReceiptDate = new DateOnly(2026, 11, 20),
            OriginalDocumentType = OriginalDocumentType.FiscalReceipt,
            ReceiptNo = "0042/00017",
        },
        Items =
        [
            new ReturnReceipt.Item
            {
                ShortName = "Kenyér", SalesUnitTypeCode = "db", ProductCode = "1001",
                Quantity = 2, GrossPrice = 450m, VatCode = "B",
            },
        ],
        Tenders = [new Tender { PaidMode = PaidMode.LocalCash, Amount = 900m }],
    };

    // Use the same IFiscalPrinterService instance for both calls (required by eFP).
    var open = await printer.PrintReturnOpenAsync(null, returnReceipt, ct);
    if (open.IsFailed)
        return open;

    return await printer.PrintReturnAsync(returnReceipt, open.Value.DocumentNumber, ct);
}
```

The AP number, document number and VAT letter are example values.

### Unreferenced return

If `OriginalDocument` is `null`, `PrintReturnOpenAsync` fills it in (on the object you passed) with the printer's own AP number, today's date, `FiscalReceipt` and receipt number `"0001/00001"`.

### eFP specifics

- `PrintReturnOpenAsync(null, …)` cancels an open fiscal receipt, then opens the return and returns its `DocumentNumber`. If the printer returns no number, the call fails.
- `OriginalDocument.ReceiptNo` must have the form `"CCCC/RRRRR"`; otherwise an `ArgumentException` is thrown.
- `PrintReturnAsync(returnReceipt, documentNumber)` continues the return only if **this service instance** opened that number. `IFiscalPrinterService` is registered as transient, so keep the instance you used for the open. Otherwise it fails with "cannot be safely resumed" and sends nothing.
- `PrintReturnAsync(returnReceipt, null)` opens and prints in one call. This variant does not cancel an open receipt first, and with `OriginalDocument == null` it sends a placeholder reference instead of the printer's AP number. Prefer the two-step flow.
- `Items` must not be empty: with no items the return is opened but not closed.
- `PrintReturnOpenAsync(savedNumber, …)` never opens a new return: it fails with `AlreadyPrintedError` if the saved return was completed, otherwise with "cannot be safely resumed". A half-printed return cannot be resumed after a restart; check it and handle it manually.
- `Rounding` and `NonFiscalRows` are ignored; no footer and no barcode are printed.
- Refund amounts are sent as absolute values.

### Aee specifics

- `PrintReturnOpenAsync` performs the usual pre-checks (`DayClosedError`, `DisplayDisconnectedError`, cover/paper `CommandError` `"E234"`/`"E224"`, `SalesOver24HoursError`), cancels open documents, and ignores the `receiptNo` argument.
- If `OriginalDocument.APNumber` is the printer's own AP number, the return is opened without a fiscal reference and the original reference (`NY`/`SZ`, AP number, receipt number) is written into the customer comment.
- `PrintReturnAsync` requires an open return (`FiscalReceiptNotOpenedError`); there is no one-call variant.
- After the items, the printer subtotal must equal `Math.Abs(TotalAmount)`, otherwise the return is cancelled and `SubTotalMismatchError` is returned.
- `NonFiscalRows` are printed between separators (max 194 rows). No fixed footer and no barcode are printed.
- `Rounding < 0` with a non-cash last tender appends a `LocalCash` tender of `0` (as on [sales receipts](Sales-Receipts#rounding)); `Tenders` must not be empty in that case.
- The response's `DocumentNumber` is the `receiptNo` you pass to `PrintReturnAsync`, so pass the number returned by the open.
- If the close fails and the document cannot be confirmed as completed, the return is cancelled but the call still returns success. Confirm critical returns with `IsDocumentSuccessfullyPrintedAsync` (`DocumentReadMode.Return`), see [Reporting and Compliance](Reporting-and-Compliance).

## Storno

```csharp
var storno = new StornoReceipt
{
    ApNumber = "A12345678",
    ReceiptNo = "0042/00017",
    ReceiptDate = new DateOnly(2026, 11, 24),
    OriginalDocumentType = OriginalDocumentType.FiscalReceipt,
    StornoReason = nameof(StornoReason.BadInput),
    Customer = new Customer(),
    Tenders = [new Tender { PaidMode = PaidMode.LocalCash, Amount = 1790m }],
    Items =
    [
        new Invoice.Item
        {
            ShortName = "Kenyér", ProductCode = "1001", SalesUnitTypeCode = "db",
            Quantity = 2, GrossPrice = 450m, GrossValue = 900m, VatCode = "B",
        },
        new Invoice.Item
        {
            ShortName = "Sajt", ProductCode = "2001", SalesUnitTypeCode = "kg",
            Quantity = 0.5m, GrossPrice = 2000m, GrossValue = 1000m, VatCode = "C",
            Discounts = [new Discount { DiscountMode = DiscountMode.AmountDiscount, Amount = 110m }],
        },
    ],
};

var result = await printer.PrintStornoAsync(storno, ct);
if (result.IsFailed)
{
    // inspect result.Errors
}
```

### eFP

- Cancels an open fiscal receipt, then sends the storno header (original AP number, date, document type, receipt number, reason, customer).
- Prints the non-cancelled `Items` (absolute values, as return lines) with their discounts; if `TaxDiscounts` exist, a subtotal and the tax discounts.
- Closes with `Tenders` (absolute amounts). `NonFiscalRows` are ignored.

### Aee

- `ApNumber` must equal the printer's AP number, otherwise `BadAPNumberError`: the original must have been issued by the same printer.
- `ReceiptNo` must be exactly 10 characters with `/` at position 5 (`"CCCC/RRRRR"`), otherwise `BadReceiptNoError`; non-numeric parts give `ReceiptNumberError`.
- Usual pre-checks (`DayClosedError`, `DisplayDisconnectedError`, cover/paper, `SalesOver24HoursError`); open documents are cancelled first (`AutomaticCancellationFailedError` if that fails).
- `NonFiscalRows` (max 194, with separators) are sent before the storno document is opened.
- The storno is printed from the header and `Tenders`; `Items` and `TaxDiscounts` are not used.

## Customer data on returns and storno

Both implementations send a tax number only if `Customer.TaxRefNum` contains exactly 11 digits **and** the original document is a `SimplifiedInvoice`. Otherwise a non-empty `TaxRefNum` is written into the comment as `Adószám: …`.

## Paper and cover errors at close (eFP)

For returns and storno, eFP treats the close errors `F224` (paper) and `F234` (cover) as **fiscally completed**: the call returns `Ok` with `ManualReprintRequired = true` and `PrinterStatus.PaperError` / `PrinterCover` set. Do not print the document again; reprint the paper copy instead (see [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)). Any other close error is returned as a failure.

## `PrintResponse`

| Property | Return | Storno |
|---|---|---|
| `DocumentNumber` | `"CCCC/RRRRR"` of the return | `"CCCC/RRRRR"` of the storno |
| `ApNumber` | AP number | AP number |
| `InvoiceNo` | eFP: set when the original is a `SimplifiedInvoice` | eFP: same |
| `DocumentType` | `Return` | `Storno` |
| `ManualReprintRequired`, `PrinterStatus` | eFP only | eFP only |

## Related pages

- [Sales Receipts](Sales-Receipts)
- [Business Invoices](Business-Invoices)
- [Empties Tickets](Empties-Tickets)
- [Reporting and Compliance](Reporting-and-Compliance)
- [Error Handling](Error-Handling)
