# Hardware Settings

Connection and transport settings of the two implementations, how to set them from configuration or code, how to register both implementations side by side, and how to enable tracing.

Settings stored *in* the fiscal printer (limits, currencies, payment names) are on [System Configuration](System-Configuration).

## Overview

| | Legacy AEE (`Szintezis.FisCat.Aee`) | eFP (`Szintezis.FisCat.Aee.eFP`) |
|---|---|---|
| Registration | `AddFisCatPrinter(...)` in namespace `Szintezis.FisCat.Aee.Extensions` | `AddEfpPrinter(...)` in namespace `Szintezis.FisCat.Aee.Efp` |
| Options class | `FisCatPrinterOptions` (namespace `Szintezis.FisCat.Aee.Extensions`) | `EfpPrinterOptions` (namespace `Szintezis.FisCat.Aee.Efp.Configuration`) |
| Configuration section | `"FisCatPrinterOptions"` | `"EfpPrinterOptions"` |
| Address setting | `BaseAddress`, default `http://127.0.0.1:15000` | `PrinterUri`, default `http://127.0.0.1:15001` |
| Requests | HTTP to the FisCat AEE service at `BaseAddress` | HTTP form POST to `{PrinterUri}/Request2` |
| Other settings | – | `PaymentMovementReceiptOutputType`, default `Paper` |
| HTTP timeout | 30 s, fixed | 30 s, fixed |
| Activity source | `"Szintezis.FisCat.Aee"` | `"Szintezis.FisCat.Aee.Efp"` |

## Options

```csharp
public sealed class FisCatPrinterOptions
{
    public Uri BaseAddress { get; set; } = new Uri("http://127.0.0.1:15000");
}

public sealed class EfpPrinterOptions
{
    public Uri PrinterUri { get; set; } = new("http://127.0.0.1:15001");
    public DocumentOutputType PaymentMovementReceiptOutputType { get; set; } = DocumentOutputType.Paper;
}
```

`PaymentMovementReceiptOutputType` (eFP only) selects paper or electronic output for pay-in, pay-out, other pay-in/pay-out and change-payment receipts. Sales receipts and invoices use `IPrinterContext.OutputType` instead; empties tickets, returns and storno are always paper (see [Electronic Receipts and Reprint](Electronic-Receipts-and-Reprint)).

Address paths:

- eFP resolves the request URL relative to `PrinterUri`. If the address contains a path, end it with `/`: `http://host:15001/efp/` resolves to `http://host:15001/efp/Request2`, but `http://host:15001/efp` resolves to `http://host:15001/Request2`.
- Legacy AEE always posts to `/Request` at the root of `BaseAddress`, so only scheme, host and port of `BaseAddress` matter.

## Setting the options

Options are configured in this order:

1. bound from the configuration section (`BindConfiguration`, so an `IConfiguration` must be registered, as the generic host does),
2. `configureAction(options, serviceProvider)`,
3. `postConfigureAction(options, serviceProvider)`.

### From `appsettings.json`

```json
{
  "FisCatPrinterOptions": {
    "BaseAddress": "http://127.0.0.1:15000"
  },
  "EfpPrinterOptions": {
    "PrinterUri": "http://192.168.1.50:15001/",
    "PaymentMovementReceiptOutputType": "Electronic"
  }
}
```

Environment variables work as usual with the host's configuration, for example `EfpPrinterOptions__PrinterUri=http://192.168.1.50:15001/`.

### From code

```csharp
using CronisNext.FiscalPrinter.Enums;
using Szintezis.FisCat.Aee.Efp;
using Szintezis.FisCat.Aee.Efp.Configuration;

builder.Services.AddLogging();

builder.Services.AddEfpPrinter(
    eventPublisherConfiguration: sp =>
    {
        var logger = sp.GetRequiredService<ILoggerFactory>().CreateLogger("FiscalPrinter");
        return evt => logger.LogInformation("Printer event: {Event}", evt);
    },
    configureAction: (options, sp) =>
    {
        // e.g. read the address from your own settings store
        options.PrinterUri = new Uri("http://192.168.1.50:15001/");
    },
    postConfigureAction: (options, sp) =>
    {
        options.PaymentMovementReceiptOutputType = DocumentOutputType.Paper;
    });
```

`AddFisCatPrinter` has the same shape with `FisCatPrinterOptions`:

```csharp
using Szintezis.FisCat.Aee.Extensions;

builder.Services.AddFisCatPrinter(
    eventPublisherConfiguration: sp => evt => { /* forward events */ },
    configureAction: (options, sp) => options.BaseAddress = new Uri("http://127.0.0.1:15000"));
```

The `eventPublisherConfiguration` delegate returns the `Action<object>` that receives every event the printer context publishes. It is called synchronously, so keep it fast and non-blocking. See [Event-Driven Architecture](Event-Driven-Architecture).

### What gets registered

Both methods register:

- `IFiscalPrinterService` as **transient**,
- `IPrinterContext` as **singleton** (with `TryAdd`, so the first registration for a given key wins),
- an internal typed `HttpClient` with a **30-second timeout**.

The `HttpClient` is internal, so the timeout and handlers cannot be customised through the public API. Both implementations resolve `ILogger<T>`, so logging must be registered (`AddLogging()`; the generic host does this). eFP also registers `TimeProvider.System` if no `TimeProvider` is present.

On eFP, a request timeout is returned as a `CommandError` with code `"Timeout"`, a connection failure as `"ConnectionError"`, and a non-success HTTP status as `"HTTP<status>"` (see [Error Handling](Error-Handling)).

## Registering both implementations

Pass a distinct `serviceKey` to each registration. Without keys the two would share one `IPrinterContext` registration (the first one wins) while the last service wins, giving a mismatched pair.

```csharp
builder.Services.AddFisCatPrinter(sp => PublishEvent(sp), serviceKey: "aee");
builder.Services.AddEfpPrinter(sp => PublishEvent(sp), serviceKey: "efp");

// Pick one pair from configuration and expose it un-keyed for the rest of the app.
var printerKey = builder.Configuration["Printer:Implementation"] ?? "efp";
builder.Services.AddTransient(sp => sp.GetRequiredKeyedService<IFiscalPrinterService>(printerKey));
builder.Services.AddSingleton(sp => sp.GetRequiredKeyedService<IPrinterContext>(printerKey));

static Action<object> PublishEvent(IServiceProvider sp) => evt => { /* forward events */ };
```

Keyed services can also be injected directly:

```csharp
public sealed class CheckoutService(
    [FromKeyedServices("efp")] IFiscalPrinterService printer,
    [FromKeyedServices("efp")] IPrinterContext context)
{
}
```

Always use the service and context registered with the **same** key.

The options classes are not keyed: all registrations of the same implementation share one `FisCatPrinterOptions` / `EfpPrinterOptions` instance. Registering one implementation twice under different keys therefore does not give you two different printer addresses.

## Telemetry

Both implementations create OpenTelemetry-compatible activities via `System.Diagnostics.ActivitySource`. Add the sources to your tracer provider; you need the OpenTelemetry SDK, hosting and exporter packages yourself.

```csharp
using CronisNext.Core.Telemetry;      // AddFisCatInstrumentation (legacy AEE)
using Szintezis.FisCat.Aee.Efp;       // EfpServiceExtensions.ActivitySourceName

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddFisCatInstrumentation()                          // source "Szintezis.FisCat.Aee"
        .AddSource(EfpServiceExtensions.ActivitySourceName)  // source "Szintezis.FisCat.Aee.Efp"
        .AddOtlpExporter());
```

`AddFisCatInstrumentation` is in the `CronisNext.Core.Telemetry` namespace of the legacy package, so add `using CronisNext.Core.Telemetry;`.

## Related pages

- [Installation and Setup](Installation-and-Setup)
- [Printer Implementations](Printer-Implementations)
- [System Configuration](System-Configuration)
- [Initialization Plugins](Initialization-Plugins)
- [Troubleshooting Guide](Troubleshooting-Guide)
