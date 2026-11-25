# MAUI Integration

This page shows how to use the fiscal printer packages in a .NET MAUI app (including Blazor Hybrid): registration in `MauiProgram`, choosing the implementation from configuration, an Android initialization plugin, UI updates on the main thread and initialization at startup.

There is **no MAUI-specific API** in the packages. You use the same `AddFisCatPrinter` / `AddEfpPrinter` registration as everywhere else; platform specifics are application code. Types such as `PrinterEventNotifier`, `MyUsbPrinterDriver` and `PrinterSelection` below are app code, not library types.

## Requirements

- The packages target **net10.0**, so the MAUI app must target the .NET 10 MAUI workloads (`net10.0-android`, `net10.0-windows10.0.x`, ...).
- The implementations communicate with the printer over HTTP (`Szintezis.FisCat.Aee` default `http://127.0.0.1:15000`, `Szintezis.FisCat.Aee.eFP` default `http://127.0.0.1:15001`). Something must serve that endpoint on (or reachable from) the device – for example the vendor's printer service on Windows, or a driver started by your app on Android.
- On Android, plain-HTTP traffic to `127.0.0.1` may need to be allowed by your network security configuration (`usesCleartextTraffic` or a network-security-config entry). This is standard Android behaviour, not something the packages configure.

## Registration in MauiProgram

Both registration methods bind their options with `BindConfiguration`, so an `IConfiguration` must be available in DI. `MauiAppBuilder.Configuration` provides one; add your settings source (e.g. an embedded `appsettings.json`) to it.

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Interfaces;
using CronisNext.FiscalPrinter.Plugins;   // IPrinterInitializationPlugin
using Szintezis.FisCat.Aee.Efp;           // AddEfpPrinter
using Szintezis.FisCat.Aee.Extensions;    // AddFisCatPrinter

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder.UseMauiApp<App>();
        builder.Services.AddMauiBlazorWebView();   // only for Blazor Hybrid

        // builder.Configuration.AddJsonStream(...);  // load your settings

        builder.Services.AddSingleton<PrinterEventNotifier>();

        var printerKind = builder.Configuration["PrinterSelection:Kind"]; // "Efp" or "FisCat" (app setting)

        Func<IServiceProvider, Action<object>> publisher = sp =>
        {
            var notifier = sp.GetRequiredService<PrinterEventNotifier>();
            return evt => notifier.Publish(evt);
        };

        if (string.Equals(printerKind, "Efp", StringComparison.OrdinalIgnoreCase))
        {
            builder.Services.AddEfpPrinter(publisher);          // section "EfpPrinterOptions"
        }
        else
        {
            builder.Services.AddFisCatPrinter(publisher);       // section "FisCatPrinterOptions"

#if ANDROID
            // Only the legacy AEE implementation runs initialization plugins.
            builder.Services.AddSingleton<MyUsbPrinterDriver>();
            builder.Services.AddSingleton<IPrinterInitializationPlugin, UsbDriverInitializationPlugin>();
#endif
        }

        return builder.Build();
    }
}
```

Choosing the implementation at registration time (as above) is the simplest approach: exactly one implementation is registered, so the un-keyed `IFiscalPrinterService` and `IPrinterContext` always belong together.

If you need both implementations in one container (for example to switch at runtime), you **must** register them with distinct `serviceKey` values and resolve the service and context with the same key. Registering both without keys produces a mismatched service/context pair. See [Printer Implementations](Printer-Implementations).

Options can also be set in code, e.g. to compute the address at runtime:

```csharp
builder.Services.AddEfpPrinter(
    publisher,
    configureAction: (options, sp) => options.PrinterUri = new Uri("http://127.0.0.1:15001"));
```

## Android: driver initialization with a plugin

A typical Android scenario: the printer is attached over USB and a native/vendor driver must be started inside your app before the local HTTP endpoint is available. The `IPrinterInitializationPlugin` interface (namespace `CronisNext.FiscalPrinter.Plugins`) exists for exactly this.

> **Only the legacy `Szintezis.FisCat.Aee` implementation executes plugins.** The eFP implementation ignores them; its `InitializeAsync` reads the printer status instead.

How the legacy implementation runs plugins during `InitializeAsync`:

- All registered `IPrinterInitializationPlugin`s are resolved and run sequentially, ordered by `Order` (lower first).
- A plugin returning `false` or throwing marks initialization as failed (`IPrinterContext.State` becomes `Error`) and the remaining plugins are skipped.
- `OperationCanceledException` also fails initialization and is rethrown.
- When all plugins succeed (or none are registered) initialization completes and the state becomes `Usable`. The printer itself is not contacted at this point.

```csharp
#if ANDROID
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Plugins;

// Application code. MyUsbPrinterDriver stands for whatever driver your device vendor provides.
public sealed class UsbDriverInitializationPlugin(MyUsbPrinterDriver driver) : IPrinterInitializationPlugin, IDisposable
{
    private IPrinterContext? _context;

    public int Order => 0;

    public async Task<bool> InitializeAsync(IPrinterContext printerContext, CancellationToken cancellationToken)
    {
        // Keep the context: the plugin can report problems later at runtime.
        _context = printerContext;
        driver.Disconnected += OnDisconnected;

        if (!await driver.StartAsync(cancellationToken))
        {
            printerContext.PushWarning("Printer driver could not be started");
            return false;   // -> initialization fails, state = Error
        }

        return true;
    }

    private void OnDisconnected(object? sender, EventArgs e)
    {
        _context?.PushWarning("Printer connection lost");
        _context?.SetErrorState();
    }

    public void Dispose() => driver.Disconnected -= OnDisconnected;
}
#endif
```

Register plugins as singletons (as above) if they need to keep the context and driver subscriptions alive for the lifetime of the app.

After a plugin has called `SetErrorState`, the next successful status read by the service (e.g. `RefreshStatusAsync`, or most legacy AEE operations, which read the status first) sets the state back to `Usable` or `Warning`. A failed *initialization* is different: with the legacy AEE implementation a status refresh does not complete it, so call `InitializeAsync` again once the driver is available (the eFP implementation's `RefreshStatusAsync` does complete a pending initialization).

See [Initialization Plugins](Initialization-Plugins) for more.

## Initializing at startup

Call `InitializeAsync` once when the app starts. It is safe to call more than once: if initialization has already succeeded or is in progress, the call returns immediately; after a failure it can be retried.

```csharp
public partial class App : Application
{
    private readonly IServiceProvider _services;

    public App(IServiceProvider services)
    {
        InitializeComponent();
        _services = services;
        _ = InitializePrinterAsync();
    }

    private async Task InitializePrinterAsync()
    {
        try
        {
            var printer = _services.GetRequiredService<IFiscalPrinterService>();
            await printer.InitializeAsync();
        }
        catch (Exception ex)
        {
            // eFP rethrows unexpected exceptions after marking initialization as failed.
            System.Diagnostics.Debug.WriteLine(ex);
        }
    }

    protected override Window CreateWindow(IActivationState? activationState) => new(new MainPage());
}
```

Code that must not print before the printer is ready can wait for the outcome:

```csharp
await printerContext.UntilInitialized(cancellationToken); // completes on success OR failure
if (!printerContext.Initialized)
{
    // initialization failed – show an error, offer a retry (call InitializeAsync again)
}
```

For a periodic status refresh while the app runs, use a timer or loop that calls `RefreshStatusAsync` (see [Background Services](Background-Services)). On mobile, pause it when the app goes to the background.

## UI updates on the main thread

Events are delivered synchronously to the `Action<object>` you configured, on the thread that changed the printer state – usually a thread-pool thread. Marshal to the UI thread before touching UI, and never block in the handler.

```csharp
// Application code
public sealed class PrinterEventNotifier
{
    public event Action<object>? EventReceived;

    public void Publish(object evt)
    {
        try { EventReceived?.Invoke(evt); }
        catch { /* never let a subscriber break a printer operation */ }
    }
}
```

### MVVM page / view model

```csharp
using CommunityToolkit.Mvvm.ComponentModel; // optional, any INotifyPropertyChanged works
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Events;

public sealed partial class PrinterStatusViewModel : ObservableObject
{
    private readonly IPrinterContext _context;

    [ObservableProperty] private string _state = "";
    [ObservableProperty] private string? _warning;

    public PrinterStatusViewModel(IPrinterContext context, PrinterEventNotifier notifier)
    {
        _context = context;
        notifier.EventReceived += OnPrinterEvent;
        State = context.State.ToString();
    }

    private void OnPrinterEvent(object evt)
    {
        // Fire-and-forget: do not wait for the UI thread inside the publisher.
        MainThread.BeginInvokeOnMainThread(() =>
        {
            switch (evt)
            {
                case PrinterStateChangedEvent e: State = e.State.ToString(); break;
                case PrinterWarningEvent w:      Warning = w.Message;        break;
            }
        });
    }
}
```

Use `MainThread.BeginInvokeOnMainThread`, not `InvokeOnMainThreadAsync(...).Wait()`: the publisher may be called while the context holds an internal lock, and blocking there can deadlock.

### Blazor Hybrid components

In a `BlazorWebView`, components work exactly as in [Blazor Integration](Blazor-Integration): subscribe to the notifier and call `InvokeAsync(StateHasChanged)`, which dispatches to the WebView's renderer thread. The paper/electronic toggle and reprint button examples from that page apply unchanged.

## Implementation notes

| | `Szintezis.FisCat.Aee` | `Szintezis.FisCat.Aee.eFP` |
|---|---|---|
| Runs `IPrinterInitializationPlugin`s | Yes | No |
| `InitializeAsync` contacts the printer | No | Yes (status read) |
| Electronic receipts (`SupportsElectronicReceipts`) | No | Yes |
| `ReprintLastOutputAsync` | Fails with `ReceiptReprintNotSupportedError` | Supported |

## See also

- [Installation and Setup](Installation-and-Setup)
- [Initialization Plugins](Initialization-Plugins)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Status Monitoring](Status-Monitoring)
