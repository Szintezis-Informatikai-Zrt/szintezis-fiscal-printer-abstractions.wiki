# Payment Configuration

The fiscal printer has eight named custom payment slots, `CustomPayment01`–`CustomPayment08` (printer codes U1–U8). This page shows how to name them and how to map the names to `PaidMode` values. For the full list of payment modes see [Payment Methods](Payment-Methods).

## Rules that apply to both implementations

- **U1 is reserved for `"AFR"`.** Only U2–U8 are yours: `GetMaxCustomPaymentCount()` returns `7`.
- At most **8 names** in total (AFR + 7).
- A name may be at most **13 characters** (on eFP: 13 bytes, see below).
- Names must be written while the **fiscal day is closed**.
- `OtherPayment01`–`08` (O1–O8) are not configured through this library.

## Methods

| Method | Purpose |
|---|---|
| `WriteCustomPaymentNameAsync(IList<string> customPaymentNames, CancellationToken)` | Writes the names in order: index 0 → U1, index 1 → U2, … |
| `ReadCustomPaymentNameAsync(CancellationToken)` | Returns `Result<List<string>>`: the names as stored in the printer, U1 first |
| `GetMaxCustomPaymentCount()` | Number of configurable slots (`7`) |
| `SetPropertiesAsync(Properties, CancellationToken)` | Writes names from `Properties.CustomPaymentNames` together with the rest of the configuration |

## `WriteCustomPaymentNameAsync` per implementation

| | Legacy AEE (strict) | eFP (lenient) |
|---|---|---|
| First name not `"AFR"` | `FirstCustomPaymentNameError` | `"AFR"` is inserted as the first name |
| More than 8 names | `TooManyCustomPaymentNamesError` | Only the first 8 are written |
| Name longer than 13 characters | `CustomPaymentNameTooLongError` | Truncated to 13 bytes (ASCII letter = 1 byte, accented letter = 2 bytes) |
| Characters other than letters/digits | Sent as given | Removed; kept are `a–z`, `A–Z`, `0–9` and the Hungarian accented letters `áéíóöőúüű` (and capitals) |
| Day open | Rejection by the printer is returned as `ClientError` | Not checked by the library; rejection by the printer is returned as a failed result |

To write names that work identically on both, pass `"AFR"` first, at most 7 further names, each up to 13 plain letters/digits:

```csharp
IList<string> names = ["AFR", "SZEPKARTYA", "UTALVANY", "ATUTALAS"];

if (names.Count - 1 > printer.GetMaxCustomPaymentCount())
    throw new InvalidOperationException("Too many custom payment names.");

Result write = await printer.WriteCustomPaymentNameAsync(names, cancellationToken);
if (write.HasError<FirstCustomPaymentNameError>()) { /* "AFR" missing (AEE) */ }
if (write.HasError<CustomPaymentNameTooLongError>()) { /* name > 13 chars (AEE) */ }
```

## Through `SetPropertiesAsync`

`Properties.CustomPaymentNames` is a list of `CustomPayment`:

```csharp
public sealed class CustomPayment
{
    public required string Name { get; set; }
    public required byte CustomOrder { get; set; }
}
```

The two implementations treat this list differently:

| | Legacy AEE | eFP |
|---|---|---|
| Empty list | Payment names are not touched | Writes only `"AFR"` (the other slots are cleared) |
| Order | **List order**; `CustomOrder` is not used | Sorted by `CustomOrder` |
| `"AFR"` | Always written to U1; your entries go to U2–U8. An `"AFR"` entry in your list would be written again into U2 | Inserted as U1 only if the first (lowest `CustomOrder`) name is not `"AFR"` |
| Count | First 7 entries used | First 8 names after AFR handling |
| Name cleaning | Same character filter as eFP; no length truncation | Same as `WriteCustomPaymentNameAsync` |

Portable recommendation: **do not include `"AFR"`** in `Properties.CustomPaymentNames`, keep the list already sorted by `CustomOrder`, and give `CustomOrder` values 2–8 that match the target slot:

```csharp
var properties = new Properties
{
    ReceiptTotalMaxValue = 500_000m,
    InvoiceTotalMaxValue = 2_000_000m,
    CustomPaymentNames =
    [
        new CustomPayment { Name = "SZEPKARTYA", CustomOrder = 2 },   // U2
        new CustomPayment { Name = "UTALVANY",   CustomOrder = 3 },   // U3
        new CustomPayment { Name = "ATUTALAS",   CustomOrder = 4 },   // U4
    ],
};
```

(The limit values are examples. See [System Configuration](System-Configuration) for the other properties and the order in which they are written.)

## Mapping names to `PaidMode`

The slot of a name is its position in the list written to the printer. `PaidMode.CustomPayment01`–`08` are consecutive enum values, so the mapping is simple:

```csharp
// index 0 = "AFR" = U1 = CustomPayment01
static PaidMode CustomPaymentFor(int index) => PaidMode.CustomPayment01 + index;
```

To map by name at runtime, read the names back from the printer. U1 comes first, and slots the printer reports as empty are returned as empty strings, so indexes stay aligned with U1–U8:

```csharp
var read = await printer.ReadCustomPaymentNameAsync(cancellationToken);
if (read.IsSuccess)
{
    var map = read.Value
        .Select((name, index) => (name, mode: PaidMode.CustomPayment01 + index))
        .Where(x => !string.IsNullOrWhiteSpace(x.name))
        .ToDictionary(x => x.name, x => x.mode, StringComparer.OrdinalIgnoreCase);

    // map["UTALVANY"] == PaidMode.CustomPayment03
}
```

Remember that eFP may have cleaned or truncated the names, so compare against what you read back, not against what you sent.

## Using a custom payment

```csharp
receipt.Payments.Add(new Receipt.Payment { PaidMode = PaidMode.CustomPayment03, Amount = 5000m });
```

The printer prints the configured name for that slot. Paying with a slot that has no name configured is up to the printer to accept or reject.

## Related pages

- [Payment Methods](Payment-Methods)
- [System Configuration](System-Configuration)
- [Currency Configuration](Currency-Configuration)
- [Payment Processing](Payment-Processing)
