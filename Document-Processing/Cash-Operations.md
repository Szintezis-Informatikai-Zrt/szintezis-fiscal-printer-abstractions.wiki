# Cash Operations

Cash operations move money into or out of the drawer without a sale, change the payment type of an amount already in the drawer, read the drawer totals, and open the drawer. They also open the fiscal day: the first pay-in of a closed day opens it.

## Methods

```csharp
ValueTask<Result<string>> PayInReceiptAsync(IList<Tender> tenders, string? note, CancellationToken cancellationToken = default);
ValueTask<Result<string>> PayOutReceiptAsync(IEnumerable<Tender> tenders, string? note, CancellationToken cancellationToken = default);
ValueTask<Result<string>> OtherPayInReceiptAsync(OtherPayIn otherPayin, CancellationToken cancellationToken = default);
ValueTask<Result<string>> OtherPayOutReceiptAsync(OtherPayOut otherPayout, CancellationToken cancellationToken = default);
ValueTask<Result<List<PaymentResponse>>> ReadXDataAsync(CancellationToken cancellationToken = default);
ValueTask<Result<PrintResponse>> PrintChangePaymentReceiptCommandAsync(ChangePayment changePayment, CancellationToken cancellationToken = default);
ValueTask<Result<string>> ReOpenDayAsync(IList<Tender> tenders, CancellationToken cancellationToken = default);
ValueTask<Result> OpenDrawerAsync(CancellationToken cancellationToken = default);
```

The `string` returned by the pay-in/pay-out methods and `ReOpenDayAsync` is the document data returned by the printer (it identifies the printed document); it is not normalised to a particular format. On Aee it can be `null` when nothing was printed (see below).

## Models

| Type | Members |
|---|---|
| `Tender` | `PaidMode PaidMode`, `decimal Amount` |
| `OtherPayIn` | `required PayInType PayInType`, `required CopyType CopyType`, `string? Note`, `List<Tender> Tenders` |
| `OtherPayOut` | `required PayOutType PayOutType`, `required CopyType CopyType`, `string? Note`, `List<Tender> Tenders` |
| `ChangePayment` | `PaidMode FromPayment`, `PaidMode ToPayment`, `required decimal Amount`, `string? Note` |
| `PaymentResponse` | `required string Name`, `required decimal Amount`, `PaidMode? PaidMode` |

Enums (namespace `CronisNext.FiscalPrinter.Enums`):

- `PayInType`: `ChangeMoney`, `CashierDeposit`, `FeeCollection`, `LotteryTicketSales`, `Prepayment`, `CashRegisterDeficit`, `Tip`, `OtherCashIn`, `PaymentTypeChange`
- `PayOutType`: `Skim`, `PayOutToCashier`, `PayPutCheq` (sic), `GiftCardPayOut`, `SalaryPayOut`, `SalesDeposit`, `PostCost`, `OtherFee`, `BuyGoods`, `TotalPayOut`, `OtherPayOut`, `PaymentTypeChange`
- `CopyType`: `NotPrint`, `OneCopy`, `TwoCopies`

## Pay-in and opening the day

`PayInReceiptAsync` records a cash deposit. If the fiscal day is **not open**, both implementations open the day instead:

1. Tenders other than `CreditCard` are summed per `PaidMode` and used as the opening amounts (if there are none, `LocalCash` 0 is used).
2. `CreditCard` tenders are then paid in with a separate pay-in.

The `note` is not printed when the day is opened this way.

```csharp
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;

public static async Task<Result> OpenDayWithFloatAsync(IFiscalPrinterService printer, CancellationToken ct)
{
    var payIn = await printer.PayInReceiptAsync(
        [new Tender { PaidMode = PaidMode.LocalCash, Amount = 20000m }],
        note: "Nyitó összeg",
        cancellationToken: ct);

    return payIn.IsFailed ? Result.Fail(payIn.Errors) : Result.Ok();
}
```

When the day is already open:

| | Aee | eFP |
|---|---|---|
| Open documents | An open fiscal or non-fiscal document is cancelled first | – |
| Empty `tenders` | Returns `Ok` without printing | Sent to the printer |
| `note` | Printed as a separate non-fiscal block ("Megjegyzés", wrapped at 42 characters) before the pay-in | Sent as the note of the pay-in document |
| Tenders | Summed per `PaidMode` | Sent as given |
| Pay-in type | `PayInType.ChangeMoney`, one copy | General pay-in reason |

## Pay-out

```csharp
var payOut = await printer.PayOutReceiptAsync(
    [new Tender { PaidMode = PaidMode.LocalCash, Amount = 50000m }],
    "Bankba befizetés",
    ct);
if (payOut.IsFailed)
{
    // inspect payOut.Errors
}
```

| | Aee | eFP |
|---|---|---|
| Day closed | `DayClosedError` | Reported by the printer |
| Open documents | Cancelled first | – |
| All amounts zero / no tenders | Returns `Ok` without printing | Sent to the printer |
| `note` | Separate non-fiscal block before the pay-out | Note of the pay-out document |
| Pay-out type | `PayOutType.Skim`, one copy | The reason used for `PayOutType.Skim` |

## Other pay-in / pay-out

`OtherPayInReceiptAsync` and `OtherPayOutReceiptAsync` let you choose the type of the movement.

```csharp
var tip = await printer.OtherPayInReceiptAsync(new OtherPayIn
{
    PayInType = PayInType.Tip,
    CopyType = CopyType.OneCopy,
    Note = "Borravaló",
    Tenders = [new Tender { PaidMode = PaidMode.LocalCash, Amount = 1000m }],
}, ct);
```

| | Aee | eFP |
|---|---|---|
| `PayInType` / `PayOutType` | Sent | Mapped to the printer's reason codes. `OtherCashIn` and `PayInType.PaymentTypeChange` share the "other" pay-in reason; `OtherPayOut` and `PayOutType.PaymentTypeChange` share the "other" pay-out reason. |
| `CopyType` | Honoured | **Ignored** |
| Day closed | `DayClosedError` | Reported by the printer |
| Open fiscal / non-fiscal document | `FiscalReceiptOpenedError` / `NonFiscalReceiptOpenedError` (not cancelled) | – |
| `Note` | Separate non-fiscal block | Note of the document |

## Reading the drawer: `ReadXDataAsync`

Returns one `PaymentResponse` per payment type with the amount currently in the drawer.

```csharp
var drawer = await printer.ReadXDataAsync(ct);
if (drawer.IsSuccess)
{
    foreach (var payment in drawer.Value)
        Console.WriteLine($"{payment.Name}: {payment.Amount} ({payment.PaidMode?.ToString() ?? "-"})");
}
```

- **Aee**: fails with the cover/paper `CommandError` (`"E234"` / `"E224"`) if the printer reports those conditions.
- **eFP**: names are `LocalCash`, `ForeignCash`, `CreditCard`, `OtherPayment01`…, `CustomPayment01`…, and three-letter currency names; `PaidMode` is set when the name matches a `PaidMode` value, otherwise `null`. An unreadable printer response throws `FormatException`.

## Changing the payment type: `PrintChangePaymentReceiptCommandAsync`

Moves `Amount` from `FromPayment` to `ToPayment` (for example a card payment that was actually paid in cash). Returns a `PrintResponse` with `DocumentType.Cash`.

```csharp
var change = await printer.PrintChangePaymentReceiptCommandAsync(new ChangePayment
{
    FromPayment = PaidMode.CreditCard,
    ToPayment = PaidMode.LocalCash,
    Amount = 4500m,
}, ct);
```

- **Aee**: requires an open day (`DayClosedError`) and no open documents (`FiscalReceiptOpenedError` / `NonFiscalReceiptOpenedError`); checks `SalesOver24HoursError`. After printing, it reads the document back: if the printer reports a paper or cover problem, it retries every 5 seconds **until the cancellation token is cancelled** – pass a token with a timeout. An interrupted print gives `PrintInterruptedError`; if the document is read back as not completed, the call fails. `DocumentNumber` is the printer's receipt number.
- **eFP**: sends a single command; `DocumentNumber` contains the raw document data returned by the printer.

## Re-opening the day: `ReOpenDayAsync`

Used when the day has been open for more than 24 hours (`SalesOver24Hours`).

- **Aee**: the day must be open (`DayClosedError` otherwise). It prints the Z report (`PrintCloseDayAsync`) and then opens a new day with `tenders`, using the same rules as an opening pay-in.
- **eFP**: sends an open-fiscal-day command with `tenders` as given. It does **not** print a Z report first; call `PrintCloseDayAsync` before it if the day is still open.

See [Reporting and Compliance](Reporting-and-Compliance) for the Z report.

## Opening the drawer

`OpenDrawerAsync` sends the open-drawer command on both implementations. The implementations never send this command as part of other operations; the application decides when to call it.

`IPrinterContext.OpenDrawerForCanceledDocuments` tells you whether to open it after a sale printed with `documentCanceled: true`: `true` on Aee (a cancelled document is actually printed), `false` on eFP (nothing is printed).

`DrawerContentError` exists in the error types but is not returned by either implementation.

## Output type (eFP)

Pay-in, pay-out, other pay-in/out and change-payment documents on eFP use `EfpPrinterOptions.PaymentMovementReceiptOutputType` (default `DocumentOutputType.Paper`), not `IPrinterContext.OutputType`:

```json
{
  "EfpPrinterOptions": {
    "PrinterUri": "http://127.0.0.1:15001",
    "PaymentMovementReceiptOutputType": "Electronic"
  }
}
```

Aee always prints on paper. See [Hardware Settings](Hardware-Settings).

## Implementation notes (common pre-checks)

| Condition | Aee | eFP |
|---|---|---|
| Cover open / paper problem | `ClientError` with `CommandError` `"E234"` / `"E224"`, before and after printing | Reported by the printer |
| Display disconnected (not self-service) | – (not checked for cash operations) | `DisplayDisconnectedError` for every non-read command |

## Related pages

- [Fundamental Concepts](Fundamental-Concepts)
- [Payment Methods](Payment-Methods)
- [Reporting and Compliance](Reporting-and-Compliance)
- [Hardware Settings](Hardware-Settings)
- [Error Handling](Error-Handling)
