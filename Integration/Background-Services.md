# Background Services

The CronisNext Fiscal Printer Library provides **comprehensive background service capabilities** for **automated operations**, **continuous monitoring**, and **scheduled tasks** that ensure reliable fiscal printer operation without user intervention.

## Background Services Architecture

Background services integrate seamlessly with .NET hosting and dependency injection to provide robust automation:

```mermaid
graph TD
    A[Host Application] → B[Background Services]
    B → C[Fiscal Printer Monitoring]
    B → D[Automated Operations]
    B → E[Scheduled Tasks]
    
    F[Health Monitoring] → G[Status Checks]
    F → H[Error Detection]
    F → I[Recovery Actions]
    
    J[Automation Engine] → K[Day Management]
    J → L[Report Generation]
    J → M[Maintenance Tasks]
```

### Service Categories

| Service Type | Purpose | Execution Model | Critical Operations |
|--------------|---------|-----------------|-------------------|
| **Monitoring Services** | Real-time status tracking | Continuous | Status refresh, error detection |
| **Automation Services** | Scheduled operations | Timer-based | Day closure, report generation |
| **Maintenance Services** | System upkeep | Periodic | Configuration backup, cleanup |
| **Recovery Services** | Error handling | Event-driven | Reconnection, state recovery |

## Core Background Service Implementation

### Base Fiscal Background Service

```csharp
public abstract class FiscalBackgroundServiceBase : BackgroundService
{
    protected readonly IFiscalPrinterService _fiscalPrinter;
    protected readonly IPrinterContext _printerContext;
    protected readonly IServiceScope _scope;
    protected readonly ILogger _logger;
    protected readonly CancellationTokenSource _cancellationTokenSource;

    protected FiscalBackgroundServiceBase(
        IServiceScopeFactory scopeFactory,
        ILogger logger)
    {
        _scope = scopeFactory.CreateScope();
        _fiscalPrinter = _scope.ServiceProvider.GetRequiredService<IFiscalPrinterService>();
        _printerContext = _scope.ServiceProvider.GetRequiredService<IPrinterContext>();
        _logger = logger;
        _cancellationTokenSource = new CancellationTokenSource();
    }

    protected abstract TimeSpan ExecutionInterval { get; }
    protected abstract string ServiceName { get; }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("{ServiceName} background service started", ServiceName);

        using var combinedToken = CancellationTokenSource.CreateLinkedTokenSource(
            stoppingToken, _cancellationTokenSource.Token);

        while (!combinedToken.Token.IsCancellationRequested)
        {
            try
            {
                await ExecuteServiceOperationAsync(combinedToken.Token);
                await Task.Delay(ExecutionInterval, combinedToken.Token);
            }
            catch (OperationCanceledException)
            {
                _logger.LogInformation("{ServiceName} background service stopping", ServiceName);
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error in {ServiceName} background service", ServiceName);
                
                // Wait longer on errors to avoid tight error loops
                var errorDelay = TimeSpan.FromMilliseconds(Math.Min(ExecutionInterval.TotalMilliseconds * 2, 300000));
                await Task.Delay(errorDelay, combinedToken.Token);
            }
        }

        _logger.LogInformation("{ServiceName} background service stopped", ServiceName);
    }

    protected abstract Task ExecuteServiceOperationAsync(CancellationToken cancellationToken);

    protected async Task<bool> EnsurePrinterAvailableAsync(CancellationToken cancellationToken)
    {
        try
        {
            if (!_printerContext.Initialized)
            {
                await _printerContext.UntilInitialized(cancellationToken);
            }

            return _printerContext.State != PrinterStatusType.Error;
        }
        catch (Exception ex)
        {
            _logger.LogWarning(ex, "Printer availability check failed");
            return false;
        }
    }

    public override void Dispose()
    {
        _cancellationTokenSource?.Cancel();
        _cancellationTokenSource?.Dispose();
        _scope?.Dispose();
        base.Dispose();
    }
}
```

## Real-Time Monitoring Service

### Continuous Status Monitoring

```csharp
public class FiscalPrinterMonitoringService : FiscalBackgroundServiceBase
{
    private readonly IEventAggregator _eventAggregator;
    private readonly INotificationService _notificationService;
    private PrinterStatus? _lastStatus;
    private DateTime _lastStatusUpdate = DateTime.MinValue;

    public FiscalPrinterMonitoringService(
        IServiceScopeFactory scopeFactory,
        IEventAggregator eventAggregator,
        INotificationService notificationService,
        ILogger<FiscalPrinterMonitoringService> logger)
        : base(scopeFactory, logger)
    {
        _eventAggregator = eventAggregator;
        _notificationService = notificationService;
    }

    protected override TimeSpan ExecutionInterval => TimeSpan.FromSeconds(15);
    protected override string ServiceName => "Fiscal Printer Monitoring";

    protected override async Task ExecuteServiceOperationAsync(CancellationToken cancellationToken)
    {
        if (!await EnsurePrinterAvailableAsync(cancellationToken))
        {
            await HandlePrinterUnavailableAsync(cancellationToken);
            return;
        }

        await RefreshPrinterStatusAsync(cancellationToken);
        await CheckForStatusChangesAsync(cancellationToken);
        await CheckForCriticalConditionsAsync(cancellationToken);
        await ValidateBusinessRulesAsync(cancellationToken);
    }

    private async Task RefreshPrinterStatusAsync(CancellationToken cancellationToken)
    {
        try
        {
            var result = await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
            if (result.IsSuccess)
            {
                _lastStatusUpdate = DateTime.UtcNow;
                _logger.LogDebug("Status refreshed successfully at {Timestamp}", _lastStatusUpdate);
            }
            else
            {
                _logger.LogWarning("Status refresh failed: {Errors}", string.Join(", ", result.Errors));
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during status refresh");
        }
    }

    private async Task CheckForStatusChangesAsync(CancellationToken cancellationToken)
    {
        var currentStatus = _printerContext.Status;
        if (currentStatus == null) return;

        if (_lastStatus == null || HasStatusChanged(_lastStatus, currentStatus))
        {
            await PublishStatusChangeEventAsync(_lastStatus, currentStatus, cancellationToken);
            _lastStatus = CloneStatus(currentStatus);
        }
    }

    private async Task CheckForCriticalConditionsAsync(CancellationToken cancellationToken)
    {
        var status = _printerContext.Status;
        if (status == null) return;

        // Check for critical hardware issues
        if (status.PrintingMechanismFailure)
        {
            await _notificationService.NotifyCriticalErrorAsync(
                "Printing mechanism failure detected - printer requires service", cancellationToken);
        }

        // Check for paper issues
        if (status.PaperError)
        {
            await _notificationService.NotifyWarningAsync(
                "Paper error detected - check paper supply", cancellationToken);
        }

        // Check for cover issues
        if (status.PrinterCover)
        {
            await _notificationService.NotifyWarningAsync(
                "Printer cover is open", cancellationToken);
        }

        // Check for day management issues
        if (status.SalesOver24Hours)
        {
            await _notificationService.NotifyUrgentAsync(
                "Fiscal day must be closed - over 24 hours", cancellationToken);
        }
    }

    private async Task ValidateBusinessRulesAsync(CancellationToken cancellationToken)
    {
        var status = _printerContext.Status;
        if (status == null) return;

        // Business rule: Check if day should be automatically closed
        if (status.DayOpened && ShouldAutoCloseDay())
        {
            await _eventAggregator.PublishAsync(new AutoCloseDayRequiredEvent
            {
                Reason = "Scheduled auto-close time reached",
                Timestamp = DateTime.UtcNow
            }, cancellationToken);
        }

        // Business rule: Check for extended inactivity
        var timeSinceLastUpdate = DateTime.UtcNow - _lastStatusUpdate;
        if (timeSinceLastUpdate > TimeSpan.FromMinutes(5))
        {
            _logger.LogWarning("Extended period without status updates: {Duration}", timeSinceLastUpdate);
        }
    }

    private async Task PublishStatusChangeEventAsync(
        PrinterStatus? previousStatus,
        PrinterStatus currentStatus,
        CancellationToken cancellationToken)
    {
        var statusChangeEvent = new PrinterStatusChangedEvent
        {
            PreviousStatus = previousStatus,
            CurrentStatus = currentStatus,
            Timestamp = DateTime.UtcNow,
            Changes = IdentifyStatusChanges(previousStatus, currentStatus)
        };

        await _eventAggregator.PublishAsync(statusChangeEvent, cancellationToken);
        _logger.LogInformation("Status change detected and published: {Changes}", 
            string.Join(", ", statusChangeEvent.Changes));
    }

    private bool ShouldAutoCloseDay()
    {
        var now = DateTime.Now;
        var autoCloseTime = new DateTime(now.Year, now.Month, now.Day, 23, 0, 0); // 11:00 PM
        return now >= autoCloseTime;
    }

    private bool HasStatusChanged(PrinterStatus previous, PrinterStatus current)
    {
        return previous.DayOpened != current.DayOpened ||
               previous.PaperError != current.PaperError ||
               previous.PrinterCover != current.PrinterCover ||
               previous.PrintingMechanismFailure != current.PrintingMechanismFailure ||
               previous.SalesOver24Hours != current.SalesOver24Hours ||
               previous.LowBattery != current.LowBattery;
    }

    private List<string> IdentifyStatusChanges(PrinterStatus? previous, PrinterStatus current)
    {
        var changes = new List<string>();
        
        if (previous == null)
        {
            changes.Add("Initial status received");
            return changes;
        }

        if (previous.DayOpened != current.DayOpened)
            changes.Add($"Day status: {(current.DayOpened ? "Opened" : "Closed")}");
        
        if (previous.PaperError != current.PaperError)
            changes.Add($"Paper error: {(current.PaperError ? "Detected" : "Resolved")}");
        
        if (previous.PrinterCover != current.PrinterCover)
            changes.Add($"Printer cover: {(current.PrinterCover ? "Open" : "Closed")}");
        
        if (previous.PrintingMechanismFailure != current.PrintingMechanismFailure)
            changes.Add($"Printing mechanism: {(current.PrintingMechanismFailure ? "Failed" : "Operational")}");

        return changes;
    }

    private PrinterStatus CloneStatus(PrinterStatus status)
    {
        return new PrinterStatus
        {
            DayOpened = status.DayOpened,
            PaperError = status.PaperError,
            PrinterCover = status.PrinterCover,
            PrintingMechanismFailure = status.PrintingMechanismFailure,
            SalesOver24Hours = status.SalesOver24Hours,
            LowBattery = status.LowBattery,
            UserSuspend = status.UserSuspend,
            VfdDisplayDisconnected = status.VfdDisplayDisconnected,
            ErrorComm = status.ErrorComm
        };
    }
}
```

## Automated Operations Service

### Scheduled Fiscal Operations

```csharp
public class AutomatedFiscalOperationsService : FiscalBackgroundServiceBase
{
    private readonly IDailyClosureService _dailyClosureService;
    private readonly IReportingService _reportingService;
    private readonly IConfigurationBackupService _backupService;
    private readonly IMaintenanceService _maintenanceService;

    public AutomatedFiscalOperationsService(
        IServiceScopeFactory scopeFactory,
        IDailyClosureService dailyClosureService,
        IReportingService reportingService,
        IConfigurationBackupService backupService,
        IMaintenanceService maintenanceService,
        ILogger<AutomatedFiscalOperationsService> logger)
        : base(scopeFactory, logger)
    {
        _dailyClosureService = dailyClosureService;
        _reportingService = reportingService;
        _backupService = backupService;
        _maintenanceService = maintenanceService;
    }

    protected override TimeSpan ExecutionInterval => TimeSpan.FromMinutes(30);
    protected override string ServiceName => "Automated Fiscal Operations";

    protected override async Task ExecuteServiceOperationAsync(CancellationToken cancellationToken)
    {
        if (!await EnsurePrinterAvailableAsync(cancellationToken))
        {
            _logger.LogWarning("Printer not available for automated operations");
            return;
        }

        var now = DateTime.Now;

        // Check for daily closure requirement
        await CheckDailyClosureRequirementAsync(now, cancellationToken);

        // Generate scheduled reports
        await GenerateScheduledReportsAsync(now, cancellationToken);

        // Perform configuration backups
        await PerformScheduledBackupsAsync(now, cancellationToken);

        // Execute maintenance tasks
        await ExecuteMaintenanceTasksAsync(now, cancellationToken);
    }

    private async Task CheckDailyClosureRequirementAsync(DateTime currentTime, CancellationToken cancellationToken)
    {
        try
        {
            var status = _printerContext.Status;
            if (status?.DayOpened != true)
            {
                _logger.LogDebug("Fiscal day not open, skipping closure check");
                return;
            }

            // Check if we've passed the auto-close time (11:00 PM)
            var autoCloseTime = new DateTime(currentTime.Year, currentTime.Month, currentTime.Day, 23, 0, 0);
            
            if (currentTime >= autoCloseTime)
            {
                _logger.LogInformation("Auto-close time reached, performing daily closure");
                
                var closureRequest = new DailyClosureRequest
                {
                    UserId = "SYSTEM_AUTO",
                    Reason = "Automated daily closure",
                    Notes = $"Automatic closure at {currentTime:HH:mm:ss}"
                };

                var result = await _dailyClosureService.PerformDailyClosureAsync(closureRequest, cancellationToken);
                
                if (result.IsSuccess)
                {
                    _logger.LogInformation("Automated daily closure completed successfully");
                }
                else
                {
                    _logger.LogError("Automated daily closure failed: {Errors}", 
                        string.Join(", ", result.Errors));
                }
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during daily closure check");
        }
    }

    private async Task GenerateScheduledReportsAsync(DateTime currentTime, CancellationToken cancellationToken)
    {
        try
        {
            // Generate hourly interim reports during business hours
            if (currentTime.Hour >= 8 && currentTime.Hour <= 20 && currentTime.Minute == 0)
            {
                _logger.LogInformation("Generating scheduled hourly report");
                await _reportingService.GenerateHourlyReportAsync(cancellationToken);
            }

            // Generate morning summary report at 9 AM
            if (currentTime.Hour == 9 && currentTime.Minute == 0)
            {
                _logger.LogInformation("Generating morning summary report");
                await _reportingService.GenerateMorningSummaryAsync(cancellationToken);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during scheduled report generation");
        }
    }

    private async Task PerformScheduledBackupsAsync(DateTime currentTime, CancellationToken cancellationToken)
    {
        try
        {
            // Daily backup at 2 AM
            if (currentTime.Hour == 2 && currentTime.Minute == 0)
            {
                _logger.LogInformation("Performing scheduled configuration backup");
                var backupResult = await _backupService.CreateScheduledBackupAsync(cancellationToken);
                
                if (backupResult.IsSuccess)
                {
                    _logger.LogInformation("Scheduled backup completed successfully");
                }
                else
                {
                    _logger.LogError("Scheduled backup failed: {Errors}", 
                        string.Join(", ", backupResult.Errors));
                }
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during scheduled backup");
        }
    }

    private async Task ExecuteMaintenanceTasksAsync(DateTime currentTime, CancellationToken cancellationToken)
    {
        try
        {
            // Weekly maintenance on Sundays at 3 AM
            if (currentTime.DayOfWeek == DayOfWeek.Sunday && currentTime.Hour == 3 && currentTime.Minute == 0)
            {
                _logger.LogInformation("Executing weekly maintenance tasks");
                await _maintenanceService.ExecuteWeeklyMaintenanceAsync(cancellationToken);
            }

            // Daily cleanup at 1 AM
            if (currentTime.Hour == 1 && currentTime.Minute == 0)
            {
                _logger.LogInformation("Executing daily cleanup tasks");
                await _maintenanceService.ExecuteDailyCleanupAsync(cancellationToken);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during maintenance tasks");
        }
    }
}
```

## Event-Driven Recovery Service

### Automatic Error Recovery

```csharp
public class FiscalPrinterRecoveryService : FiscalBackgroundServiceBase, INotificationHandler<PrinterStatusChangedEvent>
{
    private readonly IEventAggregator _eventAggregator;
    private readonly IRecoveryStrategyFactory _recoveryStrategyFactory;
    private readonly Queue<RecoveryOperation> _recoveryQueue = new();
    private readonly SemaphoreSlim _recoveryLock = new(1, 1);

    public FiscalPrinterRecoveryService(
        IServiceScopeFactory scopeFactory,
        IEventAggregator eventAggregator,
        IRecoveryStrategyFactory recoveryStrategyFactory,
        ILogger<FiscalPrinterRecoveryService> logger)
        : base(scopeFactory, logger)
    {
        _eventAggregator = eventAggregator;
        _recoveryStrategyFactory = recoveryStrategyFactory;
        
        // Subscribe to status change events
        _eventAggregator.Subscribe<PrinterStatusChangedEvent>(this);
    }

    protected override TimeSpan ExecutionInterval => TimeSpan.FromSeconds(5);
    protected override string ServiceName => "Fiscal Printer Recovery";

    protected override async Task ExecuteServiceOperationAsync(CancellationToken cancellationToken)
    {
        await ProcessRecoveryQueueAsync(cancellationToken);
    }

    public async Task Handle(PrinterStatusChangedEvent notification, CancellationToken cancellationToken)
    {
        try
        {
            var criticalIssues = IdentifyCriticalIssues(notification.CurrentStatus);
            
            foreach (var issue in criticalIssues)
            {
                var recoveryStrategy = _recoveryStrategyFactory.CreateStrategy(issue.IssueType);
                if (recoveryStrategy != null)
                {
                    var operation = new RecoveryOperation
                    {
                        IssueType = issue.IssueType,
                        Strategy = recoveryStrategy,
                        DetectedAt = DateTime.UtcNow,
                        Priority = issue.Priority,
                        MaxRetries = GetMaxRetries(issue.IssueType)
                    };

                    lock (_recoveryQueue)
                    {
                        _recoveryQueue.Enqueue(operation);
                    }

                    _logger.LogWarning("Queued recovery operation for {IssueType}", issue.IssueType);
                }
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception while handling status change event");
        }
    }

    private async Task ProcessRecoveryQueueAsync(CancellationToken cancellationToken)
    {
        if (!_recoveryQueue.Any()) return;

        await _recoveryLock.WaitAsync(cancellationToken);
        try
        {
            while (_recoveryQueue.Any())
            {
                var operation = _recoveryQueue.Dequeue();
                await ExecuteRecoveryOperationAsync(operation, cancellationToken);
            }
        }
        finally
        {
            _recoveryLock.Release();
        }
    }

    private async Task ExecuteRecoveryOperationAsync(RecoveryOperation operation, CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Executing recovery operation for {IssueType}, attempt {Attempt}/{MaxRetries}",
                operation.IssueType, operation.AttemptCount + 1, operation.MaxRetries);

            var result = await operation.Strategy.ExecuteAsync(cancellationToken);
            
            if (result.IsSuccess)
            {
                _logger.LogInformation("Recovery operation successful for {IssueType}", operation.IssueType);
                
                await _eventAggregator.PublishAsync(new RecoveryCompletedEvent
                {
                    IssueType = operation.IssueType,
                    Success = true,
                    CompletedAt = DateTime.UtcNow
                }, cancellationToken);
            }
            else
            {
                operation.AttemptCount++;
                
                if (operation.AttemptCount < operation.MaxRetries)
                {
                    // Re-queue for retry with exponential backoff
                    var delay = TimeSpan.FromSeconds(Math.Pow(2, operation.AttemptCount));
                    _logger.LogWarning("Recovery operation failed, will retry in {Delay}: {Errors}",
                        delay, string.Join(", ", result.Errors));
                    
                    _ = Task.Run(async () =>
                    {
                        await Task.Delay(delay, cancellationToken);
                        lock (_recoveryQueue)
                        {
                            _recoveryQueue.Enqueue(operation);
                        }
                    }, cancellationToken);
                }
                else
                {
                    _logger.LogError("Recovery operation failed permanently for {IssueType}: {Errors}",
                        operation.IssueType, string.Join(", ", result.Errors));
                    
                    await _eventAggregator.PublishAsync(new RecoveryFailedEvent
                    {
                        IssueType = operation.IssueType,
                        FinalErrors = result.Errors.ToList(),
                        FailedAt = DateTime.UtcNow
                    }, cancellationToken);
                }
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during recovery operation for {IssueType}", operation.IssueType);
        }
    }

    private List<CriticalIssue> IdentifyCriticalIssues(PrinterStatus status)
    {
        var issues = new List<CriticalIssue>();

        if (status.PrintingMechanismFailure)
        {
            issues.Add(new CriticalIssue
            {
                IssueType = IssueType.PrintingMechanismFailure,
                Priority = RecoveryPriority.Critical,
                Description = "Printing mechanism failure detected"
            });
        }

        if (!status.DayOpened && DateTime.Now.Hour >= 8 && DateTime.Now.Hour <= 20)
        {
            issues.Add(new CriticalIssue
            {
                IssueType = IssueType.DayNotOpenDuringBusinessHours,
                Priority = RecoveryPriority.High,
                Description = "Fiscal day not open during business hours"
            });
        }

        return issues;
    }

    private int GetMaxRetries(IssueType issueType)
    {
        return issueType switch
        {
            IssueType.PrintingMechanismFailure => 1, // Hardware issues usually don't benefit from retries
            IssueType.CommunicationTimeout => 5,
            IssueType.DayNotOpenDuringBusinessHours => 3,
            _ => 3
        };
    }
}

public class RecoveryOperation
{
    public IssueType IssueType { get; set; }
    public IRecoveryStrategy Strategy { get; set; } = null!;
    public DateTime DetectedAt { get; set; }
    public RecoveryPriority Priority { get; set; }
    public int AttemptCount { get; set; }
    public int MaxRetries { get; set; }
}

public class CriticalIssue
{
    public IssueType IssueType { get; set; }
    public RecoveryPriority Priority { get; set; }
    public string Description { get; set; } = "";
}

public enum IssueType
{
    PrintingMechanismFailure,
    CommunicationTimeout,
    DayNotOpenDuringBusinessHours,
    PaperError,
    CoverOpen
}

public enum RecoveryPriority
{
    Low,
    Medium,
    High,
    Critical
}
```

## Service Registration and Configuration

### Dependency Injection Setup

```csharp
// Program.cs or service configuration
public static class BackgroundServicesExtensions
{
    public static IServiceCollection AddFiscalBackgroundServices(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // Core background services
        services.AddHostedService<FiscalPrinterMonitoringService>();
        services.AddHostedService<AutomatedFiscalOperationsService>();
        services.AddHostedService<FiscalPrinterRecoveryService>();

        // Supporting services
        services.AddScoped<IDailyClosureService, DailyClosureService>();
        services.AddScoped<IReportingService, ReportingService>();
        services.AddScoped<IConfigurationBackupService, ConfigurationBackupService>();
        services.AddScoped<IMaintenanceService, MaintenanceService>();
        services.AddScoped<IRecoveryStrategyFactory, RecoveryStrategyFactory>();

        // Notification services
        services.AddScoped<INotificationService, NotificationService>();
        services.AddScoped<IEventAggregator, EventAggregator>();

        // Configuration
        services.Configure<BackgroundServiceOptions>(
            configuration.GetSection("BackgroundServices"));

        return services;
    }
}

public class BackgroundServiceOptions
{
    public TimeSpan MonitoringInterval { get; set; } = TimeSpan.FromSeconds(15);
    public TimeSpan AutomationInterval { get; set; } = TimeSpan.FromMinutes(30);
    public bool EnableAutoClosing { get; set; } = true;
    public TimeSpan AutoCloseTime { get; set; } = TimeSpan.FromHours(23); // 11 PM
    public bool EnableScheduledReports { get; set; } = true;
    public bool EnableAutomaticBackups { get; set; } = true;
}
```

## Platform-Specific Implementations

### Blazor Server Integration

```csharp
// For Blazor Server applications
public class BlazorFiscalBackgroundServiceHost
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<BlazorFiscalBackgroundServiceHost> _logger;

    public BlazorFiscalBackgroundServiceHost(
        IServiceProvider serviceProvider,
        ILogger<BlazorFiscalBackgroundServiceHost> logger)
    {
        _serviceProvider = serviceProvider;
        _logger = logger;
    }

    public async Task StartServicesAsync()
    {
        _logger.LogInformation("Starting Blazor fiscal background services");

        using var scope = _serviceProvider.CreateScope();
        
        // Start monitoring service
        var monitoringService = scope.ServiceProvider.GetRequiredService<IHostedService>();
        await monitoringService.StartAsync(CancellationToken.None);

        _logger.LogInformation("Blazor fiscal background services started");
    }
}
```

### MAUI Integration

```csharp
// For MAUI applications
#if ANDROID
[Service(ForegroundServiceType = ForegroundService.TypeDataSync)]
public class MauiFiscalBackgroundService : Service
{
    private FiscalPrinterMonitoringService? _monitoringService;

    public override IBinder? OnBind(Intent? intent) => null;

    public override StartCommandResult OnStartCommand(Intent? intent, StartCommandFlags flags, int startId)
    {
        var notification = CreateNotification();
        StartForeground(1, notification);

        // Initialize monitoring service
        var serviceProvider = MauiApplication.Current.Services;
        using var scope = serviceProvider.CreateScope();
        
        _monitoringService = scope.ServiceProvider.GetRequiredService<FiscalPrinterMonitoringService>();
        _ = _monitoringService.StartAsync(CancellationToken.None);

        return StartCommandResult.Sticky;
    }

    private Notification CreateNotification()
    {
        var channelId = "fiscal_background_service";
        var channel = new NotificationChannel(channelId, "Fiscal Printer Service", NotificationImportance.Low);
        
        var notificationManager = GetSystemService(NotificationService) as NotificationManager;
        notificationManager?.CreateNotificationChannel(channel);

        return new NotificationCompat.Builder(this, channelId)
            .SetContentTitle("Fiscal Printer Service")
            .SetContentText("Monitoring fiscal printer status")
            .SetSmallIcon(Resource.Drawable.ic_notification)
            .SetOngoing(true)
            .Build();
    }
}
#endif
```

## Best Practices

### Background Service Design

1. **Graceful Shutdown**: Always handle cancellation tokens properly
2. **Error Resilience**: Implement exponential backoff for error conditions
3. **Resource Management**: Use service scopes for dependency injection
4. **Logging**: Comprehensive logging for monitoring and debugging
5. **Configuration**: Make intervals and behaviors configurable

### Performance Considerations

1. **Efficient Polling**: Use appropriate intervals to balance responsiveness and resource usage
2. **Batch Operations**: Group related operations to reduce overhead
3. **Memory Management**: Dispose of resources properly to prevent leaks
4. **Thread Safety**: Use proper synchronization for shared resources
5. **Priority Handling**: Process critical operations before routine tasks

### Monitoring and Observability

1. **Health Checks**: Implement health checks for background services
2. **Metrics**: Track service performance and error rates
3. **Alerts**: Set up alerts for service failures or degraded performance
4. **Dashboards**: Create monitoring dashboards for operational visibility
5. **Diagnostic Information**: Provide rich diagnostic information for troubleshooting

## Related Topics

- **[Event-Driven Architecture](Event-Driven-Architecture.md)** - Reactive patterns and event handling
- **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Real-time status tracking
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
- **[Best Practices](../Reference/Best-Practices.md)** - Production deployment guidelines
