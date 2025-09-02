# Best Practices

This guide provides comprehensive best practices for implementing, deploying, and maintaining the CronisNext Fiscal Printer Library in production environments, ensuring optimal performance, security, and compliance.

## 🏗️ Architecture & Design

### Service Layer Design

**Separate Concerns Properly:**
```csharp
// Good: Separated concerns
public class SalesService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IInventoryService _inventory;
    private readonly ICustomerService _customer;

    public async Task<Result<SalesResult>> ProcessSaleAsync(SalesRequest request)
    {
        // Business logic only
        var validationResult = ValidateSale(request);
        if (validationResult.IsFailed) return validationResult;

        // Delegate to fiscal printer service
        return await _fiscalPrinter.ProcessTransactionAsync(request);
    }
}

// Better: Use dedicated fiscal transaction service
public class FiscalTransactionService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ITransactionValidator _validator;
    private readonly IAuditLogger _auditLogger;

    public async Task<Result<PrintResponse>> ProcessReceiptAsync(Receipt receipt)
    {
        // Pre-validation
        var validation = await _validator.ValidateReceiptAsync(receipt);
        if (validation.IsFailed) return Result.Fail(validation.Errors);

        // Audit logging
        await _auditLogger.LogTransactionAttemptAsync(receipt);

        // Process transaction
        var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None);

        // Post-processing
        await _auditLogger.LogTransactionResultAsync(receipt, result);
        
        return result;
    }
}
```

### Dependency Injection Best Practices

**Proper Service Registration:**
```csharp
// Program.cs - Proper service lifetimes
public static void ConfigureFiscalPrinterServices(this IServiceCollection services, IConfiguration configuration)
{
    // Fiscal printer services (Singleton for context, Scoped for operations)
    services.AddFisCatPrinter(
        fisCatUri: new Uri(configuration.GetConnectionString("FiscalPrinter") ?? "http://localhost:8080"),
        eventPublisherConfiguration: sp => obj => 
        {
            var eventAggregator = sp.GetService<IEventAggregator>();
            _ = Task.Run(() => eventAggregator?.PublishAsync(obj));
        }
    );

    // Business services (Scoped)
    services.AddScoped<IFiscalTransactionService, FiscalTransactionService>();
    services.AddScoped<ITransactionValidator, TransactionValidator>();
    services.AddScoped<ICashOperationsService, CashOperationsService>();

    // Utilities (Singleton)
    services.AddSingleton<ITransactionNumberGenerator, TransactionNumberGenerator>();
    services.AddSingleton<IReceiptFormatter, ReceiptFormatter>();

    // Configuration services (Singleton)
    services.AddSingleton<IConfigurationManager, ConfigurationManager>();
    
    // Health checks
    services.AddHealthChecks()
        .AddCheck<FiscalPrinterHealthCheck>("fiscal_printer");
}
```

### Error Handling Strategy

**Implement Comprehensive Error Handling:**
```csharp
public class RobustFiscalService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ILogger<RobustFiscalService> _logger;
    private readonly IRetryPolicy _retryPolicy;

    public async Task<Result<PrintResponse>> PrintReceiptWithRetryAsync(
        Receipt receipt, 
        CancellationToken cancellationToken)
    {
        return await _retryPolicy.ExecuteAsync(async () =>
        {
            try
            {
                // Pre-validation
                var validation = ValidateReceipt(receipt);
                if (validation.IsFailed)
                {
                    _logger.LogWarning("Receipt validation failed: {Errors}", validation.Errors);
                    return validation;
                }

                // Ensure printer is ready
                await EnsurePrinterReadyAsync(cancellationToken);

                // Print receipt
                var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);

                if (result.IsSuccess)
                {
                    _logger.LogInformation("Receipt printed successfully: {ReceiptNo}", result.Value.ReceiptNo);
                    return result;
                }

                // Handle specific errors
                return await HandlePrintingErrorAsync(result, receipt, cancellationToken);
            }
            catch (OperationCanceledException)
            {
                _logger.LogWarning("Receipt printing was cancelled");
                return Result.Fail("Operation was cancelled");
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Unexpected error during receipt printing");
                return Result.Fail($"Unexpected error: {ex.Message}");
            }
        });
    }

    private async Task<Result<PrintResponse>> HandlePrintingErrorAsync(
        Result<PrintResponse> result, 
        Receipt receipt, 
        CancellationToken cancellationToken)
    {
        // Handle retryable errors
        if (result.HasError<CommunicationTimeoutError>() || result.HasError<ConnectionRefusedError>())
        {
            _logger.LogWarning("Communication error, will retry: {Errors}", result.Errors);
            throw new TransientException("Communication error"); // Trigger retry
        }

        // Handle fiscal day issues
        if (result.HasError<FiscalDayNotOpenError>())
        {
            _logger.LogInformation("Fiscal day not open, attempting to open");
            var openResult = await TryOpenFiscalDayAsync(cancellationToken);
            if (openResult.IsSuccess)
            {
                throw new TransientException("Fiscal day opened, retry needed"); // Trigger retry
            }
        }

        // Non-retryable errors
        _logger.LogError("Non-retryable printing error: {Errors}", result.Errors);
        return result;
    }
}

// Custom exception for retry policy
public class TransientException : Exception
{
    public TransientException(string message) : base(message) { }
}
```

## 🔒 Security Best Practices

### Data Protection

**Secure Configuration Management:**
```csharp
public class SecureConfigurationService
{
    private readonly IDataProtectionProvider _dataProtection;
    private readonly IConfiguration _configuration;
    private readonly ILogger<SecureConfigurationService> _logger;

    public async Task<Result> StoreSecureConfigurationAsync(FiscalConfiguration config)
    {
        try
        {
            var protector = _dataProtection.CreateProtector("FiscalPrinter.Configuration");
            
            var secureConfig = new
            {
                PrinterEndpoint = protector.Protect(config.PrinterEndpoint),
                ApiKey = protector.Protect(config.ApiKey ?? ""),
                Settings = config.Settings // Non-sensitive settings
            };

            var json = JsonSerializer.Serialize(secureConfig);
            await File.WriteAllTextAsync("fiscal_config.json", json);
            
            _logger.LogInformation("Fiscal configuration stored securely");
            return Result.Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to store secure configuration");
            return Result.Fail($"Configuration storage failed: {ex.Message}");
        }
    }
}
```

**Access Control Implementation:**
```csharp
public class FiscalOperationAuthorizationService
{
    public async Task<bool> CanPerformOperationAsync(
        ClaimsPrincipal user, 
        FiscalOperation operation)
    {
        return operation switch
        {
            FiscalOperation.PrintReceipt => user.HasClaim("fiscal", "print_receipt"),
            FiscalOperation.OpenDay => user.HasClaim("fiscal", "open_day"),
            FiscalOperation.CloseDay => user.HasClaim("fiscal", "close_day"),
            FiscalOperation.CashOperations => user.HasClaim("fiscal", "cash_operations"),
            FiscalOperation.Configuration => user.HasClaim("fiscal", "configure"),
            _ => false
        };
    }
}

// Usage in controller or service
[Authorize]
public class FiscalOperationsController : ControllerBase
{
    [HttpPost("receipt")]
    public async Task<IActionResult> PrintReceipt([FromBody] Receipt receipt)
    {
        if (!await _authService.CanPerformOperationAsync(User, FiscalOperation.PrintReceipt))
        {
            return Forbid("Insufficient permissions for fiscal operations");
        }

        var result = await _fiscalService.PrintReceiptAsync(receipt);
        return result.IsSuccess ? Ok(result.Value) : BadRequest(result.Errors);
    }
}
```

### Audit Trail

**Comprehensive Audit Logging:**
```csharp
public class FiscalAuditLogger
{
    private readonly ILogger<FiscalAuditLogger> _logger;
    private readonly IAuditRepository _auditRepository;

    public async Task LogFiscalOperationAsync(
        string userId,
        FiscalOperation operation,
        object operationData,
        Result operationResult)
    {
        var auditEntry = new FiscalAuditEntry
        {
            UserId = userId,
            Operation = operation,
            OperationData = JsonSerializer.Serialize(operationData),
            Success = operationResult.IsSuccess,
            ErrorMessage = operationResult.IsFailed ? string.Join(", ", operationResult.Errors) : null,
            Timestamp = DateTime.UtcNow,
            IPAddress = GetClientIPAddress(),
            UserAgent = GetUserAgent()
        };

        await _auditRepository.SaveAuditEntryAsync(auditEntry);
        
        // Also log to structured logging
        _logger.LogInformation("Fiscal operation: {Operation} by {UserId} - {Result}",
            operation, userId, operationResult.IsSuccess ? "Success" : "Failed");
    }
}

public class FiscalAuditEntry
{
    public string UserId { get; set; } = "";
    public FiscalOperation Operation { get; set; }
    public string OperationData { get; set; } = "";
    public bool Success { get; set; }
    public string? ErrorMessage { get; set; }
    public DateTime Timestamp { get; set; }
    public string? IPAddress { get; set; }
    public string? UserAgent { get; set; }
}
```

## 🚀 Performance Optimization

### Connection Management

**Efficient HTTP Client Usage:**
```csharp
public class OptimizedFiscalPrinterClient
{
    private readonly HttpClient _httpClient;
    private readonly IMemoryCache _cache;
    
    public OptimizedFiscalPrinterClient(HttpClient httpClient, IMemoryCache cache)
    {
        _httpClient = httpClient;
        _cache = cache;
        
        // Configure for optimal performance
        _httpClient.Timeout = TimeSpan.FromSeconds(30);
        _httpClient.DefaultRequestHeaders.Add("Connection", "keep-alive");
        _httpClient.DefaultRequestHeaders.Add("Keep-Alive", "timeout=60");
    }

    public async Task<Result<T>> GetWithCacheAsync<T>(
        string endpoint, 
        TimeSpan cacheDuration,
        CancellationToken cancellationToken)
    {
        var cacheKey = $"fiscal_api_{endpoint}";
        
        if (_cache.TryGetValue(cacheKey, out T cachedValue))
        {
            return Result.Ok(cachedValue);
        }

        try
        {
            var response = await _httpClient.GetAsync(endpoint, cancellationToken);
            response.EnsureSuccessStatusCode();
            
            var content = await response.Content.ReadAsStringAsync(cancellationToken);
            var result = JsonSerializer.Deserialize<T>(content);
            
            _cache.Set(cacheKey, result, cacheDuration);
            return Result.Ok(result);
        }
        catch (Exception ex)
        {
            return Result.Fail($"HTTP request failed: {ex.Message}");
        }
    }
}
```

### Asynchronous Operations

**Proper Async/Await Usage:**
```csharp
public class PerformantFiscalService
{
    // Good: Proper async all the way
    public async Task<Result<List<PrintResponse>>> ProcessMultipleReceiptsAsync(
        List<Receipt> receipts,
        CancellationToken cancellationToken)
    {
        var results = new List<PrintResponse>();
        var errors = new List<string>();

        // Process receipts concurrently with semaphore for throttling
        using var semaphore = new SemaphoreSlim(3, 3); // Max 3 concurrent operations
        
        var tasks = receipts.Select(async receipt =>
        {
            await semaphore.WaitAsync(cancellationToken);
            try
            {
                var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
                return result;
            }
            finally
            {
                semaphore.Release();
            }
        });

        var allResults = await Task.WhenAll(tasks);
        
        foreach (var result in allResults)
        {
            if (result.IsSuccess)
                results.Add(result.Value);
            else
                errors.AddRange(result.Errors);
        }

        return errors.Any() ? Result.Fail(errors) : Result.Ok(results);
    }

    // Bad: Blocking async calls
    public Result<PrintResponse> ProcessReceiptBad(Receipt receipt)
    {
        // DON'T DO THIS - blocks thread pool
        var result = _fiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None).Result;
        return result;
    }
}
```

### Memory Management

**Efficient Resource Usage:**
```csharp
public class ResourceEfficientService : IDisposable
{
    private readonly Timer _cleanupTimer;
    private readonly ConcurrentDictionary<string, CachedItem> _cache;
    private bool _disposed = false;

    public ResourceEfficientService()
    {
        _cache = new ConcurrentDictionary<string, CachedItem>();
        _cleanupTimer = new Timer(CleanupExpiredItems, null, TimeSpan.FromMinutes(5), TimeSpan.FromMinutes(5));
    }

    private void CleanupExpiredItems(object? state)
    {
        var expiredKeys = _cache
            .Where(kvp => kvp.Value.ExpiresAt < DateTime.UtcNow)
            .Select(kvp => kvp.Key)
            .ToList();

        foreach (var key in expiredKeys)
        {
            _cache.TryRemove(key, out _);
        }
    }

    public void Dispose()
    {
        if (!_disposed)
        {
            _cleanupTimer?.Dispose();
            _cache.Clear();
            _disposed = true;
        }
    }
}
```

## 📊 Monitoring & Observability

### Health Checks

**Comprehensive Health Monitoring:**
```csharp
public class FiscalPrinterHealthCheck : IHealthCheck
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPrinterContext _printerContext;
    private readonly ILogger<FiscalPrinterHealthCheck> _logger;

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var data = new Dictionary<string, object>();
            
            // Check 1: Initialization status
            await _printerContext.UntilInitialized(cancellationToken);
            data["initialized"] = _printerContext.Initialized;
            
            // Check 2: Printer state
            data["state"] = _printerContext.State.ToString();
            
            // Check 3: Communication test
            var diagResult = await _fiscalPrinter.ReadDiagnAsync(cancellationToken);
            data["communication"] = diagResult.IsSuccess;
            
            // Check 4: Status details
            if (_printerContext.Status != null)
            {
                data["day_opened"] = _printerContext.Status.DayOpened;
                data["paper_error"] = _printerContext.Status.PaperError;
                data["cover_open"] = _printerContext.Status.PrinterCover;
            }

            // Determine overall health
            if (_printerContext.State == PrinterStatusType.Usable)
            {
                return HealthCheckResult.Healthy("Fiscal printer operational", data);
            }
            else if (_printerContext.State == PrinterStatusType.Warning)
            {
                return HealthCheckResult.Degraded($"Fiscal printer has warnings", data);
            }
            else
            {
                return HealthCheckResult.Unhealthy("Fiscal printer has errors", data);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Health check failed");
            return HealthCheckResult.Unhealthy("Fiscal printer health check failed", ex);
        }
    }
}

// Registration
services.AddHealthChecks()
    .AddCheck<FiscalPrinterHealthCheck>("fiscal_printer", tags: new[] { "critical" })
    .AddCheck<NetworkConnectivityHealthCheck>("fiscal_printer_network", tags: new[] { "network" });
```

### Telemetry and Metrics

**Application Insights Integration:**
```csharp
public class FiscalPrinterTelemetry
{
    private readonly TelemetryClient _telemetryClient;
    private readonly IMetrics _metrics;

    private readonly Counter<int> _receiptCounter;
    private readonly Histogram<double> _operationDuration;
    private readonly Counter<int> _errorCounter;

    public FiscalPrinterTelemetry(TelemetryClient telemetryClient, IMeterFactory meterFactory)
    {
        _telemetryClient = telemetryClient;
        var meter = meterFactory.Create("FiscalPrinter");
        
        _receiptCounter = meter.CreateCounter<int>("fiscal_receipts_total", "count", "Total receipts printed");
        _operationDuration = meter.CreateHistogram<double>("fiscal_operation_duration", "ms", "Operation duration");
        _errorCounter = meter.CreateCounter<int>("fiscal_errors_total", "count", "Total errors");
    }

    public void TrackReceiptPrinted(string receiptType, bool success, TimeSpan duration)
    {
        _receiptCounter.Add(1, new TagList { ["type"] = receiptType, ["success"] = success.ToString() });
        _operationDuration.Record(duration.TotalMilliseconds, new TagList { ["operation"] = "print_receipt" });
        
        if (!success)
        {
            _errorCounter.Add(1, new TagList { ["operation"] = "print_receipt" });
        }

        _telemetryClient.TrackEvent("ReceiptPrinted", new Dictionary<string, string>
        {
            ["ReceiptType"] = receiptType,
            ["Success"] = success.ToString(),
            ["Duration"] = duration.TotalMilliseconds.ToString("F2")
        });
    }

    public void TrackError(string operation, Exception exception)
    {
        _errorCounter.Add(1, new TagList { ["operation"] = operation });
        
        _telemetryClient.TrackException(exception, new Dictionary<string, string>
        {
            ["Operation"] = operation,
            ["ErrorType"] = exception.GetType().Name
        });
    }
}
```

## 🧪 Testing Strategies

### Unit Testing

**Comprehensive Test Coverage:**
```csharp
public class FiscalTransactionServiceTests
{
    private readonly Mock<IFiscalPrinterService> _mockFiscalPrinter;
    private readonly Mock<ITransactionValidator> _mockValidator;
    private readonly Mock<ILogger<FiscalTransactionService>> _mockLogger;
    private readonly FiscalTransactionService _service;

    public FiscalTransactionServiceTests()
    {
        _mockFiscalPrinter = new Mock<IFiscalPrinterService>();
        _mockValidator = new Mock<ITransactionValidator>();
        _mockLogger = new Mock<ILogger<FiscalTransactionService>>();
        
        _service = new FiscalTransactionService(_mockFiscalPrinter.Object, _mockValidator.Object, _mockLogger.Object);
    }

    [Fact]
    public async Task ProcessReceiptAsync_ValidReceipt_ReturnsSuccess()
    {
        // Arrange
        var receipt = CreateValidReceipt();
        var expectedResponse = new PrintResponse { ReceiptNo = "1234/56789", Success = true };
        
        _mockValidator.Setup(x => x.ValidateReceiptAsync(receipt))
            .ReturnsAsync(Result.Ok());
        
        _mockFiscalPrinter.Setup(x => x.PrintReceiptAsync(receipt, null, false, It.IsAny<CancellationToken>()))
            .ReturnsAsync(Result.Ok(expectedResponse));

        // Act
        var result = await _service.ProcessReceiptAsync(receipt);

        // Assert
        Assert.True(result.IsSuccess);
        Assert.Equal("1234/56789", result.Value.ReceiptNo);
        
        _mockValidator.Verify(x => x.ValidateReceiptAsync(receipt), Times.Once);
        _mockFiscalPrinter.Verify(x => x.PrintReceiptAsync(receipt, null, false, It.IsAny<CancellationToken>()), Times.Once);
    }

    [Fact]
    public async Task ProcessReceiptAsync_InvalidReceipt_ReturnsFailure()
    {
        // Arrange
        var receipt = CreateInvalidReceipt();
        var validationError = "Invalid receipt total";
        
        _mockValidator.Setup(x => x.ValidateReceiptAsync(receipt))
            .ReturnsAsync(Result.Fail(validationError));

        // Act
        var result = await _service.ProcessReceiptAsync(receipt);

        // Assert
        Assert.True(result.IsFailed);
        Assert.Contains(validationError, result.Errors);
        
        _mockFiscalPrinter.Verify(x => x.PrintReceiptAsync(It.IsAny<Receipt>(), null, false, It.IsAny<CancellationToken>()), Times.Never);
    }

    private Receipt CreateValidReceipt()
    {
        return new Receipt
        {
            Barcode = "TEST123",
            TotalAmount = 1000m,
            Items = [new Receipt.Item { ShortName = "Test", GrossValue = 1000m, VatCode = "A" }],
            Payments = [new Receipt.Payment { Amount = 1000m, PaidMode = PaidMode.LocalCash }]
        };
    }
}
```

### Integration Testing

**End-to-End Testing:**
```csharp
public class FiscalPrinterIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;

    public FiscalPrinterIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task PrintReceipt_EndToEnd_Success()
    {
        // Arrange
        var receipt = new Receipt
        {
            Barcode = $"TEST{DateTime.Now:yyyyMMddHHmmss}",
            TotalAmount = 500m,
            Items = [new Receipt.Item 
            { 
                ShortName = "Integration Test Item", 
                GrossValue = 500m, 
                VatCode = "A",
                Quantity = 1,
                GrossPrice = 500m,
                SalesUnitTypeCode = "PCS"
            }],
            Payments = [new Receipt.Payment { Amount = 500m, PaidMode = PaidMode.LocalCash }]
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/fiscal/receipt", receipt);

        // Assert
        response.EnsureSuccessStatusCode();
        var result = await response.Content.ReadFromJsonAsync<PrintResponse>();
        Assert.NotNull(result);
        Assert.NotEmpty(result.ReceiptNo);
    }
}
```

## 🚢 Deployment Best Practices

### Environment Configuration

**Environment-Specific Settings:**
```json
{
  "FiscalPrinter": {
    "Development": {
      "PrinterEndpoint": "http://localhost:8080",
      "RetryAttempts": 3,
      "TimeoutSeconds": 30,
      "EnableDetailedLogging": true
    },
    "Production": {
      "PrinterEndpoint": "http://fiscal-printer.internal:8080",
      "RetryAttempts": 5,
      "TimeoutSeconds": 60,
      "EnableDetailedLogging": false
    }
  }
}
```

### Deployment Checklist

**Pre-Deployment Verification:**
```csharp
public class DeploymentValidator
{
    public async Task<ValidationReport> ValidateDeploymentAsync()
    {
        var report = new ValidationReport();
        
        // Check 1: Configuration validation
        report.ConfigurationValid = ValidateConfiguration();
        
        // Check 2: Network connectivity
        report.NetworkConnectivityValid = await ValidateNetworkConnectivityAsync();
        
        // Check 3: Health checks
        report.HealthChecksValid = await ValidateHealthChecksAsync();
        
        // Check 4: Permissions
        report.PermissionsValid = ValidatePermissions();
        
        // Check 5: Logging configuration
        report.LoggingValid = ValidateLogging();
        
        return report;
    }
}
```

## 📋 Operational Excellence

### Backup and Recovery

**Configuration Backup Strategy:**
```csharp
public class ConfigurationBackupService
{
    public async Task<Result> CreateScheduledBackupAsync()
    {
        try
        {
            var timestamp = DateTime.UtcNow.ToString("yyyyMMdd_HHmmss");
            var backupPath = $"fiscal_backup_{timestamp}.json";
            
            var configuration = await ReadCompleteConfigurationAsync();
            var backupData = new
            {
                Timestamp = DateTime.UtcNow,
                Configuration = configuration,
                Checksum = CalculateChecksum(configuration)
            };
            
            var json = JsonSerializer.Serialize(backupData, new JsonSerializerOptions { WriteIndented = true });
            await File.WriteAllTextAsync(backupPath, json);
            
            // Store in multiple locations
            await UploadToCloudStorageAsync(backupPath, json);
            await StoreInDatabaseAsync(backupData);
            
            return Result.Ok();
        }
        catch (Exception ex)
        {
            return Result.Fail($"Backup failed: {ex.Message}");
        }
    }
}
```

### Monitoring Alerts

**Proactive Alert Configuration:**
```csharp
public class AlertingService
{
    public async Task SetupFiscalPrinterAlertsAsync()
    {
        // Critical alerts
        await SetupAlert("FiscalPrinterDown", 
            condition: "fiscal_printer_health == 'Unhealthy'",
            severity: AlertSeverity.Critical,
            notification: NotificationChannel.SMS | NotificationChannel.Email);

        // Warning alerts
        await SetupAlert("FiscalPrinterWarning",
            condition: "fiscal_printer_health == 'Degraded'",
            severity: AlertSeverity.Warning,
            notification: NotificationChannel.Email);

        // Performance alerts
        await SetupAlert("SlowFiscalOperations",
            condition: "avg(fiscal_operation_duration) > 5000", // 5 seconds
            severity: AlertSeverity.Warning,
            notification: NotificationChannel.Email);

        // Business rule alerts
        await SetupAlert("DayNotClosed",
            condition: "fiscal_day_open_hours > 20",
            severity: AlertSeverity.Warning,
            notification: NotificationChannel.Email);
    }
}
```

### Documentation Standards

**Code Documentation:**
```csharp
/// <summary>
/// Processes a fiscal receipt with comprehensive validation and error handling.
/// </summary>
/// <param name="receipt">The receipt to be processed. Must contain valid items and payments.</param>
/// <param name="cancellationToken">Cancellation token for the async operation.</param>
/// <returns>
/// A Result containing the PrintResponse on success, or error details on failure.
/// Common errors include printer hardware issues, validation failures, and network problems.
/// </returns>
/// <example>
/// <code>
/// var receipt = new Receipt 
/// { 
///     Barcode = "EXAMPLE123",
///     TotalAmount = 100m,
///     Items = [new Receipt.Item { ShortName = "Product", GrossValue = 100m, VatCode = "A" }],
///     Payments = [new Receipt.Payment { Amount = 100m, PaidMode = PaidMode.LocalCash }]
/// };
/// 
/// var result = await ProcessReceiptAsync(receipt, CancellationToken.None);
/// if (result.IsSuccess)
/// {
///     Console.WriteLine($"Receipt printed: {result.Value.ReceiptNo}");
/// }
/// </code>
/// </example>
public async Task<Result<PrintResponse>> ProcessReceiptAsync(
    Receipt receipt, 
    CancellationToken cancellationToken)
{
    // Implementation...
}
```

## 📈 Continuous Improvement

### Performance Monitoring

**Key Performance Indicators:**
- Receipt printing time (target: < 2 seconds)
- Error rate (target: < 1%)
- System availability (target: 99.9%)
- End-of-day closure time (target: < 30 seconds)

### Regular Review Process

1. **Weekly**: Review error logs and performance metrics
2. **Monthly**: Analyze usage patterns and capacity planning
3. **Quarterly**: Review security and compliance requirements
4. **Annually**: Update disaster recovery and business continuity plans

### Team Training

**Essential Training Topics:**
- Fiscal printer operation fundamentals
- Error diagnosis and resolution
- Security best practices
- Compliance requirements
- Emergency procedures

## Related Topics

- **[Troubleshooting Guide](Troubleshooting-Guide.md)** - Comprehensive problem resolution
- **[Error Handling](Error-Handling.md)** - Error management strategies
- **[System Configuration](../Configuration/System-Configuration.md)** - Proper configuration setup
- **[Security Guidelines](../Security/Security-Guidelines.md)** - Security implementation details
