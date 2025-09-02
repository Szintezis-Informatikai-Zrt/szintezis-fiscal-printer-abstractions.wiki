# Error Handling

The CronisNext Fiscal Printer Library implements **comprehensive error handling** using **FluentResults** with a structured hierarchy of specific error types for robust operation in production environments.

## Error Hierarchy

The library uses a clear error hierarchy to categorize different types of failures:

```mermaid
graph TD
    A[Error Base] → B[Hardware Errors]
    A → C[Communication Errors]
    A → D[Business Logic Errors]
    A → E[Configuration Errors]
    
    B → F[PrinterCoverOpenError]
    B → G[PaperError]
    B → H[PrintingMechanismError]
    
    C → I[CommunicationTimeoutError]
    C → J[ConnectionRefusedError]
    
    D → K[ReceiptNumberError]
    D → L[DrawerContentError]
    D → M[InvalidTransactionError]
    
    E → N[InvalidConfigurationError]
    E → O[MissingSettingsError]
```

## Error Types

### Hardware Errors
- **`PrinterCoverOpenError`** - Printer cover is open, user action required
- **`PaperError`** - Paper supply issues, jams, or alignment problems
- **`PrintingMechanismError`** - Hardware failure requiring technical service
- **`LowBatteryError`** - Backup battery critically low

### Communication Errors
- **`CommunicationTimeoutError`** - Network timeout during printer communication
- **`ConnectionRefusedError`** - Cannot connect to printer endpoint
- **`InvalidResponseError`** - Malformed response from printer hardware

### Business Logic Errors
- **`ReceiptNumberError`** - Invalid or duplicate receipt number
- **`DrawerContentError`** - Cash drawer amount mismatch
- **`InvalidTransactionError`** - Transaction validation failed
- **`FiscalDayNotOpenError`** - Operations require an open fiscal day

### Configuration Errors
- **`InvalidConfigurationError`** - Invalid system configuration
- **`MissingSettingsError`** - Required settings not configured
- **`PaymentMethodNotConfiguredError`** - Payment method not set up

## Basic Error Handling Pattern

All fiscal printer operations return `Result<T>` from FluentResults:

```csharp
var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);

if (result.IsSuccess)
{
    // Operation successful
    var receiptNumber = result.Value.ReceiptNo;
    Console.WriteLine($"Receipt printed: {receiptNumber}");
}
else
{
    // Handle errors
    foreach (var error in result.Errors)
    {
        Console.WriteLine($"Error: {error.Message}");
    }
}
```

## Specific Error Handling

**Check for specific error types:**
```csharp
if (result.HasError<PrinterCoverOpenError>())
{
    // Guide user to close printer cover
    ShowUserMessage("Please close the printer cover and try again.");
}
else if (result.HasError<PaperError>())
{
    // Guide user to check paper supply
    ShowUserMessage("Please check paper supply and alignment.");
}
else if (result.HasError<CommunicationTimeoutError>())
{
    // Network issue - retry may help
    ShowUserMessage("Connection issue. Retrying...");
    await RetryOperationAsync();
}
else if (result.HasError<ReceiptNumberError>())
{
    // Business logic error - usually not retryable
    ShowUserMessage("Receipt number error. Please contact support.");
}
```

## Error Recovery Strategies

### Hardware Errors
- **PrinterCoverOpenError**: Wait for user to close cover, then retry
- **PaperError**: Wait for user to fix paper issue, then retry
- **PrintingMechanismError**: No automatic recovery - requires technical service

### Communication Errors
- **CommunicationTimeoutError**: Retry with exponential backoff
- **ConnectionRefusedError**: Check service status, attempt reconnection

### Business Logic Errors
- **ReceiptNumberError**: Validate and regenerate receipt number
- **DrawerContentError**: Perform manual reconciliation
- **FiscalDayNotOpenError**: Open fiscal day with pay-in operation

## Error Handling in Different Contexts

### Blazor Component Error Handling

```csharp
private async Task PrintReceiptAsync()
{
    try
    {
        ShowLoading = true;
        ErrorMessage = null;

        var result = await FiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None);

        if (result.IsSuccess)
        {
            NotificationService.ShowSuccess($"Receipt printed: {result.Value.ReceiptNo}");
        }
        else if (result.HasError<PrinterCoverOpenError>())
        {
            ErrorMessage = "Please close the printer cover and try again.";
            ShowRetryButton = true;
        }
        else if (result.HasError<PaperError>())
        {
            ErrorMessage = "Please check paper supply and try again.";
            ShowRetryButton = true;
        }
        else
        {
            ErrorMessage = $"Printing failed: {string.Join(", ", result.Errors.Select(e => e.Message))}";
        }
    }
    catch (Exception ex)
    {
        Logger.LogError(ex, "Unexpected error during receipt printing");
        ErrorMessage = "An unexpected error occurred. Please try again.";
    }
    finally
    {
        ShowLoading = false;
        StateHasChanged();
    }
}
```

### MAUI Error Handling

```csharp
private async void OnPrintReceiptClicked(object sender, EventArgs e)
{
    try
    {
        await ShowLoadingAsync("Printing receipt...");
        
        var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None);

        await HideLoadingAsync();

        if (result.IsSuccess)
        {
            await DisplayAlert("Success", $"Receipt printed: {result.Value.ReceiptNo}", "OK");
        }
        else if (result.HasError<PrinterCoverOpenError>())
        {
            await DisplayAlert("Printer Cover", "Please close the printer cover", "OK");
        }
        else if (result.HasError<PaperError>())
        {
            await DisplayAlert("Paper Error", "Please check paper supply", "OK");
        }
        else
        {
            var errorMessage = string.Join(", ", result.Errors.Select(e => e.Message));
            await DisplayAlert("Print Error", errorMessage, "OK");
        }
    }
    catch (Exception ex)
    {
        await HideLoadingAsync();
        await DisplayAlert("Error", "An unexpected error occurred", "OK");
    }
}
```

## Background Service Error Handling

**For automated operations in background services:**
```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    while (!stoppingToken.IsCancellationRequested)
    {
        try
        {
            await ProcessPendingOperationsAsync(stoppingToken);
            await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
        }
        catch (OperationCanceledException)
        {
            // Service stopping - exit gracefully
            break;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error in background service");
            // Wait longer after errors to avoid tight error loops
            await Task.Delay(TimeSpan.FromSeconds(30), stoppingToken);
        }
    }
}
```

## Error Logging

**Structured logging for troubleshooting:**
```csharp
private async Task<Result> LoggedOperationAsync<T>(
    Func<Task<Result<T>>> operation, 
    string operationName)
{
    _logger.LogInformation("Starting {Operation}", operationName);
    
    var result = await operation();
    
    if (result.IsSuccess)
    {
        _logger.LogInformation("{Operation} completed successfully", operationName);
    }
    else
    {
        foreach (var error in result.Errors)
        {
            _logger.LogError("{Operation} failed with {ErrorType}: {ErrorMessage}", 
                operationName, error.GetType().Name, error.Message);
        }
    }
    
    return result;
}
```

## Retry Patterns

### Simple Retry with Exponential Backoff

```csharp
public async Task<Result<T>> RetryAsync<T>(
    Func<Task<Result<T>>> operation,
    int maxAttempts = 3,
    TimeSpan initialDelay = default)
{
    if (initialDelay == default)
        initialDelay = TimeSpan.FromSeconds(1);

    for (int attempt = 1; attempt <= maxAttempts; attempt++)
    {
        var result = await operation();
        
        if (result.IsSuccess || !ShouldRetry(result))
        {
            return result;
        }

        if (attempt < maxAttempts)
        {
            var delay = TimeSpan.FromMilliseconds(initialDelay.TotalMilliseconds * Math.Pow(2, attempt - 1));
            await Task.Delay(delay);
        }
    }

    return Result.Fail<T>("Operation failed after maximum retry attempts");
}

private bool ShouldRetry<T>(Result<T> result)
{
    // Retry communication errors but not business logic errors
    return result.HasError<CommunicationTimeoutError>() || 
           result.HasError<ConnectionRefusedError>();
}
```

### Circuit Breaker Pattern

```csharp
public class FiscalPrinterCircuitBreaker
{
    private int _failureCount = 0;
    private DateTime _lastFailureTime = DateTime.MinValue;
    private readonly int _failureThreshold = 5;
    private readonly TimeSpan _recoveryTime = TimeSpan.FromMinutes(1);

    public async Task<Result<T>> ExecuteAsync<T>(Func<Task<Result<T>>> operation)
    {
        if (_failureCount >= _failureThreshold)
        {
            if (DateTime.UtcNow - _lastFailureTime < _recoveryTime)
            {
                return Result.Fail<T>("Circuit breaker is open");
            }
            else
            {
                // Try to reset the circuit breaker
                _failureCount = 0;
            }
        }

        var result = await operation();
        
        if (result.IsSuccess)
        {
            _failureCount = 0; // Reset on success
        }
        else
        {
            _failureCount++;
            _lastFailureTime = DateTime.UtcNow;
        }

        return result;
    }
}
```

## Error Aggregation

For operations that perform multiple actions:

```csharp
public async Task<Result> ProcessMultipleReceiptsAsync(
    List<Receipt> receipts, 
    CancellationToken cancellationToken)
{
    var errors = new List<IError>();
    var successCount = 0;

    foreach (var receipt in receipts)
    {
        var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
        
        if (result.IsSuccess)
        {
            successCount++;
        }
        else
        {
            errors.AddRange(result.Errors);
        }
    }

    if (errors.Any())
    {
        return Result.Fail($"Processed {successCount}/{receipts.Count} receipts successfully")
                    .WithErrors(errors);
    }

    return Result.Ok();
}
```

## Comprehensive Error Handling Service

```csharp
public class ErrorHandlingService
{
    private readonly ILogger<ErrorHandlingService> _logger;
    private readonly INotificationService _notificationService;

    public async Task<Result<T>> HandleAsync<T>(
        Func<Task<Result<T>>> operation,
        string operationName,
        bool showUserNotifications = true)
    {
        try
        {
            _logger.LogInformation("Starting operation: {OperationName}", operationName);
            
            var result = await operation();
            
            if (result.IsSuccess)
            {
                _logger.LogInformation("Operation completed successfully: {OperationName}", operationName);
                
                if (showUserNotifications)
                {
                    _notificationService.ShowSuccess($"{operationName} completed successfully");
                }
                
                return result;
            }
            else
            {
                await HandleErrorsAsync(result, operationName, showUserNotifications);
                return result;
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unexpected exception in operation: {OperationName}", operationName);
            
            if (showUserNotifications)
            {
                _notificationService.ShowError($"{operationName} failed due to unexpected error");
            }
            
            return Result.Fail<T>($"Unexpected error in {operationName}: {ex.Message}");
        }
    }

    private async Task HandleErrorsAsync<T>(Result<T> result, string operationName, bool showUserNotifications)
    {
        foreach (var error in result.Errors)
        {
            _logger.LogError("Operation {OperationName} failed with {ErrorType}: {ErrorMessage}",
                operationName, error.GetType().Name, error.Message);

            if (showUserNotifications)
            {
                var userMessage = GetUserFriendlyMessage(error);
                _notificationService.ShowError(userMessage);
            }
        }
    }

    private string GetUserFriendlyMessage(IError error)
    {
        return error switch
        {
            PrinterCoverOpenError => "Please close the printer cover and try again.",
            PaperError => "Please check the paper supply and try again.",
            CommunicationTimeoutError => "Connection timeout. Please check the printer connection.",
            ConnectionRefusedError => "Cannot connect to printer. Please check if the printer service is running.",
            FiscalDayNotOpenError => "The fiscal day is not open. Please start a new fiscal day.",
            _ => $"An error occurred: {error.Message}"
        };
    }
}

// Usage example
public class ReceiptService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ErrorHandlingService _errorHandler;

    public async Task<Result<string>> PrintReceiptAsync(Receipt receipt)
    {
        return await _errorHandler.HandleAsync(
            () => _fiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None),
            "Print Receipt",
            showUserNotifications: true
        );
    }
}
```

## Best Practices

1. **Always check `Result.IsSuccess`** before accessing `Result.Value`
2. **Handle specific error types** rather than generic error handling
3. **Provide user-friendly messages** for common error scenarios
4. **Log errors with context** for troubleshooting
5. **Implement retry logic** for recoverable communication errors
6. **Don't retry business logic errors** - they typically require manual intervention
7. **Use structured logging** to track error patterns over time
8. **Implement circuit breakers** for external service calls
9. **Aggregate errors** for batch operations
10. **Test error scenarios** in your application

## Error Testing

### Unit Testing Error Scenarios

```csharp
[Fact]
public async Task PrintReceiptAsync_ShouldReturnError_WhenPrinterCoverOpen()
{
    // Arrange
    var mockPrinter = new Mock<IFiscalPrinterService>();
    mockPrinter.Setup(x => x.PrintReceiptAsync(It.IsAny<Receipt>(), null, false, It.IsAny<CancellationToken>()))
               .ReturnsAsync(Result.Fail<PrintResponse>(new PrinterCoverOpenError()));

    var service = new ReceiptService(mockPrinter.Object);

    // Act
    var result = await service.PrintReceiptAsync(new Receipt(), CancellationToken.None);

    // Assert
    Assert.True(result.IsFailed);
    Assert.True(result.HasError<PrinterCoverOpenError>());
}
```

### Integration Testing

```csharp
[Fact]
public async Task PrintReceipt_IntegrationTest_ShouldHandleNetworkErrors()
{
    // This test requires actual printer hardware or mock service
    var services = new ServiceCollection();
    services.AddFisCatPrinter(new Uri("http://invalid-endpoint:8080"), _ => { });
    
    var serviceProvider = services.BuildServiceProvider();
    var fiscalPrinter = serviceProvider.GetRequiredService<IFiscalPrinterService>();

    var receipt = CreateTestReceipt();
    var result = await fiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None);

    Assert.True(result.IsFailed);
    Assert.True(result.HasError<ConnectionRefusedError>());
}

private Receipt CreateTestReceipt()
{
    return new Receipt
    {
        Barcode = "TEST123",
        TotalAmount = 100.00m,
        Items = [new Receipt.Item { /* basic item properties */ }],
        Payments = [new Receipt.Payment { Amount = 100.00m, PaidMode = PaidMode.LocalCash }]
    };
}
```

## Related Topics

- **[Troubleshooting Guide](Troubleshooting-Guide.md)** - Common issues and solutions
- **[API Reference](API-Reference.md)** - Complete error type documentation
- **[Best Practices](Best-Practices.md)** - Error handling guidelines
- **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Prevent errors through monitoring
