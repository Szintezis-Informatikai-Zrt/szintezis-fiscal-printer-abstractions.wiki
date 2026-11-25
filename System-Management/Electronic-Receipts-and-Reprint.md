# Electronic Receipts and Reprint

The eFP printer can issue sales receipts and simplified invoices **electronically** instead of on paper. It can also reprint the last output and show the last receipt's QR code again. The legacy (Aee) implementation always prints on paper and reports the reprint/QR functions as not supported.

This page covers:

- choosing the output with `IPrinterContext` (`DocumentOutputType`)
- `DocumentOutputTypeChangedEvent`
- `PrintResponse.ManualReprintRequired` and `PrintResponse.PrinterStatus`
- the manual reprint flow (`EnableReprint`, `CanReprint`, `ReprintLastOutputAsync`)
- `RedisplayReceiptQrCodeAsync`

## DocumentOutputType

```csharp
namespace CronisNext.FiscalPrinter.Enums;

public enum DocumentOutputType
{
    Paper = 0,
    Electronic = 1,
}
```

## Context API

On `IPrinterContext` (namespace `CronisNext.FiscalPrinter.Contexts`):

| Member | Description |
|---|---|
| `DocumentOutputType OutputType { get; }` | Output used for the next sales receipt / invoice. **Default: `Electronic`** (in both implementations) |
| `bool SupportsElectronicReceipts { get; }` | eFP: `true`. Legacy: `false` |
| `void SetOutputType(DocumentOutputType)` | Selects the output. Publishes `DocumentOutputTypeChangedEvent` only if the value changed. On eFP it also clears `CanReprint`, even when the value is unchanged |
| `void SwapOutputType()` | Toggles between `Paper` and `Electronic` (same effects as `SetOutputType`) |
| `bool CanReprint { get; }` | eFP: `true` after `EnableReprint()` until the next `SetOutputType`/`SwapOutputType`. Legacy: always `false` |
| `void EnableReprint()` | eFP: sets `CanReprint = true`. Legacy: no-op |

The context is a singleton, so the selection is shared by everything that uses the same printer registration. The selection is **not** reset automatically after a document. If your UI offers "paper this time", call `SetOutputType(DocumentOutputType.Electronic)` again after the receipt.

On the legacy implementation `OutputType` can still be set and the event is still published, but printing ignores it.

### DocumentOutputTypeChangedEvent

```csharp
namespace CronisNext.FiscalPrinter.Events;
public sealed record DocumentOutputTypeChangedEvent(DocumentOutputType OutputType);
```

It is delivered through the registration's `eventPublisherConfiguration` callback, like the other events (see [Event-Driven Architecture](Event-Driven-Architecture)). The callback runs while the context holds its lock, so keep the handler short.

## Which documents use the selection (eFP)

| Document | Output on eFP |
|---|---|
| Sales receipt (`PrintReceiptOpenAsync`) | `IPrinterContext.OutputType`, read when the receipt is opened |
| Simplified invoice (`PrintInvoiceOpenAsync`) | `IPrinterContext.OutputType`, read when the invoice is opened |
| Returns, storno, empties tickets | always `Paper` |
| Pay-in, pay-out, other pay-in/out, payment type change | `EfpPrinterOptions.PaymentMovementReceiptOutputType` (default `Paper`) |
| Non-fiscal documents, X/Z reports | paper |

`PaymentMovementReceiptOutputType` is set at registration, or from the `EfpPrinterOptions` configuration section:

```csharp
using CronisNext.FiscalPrinter.Enums;
using Szintezis.FisCat.Aee.Efp;

services.AddEfpPrinter(
    sp => evt => { /* publish events */ },
    configureAction: (options, sp) =>
        options.PaymentMovementReceiptOutputType = DocumentOutputType.Electronic);
```

## PrintResponse fields

| Property | Legacy Aee | eFP |
|---|---|---|
| `bool ManualReprintRequired` | always `false` | `true` when the document was fiscally completed but its paper output is (probably) incomplete (see below) |
| `PrinterStatus? PrinterStatus` | `null` | status read after closing the document. The service also pushes it into `IPrinterContext` (`SetStatus`) |

On eFP, `ManualReprintRequired` is set when:

- **Sales receipts and invoices:** the document was opened with `Paper` output, and after a successful close the printer reports no paper, paper fetched/jammed, or cover open.
- **Returns, storno and empties tickets** (always paper): the close command failed with the printer's paper error `F224` or cover error `F234`. These documents are already fiscally complete at that point, so the call returns **`Ok`** with `ManualReprintRequired = true`, and `PrinterStatus.PaperError` / `PrinterCover` set to show the cause. They can also be flagged when the status after a successful close shows a paper/cover problem.

A close error on a sales receipt or invoice is **not** turned into `ManualReprintRequired`. It is returned as a failure, and the normal retry flow applies (see [Sales Receipts](Sales-Receipts)).

When `documentCanceled: true` is passed to `PrintReceiptAsync`/`PrintInvoiceAsync`, eFP sends nothing to the printer, and `ManualReprintRequired` is `false`.

## Reprint and QR code

```csharp
ValueTask<Result> ReprintLastOutputAsync(CancellationToken cancellationToken = default);
ValueTask<Result> RedisplayReceiptQrCodeAsync(CancellationToken cancellationToken = default);
```

| | Legacy Aee | eFP |
|---|---|---|
| `ReprintLastOutputAsync` | fails with `ReceiptReprintNotSupportedError` | Reads the status. A communication error (`ErrorComm`) fails with `ClientError`. Cancels an open fiscal receipt and an open non-fiscal document, if any, then reprints the last output |
| `RedisplayReceiptQrCodeAsync` | fails with `ReceiptQrCodeRedisplayNotSupportedError` | Sends the redisplay-QR-code command |

Both errors are in `CronisNext.FiscalPrinter.ErrorResults`. `ReprintLastOutputAsync` does **not** check `CanReprint`. Your application decides when to offer reprinting, and `EnableReprint`/`CanReprint` are a flag you can use for that decision. Note that the reprint cancels any document that is currently open on the printer, so call it only between documents. On eFP both methods are blocked with `DisplayDisconnectedError` while the customer display is disconnected (see [Status Monitoring](Status-Monitoring#display-disconnected-blocking)).

## Full example

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.ErrorResults;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;

public sealed class CheckoutService(IFiscalPrinterService printer, IPrinterContext context)
{
    // 1. Let the operator/customer choose; fall back to paper if the printer cannot do electronic.
    public void ChooseOutput(bool customerWantsPaper) =>
        context.SetOutputType(customerWantsPaper || !context.SupportsElectronicReceipts
            ? DocumentOutputType.Paper
            : DocumentOutputType.Electronic);

    // 2. Print.
    public async Task<Result<PrintResponse>> PrintAsync(Receipt receipt, CancellationToken ct)
    {
        var open = await printer.PrintReceiptOpenAsync(receiptNo: null, cancellationToken: ct);
        if (open.IsFailed)
            return Result.Fail(open.Errors);

        var printed = await printer.PrintReceiptAsync(receipt, open.Value.DocumentNumber, cancellationToken: ct);
        if (printed.IsFailed)
            return printed;

        // 3. The receipt is fiscally complete. Was the paper copy damaged?
        if (printed.Value.ManualReprintRequired)
        {
            var status = printed.Value.PrinterStatus;
            // Tell the operator what to fix, e.g.:
            // status?.PaperError == true  -> "Insert paper"
            // status?.PrinterCover == true -> "Close the printer cover"
            context.EnableReprint();
        }

        return printed;
    }

    // 4. Called from the "Reprint" button once the operator has fixed the paper/cover.
    public async Task<Result> ReprintAsync(CancellationToken ct)
    {
        if (!context.CanReprint)
            return Result.Fail("Nothing to reprint.");

        await printer.RefreshStatusAsync(ct);
        if (context.Status is { PaperError: true } or { PrinterCover: true })
            return Result.Fail("Fix the paper / cover first.");

        var reprint = await printer.ReprintLastOutputAsync(ct);
        if (reprint.HasError<ReceiptReprintNotSupportedError>())
            return Result.Fail("This printer cannot reprint.");

        if (reprint.IsSuccess)
            context.SetOutputType(context.OutputType); // clears CanReprint (eFP), output unchanged

        return reprint;
    }

    // Optional: show the e-receipt QR code again (eFP).
    public async Task<Result> ShowQrAgainAsync(CancellationToken ct)
    {
        var r = await printer.RedisplayReceiptQrCodeAsync(ct);
        return r.HasError<ReceiptQrCodeRedisplayNotSupportedError>()
            ? Result.Fail("Not supported by this printer.")
            : r;
    }
}
```

## Implementation notes

| | Legacy Aee | eFP |
|---|---|---|
| `SupportsElectronicReceipts` | `false` | `true` |
| Electronic receipts/invoices | no (always paper) | yes, via `OutputType` |
| Payment movement output | paper | `EfpPrinterOptions.PaymentMovementReceiptOutputType` |
| `CanReprint` / `EnableReprint` | always `false` / no-op | tracked, cleared by `SetOutputType`/`SwapOutputType` |
| `ManualReprintRequired` | always `false` | see above |
| `PrintResponse.PrinterStatus` | `null` | set after close |
| `ReprintLastOutputAsync` | `ReceiptReprintNotSupportedError` | supported |
| `RedisplayReceiptQrCodeAsync` | `ReceiptQrCodeRedisplayNotSupportedError` | supported |

## Related pages

- [Printer Implementations](Printer-Implementations)
- [Sales Receipts](Sales-Receipts)
- [Business Invoices](Business-Invoices)
- [Status Monitoring](Status-Monitoring)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Error Handling](Error-Handling)
