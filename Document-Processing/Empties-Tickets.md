# Empties Tickets

An empties ticket (`DocumentType.EmptiesTicket`) documents returned deposit containers (bottles, crates) and the refund paid to the customer. Like sales receipts it is printed in two steps: open, then print and close.

## Methods

```csharp
ValueTask<Result<PrintResponse>> PrintEmptiesTicketOpenAsync(
    string? receiptNo, CancellationToken cancellationToken = default);

ValueTask<Result<PrintResponse>> PrintEmptiesTicketAsync(
    EmptiesTicket ticket, string? receiptNo, CancellationToken cancellationToken = default);

ValueTask<Result> EmptiesTicketCancelAsync(CancellationToken cancellationToken = default);
```

| Parameter | Meaning |
|---|---|
| `receiptNo` (open) | `null`, or the `DocumentNumber` saved from an earlier attempt (used to detect an already completed ticket). |
| `receiptNo` (print) | The `DocumentNumber` returned by the open call. |

There is no `documentCanceled` parameter; use `EmptiesTicketCancelAsync` to cancel an open ticket.

## The `EmptiesTicket` model

| Property | Type | Notes |
|---|---|---|
| `TotalAmount` | `decimal` | **required** – total deposit value to refund |
| `Barcode` | `string` | **required** – printed at the end of the ticket |
| `Items` | `List<EmptiesTicket.Item>` | Returned containers |

`EmptiesTicket.Item`

| Property | Type | Notes |
|---|---|---|
| `ShortName` | `string` | **required** |
| `SalesUnitTypeCode` | `string` | **required** (`"db"` / `"darab"` = pieces) |
| `ProductCode` | `string` | **required**; sent as item number by Aee |
| `VatCode` | `string` | **required** – VAT letter configured for deposit items |
| `Precision` | `int` | Not sent to the printer |
| `Quantity` | `decimal` | Number of containers |
| `GrossPrice` | `decimal` | Deposit value per container |
| `GrossValue` | `decimal` | Not sent to the printer |
| `Cancelled` | `bool` | **Not evaluated by either implementation** – leave voided lines out of `Items` |

Use positive quantities and prices. Aee compares the printer subtotal with `Math.Abs(TotalAmount)`; eFP sends absolute values.

## Example

```csharp
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.ErrorResults;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;

public static async Task<Result<PrintResponse>> PrintEmptiesAsync(
    IFiscalPrinterService printer, string? savedDocumentNumber, CancellationToken ct)
{
    var ticket = new EmptiesTicket
    {
        TotalAmount = 650m,
        Barcode = "2900000006505",
        Items =
        [
            new EmptiesTicket.Item
            {
                ShortName = "Üveg 0,5 l", ProductCode = "BOT05", SalesUnitTypeCode = "db",
                Quantity = 10, GrossPrice = 50m, GrossValue = 500m, VatCode = "E",
            },
            new EmptiesTicket.Item
            {
                ShortName = "PET 1,5 l", ProductCode = "PET15", SalesUnitTypeCode = "db",
                Quantity = 3, GrossPrice = 50m, GrossValue = 150m, VatCode = "E",
            },
        ],
    };

    var open = await printer.PrintEmptiesTicketOpenAsync(savedDocumentNumber, ct);
    if (open.HasError<AlreadyPrintedError>())
        return Result.Ok(new PrintResponse { DocumentNumber = savedDocumentNumber, DocumentType = DocumentType.EmptiesTicket });
    if (open.IsFailed)
        return open;

    var printed = await printer.PrintEmptiesTicketAsync(ticket, open.Value.DocumentNumber, ct);
    if (printed.IsFailed)
    {
        // Make sure no half-printed ticket stays open.
        await printer.EmptiesTicketCancelAsync(ct);
        return printed;
    }

    if (printed.Value.ManualReprintRequired)
    {
        // eFP: the ticket is fiscally complete, but the paper copy must be reprinted.
    }

    return printed;
}
```

The VAT letter and amounts are example values.

## What is printed

Items → fixed footer (`KÖSZÖNJÜK A VÁSÁRLÁST!`, `JÖJJÖN EL ÚJRA!`, `SZINTÉZIS INFORMATIKAI ZRT.`, `WWW.SZINTEZIS.HU`) → `Barcode` → close. The model has no `NonFiscalRows`.

## Implementation notes

| | Aee | eFP |
|---|---|---|
| Output | Paper | Always **paper**, regardless of `IPrinterContext.OutputType` |
| AP number | Read from the printer for the response | Required: the open reads the AP number from the printer and fails if none is returned |
| Pre-checks at open | `DayClosedError`, `DisplayDisconnectedError`, cover/paper `CommandError` `"E234"`/`"E224"`, `SalesOver24HoursError`; open documents cancelled (`AutomaticCancellationFailedError` if that fails) | An open fiscal receipt is resolved as for [sales receipts](Sales-Receipts#retry-and-alreadyprintederror) |
| Retry with saved number | `AlreadyPrintedError` if the saved ticket is found completed | Any open receipt is resolved first, then the saved number is looked up; `AlreadyPrintedError` if it is confirmed completed |
| Print without open ticket | `FiscalReceiptNotOpenedError` | Reported by the printer |
| Subtotal check | `SubTotalMismatchError` if the subtotal ≠ `Math.Abs(TotalAmount)` (ticket cancelled) | Not checked |
| Refund | Closed by the printer's empties-ticket close | Closed with a `LocalCash` payment of `Math.Abs(TotalAmount)` (no payment when it is 0) |
| Item failure | Ticket cancelled automatically | Error returned, ticket stays open – call `EmptiesTicketCancelAsync` |
| Close fails with paper/cover error | – | `F224` / `F234` are treated as fiscally complete: `Ok` with `ManualReprintRequired = true` and status flags set |
| Close fails otherwise | Confirmed via the passed `receiptNo`; if not confirmed the ticket is cancelled, but the call still returns success – verify important tickets with `IsDocumentSuccessfullyPrintedAsync` (`DocumentReadMode.Return`) | Failure returned |
| `PrintResponse.DocumentNumber` | The `receiptNo` you passed | Number from the close, or the `receiptNo` you passed |
| `PrintResponse.PrinterStatus` | `null` | Set and pushed into `IPrinterContext` |

`DepositTicketAlreadyExistsError` exists in the error types but is not returned by either implementation.

## Related pages

- [Sales Receipts](Sales-Receipts)
- [Returns and Storno](Returns-and-Storno)
- [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)
- [Reporting and Compliance](Reporting-and-Compliance)
- [Error Handling](Error-Handling)
