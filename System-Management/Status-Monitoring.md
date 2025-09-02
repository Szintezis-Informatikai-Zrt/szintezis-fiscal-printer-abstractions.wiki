# Status Monitoring

The CronisNext Fiscal Printer Library provides **comprehensive status monitoring** and **initialization management** through real-time hardware monitoring and proper startup sequences for reliable fiscal printer operations.

## Status Monitoring Architecture

The library implements **continuous status monitoring** through a multi-layered approach:

```mermaid
graph TD
    A[Hardware Status] → B[Background Service]
    B → C[IPrinterContext Updates]
    C → D[Status Evaluation]
    D → E[Event Publication]
    E → F[Application Notifications]
    
    G[Every 5 Seconds] -.-> B
    H[Real-time Updates] -.-> E
    I[Status Categories] -.-> D
```

### Core Components

| Component | Purpose | Responsibility |
|-----------|---------|----------------|
| **`IPrinterContext`** | State management | Centralized status tracking |
| **Background Service** | Monitoring | Automatic status refresh |
| **Event System** | Notifications | Real-time status updates |
| **Status Evaluation** | Analysis | Convert hardware status to operational state |

## Printer Context Interface

The **`IPrinterContext`** serves as the centralized state manager for all printer operations:

```csharp
public interface IPrinterContext
{
    bool Initialized { get; }           // Printer ready for operations
    PrinterStatusType State { get; }    // Current operational state
    PrinterStatus? Status { get; }      // Detailed hardware status
    
    void Initialize();                  // Start initialization process
    Task UntilInitialized(CancellationToken cancellationToken); // Wait for ready state
    void SetStatus(PrinterStatus? status);                      // Update hardware status
    void SetErrorState();                                       // Set error condition
}
```

### Status Types

The system categorizes printer status into **three operational states**:

| State | Description | Operations Allowed |
|-------|-------------|-------------------|
| **`Usable`** | Ready for all operations | Full functionality |
| **`Warning`** | Non-critical issues present | Limited operations |
| **`Error`** | Critical issues preventing operations | No fiscal operations |

### Context Usage

```csharp
public class FiscalOperationService
{
    private readonly IPrinterContext _printerContext;
    private readonly IFiscalPrinterService _fiscalPrinter;

    public async Task<Result<string>> SafeOperationAsync(CancellationToken cancellationToken)
    {
        // Wait for printer initialization
        await _printerContext.UntilInitialized(cancellationToken);
        
        // Check printer state before operation
        if (_printerContext.State != PrinterStatusType.Usable)
        {
            return Result.Fail($"Printer not ready: {_printerContext.State}");
        }
        
        // Proceed with fiscal operation
        var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
        return result.IsSuccess 
            ? Result.Ok(result.Value.ReceiptNo ?? "Unknown")
            : Result.Fail(result.Errors);
    }
}
```

## Initialization Process

**Proper initialization** is critical for fiscal printer operations:

```mermaid
graph TD
    A[Application Startup] → B[Context.Initialize()]
    B → C[Background Communication Setup]
    C → D{Hardware Response?}
    D →|Success| E[Status Refresh Loop]
    D →|Failure| F[Set Error State]
    E → G[Context.Initialized = true]
    F → H[Context.State = Error]
    G → I[Ready for Operations]
    
    J[UpdateFiscalPrinterHostedService] → E
    K[Every 5 Seconds] → J
```

### Initialization Implementation

```csharp
public class PrinterInitializationService
{
    private readonly IPrinterContext _printerContext;
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ILogger<PrinterInitializationService> _logger;

    public async Task<Result<InitializationResult>> InitializePrinterAsync(
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Starting printer initialization");

            // Step 1: Start initialization process
            _printerContext.Initialize();

            // Step 2: Wait for initialization with timeout
            using var timeoutCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
            timeoutCts.CancelAfter(TimeSpan.FromSeconds(30));

            await _printerContext.UntilInitialized(timeoutCts.Token);

            // Step 3: Verify printer status
            var statusResult = await VerifyPrinterStatusAsync(cancellationToken);
            if (statusResult.IsFailed)
            {
                return Result.Fail(statusResult.Errors);
            }

            _logger.LogInformation("Printer initialization completed successfully");
            return Result.Ok(new InitializationResult
            {
                IsInitialized = _printerContext.Initialized,
                State = _printerContext.State,
                InitializationTime = DateTime.UtcNow,
                Status = _printerContext.Status
            });
        }
        catch (OperationCanceledException)
        {
            _logger.LogError("Printer initialization timed out");
            return Result.Fail("Initialization timeout after 30 seconds");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Printer initialization failed");
            return Result.Fail($"Initialization error: {ex.Message}");
        }
    }

    private async Task<Result> VerifyPrinterStatusAsync(CancellationToken cancellationToken)
    {
        if (!_printerContext.Initialized)
        {
            return Result.Fail("Printer context not initialized");
        }

        // Force status refresh
        var refreshResult = await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
        if (refreshResult.IsFailed)
        {
            return Result.Fail($"Status refresh failed: {refreshResult.Errors}");
        }

        // Evaluate final state
        switch (_printerContext.State)
        {
            case PrinterStatusType.Usable:
                _logger.LogInformation("Printer is ready for operations");
                return Result.Ok();
                
            case PrinterStatusType.Warning:
                _logger.LogWarning("Printer initialized with warnings: {Status}", _printerContext.Status);
                return Result.Ok(); // Allow operations with warnings
                
            case PrinterStatusType.Error:
                var errors = GetActiveErrors(_printerContext.Status);
                _logger.LogError("Printer has critical errors: {Errors}", string.Join(", ", errors));
                return Result.Fail($"Critical printer errors: {string.Join(", ", errors)}");
                
            default:
                return Result.Fail("Unknown printer state");
        }
    }
}

public class InitializationResult
{
    public bool IsInitialized { get; set; }
    public PrinterStatusType State { get; set; }
    public DateTime InitializationTime { get; set; }
    public PrinterStatus? Status { get; set; }
}
```

## Background Status Monitoring

The **`UpdateFiscalPrinterHostedService`** automatically monitors printer status:

### Background Service Implementation

```csharp
public class StatusMonitoringService : BackgroundService
{
    private readonly IPrinterContext _printerContext;
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IEventAggregator _eventAggregator;
    private readonly ILogger<StatusMonitoringService> _logger;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Status monitoring service started");

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                // Wait for printer to be initialized
                await _printerContext.UntilInitialized(stoppingToken);

                // Refresh printer status
                await RefreshPrinterStatusAsync(stoppingToken);

                // Wait 5 seconds before next refresh
                await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
            }
            catch (OperationCanceledException)
            {
                _logger.LogInformation("Status monitoring service stopping");
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error during status monitoring");
                // Wait longer on errors to avoid tight error loops
                await Task.Delay(TimeSpan.FromSeconds(15), stoppingToken);
            }
        }

        _logger.LogInformation("Status monitoring service stopped");
    }

    private async Task RefreshPrinterStatusAsync(CancellationToken cancellationToken)
    {
        try
        {
            var previousState = _printerContext.State;

            // Refresh status from hardware
            var refreshResult = await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
            
            if (refreshResult.IsFailed)
            {
                _logger.LogWarning("Status refresh failed: {Errors}", 
                    string.Join(", ", refreshResult.Errors));
                return;
            }

            var currentState = _printerContext.State;

            // Publish state change event if state changed
            if (previousState != currentState)
            {
                _logger.LogInformation("Printer state changed: {PreviousState} → {CurrentState}", 
                    previousState, currentState);

                await _eventAggregator.PublishAsync(new PrinterStateChangedEvent
                {
                    PreviousState = previousState,
                    CurrentState = currentState,
                    Status = _printerContext.Status,
                    Timestamp = DateTime.UtcNow
                });
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during status refresh");
        }
    }
}
```

## Hardware Status Details

The **`PrinterStatus`** model provides comprehensive hardware condition information:

### Status Properties

```csharp
public class PrinterStatus
{
    // Critical Hardware Issues
    public bool ErrorComm { get; set; }                    // Communication failure
    public bool PrintingMechanismFailure { get; set; }     // Hardware malfunction
    public bool PrinterCover { get; set; }                 // Cover is open
    public bool PaperError { get; set; }                   // No paper or paper jam
    
    // Warning Conditions
    public bool SalesOver24Hours { get; set; }             // Day not closed in 24h
    public bool VfdDisplayDisconnected { get; set; }       // Customer display offline
    public bool LowBattery { get; set; }                   // Backup battery low
    public bool UserSuspend { get; set; }                  // Manually suspended
    
    // Operational Information
    public bool DayOpened { get; set; }                    // Fiscal day is open
}
```

### Status Evaluation Logic

```csharp
public class PrinterStatusEvaluator
{
    public PrinterStatusType EvaluateStatus(PrinterStatus? status)
    {
        if (status == null)
            return PrinterStatusType.Error;

        // Critical errors that prevent operations
        var criticalErrors = new[]
        {
            status.ErrorComm,
            status.PrintingMechanismFailure,
            status.PrinterCover,
            status.PaperError
        };

        if (criticalErrors.Any(error => error))
            return PrinterStatusType.Error;

        // Warning conditions that don't prevent operations
        var warningConditions = new[]
        {
            status.SalesOver24Hours,
            status.VfdDisplayDisconnected,
            status.LowBattery,
            status.UserSuspend
        };

        if (warningConditions.Any(warning => warning))
            return PrinterStatusType.Warning;

        return PrinterStatusType.Usable;
    }

    public List<string> GetActiveErrors(PrinterStatus? status)
    {
        var errors = new List<string>();
        if (status == null) return errors;

        if (status.ErrorComm) errors.Add("Communication Error");
        if (status.PrintingMechanismFailure) errors.Add("Printing Mechanism Failure");
        if (status.PrinterCover) errors.Add("Printer Cover Open");
        if (status.PaperError) errors.Add("Paper Error");
        if (status.SalesOver24Hours) errors.Add("Sales Over 24 Hours - Day Must Close");
        if (status.VfdDisplayDisconnected) errors.Add("Customer Display Disconnected");
        if (status.LowBattery) errors.Add("Low Battery");
        if (status.UserSuspend) errors.Add("User Suspended");

        return errors;
    }

    public List<string> GetActiveWarnings(PrinterStatus? status)
    {
        var warnings = new List<string>();
        if (status == null) return warnings;

        if (status.VfdDisplayDisconnected) warnings.Add("Customer display offline");
        if (status.LowBattery) warnings.Add("Backup battery low");
        if (status.SalesOver24Hours) warnings.Add("Fiscal day should be closed");
        if (status.UserSuspend) warnings.Add("Printer manually suspended");

        return warnings;
    }
}
```

## Event-Driven Status Updates

The system publishes **status change events** for real-time application updates:

### Status Change Events

```csharp
public class PrinterStateChangedEvent
{
    public PrinterStatusType PreviousState { get; set; }
    public PrinterStatusType CurrentState { get; set; }
    public PrinterStatus? Status { get; set; }
    public DateTime Timestamp { get; set; }
}

public class PrinterWarningEvent
{
    public List<string> Warnings { get; set; } = [];
    public PrinterStatus Status { get; set; } = new();
    public DateTime Timestamp { get; set; }
}
```

### Event Subscription

```csharp
public class PrinterStatusNotificationService
{
    private readonly IEventAggregator _eventAggregator;
    private readonly INotificationService _notificationService;
    private IDisposable? _statusSubscription;

    public void StartMonitoring()
    {
        _statusSubscription = _eventAggregator
            .GetEvent<PrinterStateChangedEvent>()
            .Subscribe(async e => await HandleStatusChangeAsync(e));
    }

    private async Task HandleStatusChangeAsync(PrinterStateChangedEvent statusEvent)
    {
        switch (statusEvent.CurrentState)
        {
            case PrinterStatusType.Usable:
                await _notificationService.ShowSuccessAsync("Printer is ready for operations");
                break;

            case PrinterStatusType.Warning:
                var warnings = GetActiveWarnings(statusEvent.Status);
                await _notificationService.ShowWarningAsync($"Printer warnings: {string.Join(", ", warnings)}");
                break;

            case PrinterStatusType.Error:
                var errors = GetActiveErrors(statusEvent.Status);
                await _notificationService.ShowErrorAsync($"Printer errors: {string.Join(", ", errors)}");
                break;
        }
    }

    public void StopMonitoring()
    {
        _statusSubscription?.Dispose();
    }
}
```

## Integration with Applications

### Blazor Integration

```csharp
@implements IDisposable
@inject IPrinterContext PrinterContext
@inject IEventAggregator EventAggregator

<div class="printer-status">
    <div class="status-indicator @GetStatusClass()">
        <i class="@GetStatusIcon()"></i>
        <span>@GetStatusText()</span>
    </div>
    
    @if (ActiveErrors.Any())
    {
        <div class="alert alert-danger">
            <strong>Errors:</strong>
            <ul>
                @foreach (var error in ActiveErrors)
                {
                    <li>@error</li>
                }
            </ul>
        </div>
    }
    
    @if (ActiveWarnings.Any())
    {
        <div class="alert alert-warning">
            <strong>Warnings:</strong>
            <ul>
                @foreach (var warning in ActiveWarnings)
                {
                    <li>@warning</li>
                }
            </ul>
        </div>
    }
</div>

@code {
    private List<string> ActiveErrors { get; set; } = [];
    private List<string> ActiveWarnings { get; set; } = [];
    private IDisposable? _statusSubscription;

    protected override void OnInitialized()
    {
        _statusSubscription = EventAggregator
            .GetEvent<PrinterStateChangedEvent>()
            .Subscribe(async e => await HandleStatusUpdateAsync(e));
        
        // Initial status update
        UpdateStatus();
    }

    private async Task HandleStatusUpdateAsync(PrinterStateChangedEvent statusEvent)
    {
        UpdateStatus();
        await InvokeAsync(StateHasChanged);
    }

    private void UpdateStatus()
    {
        var evaluator = new PrinterStatusEvaluator();
        ActiveErrors = evaluator.GetActiveErrors(PrinterContext.Status);
        ActiveWarnings = evaluator.GetActiveWarnings(PrinterContext.Status);
    }

    private string GetStatusClass()
    {
        return PrinterContext.State switch
        {
            PrinterStatusType.Usable => "status-usable",
            PrinterStatusType.Warning => "status-warning",
            PrinterStatusType.Error => "status-error",
            _ => "status-unknown"
        };
    }

    private string GetStatusIcon()
    {
        return PrinterContext.State switch
        {
            PrinterStatusType.Usable => "fas fa-check-circle",
            PrinterStatusType.Warning => "fas fa-exclamation-triangle",
            PrinterStatusType.Error => "fas fa-times-circle",
            _ => "fas fa-question-circle"
        };
    }

    private string GetStatusText()
    {
        if (!PrinterContext.Initialized)
            return "Initializing...";
            
        return PrinterContext.State switch
        {
            PrinterStatusType.Usable => "Ready",
            PrinterStatusType.Warning => "Warning",
            PrinterStatusType.Error => "Error",
            _ => "Unknown"
        };
    }

    public void Dispose()
    {
        _statusSubscription?.Dispose();
    }
}
```

### MAUI Integration

```csharp
public partial class PrinterStatusPage : ContentPage
{
    private readonly IPrinterContext _printerContext;
    private readonly IEventAggregator _eventAggregator;
    private IDisposable? _statusSubscription;

    public PrinterStatusPage(IPrinterContext printerContext, IEventAggregator eventAggregator)
    {
        InitializeComponent();
        _printerContext = printerContext;
        _eventAggregator = eventAggregator;
    }

    protected override void OnAppearing()
    {
        base.OnAppearing();
        
        _statusSubscription = _eventAggregator
            .GetEvent<PrinterStateChangedEvent>()
            .Subscribe(async e => await UpdateStatusDisplayAsync(e));
            
        UpdateStatusDisplay();
    }

    protected override void OnDisappearing()
    {
        base.OnDisappearing();
        _statusSubscription?.Dispose();
    }

    private async Task UpdateStatusDisplayAsync(PrinterStateChangedEvent statusEvent)
    {
        await MainThread.InvokeOnMainThreadAsync(() => UpdateStatusDisplay());
    }

    private void UpdateStatusDisplay()
    {
        StatusLabel.Text = _printerContext.Initialized ? "Ready" : "Initializing...";
        
        StatusIcon.Source = _printerContext.State switch
        {
            PrinterStatusType.Usable => "status_ok.png",
            PrinterStatusType.Warning => "status_warning.png",
            PrinterStatusType.Error => "status_error.png",
            _ => "status_unknown.png"
        };

        var evaluator = new PrinterStatusEvaluator();
        var errors = evaluator.GetActiveErrors(_printerContext.Status);
        var warnings = evaluator.GetActiveWarnings(_printerContext.Status);

        ErrorsList.ItemsSource = errors;
        WarningsList.ItemsSource = warnings;
        
        ErrorsSection.IsVisible = errors.Any();
        WarningsSection.IsVisible = warnings.Any();
    }
}
```

## Diagnostic and Troubleshooting

### Status Diagnostics

```csharp
public class PrinterDiagnosticsService
{
    public async Task<Result<DiagnosticReport>> GenerateDiagnosticReportAsync(
        CancellationToken cancellationToken)
    {
        var report = new DiagnosticReport
        {
            Timestamp = DateTime.UtcNow,
            PrinterInitialized = _printerContext.Initialized,
            PrinterState = _printerContext.State
        };

        try
        {
            // Collect current status
            var statusResult = await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
            report.StatusRefreshSuccess = statusResult.IsSuccess;
            report.PrinterStatus = _printerContext.Status;

            // Collect diagnostic information
            var diagResult = await _fiscalPrinter.ReadDiagnAsync(cancellationToken);
            if (diagResult.IsSuccess)
            {
                report.DiagnosticData = diagResult.Value;
            }

            // Evaluate status
            var evaluator = new PrinterStatusEvaluator();
            report.ActiveErrors = evaluator.GetActiveErrors(_printerContext.Status);
            report.ActiveWarnings = evaluator.GetActiveWarnings(_printerContext.Status);

            return Result.Ok(report);
        }
        catch (Exception ex)
        {
            report.DiagnosticError = ex.Message;
            return Result.Ok(report);
        }
    }
}

public class DiagnosticReport
{
    public DateTime Timestamp { get; set; }
    public bool PrinterInitialized { get; set; }
    public PrinterStatusType PrinterState { get; set; }
    public bool StatusRefreshSuccess { get; set; }
    public PrinterStatus? PrinterStatus { get; set; }
    public string? DiagnosticData { get; set; }
    public string? DiagnosticError { get; set; }
    public List<string> ActiveErrors { get; set; } = [];
    public List<string> ActiveWarnings { get; set; } = [];
}
```

## Best Practices

### Initialization

1. **Early Initialization**: Initialize printer context early in application lifecycle
2. **Timeout Handling**: Use appropriate timeouts for initialization
3. **Error Recovery**: Implement retry logic for initialization failures
4. **Status Verification**: Always verify status after initialization

### Monitoring

1. **Event Handling**: Subscribe to status change events for real-time updates
2. **Background Monitoring**: Let background service handle automatic monitoring
3. **Error Logging**: Log all status changes and errors for troubleshooting
4. **Performance**: Avoid blocking operations while waiting for status updates

### Error Handling

1. **Graceful Degradation**: Handle status errors gracefully
2. **User Feedback**: Provide clear feedback about printer status
3. **Automatic Recovery**: Implement recovery strategies where possible
4. **Escalation**: Have escalation procedures for persistent issues

## Related Topics

- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
- **[Payment Processing](Payment-Processing.md)** - Transaction processing patterns
- **[Blazor Integration](../Integration/Blazor-Integration.md)** - Web application integration
- **[MAUI Integration](../Integration/MAUI-Integration.md)** - Mobile application integration
