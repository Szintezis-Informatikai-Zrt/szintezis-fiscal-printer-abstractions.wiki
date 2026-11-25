# Payment Methods

Every payment, tender and cash movement is identified by a `PaidMode` value (namespace `CronisNext.FiscalPrinter.Enums`). This page lists the payment modes, shows where they are used, and describes what the implementations do with them.

## `PaidMode` values

`PaidMode` has 24 values. Each carries a `[Display(Name = ...)]` code; that code is what is sent to the fiscal printer.

| Group | Values | Printer codes |
|---|---|---|
| Local cash | `LocalCash` | `P` |
| Card | `CreditCard` | `N` |
| Euro cash | `ForeignCash` | `F0` |
| Custom foreign currencies | `CustomForeignCurrency01` … `CustomForeignCurrency05` | `F1` … `F5` |
| Other payments | `OtherPayment01` … `OtherPayment08` | `O1` … `O8` |
| Custom (named) payments | `CustomPayment01` … `CustomPayment08` | `U1` … `U8` |

Notes:

- `ForeignCash` is the Euro; its rate is set with `SetEuroRateAsync` or `Properties.EuroRate`.
- `CustomForeignCurrency01`–`05` are the custom currencies in the order they were written with `SetCustomForeignCurrencyAsync` / `Properties.Currencies`. See [Currency Handling](Currency-Handling).
- `CustomPayment01`–`08` get their names from `WriteCustomPaymentNameAsync` / `Properties.CustomPaymentNames`. **`CustomPayment01` (U1) is reserved and must be named `"AFR"`**, so 7 slots (U2–U8) are configurable; `GetMaxCustomPaymentCount()` returns `7` on both implementations. See [Payment Configuration](Payment-Configuration).
- `OtherPayment01`–`08` are fixed payment slots of the printer; the library does not configure their names.

## Where payment modes are used

| Type | Used by | Shape |
|---|---|---|
| `Receipt.Payment` | `Receipt.Payments` | `required decimal Amount`, `PaidMode PaidMode` |
| `Invoice.Payment` | `Invoice.Payments` | same as `Receipt.Payment` |
| `Tender` | `ReturnReceipt.Tenders`, `StornoReceipt.Tenders`, `PayInReceiptAsync`, `PayOutReceiptAsync`, `OtherPayIn.Tenders`, `OtherPayOut.Tenders`, `ReOpenDayAsync` | `PaidMode PaidMode`, `decimal Amount` |
| `ChangePayment` | `PrintChangePaymentReceiptCommandAsync` | `FromPayment`, `ToPayment`, `required decimal Amount`, `Note` |
| `PaymentResponse` | result of `ReadXDataAsync` | `required string Name`, `required decimal Amount`, `PaidMode? PaidMode` |

Sales documents (receipts, invoices) use the nested `Payment` classes; everything else uses `Tender`.

```csharp
var receipt = new Receipt
{
    Barcode = "1234567890",
    TotalAmount = 12500m,
    Items =
    [
        new Receipt.Item
        {
            ShortName = "Coffee beans 1kg",
            SalesUnitTypeCode = "DB",
            Quantity = 1,
            GrossPrice = 12500m,
            GrossValue = 12500m,
            VatCode = "A",
        },
    ],
    Payments =
    [
        new Receipt.Payment { PaidMode = PaidMode.CreditCard, Amount = 10000m },
        new Receipt.Payment { PaidMode = PaidMode.LocalCash, Amount = 2500m },
    ],
};
```

## How payments are sent

Both implementations send the payments **in list order**, after the items, discounts and subtotal, as one payment command per entry, with the amount exactly as given. The library performs **no change calculation and no currency conversion**; whether an amount above the total is accepted and how change is printed is decided by the printer.

If a payment command fails, the open document is cancelled on the printer and the error is returned (see [Fundamental Concepts](Fundamental-Concepts)).

| | Legacy AEE | eFP |
|---|---|---|
| Subtotal check | Before payments, the printer subtotal is compared with `TotalAmount`; a difference cancels the document and returns `SubTotalMismatchError(expected, actual)` (receipts, invoices, empties tickets, returns) | No comparison |
| `Rounding` | If `Rounding < 0` and the **last** payment is not a cash mode, a `LocalCash` payment of `0` is appended (receipts, invoices, returns). Cash modes are `LocalCash`, `ForeignCash` and `CustomForeignCurrency01`–`05`. | Not used |

> On the legacy implementation the zero `LocalCash` entry is appended to the `Payments` list of the `Receipt` / `Invoice` object you passed in. Build a fresh object (or remove that entry) before retrying with the same instance.

## Opening the day with tenders

When `PayInReceiptAsync` opens the fiscal day (day closed), both implementations:

1. sum the non-`CreditCard` tenders per `PaidMode` and use them as the opening amount (a single `LocalCash` `0` if none),
2. then pay in the `CreditCard` tenders with a separate pay-in.

When the day is already open, `PayInReceiptAsync` prints an ordinary pay-in with the tenders. See [Cash Operations](Cash-Operations).

## Moving amounts between payment modes

`PrintChangePaymentReceiptCommandAsync` records that an amount moved from one payment mode to another (for example, a card payment corrected to cash). It returns a `PrintResponse` with `DocumentType.Cash`.

```csharp
var result = await printer.PrintChangePaymentReceiptCommandAsync(new ChangePayment
{
    FromPayment = PaidMode.CreditCard,
    ToPayment = PaidMode.LocalCash,
    Amount = 2500m,
    Note = "Card terminal offline",
}, cancellationToken);
```

## Reading drawer totals

`ReadXDataAsync()` returns the per-payment totals the printer currently holds, as `List<PaymentResponse>`. `PaidMode` may be `null` for entries that cannot be mapped to a `PaidMode` value.

```csharp
var totals = await printer.ReadXDataAsync(cancellationToken);
if (totals.IsSuccess)
    foreach (var t in totals.Value)
        Console.WriteLine($"{t.Name}: {t.Amount} ({t.PaidMode?.ToString() ?? "n/a"})");
```

## Mapping your own payment types

The library does not know your POS payment types. A typical host keeps a mapping in its own configuration, for example:

```csharp
// App-level mapping, not part of the library.
static PaidMode ToPaidMode(string posPaymentType) => posPaymentType switch
{
    "cash"     => PaidMode.LocalCash,
    "card"     => PaidMode.CreditCard,
    "eur"      => PaidMode.ForeignCash,
    "voucher"  => PaidMode.CustomPayment02,   // U2, named via WriteCustomPaymentNameAsync
    _ => throw new ArgumentOutOfRangeException(nameof(posPaymentType)),
};
```

For custom payments, the slot follows the position of the name in the list written to the printer: index 0 is U1 (`"AFR"`), index 1 is U2, and so on. See [Payment Configuration](Payment-Configuration).

## Related pages

- [Currency Handling](Currency-Handling)
- [Payment Configuration](Payment-Configuration)
- [Payment Processing](Payment-Processing)
- [Cash Operations](Cash-Operations)
- [Sales Receipts](Sales-Receipts)
