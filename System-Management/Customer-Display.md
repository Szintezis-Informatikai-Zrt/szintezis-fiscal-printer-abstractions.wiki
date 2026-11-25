# Customer Display

The fiscal printer drives a small customer-facing display (VFD). `IFiscalPrinterService` has one method per typical POS screen (item, total, payable, payment, change, discount, idle/closed/wait messages), plus methods for free text and clearing. The implementations format the text. The fixed messages are **Hungarian** and cannot be configured.

All display methods return `ValueTask<Result>` and take an optional `CancellationToken` as their last parameter.

## Methods

| Method | Shows |
|---|---|
| `DisplayItemAsync(DisplayItem)` | Item name on row 1. Quantity + unit and value + currency on row 2 |
| `DisplayTotalAsync(DisplayTotal)` | ` Összesen:` / total |
| `DisplayPayableAsync(DisplayTotal)` | ` Fizetendő:` / amount payable |
| `DisplayPaymentAsync(DisplayPayment)` | Payment name and paid amount / remaining amount |
| `DisplayPaymentBackAsync(DisplayPaymentBack)` | ` Visszajáró:` / change |
| `DisplayDiscountAsync(DisplayDiscount)` | `Engedmény` or `Engedmény {Percentage}%` / amount |
| `DisplayTextAsync(DisplayText)` | Two lines of your text |
| `DisplayTextAsync(string displayText, int time = 1000000, bool lineBreakOnSpace = false, CancellationToken ct = default)` | Free text, split into rows (see below) |
| `DisplayOpenStateAsync()` | `Köszöntjük` / `Kedves Vásárló` |
| `DisplayCloseStateAsync()` | `Pénztár Zárva` |
| `DisplayRegisterLockedAsync()` | `Pénztár Zárva` (same as close state) |
| `DisplayWaitAsync()` | `Kérem várjon` |
| `DisplayGoodbyeMessageAsync()` | `Köszönjük,` / `jöjjön el újra` |
| `DisplayCustomerOKAsync()` | `Vevő hozzáadása` / `sikeres` |
| `ClearDisplayAsync()` | Two empty rows |
| `ClearCustomerDisplayAsync()` | eFP: dedicated clear-display command. Legacy: no-op, returns `Ok` |

`DisplayOpenStateAsync`, `DisplayCloseStateAsync`, `DisplayRegisterLockedAsync`, `DisplayWaitAsync` and `DisplayCustomerOKAsync` also store an idle ("advertisement") text in the printer before showing their message. For `DisplayCustomerOKAsync` that idle text is `Köszöntjük` / `Kedves Vásárló`. If storing the idle text fails, the message is not shown and the call fails. `DisplayGoodbyeMessageAsync` and `ClearDisplayAsync` do not change the idle text.

## Models

All in `CronisNext.FiscalPrinter.Models`. `Time` is the display duration passed to the printer. The interface documentation describes it as milliseconds. The fixed messages use `1000000`.

| Model | Properties |
|---|---|
| `DisplayItem` | `int Time = 300`, `required string ShortName`, `decimal Value`, `decimal Quantity`, `required string SalesUnitCode`, `int Precision` (quantity decimals), `required string CurrencySign` |
| `DisplayTotal` | `int Time = 300`, `decimal Value`, `int DecimalPlaces`, `required string CurrencySign` |
| `DisplayPaymentBack` | `int Time = 300`, `decimal Value`, `int DecimalPlaces`, `required string CurrencySign` |
| `DisplayPayment` | `int Time = 300`, `required string PaymentInstrumentName`, `decimal PayValue`, `int PayDecimalPlaces`, `required string PayCurrencySign`, `decimal Remainder`, `int DecimalPlaces`, `required string CurrencySign` |
| `DisplayDiscount` | `decimal? Percentage`, `decimal Amount`, `string? CurrencySign`, `int DecimalPlaces = 0` (no `Time`. Both implementations use `300`) |
| `DisplayText` | `int Time = 1000000`, `string Line1 = ""`, `string Line2 = ""` |

Amounts are formatted with the pattern `# ### ##0` (digit groups separated by spaces) plus the requested number of decimals, then the currency sign is appended. Negative values get a leading `-`.

## Example: a sale on the display

```csharp
using CronisNext.FiscalPrinter.Models;

await printer.DisplayOpenStateAsync(ct);

var item = await printer.DisplayItemAsync(new DisplayItem
{
    ShortName = "Coffee beans 500g",
    Quantity = 2,
    Precision = 0,
    SalesUnitCode = "db",
    Value = 5000m,
    CurrencySign = "Ft",
}, ct);
if (item.HasError<DisplayDisconnectedError>())
{
    // Ask the operator to reconnect the customer display.
}

await printer.DisplayTotalAsync(new DisplayTotal { Value = 5000m, CurrencySign = "Ft" }, ct);

await printer.DisplayPaymentAsync(new DisplayPayment
{
    PaymentInstrumentName = "Készpénz",
    PayValue = 6000m,
    PayCurrencySign = "Ft",
    Remainder = 0m,
    CurrencySign = "Ft",
}, ct);

await printer.DisplayPaymentBackAsync(new DisplayPaymentBack { Value = 1000m, CurrencySign = "Ft" }, ct);
await printer.DisplayGoodbyeMessageAsync(ct);
```

`DisplayDisconnectedError` is in `CronisNext.FiscalPrinter.ErrorResults`. Display results are usually logged and otherwise ignored. A failed display update does not affect the fiscal document.

## Free text

### DisplayTextAsync(DisplayText)

```csharp
var r = await printer.DisplayTextAsync(new DisplayText { Line1 = "Akció!", Line2 = "2 db = 1000 Ft" }, ct);
```

| Legacy Aee | eFP |
|---|---|
| Fails with `DisplayTextError` if `Line1` is longer than 19 characters or `Line2` is longer than 20 | Sends `Line1 + "\n" + Line2` through the string overload below (no word breaking). Lines longer than 19 characters wrap into extra rows |

### DisplayTextAsync(string, time, lineBreakOnSpace)

```csharp
await printer.DisplayTextAsync("Kérjük, fizessen a terminálon", time: 1000000, lineBreakOnSpace: true, cancellationToken: ct);
```

An empty or `null` string fails with `DisplayTextError` in both implementations.

| | Legacy Aee | eFP |
|---|---|---|
| Rows | 2: row 1 = 19 characters, row 2 = up to 20 characters. Text beyond that is dropped | `\n`, `\r\n` and `\r` start a new row. Each row is wrapped at 19 characters. At most 10 rows are sent and the rest is dropped |
| `lineBreakOnSpace: false` | Hard cut after character 19 | Hard cut every 19 characters |
| `lineBreakOnSpace: true` | Breaks once, at the last space or hyphen within the first 20 characters. A hyphen stays on row 1 | Breaks each row at the last space or hyphen within 19 characters. A hyphen stays on the row, and leading spaces of the next row are trimmed. If there is no break point, it falls back to a hard cut |

## Row widths per implementation

| | Legacy Aee | eFP |
|---|---|---|
| Formatted screens (item, total, payment, …) | Row 1 up to 19, row 2 padded to 20 characters | Each row limited to 19: row 1 keeps its first 19 characters, row 2 keeps its **last** 19 |
| Item row 2 | `{qty}{unit}` + spaces + `{value}{currency}` (no space between quantity and unit) | `{qty} {unit}` + spaces + `{value}{currency}` |
| `DisplayPayment` row 2 | `Fizetendő:` + remainder. With a long remainder, `Fiz.:` + remainder, or just the remainder right-aligned | Same rules, fitted to 19 characters |

## Errors

| Error | When |
|---|---|
| `DisplayTextError` | Empty text passed to `DisplayTextAsync(string, …)` (both). Legacy: `DisplayText.Line1` > 19 or `Line2` > 20 characters |
| `DisplayDisconnectedError` | Display disconnected and printer not in self-service mode. Legacy: only `DisplayItemAsync` reports it (after sending). eFP: every display call, including `ClearCustomerDisplayAsync` (see [Status Monitoring](Status-Monitoring#display-disconnected-blocking)) |
| `ClientError` | Communication or printer error. On the legacy implementation the lower-level errors are wrapped inside it |

## Implementation notes

| | Legacy Aee | eFP |
|---|---|---|
| `ClearCustomerDisplayAsync` | no-op, `Ok` | clear-display command |
| Max row width | 19 / 20 | 19 |
| Free-text rows | 2 | up to 10 |
| `DisplayDisconnectedError` | `DisplayItemAsync` only | all display commands |

## Related pages

- [Sales Receipts](Sales-Receipts)
- [Payment Processing](Payment-Processing)
- [Status Monitoring](Status-Monitoring)
- [Error Handling](Error-Handling)
