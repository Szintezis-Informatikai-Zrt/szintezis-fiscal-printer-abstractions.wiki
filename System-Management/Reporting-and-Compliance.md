# Reporting and Compliance

The library gives access to the reports and stored documents of the fiscal printer:

- printing the daily X report (`PrintCashierReportAsync`) and the Z report that closes the fiscal day (`PrintCloseDayAsync`)
- reading report data (`ReadReportPrintDataAsync`)
- reading drawer totals (`ReadXDataAsync`)
- reading stored documents and checking their outcome (`ReadDocumentAsync`, `IsDocumentCanceledAsync`, `IsDocumentSuccessfullyPrintedAsync`)
- reading diagnostics (`ReadDiagnAsync`)

The library has no compliance or audit features of its own (no validation engines, archiving or scheduled reports). The fiscal printer keeps the fiscal records and reports to the tax authority. Any scheduling or archiving is application code.

## Reports

```csharp
ValueTask<Result> PrintCashierReportAsync(CancellationToken cancellationToken = default); // X (daily) report
ValueTask<Result> PrintCloseDayAsync(CancellationToken cancellationToken = default);      // Z report, closes the fiscal day
```

| | Legacy Aee | eFP |
|---|---|---|
| X report (`PrintCashierReportAsync`) | Checks the status first. Fails with `DayClosedError` if the day is not open, `FiscalReceiptOpenedError` / `NonFiscalReceiptOpenedError` if a document is open, and `ClientError` wrapping `CommandError("E234")` (cover) or `CommandError("E224")` (paper). Then prints the X daily report | Sends the "general report, X daily" command. Errors are what the printer returns |
| Z report (`PrintCloseDayAsync`) | Same checks as above, then prints the Z report. After printing, a cover/paper problem is returned as `ClientError` with `E234`/`E224` | Sends the "general report, Z" command. Errors are what the printer returns |

A Z report closes the fiscal day. Afterwards, sales need a new day opening (opening cash via `PayInReceiptAsync`, see [Cash Operations](Cash-Operations)). When `PrinterStatus.SalesOver24Hours` is set, the day must be closed. `ReOpenDayAsync` exists for that case (see [Payment Processing](Payment-Processing#card-payments-when-opening-the-day) for the per-implementation behaviour).

```csharp
var z = await printer.PrintCloseDayAsync(ct);
if (z.IsFailed)
{
    if (z.HasError<DayClosedError>())
    {
        // Nothing to close (legacy implementation).
    }
    else if (z.HasError<CommandError>(out var commandErrors))
    {
        // e.g. ResponseCode "E224" (paper) / "E234" (cover) on the legacy implementation
    }
    return;
}
```

## ReadReportPrintDataAsync

```csharp
ValueTask<Result<string>> ReadReportPrintDataAsync(ReadReportType ReadReportType, CancellationToken cancellationToken = default);
```

The parameter is literally named `ReadReportType` (relevant only for named arguments). Both implementations send the report type code to the printer's "read report print data" command and return the response data string **unchanged**. The format is defined by the printer. The library does not parse it. On eFP this is a read command, so it still works while the customer display is disconnected.

| `ReadReportType` | Code | Report |
|---|---|---|
| `XTaxReport` | `T` | X tax report |
| `XCollectorReport` | `C` | X collector report |
| `XDailyReport` | `X` | X daily report |
| `XDepartReport` | `D` | X department report |
| `XPluReport` | `P` | X PLU report |
| `XClerkReport` | `K` | X clerk report |
| `ZDayCloseReport` | `Z` | Z day-close report |

```csharp
var data = await printer.ReadReportPrintDataAsync(ReadReportType.XDailyReport, ct);
if (data.IsSuccess)
    File.WriteAllText("x-daily.txt", data.Value);
```

## ReadXDataAsync: drawer totals

```csharp
ValueTask<Result<List<PaymentResponse>>> ReadXDataAsync(CancellationToken cancellationToken = default);
```

`PaymentResponse`: `required string Name`, `required decimal Amount`, `PaidMode? PaidMode`.

| | Legacy Aee | eFP |
|---|---|---|
| Preconditions | Reads the status first. Cover/paper problems fail with `ClientError` (`E234`/`E224`) | none |
| Entries | One entry for each payment returned by the printer's drawer-data read | `LocalCash`, `ForeignCash`, `CreditCard` (always present), plus one entry for each other payment / custom payment / currency the printer returns. Names are mapped to `PaidMode` names (`OtherPayment01`…, `CustomPayment01`…). A currency entry uses its 3-letter code as `Name` and `PaidMode = null` |
| Malformed response | error result | throws `FormatException` |

```csharp
var drawer = await printer.ReadXDataAsync(ct);
if (drawer.IsSuccess)
{
    foreach (var p in drawer.Value)
        Console.WriteLine($"{p.Name,-20} {p.Amount,12:N2} {p.PaidMode}");
}
```

## Reading stored documents

```csharp
ValueTask<Result<string>> ReadDocumentAsync(ReadDocument readDocument, CancellationToken cancellationToken = default);
ValueTask<Result<bool>>   IsDocumentCanceledAsync(ReadDocument readDocument, CancellationToken cancellationToken = default);
ValueTask<Result<bool>>   IsDocumentSuccessfullyPrintedAsync(ReadDocument readDocument, CancellationToken cancellationToken = default);
```

### ReadDocument

| Property | Type | Notes |
|---|---|---|
| `DocumentMode` | `DocumentReadMode` (required) | `Sale` = 1, `MoneyMovement` = 2, `Return` = 3, `Storno` = 4 |
| `OriginalDocumentType` | `OriginalDocumentType?` | `FiscalReceipt` or `SimplifiedInvoice`. Required by eFP for `Sale`/`Return`/`Storno` and must be `null` for `MoneyMovement`. Ignored by the legacy implementation |
| `ClosureNumber` | `int` (required) | The `CCCC` part of a document number `CCCC/RRRRR` |
| `DocumentNumber` | `int` (required) | The `RRRRR` part |

`PrintResponse.DocumentNumber` uses the `"CCCC/RRRRR"` format. Split it to build a `ReadDocument`:

```csharp
static ReadDocument ToReadDocument(string documentNumber, DocumentReadMode mode, OriginalDocumentType? type)
{
    var parts = documentNumber.Split('/');
    return new ReadDocument
    {
        DocumentMode = mode,
        OriginalDocumentType = type,
        ClosureNumber = int.Parse(parts[0]),
        DocumentNumber = int.Parse(parts[1]),
    };
}

var doc = ToReadDocument("0042/00017", DocumentReadMode.Sale, OriginalDocumentType.FiscalReceipt);

var text = await printer.ReadDocumentAsync(doc, ct);
var printed = await printer.IsDocumentSuccessfullyPrintedAsync(doc, ct);
if (printed.IsSuccess && printed.Value)
{
    // The document was completed.
}
```

Supported combinations on eFP (anything else fails with "The document type is missing or unsupported for this eFP lookup."):

| `DocumentMode` | `OriginalDocumentType` |
|---|---|
| `Sale` | `FiscalReceipt` or `SimplifiedInvoice` |
| `Return` | `FiscalReceipt` or `SimplifiedInvoice` |
| `Storno` | `FiscalReceipt` or `SimplifiedInvoice` |
| `MoneyMovement` | `null` |

### How the outcome checks work

| Method | Legacy Aee | eFP |
|---|---|---|
| `ReadDocumentAsync` | Returns the document data string from the printer | Same |
| `IsDocumentCanceledAsync` | `true` only when `DocumentMode == Sale` and the document text contains the printer's receipt or simplified-invoice interruption marker. Always `false` for other modes | Parses the document's `CNC` flag: `1` → `true`, `0` → `false`. A missing, duplicated or invalid flag → failed result |
| `IsDocumentSuccessfullyPrintedAsync` | Reads the `CNC` flag: `false` only when it is `1`. A missing or unreadable flag gives `true` | Parses the `CNC` flag: `0` → `true`, `1` → `false`. A missing, duplicated or invalid flag → failed result |

Because the legacy checks are lenient, do not treat `IsDocumentSuccessfullyPrintedAsync == true` on that implementation as proof that the document exists. Use `ReadDocumentAsync` if you need the content.

The implementations run similar checks internally when they recover an interrupted document (for example before returning `AlreadyPrintedError`). See [Sales Receipts](Sales-Receipts) and [Error Handling](Error-Handling).

## Diagnostics

`ReadDiagnAsync` returns printer-specific key/value data, including the AP number (`ApNum`) and, on the legacy implementation, Z counters (`LastZ`, `CurrentZ`, `LastZTime`) and data-transmission fields. See [Status Monitoring](Status-Monitoring#diagnostics-readdiagnasync) for the full key list.

```csharp
var diag = await printer.ReadDiagnAsync(ct);
if (diag.IsSuccess && diag.Value.TryGetValue("LastZ", out var lastZ))   // legacy implementation key
    Console.WriteLine($"Last Z: {lastZ}");
```

## Implementation notes

| | Legacy Aee | eFP |
|---|---|---|
| X/Z precondition checks in the library | yes (day open, no open document, cover, paper) | no, the printer decides |
| `ReadReportPrintDataAsync` | raw printer data | raw printer data |
| `ReadDocument.OriginalDocumentType` | ignored | required (except `MoneyMovement`) |
| `IsDocumentCanceledAsync` | text marker, `Sale` only | `CNC` flag, strict |
| `IsDocumentSuccessfullyPrintedAsync` | `CNC != 1` (lenient) | `CNC == 0` (strict) |
| Diagnostics keys | fixed list | printer-defined |

## Related pages

- [Cash Operations](Cash-Operations)
- [Status Monitoring](Status-Monitoring)
- [Sales Receipts](Sales-Receipts)
- [Returns and Storno](Returns-and-Storno)
- [Error Handling](Error-Handling)
- [API Reference](API-Reference)
