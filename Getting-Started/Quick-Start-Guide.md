# Quick Start Guide

A minimal console program that initializes the printer, opens the fiscal day, prints a sales receipt, and prints an X and a Z report. It uses the **eFP** implementation; the differences for the legacy AEE implementation are called out where they matter.

## Prerequisites

- [Installation & Setup](Installation-and-Setup) done: package feed configured, project targets `net10.0`.
- An eFP endpoint reachable at `http://127.0.0.1:15001` (the default), or a FisCat AEE service at `http://127.0.0.1:15000` for the legacy implementation.
- Packages: `Szintezis.FisCat.Aee.eFP` and `Microsoft.Extensions.Hosting`.

## 1. Register the printer

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Enums;
using CronisNext.FiscalPrinter.ErrorResults;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Models;
using FluentResults;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Szintezis.FisCat.Aee.Efp;

var builder = Host.CreateApplicationBuilder(args);

// Every event published by the printer context arrives here (state changes, warnings, output type changes).
builder.Services.AddEfpPrinter(sp => evt => Console.WriteLine($"[printer] {evt}"));

using var host = builder.Build();

var printer = host.Services.GetRequiredService<IFiscalPrinterService>();
var context = host.Services.GetRequiredService<IPrinterContext>();
using var cts = new CancellationTokenSource(TimeSpan.FromMinutes(2));
var ct = cts.Token;
```

The printer address comes from the `EfpPrinterOptions` section of `appsettings.json` if present (see [Installation & Setup](Installation-and-Setup#configuration-appsettingsjson)).

**Legacy AEE:** `using Szintezis.FisCat.Aee.Extensions;` and `builder.Services.AddFisCatPrinter(sp => evt => ...)`; the rest of the program is unchanged.

## 2. Initialize and read the status

```csharp
await printer.InitializeAsync(ct);
await context.UntilInitialized(ct);   // completes when initialization succeeded OR failed

if (!context.Initialized)
{
    Console.WriteLine($"Printer initialization failed, state: {context.State}");
    return;
}

var status = await printer.RefreshStatusAsync(ct);
if (status.IsFailed)
{
    Console.WriteLine($"Cannot read printer status: {string.Join("; ", status.Errors)}");
    return;
}

Console.WriteLine($"State: {context.State}, day opened: {context.Status!.DayOpened}");
```

- **eFP:** `InitializeAsync` reads the printer status; on success the context is initialized and holds the real status.
- **Legacy AEE:** `InitializeAsync` runs the registered [initialization plugins](Initialization-Plugins) and does **not** contact the printer. The context then holds an all-false placeholder status, which is why the explicit `RefreshStatusAsync` call above matters.

Nothing polls the printer automatically; call `RefreshStatusAsync` whenever you need a fresh status (see [Status Monitoring](Status-Monitoring)).

## 3. Open the fiscal day

There is no separate "open day" method. `PayInReceiptAsync` opens the day with the given tenders as the opening cash when the day is closed (on an open day it records a normal pay-in):

```csharp
if (!context.Status!.DayOpened)
{
    var openDay = await printer.PayInReceiptAsync(
        [new Tender { PaidMode = PaidMode.LocalCash, Amount = 20_000m }],
        note: null,
        ct);

    if (openDay.IsFailed)
    {
        Console.WriteLine($"Opening the day failed: {string.Join("; ", openDay.Errors)}");
        return;
    }
}
```

## 4. Print a receipt

A sales receipt is printed in two calls on the **same** service instance: `PrintReceiptOpenAsync` opens the fiscal receipt and returns its number, `PrintReceiptAsync` adds items, payments and closes it.

```csharp
var receipt = new Receipt
{
    Barcode = "000123456789",        // printed as a barcode at the end of the receipt
    TotalAmount = 1_500m,
    Items =
    [
        new Receipt.Item
        {
            ShortName = "Coffee",
            SalesUnitTypeCode = "db",
            Quantity = 2,
            GrossPrice = 500m,
            GrossValue = 1_000m,
            VatCode = "C",           // VAT letter as configured in the printer
        },
        new Receipt.Item
        {
            ShortName = "Croissant",
            SalesUnitTypeCode = "db",
            Quantity = 1,
            GrossPrice = 500m,
            GrossValue = 500m,
            VatCode = "C",
        },
    ],
    Payments = [new Receipt.Payment { Amount = 1_500m, PaidMode = PaidMode.LocalCash }],
};

var sale = await PrintSaleAsync(printer, receipt, ct);
if (sale.IsSuccess)
{
    Console.WriteLine($"Printed {sale.Value.DocumentNumber} on AP {sale.Value.ApNumber}");

    if (sale.Value.ManualReprintRequired)
        Console.WriteLine("The receipt is fiscally closed, but the paper copy failed. Fix the paper/cover and reprint.");
}
else
{
    Console.WriteLine($"Receipt failed: {string.Join("; ", sale.Errors)}");
}
```

The print helper retries once and uses the document number to avoid printing the same sale twice:

```csharp
static async Task<Result<PrintResponse>> PrintSaleAsync(
    IFiscalPrinterService printer, Receipt receipt, CancellationToken ct)
{
    string? documentNumber = null;   // in a real application, persist this with the sale
    Result<PrintResponse> result = Result.Fail<PrintResponse>("Not attempted.");

    for (var attempt = 1; attempt <= 2; attempt++)
    {
        // On a retry, pass the number of the previous attempt.
        var open = await printer.PrintReceiptOpenAsync(documentNumber, cancellationToken: ct);

        if (open.HasError<AlreadyPrintedError>())
        {
            // The previous attempt was completed by the printer: treat as success.
            return Result.Ok(new PrintResponse { DocumentNumber = documentNumber, DocumentType = DocumentType.Normal });
        }

        if (open.IsFailed)
            return open;   // printer not ready (day closed, paper, cover, connection, ...)

        documentNumber = open.Value.DocumentNumber ?? documentNumber;   // "CCCC/RRRRR"

        result = await printer.PrintReceiptAsync(receipt, documentNumber, cancellationToken: ct);
        if (result.IsSuccess)
            return result;
    }

    return result;
}
```

How the retry behaves:

- If an item, payment or other step fails before the receipt is closed, the implementation cancels the open receipt and returns the errors; the next attempt replays the whole receipt.
- **Legacy AEE:** when `receiptNo` is passed to `PrintReceiptOpenAsync`, it always checks whether that document was completed and returns `AlreadyPrintedError` if so. `PrintReceiptAsync` also checks `TotalAmount` against the printer's subtotal (`SubTotalMismatchError`) and only accepts VAT codes `A`-`E` (`InvalidVatCodeError`).
- **eFP:** a receipt still open on the printer is closed (if interrupted) or cancelled. Then, when `receiptNo` is passed, that document is looked up and `AlreadyPrintedError` is returned if it completed. To check a past receipt explicitly, use `IsDocumentSuccessfullyPrintedAsync` (see [Sales Receipts](Sales-Receipts)).
- **eFP:** the receipt is issued on paper or electronically according to `context.OutputType` (default `Electronic`). Call `context.SetOutputType(DocumentOutputType.Paper)` before opening to force paper. See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint).

## 5. X report and Z report

```csharp
// X report (daily report, the day stays open)
var x = await printer.PrintCashierReportAsync(ct);
if (x.IsFailed)
    Console.WriteLine($"X report failed: {string.Join("; ", x.Errors)}");

// Z report: closes the fiscal day
var z = await printer.PrintCloseDayAsync(ct);
if (z.IsFailed)
    Console.WriteLine($"Z report failed: {string.Join("; ", z.Errors)}");
```

## 6. Handling failures

Every operation returns a FluentResults `Result` / `Result<T>`; expected printer problems are failures, not exceptions. Printer-specific errors are often wrapped in a `ClientError`, so check with `HasError<T>()`, which also searches nested reasons:

```csharp
static void Report(ResultBase result)
{
    if (result.IsSuccess)
        return;

    if (result.HasError<DayClosedError>())
        Console.WriteLine("The fiscal day is closed. Open it with PayInReceiptAsync.");
    else if (result.HasError<DisplayDisconnectedError>())
        Console.WriteLine("The customer display is disconnected.");
    else if (result.HasError<CommandError>(out var commandErrors))
        foreach (var error in commandErrors)
            Console.WriteLine($"Printer error {error.ResponseCode}: {error.ResponseMessage}");
    else
        Console.WriteLine(string.Join("; ", result.Errors));
}
```

Which concrete error type a given failure produces depends on the implementation; see [Error Handling](Error-Handling) and [Printer Implementations](Printer-Implementations).

Exceptions are still possible for programming errors (for example invalid arguments) and for cancellation via the `CancellationToken`.

## Next steps

- [Core Architecture](Core-Architecture) - service, context, events, keyed registration
- [Sales Receipts](Sales-Receipts) - discounts, tax discounts, non-fiscal rows, cancelled documents
- [Cash Operations](Cash-Operations) - pay-in, pay-out, re-opening the day
- [Reporting and Compliance](Reporting-and-Compliance) - reports and reading documents
- [Error Handling](Error-Handling)
