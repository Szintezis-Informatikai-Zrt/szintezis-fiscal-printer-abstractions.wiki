# Payment Processing

This page explains how payments are passed to the printer on each document type, and what the implementations do with them. The library does **not** validate, convert or balance payments itself. Payment lines are sent to the printer, and the printer's own firmware decides how to handle them (change, currency conversion, limits). The only payment-related logic in the library is described below.

For the list of payment methods (`PaidMode`) see [Payment Methods](Payment-Methods). For currencies see [Currency Handling](Currency-Handling) and [Currency Configuration](Currency-Configuration). For custom payment names see [Payment Configuration](Payment-Configuration).

## Payment models

| Model | Used by | Members |
|---|---|---|
| `Receipt.Payment` | `Receipt.Payments` | `required decimal Amount`, `PaidMode PaidMode` |
| `Invoice.Payment` | `Invoice.Payments` | `required decimal Amount`, `PaidMode PaidMode` |
| `Tender` | `ReturnReceipt.Tenders`, `StornoReceipt.Tenders`, `OtherPayIn/OtherPayOut.Tenders`, `PayInReceiptAsync`, `PayOutReceiptAsync`, `ReOpenDayAsync` | `PaidMode PaidMode`, `decimal Amount` |

All are in namespace `CronisNext.FiscalPrinter.Models`. `PaidMode` (namespace `CronisNext.FiscalPrinter.Enums`) defaults to `LocalCash` (the first enum value).

According to the XML documentation of `Receipt.Payment.Amount`, for a foreign-currency payment the amount is given in **foreign currency units**, and the printer converts it using its configured rate (`SetEuroRateAsync`, `SetCustomForeignCurrencyAsync`).

## Where payments go, per document

| Document | Method | Payments taken from |
|---|---|---|
| Sales receipt | `PrintReceiptAsync(receipt, receiptNo, documentCanceled, ct)` | `receipt.Payments` |
| Simplified invoice | `PrintInvoiceAsync(invoice, receiptNo, invoiceNo, documentCanceled, ct)` | `invoice.Payments` |
| Return | `PrintReturnAsync(returnReceipt, receiptNo, ct)` | `returnReceipt.Tenders` (sent when the return is closed) |
| Storno | `PrintStornoAsync(stornoReceipt, ct)` | `stornoReceipt.Tenders` |
| Empties ticket | `PrintEmptiesTicketAsync(ticket, receiptNo, ct)` | no payment list. On eFP the refund is paid as `LocalCash` of `Math.Abs(ticket.TotalAmount)` |
| Pay-in / pay-out | `PayInReceiptAsync`, `PayOutReceiptAsync`, `OtherPayInReceiptAsync`, `OtherPayOutReceiptAsync` | the tenders passed in |
| Payment type change | `PrintChangePaymentReceiptCommandAsync(ChangePayment)` | `FromPayment` → `ToPayment`, `Amount` |

On sales receipts and invoices the payment lines are sent **after the subtotal**, one command per entry, in list order. If a payment line is rejected, the open receipt is cancelled on the printer and the call fails with the printer's errors.

## Example: mixed payment on a receipt

```csharp
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.Models;

var receipt = new Receipt
{
    Barcode = "R-000123",
    TotalAmount = 2500m,
    Items =
    [
        new Receipt.Item
        {
            ShortName = "Coffee beans 500g",
            SalesUnitTypeCode = "db",
            Quantity = 1,
            GrossPrice = 2500m,
            GrossValue = 2500m,
            VatCode = "C",          // VAT letter as configured in the printer
        },
    ],
    Payments =
    [
        new Receipt.Payment { PaidMode = PaidMode.CreditCard, Amount = 2000m },
        new Receipt.Payment { PaidMode = PaidMode.LocalCash,  Amount = 500m },
    ],
};

var open = await printer.PrintReceiptOpenAsync(receiptNo: null, cancellationToken: ct);
if (open.IsFailed) return;

var printed = await printer.PrintReceiptAsync(receipt, open.Value.DocumentNumber, cancellationToken: ct);
if (printed.IsFailed)
{
    // Handle errors; see Error-Handling
}
```

See [Sales Receipts](Sales-Receipts) for the full open/print/retry flow.

## Overpayment and change

The library does **not** calculate change. It sends the payment lines exactly as given. Whether an overpayment is accepted, and how change is printed, is up to the printer firmware. Show the change to the customer with `DisplayPaymentBackAsync` (see [Customer Display](Customer-Display)). You calculate that value in your application.

## Totals check and Rounding

`Receipt`, `Invoice` and `ReturnReceipt` have a `decimal Rounding` property. Your application calculates it. A typical POS computes it as *payments total − gross total − change* (cash rounding difference). What the implementations do with it:

| | Legacy Aee | eFP |
|---|---|---|
| `Rounding < 0` and the **last** payment/tender is not a cash mode | Appends a `LocalCash` payment of `0` before sending the payments (receipts, invoices, returns) | `Rounding` is ignored |
| Subtotal check | After the items, the printer subtotal must equal `TotalAmount` (absolute value for returns). Otherwise the receipt is cancelled and the call fails with `SubTotalMismatchError(expected, actual)` | No check |

On the legacy implementation the cash modes are `LocalCash`, `ForeignCash` and `CustomForeignCurrency01`–`05`. For receipts and invoices, the zero cash payment is added to the **`Payments` list of the object you passed in**. Keep this in mind if you reuse the same object for a retry.

## Foreign currency payments

Use `PaidMode.ForeignCash` (Euro, code `F0`) or `PaidMode.CustomForeignCurrency01`–`05` (`F1`–`F5`). The rates and names must be configured on the printer while the fiscal day is closed (see [Currency Configuration](Currency-Configuration)).

```csharp
Payments =
[
    new Receipt.Payment { PaidMode = PaidMode.ForeignCash, Amount = 5m },    // 5 EUR
    new Receipt.Payment { PaidMode = PaidMode.LocalCash,   Amount = 520m },  // remainder in HUF
],
```

The library does not convert amounts. Calculate the remaining HUF amount from the rate you configured on the printer.

## Custom and other payments

- `PaidMode.OtherPayment01`–`08` (`O1`–`O8`) and `PaidMode.CustomPayment01`–`08` (`U1`–`U8`) are passed through like any other mode.
- Custom payment slot `U1` (`CustomPayment01`) is reserved for `"AFR"`. Configurable names go into `U2`–`U8`. `GetMaxCustomPaymentCount()` returns `7` in both implementations.
- Write names with `WriteCustomPaymentNameAsync` / `SetPropertiesAsync` and read them back with `ReadCustomPaymentNameAsync`. Validation differs per implementation; see [Payment Configuration](Payment-Configuration).

## Returns and storno

Returns and storno use `Tender` lists. On both implementations the tenders are sent with the closing of the document (on the legacy implementation the storno tenders are sent when the storno is opened).

```csharp
var returnReceipt = new ReturnReceipt
{
    TotalAmount = 2500m,
    ReturnReason = "Faulty goods",
    Customer = new Customer(),
    Items =
    [
        new ReturnReceipt.Item
        {
            ShortName = "Coffee beans 500g",
            SalesUnitTypeCode = "db",
            Quantity = 1,
            GrossPrice = 2500m,
            ProductCode = "1001",
            VatCode = "C",
        },
    ],
    Tenders = [new Tender { PaidMode = PaidMode.LocalCash, Amount = 2500m }],
};

var opened = await printer.PrintReturnOpenAsync(receiptNo: null, returnReceipt, ct);
if (opened.IsFailed) return;

// The tenders are sent when the return is closed
var result = await printer.PrintReturnAsync(returnReceipt, opened.Value.DocumentNumber, ct);
```

See [Returns and Storno](Returns-and-Storno) for the referenced/unreferenced variants and the storno model.

## Card payments when opening the day

`PayInReceiptAsync(tenders, note)` checks whether the fiscal day is open. If it is **closed**, both implementations open the day instead of printing a pay-in:

1. Non-card tenders are grouped by `PaidMode` (amounts summed) and used as the opening amounts. If there are none, a `LocalCash` amount of `0` is used.
2. The day is opened with those amounts.
3. If there were `CreditCard` tenders, they are then paid in with a separate pay-in.

The returned `string` is the data the printer returned for the opening (or for the card pay-in on eFP when card tenders were present).

```csharp
var opened = await printer.PayInReceiptAsync(
[
    new Tender { PaidMode = PaidMode.LocalCash,  Amount = 20000m },
    new Tender { PaidMode = PaidMode.CreditCard, Amount = 0m },
], note: null, ct);
```

`ReOpenDayAsync(tenders)` behaves differently:

- **Legacy Aee:** fails with `DayClosedError` if the day is not open. Otherwise it prints the Z report (`PrintCloseDayAsync`) and opens the day again, using the same card/non-card split as above.
- **eFP:** sends the printer's open-fiscal-day command with the tenders exactly as given (no grouping, no card split).

See [Cash Operations](Cash-Operations) for pay-in/pay-out and payment type changes.

## Implementation notes

| | Legacy Aee | eFP |
|---|---|---|
| `Rounding` | used (zero cash payment rule) | ignored |
| Subtotal vs `TotalAmount` check | yes, `SubTotalMismatchError` | no |
| Failure while sending payments | receipt cancelled, error returned | receipt cancelled, error returned |
| Day closed on `PayInReceiptAsync` | opens day, card tenders paid in separately | same |
| `ReOpenDayAsync` | Z report + open day | open-day command only |
| Pay-in / pay-out output | paper | `EfpPrinterOptions.PaymentMovementReceiptOutputType` |

## Related pages

- [Payment Methods](Payment-Methods)
- [Currency Handling](Currency-Handling)
- [Payment Configuration](Payment-Configuration)
- [Sales Receipts](Sales-Receipts)
- [Business Invoices](Business-Invoices)
- [Returns and Storno](Returns-and-Storno)
- [Cash Operations](Cash-Operations)
