# Non-Fiscal Documents

Non-fiscal documents are free-text printouts (notices, vouchers, coupons, reports produced by your application) that do not affect fiscal totals. They are described by the `NonFiscal` model and printed with `PrintNonFiscalAsync`.

## Methods

```csharp
// Opens a non-fiscal document, prints the lines and the optional barcode, closes it.
ValueTask<Result<PrintResponse>> PrintNonFiscalAsync(NonFiscal nonFiscal, CancellationToken cancellationToken = default);

// Sends lines (and on eFP the barcode) without opening or closing a document.
ValueTask<Result<PrintResponse>> AddNonFiscalAsync(NonFiscal nonFiscal, CancellationToken cancellationToken = default);

// Cancels the open non-fiscal document.
ValueTask<Result> NonFiscalCancelAsync(CancellationToken cancellationToken = default);
```

## Models

`NonFiscal`

| Property | Type | Notes |
|---|---|---|
| `NonFiscalLines` | `List<NonFiscalLine>` | Lines in print order |
| `Barcode` | `string?` | Printed after the lines when not null or white space |

`NonFiscalLine`

| Property | Type | Notes |
|---|---|---|
| `Line` | `string` | **required** – the text. The library does not wrap or truncate it; the printer's line width applies. |
| `Style` | `NonFiscalStyle` | Default `NonFiscalStyle.AlignLeft` |

`NonFiscalStyle` is a `[Flags]` enum; combine one alignment with any of the other flags:

| Value | Number |
|---|---|
| `AlignLeft` | 1 |
| `AlignCenter` | 2 |
| `AlignRight` | 4 |
| `Bold` | 8 |
| `DoubleHeight` | 16 |
| `UnderLine` | 32 |

## Example

```csharp
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;

public static async Task<Result> PrintVoucherAsync(IFiscalPrinterService printer, CancellationToken ct)
{
    var voucher = new NonFiscal
    {
        NonFiscalLines =
        [
            new NonFiscalLine { Line = "AJÁNDÉKUTALVÁNY", Style = NonFiscalStyle.AlignCenter | NonFiscalStyle.Bold | NonFiscalStyle.DoubleHeight },
            new NonFiscalLine { Line = "Érték: 5 000 Ft", Style = NonFiscalStyle.AlignCenter },
            new NonFiscalLine { Line = "Érvényes: 2027.01.31-ig" },
            new NonFiscalLine { Line = "Nem fiskális bizonylat", Style = NonFiscalStyle.AlignRight | NonFiscalStyle.UnderLine },
        ],
        Barcode = "VCH-2026-000123",
    };

    var result = await printer.PrintNonFiscalAsync(voucher, ct);
    if (result.IsFailed)
    {
        // eFP does not cancel a half-printed non-fiscal document by itself.
        await printer.NonFiscalCancelAsync(ct);
        return Result.Fail(result.Errors);
    }

    return Result.Ok();
}
```

## `PrintNonFiscalAsync`

| | Aee | eFP |
|---|---|---|
| Fiscal day | Must be open (`DayClosedError`) | Not checked by the library |
| Open fiscal document | `FiscalReceiptOpenedError` | Reported by the printer |
| Open non-fiscal document | `NonFiscalReceiptOpenedError` | Reported by the printer |
| Cover / paper | `ClientError` with `CommandError` `"E234"` / `"E224"` | Reported by the printer |
| Display disconnected (not self-service) | Not checked | `DisplayDisconnectedError` |
| Lines | Sent in packs of 30 lines | All lines in one printer command; if the command reaches 4096 characters an `ArgumentException` is thrown |
| Barcode | Code 128 | Printed with the printer's barcode command |
| Failure after the open | The non-fiscal document is cancelled | Error returned, the document stays open – call `NonFiscalCancelAsync` |
| `PrintResponse` | `ApNumber`, `DocumentNumber = ""`, `DocumentType.NonFiscal` | `DocumentNumber` = raw data returned by the printer at close, `DocumentType.NonFiscal` |

On eFP, split very long content into several `PrintNonFiscalAsync` calls to stay below the command size limit.

## `AddNonFiscalAsync`

`AddNonFiscalAsync` never opens or closes a document. The two implementations treat it differently, so for a standalone printout use `PrintNonFiscalAsync`.

- **eFP**: sends the lines, then the barcode if present, to the printer as they are, with no status checks. It is meant for adding content to a non-fiscal document that is already open on the printer. On success it returns a `PrintResponse` with `DocumentType.NonFiscal`.
- **Aee**: requires an open day and **no** open fiscal or non-fiscal document (`DayClosedError`, `FiscalReceiptOpenedError`, `NonFiscalReceiptOpenedError`, cover/paper errors). It sends the lines in packs of 30, **ignores the barcode**, and returns success with a `null` `Value`. The Aee implementation uses this internally to send a storno's `NonFiscalRows` before the storno document is opened.

## `NonFiscalCancelAsync`

Sends the cancel-non-fiscal command on both implementations. Use it to clean up after a failed `PrintNonFiscalAsync` on eFP. Opening a fiscal document on Aee also cancels an open non-fiscal document automatically.

## Non-fiscal rows on fiscal documents

`Receipt`, `Invoice`, `ReturnReceipt` and `StornoReceipt` have a `NonFiscalRows` property (`List<NonFiscalLine>`) for free text inside the fiscal document:

| Document | Aee | eFP |
|---|---|---|
| Receipt, invoice | Printed between two 40-character separators (max 194 rows), followed by the fixed footer | Same |
| Return | Printed between separators (max 194 rows), no footer | Ignored |
| Storno | Sent before the storno is opened (max 194 rows, with separators) | Ignored |

See [Sales Receipts](Sales-Receipts#non-fiscal-rows-and-the-printed-footer) and [Returns and Storno](Returns-and-Storno).

## Related pages

- [Sales Receipts](Sales-Receipts)
- [Returns and Storno](Returns-and-Storno)
- [Cash Operations](Cash-Operations)
- [Error Handling](Error-Handling)
