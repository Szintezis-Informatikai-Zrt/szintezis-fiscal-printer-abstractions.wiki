# Business Invoices

A simplified invoice (`DocumentType.Invoice`) is a sales document that carries customer data. It follows the same open → print flow as a [sales receipt](Sales-Receipts); the differences are the customer passed when opening, the `ProductCode` on every item, and the `InvoiceNo` in the response.

## Methods

```csharp
ValueTask<Result<PrintResponse>> PrintInvoiceOpenAsync(
    string? receiptNo, Customer customer, bool documentCanceled = false,
    CancellationToken cancellationToken = default);

ValueTask<Result<PrintResponse>> PrintInvoiceAsync(
    Invoice invoice, string? receiptNo, string? invoiceNo, bool documentCanceled = false,
    CancellationToken cancellationToken = default);

ValueTask<Result> InvoiceCancelAsync(CancellationToken cancellationToken = default);
```

| Parameter | Meaning |
|---|---|
| `receiptNo` | As for receipts: `null` or the saved `DocumentNumber` when opening; the `DocumentNumber` from the open call when printing. |
| `customer` | Customer data printed in the invoice header. |
| `invoiceNo` | The `InvoiceNo` returned by the open call (or saved from an earlier attempt). |
| `documentCanceled` | Same semantics as for receipts – see [Sales Receipts](Sales-Receipts#cancelled-documents). |

`InvoiceCancelAsync` cancels the open invoice on the printer.

## Customer data: `Customer` and `Invoice.InvoiceCustomer`

There are two customer types with the same eight `string` properties (all default to `""`): `TaxRefNum`, `CustomerName`, `PostCode`, `City`, `Address`, `StreetType`, `HouseNumber`, `Comment`.

- `Customer` is passed to `PrintInvoiceOpenAsync`. **This is the customer data that is printed** – both implementations send the customer in the open command.
- `Invoice.Customer` (type `Invoice.InvoiceCustomer`) is a `required` member of `Invoice`, so it must be set, but neither implementation reads it when printing. Fill it with the same data.

How the customer data is sent:

| | Aee | eFP |
|---|---|---|
| `TaxRefNum` | Digits are extracted; sent as tax number only if exactly 11 digits. Otherwise the original text is put into the comment as `Adószám: …` | Same rule: 11 digits → sent as the customer's tax number; otherwise the text is appended to the comment as `Adószám: …` |
| Length limits | Name 64, post code 16, city 64, address 64, street type 32, house number 32 characters (truncated) | Name 64 bytes, post code 16 characters, city 32 bytes, address + street type 128 bytes, house number 64 bytes, comment 250 characters (truncated) |
| `Comment` | Not sent (replaced by the tax number note or empty) | Sent |

## The `Invoice` model

| Property | Type | Notes |
|---|---|---|
| `Barcode` | `string` | **required** |
| `TotalAmount` | `decimal` | **required** |
| `Customer` | `Invoice.InvoiceCustomer` | **required** (see above) |
| `Items` | `List<Invoice.Item>` | |
| `Payments` | `List<Invoice.Payment>` | `required decimal Amount`, `PaidMode PaidMode` |
| `Rounding` | `decimal` | Same handling as on receipts |
| `TaxDiscounts` | `List<TaxDiscount>` | |
| `NonFiscalRows` | `List<NonFiscalLine>` | Printed with separators before the fixed footer, max 194 rows |

`Invoice.Item` has the same members as [`Receipt.Item`](Sales-Receipts#the-receipt-model) plus **`required string ProductCode`**, which both implementations send as the item number of the line.

## Example

```csharp
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.ErrorResults;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;

public sealed class InvoiceService(IFiscalPrinterService printer)
{
    public async Task<Result<PrintResponse>> PrintInvoiceAsync(
        Invoice invoice, Customer customer, string? savedDocumentNumber, string? savedInvoiceNo,
        CancellationToken ct)
    {
        var open = await printer.PrintInvoiceOpenAsync(savedDocumentNumber, customer, false, ct);
        if (open.HasError<AlreadyPrintedError>())
        {
            return Result.Ok(new PrintResponse
            {
                DocumentNumber = savedDocumentNumber,
                InvoiceNo = savedInvoiceNo,
                DocumentType = DocumentType.Invoice,
            });
        }
        if (open.IsFailed)
            return open;

        // Persist open.Value.DocumentNumber and open.Value.InvoiceNo for a retry.
        return await printer.PrintInvoiceAsync(
            invoice, open.Value.DocumentNumber, open.Value.InvoiceNo, false, ct);
    }
}
```

```csharp
var customer = new Customer
{
    TaxRefNum = "12345678-2-42",
    CustomerName = "Minta Kft.",
    PostCode = "1111",
    City = "Budapest",
    Address = "Minta",
    StreetType = "utca",
    HouseNumber = "1.",
};

var invoice = new Invoice
{
    Barcode = "2611240002400",
    TotalAmount = 12700m,
    Customer = new Invoice.InvoiceCustomer
    {
        TaxRefNum = customer.TaxRefNum,
        CustomerName = customer.CustomerName,
        PostCode = customer.PostCode,
        City = customer.City,
        Address = customer.Address,
        StreetType = customer.StreetType,
        HouseNumber = customer.HouseNumber,
    },
    Items =
    [
        new Invoice.Item
        {
            ShortName = "Nyomtatópapír A4", ProductCode = "PAP-A4-500", SalesUnitTypeCode = "csomag",
            Quantity = 5, GrossPrice = 2540m, GrossValue = 12700m, VatCode = "A",
        },
    ],
    Payments = [new Invoice.Payment { Amount = 12700m, PaidMode = PaidMode.CreditCard }],
};
```

The tax number, VAT letter and prices are example values.

## Processing

`PrintInvoiceAsync` prints exactly like `PrintReceiptAsync`: items with their discounts, optional tax discounts with subtotals, subtotal, payments, `NonFiscalRows` block, fixed footer, barcode, close. Cancelled items, `Rounding`, the footer, failure-cancellation, retry with `AlreadyPrintedError` and the eFP output type / `ManualReprintRequired` behave as described on [Sales Receipts](Sales-Receipts).

## `PrintResponse`

| Property | Value |
|---|---|
| `DocumentNumber` | `"CCCC/RRRRR"` receipt number of the invoice |
| `InvoiceNo` | Invoice number reported by the printer. eFP returns the `invoiceNo` you passed if not null, otherwise the number from the close. Aee returns the number from the close; if the close failed but the document is found completed, it returns the `receiptNo`/`invoiceNo` you passed. |
| `ApNumber` | Apparatus number |
| `DocumentType` | `DocumentType.Invoice` |
| `ManualReprintRequired`, `PrinterStatus` | eFP only |

## Implementation notes

| | Aee | eFP |
|---|---|---|
| Output | Always paper | `IPrinterContext.OutputType` (paper or electronic) |
| VAT letter check | Only `TaxDiscounts[].TaxLetter` must be `A`–`E` (`InvalidVatCodeError`) | None |
| Pre-checks at open | `DayClosedError`, `DisplayDisconnectedError`, cover/paper (`CommandError` `"E234"`/`"E224"`), `SalesOver24HoursError`; open documents are cancelled (`AutomaticCancellationFailedError` if that fails) | Open receipt is resolved as for sales receipts |
| Subtotal check | `SubTotalMismatchError` if the printer subtotal differs from `TotalAmount` | Not checked |
| `documentCanceled: true` | Invoice is printed and then cancelled; `NonFiscalRows` printed as a non-fiscal document | Open and print return `Ok` without contacting the printer |

## Related pages

- [Sales Receipts](Sales-Receipts)
- [Returns and Storno](Returns-and-Storno)
- [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)
- [Error Handling](Error-Handling)
