# Currency Handling

The fiscal printer works in the local currency (HUF). Besides that it can accept cash in the **Euro** and in up to **five custom foreign currencies**. This page explains what the library supports; the step-by-step setup is on [Currency Configuration](Currency-Configuration).

## Overview

| Currency | `PaidMode` | Code | Rate set with |
|---|---|---|---|
| Local currency (HUF) | `LocalCash` | `P` | – |
| Euro | `ForeignCash` | `F0` | `SetEuroRateAsync(decimal)` or `Properties.EuroRate` |
| Custom currency 1–5 | `CustomForeignCurrency01` … `CustomForeignCurrency05` | `F1` … `F5` | `SetCustomForeignCurrencyAsync(IList<Currency>)` or `Properties.Currencies` |

All amounts in the models (`Receipt.TotalAmount`, item prices, etc.) are local-currency amounts. Only a payment or tender with a foreign-currency `PaidMode` refers to a foreign currency.

## The `Currency` model

```csharp
public sealed class Currency
{
    public string? Name { get; set; }   // short currency code, e.g. "USD"
    public decimal Rate { get; set; }   // local currency per 1 unit, e.g. 360 (HUF per USD)
}
```

The position in the list determines the slot: the first entry becomes `CustomForeignCurrency01` (F1), the second `CustomForeignCurrency02` (F2), and so on.

```csharp
IList<Currency> currencies =
[
    new Currency { Name = "USD", Rate = 360m },   // F1 -> PaidMode.CustomForeignCurrency01
    new Currency { Name = "GBP", Rate = 460m },   // F2 -> PaidMode.CustomForeignCurrency02
];
```

The rates above are illustrative; use your official or business rates.

## Rules

- **Day must be closed.** Rates can only be changed while the fiscal day is closed. Legacy AEE returns `DayOpenedError`; on eFP the printer decides whether to accept the command.
- **At most five custom currencies.**
  - Legacy AEE: more than 5 entries → `TooManyCurrenciesError` (from both `SetCustomForeignCurrencyAsync` and `SetPropertiesAsync`), nothing is written for the currencies.
  - eFP: only the first 5 entries are sent; extra entries are ignored silently.
- **Each write replaces the whole list.** Legacy AEE first clears the custom-currency table and then writes the new list; eFP sends the full list in one command. To keep a currency, include it every time.
- **Names and rates are not validated by the services.** Use short codes (three letters such as `"USD"`) and positive rates; anything the printer does not accept comes back as a failed result.
- **Euro rate is written only when it changed** on legacy AEE (the current value is read first); eFP always sends it.

## Reading the configuration back

`IFiscalPrinterService` has **no** method that reads the Euro rate or the custom-currency table back from the printer. Keep the configured values in your own application configuration and re-apply them when needed (see [Currency Configuration](Currency-Configuration)).

## Taking foreign-currency payments

Use the matching `PaidMode` on a payment or tender:

```csharp
receipt.Payments.Add(new Receipt.Payment { PaidMode = PaidMode.ForeignCash, Amount = 20m });
```

The library sends the amount unchanged and performs **no conversion**. The printer applies the configured rate. According to the Abstractions documentation, the `Amount` of a foreign-currency payment or tender is given in that foreign currency. Make sure your POS and the printer agree on this before going live (test with your printer).

If you show the local-currency equivalent to the customer, calculate it in your application:

```csharp
// App-level helper, not part of the library.
static decimal ToLocal(decimal foreignAmount, decimal rate) =>
    Math.Round(foreignAmount * rate, 0, MidpointRounding.AwayFromZero);
```

## Foreign currencies in cash operations

Foreign-currency `PaidMode`s are also valid in `Tender`s for pay-in, pay-out, `ReOpenDayAsync`, returns and storno. When `PayInReceiptAsync` opens the day, foreign-currency tenders are summed per `PaidMode` together with local cash (see [Payment Methods](Payment-Methods)). `ReadXDataAsync` returns the per-payment totals including foreign currencies.

On legacy AEE, `ForeignCash` and `CustomForeignCurrency01`–`05` count as **cash** modes for `Rounding` handling (see [Payment Methods](Payment-Methods)).

## Related pages

- [Currency Configuration](Currency-Configuration)
- [Payment Methods](Payment-Methods)
- [System Configuration](System-Configuration)
- [Cash Operations](Cash-Operations)
