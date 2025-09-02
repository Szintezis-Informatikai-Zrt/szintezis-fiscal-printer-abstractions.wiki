# Installation & Setup

This guide walks you through installing and configuring the CronisNext Fiscal Printer Library in your .NET application.

## Package Requirements

The library requires two NuGet packages for complete functionality:

```xml
<!-- Abstraction layer - Main API -->
<PackageReference Include="CronisNext.FiscalPrinter.Abstractions" Version="1.0.0" />

<!-- FisCat printer implementation -->
<PackageReference Include="Szintezis.FisCat.Aee" Version="1.0.0" />
```

### Package Overview

- **CronisNext.FiscalPrinter.Abstractions**: Contains all interfaces, models, and enums you'll interact with
- **Szintezis.FisCat.Aee**: Provides the concrete implementation for FisCat printer hardware

## Dependency Injection Setup

### Basic Configuration

Register the fiscal printer services in your application startup:

```csharp
using Szintezis.FisCat.Aee.Extensions;

// Configure services
services.AddFisCatPrinter(
    fisCatUri: new Uri("http://localhost:8080"), // FisCat printer endpoint
    eventPublisherConfiguration: sp => obj => { 
        // Handle fiscal printer events (optional)
        Console.WriteLine($"Fiscal Event: {obj}");
    }
);
```

### Advanced Configuration

For production environments with custom event handling:

```csharp
services.AddFisCatPrinter(
    fisCatUri: new Uri("http://192.168.1.100:8080"),
    eventPublisherConfiguration: sp => obj => 
    {
        var logger = sp.GetRequiredService<ILogger<FiscalPrinterEvents>>();
        var eventAggregator = sp.GetRequiredService<IEventAggregator>();
        
        logger.LogInformation("Fiscal printer event: {Event}", obj);
        
        // Publish to event aggregator for real-time UI updates
        eventAggregator.PublishAsync(new FiscalPrinterEvent { Data = obj });
    }
);
```

### What Gets Registered

The registration automatically configures:

| Service | Type | Description |
|---------|------|-------------|
| `IFiscalPrinterService` | Scoped | Main API interface with telemetry |
| `IPrinterContext` | Singleton | Centralized state manager |
| `HttpClient` | - | Configured for printer communication |
| Validation Services | - | Input validation and instrumentation |

## Platform-Specific Setup

### Blazor Server

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();

// Add fiscal printer services
builder.Services.AddFisCatPrinter(
    new Uri(builder.Configuration.GetConnectionString("FisCatPrinter")!),
    eventPublisherConfiguration: sp => obj => 
    {
        var hubContext = sp.GetRequiredService<IHubContext<FiscalPrinterHub>>();
        hubContext.Clients.All.SendAsync("FiscalPrinterEvent", obj);
    });

var app = builder.Build();

// Configure pipeline
app.UseStaticFiles();
app.UseRouting();
app.MapBlazorHub();
app.MapHub<FiscalPrinterHub>("/fiscalprinter-hub");
app.MapFallbackToPage("/_Host");

app.Run();
```

### MAUI

```csharp
// MauiProgram.cs
public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
            });

        builder.Services.AddMauiBlazorWebView();

        // Platform-specific fiscal printer configuration
        #if WINDOWS
        builder.Services.AddFisCatPrinter(
            fisCatUri: new Uri("http://localhost:8080"),
            eventPublisherConfiguration: sp => obj => 
            {
                var logger = sp.GetRequiredService<ILogger<MauiProgram>>();
                logger.LogInformation("Fiscal printer event: {Event}", obj);
            });
        #elif ANDROID
        // Android-specific configuration
        builder.Services.AddAndroidFiscalPrinterServices();
        #endif

        return builder.Build();
    }
}
```

### Console Application

```csharp
// Program.cs
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Szintezis.FisCat.Aee.Extensions;

var builder = Host.CreateApplicationBuilder(args);

// Add logging
builder.Services.AddLogging(config =>
{
    config.AddConsole();
    config.SetMinimumLevel(LogLevel.Information);
});

// Add fiscal printer services
builder.Services.AddFisCatPrinter(
    new Uri("http://localhost:8080"),
    eventPublisherConfiguration: sp => obj => 
    {
        var logger = sp.GetRequiredService<ILogger<Program>>();
        logger.LogInformation("Fiscal Event: {Event}", obj);
    });

// Add your application services
builder.Services.AddScoped<IReceiptService, ReceiptService>();

var app = builder.Build();

// Start the application
await app.RunAsync();
```

## Configuration Options

### Connection Settings

Configure the printer endpoint through various methods:

#### appsettings.json
```json
{
  "ConnectionStrings": {
    "FisCatPrinter": "http://192.168.1.100:8080"
  },
  "FiscalPrinter": {
    "Timeout": "00:00:30",
    "RetryAttempts": 3,
    "EnableTelemetry": true
  }
}
```

#### Environment Variables
```bash
# Development
FISCAL_PRINTER_URI=http://localhost:8080

# Production
FISCAL_PRINTER_URI=http://192.168.1.100:8080
```

#### Code Configuration
```csharp
services.Configure<FiscalPrinterOptions>(options =>
{
    options.EndpointUri = new Uri("http://192.168.1.100:8080");
    options.Timeout = TimeSpan.FromSeconds(30);
    options.RetryAttempts = 3;
    options.EnableDetailedLogging = false;
});
```

## Verification

### Test Your Setup

Create a simple service to verify the installation:

```csharp
public class FiscalPrinterTestService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPrinterContext _printerContext;
    private readonly ILogger<FiscalPrinterTestService> _logger;

    public FiscalPrinterTestService(
        IFiscalPrinterService fiscalPrinter,
        IPrinterContext printerContext,
        ILogger<FiscalPrinterTestService> logger)
    {
        _fiscalPrinter = fiscalPrinter;
        _printerContext = printerContext;
        _logger = logger;
    }

    public async Task<bool> TestConnectionAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Testing fiscal printer connection...");

            // Initialize printer context
            _printerContext.Initialize();
            await _printerContext.UntilInitialized(cancellationToken);

            if (!_printerContext.Initialized)
            {
                _logger.LogError("Printer context failed to initialize");
                return false;
            }

            // Test status refresh
            var statusResult = await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
            if (statusResult.IsFailed)
            {
                _logger.LogError("Status refresh failed: {Errors}", 
                    string.Join(", ", statusResult.Errors));
                return false;
            }

            _logger.LogInformation("Connection test successful. Printer state: {State}", 
                _printerContext.State);
            return true;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Connection test failed");
            return false;
        }
    }
}
```

### Register Test Service

```csharp
// In your DI configuration
services.AddScoped<FiscalPrinterTestService>();
```

### Run Test

```csharp
// In your startup code or controller
var testService = serviceProvider.GetRequiredService<FiscalPrinterTestService>();
var isConnected = await testService.TestConnectionAsync();

if (isConnected)
{
    Console.WriteLine("✅ Fiscal printer setup successful!");
}
else
{
    Console.WriteLine("❌ Fiscal printer setup failed. Check configuration.");
}
```

## Next Steps

After successful installation:

1. **[Quick Start Guide](Quick-Start-Guide.md)** - Print your first receipt
2. **[Core Architecture](Core-Architecture.md)** - Understand the library structure
3. **[Fundamental Concepts](../Core-Concepts/Fundamental-Concepts.md)** - Learn fiscal printer concepts
4. **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Set up hardware monitoring

## Troubleshooting

### Common Installation Issues

**Package Not Found**
```bash
# Ensure you have the correct package sources
dotnet nuget list source
```

**Connection Refused**
- Verify the FisCat printer service is running
- Check firewall settings
- Confirm the correct IP address and port

**Initialization Timeout**
- Increase timeout in configuration
- Check network connectivity
- Verify printer hardware status

For more troubleshooting help, see the [Troubleshooting Guide](../Reference/Troubleshooting-Guide.md).
