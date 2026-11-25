# CronisNext Fiscal Printer Library

`CronisNext.FiscalPrinter.Abstractions` is a .NET 10 library that defines one API for Hungarian fiscal printers: sales receipts, simplified invoices, returns and storno, empties tickets, cash movements, X/Z reports, document lookup, customer display and printer status. Your application codes against `IFiscalPrinterService` and `IPrinterContext`; a printer implementation package does the talking to the hardware.

## Packages

| Package | What it is | Source |
|---|---|---|
| `CronisNext.FiscalPrinter.Abstractions` | Interfaces, models, enums, errors and events. Ships XML docs. | Open: [this repository](https://github.com/Szintezis-Informatikai-Zrt/szintezis-fiscal-printer-abstractions) |
| `Szintezis.FisCat.Aee.eFP` | Implementation for FisCat AEE printers driven through the eFP endpoint. Electronic receipts, reprint, QR code redisplay. | Closed (binary package) |
| `Szintezis.FisCat.Aee` | Legacy implementation for the FisCat AEE service. Supports initialization plugins. | Closed (binary package) |

All packages are published to GitHub Packages; see [Installation & Setup](Installation-and-Setup). To pick an implementation, see [Printer Implementations](Printer-Implementations).

**Upgrading from the previous version?** Several types and members were renamed (`ReceiptType` → `DocumentType`, `ReadReceipt` → `ReadDocument`, `PrintResponse.ReceiptNo` → `DocumentNumber`, ...). Start with the [Migration Guide](Migration-Guide).

## Documentation

### Getting started
- [Installation & Setup](Installation-and-Setup) – package feed, registration, configuration
- [Quick Start Guide](Quick-Start-Guide) – initialize, open the day, print a receipt, X and Z report
- [Core Architecture](Core-Architecture) – service, context, events, results, keyed registration
- [Printer Implementations](Printer-Implementations) – legacy AEE vs eFP: capabilities and behaviour differences
- [Migration Guide](Migration-Guide) – changes since the previous public version

### Core concepts
- [Fundamental Concepts](Fundamental-Concepts) – fiscal day, document types and numbers, open → print flow, retries
- [Payment Methods](Payment-Methods) – the 24 `PaidMode` values, tenders and payments
- [Currency Handling](Currency-Handling) – Euro and custom foreign currencies

### Documents
- [Sales Receipts](Sales-Receipts)
- [Business Invoices](Business-Invoices)
- [Returns and Storno](Returns-and-Storno)
- [Cash Operations](Cash-Operations) – pay-in, pay-out, change of payment method, drawer, re-opening the day
- [Empties Tickets](Empties-Tickets)
- [Non-Fiscal Documents](Non-Fiscal-Documents)

### Operation
- [Status Monitoring](Status-Monitoring) – initialization, printer state, status refresh, diagnostics
- [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint) – paper/electronic output, manual reprint, QR code redisplay
- [Payment Processing](Payment-Processing)
- [Reporting and Compliance](Reporting-and-Compliance) – X/Z reports, report data, reading past documents
- [Customer Display](Customer-Display)

### Configuration
- [System Configuration](System-Configuration) – `Properties`, receipt and invoice limits
- [Currency Configuration](Currency-Configuration)
- [Payment Configuration](Payment-Configuration) – custom payment names
- [Hardware Settings](Hardware-Settings) – printer addresses, options, telemetry

### Integration
- [Blazor Integration](Blazor-Integration)
- [MAUI Integration](MAUI-Integration)
- [Background Services](Background-Services)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Initialization Plugins](Initialization-Plugins)

### Reference
- [API Reference](API-Reference)
- [Error Handling](Error-Handling)
- [Best Practices](Best-Practices)
- [Troubleshooting Guide](Troubleshooting-Guide)

## At a glance

```csharp
using CronisNext.FiscalPrinter.Interfaces;
using Szintezis.FisCat.Aee.Efp;

builder.Services.AddEfpPrinter(sp => evt => Console.WriteLine(evt)); // events: state, warnings, output type

// ...
var printer = app.Services.GetRequiredService<IFiscalPrinterService>();
await printer.InitializeAsync();

var report = await printer.PrintCashierReportAsync();   // X report
if (report.IsFailed)
    Console.WriteLine(string.Join("; ", report.Errors));
```

Every operation returns a FluentResults `Result`; expected printer problems are failures, not exceptions. See [Error Handling](Error-Handling).

## Requirements

- .NET 10 (`net10.0`)
- A FisCat AEE printer reachable over HTTP: the eFP endpoint (default `http://127.0.0.1:15001`) or the legacy FisCat AEE service (default `http://127.0.0.1:15000`)
