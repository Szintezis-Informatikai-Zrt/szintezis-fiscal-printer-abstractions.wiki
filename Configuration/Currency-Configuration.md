# Currency Configuration

How to write the Euro rate and the custom foreign currencies to the fiscal printer. For the concepts (slots, rules, how payments use them) see [Currency Handling](Currency-Handling).

## Methods

| Method | Writes |
|---|---|
| `SetEuroRateAsync(decimal euroRate, CancellationToken)` | Euro rate (`PaidMode.ForeignCash`, F0) |
| `SetCustomForeignCurrencyAsync(IList<Currency> currencies, CancellationToken)` | Custom currencies F1–F5, replacing the whole table |
| `SetPropertiesAsync(Properties, CancellationToken)` | Limits, Euro rate (if `EuroRate` is not `null`), custom currencies and custom payment names in one call (see [System Configuration](System-Configuration)) |

All return `ValueTask<Result>`. They must be called while the **fiscal day is closed**.

## When to apply

A practical moment is right after the Z report and before the next day is opened:

```mermaid
graph LR
    A[PrintCloseDayAsync] --> B[SetEuroRateAsync / SetCustomForeignCurrencyAsync]
    B --> C[PayInReceiptAsync opens the new day]
```

Before writing, you can check the day state from the context after a status refresh:

```csharp
await printer.RefreshStatusAsync(cancellationToken);
if (context.Status?.DayOpened == true)
{
    // Close the day first, or postpone the change.
}
```

## Keeping rates in configuration

The library has no rate provider and no way to read the configured rates back, so keep them in your application configuration. An example (app-level, the section name is your choice):

```json
{
  "Currencies": {
    "EuroRate": 395.0,
    "Custom": [
      { "Name": "USD", "Rate": 360.0 },
      { "Name": "GBP", "Rate": 460.0 }
    ]
  }
}
```

```csharp
// App-level options class.
public sealed class CurrencySettings
{
    public decimal? EuroRate { get; set; }
    public List<Currency> Custom { get; set; } = [];
}

builder.Services.Configure<CurrencySettings>(builder.Configuration.GetSection("Currencies"));
```

## Applying the configuration

```csharp
public sealed class CurrencyConfigurator(
    IFiscalPrinterService printer,
    IOptions<CurrencySettings> settings,
    ILogger<CurrencyConfigurator> logger)
{
    public async Task<Result> ApplyAsync(CancellationToken cancellationToken)
    {
        var s = settings.Value;

        if (s.EuroRate is { } euroRate)
        {
            var euro = await printer.SetEuroRateAsync(euroRate, cancellationToken);
            if (euro.IsFailed) return euro;
        }

        var custom = await printer.SetCustomForeignCurrencyAsync(s.Custom, cancellationToken);
        if (custom.IsFailed)
        {
            if (custom.HasError<DayOpenedError>())
                logger.LogWarning("Currencies not written: the fiscal day is open.");
            else if (custom.HasError<TooManyCurrenciesError>())
                logger.LogWarning("At most 5 custom currencies are supported.");
            return custom;
        }

        return Result.Ok();
    }
}
```

Alternatively, set `Properties.EuroRate` and `Properties.Currencies` and call `SetPropertiesAsync`, which also writes limits and payment names.

## Errors

| Situation | Legacy AEE | eFP |
|---|---|---|
| Day is open | `DayOpenedError` | not checked by the library; a rejection by the printer is returned as a failed result |
| More than 5 custom currencies | `TooManyCurrenciesError` | first 5 are sent, the rest ignored |
| Communication / printer failure | `ClientError` wrapping the cause | `ClientError` / `CommandError` (see [Error Handling](Error-Handling)) |

## Changing or removing currencies

- To change a rate, write the complete list again with the new rate.
- To remove a currency, write the list without it. The positions of the remaining entries (and thus their `PaidMode` slots) shift, so update your payment mapping at the same time.
- To clear all custom currencies, pass an empty list. Legacy AEE clears the table and writes nothing else; eFP sends a command with no entries.

## Checklist

- Day closed before writing.
- Euro rate and custom currencies written after each Z report if your rates change daily.
- Your POS payment mapping uses the same order as the list you wrote (`CustomForeignCurrency01` = first entry).
- Values kept in your own configuration, because they cannot be read back through the service.

## Related pages

- [Currency Handling](Currency-Handling)
- [System Configuration](System-Configuration)
- [Payment Configuration](Payment-Configuration)
- [Reporting and Compliance](Reporting-and-Compliance)
