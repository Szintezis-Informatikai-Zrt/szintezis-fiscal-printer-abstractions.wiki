# Event-Driven Architecture

The CronisNext Fiscal Printer Library embraces **event-driven architecture patterns** to enable **reactive applications**, **loose coupling**, and **real-time responsiveness** in modern fiscal printer integrations.

## Event-Driven Architecture Overview

Event-driven patterns provide a robust foundation for building reactive fiscal printer applications:

```mermaid
graph TD
    A[Fiscal Operations] → B[Domain Events]
    B → C[Event Aggregator]
    C → D[Event Handlers]
    D → E[Business Logic]
    D → F[UI Updates]
    D → G[External Integrations]
    
    H[Printer Status] → I[Status Events]
    I → C
    J[Transaction Events] → C
    K[Configuration Events] → C
    
    L[Event Store] → M[Event Sourcing]
    N[Command Handlers] → A
    O[Query Handlers] → P[Read Models]
```

### Core Event Patterns

| Pattern | Purpose | Implementation | Use Cases |
|---------|---------|----------------|-----------|
| **Domain Events** | Business state changes | Event classes with handlers | Transaction completion, status changes |
| **Integration Events** | Cross-boundary communication | Message bus/pub-sub | External system notifications |
| **Command Events** | Operation requests | Command pattern with events | User actions, scheduled operations |
| **Query Events** | Data retrieval notifications | Query result events | Real-time data updates |

## Event Aggregator Implementation

### Core Event Infrastructure

```csharp
public interface IEventAggregator
{
    Task PublishAsync<TEvent>(TEvent eventObject, CancellationToken cancellationToken = default)
        where TEvent : class;
    
    Task PublishAsync(object eventObject, CancellationToken cancellationToken = default);
    
    IDisposable Subscribe<TEvent>(IEventHandler<TEvent> handler)
        where TEvent : class;
    
    IDisposable Subscribe<TEvent>(Func<TEvent, CancellationToken, Task> handler)
        where TEvent : class;
    
    void Unsubscribe<TEvent>(IEventHandler<TEvent> handler)
        where TEvent : class;
}

public interface IEventHandler<in TEvent>
    where TEvent : class
{
    Task HandleAsync(TEvent eventObject, CancellationToken cancellationToken = default);
}

public class EventAggregator : IEventAggregator
{
    private readonly IServiceProvider _serviceProvider;
    private readonly ILogger<EventAggregator> _logger;
    private readonly ConcurrentDictionary<Type, List<object>> _handlers = new();
    private readonly SemaphoreSlim _publishLock = new(1, 1);

    public EventAggregator(
        IServiceProvider serviceProvider,
        ILogger<EventAggregator> logger)
    {
        _serviceProvider = serviceProvider;
        _logger = logger;
    }

    public async Task PublishAsync<TEvent>(TEvent eventObject, CancellationToken cancellationToken = default)
        where TEvent : class
    {
        if (eventObject == null) return;

        await _publishLock.WaitAsync(cancellationToken);
        try
        {
            var eventType = typeof(TEvent);
            _logger.LogDebug("Publishing event: {EventType}", eventType.Name);

            var tasks = new List<Task>();

            // Get registered handlers for this event type
            if (_handlers.TryGetValue(eventType, out var registeredHandlers))
            {
                foreach (var handler in registeredHandlers.ToList())
                {
                    tasks.Add(InvokeHandlerAsync(handler, eventObject, cancellationToken));
                }
            }

            // Get dependency injection handlers
            var diHandlers = _serviceProvider.GetServices<IEventHandler<TEvent>>();
            foreach (var handler in diHandlers)
            {
                tasks.Add(InvokeHandlerAsync(handler, eventObject, cancellationToken));
            }

            // Execute all handlers concurrently
            if (tasks.Any())
            {
                await Task.WhenAll(tasks);
                _logger.LogDebug("Event published successfully: {EventType}, Handlers: {HandlerCount}", 
                    eventType.Name, tasks.Count);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during event publishing: {EventType}", typeof(TEvent).Name);
        }
        finally
        {
            _publishLock.Release();
        }
    }

    public async Task PublishAsync(object eventObject, CancellationToken cancellationToken = default)
    {
        if (eventObject == null) return;

        var eventType = eventObject.GetType();
        var publishMethod = typeof(EventAggregator)
            .GetMethod(nameof(PublishAsync), new[] { eventType, typeof(CancellationToken) });

        if (publishMethod != null)
        {
            var task = (Task)publishMethod.Invoke(this, new[] { eventObject, cancellationToken })!;
            await task;
        }
    }

    public IDisposable Subscribe<TEvent>(IEventHandler<TEvent> handler)
        where TEvent : class
    {
        if (handler == null) throw new ArgumentNullException(nameof(handler));

        var eventType = typeof(TEvent);
        _handlers.AddOrUpdate(eventType, 
            new List<object> { handler },
            (key, existing) => 
            {
                var newList = new List<object>(existing) { handler };
                return newList;
            });

        _logger.LogDebug("Subscribed handler for event: {EventType}", eventType.Name);

        return new EventSubscription<TEvent>(this, handler);
    }

    public IDisposable Subscribe<TEvent>(Func<TEvent, CancellationToken, Task> handler)
        where TEvent : class
    {
        var handlerWrapper = new FuncEventHandler<TEvent>(handler);
        return Subscribe<TEvent>(handlerWrapper);
    }

    public void Unsubscribe<TEvent>(IEventHandler<TEvent> handler)
        where TEvent : class
    {
        if (handler == null) return;

        var eventType = typeof(TEvent);
        if (_handlers.TryGetValue(eventType, out var handlers))
        {
            handlers.Remove(handler);
            if (!handlers.Any())
            {
                _handlers.TryRemove(eventType, out _);
            }
        }

        _logger.LogDebug("Unsubscribed handler for event: {EventType}", eventType.Name);
    }

    private async Task InvokeHandlerAsync<TEvent>(object handler, TEvent eventObject, CancellationToken cancellationToken)
        where TEvent : class
    {
        try
        {
            switch (handler)
            {
                case IEventHandler<TEvent> typedHandler:
                    await typedHandler.HandleAsync(eventObject, cancellationToken);
                    break;
                case FuncEventHandler<TEvent> funcHandler:
                    await funcHandler.HandleAsync(eventObject, cancellationToken);
                    break;
                default:
                    _logger.LogWarning("Unknown handler type: {HandlerType}", handler.GetType().Name);
                    break;
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception in event handler: {HandlerType}", handler.GetType().Name);
        }
    }
}

internal class FuncEventHandler<TEvent> : IEventHandler<TEvent>
    where TEvent : class
{
    private readonly Func<TEvent, CancellationToken, Task> _handler;

    public FuncEventHandler(Func<TEvent, CancellationToken, Task> handler)
    {
        _handler = handler ?? throw new ArgumentNullException(nameof(handler));
    }

    public Task HandleAsync(TEvent eventObject, CancellationToken cancellationToken = default)
    {
        return _handler(eventObject, cancellationToken);
    }
}

internal class EventSubscription<TEvent> : IDisposable
    where TEvent : class
{
    private readonly EventAggregator _eventAggregator;
    private readonly IEventHandler<TEvent> _handler;
    private bool _disposed;

    public EventSubscription(EventAggregator eventAggregator, IEventHandler<TEvent> handler)
    {
        _eventAggregator = eventAggregator;
        _handler = handler;
    }

    public void Dispose()
    {
        if (!_disposed)
        {
            _eventAggregator.Unsubscribe(_handler);
            _disposed = true;
        }
    }
}
```

## Domain Events

### Fiscal Printer Domain Events

```csharp
// Base event class
public abstract class DomainEvent
{
    public Guid EventId { get; } = Guid.NewGuid();
    public DateTime OccurredAt { get; } = DateTime.UtcNow;
    public string EventType { get; } = "";

    protected DomainEvent()
    {
        EventType = GetType().Name;
    }
}

// Printer status events
public class PrinterStatusChangedEvent : DomainEvent
{
    public PrinterStatus? PreviousStatus { get; set; }
    public PrinterStatus CurrentStatus { get; set; } = new();
    public PrinterStatusType PreviousState { get; set; }
    public PrinterStatusType CurrentState { get; set; }
    public List<string> Changes { get; set; } = new();
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}

public class PrinterConnectionChangedEvent : DomainEvent
{
    public bool IsConnected { get; set; }
    public string? ConnectionInfo { get; set; }
    public Exception? Error { get; set; }
}

public class PrinterInitializationCompletedEvent : DomainEvent
{
    public bool Success { get; set; }
    public TimeSpan InitializationDuration { get; set; }
    public string? Error { get; set; }
}

// Transaction events
public class TransactionStartedEvent : DomainEvent
{
    public string TransactionId { get; set; } = "";
    public TransactionType TransactionType { get; set; }
    public string? UserId { get; set; }
}

public class TransactionCompletedEvent : DomainEvent
{
    public string TransactionId { get; set; } = "";
    public TransactionType TransactionType { get; set; }
    public string? ReceiptNumber { get; set; }
    public decimal TotalAmount { get; set; }
    public List<PaymentInfo> Payments { get; set; } = new();
    public bool Success { get; set; }
    public TimeSpan ProcessingDuration { get; set; }
}

public class TransactionFailedEvent : DomainEvent
{
    public string TransactionId { get; set; } = "";
    public TransactionType TransactionType { get; set; }
    public List<string> Errors { get; set; } = new();
    public Exception? Exception { get; set; }
}

// Fiscal day events
public class FiscalDayOpenedEvent : DomainEvent
{
    public DateTime DayDate { get; set; }
    public decimal OpeningAmount { get; set; }
    public string OpenedBy { get; set; } = "";
}

public class FiscalDayClosedEvent : DomainEvent
{
    public DateTime DayDate { get; set; }
    public decimal ClosingAmount { get; set; }
    public string ClosedBy { get; set; } = "";
    public int TransactionCount { get; set; }
    public TimeSpan DayDuration { get; set; }
}

public class AutoCloseDayRequiredEvent : DomainEvent
{
    public string Reason { get; set; } = "";
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}

// Configuration events
public class ConfigurationChangedEvent : DomainEvent
{
    public string ConfigurationType { get; set; } = "";
    public Dictionary<string, object> Changes { get; set; } = new();
    public string? ChangedBy { get; set; }
}

// Error events
public class CriticalErrorOccurredEvent : DomainEvent
{
    public string ErrorType { get; set; } = "";
    public string ErrorMessage { get; set; } = "";
    public Exception? Exception { get; set; }
    public bool RequiresImmediateAttention { get; set; }
}

public class RecoveryCompletedEvent : DomainEvent
{
    public IssueType IssueType { get; set; }
    public bool Success { get; set; }
    public DateTime CompletedAt { get; set; }
}

public class RecoveryFailedEvent : DomainEvent
{
    public IssueType IssueType { get; set; }
    public List<string> FinalErrors { get; set; } = new();
    public DateTime FailedAt { get; set; }
}
```

## Event Handlers

### Business Logic Event Handlers

```csharp
// Status monitoring handler
public class PrinterStatusEventHandler : IEventHandler<PrinterStatusChangedEvent>
{
    private readonly ILogger<PrinterStatusEventHandler> _logger;
    private readonly INotificationService _notificationService;
    private readonly IMetricsCollector _metrics;

    public PrinterStatusEventHandler(
        ILogger<PrinterStatusEventHandler> logger,
        INotificationService notificationService,
        IMetricsCollector metrics)
    {
        _logger = logger;
        _notificationService = notificationService;
        _metrics = metrics;
    }

    public async Task HandleAsync(PrinterStatusChangedEvent eventObject, CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Printer status changed: {Changes}", 
                string.Join(", ", eventObject.Changes));

            // Record metrics
            await _metrics.RecordStatusChangeAsync(eventObject.CurrentState, cancellationToken);

            // Handle critical status changes
            await HandleCriticalStatusChangesAsync(eventObject, cancellationToken);

            // Update external systems
            await NotifyExternalSystemsAsync(eventObject, cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception handling printer status change event");
        }
    }

    private async Task HandleCriticalStatusChangesAsync(
        PrinterStatusChangedEvent eventObject, 
        CancellationToken cancellationToken)
    {
        var status = eventObject.CurrentStatus;

        if (status.PrintingMechanismFailure)
        {
            await _notificationService.NotifyCriticalErrorAsync(
                "Printing mechanism failure - immediate service required", cancellationToken);
        }

        if (status.SalesOver24Hours)
        {
            await _notificationService.NotifyUrgentAsync(
                "Fiscal day must be closed immediately", cancellationToken);
        }

        if (status.PaperError)
        {
            await _notificationService.NotifyWarningAsync(
                "Paper error detected - check paper supply", cancellationToken);
        }
    }

    private async Task NotifyExternalSystemsAsync(
        PrinterStatusChangedEvent eventObject, 
        CancellationToken cancellationToken)
    {
        // Notify external monitoring systems
        var statusNotification = new ExternalStatusNotification
        {
            DeviceId = "fiscal_printer_001",
            Status = eventObject.CurrentState.ToString(),
            Timestamp = eventObject.Timestamp,
            Changes = eventObject.Changes
        };

        // Send to external monitoring service
        // await _externalMonitoringService.NotifyStatusChangeAsync(statusNotification, cancellationToken);
    }
}

// Transaction completion handler
public class TransactionCompletedEventHandler : IEventHandler<TransactionCompletedEvent>
{
    private readonly ILogger<TransactionCompletedEventHandler> _logger;
    private readonly ITransactionAuditService _auditService;
    private readonly ICustomerDisplayManager _displayManager;
    private readonly IInventoryService _inventoryService;

    public async Task HandleAsync(TransactionCompletedEvent eventObject, CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Transaction completed: {TransactionId}, Receipt: {ReceiptNumber}, Amount: {Amount}",
                eventObject.TransactionId, eventObject.ReceiptNumber, eventObject.TotalAmount);

            // Update audit trail
            await _auditService.RecordTransactionCompletionAsync(eventObject, cancellationToken);

            // Update customer display
            await _displayManager.ShowTransactionCompleteAsync(
                eventObject.ReceiptNumber, eventObject.TotalAmount, cancellationToken);

            // Update inventory (if applicable)
            if (eventObject.TransactionType == TransactionType.Receipt)
            {
                await _inventoryService.ProcessSalesTransactionAsync(eventObject, cancellationToken);
            }

            // Send to analytics
            await RecordTransactionAnalyticsAsync(eventObject, cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception handling transaction completed event: {TransactionId}", 
                eventObject.TransactionId);
        }
    }

    private async Task RecordTransactionAnalyticsAsync(
        TransactionCompletedEvent eventObject, 
        CancellationToken cancellationToken)
    {
        var analyticsEvent = new TransactionAnalytics
        {
            TransactionId = eventObject.TransactionId,
            Type = eventObject.TransactionType,
            Amount = eventObject.TotalAmount,
            PaymentMethods = eventObject.Payments.Select(p => p.PaymentMethod).ToList(),
            ProcessingTime = eventObject.ProcessingDuration,
            Timestamp = eventObject.OccurredAt
        };

        // Send to analytics service
        // await _analyticsService.RecordTransactionAsync(analyticsEvent, cancellationToken);
    }
}

// Fiscal day management handler
public class FiscalDayEventHandler : 
    IEventHandler<FiscalDayOpenedEvent>,
    IEventHandler<FiscalDayClosedEvent>,
    IEventHandler<AutoCloseDayRequiredEvent>
{
    private readonly ILogger<FiscalDayEventHandler> _logger;
    private readonly IDailyClosureService _closureService;
    private readonly IBackupService _backupService;

    public async Task HandleAsync(FiscalDayOpenedEvent eventObject, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Fiscal day opened: {Date} by {User} with {Amount}",
            eventObject.DayDate, eventObject.OpenedBy, eventObject.OpeningAmount);

        // Perform day opening tasks
        await InitializeDailyOperationsAsync(eventObject, cancellationToken);
    }

    public async Task HandleAsync(FiscalDayClosedEvent eventObject, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Fiscal day closed: {Date} by {User}, {Transactions} transactions",
            eventObject.DayDate, eventObject.ClosedBy, eventObject.TransactionCount);

        // Perform day closing tasks
        await FinalizeDailyOperationsAsync(eventObject, cancellationToken);
    }

    public async Task HandleAsync(AutoCloseDayRequiredEvent eventObject, CancellationToken cancellationToken = default)
    {
        _logger.LogWarning("Auto-close day required: {Reason}", eventObject.Reason);

        // Attempt automatic closure
        await AttemptAutomaticClosureAsync(eventObject, cancellationToken);
    }

    private async Task InitializeDailyOperationsAsync(
        FiscalDayOpenedEvent eventObject, 
        CancellationToken cancellationToken)
    {
        // Initialize daily counters, clear temporary data, etc.
        await Task.CompletedTask;
    }

    private async Task FinalizeDailyOperationsAsync(
        FiscalDayClosedEvent eventObject, 
        CancellationToken cancellationToken)
    {
        // Create daily backup
        await _backupService.CreateEndOfDayBackupAsync(eventObject.DayDate, cancellationToken);

        // Archive daily data
        // await _archiveService.ArchiveDailyDataAsync(eventObject.DayDate, cancellationToken);
    }

    private async Task AttemptAutomaticClosureAsync(
        AutoCloseDayRequiredEvent eventObject, 
        CancellationToken cancellationToken)
    {
        var closureRequest = new DailyClosureRequest
        {
            UserId = "SYSTEM_AUTO",
            Reason = eventObject.Reason,
            ForceClose = false
        };

        await _closureService.PerformDailyClosureAsync(closureRequest, cancellationToken);
    }
}
```

## Real-Time UI Updates

### Blazor Event Integration

```razor
@* EventDrivenStatusComponent.razor *@
@implements IDisposable
@inject IEventAggregator EventAggregator
@inject IJSRuntime JSRuntime

<div class="event-driven-status">
    <div class="card">
        <div class="card-header">
            <h5>Real-Time Status</h5>
            <span class="badge @GetStatusBadgeClass()">@CurrentStatus</span>
        </div>
        <div class="card-body">
            <div class="status-details">
                <div class="row">
                    <div class="col-md-6">
                        <h6>Printer Status</h6>
                        <div class="status-indicators">
                            <div class="status-item">
                                <span class="indicator @GetIndicatorClass("day_open")"></span>
                                Day Open: @(IsDayOpen ? "Yes" : "No")
                            </div>
                            <div class="status-item">
                                <span class="indicator @GetIndicatorClass("paper")"></span>
                                Paper: @(HasPaperError ? "Error" : "OK")
                            </div>
                            <div class="status-item">
                                <span class="indicator @GetIndicatorClass("cover")"></span>
                                Cover: @(IsCoverOpen ? "Open" : "Closed")
                            </div>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <h6>Recent Events</h6>
                        <div class="event-log">
                            @foreach (var eventItem in RecentEvents.Take(5))
                            {
                                <div class="event-item">
                                    <small class="text-muted">@eventItem.Timestamp.ToString("HH:mm:ss")</small><br>
                                    <span class="@GetEventClass(eventItem.Type)">@eventItem.Description</span>
                                </div>
                            }
                        </div>
                    </div>
                </div>
            </div>

            @if (LastTransaction != null)
            {
                <div class="last-transaction mt-3">
                    <h6>Last Transaction</h6>
                    <div class="transaction-summary">
                        <strong>Receipt:</strong> @LastTransaction.ReceiptNumber<br>
                        <strong>Amount:</strong> @LastTransaction.Amount.ToString("C")<br>
                        <strong>Time:</strong> @LastTransaction.CompletedAt.ToString("HH:mm:ss")
                    </div>
                </div>
            }
        </div>
    </div>
</div>

@code {
    private string CurrentStatus { get; set; } = "Unknown";
    private bool IsDayOpen { get; set; }
    private bool HasPaperError { get; set; }
    private bool IsCoverOpen { get; set; }
    private List<EventLogItem> RecentEvents { get; set; } = new();
    private LastTransactionInfo? LastTransaction { get; set; }

    private IDisposable? _statusSubscription;
    private IDisposable? _transactionSubscription;

    protected override void OnInitialized()
    {
        // Subscribe to status change events
        _statusSubscription = EventAggregator.Subscribe<PrinterStatusChangedEvent>(async (eventObj, ct) =>
        {
            await InvokeAsync(() => HandleStatusChangeAsync(eventObj));
        });

        // Subscribe to transaction completion events
        _transactionSubscription = EventAggregator.Subscribe<TransactionCompletedEvent>(async (eventObj, ct) =>
        {
            await InvokeAsync(() => HandleTransactionCompletedAsync(eventObj));
        });
    }

    private async Task HandleStatusChangeAsync(PrinterStatusChangedEvent statusEvent)
    {
        CurrentStatus = statusEvent.CurrentState.ToString();
        IsDayOpen = statusEvent.CurrentStatus.DayOpened;
        HasPaperError = statusEvent.CurrentStatus.PaperError;
        IsCoverOpen = statusEvent.CurrentStatus.PrinterCover;

        // Add to event log
        foreach (var change in statusEvent.Changes)
        {
            RecentEvents.Insert(0, new EventLogItem
            {
                Type = EventType.StatusChange,
                Description = change,
                Timestamp = statusEvent.Timestamp
            });
        }

        // Keep only recent events
        if (RecentEvents.Count > 20)
        {
            RecentEvents = RecentEvents.Take(20).ToList();
        }

        // Play notification sound for critical events
        if (statusEvent.CurrentState == PrinterStatusType.Error)
        {
            await JSRuntime.InvokeVoidAsync("playNotificationSound", "error");
        }

        StateHasChanged();
    }

    private async Task HandleTransactionCompletedAsync(TransactionCompletedEvent transactionEvent)
    {
        LastTransaction = new LastTransactionInfo
        {
            ReceiptNumber = transactionEvent.ReceiptNumber ?? "Unknown",
            Amount = transactionEvent.TotalAmount,
            CompletedAt = transactionEvent.OccurredAt
        };

        // Add to event log
        RecentEvents.Insert(0, new EventLogItem
        {
            Type = EventType.Transaction,
            Description = $"Transaction completed: {transactionEvent.ReceiptNumber}",
            Timestamp = transactionEvent.OccurredAt
        });

        // Play success sound
        await JSRuntime.InvokeVoidAsync("playNotificationSound", "success");

        StateHasChanged();
    }

    private string GetStatusBadgeClass()
    {
        return CurrentStatus switch
        {
            "Usable" => "badge-success",
            "Warning" => "badge-warning",
            "Error" => "badge-danger",
            _ => "badge-secondary"
        };
    }

    private string GetIndicatorClass(string indicator)
    {
        return indicator switch
        {
            "day_open" => IsDayOpen ? "indicator-success" : "indicator-secondary",
            "paper" => HasPaperError ? "indicator-danger" : "indicator-success",
            "cover" => IsCoverOpen ? "indicator-warning" : "indicator-success",
            _ => "indicator-secondary"
        };
    }

    private string GetEventClass(EventType eventType)
    {
        return eventType switch
        {
            EventType.StatusChange => "text-info",
            EventType.Transaction => "text-success",
            EventType.Error => "text-danger",
            _ => "text-muted"
        };
    }

    public void Dispose()
    {
        _statusSubscription?.Dispose();
        _transactionSubscription?.Dispose();
    }

    private class EventLogItem
    {
        public EventType Type { get; set; }
        public string Description { get; set; } = "";
        public DateTime Timestamp { get; set; }
    }

    private class LastTransactionInfo
    {
        public string ReceiptNumber { get; set; } = "";
        public decimal Amount { get; set; }
        public DateTime CompletedAt { get; set; }
    }

    private enum EventType
    {
        StatusChange,
        Transaction,
        Error
    }
}

<script>
    window.playNotificationSound = (type) => {
        // Play appropriate notification sound
        const audio = new Audio(`/sounds/${type}.mp3`);
        audio.play().catch(e => console.log('Could not play sound:', e));
    };
</script>

<style>
.indicator {
    display: inline-block;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    margin-right: 8px;
}

.indicator-success { background-color: #28a745; }
.indicator-warning { background-color: #ffc107; }
.indicator-danger { background-color: #dc3545; }
.indicator-secondary { background-color: #6c757d; }

.status-item {
    display: flex;
    align-items: center;
    margin: 4px 0;
}

.event-log {
    max-height: 150px;
    overflow-y: auto;
}

.event-item {
    padding: 4px 0;
    border-bottom: 1px solid #eee;
}

.transaction-summary {
    background: #f8f9fa;
    padding: 8px;
    border-radius: 4px;
    font-size: 0.9em;
}
</style>
```

## Service Registration

### Event System Configuration

```csharp
// Program.cs - Event system setup
public static class EventDrivenExtensions
{
    public static IServiceCollection AddEventDrivenArchitecture(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // Core event infrastructure
        services.AddSingleton<IEventAggregator, EventAggregator>();

        // Event handlers
        services.AddScoped<IEventHandler<PrinterStatusChangedEvent>, PrinterStatusEventHandler>();
        services.AddScoped<IEventHandler<TransactionCompletedEvent>, TransactionCompletedEventHandler>();
        services.AddScoped<IEventHandler<FiscalDayOpenedEvent>, FiscalDayEventHandler>();
        services.AddScoped<IEventHandler<FiscalDayClosedEvent>, FiscalDayEventHandler>();
        services.AddScoped<IEventHandler<AutoCloseDayRequiredEvent>, FiscalDayEventHandler>();

        // Supporting services
        services.AddScoped<INotificationService, NotificationService>();
        services.AddScoped<IMetricsCollector, MetricsCollector>();
        services.AddScoped<ITransactionAuditService, TransactionAuditService>();

        // Event sourcing (optional)
        if (configuration.GetValue<bool>("EventSourcing:Enabled"))
        {
            services.AddScoped<IEventStore, EventStore>();
            services.AddScoped<IEventSourcedRepository, EventSourcedRepository>();
        }

        return services;
    }
}
```

## Best Practices

### Event Design

1. **Immutable Events**: Events should be immutable once created
2. **Meaningful Names**: Use descriptive event names that indicate what happened
3. **Complete Information**: Include all relevant data in events
4. **Backward Compatibility**: Design events to support versioning
5. **Single Responsibility**: Each event should represent one specific occurrence

### Handler Implementation

1. **Idempotency**: Handlers should be idempotent when possible
2. **Error Handling**: Handle exceptions gracefully within handlers
3. **Performance**: Keep handlers lightweight and fast
4. **Async Operations**: Use async/await for I/O operations
5. **Logging**: Log handler execution for debugging and monitoring

### Architecture Patterns

1. **Loose Coupling**: Use events to decouple components
2. **Event Sourcing**: Consider event sourcing for audit requirements
3. **CQRS**: Separate command and query responsibilities
4. **Saga Pattern**: Use sagas for complex business processes
5. **Event Streaming**: Consider event streaming for high-volume scenarios

## Related Topics

- **[Background Services](Background-Services.md)** - Automated event processing
- **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Real-time status events
- **[Blazor Integration](Blazor-Integration.md)** - UI event integration patterns
- **[Error Handling](../Reference/Error-Handling.md)** - Event-driven error management
