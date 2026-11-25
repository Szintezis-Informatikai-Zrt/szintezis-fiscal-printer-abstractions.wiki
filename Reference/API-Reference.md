# API Reference

Reference for the public API of the `CronisNext.FiscalPrinter.Abstractions` package (version 2.0.0, `net10.0`) and the public registration API of the two implementation packages. It was produced from the source of the abstractions repository; when this page and the XML documentation in the package disagree, the source wins.

Items marked **(new)** or **(renamed)** changed compared to the previous public version. See the [Migration Guide](Migration-Guide) for the complete list.

## Namespaces

| Namespace | Contents |
|---|---|
| `CronisNext.FiscalPrinter.Interfaces` | `IFiscalPrinterService` |
| `CronisNext.FiscalPrinter.Contexts` | `IPrinterContext` |
| `CronisNext.FiscalPrinter.Plugins` | `IPrinterInitializationPlugin` **(new)** |
| `CronisNext.FiscalPrinter.Models` | Models (including the nested `Item`, `Payment` and `InvoiceCustomer` classes, and `CustomPayment`) |
| `CronisNext.FiscalPrinter.Enums` | Enums, except `PrinterStatusType` |
| `CronisNext.Enums` | `PrinterStatusType` (it ships in the Abstractions assembly but keeps this older namespace) |
| `CronisNext.FiscalPrinter.Events` | Event records |
| `CronisNext.FiscalPrinter.ErrorResults` | `ErrorBase`, the error classes and `ResponseParseError` |

The package depends on **FluentResults 4.0.0**. Every operation returns a FluentResults `Result` or `Result<T>`. See [Error Handling](Error-Handling).

---

## IFiscalPrinterService

`public interface IFiscalPrinterService` in `CronisNext.FiscalPrinter.Interfaces`.

Conventions:

- Every asynchronous member returns `ValueTask<Result>` or `ValueTask<Result<T>>`, except `InitializeAsync`, which returns `Task`. `GetMaxCustomPaymentCount` is synchronous.
- Every asynchronous member takes `CancellationToken cancellationToken = default` as its last parameter. The one exception is `RefreshStatusAsync(CancellationToken cancellationToken)`, which has **no default value**.
- `receiptNo` parameters are document numbers in the format `CCCC/RRRRR` (closure number / receipt number), as returned in `PrintResponse.DocumentNumber`.
- Both implementations register the service as **transient**, so state that must outlive a call (initialization, status, output type) lives in the singleton `IPrinterContext`.

Behaviour that differs between the legacy `Szintezis.FisCat.Aee` and the `Szintezis.FisCat.Aee.eFP` implementation is summarised on [Printer Implementations](Printer-Implementations).

### Lifecycle and status

| Signature | Description |
|---|---|
| `Task InitializeAsync(CancellationToken cancellationToken = default)` **(new)** | Initializes the printer service. Only the first call (tracked by the context) does any work. Legacy AEE runs the registered [initialization plugins](Initialization-Plugins) and does not contact the printer. eFP reads the printer status and does not run plugins. A failure puts the context into the `Error` state. |
| `ValueTask<Result> RefreshStatusAsync(CancellationToken cancellationToken)` | Reads the printer status and pushes it into `IPrinterContext.SetStatus`. If the read fails, the context is put into the error state. eFP also completes initialization if it has not completed yet. Nothing polls automatically. See [Status Monitoring](Status-Monitoring). |
| `ValueTask<Result<IReadOnlyDictionary<string, object>>> ReadDiagnAsync(CancellationToken cancellationToken = default)` **(new)** | Reads printer diagnostics as key/value pairs. The keys are printer-specific. Both implementations return `ApNum`. eFP keys are compared case-insensitively. |

### Configuration

See [System Configuration](System-Configuration), [Currency Configuration](Currency-Configuration) and [Payment Configuration](Payment-Configuration).

| Signature | Description |
|---|---|
| `ValueTask<Result> SetPropertiesAsync(Properties properties, CancellationToken cancellationToken = default)` | Writes the receipt and invoice limits, the Euro rate (if not null), the custom currencies and the custom payment names in one call. |
| `ValueTask<Result> SetReceiptLimitAsync(decimal receiptLimit, CancellationToken cancellationToken = default)` | Sets the maximum receipt total. |
| `ValueTask<Result> SetInvoiceLimitAsync(decimal invoiceLimit, CancellationToken cancellationToken = default)` | Sets the maximum invoice total. |
| `ValueTask<Result> SetEuroRateAsync(decimal euroRate, CancellationToken cancellationToken = default)` | Sets the Euro (`PaidMode.ForeignCash`) exchange rate. |
| `ValueTask<Result> SetCustomForeignCurrencyAsync(IList<Currency> currencies, CancellationToken cancellationToken = default)` | Writes the custom foreign currencies (`F1`–`F5`). Legacy AEE rejects more than 5 with `TooManyCurrenciesError`. |
| `ValueTask<Result> WriteCustomPaymentNameAsync(IList<string> customPaymentNames, CancellationToken cancellationToken = default)` | Writes the custom payment names (`U1`–`U8`). `U1` must be `"AFR"`. |
| `ValueTask<Result<List<string>>> ReadCustomPaymentNameAsync(CancellationToken cancellationToken = default)` | Reads the custom payment names. |
| `int GetMaxCustomPaymentCount()` **(new)** | Number of configurable custom payment slots. Both implementations return `7` (`U2`–`U8`; `U1` is reserved for `"AFR"`). |

### Sales receipts

See [Sales Receipts](Sales-Receipts).

| Signature | Description |
|---|---|
| `ValueTask<Result<PrintResponse>> PrintReceiptOpenAsync(string? receiptNo, bool documentCanceled = false, CancellationToken cancellationToken = default)` | Opens a fiscal receipt. On a retry, pass the `receiptNo` returned earlier. If that document already completed, the call fails with `AlreadyPrintedError`. `documentCanceled` is **(new)** on this method. |
| `ValueTask<Result<PrintResponse>> PrintReceiptAsync(Receipt receipt, string? receiptNo, bool documentCanceled = false, CancellationToken cancellationToken = default)` | Prints items, discounts, payments, footer and barcode, then closes the receipt. If `documentCanceled` is true, the document is cancelled instead of closed (see [Printer Implementations](Printer-Implementations)). Parameter renamed from `canceled`. |
| `ValueTask<Result> ReceiptCancelAsync(CancellationToken cancellationToken = default)` | Cancels the open fiscal receipt. |

### Invoices

See [Business Invoices](Business-Invoices).

| Signature | Description |
|---|---|
| `ValueTask<Result<PrintResponse>> PrintInvoiceOpenAsync(string? receiptNo, Customer customer, bool documentCanceled = false, CancellationToken cancellationToken = default)` | Opens a simplified invoice for `customer`. `documentCanceled` is **(new)** on this method. |
| `ValueTask<Result<PrintResponse>> PrintInvoiceAsync(Invoice invoice, string? receiptNo, string? invoiceNo, bool documentCanceled = false, CancellationToken cancellationToken = default)` | Prints and closes the invoice. The `invoiceNo` parameter is **(new)**. |
| `ValueTask<Result> InvoiceCancelAsync(CancellationToken cancellationToken = default)` | Cancels the open invoice. |

### Empties tickets

See [Empties Tickets](Empties-Tickets).

| Signature | Description |
|---|---|
| `ValueTask<Result<PrintResponse>> PrintEmptiesTicketOpenAsync(string? receiptNo, CancellationToken cancellationToken = default)` | Opens an empties (deposit return) ticket. eFP always prints it on paper. |
| `ValueTask<Result<PrintResponse>> PrintEmptiesTicketAsync(EmptiesTicket ticket, string? receiptNo, CancellationToken cancellationToken = default)` | Prints and closes the empties ticket. The former `canceled` parameter was removed. |
| `ValueTask<Result> EmptiesTicketCancelAsync(CancellationToken cancellationToken = default)` | Cancels the open empties ticket. |

### Returns and storno

See [Returns and Storno](Returns-and-Storno).

| Signature | Description |
|---|---|
| `ValueTask<Result<PrintResponse>> PrintReturnOpenAsync(string? receiptNo, ReturnReceipt returnReceipt, CancellationToken cancellationToken = default)` | Opens a return document for `returnReceipt.OriginalDocument`. On eFP, a null `OriginalDocument` opens an unreferenced return. |
| `ValueTask<Result<PrintResponse>> PrintReturnAsync(ReturnReceipt returnReceipt, string? receiptNo, CancellationToken cancellationToken = default)` | Adds the return items and closes the return with `Tenders`. On eFP, `receiptNo: null` opens and prints in one call. The former `canceled` parameter was removed. |
| `ValueTask<Result<PrintResponse>> PrintStornoAsync(StornoReceipt stornoReceipt, CancellationToken cancellationToken = default)` | Prints a storno (void) document that references an earlier document. |

### Non-fiscal documents

See [Non-Fiscal Documents](Non-Fiscal-Documents).

| Signature | Description |
|---|---|
| `ValueTask<Result<PrintResponse>> PrintNonFiscalAsync(NonFiscal nonFiscal, CancellationToken cancellationToken = default)` | Opens a non-fiscal document, prints the lines and barcode, and closes it. |
| `ValueTask<Result<PrintResponse>> AddNonFiscalAsync(NonFiscal nonFiscal, CancellationToken cancellationToken = default)` **(new)** | Prints lines (and, on eFP, the barcode) without opening or closing a document. On eFP it adds to an already open non-fiscal document and returns a `PrintResponse` with `DocumentType = NonFiscal`. Legacy AEE fails with `FiscalReceiptOpenedError` or `NonFiscalReceiptOpenedError` if a document is open, ignores `Barcode`, and on success returns a result whose `Value` is `null`. |
| `ValueTask<Result> NonFiscalCancelAsync(CancellationToken cancellationToken = default)` | Cancels the open non-fiscal document. |

### Cash operations and fiscal day

See [Cash Operations](Cash-Operations) and [Payment Processing](Payment-Processing).

| Signature | Description |
|---|---|
| `ValueTask<Result<string>> PayInReceiptAsync(IList<Tender> tenders, string? note, CancellationToken cancellationToken = default)` | Cash pay-in. If the fiscal day is not open, the day is opened with these tenders. Returns the data string the printer reports for the document. |
| `ValueTask<Result<string>> OtherPayInReceiptAsync(OtherPayIn otherPayin, CancellationToken cancellationToken = default)` | Pay-in with a `PayInType` reason. |
| `ValueTask<Result<string>> PayOutReceiptAsync(IEnumerable<Tender> tenders, string? note, CancellationToken cancellationToken = default)` | Cash pay-out. |
| `ValueTask<Result<string>> OtherPayOutReceiptAsync(OtherPayOut otherPayout, CancellationToken cancellationToken = default)` | Pay-out with a `PayOutType` reason. |
| `ValueTask<Result<PrintResponse>> PrintChangePaymentReceiptCommandAsync(ChangePayment changePayment, CancellationToken cancellationToken = default)` | Moves an amount from one payment mode to another (`DocumentType.Cash`). |
| `ValueTask<Result<List<PaymentResponse>>> ReadXDataAsync(CancellationToken cancellationToken = default)` | Reads the drawer contents per payment mode. |
| `ValueTask<Result<string>> ReOpenDayAsync(IList<Tender> tenders, CancellationToken cancellationToken = default)` | Re-opens the fiscal day with opening tenders. Legacy AEE closes the open day (Z report) and opens a new one, and fails with `DayClosedError` if no day is open. eFP sends an open-day command with the tenders. |
| `ValueTask<Result> OpenDrawerAsync(CancellationToken cancellationToken = default)` | Opens the cash drawer. |

### Reports and document queries

See [Reporting and Compliance](Reporting-and-Compliance).

| Signature | Description |
|---|---|
| `ValueTask<Result> PrintCloseDayAsync(CancellationToken cancellationToken = default)` | Prints the Z report and closes the fiscal day. |
| `ValueTask<Result> PrintCashierReportAsync(CancellationToken cancellationToken = default)` | Prints the X daily report. |
| `ValueTask<Result<string>> ReadReportPrintDataAsync(ReadReportType ReadReportType, CancellationToken cancellationToken = default)` | Reads report data as a string. The parameter name really is `ReadReportType` (capital R), so a named argument is written `ReadReportType: ReadReportType.XDailyReport`. |
| `ValueTask<Result<string>> ReadDocumentAsync(ReadDocument readDocument, CancellationToken cancellationToken = default)` **(renamed)** | Reads the content of a stored document. Formerly `ReadReceiptCommandAsync`. |
| `ValueTask<Result<bool>> IsDocumentCanceledAsync(ReadDocument readDocument, CancellationToken cancellationToken = default)` **(renamed)** | `true` if the document was cancelled. Formerly `IsReceiptCanceledAsync`. |
| `ValueTask<Result<bool>> IsDocumentSuccessfullyPrintedAsync(ReadDocument readDocument, CancellationToken cancellationToken = default)` | `true` if the document completed. The parameter type changed to `ReadDocument`. |

### Electronic receipts, reprint and QR code (new)

See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint).

| Signature | Description |
|---|---|
| `ValueTask<Result> ReprintLastOutputAsync(CancellationToken cancellationToken = default)` **(new)** | eFP: cancels any open fiscal or non-fiscal document, then reprints the last output. Legacy AEE: fails with `ReceiptReprintNotSupportedError`. |
| `ValueTask<Result> RedisplayReceiptQrCodeAsync(CancellationToken cancellationToken = default)` **(new)** | eFP: displays the QR code of the last receipt again. Legacy AEE: fails with `ReceiptQrCodeRedisplayNotSupportedError`. |

### Customer display

See [Customer Display](Customer-Display). All members return `ValueTask<Result>`.

| Signature | Description |
|---|---|
| `DisplayItemAsync(DisplayItem receiptItem, CancellationToken cancellationToken = default)` | Shows an item line (name, quantity and unit, value). |
| `DisplayTotalAsync(DisplayTotal receiptTotal, CancellationToken cancellationToken = default)` | Shows the total (`Összesen:`). |
| `DisplayPayableAsync(DisplayTotal payable, CancellationToken cancellationToken = default)` | Shows the amount payable (`Fizetendő:`). |
| `DisplayPaymentAsync(DisplayPayment receiptPayment, CancellationToken cancellationToken = default)` | Shows a payment and the remaining amount. |
| `DisplayPaymentBackAsync(DisplayPaymentBack receiptPayment, CancellationToken cancellationToken = default)` | Shows the change (`Visszajáró:`). |
| `DisplayDiscountAsync(DisplayDiscount receiptDiscount, CancellationToken cancellationToken = default)` | Shows a discount (`Engedmény`). |
| `DisplayTextAsync(DisplayText displayText, CancellationToken cancellationToken = default)` | Shows two lines of free text. |
| `DisplayTextAsync(string displayText, int time = 1000000, bool lineBreakOnSpace = false, CancellationToken cancellationToken = default)` | Shows free text, wrapped by the implementation. An empty string fails with `DisplayTextError`. |
| `DisplayCloseStateAsync(CancellationToken cancellationToken = default)` | "Register closed" screen. |
| `DisplayOpenStateAsync(CancellationToken cancellationToken = default)` | Welcome screen. |
| `DisplayGoodbyeMessageAsync(CancellationToken cancellationToken = default)` | Goodbye message. |
| `DisplayRegisterLockedAsync(CancellationToken cancellationToken = default)` | "Register locked" screen. |
| `DisplayWaitAsync(CancellationToken cancellationToken = default)` | "Please wait" screen. |
| `DisplayCustomerOKAsync(CancellationToken cancellationToken = default)` | "Customer added" confirmation. |
| `ClearDisplayAsync(CancellationToken cancellationToken = default)` | Clears the display text. |
| `ClearCustomerDisplayAsync(CancellationToken cancellationToken = default)` **(new)** | eFP: sends the clear-customer-display command. Legacy AEE: does nothing and returns `Ok`. |

---

## IPrinterContext

`public interface IPrinterContext` in `CronisNext.FiscalPrinter.Contexts`. Each implementation registers it as a **singleton** (one per registration or service key). See [Core Architecture](Core-Architecture) and [Status Monitoring](Status-Monitoring).

| Member | Description |
|---|---|
| `DocumentOutputType OutputType { get; }` **(new)** | Output type selected for the next sales receipt or invoice. Initial value: `Electronic`. |
| `bool SupportsElectronicReceipts { get; }` **(new)** | Legacy AEE `false`, eFP `true`. |
| `bool OpenDrawerForCanceledDocuments { get; }` **(new)** | Whether the app should open the drawer for a cancelled sales document. Legacy AEE `true`, eFP `false`. |
| `bool CanReprint { get; }` **(new)** | Whether the last output can be reprinted. Always `false` on legacy AEE. |
| `void SetOutputType(DocumentOutputType outputType)` **(new)** | Selects the output type. Publishes `DocumentOutputTypeChangedEvent` when the value changes. eFP also clears `CanReprint`. |
| `void SwapOutputType()` **(new)** | Toggles between `Paper` and `Electronic`. |
| `void EnableReprint()` **(new)** | Marks the last output as reprintable. Does nothing on legacy AEE. |
| `bool Initialized { get; }` | `true` when initialization succeeded **and** `Status` is not null. |
| `PrinterStatusType State { get; }` | `Initializing`, `Usable`, `Warning` or `Error`. |
| `PrinterStatus? Status { get; }` | Last known detailed status. |
| `Task UntilInitialized(CancellationToken cancellationToken)` | Completes when initialization finishes, **whether it succeeded or failed**. Check `Initialized` afterwards. |
| `bool TryBeginInitialization()` **(new)** | Implementation use: returns `false` if initialization is in progress or already succeeded. Otherwise sets the state to `Initializing`, publishes `PrinterStateChangedEvent` and returns `true`. |
| `void CompleteInitialization()` **(new)** | Implementation use: marks success and sets an all-`false` status (state `Usable`). |
| `void FailInitialization()` **(new)** | Implementation use: marks failure (a later `InitializeAsync` may retry) and calls `SetErrorState`. |
| `void SetErrorState()` | Sets state `Error` and publishes `PrinterStateChangedEvent`. eFP sets `Status.ErrorComm = true`. Legacy AEE sets an all-`false` status. |
| `void SetStatus(PrinterStatus? status)` | Sets `State` to `Warning` if any of the following is true, otherwise `Usable`: (`VfdDisplayDisconnected` and not `SelfServiceMode`), `PrinterCover`, `PaperError`, `SalesOver24Hours`, `LowBattery`, `PrintingMechanismFailure`, `UserSuspend`, `ErrorComm`. Publishes `PrinterStateChangedEvent` only if the status value changed. `null` is treated as an all-`false` status. |
| `void PushWarning(string message)` | Publishes `PrinterWarningEvent(message)`. |

The removed `void Initialize()` is replaced by `IFiscalPrinterService.InitializeAsync`. Applications normally only read the state, call `SetOutputType`, `SwapOutputType` and `EnableReprint`, and await `UntilInitialized`. The `TryBegin…`, `Complete…`, `Fail…`, `SetErrorState` and `SetStatus` members are meant for implementations and plugins.

---

## IPrinterInitializationPlugin (new)

`public interface IPrinterInitializationPlugin` in `CronisNext.FiscalPrinter.Plugins`. See [Initialization Plugins](Initialization-Plugins).

| Member | Description |
|---|---|
| `int Order { get; }` | Execution order; lower values run first. The documented convention is `0` for normal plugins. The interface has no default implementation. |
| `Task<bool> InitializeAsync(IPrinterContext printerContext, CancellationToken cancellationToken)` | Return `true` on success. Returning `false` or throwing fails initialization (context state `Error`) and skips the remaining plugins. `OperationCanceledException` also fails initialization and is rethrown. |

Plugins are resolved from DI as `IEnumerable<IPrinterInitializationPlugin>` and **run only by the legacy `Szintezis.FisCat.Aee` implementation**. eFP ignores them.

---

## Models

Namespace `CronisNext.FiscalPrinter.Models`. "Req." means a C# `required` member that must be set in the object initializer. Collections default to empty lists.

### Receipt

`public sealed class Receipt`

| Property | Type | Req. | Default |
|---|---|---|---|
| `Barcode` | `string` | yes | |
| `TotalAmount` | `decimal` | yes | |
| `Items` | `List<Receipt.Item>` | | `[]` |
| `Payments` | `List<Receipt.Payment>` | | `[]` |
| `Rounding` **(new)** | `decimal` | | `0` |
| `TaxDiscounts` | `List<TaxDiscount>` | | `[]` |
| `NonFiscalRows` | `List<NonFiscalLine>` | | `[]` |

eFP does not use `Rounding`. Legacy AEE adds a zero `LocalCash` payment when `Rounding < 0` and the last payment is not cash.

`Receipt.Item` (sealed)

| Property | Type | Req. | Default |
|---|---|---|---|
| `ShortName` | `string` | yes | |
| `SalesUnitTypeCode` | `string` | yes | |
| `Precision` | `int` | | `0` |
| `Quantity` | `decimal` | | `0` |
| `GrossPrice` | `decimal` | | `0` |
| `GrossValue` | `decimal` | | `0` |
| `VatCode` | `string` | yes | |
| `Cancelled` | `bool` | | `false` |
| `Discounts` | `List<Discount>` | | `[]` |

`Receipt.Payment` (sealed): `Amount` (`decimal`, required), `PaidMode` (`PaidMode`, default `LocalCash`).

### Invoice

`public sealed class Invoice`. It has the same properties as `Receipt`, plus `Customer`:

| Property | Type | Req. | Default |
|---|---|---|---|
| `Barcode` | `string` | yes | |
| `TotalAmount` | `decimal` | yes | |
| `Customer` | `Invoice.InvoiceCustomer` | yes | |
| `Items` | `List<Invoice.Item>` | | `[]` |
| `Payments` | `List<Invoice.Payment>` | | `[]` |
| `Rounding` **(new)** | `decimal` | | `0` |
| `TaxDiscounts` | `List<TaxDiscount>` | | `[]` |
| `NonFiscalRows` | `List<NonFiscalLine>` | | `[]` |

- `Invoice.Item` (sealed) has the same properties as `Receipt.Item`, plus `ProductCode` (`string`, **required**).
- `Invoice.Payment` (sealed) has the same properties as `Receipt.Payment`.
- `Invoice.InvoiceCustomer` (sealed) has the same 8 string properties as `Customer` (below), each defaulting to `""`.

### Customer

`public class Customer`. All properties are `string` and default to `""`: `TaxRefNum`, `CustomerName`, `PostCode`, `City`, `Address`, `StreetType`, `HouseNumber`, `Comment`. The former `ToString()` override was removed.

### EmptiesTicket

`public sealed class EmptiesTicket`

| Property | Type | Req. | Default |
|---|---|---|---|
| `TotalAmount` | `decimal` | yes | |
| `Barcode` | `string` | yes | |
| `Items` | `List<EmptiesTicket.Item>` | | `[]` |

`EmptiesTicket.Item` (sealed) has the properties `ShortName` (req.), `SalesUnitTypeCode` (req.), `Precision`, `Quantity`, `GrossPrice`, `GrossValue`, `ProductCode` (req.), `VatCode` (req.) and `Cancelled` (default `false`).

### ReturnReceipt

`public sealed class ReturnReceipt`

| Property | Type | Req. | Default |
|---|---|---|---|
| `TotalAmount` | `decimal` | yes | |
| `OriginalDocument` | `OriginalDocument?` | | `null` |
| `ReturnReason` | `string` | yes | |
| `Customer` | `Customer` | yes | |
| `Tenders` | `List<Tender>` | | `[]` |
| `Rounding` **(new)** | `decimal` | | `0` |
| `NonFiscalRows` **(new)** | `List<NonFiscalLine>` | | `[]` |
| `Items` | `List<ReturnReceipt.Item>` | | `[]` |

`ReturnReceipt.Item` (sealed) has the properties `ShortName` (req.), `SalesUnitTypeCode` (req.), `Quantity`, `GrossPrice`, `ProductCode` (req.) and `VatCode` (req.). The former `Index` property was removed.

`ReturnReason` is a `string`, not the `ReturnReason` enum. eFP accepts an enum member name (for example `"FaultyGoods"`), its numeric code (`"1"`–`"3"`), an empty value (treated as `Other`), or `"3"` followed by free text. Any other value throws `ArgumentException`.

### OriginalDocument

`public class OriginalDocument`

| Property | Type | Req. |
|---|---|---|
| `APNumber` | `string` | yes |
| `ReceiptDate` | `DateOnly` | yes (the initializer value of today is overridden because the member is required) |
| `OriginalDocumentType` **(renamed)** | `OriginalDocumentType` | yes |
| `ReceiptNo` | `string` | yes, format `CCCC/RRRRR` |

### StornoReceipt

`public sealed class StornoReceipt`

| Property | Type | Req. | Default |
|---|---|---|---|
| `ApNumber` | `string` | yes | |
| `ReceiptDate` | `DateOnly` | | today |
| `OriginalDocumentType` **(renamed)** | `OriginalDocumentType` | | `FiscalReceipt` |
| `ReceiptNo` | `string` | yes | |
| `StornoReason` | `string` | | `"Other"` |
| `Tenders` **(new)** | `List<Tender>` | | `[]` |
| `Items` **(new)** | `List<Invoice.Item>` | | `[]` |
| `TaxDiscounts` **(new)** | `List<TaxDiscount>` | | `[]` |
| `Customer` | `Customer` | yes | |
| `NonFiscalRows` **(new)** | `List<NonFiscalLine>` | | `[]` |

The former `Amount` property was removed; use `Tenders`. `StornoReason` is a `string`, not the `StornoReason` enum. Legacy AEE validates that `ApNumber` matches the printer (`BadAPNumberError`) and that `ReceiptNo` is 10 characters with `/` at index 4 (`BadReceiptNoError`).

### ReadDocument (renamed from ReadReceipt)

`public sealed class ReadDocument`

| Property | Type | Req. |
|---|---|---|
| `DocumentMode` | `DocumentReadMode` | yes |
| `OriginalDocumentType` | `OriginalDocumentType?` | no |
| `ClosureNumber` | `int` | yes |
| `DocumentNumber` | `int` | yes |

### PrintResponse

`public sealed class PrintResponse`

| Property | Type | Description |
|---|---|---|
| `ApNumber` | `string?` | Apparatus (AP) number of the printer. |
| `DocumentNumber` **(renamed)** | `string?` | Document number `CCCC/RRRRR`. Formerly `ReceiptNo`. |
| `InvoiceNo` | `string?` | Invoice number (invoices). |
| `DocumentType` **(renamed)** | `DocumentType` | Formerly `ReceiptType`. |
| `ManualReprintRequired` **(new)** | `bool` | eFP: `true` when the document is fiscally complete but its paper output failed (paper or cover problem at close), so the operator should reprint it. Always `false` on legacy AEE. |
| `PrinterStatus` **(new)** | `PrinterStatus?` | eFP: the status after the document was closed. Legacy AEE: `null`. |

### PrinterStatus

`public sealed class PrinterStatus : IEquatable<PrinterStatus>`. All of the following are `required bool`: `VfdDisplayDisconnected`, `PrinterCover`, `PaperError`, `SalesOver24Hours`, `PrintingMechanismFailure`, `LowBattery`, `UserSuspend`, `DayOpened`, `SelfServiceMode` **(new)**. `ErrorComm` is a non-required `bool`. `Equals` compares all ten flags.

### Configuration models

| Type | Properties |
|---|---|
| `Properties` (sealed) | `decimal ReceiptTotalMaxValue`, `decimal InvoiceTotalMaxValue`, `decimal? EuroRate`, `IList<Currency> Currencies = []`, `IList<CustomPayment> CustomPaymentNames = []` |
| `CustomPayment` (sealed, declared in `Properties.cs`) | `required string Name`, `required byte CustomOrder` |
| `Currency` (sealed) | `string? Name`, `decimal Rate` |

In `SetPropertiesAsync`, eFP writes `CustomPaymentNames` ordered by `CustomOrder`. Legacy AEE ignores `CustomOrder`: it writes `"AFR"` to `U1` and the first seven names in list order to `U2`–`U8`, after removing characters other than letters (including Hungarian accented letters) and digits.

### Payment and cash models

| Type | Properties |
|---|---|
| `Tender` (sealed) | `PaidMode PaidMode`, `decimal Amount` |
| `Discount` (sealed) | `DiscountMode DiscountMode`, `decimal Amount`, `decimal OriginalValue`, `bool IsPercentage`, `string? Comment` |
| `TaxDiscount` (sealed) | `TaxDiscountMode TaxDiscountMode`, `decimal Amount`, `decimal OriginalValue`, `bool IsPercentage`, `string? Comment`, `required string TaxLetter`, `string? Collector = "00"` |
| `OtherPayIn` (sealed) | `required PayInType PayInType`, `required CopyType CopyType`, `string? Note`, `List<Tender> Tenders = []` |
| `OtherPayOut` (sealed) | `required PayOutType PayOutType`, `required CopyType CopyType`, `string? Note`, `List<Tender> Tenders = []` |
| `ChangePayment` (sealed) | `PaidMode FromPayment`, `PaidMode ToPayment`, `required decimal Amount`, `string? Note` |
| `PaymentResponse` (sealed) | `required string Name`, `required decimal Amount`, `PaidMode? PaidMode` |

### Non-fiscal models

| Type | Properties |
|---|---|
| `NonFiscal` (sealed) | `string? Barcode`, `List<NonFiscalLine> NonFiscalLines = []` |
| `NonFiscalLine` (sealed) | `NonFiscalStyle Style = AlignLeft`, `required string Line` |

### Display models

| Type | Properties |
|---|---|
| `DisplayItem` (sealed) | `int Time = 300`, `required string ShortName`, `decimal Value`, `decimal Quantity`, `required string SalesUnitCode`, `int Precision`, `required string CurrencySign` |
| `DisplayTotal` (sealed) | `int Time = 300`, `decimal Value`, `int DecimalPlaces`, `required string CurrencySign` |
| `DisplayPaymentBack` (sealed) | `int Time = 300`, `decimal Value`, `int DecimalPlaces`, `required string CurrencySign` |
| `DisplayPayment` (sealed) | `int Time = 300`, `required string PaymentInstrumentName`, `decimal PayValue`, `int PayDecimalPlaces`, `required string PayCurrencySign`, `decimal Remainder`, `int DecimalPlaces`, `required string CurrencySign` |
| `DisplayDiscount` (sealed) | `decimal? Percentage`, `decimal Amount`, `string? CurrencySign`, `int DecimalPlaces = 0` |
| `DisplayText` (sealed) | `int Time = 1000000`, `string Line1 = ""`, `string Line2 = ""` |

### Models not used by the service interface

The following types ship in the package, but no `IFiscalPrinterService` member takes or returns them:

| Type | Properties |
|---|---|
| `StornoDocument` (sealed) **(new)** | `required string ApNumber`, `DateOnly ReceiptDate` (today), `OriginalDocumentType OriginalDocumentType`, `required string ReceiptNo`, `string StornoReason = "Other"`, `List<Tender> Tenders`, `required Customer Customer`, `List<NonFiscalLine> NonFiscalLines`, `string? StornoApNumber`, `string? StornoReceiptNo` |
| `FinancialCheck` (sealed) | `required int CloudId`, `required string Cashiername`, `List<PaymentRequest> Payments` |
| `PaymentRequest` (sealed) | `string Name = ""`, `decimal Amount`, `int DecPlaces` |
| `SubTotal` (sealed) | `decimal TotalAmount`, `TaxAmountA` … `TaxAmountE` (all `decimal`) |
| `TableRow` (sealed) | `required string Style`, `required string Text` |

---

## Enums

Namespace `CronisNext.FiscalPrinter.Enums`, except `PrinterStatusType`. Where a member has a `[Display(Name = …)]` code, the code is shown in brackets; these are the printer protocol codes.

| Enum | Members |
|---|---|
| `PrinterStatusType` (namespace `CronisNext.Enums`) | `Usable`, `Error`, `Warning`, `Initializing` |
| `DocumentOutputType` **(new)** | `Paper = 0`, `Electronic = 1` |
| `DocumentType` **(renamed from `ReceiptType`)** | `Normal = 0`, `Invoice = 1`, `Recycle = 2`, `Return = 3`, `Storno = 4`, `Pharmacy = 5`, `Restaurant = 6`, `FreeStorno = 7` (was `FreeStrono`), `FreeReturn = 8`, `Cash = 9`, `NonFiscal = 10`, `EmptiesTicket = 11` |
| `DocumentReadMode` **(renamed from `ReceiptModes`)** | `Sale = 1`, `MoneyMovement = 2`, `Return = 3`, `Storno = 4` |
| `OriginalDocumentType` **(renamed from `OriginalReceiptType`)** | `FiscalReceipt` [F], `SimplifiedInvoice` [I] |
| `PaidMode` | `LocalCash` [P], `CreditCard` [N], `ForeignCash` [F0] (Euro), `CustomForeignCurrency01`–`05` [F1–F5], `OtherPayment01`–`08` [O1–O8], `CustomPayment01`–`08` [U1–U8] |
| `DiscountMode` | `AmountDiscount` [D], `AmountSurcharge` [I], `PercentageDiscount` [M], `PercentageSurcharge` [P] |
| `TaxDiscountMode` | `TaxAmountDiscount` [TD], `TaxAmountSurcharge` [TI], `TaxPercentageDiscount` [TM], `TaxPercentageSurcharge` [TP] |
| `ReadReportType` | `XTaxReport` [T], `XCollectorReport` [C], `XDailyReport` [X], `XDepartReport` [D], `XPluReport` [P], `XClerkReport` [K], `ZDayCloseReport` [Z] |
| `CopyType` | `NotPrint = 0`, `OneCopy = 1`, `TwoCopies = 2` |
| `PayInType` | `ChangeMoney = 0`, `CashierDeposit = 1`, `FeeCollection = 2`, `LotteryTicketSales = 3`, `Prepayment = 4`, `CashRegisterDeficit = 5`, `Tip = 6`, `OtherCashIn = 7`, `PaymentTypeChange = 8` |
| `PayOutType` | `Skim = 0`, `PayOutToCashier = 1`, `PayPutCheq = 2` (spelled this way in the source), `GiftCardPayOut = 3`, `SalaryPayOut = 4`, `SalesDeposit = 5`, `PostCost = 6`, `OtherFee = 7`, `BuyGoods = 8`, `TotalPayOut = 9`, `OtherPayOut = 10`, `PaymentTypeChange = 11` |
| `ReturnReason` | `FaultyGoods = 1`, `PurchaseCanceled = 2`, `Other = 3` |
| `StornoReason` | `Other = 0`, `PurchaseCanceled = 1`, `BadInput = 2`, `BadPayment = 3`, `ProductOutOfStock = 4`, `BadDocumentType = 5`, `AbortPaying = 6`, `BadCustomerData = 7`, `TestPurchases = 8` |
| `NonFiscalStyle` `[Flags]` | `AlignLeft = 1`, `AlignCenter = 2`, `AlignRight = 4`, `Bold = 8`, `DoubleHeight = 16`, `UnderLine = 32` |

Implementations only return the `DocumentType` values `Normal`, `Invoice`, `Return`, `Storno`, `Cash`, `NonFiscal` and `EmptiesTicket`.

---

## Events

Namespace `CronisNext.FiscalPrinter.Events`. All events are `sealed record`s. They are delivered to the `Action<object>` that you supply through `eventPublisherConfiguration` at registration time; pattern-match on the type. See [Event-Driven Architecture](Event-Driven-Architecture).

| Event | Published when |
|---|---|
| `PrinterStateChangedEvent(PrinterStatusType State, PrinterStatus Status)` | Initialization begins, `SetErrorState` is called, or `SetStatus` receives a status that differs from the current one. The `Status` parameter is **(new)**. |
| `PrinterWarningEvent(string Message)` | `IPrinterContext.PushWarning` is called. |
| `DocumentOutputTypeChangedEvent(DocumentOutputType OutputType)` **(new)** | `SetOutputType` or `SwapOutputType` changes the output type. |

No other events exist.

---

## Errors

Namespace `CronisNext.FiscalPrinter.ErrorResults`. When each error occurs is described in [Error Handling](Error-Handling).

### ErrorBase

```csharp
public abstract class ErrorBase : FluentResults.Error
{
    public abstract string ErrorCode { get; }
    public abstract new string Message { get; }
}
```

The constructor adds metadata `"ErrorCode"` = `ErrorCode`. For every error the `ErrorCode` equals the class name, with one exception: `SubTotalMismatchError` keeps the code `"SubTotalMisMatchError"`.

> `Message` is redeclared with `new`. `ErrorBase` returns it whenever the error is read as `IError` (for example `result.Errors[0].Message`) and in `ToString()`, so all of these give the same text. If you derive your own error from `ErrorBase`, you can set `Message` in the constructor or compute it from properties; nothing else is needed.

### Error classes

| Class | Constructor | `Message` | Extra members and metadata |
|---|---|---|---|
| `AlreadyPrintedError` | `()` | `Already printed.` | |
| `AutomaticCancellationFailedError` **(new)** (not sealed) | `(IReadOnlyList<IError> reasons)` | `Automatic cancellation failed.` | `reasons` are added to `Reasons` |
| `BadAPNumberError` | `()` | `Bad AP number.` | |
| `BadClosureNumberError` | `()` | `Bad closure number.` | |
| `BadReceiptNoError` | `()` | `Bad receiptNo.` | |
| `ClientError` | `(IReadOnlyList<IError> reasons)` | `FisCat client returned errors: …` | `reasons` are added to `Reasons`. eFP adds metadata `"Status"` (raw printer status). |
| `CommandError` (not sealed) | `(string responseCode, string responseMessage)` | `Printer returned error code: {code} with error message: {message}.` | properties `ResponseCode` and `ResponseMessage`, with metadata of the same names. |
| `CustomPaymentNameTooLongError` | `()` | `Custom payment name is too long.` | |
| `DayClosedError` | `()` | `Day closed.` | |
| `DayOpenedError` | `()` | `Day opened.` | |
| `DepositTicketAlreadyExistsError` | `()` | `Deposit ticket already exists.` | |
| `DisplayDisconnectedError` | `()` | `Display disconnected.` | |
| `DisplayTextError` | `()` | `Display text error.` | |
| `DrawerContentError` (not sealed) | `(PaidMode paidMode)` | `Drawer content is insufficient: {PaidMode}` | property and metadata `PaidMode` |
| `FirstCustomPaymentNameError` | `()` | `First custom payment name error.` | |
| `FiscalReceiptNotOpenedError` | `()` | `Fiscal receipt not opened.` | |
| `FiscalReceiptOpenedError` | `()` | `Fiscal receipt opened.` | |
| `InvalidVatCodeError` | `()` | `Invalid Vat code error.` | |
| `NonFiscalReceiptOpenedError` | `()` | `Non fiscal receipt opened.` | |
| `PaperError` | `()` | `No paper.` | |
| `PrintInterruptedError` | `()` | `Print operation was interrupted.` | |
| `PrinterCoverError` | `()` | `Printer cover.` | |
| `ReceiptAlreadyExistsError` | `()` | `Receipt already exists.` | |
| `ReceiptNumberError` (not sealed) | `(string errorMessage)` | `errorMessage` | |
| `ReceiptQrCodeRedisplayNotSupportedError` **(new)** | `()` | `The configured fiscal printer does not support receipt QR code redisplay.` | |
| `ReceiptReprintNotSupportedError` **(new)** | `()` | `The configured fiscal printer does not support receipt reprinting.` | |
| `SalesOver24HoursError` | `()` | `Sales over 24 hours.` | |
| `SubTotalMismatchError` **(renamed from `SubTotalMisMatchError`)** | `(decimal _expected, decimal _actual)` | `Subtotal mismatch. Expected: …, Actual: …` | properties `Expected` and `Actual` (`decimal`, settable), with metadata of the same names. `ErrorCode` is `"SubTotalMisMatchError"`. |
| `TooManyCurrenciesError` | `()` | `Too many currencies.` | |
| `TooManyCustomPaymentNamesError` | `()` | `Too many custom payment names error.` | |

`ResponseParseError(string value, Type targetType)` (sealed) derives directly from `FluentResults.Error`, not `ErrorBase`, so it has no `ErrorCode`. Its message is `Failed to parse '{value}' to {TargetType.Name}.`, and it exposes the properties `Value` and `TargetType`.

---

## Registration APIs of the implementations

The implementation packages are closed source. Only their registration API is public. See [Installation and Setup](Installation-and-Setup) and [Printer Implementations](Printer-Implementations).

### Legacy AEE: `Szintezis.FisCat.Aee`

```csharp
namespace Szintezis.FisCat.Aee.Extensions;

public static class ServiceExtensions
{
    public static IServiceCollection AddFisCatPrinter(
        this IServiceCollection serviceCollection,
        Func<IServiceProvider, Action<object>> eventPublisherConfiguration,
        Action<FisCatPrinterOptions, IServiceProvider>? configureAction = null,
        Action<FisCatPrinterOptions, IServiceProvider>? postConfigureAction = null,
        object? serviceKey = null);
}

public sealed class FisCatPrinterOptions
{
    public Uri BaseAddress { get; set; } = new Uri("http://127.0.0.1:15000");
}
```

The options are bound from the configuration section `"FisCatPrinterOptions"`.

Telemetry: the activity source is `"Szintezis.FisCat.Aee"`. To enable it:

```csharp
using CronisNext.Core.Telemetry; // namespace of the helper

tracerProviderBuilder.AddFisCatInstrumentation();
```

### eFP: `Szintezis.FisCat.Aee.eFP`

```csharp
namespace Szintezis.FisCat.Aee.Efp;

public static class EfpServiceExtensions
{
    public const string ActivitySourceName = "Szintezis.FisCat.Aee.Efp";

    public static IServiceCollection AddEfpPrinter(
        this IServiceCollection services,
        Func<IServiceProvider, Action<object>> eventPublisherConfiguration,
        Action<EfpPrinterOptions, IServiceProvider>? configureAction = null,
        Action<EfpPrinterOptions, IServiceProvider>? postConfigureAction = null,
        object? serviceKey = null);
}

namespace Szintezis.FisCat.Aee.Efp.Configuration;

public sealed class EfpPrinterOptions
{
    public Uri PrinterUri { get; set; } = new("http://127.0.0.1:15001");
    public DocumentOutputType PaymentMovementReceiptOutputType { get; set; } = DocumentOutputType.Paper;
}
```

The options are bound from the configuration section `"EfpPrinterOptions"`. Requests go to `{PrinterUri}/Request2`. To enable telemetry: `tracerProviderBuilder.AddSource(EfpServiceExtensions.ActivitySourceName)`.

### Common registration behaviour

- The options are bound with `BindConfiguration`, then `configureAction` runs, then `postConfigureAction`.
- `IFiscalPrinterService` is registered as **transient** (a telemetry proxy around the real service). `IPrinterContext` is registered as a **singleton** with `TryAdd`. The typed `HttpClient` has a **30 s** timeout.
- When `serviceKey` is `null`, the registrations are normal (not keyed). With a key, they are keyed services: resolve them with `GetRequiredKeyedService<IFiscalPrinterService>(key)` or `[FromKeyedServices(key)]`. If you register both implementations in one container, give each a distinct key.
- `ILogger<T>` is resolved, so call `AddLogging()` (the generic host does this for you). eFP also registers `TimeProvider.System` with `TryAdd`.
- You need to add the OpenTelemetry SDK and exporter packages yourself.

## Related pages

- [Migration Guide](Migration-Guide): the list of renamed and removed members
- [Error Handling](Error-Handling): when each error occurs
- [Printer Implementations](Printer-Implementations): behaviour differences between the implementations
- [Core Architecture](Core-Architecture): how the service, context and plugins fit together
