# Sales Receipts

A sales receipt (`DocumentType.Normal`) is printed in two steps: **open** a fiscal receipt, then **print** the complete `Receipt` (items, discounts, payments, footer, barcode) and close it. Both calls return a `PrintResponse`.

```mermaid
graph TD
    A[PrintReceiptOpenAsync] -->|Ok: DocumentNumber| B[PrintReceiptAsync]
    A -->|AlreadyPrintedError| D[Treat as already done]
    A -->|other error| E[Handle error]
    B -->|Ok| C[Document completed]
    B -->|error| F[Retry the whole flow with the saved DocumentNumber]
```

## Methods

```csharp
ValueTask<Result<PrintResponse>> PrintReceiptOpenAsync(
    string? receiptNo, bool documentCanceled = false, CancellationToken cancellationToken = default);

ValueTask<Result<PrintResponse>> PrintReceiptAsync(
    Receipt receipt, string? receiptNo, bool documentCanceled = false, CancellationToken cancellationToken = default);

ValueTask<Result> ReceiptCancelAsync(CancellationToken cancellationToken = default);
```

| Parameter | Meaning |
|---|---|
| `receiptNo` (open) | `null` for a new sale. On a retry, the `DocumentNumber` saved from the previous attempt; the implementation uses it to detect that the document was in fact completed (`AlreadyPrintedError`). |
| `receiptNo` (print) | The `DocumentNumber` returned by the open call. |
| `documentCanceled` | The sale is being cancelled. Behaviour differs per implementation (see [Cancelled documents](#cancelled-documents)). |

`ReceiptCancelAsync` cancels the currently open fiscal receipt on the printer.

## The `Receipt` model

Namespace `CronisNext.FiscalPrinter.Models`.

| Property | Type | Notes |
|---|---|---|
| `Barcode` | `string` | **required**. Printed as a barcode at the end of the receipt. |
| `TotalAmount` | `decimal` | **required**. Expected receipt total after discounts. |
| `Items` | `List<Receipt.Item>` | Sold items. |
| `Payments` | `List<Receipt.Payment>` | Payments, in the order they are sent. |
| `Rounding` | `decimal` | Cash-rounding difference of the sale (see [Rounding](#rounding)). |
| `TaxDiscounts` | `List<TaxDiscount>` | Discounts/surcharges applied per VAT letter on the subtotal. |
| `NonFiscalRows` | `List<NonFiscalLine>` | Free text printed after the payments (see [Footer](#non-fiscal-rows-and-the-printed-footer)). |

`Receipt.Item`

| Property | Type | Notes |
|---|---|---|
| `ShortName` | `string` | **required**. Item name. |
| `SalesUnitTypeCode` | `string` | **required**. Unit text, e.g. `"kg"`. Both implementations send `"db"` / `"darab"` (any case) as an empty unit, i.e. pieces. |
| `Precision` | `int` | Decimal places of the quantity (for your own formatting; not sent to the printer). |
| `Quantity` | `decimal` | Quantity sold. |
| `GrossPrice` | `decimal` | Unit gross price. |
| `GrossValue` | `decimal` | Line gross value. Not sent; the printer computes the line from price and quantity. |
| `VatCode` | `string` | **required**. VAT letter as configured in the printer. |
| `Cancelled` | `bool` | Voided line (see [Cancelled items](#cancelled-items)). |
| `Discounts` | `List<Discount>` | Discounts/surcharges applied right after this item. |

`Receipt.Payment`: `required decimal Amount`, `PaidMode PaidMode` (see [Payment Methods](Payment-Methods)).

### Discounts (`Discount`, `DiscountMode`)

| Property | Type |
|---|---|
| `DiscountMode` | `DiscountMode`: `AmountDiscount`, `AmountSurcharge`, `PercentageDiscount`, `PercentageSurcharge` |
| `Amount` | `decimal` – money amount, or the percentage for the percentage modes |
| `OriginalValue` | `decimal` |
| `IsPercentage` | `bool` |
| `Comment` | `string?` – text printed with the discount |

Both implementations send `DiscountMode`, `Amount` and `Comment`. The legacy Aee implementation also prints `OriginalValue` followed by `%` in the discount text when `IsPercentage` is `true`; eFP ignores `IsPercentage` and `OriginalValue`.

### Tax discounts (`TaxDiscount`, `TaxDiscountMode`)

| Property | Type |
|---|---|
| `TaxDiscountMode` | `TaxAmountDiscount`, `TaxAmountSurcharge`, `TaxPercentageDiscount`, `TaxPercentageSurcharge` |
| `Amount`, `OriginalValue`, `IsPercentage`, `Comment` | as for `Discount` |
| `TaxLetter` | `string`, **required** – the VAT letter the discount applies to |
| `Collector` | `string?`, default `"00"` – Aee sends it (empty becomes `"00"`); eFP does not send it |

When `TaxDiscounts` is not empty, both implementations print a subtotal, then the tax discounts, then the final subtotal.

## Example

```csharp
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.ErrorResults;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;

public sealed class SaleService(IFiscalPrinterService printer)
{
    public async Task<Result<PrintResponse>> PrintSaleAsync(
        Receipt receipt, string? savedDocumentNumber, CancellationToken ct)
    {
        // savedDocumentNumber is null for a new sale, or the number saved by a previous failed attempt.
        var open = await printer.PrintReceiptOpenAsync(savedDocumentNumber, false, ct);
        if (open.HasError<AlreadyPrintedError>())
        {
            // The previous attempt was completed on the printer: do not print it again.
            return Result.Ok(new PrintResponse
            {
                DocumentNumber = savedDocumentNumber,
                DocumentType = DocumentType.Normal,
            });
        }
        if (open.IsFailed)
            return open;

        var documentNumber = open.Value.DocumentNumber;
        // Persist documentNumber here so a retry after a crash can pass it to PrintReceiptOpenAsync.

        var printed = await printer.PrintReceiptAsync(receipt, documentNumber, false, ct);
        if (printed.IsFailed)
            return printed; // retry later by calling PrintSaleAsync with documentNumber

        if (printed.Value.ManualReprintRequired)
        {
            // eFP only: paper or cover problem at close - see Electronic-Receipts-and-Reprint.
        }

        return printed;
    }
}
```

Building the receipt:

```csharp
var receipt = new Receipt
{
    Barcode = "2611240001700",
    TotalAmount = 1790m,
    Items =
    [
        new Receipt.Item
        {
            ShortName = "Kenyér", SalesUnitTypeCode = "db",
            Precision = 0, Quantity = 2, GrossPrice = 450m, GrossValue = 900m, VatCode = "B",
        },
        new Receipt.Item
        {
            ShortName = "Sajt", SalesUnitTypeCode = "kg",
            Precision = 3, Quantity = 0.5m, GrossPrice = 2000m, GrossValue = 1000m, VatCode = "C",
            Discounts =
            [
                new Discount { DiscountMode = DiscountMode.AmountDiscount, Amount = 110m, Comment = "Akció" },
            ],
        },
    ],
    Payments = [new Receipt.Payment { Amount = 1790m, PaidMode = PaidMode.LocalCash }],
    NonFiscalRows = [new NonFiscalLine { Line = "Hűségpontok: 17", Style = NonFiscalStyle.AlignCenter }],
};
```

VAT letters and amounts above are examples only; use the letters configured in your printer.

## Processing order

Both implementations print in this order: items (each followed by its `Discounts`) → if `TaxDiscounts` exist: subtotal, tax discounts → subtotal → payments → `NonFiscalRows` block → fixed footer → `Barcode` → close.

If any step before the close fails, the open receipt is cancelled on the printer and the errors are returned.

### Cancelled items

- **eFP**: items with `Cancelled == true` are skipped.
- **Aee**: `Cancelled` is not evaluated; every entry of `Items` is sent. Remove voided lines yourself if you target Aee.

### Rounding

- **Aee**: if `Rounding < 0` and the last payment is not a cash mode (`LocalCash`, `ForeignCash`, `CustomForeignCurrency01`–`05`), a `LocalCash` payment of `0` is appended to the `Payments` list of the object you passed, before payments are sent.
- **eFP**: `Rounding` is not used.

### Non-fiscal rows and the printed footer

If `NonFiscalRows` is not empty, both implementations print a 40-character dash separator, at most **194** rows, and another separator. Afterwards a fixed, centered footer is always printed:

```
KÖSZÖNJÜK A VÁSÁRLÁST!
JÖJJÖN EL ÚJRA!
SZINTÉZIS INFORMATIKAI ZRT.
WWW.SZINTEZIS.HU
```

The footer is not configurable. Line styles are described on [Non-Fiscal Documents](Non-Fiscal-Documents).

## Retry and `AlreadyPrintedError`

Always keep the `DocumentNumber` returned by `PrintReceiptOpenAsync` until the sale is confirmed. If printing fails (timeout, power loss, paper out), repeat the whole flow and pass that number to `PrintReceiptOpenAsync`:

- **Aee**: any open fiscal or non-fiscal document is cancelled first; then, if the saved number refers to a successfully printed sale, the open fails with `AlreadyPrintedError`. Also, if the close in `PrintReceiptAsync` fails but the passed `receiptNo` is found as completed on the printer, the call returns success.
- **eFP**: a fiscal receipt that is still open is closed if it was interrupted, otherwise cancelled. Then the saved number is looked up; if that document is completed, the open fails with `AlreadyPrintedError`, otherwise a new receipt is opened. Cancelling an open eFP receipt creates no fiscal discrepancy, so replaying the whole document is the intended recovery.

`AlreadyPrintedError` means "the sale already exists" – treat it as success and do not print again.

## Cancelled documents

`documentCanceled` is passed when the sale must end as a cancelled document.

| | Aee | eFP |
|---|---|---|
| `PrintReceiptOpenAsync(..., documentCanceled: true)` | Opens a receipt normally | Returns `Ok` immediately, nothing is sent to the printer |
| `PrintReceiptAsync(..., documentCanceled: true)` | Prints items, payments, footer and barcode, then **cancels** the receipt instead of closing it; `NonFiscalRows` (with separators) are then printed as a separate non-fiscal document | Returns `Ok` immediately; no fiscal document is produced |
| `IPrinterContext.OpenDrawerForCanceledDocuments` | `true` | `false` |

`OpenDrawerForCanceledDocuments` tells the application whether to open the cash drawer after a cancelled sale (see [Cash Operations](Cash-Operations)).

## Output type (eFP)

On eFP the receipt is opened with the current `IPrinterContext.OutputType` (`DocumentOutputType.Paper` or `Electronic`). After the close the response contains:

- `PrinterStatus` – the status read at close (also pushed into the context),
- `ManualReprintRequired` – `true` when the output was **paper** and the printer reported a paper or cover problem at close. The sale is fiscally complete; the customer copy must be reprinted manually.

Aee always prints on paper, never sets `ManualReprintRequired`, and leaves `PrinterStatus` null. See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint).

## `PrintResponse`

| Property | Value |
|---|---|
| `DocumentNumber` | `"CCCC/RRRRR"` (closure / receipt number). eFP returns the `receiptNo` you passed if not null, otherwise the number from the close; Aee returns the number reported by the printer at close. |
| `ApNumber` | Apparatus (AP) number of the printer. |
| `DocumentType` | `DocumentType.Normal` |
| `ManualReprintRequired`, `PrinterStatus` | eFP only (see above). |

## Implementation notes

| Check | Aee | eFP |
|---|---|---|
| VAT letters | Item `VatCode` and `TaxLetter` must be `A`–`E`, else `InvalidVatCodeError` | Not validated by the library |
| Fiscal day closed | `DayClosedError` (open and print) | Reported by the printer |
| Display disconnected (not self-service) | `DisplayDisconnectedError` | `DisplayDisconnectedError` |
| Cover open / paper problem before printing | `ClientError` with `CommandError` `"E234"` / `"E224"` | Reported by the printer |
| Day open for more than 24 h | `SalesOver24HoursError` | Reported by the printer |
| Print without open receipt | `FiscalReceiptNotOpenedError` | Reported by the printer |
| Non-fiscal document open at print | `NonFiscalReceiptOpenedError` | – |
| Open receipt cannot be cancelled at open | `AutomaticCancellationFailedError` | Errors of the cancel command |
| Printer subtotal differs from `TotalAmount` | Receipt cancelled, `SubTotalMismatchError` | Not checked |

Use `result.HasError<T>()` – errors are often nested inside `ClientError`. See [Error Handling](Error-Handling).

## Related pages

- [Business Invoices](Business-Invoices)
- [Payment Methods](Payment-Methods)
- [Non-Fiscal Documents](Non-Fiscal-Documents)
- [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)
- [Error Handling](Error-Handling)
- [API Reference](API-Reference)
