# Printer Implementations

Two closed-source implementations of the abstractions exist. Both implement the full `IFiscalPrinterService` and `IPrinterContext` interfaces, but they talk to different endpoints and differ in several behaviours. This page lists the differences that application code can observe.

| | `Szintezis.FisCat.Aee` (legacy) | `Szintezis.FisCat.Aee.eFP` |
|---|---|---|
| Registration | `AddFisCatPrinter` (namespace `Szintezis.FisCat.Aee.Extensions`) | `AddEfpPrinter` (namespace `Szintezis.FisCat.Aee.Efp`) |
| Options | `FisCatPrinterOptions` (section `FisCatPrinterOptions`) | `EfpPrinterOptions` (section `EfpPrinterOptions`) |
| Transport | HTTP to the FisCat AEE service at `BaseAddress` | HTTP form POST to `{PrinterUri}/Request2` |
| Default address | `http://127.0.0.1:15000` | `http://127.0.0.1:15001` |
| HTTP timeout | 30 s | 30 s |
| Activity source | `Szintezis.FisCat.Aee` | `Szintezis.FisCat.Aee.Efp` |

Registration details: [Installation & Setup](Installation-and-Setup).

## Capability comparison

| Capability | Legacy AEE | eFP |
|---|---|---|
| `IPrinterContext.SupportsElectronicReceipts` | `false` | `true` |
| Electronic receipts / invoices | No, always paper | Yes, according to `IPrinterContext.OutputType` |
| `ReprintLastOutputAsync` | Fails with `ReceiptReprintNotSupportedError` | Supported |
| `RedisplayReceiptQrCodeAsync` | Fails with `ReceiptQrCodeRedisplayNotSupportedError` | Supported |
| `ClearCustomerDisplayAsync` | No-op, returns `Ok` | Clears the customer display |
| `CanReprint` / `EnableReprint()` | Always `false` / no-op | Flag set by `EnableReprint()`, cleared by `SetOutputType` |
| `OpenDrawerForCanceledDocuments` | `true` | `false` |
| `PrintResponse.ManualReprintRequired` | Always `false` | Can be `true` |
| `PrintResponse.PrinterStatus` | Not set (`null`) | Set after a document is closed |
| Initialization plugins | Executed | Not executed |
| `GetMaxCustomPaymentCount()` | 7 | 7 |
| `ReadDiagnAsync` keys | Fixed set (see below) | The fields the printer returns |

## Behaviour differences

### Initialization

| | Legacy AEE | eFP |
|---|---|---|
| `InitializeAsync` | Runs all `IPrinterInitializationPlugin`s in `Order`. Does not contact the printer. Succeeds when all plugins return `true` (or none are registered). | Reads the printer status. Success: initialized, real status stored. Failure: state `Error`. |
| Status right after initialization | Placeholder status with all flags `false` (including `DayOpened`) until the first status read | Real printer status |
| `RefreshStatusAsync` | Reads the status into the context | Reads the status into the context; also completes initialization if it had not completed |

On legacy AEE, call `RefreshStatusAsync` after initialization before relying on `context.Status`. See [Initialization Plugins](Initialization-Plugins).

### Cancelled documents (`documentCanceled: true`)

`PrintReceiptOpenAsync`, `PrintReceiptAsync`, `PrintInvoiceOpenAsync` and `PrintInvoiceAsync` take `bool documentCanceled = false`.

- **Legacy AEE:** the open call opens a fiscal receipt as usual; the print call prints the whole document and then **cancels it on the printer**, so a cancelled fiscal document exists. Non-fiscal rows are then printed as a separate non-fiscal document.
- **eFP:** both calls return `Ok` immediately **without contacting the printer**; no fiscal document is produced. The returned `PrintResponse` only has `DocumentType` set.

### Sales receipts and invoices

| | Legacy AEE | eFP |
|---|---|---|
| Must be opened first | Yes (`FiscalReceiptNotOpenedError` otherwise) | Yes |
| Receipt already open when opening | Cancelled automatically (`AutomaticCancellationFailedError` if that fails) | Interrupted receipt: closed. Other open receipt: cancelled. |
| `AlreadyPrintedError` on open | Whenever `receiptNo` is given and that document was completed | Whenever `receiptNo` is given and that document was completed |
| Pre-checks | Reads status: day closed, display disconnected, cover open, paper problem, sales over 24 hours | No day, paper or cover pre-checks (only the display check below); the printer itself rejects commands it cannot execute |
| VAT codes | Only `A`-`E` (`InvalidVatCodeError`) | Passed to the printer |
| `TotalAmount` check | Compared with the printer subtotal (`SubTotalMismatchError`) | Not checked |
| `Receipt.Item.Cancelled == true` | Item is still sent | Item is skipped |
| `Rounding` | Used (adds a zero local-cash payment when rounding is negative and the last payment is not cash) | Not used |
| Failure before close | Receipt cancelled, errors returned | Receipt cancelled, errors returned |
| Output | Paper | `IPrinterContext.OutputType` |

Both print up to 194 `NonFiscalRows` between separator lines, followed by four fixed footer lines and the barcode.

### Other documents (eFP)

- Empties tickets, returns and storno are always printed on paper.
- Pay-in, pay-out, other pay-in/pay-out and change-payment receipts use `EfpPrinterOptions.PaymentMovementReceiptOutputType` (default `Paper`).
- For returns, storno and empties tickets, a paper or cover error while closing means the document is fiscally complete: the result is `Ok` with `ManualReprintRequired = true` and the matching status flags set.
- A return can only be continued (`PrintReturnAsync` with a number) by the service instance that opened it.

Details: [Returns and Storno](Returns-and-Storno), [Empties Tickets](Empties-Tickets), [Cash Operations](Cash-Operations).

### `ManualReprintRequired` (eFP)

For a sales receipt or invoice issued on **paper**, `ManualReprintRequired` is `true` when, after closing, the printer reports a paper problem or an open cover. The document is fiscally closed; only the paper copy is missing. After fixing the printer, call `ReprintLastOutputAsync`.

### Day handling

| | Legacy AEE | eFP |
|---|---|---|
| `PayInReceiptAsync` on a closed day | Opens the day with the tenders (credit-card tenders paid in separately) | Same |
| `ReOpenDayAsync(tenders)` | Requires an open day; prints a Z report (closes the day), then opens a new day with the tenders | Sends an open-fiscal-day command with the tenders |
| `PrintCloseDayAsync` / `PrintCashierReportAsync` | Z report / X daily report | Z report / X daily report |

### Configuration validation

| | Legacy AEE | eFP |
|---|---|---|
| `WriteCustomPaymentNameAsync` | First name must be `"AFR"` (`FirstCustomPaymentNameError`); more than 8 names: `TooManyCustomPaymentNamesError`; a name longer than 13 characters: `CustomPaymentNameTooLongError` | Lenient: removes characters other than `a-z`, `A-Z`, `0-9` and Hungarian accented letters, truncates each name to 13 bytes (an accented letter counts as 2), inserts `"AFR"` first if missing, keeps at most 8 |
| `SetCustomForeignCurrencyAsync` | More than 5 currencies: `TooManyCurrenciesError` | Only the first 5 are sent |

In both, slot U1 is reserved for `"AFR"`; `GetMaxCustomPaymentCount()` returns the 7 configurable slots. See [Payment Configuration](Payment-Configuration).

### Customer display

Both show fixed Hungarian texts for the predefined display states (for example "Pénztár Zárva", "Köszöntjük / Kedves Vásárló", "Kérem várjon"). When the customer display (VFD) is disconnected and the printer is not in self-service mode:

- **Legacy AEE:** document open checks fail with `DisplayDisconnectedError`.
- **eFP:** every command except read commands fails with `DisplayDisconnectedError`, based on the last status the client received.

See [Customer Display](Customer-Display).

### Status and errors

| | Legacy AEE | eFP |
|---|---|---|
| `SetErrorState` | `Status.ErrorComm` stays `false` | `Status.ErrorComm = true` |
| Printer error codes | `CommandError` inside `ClientError`; open checks report `E224` (paper) and `E234` (cover) | `CommandError` inside `ClientError`; printer codes such as `F224` / `F234` |
| Transport failures | Wrapped in `ClientError` | `ClientError` wrapping a `CommandError` with code `Timeout`, `ConnectionError` or `HTTP<status>` |

### `ReadDiagnAsync`

- **Legacy AEE** keys: `ModalName`, `SwVersion`, `HwVersion`, `CheckSum`, `EuroDuplexKft`, `FiscalTime`, `LastRegisterTime`, `SerialNumber`, `ApNum`, `Imei`, `Imsi`, `Iccid`, `LastZ`, `LastZTime`, `CurrentZ`, `CurrentTime`, `Status`, `TaxNumber`, `Irs`, `Company`, `Address`, `FileSize`, `PollTime`, `LastSendXmlNumber`, `TotalXmlNumber`, `LastSendXmlDate`, `LastOpendayDate`, `Gt`.
- **eFP**: one entry per field in the printer's diagnostics response (string values, case-insensitive keys), including `ApNum`.

## How to choose

- Use **eFP** for printers driven through the eFP endpoint, and whenever you need electronic receipts, reprint of the last output, or QR code redisplay.
- Use **legacy AEE** for installations running the FisCat AEE service, or when you need [initialization plugins](Initialization-Plugins) (for example platform driver setup).

A host can register both under different service keys and pick one from configuration: see [Installation & Setup](Installation-and-Setup#registering-both-implementations).

## Writing code that works with both

Use the context flags instead of checking which implementation is registered:

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.ErrorResults;
using CronisNext.FiscalPrinter.Interfaces;
using FluentResults;

public sealed class ReceiptActions(IFiscalPrinterService printer, IPrinterContext context)
{
    // Show the "electronic / paper" toggle only where it means something.
    public bool CanChooseOutput => context.SupportsElectronicReceipts;

    public void UsePaper() => context.SetOutputType(DocumentOutputType.Paper);

    public async Task<Result> ReprintAsync(CancellationToken ct)
    {
        var result = await printer.ReprintLastOutputAsync(ct);
        if (result.HasError<ReceiptReprintNotSupportedError>())
            return Result.Fail("Reprint is not available on this printer.");

        return result;
    }

    public async Task AfterCanceledSaleAsync(CancellationToken ct)
    {
        // The legacy printer produces a cancelled fiscal document; eFP produces none.
        if (context.OpenDrawerForCanceledDocuments)
            await printer.OpenDrawerAsync(ct);
    }
}
```

Checklist:

- Gate electronic-receipt UI on `SupportsElectronicReceipts`.
- Handle `ReceiptReprintNotSupportedError` and `ReceiptQrCodeRedisplayNotSupportedError`.
- Respect `OpenDrawerForCanceledDocuments` after cancelled documents.
- Call `RefreshStatusAsync` after initialization before reading `context.Status` (needed on legacy AEE).
- Check `PrintResponse.ManualReprintRequired` (always `false` on legacy AEE, so the check is harmless there).
- Use the same service instance for the open and print calls of a document.
- Don't rely on validation errors that only one implementation produces (`InvalidVatCodeError`, `SubTotalMismatchError`, the custom payment name errors); validate in your application where it matters.

## Related pages

- [Core Architecture](Core-Architecture)
- [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)
- [Migration Guide](Migration-Guide)
