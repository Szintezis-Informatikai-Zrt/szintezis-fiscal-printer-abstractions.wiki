# System Configuration

The fiscal printer stores a small set of operational settings: the maximum receipt and invoice totals, the Euro rate, up to five custom foreign currencies and the custom payment names. This page covers the `Properties` model, `SetPropertiesAsync`, the individual setters, and what can be read back.

Connection settings (printer address, output type of cash movements, HTTP timeout, telemetry) are not printer properties; they are on [Hardware Settings](Hardware-Settings).

## The `Properties` model

```csharp
public sealed class Properties
{
    public decimal ReceiptTotalMaxValue { get; set; }          // max. total of one receipt
    public decimal InvoiceTotalMaxValue { get; set; }          // max. total of one invoice
    public decimal? EuroRate { get; set; }                     // null = leave the Euro rate unchanged
    public IList<Currency> Currencies { get; set; } = [];      // custom currencies F1..F5
    public IList<CustomPayment> CustomPaymentNames { get; set; } = []; // custom payment names
}
```

All amounts are in the local currency (HUF). Both limits are always written by `SetPropertiesAsync`, so always set them: a value of `0` is sent as `0`.

## The fiscal day must be closed

All configuration writes require a **closed fiscal day**.

- Legacy AEE checks the day state before each part and returns `DayOpenedError` if the day is open.
- eFP does not check it; whatever the printer rejects is returned as a failed result. eFP also refuses all non-read commands, including configuration, with `DisplayDisconnectedError` while the customer display is disconnected (unless the printer is in self-service mode).

A typical place to apply configuration is at startup when the day is still closed, or right after the Z report:

```csharp
await printer.RefreshStatusAsync(cancellationToken);

if (context.Status is { DayOpened: false })
{
    Result result = await printer.SetPropertiesAsync(properties, cancellationToken);
    if (result.IsFailed)
        logger.LogError("Printer configuration failed: {Errors}", result.Errors);
}
```

## `SetPropertiesAsync`: order of operations

`SetPropertiesAsync` is **not atomic**: it writes the parts one after another and stops at the first failure. Parts written before the failure stay written.

### Legacy AEE

1. **Receipt limit**: reads the current limit. If the printer reports *sales over 24 hours*, a Z report is saved first (without printing). If the day is open → `DayOpenedError`. The limit is written only if it differs from the current value.
2. **Invoice limit**: same read / day check / write-if-different.
3. **Euro rate**: only if `EuroRate` is not `null`; written only if different.
4. **Custom currencies**: more than 5 → `TooManyCurrenciesError`. Otherwise the table is cleared and `Currencies` is written (an empty list leaves the table empty).
5. **Custom payment names**: only if `CustomPaymentNames` is not empty. U1 is always `"AFR"`, followed by the first 7 entries **in list order** (`CustomOrder` is not used), with characters other than letters, digits and Hungarian accented letters removed.

### eFP

1. Receipt limit (always sent).
2. Invoice limit (always sent).
3. Euro rate, if `EuroRate` is not `null`.
4. Custom currencies (always sent; only the first 5 entries).
5. Custom payment names (always sent), ordered by `CustomOrder`, normalised as described on [Payment Configuration](Payment-Configuration). An empty list writes only `"AFR"`.

Because of these differences, the portable way to fill `Properties` is: set both limits, include all currencies you want to keep, and pass payment names **without** `"AFR"`, already sorted by `CustomOrder` (2–8). Details: [Currency Configuration](Currency-Configuration), [Payment Configuration](Payment-Configuration).

```csharp
var properties = new Properties
{
    ReceiptTotalMaxValue = 500_000m,      // example values
    InvoiceTotalMaxValue = 2_000_000m,
    EuroRate = 395m,
    Currencies = [new Currency { Name = "USD", Rate = 360m }],
    CustomPaymentNames =
    [
        new CustomPayment { Name = "SZEPKARTYA", CustomOrder = 2 },
        new CustomPayment { Name = "UTALVANY", CustomOrder = 3 },
    ],
};

Result result = await printer.SetPropertiesAsync(properties, cancellationToken);
```

## Individual setters

| Method | Legacy AEE | eFP |
|---|---|---|
| `SetReceiptLimitAsync(decimal)` | Day check, writes only if different | Sends the value |
| `SetInvoiceLimitAsync(decimal)` | Day check, writes only if different | Sends the value |
| `SetEuroRateAsync(decimal)` | Day check, writes only if different | Sends the value |
| `SetCustomForeignCurrencyAsync(IList<Currency>)` | Max. 5, day check, clears then writes | Sends the first 5 |
| `WriteCustomPaymentNameAsync(IList<string>)` | Strict validation | Lenient normalisation |

All return `ValueTask<Result>`.

## Reading configuration back

The service can read back only part of the configuration:

| What | How |
|---|---|
| Custom payment names | `ReadCustomPaymentNameAsync()` → `Result<List<string>>`, U1 first |
| Device data (AP number, versions, last Z, ...) | `ReadDiagnAsync()` → `Result<IReadOnlyDictionary<string, object>>` |
| Limits, Euro rate, custom currencies | no read method; keep them in your application configuration |

`ReadDiagnAsync` keys are printer-specific:

- Legacy AEE returns typed values under these keys: `ModalName`, `SwVersion`, `HwVersion`, `CheckSum`, `EuroDuplexKft`, `FiscalTime`, `LastRegisterTime`, `SerialNumber`, `ApNum`, `Imei`, `Imsi`, `Iccid`, `LastZ`, `LastZTime`, `CurrentZ`, `CurrentTime`, `Status`, `TaxNumber`, `Irs`, `Company`, `Address`, `FileSize`, `PollTime`, `LastSendXmlNumber`, `TotalXmlNumber`, `LastSendXmlDate`, `LastOpendayDate`, `Gt`.
- eFP returns the fields of the printer's diagnostic response as strings, with case-insensitive keys; `ApNum` is always present.

```csharp
var diag = await printer.ReadDiagnAsync(cancellationToken);
if (diag.IsSuccess && diag.Value.TryGetValue("ApNum", out var apNumber))
    logger.LogInformation("Connected to fiscal printer {ApNumber}", apNumber);
```

## Related pages

- [Hardware Settings](Hardware-Settings)
- [Currency Configuration](Currency-Configuration)
- [Payment Configuration](Payment-Configuration)
- [Fundamental Concepts](Fundamental-Concepts)
- [Error Handling](Error-Handling)
