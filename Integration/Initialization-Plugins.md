# Initialization Plugins

An initialization plugin runs your code during `IFiscalPrinterService.InitializeAsync`, before the printer is reported as initialized. It suits work that must finish before the printer can be used, for example starting or checking a platform-specific driver (such as the USB driver of an Android device) or waiting for the local printer service to come up. A plugin can also keep the `IPrinterContext` and report problems later.

> Only the legacy implementation (`Szintezis.FisCat.Aee`) runs plugins. The eFP implementation (`Szintezis.FisCat.Aee.eFP`) ignores them: its `InitializeAsync` only reads the printer status.

## The interface

```csharp
namespace CronisNext.FiscalPrinter.Plugins;

public interface IPrinterInitializationPlugin
{
    int Order { get; }   // lower values run first; use 0 unless you need ordering
    Task<bool> InitializeAsync(IPrinterContext printerContext, CancellationToken cancellationToken);
}
```

`Order` has no default implementation. Every plugin must return a value. The interface documentation recommends `0` as the default, negative values to run earlier and positive values to run later.

## How the legacy implementation runs plugins

`InitializeAsync(ct)` on the legacy service:

1. Calls `IPrinterContext.TryBeginInitialization()`. If initialization already succeeded or is in progress, it returns immediately and **no plugin runs**.
2. Resolves all registered `IPrinterInitializationPlugin` services and sorts them by `Order`.
3. Runs them **one after another**, passing the shared `IPrinterContext` and the cancellation token.
4. Handles the outcome of each plugin:

| Plugin outcome | Result |
|---|---|
| returns `true` | the next plugin runs |
| returns `false` | `FailInitialization()` (state `Error`). Later plugins are skipped. `InitializeAsync` returns normally |
| throws an exception (other than cancellation) | logged, then `FailInitialization()`. Later plugins are skipped. The exception is **not** rethrown |
| throws `OperationCanceledException` | `FailInitialization()`, then the exception is **rethrown** from `InitializeAsync` |

5. If every plugin returned `true`, or no plugin is registered, it calls `CompleteInitialization()`. The state becomes `Usable` with an all-`false` status, and `UntilInitialized` completes.

The legacy implementation does not contact the printer during `InitializeAsync`. Call `RefreshStatusAsync` afterwards to load the real status (see [Status Monitoring](Status-Monitoring)).

After a failure, `InitializeAsync` can be called again. All plugins then run again from the first one, so **make plugins safe to run more than once**. `UntilInitialized` completes only for the first attempt (success or failure), so check `IPrinterContext.Initialized` after awaiting it.

## Using the context

The context passed to `InitializeAsync` is the singleton for that printer registration. A plugin may keep it and use it later. A typical case is reporting a driver disconnect after start-up:

| Call | Effect |
|---|---|
| `printerContext.PushWarning(message)` | Publishes `PrinterWarningEvent(message)`. State unchanged |
| `printerContext.SetErrorState()` | State becomes `Error`, `PrinterStateChangedEvent` is published |

Do **not** call `CompleteInitialization` or `FailInitialization` from a plugin. Return `true`/`false` instead. The next successful status read (`RefreshStatusAsync` or a printing operation) sets the state back to `Usable`/`Warning`.

## Registration

Register plugins in the same container as the printer, as `IPrinterInitializationPlugin`. Use a singleton if the plugin keeps the context or subscribes to driver events:

```csharp
services.AddSingleton<IPrinterInitializationPlugin, DriverReadinessPlugin>();
services.AddFisCatPrinter(sp => evt => { /* publish events */ });
```

Notes:

- Plugins are resolved as ordinary (non-keyed) services. When you register several legacy printers with different `serviceKey`s, all of them run the same set of plugins, each with its own context.
- The legacy service is transient. A **transient** plugin would therefore be created again for every service instance, but it runs only while an initialization attempt is in progress.

## Example: wait until the local printer service responds

The legacy implementation talks HTTP to a local FisCat AEE service (`FisCatPrinterOptions.BaseAddress`, default `http://127.0.0.1:15000`). On some platforms a driver has to start that service first. The plugin below waits until the service answers, fails initialization on timeout, and lets the application report a disconnect later.

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Plugins;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using Szintezis.FisCat.Aee.Extensions;

public sealed class DriverReadinessPlugin(
    IHttpClientFactory httpClientFactory,
    IOptions<FisCatPrinterOptions> options,
    ILogger<DriverReadinessPlugin> logger) : IPrinterInitializationPlugin
{
    private static readonly TimeSpan s_timeout = TimeSpan.FromSeconds(15);   // example value
    private IPrinterContext? _context;

    public int Order => 0;

    public async Task<bool> InitializeAsync(IPrinterContext printerContext, CancellationToken cancellationToken)
    {
        _context = printerContext;                       // keep it for later status updates

        using var client = httpClientFactory.CreateClient();
        client.Timeout = TimeSpan.FromSeconds(2);

        var deadline = DateTime.UtcNow + s_timeout;
        while (DateTime.UtcNow < deadline)
        {
            cancellationToken.ThrowIfCancellationRequested();
            try
            {
                // Any HTTP answer means the service is listening.
                using var response = await client.GetAsync(options.Value.BaseAddress, cancellationToken);
                return true;
            }
            catch (HttpRequestException)
            {
                // not up yet
            }
            catch (TaskCanceledException) when (!cancellationToken.IsCancellationRequested)
            {
                // request timeout, try again
            }

            await Task.Delay(TimeSpan.FromMilliseconds(500), cancellationToken);
        }

        logger.LogError("Printer service at {Address} did not respond", options.Value.BaseAddress);
        printerContext.PushWarning("The fiscal printer driver did not start.");
        return false;                                     // -> FailInitialization, state Error
    }

    // Call this from your driver's "disconnected" notification.
    public void OnDriverDisconnected()
    {
        _context?.PushWarning("The fiscal printer was disconnected.");
        _context?.SetErrorState();
    }
}
```

Registration:

```csharp
services.AddSingleton<DriverReadinessPlugin>();
services.AddSingleton<IPrinterInitializationPlugin>(sp => sp.GetRequiredService<DriverReadinessPlugin>());
services.AddFisCatPrinter(sp => evt => { /* publish events */ });
```

`IHttpClientFactory` is available because `AddFisCatPrinter` registers a typed `HttpClient`. Start-up:

```csharp
var printer = provider.GetRequiredService<IFiscalPrinterService>();
var context = provider.GetRequiredService<IPrinterContext>();

await printer.InitializeAsync(ct);
await context.UntilInitialized(ct);

if (context.Initialized)
    await printer.RefreshStatusAsync(ct);   // load the real status
```

## Implementation notes

| | Legacy Aee | eFP |
|---|---|---|
| Runs `IPrinterInitializationPlugin`s | yes, ordered by `Order`, sequentially | no |
| `InitializeAsync` contacts the printer | no | yes (status read) |
| Plugin returns `false` / throws | `FailInitialization`, later plugins skipped | n/a |
| Cancellation | `FailInitialization`, exception rethrown | `FailInitialization`, exception rethrown |

## Related pages

- [Status Monitoring](Status-Monitoring)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [MAUI Integration](MAUI-Integration)
- [Installation and Setup](Installation-and-Setup)
- [Printer Implementations](Printer-Implementations)
