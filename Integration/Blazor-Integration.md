# Blazor Integration

The CronisNext Fiscal Printer Library provides seamless integration with **Blazor Server and Blazor WebAssembly applications**, offering reactive UI components, real-time status updates, and comprehensive error handling for modern web-based point-of-sale systems.

## Blazor Integration Architecture

Blazor integration follows a reactive pattern with real-time updates and component-based architecture:

```mermaid
graph TD
    A[Blazor Application] → B[Fiscal Services]
    B → C[Printer Context]
    C → D[Hardware Communication]
    
    E[UI Components] → F[Event Subscriptions]
    F → G[Real-time Updates]
    G → H[State Management]
    
    I[Background Services] → C
    J[SignalR Integration] → E
```

### Integration Layers

| Layer | Purpose | Components |
|-------|---------|------------|
| **UI Components** | User interface elements | Razor components, forms |
| **Service Layer** | Business logic | Fiscal services, validators |
| **Event System** | Real-time updates | Event aggregator, SignalR |
| **Background Services** | Automatic operations | Status monitoring, sync |

## Service Registration and Configuration

### Dependency Injection Setup

```csharp
// Program.cs for Blazor Server
using CronisNext.FiscalPrinter.Abstractions;
using Szintezis.FisCat.Aee.Extensions;

var builder = WebApplication.CreateBuilder(args);

// Add Blazor services
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();

// Configure Fiscal Printer services
builder.Services.AddFisCatPrinter(
    fisCatUri: new Uri(builder.Configuration.GetConnectionString("FiscalPrinter") ?? "http://localhost:8080"),
    eventPublisherConfiguration: sp => obj => 
    {
        // Event handling for real-time updates
        var eventAggregator = sp.GetService<IEventAggregator>();
        eventAggregator?.PublishAsync(obj);
    }
);

// Add application services
builder.Services.AddScoped<FiscalTransactionService>();
builder.Services.AddScoped<CashOperationsService>();
builder.Services.AddScoped<ReportingService>();

// Add SignalR for real-time updates
builder.Services.AddSignalR();

var app = builder.Build();

// Configure pipeline
app.UseRouting();
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.MapHub<FiscalPrinterHub>("/fiscalprinter-hub");

app.Run();
```

### Configuration for Blazor WebAssembly

```csharp
// Program.cs for Blazor WebAssembly
using Microsoft.AspNetCore.Components.Web;
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;

var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add<App>("#app");
builder.RootComponents.Add<HeadOutlet>("head::after");

// Configure HTTP client for fiscal printer communication
builder.Services.AddScoped(sp => new HttpClient 
{ 
    BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) 
});

// Add fiscal printer services (WebAssembly specific configuration)
builder.Services.AddFisCatPrinterClient(
    serverBaseUrl: builder.HostEnvironment.BaseAddress
);

// Add application services
builder.Services.AddScoped<FiscalTransactionService>();
builder.Services.AddScoped<NotificationService>();

await builder.Build().RunAsync();
```

## Core Blazor Components

### Fiscal Printer Status Component

```razor
@* FiscalPrinterStatus.razor *@
@implements IDisposable
@inject IPrinterContext PrinterContext
@inject IEventAggregator EventAggregator
@inject ILogger<FiscalPrinterStatus> Logger

<div class="fiscal-printer-status">
    <div class="status-card @GetStatusCardClass()">
        <div class="status-header">
            <i class="@GetStatusIcon()"></i>
            <span class="status-text">@GetStatusText()</span>
            @if (!PrinterContext.Initialized)
            {
                <div class="spinner-border spinner-border-sm ms-2" role="status"></div>
            }
        </div>
        
        @if (ShowDetails)
        {
            <div class="status-details">
                <div class="row">
                    <div class="col-md-6">
                        <small class="text-muted">Status:</small><br>
                        <span class="badge @GetStatusBadgeClass()">@PrinterContext.State</span>
                    </div>
                    <div class="col-md-6">
                        <small class="text-muted">Day Status:</small><br>
                        <span class="badge @GetDayStatusBadgeClass()">
                            @(PrinterContext.Status?.DayOpened == true ? "Open" : "Closed")
                        </span>
                    </div>
                </div>
                
                @if (ActiveErrors.Any())
                {
                    <div class="mt-2">
                        <small class="text-muted">Active Errors:</small>
                        <ul class="list-unstyled mb-0">
                            @foreach (var error in ActiveErrors)
                            {
                                <li><small class="text-danger">• @error</small></li>
                            }
                        </ul>
                    </div>
                }
                
                @if (ActiveWarnings.Any())
                {
                    <div class="mt-2">
                        <small class="text-muted">Warnings:</small>
                        <ul class="list-unstyled mb-0">
                            @foreach (var warning in ActiveWarnings)
                            {
                                <li><small class="text-warning">• @warning</small></li>
                            }
                        </ul>
                    </div>
                }
            </div>
        }
        
        <div class="status-actions">
            <button class="btn btn-sm btn-outline-secondary" @onclick="ToggleDetails">
                @(ShowDetails ? "Hide Details" : "Show Details")
            </button>
            <button class="btn btn-sm btn-outline-primary" @onclick="RefreshStatus">
                <i class="fas fa-refresh"></i> Refresh
            </button>
        </div>
    </div>
</div>

@code {
    [Parameter] public bool ShowDetails { get; set; }
    [Parameter] public EventCallback<PrinterStatusType> OnStatusChanged { get; set; }

    private List<string> ActiveErrors { get; set; } = new();
    private List<string> ActiveWarnings { get; set; } = new();
    private IDisposable? _statusSubscription;

    protected override void OnInitialized()
    {
        _statusSubscription = EventAggregator
            .GetEvent<PrinterStateChangedEvent>()
            .Subscribe(async e => await HandleStatusChangeAsync(e));
        
        UpdateStatus();
    }

    private async Task HandleStatusChangeAsync(PrinterStateChangedEvent statusEvent)
    {
        UpdateStatus();
        await InvokeAsync(StateHasChanged);
        
        if (OnStatusChanged.HasDelegate)
        {
            await OnStatusChanged.InvokeAsync(statusEvent.CurrentState);
        }
    }

    private void UpdateStatus()
    {
        var evaluator = new PrinterStatusEvaluator();
        ActiveErrors = evaluator.GetActiveErrors(PrinterContext.Status);
        ActiveWarnings = evaluator.GetActiveWarnings(PrinterContext.Status);
    }

    private string GetStatusCardClass()
    {
        return PrinterContext.State switch
        {
            PrinterStatusType.Usable => "status-card-success",
            PrinterStatusType.Warning => "status-card-warning",
            PrinterStatusType.Error => "status-card-error",
            _ => "status-card-unknown"
        };
    }

    private string GetStatusIcon()
    {
        return PrinterContext.State switch
        {
            PrinterStatusType.Usable => "fas fa-check-circle text-success",
            PrinterStatusType.Warning => "fas fa-exclamation-triangle text-warning",
            PrinterStatusType.Error => "fas fa-times-circle text-danger",
            _ => "fas fa-question-circle text-muted"
        };
    }

    private string GetStatusText()
    {
        if (!PrinterContext.Initialized)
            return "Initializing...";
            
        return PrinterContext.State switch
        {
            PrinterStatusType.Usable => "Printer Ready",
            PrinterStatusType.Warning => "Printer Warning",
            PrinterStatusType.Error => "Printer Error",
            _ => "Unknown Status"
        };
    }

    private string GetStatusBadgeClass()
    {
        return PrinterContext.State switch
        {
            PrinterStatusType.Usable => "badge-success",
            PrinterStatusType.Warning => "badge-warning",
            PrinterStatusType.Error => "badge-danger",
            _ => "badge-secondary"
        };
    }

    private string GetDayStatusBadgeClass()
    {
        return PrinterContext.Status?.DayOpened == true ? "badge-info" : "badge-secondary";
    }

    private void ToggleDetails()
    {
        ShowDetails = !ShowDetails;
    }

    private async Task RefreshStatus()
    {
        try
        {
            var result = await _fiscalPrinter.RefreshStatusAsync(CancellationToken.None);
            if (result.IsFailed)
            {
                Logger.LogWarning("Status refresh failed: {Errors}", string.Join(", ", result.Errors));
            }
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "Exception during status refresh");
        }
    }

    public void Dispose()
    {
        _statusSubscription?.Dispose();
    }
}
```

### Sales Transaction Component

```razor
@* SalesTransaction.razor *@
@inject FiscalTransactionService TransactionService
@inject NotificationService NotificationService
@inject ILogger<SalesTransaction> Logger

<div class="sales-transaction">
    <div class="card">
        <div class="card-header">
            <h5 class="mb-0">Sales Transaction</h5>
        </div>
        <div class="card-body">
            <EditForm Model="TransactionModel" OnValidSubmit="ProcessTransactionAsync">
                <DataAnnotationsValidator />
                
                <!-- Customer Information (optional for receipts) -->
                @if (TransactionModel.TransactionType == TransactionType.Invoice)
                {
                    <div class="customer-section mb-3">
                        <h6>Customer Information</h6>
                        <div class="row">
                            <div class="col-md-6">
                                <label>Tax Registration Number *</label>
                                <InputText @bind-Value="TransactionModel.Customer.TaxNumber" class="form-control" />
                                <ValidationMessage For="@(() => TransactionModel.Customer.TaxNumber)" />
                            </div>
                            <div class="col-md-6">
                                <label>Company Name *</label>
                                <InputText @bind-Value="TransactionModel.Customer.CompanyName" class="form-control" />
                                <ValidationMessage For="@(() => TransactionModel.Customer.CompanyName)" />
                            </div>
                        </div>
                        <!-- Additional customer fields... -->
                    </div>
                }

                <!-- Transaction Items -->
                <div class="items-section mb-3">
                    <div class="d-flex justify-content-between align-items-center mb-2">
                        <h6>Transaction Items</h6>
                        <button type="button" class="btn btn-sm btn-primary" @onclick="AddItem">
                            <i class="fas fa-plus"></i> Add Item
                        </button>
                    </div>
                    
                    @if (TransactionModel.Items.Any())
                    {
                        <div class="table-responsive">
                            <table class="table table-sm">
                                <thead>
                                    <tr>
                                        <th>Product</th>
                                        <th>Qty</th>
                                        <th>Price</th>
                                        <th>VAT</th>
                                        <th>Total</th>
                                        <th></th>
                                    </tr>
                                </thead>
                                <tbody>
                                    @foreach (var item in TransactionModel.Items.Select((item, index) => new { item, index }))
                                    {
                                        <tr>
                                            <td>
                                                <InputText @bind-Value="item.item.ProductName" class="form-control form-control-sm" />
                                            </td>
                                            <td>
                                                <InputNumber @bind-Value="item.item.Quantity" class="form-control form-control-sm" style="width: 80px;" />
                                            </td>
                                            <td>
                                                <InputNumber @bind-Value="item.item.UnitPrice" class="form-control form-control-sm" style="width: 100px;" />
                                            </td>
                                            <td>
                                                <InputSelect @bind-Value="item.item.VatCode" class="form-control form-control-sm" style="width: 60px;">
                                                    <option value="A">A (27%)</option>
                                                    <option value="B">B (18%)</option>
                                                    <option value="C">C (5%)</option>
                                                    <option value="D">D (0%)</option>
                                                </InputSelect>
                                            </td>
                                            <td>
                                                <span class="fw-bold">@((item.item.Quantity * item.item.UnitPrice).ToString("N2"))</span>
                                            </td>
                                            <td>
                                                <button type="button" class="btn btn-sm btn-outline-danger" 
                                                        @onclick="() => RemoveItem(item.index)">
                                                    <i class="fas fa-trash"></i>
                                                </button>
                                            </td>
                                        </tr>
                                    }
                                </tbody>
                            </table>
                        </div>
                    }
                    else
                    {
                        <div class="text-center text-muted py-3">
                            No items added yet. Click "Add Item" to start.
                        </div>
                    }
                </div>

                <!-- Payment Information -->
                <div class="payment-section mb-3">
                    <h6>Payment</h6>
                    <div class="row">
                        <div class="col-md-4">
                            <label>Payment Method</label>
                            <InputSelect @bind-Value="TransactionModel.PaymentMethod" class="form-control">
                                <option value="@PaidMode.LocalCash">Cash</option>
                                <option value="@PaidMode.CreditCard">Credit Card</option>
                                <option value="@PaidMode.ForeignCash">Euro</option>
                                <option value="@PaidMode.CustomPayment02">Bank Transfer</option>
                            </InputSelect>
                        </div>
                        <div class="col-md-4">
                            <label>Total Amount</label>
                            <div class="form-control bg-light">
                                @TransactionModel.Items.Sum(i => i.Quantity * i.UnitPrice).ToString("N2")
                            </div>
                        </div>
                        <div class="col-md-4">
                            <label>Transaction Type</label>
                            <InputSelect @bind-Value="TransactionModel.TransactionType" class="form-control">
                                <option value="@TransactionType.Receipt">Receipt</option>
                                <option value="@TransactionType.Invoice">Invoice</option>
                            </InputSelect>
                        </div>
                    </div>
                </div>

                <!-- Action Buttons -->
                <div class="d-flex justify-content-between">
                    <button type="button" class="btn btn-secondary" @onclick="ClearTransaction">
                        <i class="fas fa-trash"></i> Clear
                    </button>
                    <button type="submit" class="btn btn-success" disabled="@IsProcessing">
                        @if (IsProcessing)
                        {
                            <i class="fas fa-spinner fa-spin"></i> Processing...
                        }
                        else
                        {
                            <i class="fas fa-print"></i> Print @TransactionModel.TransactionType
                        }
                    </button>
                </div>
            </EditForm>
        </div>
    </div>
</div>

@code {
    private SalesTransactionModel TransactionModel { get; set; } = new();
    private bool IsProcessing { get; set; }

    private async Task ProcessTransactionAsync()
    {
        if (!TransactionModel.Items.Any())
        {
            await NotificationService.ShowErrorAsync("Please add at least one item");
            return;
        }

        IsProcessing = true;
        try
        {
            Result<PrintResponse> result = TransactionModel.TransactionType switch
            {
                TransactionType.Receipt => await ProcessReceiptAsync(),
                TransactionType.Invoice => await ProcessInvoiceAsync(),
                _ => Result.Fail("Invalid transaction type")
            };

            if (result.IsSuccess)
            {
                await NotificationService.ShowSuccessAsync(
                    $"{TransactionModel.TransactionType} printed successfully: {result.Value.ReceiptNo}");
                ClearTransaction();
            }
            else
            {
                await NotificationService.ShowErrorAsync(
                    $"Failed to print {TransactionModel.TransactionType}: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "Exception during transaction processing");
            await NotificationService.ShowErrorAsync("An unexpected error occurred");
        }
        finally
        {
            IsProcessing = false;
        }
    }

    private async Task<Result<PrintResponse>> ProcessReceiptAsync()
    {
        var receipt = new Receipt
        {
            Barcode = GenerateBarcode(),
            TotalAmount = TransactionModel.Items.Sum(i => i.Quantity * i.UnitPrice),
            Items = TransactionModel.Items.Select(item => new Receipt.Item
            {
                ShortName = item.ProductName,
                SalesUnitTypeCode = "PCS",
                Precision = 0,
                Quantity = item.Quantity,
                GrossPrice = item.UnitPrice,
                GrossValue = item.Quantity * item.UnitPrice,
                VatCode = item.VatCode
            }).ToList(),
            Payments = 
            [
                new Receipt.Payment 
                { 
                    Amount = TransactionModel.Items.Sum(i => i.Quantity * i.UnitPrice), 
                    PaidMode = TransactionModel.PaymentMethod 
                }
            ]
        };

        return await TransactionService.ProcessReceiptAsync(receipt, CancellationToken.None);
    }

    private async Task<Result<PrintResponse>> ProcessInvoiceAsync()
    {
        var invoice = new Invoice
        {
            Barcode = GenerateBarcode(),
            TotalAmount = TransactionModel.Items.Sum(i => i.Quantity * i.UnitPrice),
            Customer = new Invoice.InvoiceCustomer
            {
                TaxRefNum = TransactionModel.Customer.TaxNumber,
                CustomerName = TransactionModel.Customer.CompanyName,
                PostCode = TransactionModel.Customer.PostalCode,
                City = TransactionModel.Customer.City,
                Address = TransactionModel.Customer.StreetAddress,
                StreetType = "street",
                HouseNumber = TransactionModel.Customer.HouseNumber
            },
            Items = TransactionModel.Items.Select(item => new Invoice.Item
            {
                ShortName = item.ProductName,
                ProductCode = item.ProductCode ?? "GENERIC",
                SalesUnitTypeCode = "PCS",
                Precision = 0,
                Quantity = item.Quantity,
                GrossPrice = item.UnitPrice,
                GrossValue = item.Quantity * item.UnitPrice,
                VatCode = item.VatCode
            }).ToList(),
            Payments = 
            [
                new Invoice.Payment 
                { 
                    Amount = TransactionModel.Items.Sum(i => i.Quantity * i.UnitPrice), 
                    PaidMode = TransactionModel.PaymentMethod 
                }
            ]
        };

        return await TransactionService.ProcessInvoiceAsync(invoice, CancellationToken.None);
    }

    private void AddItem()
    {
        TransactionModel.Items.Add(new TransactionItemModel());
    }

    private void RemoveItem(int index)
    {
        TransactionModel.Items.RemoveAt(index);
    }

    private void ClearTransaction()
    {
        TransactionModel = new SalesTransactionModel();
    }

    private string GenerateBarcode()
    {
        return $"TXN{DateTime.Now:yyyyMMddHHmmss}{Random.Shared.Next(100, 999)}";
    }
}
```

## Real-Time Updates with SignalR

### SignalR Hub for Fiscal Printer Events

```csharp
// FiscalPrinterHub.cs
using Microsoft.AspNetCore.SignalR;

public class FiscalPrinterHub : Hub
{
    private readonly ILogger<FiscalPrinterHub> _logger;

    public FiscalPrinterHub(ILogger<FiscalPrinterHub> logger)
    {
        _logger = logger;
    }

    public async Task JoinGroup(string groupName)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, groupName);
        _logger.LogInformation("Connection {ConnectionId} joined group {GroupName}", 
            Context.ConnectionId, groupName);
    }

    public async Task LeaveGroup(string groupName)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, groupName);
        _logger.LogInformation("Connection {ConnectionId} left group {GroupName}", 
            Context.ConnectionId, groupName);
    }

    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        _logger.LogInformation("Connection {ConnectionId} disconnected", Context.ConnectionId);
        await base.OnDisconnectedAsync(exception);
    }
}

// FiscalPrinterSignalRService.cs
public class FiscalPrinterSignalRService
{
    private readonly IHubContext<FiscalPrinterHub> _hubContext;
    private readonly IEventAggregator _eventAggregator;
    private readonly ILogger<FiscalPrinterSignalRService> _logger;
    private IDisposable? _statusSubscription;

    public FiscalPrinterSignalRService(
        IHubContext<FiscalPrinterHub> hubContext,
        IEventAggregator eventAggregator,
        ILogger<FiscalPrinterSignalRService> logger)
    {
        _hubContext = hubContext;
        _eventAggregator = eventAggregator;
        _logger = logger;
    }

    public void StartListening()
    {
        _statusSubscription = _eventAggregator
            .GetEvent<PrinterStateChangedEvent>()
            .Subscribe(async e => await BroadcastStatusChangeAsync(e));
    }

    private async Task BroadcastStatusChangeAsync(PrinterStateChangedEvent statusEvent)
    {
        try
        {
            await _hubContext.Clients.All.SendAsync("PrinterStatusChanged", new
            {
                Status = statusEvent.CurrentState,
                PreviousStatus = statusEvent.PreviousState,
                Timestamp = statusEvent.Timestamp,
                Errors = GetActiveErrors(statusEvent.Status),
                Warnings = GetActiveWarnings(statusEvent.Status)
            });

            _logger.LogDebug("Broadcasted printer status change: {Status}", statusEvent.CurrentState);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to broadcast printer status change");
        }
    }

    public void StopListening()
    {
        _statusSubscription?.Dispose();
    }
}
```

### Blazor Component with SignalR Integration

```razor
@* RealTimeFiscalDashboard.razor *@
@implements IAsyncDisposable
@inject IJSRuntime JSRuntime
@inject ILogger<RealTimeFiscalDashboard> Logger
@using Microsoft.AspNetCore.SignalR.Client

<div class="fiscal-dashboard">
    <div class="row">
        <div class="col-md-4">
            <div class="card">
                <div class="card-header">Real-Time Status</div>
                <div class="card-body">
                    <div class="status-indicator @GetStatusClass()">
                        <i class="@GetStatusIcon()"></i>
                        <span>@CurrentStatus</span>
                    </div>
                    
                    @if (StatusHistory.Any())
                    {
                        <div class="status-history mt-3">
                            <h6>Recent Changes</h6>
                            <div class="timeline">
                                @foreach (var change in StatusHistory.Take(5))
                                {
                                    <div class="timeline-item">
                                        <small class="text-muted">@change.Timestamp.ToString("HH:mm:ss")</small><br>
                                        <span class="@GetStatusTextClass(change.Status)">@change.Status</span>
                                    </div>
                                }
                            </div>
                        </div>
                    }
                </div>
            </div>
        </div>
        
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">Connection Status</div>
                <div class="card-body">
                    <div class="connection-status">
                        <span class="badge @GetConnectionBadgeClass()">@ConnectionStatus</span>
                        <button class="btn btn-sm btn-outline-primary ms-2" @onclick="ToggleConnection">
                            @(HubConnection?.State == HubConnectionState.Connected ? "Disconnect" : "Connect")
                        </button>
                    </div>
                    
                    @if (ErrorMessages.Any())
                    {
                        <div class="error-log mt-3">
                            <h6>Error Log</h6>
                            @foreach (var error in ErrorMessages.Take(3))
                            {
                                <div class="alert alert-danger alert-sm">
                                    <small>@error.Timestamp.ToString("HH:mm:ss"): @error.Message</small>
                                </div>
                            }
                        </div>
                    }
                </div>
            </div>
        </div>
    </div>
</div>

@code {
    private HubConnection? HubConnection { get; set; }
    private string CurrentStatus { get; set; } = "Unknown";
    private string ConnectionStatus { get; set; } = "Disconnected";
    private List<StatusChange> StatusHistory { get; set; } = new();
    private List<ErrorMessage> ErrorMessages { get; set; } = new();

    protected override async Task OnInitializedAsync()
    {
        HubConnection = new HubConnectionBuilder()
            .WithUrl("/fiscalprinter-hub")
            .WithAutomaticReconnect()
            .Build();

        HubConnection.On<object>("PrinterStatusChanged", (statusData) =>
        {
            InvokeAsync(() => HandleStatusUpdate(statusData));
        });

        HubConnection.Reconnecting += (error) =>
        {
            InvokeAsync(() =>
            {
                ConnectionStatus = "Reconnecting";
                StateHasChanged();
            });
            return Task.CompletedTask;
        };

        HubConnection.Reconnected += (connectionId) =>
        {
            InvokeAsync(() =>
            {
                ConnectionStatus = "Connected";
                StateHasChanged();
            });
            return Task.CompletedTask;
        };

        HubConnection.Closed += (error) =>
        {
            InvokeAsync(() =>
            {
                ConnectionStatus = "Disconnected";
                if (error != null)
                {
                    ErrorMessages.Insert(0, new ErrorMessage 
                    { 
                        Timestamp = DateTime.Now, 
                        Message = $"Connection lost: {error.Message}" 
                    });
                }
                StateHasChanged();
            });
            return Task.CompletedTask;
        };

        await StartConnectionAsync();
    }

    private async Task StartConnectionAsync()
    {
        try
        {
            await HubConnection!.StartAsync();
            ConnectionStatus = "Connected";
            await HubConnection.SendAsync("JoinGroup", "FiscalPrinter");
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "Failed to start SignalR connection");
            ConnectionStatus = "Failed";
            ErrorMessages.Insert(0, new ErrorMessage 
            { 
                Timestamp = DateTime.Now, 
                Message = $"Connection failed: {ex.Message}" 
            });
        }
        StateHasChanged();
    }

    private async Task HandleStatusUpdate(object statusData)
    {
        try
        {
            // Parse status data from SignalR
            var json = JsonSerializer.Serialize(statusData);
            var statusUpdate = JsonSerializer.Deserialize<PrinterStatusUpdate>(json);
            
            if (statusUpdate != null)
            {
                CurrentStatus = statusUpdate.Status.ToString();
                
                StatusHistory.Insert(0, new StatusChange 
                { 
                    Status = statusUpdate.Status, 
                    Timestamp = statusUpdate.Timestamp 
                });
                
                // Keep only last 10 items
                if (StatusHistory.Count > 10)
                {
                    StatusHistory = StatusHistory.Take(10).ToList();
                }
                
                StateHasChanged();
            }
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "Failed to handle status update");
        }
    }

    private async Task ToggleConnection()
    {
        if (HubConnection?.State == HubConnectionState.Connected)
        {
            await HubConnection.StopAsync();
        }
        else
        {
            await StartConnectionAsync();
        }
    }

    private string GetStatusClass()
    {
        return CurrentStatus switch
        {
            "Usable" => "status-success",
            "Warning" => "status-warning",
            "Error" => "status-error",
            _ => "status-unknown"
        };
    }

    private string GetStatusIcon()
    {
        return CurrentStatus switch
        {
            "Usable" => "fas fa-check-circle",
            "Warning" => "fas fa-exclamation-triangle",
            "Error" => "fas fa-times-circle",
            _ => "fas fa-question-circle"
        };
    }

    private string GetConnectionBadgeClass()
    {
        return ConnectionStatus switch
        {
            "Connected" => "badge-success",
            "Reconnecting" => "badge-warning",
            "Disconnected" => "badge-secondary",
            "Failed" => "badge-danger",
            _ => "badge-secondary"
        };
    }

    public async ValueTask DisposeAsync()
    {
        if (HubConnection is not null)
        {
            await HubConnection.DisposeAsync();
        }
    }

    private class StatusChange
    {
        public PrinterStatusType Status { get; set; }
        public DateTime Timestamp { get; set; }
    }

    private class ErrorMessage
    {
        public DateTime Timestamp { get; set; }
        public string Message { get; set; } = "";
    }

    private class PrinterStatusUpdate
    {
        public PrinterStatusType Status { get; set; }
        public PrinterStatusType PreviousStatus { get; set; }
        public DateTime Timestamp { get; set; }
        public List<string> Errors { get; set; } = new();
        public List<string> Warnings { get; set; } = new();
    }
}
```

## Application Models

### Transaction Models for Blazor UI

```csharp
// SalesTransactionModel.cs
public class SalesTransactionModel
{
    public TransactionType TransactionType { get; set; } = TransactionType.Receipt;
    public CustomerModel Customer { get; set; } = new();
    public List<TransactionItemModel> Items { get; set; } = new();
    public PaidMode PaymentMethod { get; set; } = PaidMode.LocalCash;
}

public class CustomerModel
{
    [Required(ErrorMessage = "Tax number is required for invoices")]
    public string TaxNumber { get; set; } = "";
    
    [Required(ErrorMessage = "Company name is required for invoices")]
    public string CompanyName { get; set; } = "";
    
    public string PostalCode { get; set; } = "";
    public string City { get; set; } = "";
    public string StreetAddress { get; set; } = "";
    public string HouseNumber { get; set; } = "";
}

public class TransactionItemModel
{
    [Required(ErrorMessage = "Product name is required")]
    public string ProductName { get; set; } = "";
    
    public string? ProductCode { get; set; }
    
    [Range(0.01, double.MaxValue, ErrorMessage = "Quantity must be greater than 0")]
    public decimal Quantity { get; set; } = 1;
    
    [Range(0.01, double.MaxValue, ErrorMessage = "Price must be greater than 0")]
    public decimal UnitPrice { get; set; }
    
    [Required(ErrorMessage = "VAT code is required")]
    public string VatCode { get; set; } = "A";
}

public enum TransactionType
{
    Receipt,
    Invoice
}
```

## Best Practices for Blazor Integration

### Component Architecture

1. **Separation of Concerns**: Keep business logic in services, UI logic in components
2. **Event-Driven Updates**: Use events for real-time status updates
3. **Error Boundaries**: Implement proper error handling in components
4. **Performance**: Use `ShouldRender()` optimization where appropriate
5. **Accessibility**: Ensure components are accessible with proper ARIA attributes

### State Management

1. **Scoped Services**: Use scoped services for transaction state
2. **Event Aggregation**: Implement event aggregator for cross-component communication
3. **SignalR Integration**: Use SignalR for real-time updates
4. **Local Storage**: Persist important state in browser storage
5. **Validation**: Use data annotations and custom validators

### Error Handling

1. **User-Friendly Messages**: Provide clear, actionable error messages
2. **Error Boundaries**: Implement error boundaries to prevent app crashes
3. **Logging**: Log all errors for debugging and monitoring
4. **Retry Logic**: Implement retry mechanisms for transient errors
5. **Fallback UI**: Provide fallback UI when services are unavailable

## Related Topics

- **[MAUI Integration](MAUI-Integration.md)** - Cross-platform mobile integration
- **[Background Services](Background-Services.md)** - Automated operations and monitoring
- **[Event-Driven Architecture](Event-Driven-Architecture.md)** - Reactive application patterns
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
