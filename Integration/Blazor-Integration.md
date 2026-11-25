# Blazor Integration

This page shows how to use the fiscal printer packages from a Blazor application: registration, injecting the services, reflecting printer events in components, a paper/electronic output toggle and a reprint button.

Everything in the examples that is not a library type (`PrinterEventNotifier`, `PrinterInitializer`, the components) is **application code**. You can copy it, but it is not shipped in any package.

## Which Blazor hosting model?

Both implementations talk to the printer over HTTP to a local endpoint (by default `http://127.0.0.1:15000` for `Szintezis.FisCat.Aee` and `http://127.0.0.1:15001` for `Szintezis.FisCat.Aee.eFP`). The services must therefore run in a .NET process that can reach that endpoint.

| Hosting model | Suitability |
|---|---|
| Blazor Server / Blazor Web App with interactive **server** rendering | Recommended. The services run in the server process next to the printer endpoint. |
| Blazor Hybrid (MAUI / WPF / WinForms `BlazorWebView`) | Works; the services run in the native app process. See [MAUI Integration](MAUI-Integration). |
| Blazor WebAssembly (in the browser) | Generally not appropriate. The code would run inside the browser sandbox, where `127.0.0.1` means the browser's machine and requests are subject to browser networking rules (CORS, mixed content). This is not a scenario the implementations are designed for. Run the printer services on a server/host process instead and expose your own API to the WASM client if you need one. |

In a server-side setup, remember that the printer endpoint is resolved **from the server's point of view**. If users connect from other machines, they all print to the printer attached to the server.

## Registration

The packages target **net10.0**. Register exactly one implementation (or use keyed registrations, see [Printer Implementations](Printer-Implementations)).

```csharp
// Program.cs (Blazor Web App, interactive server)
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Interfaces;
using Szintezis.FisCat.Aee.Efp;           // AddEfpPrinter
// using Szintezis.FisCat.Aee.Extensions; // AddFisCatPrinter (legacy AEE)

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();

// App-level notifier that components subscribe to (shown below).
builder.Services.AddSingleton<PrinterEventNotifier>();

// eFP implementation. Options bind from the "EfpPrinterOptions" configuration section.
builder.Services.AddEfpPrinter(
    eventPublisherConfiguration: sp =>
    {
        var notifier = sp.GetRequiredService<PrinterEventNotifier>();
        return evt => notifier.Publish(evt);
    });

// Legacy AEE alternative. Options bind from the "FisCatPrinterOptions" section.
// builder.Services.AddFisCatPrinter(
//     eventPublisherConfiguration: sp =>
//     {
//         var notifier = sp.GetRequiredService<PrinterEventNotifier>();
//         return evt => notifier.Publish(evt);
//     });

// Initialize the printer once at startup (see below).
builder.Services.AddHostedService<PrinterInitializer>();

var app = builder.Build();
// ... middleware, MapRazorComponents<App>().AddInteractiveServerRenderMode();
app.Run();
```

```json
// appsettings.json
{
  "EfpPrinterOptions": {
    "PrinterUri": "http://127.0.0.1:15001",
    "PaymentMovementReceiptOutputType": "Paper"
  }
}
```

What the registration gives you:

- `IFiscalPrinterService` – **transient**. Inject it freely into components; each injection is a new lightweight instance sharing the same context.
- `IPrinterContext` – **singleton**. All users/circuits see the same printer state.
- The `Action<object>` returned by `eventPublisherConfiguration` is created once (when the context is created) with the root service provider, so only resolve singletons in it.

### Initializing at startup

Nothing initializes the printer automatically. Call `InitializeAsync` once, for example from a hosted service:

```csharp
using CronisNext.FiscalPrinter.Interfaces;

public sealed class PrinterInitializer(IServiceProvider services) : IHostedService
{
    public async Task StartAsync(CancellationToken cancellationToken)
    {
        await using var scope = services.CreateAsyncScope();
        var printer = scope.ServiceProvider.GetRequiredService<IFiscalPrinterService>();
        await printer.InitializeAsync(cancellationToken);
    }

    public Task StopAsync(CancellationToken cancellationToken) => Task.CompletedTask;
}
```

`InitializeAsync` behaves differently per implementation (eFP reads the printer status; legacy AEE runs [initialization plugins](Initialization-Plugins) and does not contact the printer). For periodic status refresh see [Background Services](Background-Services).

## Forwarding events to components

The context publishes events by calling your `Action<object>` **synchronously**, on whatever thread changed the state, sometimes while holding an internal lock. Do not touch components directly from it. Instead, forward events to an app-level notifier and let each component marshal to its own render context with `InvokeAsync`.

```csharp
// Application code
public sealed class PrinterEventNotifier
{
    public event Action<object>? EventReceived;

    // Called by the printer context. Must be fast and must not throw.
    public void Publish(object evt)
    {
        try
        {
            EventReceived?.Invoke(evt);
        }
        catch
        {
            // Never let a UI subscriber break a printer operation.
        }
    }
}
```

The three event types are (namespace `CronisNext.FiscalPrinter.Events`):

| Event | Raised when |
|---|---|
| `PrinterStateChangedEvent(PrinterStatusType State, PrinterStatus Status)` | Initialization starts, succeeds or fails, the error state is set, or the status value actually changes |
| `PrinterWarningEvent(string Message)` | Someone calls `IPrinterContext.PushWarning` (e.g. an initialization plugin) |
| `DocumentOutputTypeChangedEvent(DocumentOutputType OutputType)` | `SetOutputType` / `SwapOutputType` changes the value |

See [Event-Driven Architecture](Event-Driven-Architecture) for details.

## Status component

```razor
@* PrinterStatusBadge.razor *@
@using CronisNext.Enums
@using CronisNext.FiscalPrinter.Contexts
@using CronisNext.FiscalPrinter.Events
@implements IDisposable
@inject IPrinterContext PrinterContext
@inject PrinterEventNotifier Notifier

<span class="badge @CssClass">@PrinterContext.State</span>

@if (PrinterContext.Status is { } s)
{
    <ul>
        @if (s.PaperError) { <li>Paper problem</li> }
        @if (s.PrinterCover) { <li>Printer cover open</li> }
        @if (s.SalesOver24Hours) { <li>Day open for more than 24 hours – close the day</li> }
        @if (s.VfdDisplayDisconnected && !s.SelfServiceMode) { <li>Customer display disconnected</li> }
        @if (s.ErrorComm) { <li>Communication error</li> }
    </ul>
}

@if (_lastWarning is not null)
{
    <div class="warning">@_lastWarning</div>
}

@code {
    private string? _lastWarning;

    private string CssClass => PrinterContext.State switch
    {
        PrinterStatusType.Usable => "ok",
        PrinterStatusType.Warning => "warn",
        PrinterStatusType.Error => "error",
        _ => "pending", // Initializing
    };

    protected override void OnInitialized() => Notifier.EventReceived += OnPrinterEvent;

    private void OnPrinterEvent(object evt)
    {
        if (evt is PrinterWarningEvent w)
            _lastWarning = w.Message;

        if (evt is PrinterStateChangedEvent or PrinterWarningEvent)
            _ = InvokeAsync(StateHasChanged); // do not await inside the publisher
    }

    public void Dispose() => Notifier.EventReceived -= OnPrinterEvent;
}
```

Notes:

- Read current values from `IPrinterContext` when rendering; the event is only the trigger to re-render.
- Always unsubscribe in `Dispose`, otherwise the singleton notifier keeps disconnected circuits alive.
- `PrinterStatusType` lives in namespace `CronisNext.Enums` (it ships in the Abstractions package).

## Paper / electronic toggle

`IPrinterContext.OutputType` selects whether **sales receipts and invoices** are produced on paper or electronically. Only the eFP implementation supports electronic output (`SupportsElectronicReceipts == true`); the legacy AEE implementation always prints on paper, so hide the toggle there.

```razor
@* OutputTypeToggle.razor *@
@using CronisNext.FiscalPrinter.Contexts
@using CronisNext.FiscalPrinter.Enums
@using CronisNext.FiscalPrinter.Events
@implements IDisposable
@inject IPrinterContext PrinterContext
@inject PrinterEventNotifier Notifier

@if (PrinterContext.SupportsElectronicReceipts)
{
    <div class="btn-group">
        <button class="@(Is(DocumentOutputType.Paper) ? "active" : "")"
                @onclick="() => PrinterContext.SetOutputType(DocumentOutputType.Paper)">Paper</button>
        <button class="@(Is(DocumentOutputType.Electronic) ? "active" : "")"
                @onclick="() => PrinterContext.SetOutputType(DocumentOutputType.Electronic)">Electronic</button>
        <button @onclick="PrinterContext.SwapOutputType">Swap</button>
    </div>
}

@code {
    private bool Is(DocumentOutputType type) => PrinterContext.OutputType == type;

    protected override void OnInitialized() => Notifier.EventReceived += OnPrinterEvent;

    private void OnPrinterEvent(object evt)
    {
        // Another circuit (or code path) may change the shared output type.
        if (evt is DocumentOutputTypeChangedEvent)
            _ = InvokeAsync(StateHasChanged);
    }

    public void Dispose() => Notifier.EventReceived -= OnPrinterEvent;
}
```

Things to know:

- The context is a singleton: the output type is **shared by everyone** using that registration, not per user.
- The default is `DocumentOutputType.Electronic`.
- Empties tickets, returns and storno documents are always paper on eFP. Pay-in/pay-out and similar cash documents use `EfpPrinterOptions.PaymentMovementReceiptOutputType`, not the context.
- On eFP, every call to `SetOutputType`/`SwapOutputType` also clears `CanReprint`.

See [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint) for the full behaviour.

## Reprint button

`ReprintLastOutputAsync` reprints the printer's last output. It is supported by eFP only; legacy AEE returns `ReceiptReprintNotSupportedError` and its `CanReprint` is always `false`.

`CanReprint` becomes `true` only when **your application** calls `IPrinterContext.EnableReprint()` – typically after a sales document has been completed successfully. The library never calls it for you.

```razor
@* ReprintButton.razor *@
@using CronisNext.FiscalPrinter.Contexts
@using CronisNext.FiscalPrinter.Interfaces
@inject IPrinterContext PrinterContext
@inject IFiscalPrinterService Printer

<button disabled="@(!PrinterContext.CanReprint || _busy)" @onclick="ReprintAsync">Reprint last receipt</button>
@if (_error is not null) { <div class="error">@_error</div> }

@code {
    private bool _busy;
    private string? _error;

    private async Task ReprintAsync()
    {
        _busy = true;
        _error = null;
        try
        {
            var result = await Printer.ReprintLastOutputAsync();
            if (result.IsFailed)
                _error = string.Join("; ", result.Errors.Select(e => e.Message));
        }
        finally
        {
            _busy = false;
        }
    }
}
```

Enabling reprint after printing (application code, receipt printing simplified – see [Sales Receipts](Sales-Receipts)):

```csharp
var open = await printer.PrintReceiptOpenAsync(receiptNo: null);
if (open.IsFailed) return open.ToResult();

var print = await printer.PrintReceiptAsync(receipt, open.Value.DocumentNumber);
if (print.IsFailed) return print.ToResult();

printerContext.EnableReprint();          // no-op on legacy AEE

if (print.Value.ManualReprintRequired)   // eFP only: paper output hit a paper/cover problem at close
{
    // Ask the operator to fix the printer, then offer the reprint button.
}
```

`CanReprint` is a plain property and raises no event. Re-render the button after your own print flow completes (the component that printed will re-render automatically after its event handler).

## Concurrency

The packages do not serialize calls for you. A fiscal document is a sequence of calls (open, print/close) against a single physical device, so in a Blazor Server app where several circuits could print to the same printer, serialize document operations in your own code (for example a singleton `SemaphoreSlim` around the whole open-print sequence).

## See also

- [Event-Driven Architecture](Event-Driven-Architecture)
- [Status Monitoring](Status-Monitoring)
- [Background Services](Background-Services)
- [Best Practices](Best-Practices)
