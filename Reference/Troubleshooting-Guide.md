# Troubleshooting Guide

Each problem below lists the symptom, the cause and the fix. The error types and codes are explained in [Error Handling](Error-Handling); the behaviour differences between the two implementations are summarised in [Printer Implementations](Printer-Implementations).

**Before you start:** log every failed result together with its nested reasons (`ClientError` → `CommandError.ResponseCode`), and enable logging for the implementation's categories. Both implementations log through `ILogger<T>`; the legacy implementation also logs each request and response at `Information` level. If you use OpenTelemetry, add the activity sources (`AddFisCatInstrumentation()` for legacy AEE, `AddSource(EfpServiceExtensions.ActivitySourceName)` for eFP).

---

## Installation and startup

### Package restore fails (401 Unauthorized / NU1101)

**Symptom:** `dotnet restore` reports `401 (Unauthorized)` for `nuget.pkg.github.com`, or `NU1101: Unable to find package CronisNext.FiscalPrinter.Abstractions` / `Szintezis.FisCat.Aee` / `Szintezis.FisCat.Aee.eFP`.

**Cause:** The packages are published to GitHub Packages (organisation `Szintezis-Informatikai-Zrt`). GitHub Packages requires authentication **even for reading**, and the feed may be missing from your `nuget.config`.

**Fix:**

1. Create a GitHub personal access token (classic) with the `read:packages` scope. The account must have access to the packages.
2. Add the feed with credentials:

```xml
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="szintezis" value="https://nuget.pkg.github.com/Szintezis-Informatikai-Zrt/index.json" />
  </packageSources>
  <packageSourceCredentials>
    <szintezis>
      <add key="Username" value="YOUR_GITHUB_USERNAME" />
      <add key="ClearTextPassword" value="%GITHUB_PACKAGES_TOKEN%" />
    </szintezis>
  </packageSourceCredentials>
</configuration>
```

3. On build servers, provide the token as a secret environment variable; don't commit it.

See [Installation and Setup](Installation-and-Setup).

### Package is not compatible with the project (NU1202)

**Cause:** All three packages target **`net10.0` only**.

**Fix:** Change the consuming project to `net10.0` (or a platform-specific `net10.0-*` target).

### `No service for type 'Microsoft.Extensions.Configuration.IConfiguration'` when resolving the printer

**Cause:** `AddFisCatPrinter` and `AddEfpPrinter` bind their options with `BindConfiguration("FisCatPrinterOptions")` / `BindConfiguration("EfpPrinterOptions")`, which needs an `IConfiguration` in the container. A bare `ServiceCollection` has none.

**Fix:** Use the generic host (or `WebApplication`/`MauiApp` builder), or register an `IConfiguration` yourself. Also call `services.AddLogging()` if no host does it for you, because both implementations resolve `ILogger<T>`.

---

## Connection

### Every call fails after a delay, or immediately with a connection error

**Symptoms:**

| Implementation | What you see |
|---|---|
| Legacy AEE | `ClientError` → `CommandError` with `ResponseCode` `"TIMEOUT"` (after up to 30 s) or `"ERROR"` (connection refused, non-success HTTP status, other transport failure) |
| eFP | `ClientError` → `CommandError` with `ResponseCode` `"Timeout"` (after 30 s), `"ConnectionError"`, or `"HTTP<status>"` (for example `"HTTP404"`) |

**Causes and fixes:**

- **Wrong address.** The legacy service uses `FisCatPrinterOptions.BaseAddress` (default `http://127.0.0.1:15000`). eFP uses `EfpPrinterOptions.PrinterUri` (default `http://127.0.0.1:15001`) and posts to `{PrinterUri}/Request2`. Check the configuration sections `FisCatPrinterOptions` / `EfpPrinterOptions`, and remember that `configureAction` and `postConfigureAction` run after binding and override it.
- **Wrong implementation for the device.** Make sure the registered package matches the printer software: `Szintezis.FisCat.Aee` for the legacy FisCat AEE service, `Szintezis.FisCat.Aee.eFP` for eFP.
- **Printer software not running, or blocked by a firewall.** Open the base address from the same machine or device, or check that something is listening on the port.
- **Android or emulator networking.** `127.0.0.1` means the device itself. Use the address under which the printer service is reachable from the device.

The `HttpClient` timeout is fixed at **30 seconds** in both implementations and is not part of the options.

---

## Initialization and state

### `State` stays `Initializing` and `UntilInitialized` never completes

**Cause:** Nothing calls `IFiscalPrinterService.InitializeAsync`. The library does not start initialization automatically.

**Fix:** Call it once at startup, for example from a hosted service (see [Background Services](Background-Services)):

```csharp
await printer.InitializeAsync(ct);
await printerContext.UntilInitialized(ct);   // completes on success or failure
if (!printerContext.Initialized) { /* state is Error */ }
```

On legacy AEE, calling only `RefreshStatusAsync` changes `State` to `Usable`/`Warning`, but `Initialized` stays `false` and `UntilInitialized` does not complete. On eFP, a successful `RefreshStatusAsync` also completes initialization.

### `State` is `Error` right after initialization

| Implementation | Cause | Fix |
|---|---|---|
| Legacy AEE | An [initialization plugin](Initialization-Plugins) returned `false` or threw. The remaining plugins were skipped. The log contains the plugin's type name. | Fix the plugin's precondition (for example the platform driver) and call `InitializeAsync` again. A failed initialization can be retried. |
| eFP | The status read during `InitializeAsync` failed, usually because the printer is unreachable (see [Connection](#connection)). | Fix the connection, then call `InitializeAsync` again or `RefreshStatusAsync`. |

Legacy AEE does not contact the printer during `InitializeAsync`. After success, `Status` is an all-`false` placeholder (including `DayOpened = false`) until the first `RefreshStatusAsync` or printer operation. Call `RefreshStatusAsync` after initialization if you display the status.

### Status never changes, or `State` changes without an event

- **Nothing polls the printer.** `Status` is updated only by `RefreshStatusAsync` and by the status reads inside operations (legacy AEE reads status before most operations; eFP updates it after a document is closed). If you need live status, call `RefreshStatusAsync` on a timer. See [Status Monitoring](Status-Monitoring).
- **`PrinterStateChangedEvent` is published only when the `Status` value changes.** On legacy AEE, `SetErrorState` stores an all-`false` status. If the next successful read is also all `false`, `State` goes back to `Usable` without an event. Read `IPrinterContext.State` after each refresh instead of relying only on events.

### Events never arrive

- The only delivery path is the `Action<object>` that your `eventPublisherConfiguration` returns (`sp => evt => …`). There is no `event` member to subscribe to. Check that the delegate forwards the objects to your handler, and that your handler pattern-matches the right types: `PrinterStateChangedEvent`, `PrinterWarningEvent`, `DocumentOutputTypeChangedEvent`.
- `DocumentOutputTypeChangedEvent` is raised only when the value actually changes.
- The delegate is called synchronously, sometimes while the context holds its internal lock. Keep the handler short, don't block in it, don't call back into the printer synchronously, and marshal to the UI thread yourself (Blazor `InvokeAsync`, MAUI `MainThread`).
- With keyed registrations, each key has its own context and publisher.

See [Event-Driven Architecture](Event-Driven-Architecture).

### Both implementations registered: wrong state or wrong capabilities

**Cause:** `AddFisCatPrinter` and `AddEfpPrinter` were both called **without** a `serviceKey`. `IPrinterContext` is added with `TryAdd`, so the **first** registration's context wins, while `IFiscalPrinterService` resolves to the **last** registration. The service then updates a context that belongs to the other implementation. As a result, `SupportsElectronicReceipts` is wrong, and events come from the wrong publisher.

**Fix:** Pass distinct `serviceKey`s and resolve the service and the context with the **same** key (`GetRequiredKeyedService<IFiscalPrinterService>(key)`, `GetRequiredKeyedService<IPrinterContext>(key)` or `[FromKeyedServices(key)]`). If you want un-keyed injection, forward the un-keyed types to the chosen keyed pair. See [Installation and Setup](Installation-and-Setup).

---

## Printer conditions

### `DisplayDisconnectedError`

**Cause:** The printer reports that the VFD customer display is disconnected, and the printer is not in self-service mode (`Status.VfdDisplayDisconnected = true`, `Status.SelfServiceMode = false`).

- Legacy AEE: the open and print methods (receipt, invoice, empties ticket, return, storno) and `DisplayItemAsync` fail.
- eFP: **every** command except read-only ones (status, diagnostics, drawer data, document, report data, custom payment names) fails. The check uses the last status the printer reported. If the condition appears in a command's response, that command has already been executed even though an error is returned.

**Fix:** Reconnect or power the customer display, then call `RefreshStatusAsync`. Reading the status is always allowed, and it updates the stored status so that commands are accepted again. Then retry the operation. On eFP, check with `ReadDocumentAsync`/`IsDocumentSuccessfullyPrintedAsync` whether a document affected by this already completed.

### Paper out or cover open

**Symptom:** `ClientError` → `CommandError` with `ResponseCode` `"E224"` (paper) or `"E234"` (cover) on legacy AEE, which checks the status before the operation, or the printer's `F224`/`F234` on eFP. `Status.PaperError` / `Status.PrinterCover` is `true` and `State` is `Warning`.

**Fix:** Load paper or close the cover, call `RefreshStatusAsync`, then retry. For documents that were being printed, follow the retry rules in [Error Handling](Error-Handling).

### `ManualReprintRequired` is `true` after a paper problem (eFP)

**Meaning:** The document is fiscally **complete**; only its paper output failed. This is reported as success. It applies to paper sales receipts and invoices that closed while a paper or cover problem was reported, and to returns, storno and empties tickets whose close returned `F224`/`F234`.

**Fix:** Do **not** print the document again; that would create a second fiscal document. Fix the paper or cover, then reprint the output with `ReprintLastOutputAsync` (eFP only). See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint).

### `AlreadyPrintedError` on a retry

**Meaning:** This is not a failure. The document you are retrying (identified by the `receiptNo` you passed) has already been completed by the printer. Mark it as done in your application using the number you saved, and don't print it again. See the retry pattern in [Error Handling](Error-Handling).

### `AutomaticCancellationFailedError` (legacy AEE)

**Cause:** An earlier receipt was left open, and the service could not cancel it before opening the new document.

**Fix:** Inspect `Reasons` (usually a paper, cover or connection problem). Fix it, call `ReceiptCancelAsync`, and retry.

### eFP return: "The return receipt cannot be safely resumed"

**Cause:** `PrintReturnAsync(returnReceipt, receiptNo)` with a non-null `receiptNo` only continues a return that was opened by the **same service instance**. `IFiscalPrinterService` is registered as transient, so a freshly resolved instance does not know the open return. Passing a saved number to `PrintReturnOpenAsync` returns `AlreadyPrintedError` if that return completed, and this error otherwise.

**Fix:** Keep one service instance for the open and print calls of a document, or call `PrintReturnAsync(returnReceipt, receiptNo: null)` to open and print in one call. See [Returns and Storno](Returns-and-Storno).

---

## Fiscal day

### `DayOpenedError` when writing configuration (legacy AEE)

**Cause:** `SetPropertiesAsync`, `SetReceiptLimitAsync`, `SetInvoiceLimitAsync`, `SetEuroRateAsync` and `SetCustomForeignCurrencyAsync` require the fiscal day to be **closed**.

**Fix:** Write the configuration before the day is opened (before the first pay-in), or after the Z report (`PrintCloseDayAsync`). `WriteCustomPaymentNameAsync` does not perform this check. eFP does not check either; the printer itself may reject the command with its own error code. See [System Configuration](System-Configuration).

### `SalesOver24HoursError` or `Status.SalesOver24Hours`

**Cause:** The fiscal day has been open for more than 24 hours. Legacy AEE refuses document operations with `SalesOver24HoursError`. eFP does not create this error; the condition is visible in `Status.SalesOver24Hours` after a status read, and any rejection comes from the printer as a `CommandError`.

**Fix:** Close the day with `PrintCloseDayAsync` (Z report), then open a new one with `PayInReceiptAsync` (it opens the day when it is closed), or use `ReOpenDayAsync(tenders)`. On legacy AEE, `ReOpenDayAsync` performs the close and the open in one call. See [Reporting and Compliance](Reporting-and-Compliance) and [Cash Operations](Cash-Operations).

### `DayClosedError` (legacy AEE)

**Cause:** A document, report or cash operation was attempted while no fiscal day was open.

**Fix:** Open the day with `PayInReceiptAsync`.

---

## Document content (legacy AEE)

| Error | Cause | Fix |
|---|---|---|
| `InvalidVatCodeError` | An item `VatCode` or a `TaxDiscount.TaxLetter` is not `A`–`E`. | Map your VAT categories to the printer's letters. |
| `SubTotalMismatchError` | The printer's subtotal differs from `TotalAmount`. The document has been cancelled. Compare `Expected` (your total) and `Actual` (the printer's). | Make `TotalAmount` match the sum the printer computes from price × quantity, discounts and tax discounts. |
| `FiscalReceiptNotOpenedError` | `Print…Async` was called without a successful `…OpenAsync` before it. | Call the matching open method first. |
| `FiscalReceiptOpenedError` / `NonFiscalReceiptOpenedError` | A document is still open on the printer. | Cancel it (`ReceiptCancelAsync`, `InvoiceCancelAsync`, `EmptiesTicketCancelAsync`, `NonFiscalCancelAsync`) and retry. |
| `FirstCustomPaymentNameError`, `TooManyCustomPaymentNamesError`, `CustomPaymentNameTooLongError` | `WriteCustomPaymentNameAsync`: the first name is not `"AFR"`, there are more than 8 names, or a name is longer than 13 characters. | See [Payment Configuration](Payment-Configuration). |
| `TooManyCurrenciesError` | More than 5 custom currencies. | See [Currency Configuration](Currency-Configuration). |

---

## Features missing on the legacy printer

### `ReceiptReprintNotSupportedError` / `ReceiptQrCodeRedisplayNotSupportedError`

**Cause:** The legacy `Szintezis.FisCat.Aee` implementation always returns these errors from `ReprintLastOutputAsync` and `RedisplayReceiptQrCodeAsync`.

**Fix:** Hide the actions when `IPrinterContext.SupportsElectronicReceipts` is `false` (and when `CanReprint` is `false`, which is always the case on legacy AEE).

### No electronic receipt is produced

- **Legacy AEE** never produces electronic receipts (`SupportsElectronicReceipts = false`). Its context still reports `OutputType = Electronic` by default, but every document is printed on paper. Base your UI on `SupportsElectronicReceipts`, not on `OutputType`.
- **eFP** applies `IPrinterContext.OutputType` only to sales receipts and invoices. Returns, storno and empties tickets are always printed on paper. Pay-in, pay-out and change payment use `EfpPrinterOptions.PaymentMovementReceiptOutputType` (default `Paper`). Set the output type **before** opening the document.

### A cancelled sale produced no document (eFP) or a cancelled document (legacy AEE)

With `documentCanceled: true`, legacy AEE prints the document and then cancels it on the printer. eFP returns `Ok` immediately without contacting the printer, so no fiscal document exists. Use `IPrinterContext.OpenDrawerForCanceledDocuments` to decide whether to open the drawer.

---

## Collecting information for support

- The failed result: error types, `ErrorCode` metadata, every `CommandError.ResponseCode`/`ResponseMessage`, and the eFP `"Status"` metadata on `ClientError`.
- `IPrinterContext.State` and `Status` at the time of the failure.
- The output of `ReadDiagnAsync` (`ApNum` and other printer-specific values).
- The implementation package and version, and the configured `BaseAddress`/`PrinterUri`.
- Logs (and traces, if enabled) around the failure.

## Related pages

- [Error Handling](Error-Handling)
- [Status Monitoring](Status-Monitoring)
- [Printer Implementations](Printer-Implementations)
- [Installation and Setup](Installation-and-Setup)
- [API Reference](API-Reference)
