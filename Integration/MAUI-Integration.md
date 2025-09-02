# MAUI Integration

The CronisNext Fiscal Printer Library provides **seamless integration** with **.NET MAUI applications**, enabling cross-platform point-of-sale functionality across **Windows, Android, iOS, and macOS** with consistent APIs and platform-specific optimizations.

## MAUI Integration Architecture

MAUI integration leverages platform-specific services and dependency injection for optimal cross-platform experience:

```mermaid
graph TD
    A[MAUI Application] → B[Platform Services]
    B → C[Fiscal Printer Services]
    C → D[Hardware Communication]
    
    E[Shared UI] → F[Platform-Specific Views]
    F → G[Native Controls]
    
    H[Background Services] → I[Platform Tasks]
    I → J[Notifications]
```

### Platform Support Matrix

| Platform | Status | Specific Features |
|----------|---------|-------------------|
| **Windows** | ✅ Full Support | Direct hardware access, background services |
| **Android** | ✅ Full Support | USB/Bluetooth connectivity, foreground services |
| **iOS** | ✅ Limited Support | Network connectivity only |
| **macOS** | ✅ Limited Support | Network connectivity only |

## Project Setup and Configuration

### MauiProgram.cs Configuration

```csharp
// MauiProgram.cs
using CronisNext.FiscalPrinter.Abstractions;
using Szintezis.FisCat.Aee.Extensions;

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

        // Add MAUI Blazor if using hybrid approach
        builder.Services.AddMauiBlazorWebView();

        // Configure Fiscal Printer services
        ConfigureFiscalPrinterServices(builder.Services, builder.Configuration);

        // Add platform-specific services
        ConfigurePlatformServices(builder.Services);

        // Add application services
        ConfigureApplicationServices(builder.Services);

        return builder.Build();
    }

    private static void ConfigureFiscalPrinterServices(IServiceCollection services, IConfiguration configuration)
    {
        // Get printer endpoint from configuration
        var printerEndpoint = configuration.GetConnectionString("FiscalPrinter") ?? "http://192.168.1.100:8080";

        services.AddFisCatPrinter(
            fisCatUri: new Uri(printerEndpoint),
            eventPublisherConfiguration: sp => obj =>
            {
                // Platform-specific event handling
                var eventService = sp.GetService<IPlatformEventService>();
                _ = Task.Run(() => eventService?.HandleFiscalEventAsync(obj));
            }
        );
    }

    private static void ConfigurePlatformServices(IServiceCollection services)
    {
#if ANDROID
        services.AddSingleton<IPlatformEventService, AndroidEventService>();
        services.AddSingleton<IConnectivityService, AndroidConnectivityService>();
#elif IOS
        services.AddSingleton<IPlatformEventService, IOSEventService>();
        services.AddSingleton<IConnectivityService, IOSConnectivityService>();
#elif WINDOWS
        services.AddSingleton<IPlatformEventService, WindowsEventService>();
        services.AddSingleton<IConnectivityService, WindowsConnectivityService>();
#elif MACCATALYST
        services.AddSingleton<IPlatformEventService, MacCatalystEventService>();
        services.AddSingleton<IConnectivityService, MacConnectivityService>();
#endif
        
        // Common services
        services.AddSingleton<INotificationService, NotificationService>();
        services.AddSingleton<ISettingsService, SettingsService>();
    }

    private static void ConfigureApplicationServices(IServiceCollection services)
    {
        // Business services
        services.AddScoped<IFiscalTransactionService, FiscalTransactionService>();
        services.AddScoped<ICashOperationsService, CashOperationsService>();
        services.AddScoped<IReceiptService, ReceiptService>();

        // View models
        services.AddTransient<MainPageViewModel>();
        services.AddTransient<SalesViewModel>();
        services.AddTransient<CashOperationsViewModel>();
        services.AddTransient<SettingsViewModel>();
    }
}
```

### Platform-Specific Configurations

#### Android-Specific Setup

```csharp
// Platforms/Android/MainApplication.cs
[Application]
public class MainApplication : MauiApplication
{
    public MainApplication(IntPtr handle, JniHandleOwnership ownership)
        : base(handle, ownership)
    {
    }

    protected override MauiApp CreateMauiApp() => MauiProgram.CreateMauiApp();

    public override void OnCreate()
    {
        base.OnCreate();
        
        // Initialize Android-specific services
        InitializeAndroidServices();
    }

    private void InitializeAndroidServices()
    {
        // Set up foreground service for background operations
        var intent = new Intent(this, typeof(FiscalPrinterForegroundService));
        StartForegroundService(intent);
    }
}

// Android Foreground Service for background operations
[Service(ForegroundServiceType = ForegroundService.TypeDataSync)]
public class FiscalPrinterForegroundService : Service
{
    private const int ServiceId = 1001;

    public override IBinder? OnBind(Intent? intent) => null;

    public override StartCommandResult OnStartCommand(Intent? intent, StartCommandFlags flags, int startId)
    {
        var notification = CreateNotification();
        StartForeground(ServiceId, notification);
        
        // Initialize fiscal printer monitoring
        _ = Task.Run(async () => await StartFiscalPrinterMonitoringAsync());
        
        return StartCommandResult.Sticky;
    }

    private Notification CreateNotification()
    {
        var channelId = "fiscal_printer_service";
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
```

#### Windows-Specific Setup

```csharp
// Platforms/Windows/App.xaml.cs
public partial class App : MauiWinUIApplication
{
    public App()
    {
        this.InitializeComponent();
    }

    protected override MauiApp CreateMauiApp()
    {
        return MauiProgram.CreateMauiApp();
    }

    protected override void OnLaunched(LaunchActivatedEventArgs args)
    {
        base.OnLaunched(args);
        
        // Initialize Windows-specific features
        InitializeWindowsFeatures();
    }

    private void InitializeWindowsFeatures()
    {
        // Set up Windows-specific background tasks
        RegisterBackgroundTask();
        
        // Configure Windows notifications
        ConfigureWindowsNotifications();
    }

    private async void RegisterBackgroundTask()
    {
        const string taskName = "FiscalPrinterMonitorTask";
        
        // Check if task is already registered
        foreach (var task in BackgroundTaskRegistration.AllTasks)
        {
            if (task.Value.Name == taskName)
                return;
        }

        // Request background access
        var access = await BackgroundExecutionManager.RequestAccessAsync();
        if (access == BackgroundAccessStatus.Denied)
            return;

        // Register background task
        var builder = new BackgroundTaskBuilder
        {
            Name = taskName,
            TaskEntryPoint = "CronisNext.Maui.BackgroundTasks.FiscalPrinterMonitorTask"
        };

        builder.SetTrigger(new TimeTrigger(15, false)); // Every 15 minutes
        builder.Register();
    }
}
```

## MVVM Implementation

### Base ViewModel

```csharp
public abstract class BaseViewModel : INotifyPropertyChanged
{
    protected readonly IFiscalPrinterService _fiscalPrinter;
    protected readonly IPlatformEventService _platformEvents;
    protected readonly INotificationService _notifications;

    private bool _isBusy;
    private string _title = string.Empty;

    protected BaseViewModel(
        IFiscalPrinterService fiscalPrinter,
        IPlatformEventService platformEvents,
        INotificationService notifications)
    {
        _fiscalPrinter = fiscalPrinter;
        _platformEvents = platformEvents;
        _notifications = notifications;
    }

    public bool IsBusy
    {
        get => _isBusy;
        set => SetProperty(ref _isBusy, value);
    }

    public string Title
    {
        get => _title;
        set => SetProperty(ref _title, value);
    }

    protected bool SetProperty<T>(ref T backingStore, T value, [CallerMemberName] string propertyName = "")
    {
        if (EqualityComparer<T>.Default.Equals(backingStore, value))
            return false;

        backingStore = value;
        OnPropertyChanged(propertyName);
        return true;
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }

    protected async Task ExecuteWithBusyIndicatorAsync(Func<Task> operation, string? errorMessage = null)
    {
        if (IsBusy) return;

        try
        {
            IsBusy = true;
            await operation();
        }
        catch (Exception ex)
        {
            var message = errorMessage ?? "An error occurred during the operation";
            await _notifications.ShowErrorAsync($"{message}: {ex.Message}");
        }
        finally
        {
            IsBusy = false;
        }
    }
}
```

### Sales Transaction ViewModel

```csharp
public class SalesViewModel : BaseViewModel
{
    private ObservableCollection<SalesItemViewModel> _items = new();
    private ObservableCollection<PaymentViewModel> _payments = new();
    private decimal _totalAmount;
    private decimal _totalPaid;
    private decimal _changeAmount;

    public SalesViewModel(
        IFiscalPrinterService fiscalPrinter,
        IPlatformEventService platformEvents,
        INotificationService notifications)
        : base(fiscalPrinter, platformEvents, notifications)
    {
        Title = "Sales Transaction";
        
        // Initialize commands
        AddItemCommand = new AsyncRelayCommand(AddItemAsync);
        RemoveItemCommand = new AsyncRelayCommand<SalesItemViewModel>(RemoveItemAsync);
        AddPaymentCommand = new AsyncRelayCommand(AddPaymentAsync);
        ProcessTransactionCommand = new AsyncRelayCommand(ProcessTransactionAsync, CanProcessTransaction);
        ClearTransactionCommand = new AsyncRelayCommand(ClearTransactionAsync);

        // Initialize with default item
        AddDefaultItem();
    }

    public ObservableCollection<SalesItemViewModel> Items
    {
        get => _items;
        set => SetProperty(ref _items, value);
    }

    public ObservableCollection<PaymentViewModel> Payments
    {
        get => _payments;
        set => SetProperty(ref _payments, value);
    }

    public decimal TotalAmount
    {
        get => _totalAmount;
        set => SetProperty(ref _totalAmount, value);
    }

    public decimal TotalPaid
    {
        get => _totalPaid;
        set => SetProperty(ref _totalPaid, value);
    }

    public decimal ChangeAmount
    {
        get => _changeAmount;
        set => SetProperty(ref _changeAmount, value);
    }

    public IAsyncRelayCommand AddItemCommand { get; }
    public IAsyncRelayCommand<SalesItemViewModel> RemoveItemCommand { get; }
    public IAsyncRelayCommand AddPaymentCommand { get; }
    public IAsyncRelayCommand ProcessTransactionCommand { get; }
    public IAsyncRelayCommand ClearTransactionCommand { get; }

    private async Task AddItemAsync()
    {
        var newItem = new SalesItemViewModel();
        newItem.PropertyChanged += OnItemPropertyChanged;
        Items.Add(newItem);
        RecalculateTotals();
    }

    private async Task RemoveItemAsync(SalesItemViewModel? item)
    {
        if (item != null && Items.Contains(item))
        {
            item.PropertyChanged -= OnItemPropertyChanged;
            Items.Remove(item);
            RecalculateTotals();
        }
    }

    private async Task AddPaymentAsync()
    {
        var remainingAmount = Math.Max(0, TotalAmount - TotalPaid);
        var newPayment = new PaymentViewModel { Amount = remainingAmount };
        newPayment.PropertyChanged += OnPaymentPropertyChanged;
        Payments.Add(newPayment);
        RecalculatePayments();
    }

    private async Task ProcessTransactionAsync()
    {
        await ExecuteWithBusyIndicatorAsync(async () =>
        {
            var receipt = CreateReceiptFromCurrentData();
            var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None);

            if (result.IsSuccess)
            {
                await _notifications.ShowSuccessAsync($"Receipt printed: {result.Value.ReceiptNo}");
                await ClearTransactionAsync();
            }
            else
            {
                var errorMessage = string.Join(", ", result.Errors);
                await _notifications.ShowErrorAsync($"Transaction failed: {errorMessage}");
            }
        }, "Failed to process transaction");
    }

    private bool CanProcessTransaction()
    {
        return Items.Any() && Math.Abs(TotalPaid - TotalAmount) < 0.01m && !IsBusy;
    }

    private async Task ClearTransactionAsync()
    {
        foreach (var item in Items)
            item.PropertyChanged -= OnItemPropertyChanged;
        foreach (var payment in Payments)
            payment.PropertyChanged -= OnPaymentPropertyChanged;

        Items.Clear();
        Payments.Clear();
        AddDefaultItem();
        RecalculateTotals();
    }

    private void AddDefaultItem()
    {
        var defaultItem = new SalesItemViewModel
        {
            ProductName = "",
            Quantity = 1,
            UnitPrice = 0,
            VatCode = "A"
        };
        defaultItem.PropertyChanged += OnItemPropertyChanged;
        Items.Add(defaultItem);
    }

    private void OnItemPropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        if (e.PropertyName == nameof(SalesItemViewModel.Quantity) || 
            e.PropertyName == nameof(SalesItemViewModel.UnitPrice))
        {
            RecalculateTotals();
        }
    }

    private void OnPaymentPropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        if (e.PropertyName == nameof(PaymentViewModel.Amount))
        {
            RecalculatePayments();
        }
    }

    private void RecalculateTotals()
    {
        TotalAmount = Items.Sum(i => i.Quantity * i.UnitPrice);
        RecalculatePayments();
        ProcessTransactionCommand.NotifyCanExecuteChanged();
    }

    private void RecalculatePayments()
    {
        TotalPaid = Payments.Sum(p => p.Amount);
        ChangeAmount = Math.Max(0, TotalPaid - TotalAmount);
        ProcessTransactionCommand.NotifyCanExecuteChanged();
    }

    private Receipt CreateReceiptFromCurrentData()
    {
        return new Receipt
        {
            Barcode = $"MAUI{DateTime.Now:yyyyMMddHHmmss}",
            TotalAmount = TotalAmount,
            Items = Items.Where(i => !string.IsNullOrWhiteSpace(i.ProductName)).Select(item => new Receipt.Item
            {
                ShortName = item.ProductName,
                SalesUnitTypeCode = "PCS",
                Precision = 0,
                Quantity = item.Quantity,
                GrossPrice = item.UnitPrice,
                GrossValue = item.Quantity * item.UnitPrice,
                VatCode = item.VatCode
            }).ToList(),
            Payments = Payments.Where(p => p.Amount > 0).Select(payment => new Receipt.Payment
            {
                Amount = payment.Amount,
                PaidMode = payment.PaymentMethod
            }).ToList()
        };
    }
}

public class SalesItemViewModel : INotifyPropertyChanged
{
    private string _productName = "";
    private decimal _quantity = 1;
    private decimal _unitPrice = 0;
    private string _vatCode = "A";

    public string ProductName
    {
        get => _productName;
        set => SetProperty(ref _productName, value);
    }

    public decimal Quantity
    {
        get => _quantity;
        set => SetProperty(ref _quantity, value);
    }

    public decimal UnitPrice
    {
        get => _unitPrice;
        set => SetProperty(ref _unitPrice, value);
    }

    public string VatCode
    {
        get => _vatCode;
        set => SetProperty(ref _vatCode, value);
    }

    public decimal ExtendedPrice => Quantity * UnitPrice;

    public event PropertyChangedEventHandler? PropertyChanged;

    protected bool SetProperty<T>(ref T backingStore, T value, [CallerMemberName] string propertyName = "")
    {
        if (EqualityComparer<T>.Default.Equals(backingStore, value))
            return false;

        backingStore = value;
        OnPropertyChanged(propertyName);
        
        // Notify dependent properties
        if (propertyName == nameof(Quantity) || propertyName == nameof(UnitPrice))
        {
            OnPropertyChanged(nameof(ExtendedPrice));
        }
        
        return true;
    }

    protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}

public class PaymentViewModel : INotifyPropertyChanged
{
    private decimal _amount;
    private PaidMode _paymentMethod = PaidMode.LocalCash;

    public decimal Amount
    {
        get => _amount;
        set => SetProperty(ref _amount, value);
    }

    public PaidMode PaymentMethod
    {
        get => _paymentMethod;
        set => SetProperty(ref _paymentMethod, value);
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    protected bool SetProperty<T>(ref T backingStore, T value, [CallerMemberName] string propertyName = "")
    {
        if (EqualityComparer<T>.Default.Equals(backingStore, value))
            return false;

        backingStore = value;
        OnPropertyChanged(propertyName);
        return true;
    }

    protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

## Platform-Specific Views

### Main Page (Cross-Platform)

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage x:Class="CronisNext.Maui.Views.MainPage"
             xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:vm="clr-namespace:CronisNext.Maui.ViewModels"
             Title="{Binding Title}">

    <ContentPage.BindingContext>
        <vm:MainPageViewModel />
    </ContentPage.BindingContext>

    <ScrollView>
        <VerticalStackLayout Spacing="25" Padding="30,0" VerticalOptions="Center">
            
            <!-- Printer Status Display -->
            <Frame BackgroundColor="{Binding StatusBackgroundColor}" HasShadow="True">
                <Grid ColumnDefinitions="Auto,*,Auto" ColumnSpacing="10">
                    <Label Grid.Column="0" 
                           Text="{Binding StatusIcon}" 
                           FontFamily="FontAwesome" 
                           FontSize="24" 
                           TextColor="{Binding StatusTextColor}" 
                           VerticalOptions="Center" />
                    
                    <StackLayout Grid.Column="1">
                        <Label Text="{Binding PrinterStatusText}" 
                               FontSize="18" 
                               FontAttributes="Bold" 
                               TextColor="{Binding StatusTextColor}" />
                        <Label Text="{Binding PrinterStatusDetails}" 
                               FontSize="14" 
                               TextColor="{Binding StatusTextColor}" />
                    </StackLayout>
                    
                    <Button Grid.Column="2" 
                            Text="Refresh" 
                            Command="{Binding RefreshStatusCommand}" 
                            BackgroundColor="Transparent" 
                            TextColor="{Binding StatusTextColor}" />
                </Grid>
            </Frame>

            <!-- Navigation Buttons -->
            <Grid ColumnDefinitions="*,*" RowDefinitions="Auto,Auto" ColumnSpacing="10" RowSpacing="10">
                
                <Button Grid.Row="0" Grid.Column="0"
                        Text="Sales"
                        FontSize="18"
                        BackgroundColor="#2196F3"
                        TextColor="White"
                        Command="{Binding NavigateToSalesCommand}" />
                
                <Button Grid.Row="0" Grid.Column="1"
                        Text="Cash Operations"
                        FontSize="18"
                        BackgroundColor="#4CAF50"
                        TextColor="White"
                        Command="{Binding NavigateToCashOperationsCommand}" />
                
                <Button Grid.Row="1" Grid.Column="0"
                        Text="Reports"
                        FontSize="18"
                        BackgroundColor="#FF9800"
                        TextColor="White"
                        Command="{Binding NavigateToReportsCommand}" />
                
                <Button Grid.Row="1" Grid.Column="1"
                        Text="Settings"
                        FontSize="18"
                        BackgroundColor="#9C27B0"
                        TextColor="White"
                        Command="{Binding NavigateToSettingsCommand}" />
                        
            </Grid>

            <!-- Quick Actions -->
            <StackLayout>
                <Label Text="Quick Actions" FontSize="16" FontAttributes="Bold" />
                
                <Button Text="Open Day"
                        BackgroundColor="#009688"
                        TextColor="White"
                        Command="{Binding OpenDayCommand}"
                        IsVisible="{Binding CanOpenDay}" />
                
                <Button Text="Close Day"
                        BackgroundColor="#F44336"
                        TextColor="White"
                        Command="{Binding CloseDayCommand}"
                        IsVisible="{Binding CanCloseDay}" />
                
                <Button Text="Print X-Report"
                        BackgroundColor="#607D8B"
                        TextColor="White"
                        Command="{Binding PrintXReportCommand}" />
            </StackLayout>

        </VerticalStackLayout>
    </ScrollView>

</ContentPage>
```

### Sales Page

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage x:Class="CronisNext.Maui.Views.SalesPage"
             xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:vm="clr-namespace:CronisNext.Maui.ViewModels"
             Title="{Binding Title}">

    <ContentPage.BindingContext>
        <vm:SalesViewModel />
    </ContentPage.BindingContext>

    <Grid RowDefinitions="*,Auto,Auto">
        
        <!-- Items List -->
        <ScrollView Grid.Row="0">
            <StackLayout>
                <Label Text="Items" FontSize="18" FontAttributes="Bold" />
                
                <CollectionView ItemsSource="{Binding Items}">
                    <CollectionView.ItemTemplate>
                        <DataTemplate>
                            <Grid ColumnDefinitions="*,80,100,60,Auto" ColumnSpacing="5" Padding="5">
                                <Entry Grid.Column="0" 
                                       Text="{Binding ProductName}" 
                                       Placeholder="Product name" />
                                <Entry Grid.Column="1" 
                                       Text="{Binding Quantity}" 
                                       Placeholder="Qty"
                                       Keyboard="Numeric" />
                                <Entry Grid.Column="2" 
                                       Text="{Binding UnitPrice}" 
                                       Placeholder="Price"
                                       Keyboard="Numeric" />
                                <Picker Grid.Column="3" 
                                        SelectedItem="{Binding VatCode}">
                                    <Picker.ItemsSource>
                                        <x:Array Type="{x:Type x:String}">
                                            <x:String>A</x:String>
                                            <x:String>B</x:String>
                                            <x:String>C</x:String>
                                            <x:String>D</x:String>
                                        </x:Array>
                                    </Picker.ItemsSource>
                                </Picker>
                                <Button Grid.Column="4" 
                                        Text="×" 
                                        BackgroundColor="Red" 
                                        TextColor="White"
                                        Command="{Binding Source={RelativeSource AncestorType={x:Type vm:SalesViewModel}}, Path=RemoveItemCommand}"
                                        CommandParameter="{Binding}" />
                            </Grid>
                        </DataTemplate>
                    </CollectionView.ItemTemplate>
                </CollectionView>
                
                <Button Text="Add Item" 
                        Command="{Binding AddItemCommand}" 
                        BackgroundColor="#2196F3" 
                        TextColor="White" />
            </StackLayout>
        </ScrollView>

        <!-- Payment Section -->
        <StackLayout Grid.Row="1" Padding="10">
            <Label Text="Payment" FontSize="18" FontAttributes="Bold" />
            
            <CollectionView ItemsSource="{Binding Payments}">
                <CollectionView.ItemTemplate>
                    <DataTemplate>
                        <Grid ColumnDefinitions="*,*,Auto" ColumnSpacing="5">
                            <Entry Grid.Column="0" 
                                   Text="{Binding Amount}" 
                                   Placeholder="Amount"
                                   Keyboard="Numeric" />
                            <Picker Grid.Column="1" 
                                    SelectedItem="{Binding PaymentMethod}">
                                <Picker.ItemsSource>
                                    <x:Array Type="{x:Type x:String}">
                                        <x:String>LocalCash</x:String>
                                        <x:String>CreditCard</x:String>
                                        <x:String>ForeignCash</x:String>
                                    </x:Array>
                                </Picker.ItemsSource>
                            </Picker>
                            <Button Grid.Column="2" 
                                    Text="×" 
                                    BackgroundColor="Red" 
                                    TextColor="White" />
                        </Grid>
                    </DataTemplate>
                </CollectionView.ItemTemplate>
            </CollectionView>
            
            <Button Text="Add Payment" 
                    Command="{Binding AddPaymentCommand}" 
                    BackgroundColor="#4CAF50" 
                    TextColor="White" />
        </StackLayout>

        <!-- Total and Actions -->
        <StackLayout Grid.Row="2" Padding="10" BackgroundColor="#F5F5F5">
            <Grid ColumnDefinitions="*,*">
                <StackLayout Grid.Column="0">
                    <Label Text="{Binding TotalAmount, StringFormat='Total: {0:C}'}" FontSize="16" FontAttributes="Bold" />
                    <Label Text="{Binding TotalPaid, StringFormat='Paid: {0:C}'}" FontSize="14" />
                    <Label Text="{Binding ChangeAmount, StringFormat='Change: {0:C}'}" FontSize="14" />
                </StackLayout>
                
                <StackLayout Grid.Column="1">
                    <Button Text="Process Transaction"
                            Command="{Binding ProcessTransactionCommand}"
                            BackgroundColor="#FF5722"
                            TextColor="White"
                            FontSize="16" />
                    <Button Text="Clear"
                            Command="{Binding ClearTransactionCommand}"
                            BackgroundColor="#9E9E9E"
                            TextColor="White" />
                </StackLayout>
            </Grid>
        </StackLayout>

    </Grid>

</ContentPage>
```

## Platform Services

### Notification Service

```csharp
public interface INotificationService
{
    Task ShowSuccessAsync(string message);
    Task ShowErrorAsync(string message);
    Task ShowWarningAsync(string message);
    Task ShowInfoAsync(string message);
}

public class NotificationService : INotificationService
{
    public async Task ShowSuccessAsync(string message)
    {
        await ShowNotificationAsync(message, "Success", NotificationType.Success);
    }

    public async Task ShowErrorAsync(string message)
    {
        await ShowNotificationAsync(message, "Error", NotificationType.Error);
    }

    public async Task ShowWarningAsync(string message)
    {
        await ShowNotificationAsync(message, "Warning", NotificationType.Warning);
    }

    public async Task ShowInfoAsync(string message)
    {
        await ShowNotificationAsync(message, "Information", NotificationType.Info);
    }

    private async Task ShowNotificationAsync(string message, string title, NotificationType type)
    {
#if ANDROID
        await ShowAndroidNotificationAsync(message, title, type);
#elif IOS
        await ShowIOSNotificationAsync(message, title, type);
#elif WINDOWS
        await ShowWindowsNotificationAsync(message, title, type);
#else
        // Fallback to simple alert
        await Application.Current?.MainPage?.DisplayAlert(title, message, "OK");
#endif
    }

#if ANDROID
    private async Task ShowAndroidNotificationAsync(string message, string title, NotificationType type)
    {
        var context = Platform.CurrentActivity ?? Android.App.Application.Context;
        var notificationManager = NotificationManagerCompat.From(context);

        var channelId = "fiscal_printer_notifications";
        var channel = new NotificationChannel(channelId, "Fiscal Printer", NotificationImportance.Default);
        notificationManager.CreateNotificationChannel(channel);

        var notification = new NotificationCompat.Builder(context, channelId)
            .SetContentTitle(title)
            .SetContentText(message)
            .SetSmallIcon(GetNotificationIcon(type))
            .SetAutoCancel(true)
            .Build();

        notificationManager.Notify(Random.Shared.Next(), notification);
        
        // Also show toast for immediate feedback
        Android.Widget.Toast.MakeText(context, message, Android.Widget.ToastLength.Long)?.Show();
    }

    private int GetNotificationIcon(NotificationType type)
    {
        return type switch
        {
            NotificationType.Success => Resource.Drawable.ic_success,
            NotificationType.Error => Resource.Drawable.ic_error,
            NotificationType.Warning => Resource.Drawable.ic_warning,
            _ => Resource.Drawable.ic_info
        };
    }
#endif

#if WINDOWS
    private async Task ShowWindowsNotificationAsync(string message, string title, NotificationType type)
    {
        var toastContent = new ToastContent
        {
            Visual = new ToastVisual
            {
                BindingGeneric = new ToastBindingGeneric
                {
                    Children =
                    {
                        new AdaptiveText { Text = title },
                        new AdaptiveText { Text = message }
                    }
                }
            }
        };

        var toast = new ToastNotification(toastContent.GetXml());
        ToastNotificationManager.CreateToastNotifier().Show(toast);
    }
#endif
}

public enum NotificationType
{
    Success,
    Error,
    Warning,
    Info
}
```

### Settings Service

```csharp
public interface ISettingsService
{
    Task<string> GetPrinterEndpointAsync();
    Task SetPrinterEndpointAsync(string endpoint);
    Task<bool> GetAutoOpenDayAsync();
    Task SetAutoOpenDayAsync(bool autoOpen);
    Task<decimal> GetDefaultOpeningAmountAsync();
    Task SetDefaultOpeningAmountAsync(decimal amount);
}

public class SettingsService : ISettingsService
{
    public async Task<string> GetPrinterEndpointAsync()
    {
        return await SecureStorage.GetAsync("printer_endpoint") ?? "http://192.168.1.100:8080";
    }

    public async Task SetPrinterEndpointAsync(string endpoint)
    {
        await SecureStorage.SetAsync("printer_endpoint", endpoint);
    }

    public async Task<bool> GetAutoOpenDayAsync()
    {
        var value = await SecureStorage.GetAsync("auto_open_day") ?? "false";
        return bool.Parse(value);
    }

    public async Task SetAutoOpenDayAsync(bool autoOpen)
    {
        await SecureStorage.SetAsync("auto_open_day", autoOpen.ToString());
    }

    public async Task<decimal> GetDefaultOpeningAmountAsync()
    {
        var value = await SecureStorage.GetAsync("default_opening_amount") ?? "0";
        return decimal.Parse(value);
    }

    public async Task SetDefaultOpeningAmountAsync(decimal amount)
    {
        await SecureStorage.SetAsync("default_opening_amount", amount.ToString());
    }
}
```

## Background Services and Tasks

### Background Monitoring Service

```csharp
public class FiscalPrinterBackgroundService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPrinterContext _printerContext;
    private readonly INotificationService _notifications;
    private readonly Timer _monitoringTimer;

    public FiscalPrinterBackgroundService(
        IFiscalPrinterService fiscalPrinter,
        IPrinterContext printerContext,
        INotificationService notifications)
    {
        _fiscalPrinter = fiscalPrinter;
        _printerContext = printerContext;
        _notifications = notifications;
        
        // Start monitoring every 30 seconds
        _monitoringTimer = new Timer(MonitorPrinterStatus, null, 
            TimeSpan.FromSeconds(10), TimeSpan.FromSeconds(30));
    }

    private async void MonitorPrinterStatus(object? state)
    {
        try
        {
            if (!_printerContext.Initialized)
                return;

            await _fiscalPrinter.RefreshStatusAsync(CancellationToken.None);
            
            var status = _printerContext.Status;
            if (status == null) return;

            // Check for critical issues
            if (status.PrinterCover)
            {
                await _notifications.ShowWarningAsync("Printer cover is open");
            }
            
            if (status.PaperError)
            {
                await _notifications.ShowErrorAsync("Paper error detected - check paper supply");
            }
            
            if (status.SalesOver24Hours)
            {
                await _notifications.ShowWarningAsync("Fiscal day must be closed (over 24 hours)");
            }
        }
        catch (Exception ex)
        {
            // Log error but don't crash the monitoring
            System.Diagnostics.Debug.WriteLine($"Background monitoring error: {ex.Message}");
        }
    }

    public void Dispose()
    {
        _monitoringTimer?.Dispose();
    }
}
```

## Best Practices for MAUI Integration

### Performance Optimization

1. **Use ObservableCollection for data binding**
2. **Implement proper MVVM patterns**
3. **Use async/await consistently**
4. **Dispose resources properly**
5. **Cache frequently accessed data**

### Platform-Specific Considerations

1. **Android**: Use foreground services for background operations
2. **iOS**: Handle background app refresh limitations  
3. **Windows**: Leverage background tasks for monitoring
4. **macOS**: Consider sandboxing restrictions

### Error Handling

1. **Platform-specific error handling**
2. **Network connectivity checks**
3. **Graceful degradation when printer unavailable**
4. **User-friendly error messages**

### Testing Strategy

1. **Unit tests for ViewModels**
2. **Integration tests for services**
3. **Platform-specific testing**
4. **Device testing across platforms**

## Related Topics

- **[Blazor Integration](Blazor-Integration.md)** - Web application integration patterns
- **[Background Services](Background-Services.md)** - Automated operations and monitoring
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
- **[Best Practices](../Reference/Best-Practices.md)** - Performance and security guidelines
