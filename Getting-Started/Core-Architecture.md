# Core Architecture

Understanding the CronisNext Fiscal Printer Library's architecture helps you build robust, maintainable applications with proper separation of concerns and error handling.

## Architecture Overview

The library follows **clean architecture principles** with clear separation between abstraction and implementation:

```mermaid
graph TB
    A[Your Application] → B[CronisNext.FiscalPrinter.Abstractions]
    B → C[Szintezis.FisCat.Aee Implementation]
    C → D[FisCat Hardware]
    
    E[Telemetry Proxy] -.-> B
    F[Status Monitoring] -.-> B
    G[Event Publishing] -.-> B
```

## Core Components

### 1. Service Layer

**`IFiscalPrinterService`** - The main interface providing 60+ fiscal operations:

```csharp
public interface IFiscalPrinterService
{
    // Document printing
    ValueTask<Result<PrintResponse>> PrintReceiptAsync(Receipt receipt, string? receiptNo, bool canceled, CancellationToken cancellationToken = default);
    ValueTask<Result<PrintResponse>> PrintInvoiceAsync(Invoice invoice, string? receiptNo, bool canceled, CancellationToken cancellationToken = default);
    
    // Cash operations
    ValueTask<Result<string>> PayInReceiptAsync(IList<Tender> tenders, string note, CancellationToken cancellationToken = default);
    ValueTask<Result<string>> PayOutReceiptAsync(IList<Tender> tenders, string note, CancellationToken cancellationToken = default);
    
    // Reporting
    ValueTask<Result> PrintCashierReportAsync(CancellationToken cancellationToken = default);
    ValueTask<Result> PrintCloseDayAsync(CancellationToken cancellationToken = default);
    
    // Status and data
    ValueTask<Result> RefreshStatusAsync(CancellationToken cancellationToken = default);
    ValueTask<Result<List<PaymentResponse>>> ReadXDataAsync(CancellationToken cancellationToken = default);
    
    // Configuration
    ValueTask<Result> WriteCustomPaymentNameAsync(IList<string> customPaymentNames, CancellationToken cancellationToken = default);
    ValueTask<Result> SetEuroRateAsync(decimal euroRate, CancellationToken cancellationToken = default);
    
    // ... and 50+ more methods
}
```

### 2. Context Management

**`IPrinterContext`** - Centralized state manager for printer status:

```csharp
public interface IPrinterContext
{
    bool Initialized { get; }           // Is printer ready for operations
    PrinterStatusType State { get; }    // Current operational state (Usable/Warning/Error)
    PrinterStatus? Status { get; }      // Detailed hardware status
    
    void Initialize();                  // Start initialization process
    Task UntilInitialized(CancellationToken cancellationToken); // Wait for ready state
    void SetStatus(PrinterStatus? status);                      // Update hardware status
    void SetErrorState();                                       // Set error condition
}
```

**State Flow:**
```mermaid
graph LR
    A[Not Initialized] → B[Initialize()]
    B → C[Initializing...]
    C → D{Hardware OK?}
    D →|Yes| E[Initialized = true]
    D →|No| F[Error State]
    E → G[Ready for Operations]
```

### 3. Status Monitoring

Real-time hardware monitoring through automatic background services:

```mermaid
graph LR
    A[Hardware] → B[RefreshStatusAsync]
    B → C[PrinterStatus Response]
    C → D[IPrinterContext.SetStatus]
    D → E[State Evaluation]
    E → F[PrinterStatusType Update]
    F → G[Event Publication]
    G → H[UI Updates]
    
    I[Background Service<br/>5 Second Interval] -.-> B
```

**Status Types:**
- **`Usable`** - Ready for operations
- **`Warning`** - Non-critical issues (e.g., low battery, display disconnected)
- **`Error`** - Critical issues preventing operations (e.g., cover open, paper error)

### 4. Error Handling

All operations return **`Result<T>`** from FluentResults for comprehensive error management:

```csharp
public class Result<T>
{
    public bool IsSuccess { get; }
    public bool IsFailed { get; }
    public T Value { get; }              // Available when IsSuccess = true
    public List<Error> Errors { get; }   // Available when IsFailed = true
    
    public bool HasError<TError>() where TError : Error;  // Check for specific error types
}
```

**Error Hierarchy:**
```mermaid
graph TD
    A[Error Base] → B[Hardware Errors]
    A → C[Communication Errors]  
    A → D[Business Logic Errors]
    A → E[Configuration Errors]
    
    B → F[PrinterCoverOpenError]
    B → G[PaperError]
    C → H[CommunicationTimeoutError]
    D → I[ReceiptNumberError]
```

## Layered Architecture

### Abstraction Layer (`CronisNext.FiscalPrinter.Abstractions`)

Contains all **interfaces, models, and enums** your application interacts with:

```
├── Interfaces/
│   ├── IFiscalPrinterService.cs      # Main service interface
│   ├── IPrinterContext.cs            # State management
│   └── ICustomerDisplayService.cs    # Display operations
├── Models/
│   ├── Receipt.cs                    # Sales receipt model
│   ├── Invoice.cs                    # Business invoice model
│   ├── PrinterStatus.cs              # Hardware status
│   └── PaymentResponse.cs            # Cash drawer data
├── Enums/
│   ├── PaidMode.cs                   # 24 payment methods
│   ├── PrinterStatusType.cs          # Status categories
│   └── ReceiptType.cs                # Document types
└── Results/
    └── PrintResponse.cs              # Operation results
```

### Implementation Layer (`Szintezis.FisCat.Aee`)

Provides concrete implementation for **FisCat printer hardware**:

```
├── Services/
│   ├── FisCatPrinterService.cs           # Main implementation
│   ├── FisCatPrinterServiceTelemetryProxy.cs  # Instrumentation wrapper
│   └── UpdateFiscalPrinterHostedService.cs    # Background monitoring
├── Extensions/
│   └── ServiceCollectionExtensions.cs    # DI registration
├── Models/
│   └── Internal implementation models
└── Communication/
    └── HTTP client configuration
```

## Dependency Injection Configuration

The library uses a **proxy pattern** for telemetry and instrumentation:

```csharp
services.AddFisCatPrinter(uri, eventConfig)
```

**What gets registered:**

| Interface | Implementation | Lifetime | Purpose |
|-----------|---------------|----------|---------|
| `IFiscalPrinterService` | `FisCatPrinterServiceTelemetryProxy` | Scoped | Main API with telemetry |
| `IPrinterContext` | `PrinterContext` | Singleton | State management |
| `ICustomerDisplayService` | `CustomerDisplayService` | Scoped | Display operations |
| `UpdateFiscalPrinterHostedService` | Background service | Singleton | Status monitoring |

**Telemetry Proxy Pattern:**
```mermaid
graph LR
    A[Your Code] → B[IFiscalPrinterService]
    B → C[TelemetryProxy]
    C → D[Logging & Metrics]
    C → E[Actual Implementation]
    E → F[Hardware]
```

## Event-Driven Architecture

The library supports **event publishing** for real-time UI updates:

```csharp
services.AddFisCatPrinter(
    fisCatUri: new Uri("http://localhost:8080"),
    eventPublisherConfiguration: serviceProvider => eventData => 
    {
        // Publish to your event system
        var eventAggregator = serviceProvider.GetRequiredService<IEventAggregator>();
        eventAggregator.PublishAsync(new FiscalPrinterEvent { Data = eventData });
        
        // Or SignalR for web apps
        var hubContext = serviceProvider.GetRequiredService<IHubContext<FiscalPrinterHub>>();
        hubContext.Clients.All.SendAsync("FiscalPrinterEvent", eventData);
    });
```

## Communication Architecture

**HTTP-based communication** with the FisCat printer service:

```mermaid
graph TB
    A[Your Application] → B[IFiscalPrinterService]
    B → C[HTTP Client]
    C → D[FisCat Service<br/>Port 8080]
    D → E[Printer Hardware]
    
    F[Background Monitor] → C
    G[Status Updates] -.-> F
```

**Connection Management:**
- **Persistent HTTP client** with connection pooling
- **Automatic retry** with exponential backoff
- **Timeout configuration** (default: 30 seconds)
- **Keep-alive** for optimal performance

## Memory Management

The library is designed for **long-running applications** with proper resource management:

### Singleton Context
```csharp
// IPrinterContext is singleton - shared across all requests
services.AddSingleton<IPrinterContext, PrinterContext>();
```

### Scoped Services
```csharp
// IFiscalPrinterService is scoped - new instance per request/operation
services.AddScoped<IFiscalPrinterService, FisCatPrinterServiceTelemetryProxy>();
```

### Background Services
```csharp
// Automatic status monitoring - singleton background service
services.AddHostedService<UpdateFiscalPrinterHostedService>();
```

## Error Propagation

Errors flow through the architecture layers:

```mermaid
graph TB
    A[Hardware Error] → B[HTTP Response]
    B → C[Implementation Layer]
    C → D[Result<T> with Error]
    D → E[Telemetry Proxy]
    E → F[Logging & Metrics]
    E → G[Your Application Code]
    G → H[Error Handling Logic]
```

**Error Handling Chain:**
1. **Hardware** reports error condition
2. **Implementation** converts to specific error type
3. **Proxy** logs error and updates metrics
4. **Application** receives `Result<T>` with error details
5. **User code** handles specific error types

## Integration Patterns

### Blazor Integration
```csharp
// Real-time status updates via SignalR
@implements IAsyncDisposable
@inject IHubConnection HubConnection

protected override async Task OnInitializedAsync()
{
    HubConnection.On<object>("FiscalPrinterEvent", async (eventData) =>
    {
        await InvokeAsync(StateHasChanged);
    });
}
```

### MAUI Integration
```csharp
// Platform-specific implementations
#if WINDOWS
builder.Services.AddFisCatPrinter(new Uri("http://localhost:8080"), ...);
#elif ANDROID
builder.Services.AddAndroidFiscalPrinterServices();
#endif
```

### Background Services
```csharp
public class OrderProcessingService : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // Wait for printer initialization
        await _printerContext.UntilInitialized(stoppingToken);
        
        // Process orders with fiscal printer
        while (!stoppingToken.IsCancellationRequested)
        {
            await ProcessPendingOrdersAsync(stoppingToken);
        }
    }
}
```

## Performance Considerations

### Connection Pooling
- HTTP client reuses connections
- Configurable timeout and retry policies
- Keep-alive headers for optimal performance

### Caching
- Printer status cached in `IPrinterContext`
- Configuration data cached (exchange rates, payment names)
- Background refresh every 5 seconds

### Async Operations
- All I/O operations are fully async
- CancellationToken support throughout
- Non-blocking status monitoring

## Usage Example

Here's a complete example showing the architecture in action:

```csharp
public class FiscalPrinterService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPrinterContext _printerContext;
    private readonly ILogger<FiscalPrinterService> _logger;

    public FiscalPrinterService(
        IFiscalPrinterService fiscalPrinter,
        IPrinterContext printerContext,
        ILogger<FiscalPrinterService> logger)
    {
        _fiscalPrinter = fiscalPrinter;
        _printerContext = printerContext;
        _logger = logger;
    }

    public async Task<Result<string>> ProcessSaleAsync(
        List<SaleItem> items,
        List<PaymentInfo> payments,
        CancellationToken cancellationToken)
    {
        // Wait for printer initialization
        await _printerContext.UntilInitialized(cancellationToken);
        
        // Check printer state
        if (_printerContext.State != PrinterStatusType.Usable)
        {
            return Result.Fail($"Printer not ready: {_printerContext.State}");
        }

        // Build receipt
        var receipt = new Receipt
        {
            Barcode = $"SALE{DateTime.Now:yyyyMMddHHmmss}",
            TotalAmount = items.Sum(i => i.Total),
            Items = items.Select(MapToReceiptItem).ToList(),
            Payments = payments.Select(MapToReceiptPayment).ToList()
        };

        // Print receipt
        var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
        
        if (result.IsSuccess)
        {
            _logger.LogInformation("Sale processed successfully: {ReceiptNo}", result.Value.ReceiptNo);
            return Result.Ok(result.Value.ReceiptNo ?? "Unknown");
        }
        else
        {
            _logger.LogError("Sale processing failed: {Errors}", string.Join(", ", result.Errors));
            return Result.Fail(result.Errors);
        }
    }

    private Receipt.Item MapToReceiptItem(SaleItem item)
    {
        return new Receipt.Item
        {
            ShortName = item.Name,
            SalesUnitTypeCode = item.Unit,
            Precision = 0,
            Quantity = item.Quantity,
            GrossPrice = item.UnitPrice,
            GrossValue = item.Total,
            VatCode = item.VatCategory
        };
    }

    private Receipt.Payment MapToReceiptPayment(PaymentInfo payment)
    {
        return new Receipt.Payment
        {
            Amount = payment.Amount,
            PaidMode = payment.Method
        };
    }
}
```

## Next Steps

Now that you understand the architecture:

1. **[Fundamental Concepts](../Core-Concepts/Fundamental-Concepts.md)** - Learn fiscal printer concepts
2. **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Implement health monitoring
3. **[Error Handling](../Reference/Error-Handling.md)** - Robust error management
4. **[Integration Patterns](../Integration/)** - Platform-specific implementations
