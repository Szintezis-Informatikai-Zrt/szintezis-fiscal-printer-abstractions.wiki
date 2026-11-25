# Installation & Setup

This page covers which packages to install, how to reach the package feed, and how to register a printer implementation in a .NET dependency injection container.

## Requirements

- **.NET 10** (`net10.0`). All three packages target `net10.0` only; there are no .NET 8/9 or .NET Standard builds.
- A host with `Microsoft.Extensions.DependencyInjection`, **logging** and **configuration** (the generic host, ASP.NET Core and MAUI all provide these).
- For actually printing: a running FisCat AEE service (legacy implementation) or an eFP endpoint (eFP implementation) reachable over HTTP.

## Packages

| Package | Contents | Source |
|---|---|---|
| `CronisNext.FiscalPrinter.Abstractions` | Interfaces, models, enums, error types and events | Open source (this repository). Ships XML docs. |
| `Szintezis.FisCat.Aee` | Legacy FisCat AEE implementation | Closed source, `.nupkg` only |
| `Szintezis.FisCat.Aee.eFP` | FisCat AEE **eFP** implementation (supports electronic receipts) | Closed source, `.nupkg` only |

All three are currently version **2.0.0**. Each implementation depends on the Abstractions package of the same version, so referencing an implementation brings the Abstractions in transitively.

Which one to reference:

- **Application code only programs against interfaces** (e.g. a shared library): reference `CronisNext.FiscalPrinter.Abstractions` only.
- **The host that talks to the printer**: reference one implementation (or both, see [Registering both implementations](#registering-both-implementations)). See [Printer Implementations](Printer-Implementations) for how to choose.

Dependencies pulled in transitively:

| Package | Dependencies |
|---|---|
| Abstractions | FluentResults 4.0.0 |
| `Szintezis.FisCat.Aee` | FluentResults 4.0.0, FluentValidation 12.1.1, FluentValidation.DependencyInjectionExtensions 12.1.1, Microsoft.Extensions.Http 10.0.1, Microsoft.Extensions.DependencyInjection.Abstractions 10.0.1, OpenTelemetry.Api 1.14.0 |
| `Szintezis.FisCat.Aee.eFP` | Microsoft.Extensions.Http 10.0.1, Microsoft.Extensions.DependencyInjection.Abstractions 10.0.1 |

## Package feed (GitHub Packages)

The packages are published to GitHub Packages of the `Szintezis-Informatikai-Zrt` organization:

```
https://nuget.pkg.github.com/Szintezis-Informatikai-Zrt/index.json
```

GitHub Packages requires authentication **even for reading**. Create a GitHub personal access token (classic) with the `read:packages` scope.

### Option A: `nuget.config` next to your solution

```xml
<?xml version="1.0" encoding="utf-8"?>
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

Set the `GITHUB_PACKAGES_TOKEN` environment variable (locally and in CI) instead of committing the token.

### Option B: the `dotnet` CLI

```bash
dotnet nuget add source "https://nuget.pkg.github.com/Szintezis-Informatikai-Zrt/index.json" \
  --name szintezis \
  --username YOUR_GITHUB_USERNAME \
  --password YOUR_TOKEN \
  --store-password-in-clear-text
```

This writes the source into your user-level NuGet configuration.

## Package references

```xml
<ItemGroup>
  <!-- eFP implementation (brings the Abstractions transitively) -->
  <PackageReference Include="Szintezis.FisCat.Aee.eFP" Version="2.0.0" />

  <!-- or the legacy implementation -->
  <!-- <PackageReference Include="Szintezis.FisCat.Aee" Version="2.0.0" /> -->
</ItemGroup>
```

A library that only uses the interfaces:

```xml
<PackageReference Include="CronisNext.FiscalPrinter.Abstractions" Version="2.0.0" />
```

## Registration

Both implementations expose one extension method on `IServiceCollection`.

### eFP

```csharp
// namespace Szintezis.FisCat.Aee.Efp
public static IServiceCollection AddEfpPrinter(
    this IServiceCollection services,
    Func<IServiceProvider, Action<object>> eventPublisherConfiguration,
    Action<EfpPrinterOptions, IServiceProvider>? configureAction = null,
    Action<EfpPrinterOptions, IServiceProvider>? postConfigureAction = null,
    object? serviceKey = null);

// namespace Szintezis.FisCat.Aee.Efp.Configuration
public sealed class EfpPrinterOptions
{
    public Uri PrinterUri { get; set; } = new("http://127.0.0.1:15001");
    public DocumentOutputType PaymentMovementReceiptOutputType { get; set; } = DocumentOutputType.Paper;
}
```

`PaymentMovementReceiptOutputType` controls whether pay-in, pay-out, other pay-in/pay-out and change-payment receipts are printed on paper or issued electronically. Sales receipts and invoices use `IPrinterContext.OutputType` instead (see [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)).

### Legacy AEE

```csharp
// namespace Szintezis.FisCat.Aee.Extensions
public static IServiceCollection AddFisCatPrinter(
    this IServiceCollection serviceCollection,
    Func<IServiceProvider, Action<object>> eventPublisherConfiguration,
    Action<FisCatPrinterOptions, IServiceProvider>? configureAction = null,
    Action<FisCatPrinterOptions, IServiceProvider>? postConfigureAction = null,
    object? serviceKey = null);

public sealed class FisCatPrinterOptions
{
    public Uri BaseAddress { get; set; } = new Uri("http://127.0.0.1:15000");
}
```

### Parameters

| Parameter | Meaning |
|---|---|
| `eventPublisherConfiguration` | Factory `sp => evt => ...` returning the `Action<object>` that receives every event the printer context publishes (`PrinterStateChangedEvent`, `PrinterWarningEvent`, `DocumentOutputTypeChangedEvent`). Required. |
| `configureAction` | Runs after the configuration section has been bound. |
| `postConfigureAction` | Runs after all configure actions (use it to enforce values). |
| `serviceKey` | `null` (default): ordinary registrations. Non-null: keyed registrations under that key. |

The event action is invoked **synchronously**, sometimes while the context holds an internal lock. Keep it fast, don't block, don't call back into the printer from it, and marshal to the UI thread yourself. See [Event-Driven Architecture](Event-Driven-Architecture).

### Minimal example (generic host)

```csharp
using CronisNext.FiscalPrinter.Events;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Szintezis.FisCat.Aee.Efp;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddEfpPrinter(sp =>
{
    var logger = sp.GetRequiredService<ILoggerFactory>().CreateLogger("FiscalPrinter");
    return evt =>
    {
        switch (evt)
        {
            case PrinterStateChangedEvent e:
                logger.LogInformation("Printer state: {State}", e.State);
                break;
            case PrinterWarningEvent w:
                logger.LogWarning("Printer warning: {Message}", w.Message);
                break;
        }
    };
});

using var host = builder.Build();
```

The same call works on `WebApplicationBuilder.Services` (ASP.NET Core / Blazor) and `MauiAppBuilder.Services` (MAUI). For the legacy implementation, replace `using Szintezis.FisCat.Aee.Efp;` with `using Szintezis.FisCat.Aee.Extensions;` and `AddEfpPrinter` with `AddFisCatPrinter`.

## Configuration (appsettings.json)

The options are bound with `BindConfiguration`, so an `IConfiguration` must be registered in the container (every standard host does this). Section names are fixed:

```json
{
  "EfpPrinterOptions": {
    "PrinterUri": "http://127.0.0.1:15001",
    "PaymentMovementReceiptOutputType": "Paper"
  },
  "FisCatPrinterOptions": {
    "BaseAddress": "http://127.0.0.1:15000"
  }
}
```

Order of application: section binding, then `configureAction`, then `postConfigureAction`. Without a section the defaults shown above apply.

Reading the address from your own configuration key:

```csharp
builder.Services.AddEfpPrinter(
    sp => evt => { /* handle events */ },
    configureAction: (options, sp) =>
    {
        var configuration = sp.GetRequiredService<IConfiguration>();
        options.PrinterUri = configuration.GetValue("MyPos:PrinterUri", options.PrinterUri)!;
    });
```

MAUI apps do not load `appsettings.json` by default; set the values in `configureAction` or add a configuration source yourself.

## What gets registered

| Service | Lifetime | Notes |
|---|---|---|
| `IFiscalPrinterService` | **Transient** | A telemetry proxy around the real service. Resolve it where you need it; keep one instance for the whole lifetime of a document (open, print). |
| `IPrinterContext` | **Singleton** | Registered with `TryAdd`: if an `IPrinterContext` with the same key already exists, the existing one is kept. |
| Typed `HttpClient` | via `IHttpClientFactory` | Timeout **30 seconds**. |
| `TimeProvider` | Singleton (`TryAdd`, eFP only) | `TimeProvider.System`. |

Both implementations resolve `ILogger<T>`, so logging must be registered (`services.AddLogging()`; hosts do this already).

The options are **not** keyed: registering the same implementation twice under different keys gives both registrations the same options.

## Registering both implementations

If one container registers both implementations, you **must** give them distinct `serviceKey`s. Without keys, the second `IFiscalPrinterService` registration wins while the first `IPrinterContext` stays (because of `TryAdd`), so the service and its context would not belong together.

Register both with keys and expose the chosen pair as the default, un-keyed services:

```csharp
using CronisNext.FiscalPrinter.Contexts;
using CronisNext.FiscalPrinter.Interfaces;
using Szintezis.FisCat.Aee.Efp;
using Szintezis.FisCat.Aee.Extensions;

Func<IServiceProvider, Action<object>> publish = sp => evt => { /* forward to your event bus */ };

builder.Services.AddEfpPrinter(publish, serviceKey: "efp");
builder.Services.AddFisCatPrinter(publish, serviceKey: "aee");

// Your own setting decides which printer this installation uses.
var printerKey = builder.Configuration["Pos:PrinterKind"] ?? "efp";

builder.Services.AddSingleton<IPrinterContext>(sp => sp.GetRequiredKeyedService<IPrinterContext>(printerKey));
builder.Services.AddTransient<IFiscalPrinterService>(sp => sp.GetRequiredKeyedService<IFiscalPrinterService>(printerKey));
```

Alternatively, inject the keyed services directly:

```csharp
public sealed class Checkout(
    [FromKeyedServices("efp")] IFiscalPrinterService printer,
    [FromKeyedServices("efp")] IPrinterContext printerContext)
{
}
```

Always use the service and the context registered under the **same** key.

## Telemetry (optional)

The registered `IFiscalPrinterService` wraps every call in an `Activity`. To export them, add the OpenTelemetry SDK and an exporter to your host yourself, then subscribe to the activity source:

```csharp
// eFP
tracing.AddSource(EfpServiceExtensions.ActivitySourceName); // "Szintezis.FisCat.Aee.Efp"

// Legacy AEE (extension lives in namespace CronisNext.Core.Telemetry)
tracing.AddFisCatInstrumentation();                         // source "Szintezis.FisCat.Aee"
```

## Debugging into the Abstractions

To debug into the abstractions, use the source in this public repository (for example, reference the project instead of the package). GitHub Packages does not serve symbol packages, so no symbols are available from the feed. The implementation packages ship no symbols.

## Verifying the setup

```csharp
var printer = host.Services.GetRequiredService<IFiscalPrinterService>();
var context = host.Services.GetRequiredService<IPrinterContext>();

await printer.InitializeAsync();
await context.UntilInitialized(CancellationToken.None);

var refresh = await printer.RefreshStatusAsync(CancellationToken.None);
Console.WriteLine(refresh.IsSuccess
    ? $"Printer state: {context.State}, day opened: {context.Status?.DayOpened}"
    : $"Status read failed: {string.Join("; ", refresh.Errors)}");
```

## Common installation problems

| Symptom | Cause |
|---|---|
| `401 Unauthorized` / package not found on restore | Feed not configured, or token missing the `read:packages` scope. |
| Project does not build after adding the package | Project does not target `net10.0`. |
| Exception mentioning `IConfiguration` when the service is resolved | No `IConfiguration` registered in a hand-built `ServiceCollection`; register one or use a host. |
| `ILogger<...>` cannot be resolved | Call `services.AddLogging()`. |
| Status reads fail / state `Error` | Printer endpoint not reachable at the configured address. |

## Next steps

- [Quick Start Guide](Quick-Start-Guide) - print the first receipt
- [Printer Implementations](Printer-Implementations) - choosing between legacy AEE and eFP
- [Core Architecture](Core-Architecture) - how the pieces fit together
- [Troubleshooting Guide](Troubleshooting-Guide)
