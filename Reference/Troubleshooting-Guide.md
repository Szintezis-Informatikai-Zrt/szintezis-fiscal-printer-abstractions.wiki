# Troubleshooting Guide

This comprehensive guide helps you diagnose and resolve common issues with the CronisNext Fiscal Printer Library, providing step-by-step solutions and diagnostic procedures.

## 🚨 Common Issues & Solutions

### Hardware Connection Issues

#### Problem: "Connection refused to printer endpoint"
**Symptoms:**
- Cannot connect to fiscal printer
- Connection timeout errors
- `ConnectionRefusedError` in logs

**Solutions:**
1. **Verify printer service is running**
   ```bash
   # Check if FisCat service is running on target machine
   netstat -an | findstr :8080
   ```

2. **Check network connectivity**
   ```bash
   ping <printer-ip>
   telnet <printer-ip> 8080
   ```

3. **Verify configuration**
   ```csharp
   // Ensure correct printer URI in configuration
   services.AddFisCatPrinter(
       fisCatUri: new Uri("http://192.168.1.100:8080"), // Correct IP and port
       eventPublisherConfiguration: sp => obj => { }
   );
   ```

4. **Check firewall settings**
   - Windows Firewall may block connection
   - Corporate firewalls may block HTTP traffic
   - Ensure port 8080 is open

5. **Restart fiscal printer service**
   ```bash
   # On printer machine
   net stop "FisCat Service"
   net start "FisCat Service"
   ```

#### Problem: "Request timeout"
**Symptoms:**
- Operations start but never complete
- `CommunicationTimeoutError` in logs
- Long delays before failure

**Solutions:**
1. **Increase timeout values**
   ```csharp
   builder.Services.Configure<HttpClientOptions>(options =>
   {
       options.Timeout = TimeSpan.FromSeconds(60); // Increase from default 30s
   });
   ```

2. **Check network latency**
   ```bash
   ping -t <printer-ip>  # Check for packet loss
   ```

3. **Verify printer is not busy**
   - Check if another application is using the printer
   - Wait for current operations to complete

### Printer Hardware Issues

#### Problem: "Printer cover is open"
**Symptoms:**
- `PrinterCoverOpenError` in operations
- Status shows `PrinterCover = true`
- Cannot print any documents

**Solutions:**
1. **Physical check**
   - Physically verify printer cover is closed
   - Check for obstructions preventing closure
   - Clean cover sensor area

2. **Sensor validation**
   ```csharp
   // Check current printer status
   var statusResult = await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
   if (statusResult.IsSuccess)
   {
       var status = _printerContext.Status;
       if (status?.PrinterCover == true)
       {
           // Cover is actually open or sensor malfunction
       }
   }
   ```

3. **Hardware malfunction**
   - If cover is physically closed but error persists
   - Contact technical support for sensor replacement

#### Problem: "Paper error detected"
**Symptoms:**
- `PaperError` in operations
- Status shows `PaperError = true`
- Printing stops mid-operation

**Solutions:**
1. **Check paper supply**
   - Verify paper roll is installed
   - Ensure paper is not empty
   - Check paper is properly threaded

2. **Clear paper jams**
   - Open printer and remove jammed paper
   - Ensure paper feeds smoothly
   - Check for paper debris

3. **Verify paper sensor**
   ```csharp
   public async Task<bool> CheckPaperStatusAsync()
   {
       await _fiscalPrinter.RefreshStatusAsync(CancellationToken.None);
       return _printerContext.Status?.PaperError != true;
   }
   ```

4. **Paper quality issues**
   - Use only approved thermal paper
   - Check paper width matches printer requirements
   - Avoid damaged or curled paper

#### Problem: "Printing mechanism failure"
**Symptoms:**
- `PrintingMechanismError` in operations
- Mechanical noises from printer
- No output despite successful operations

**Solutions:**
1. **Power cycle printer**
   ```csharp
   // Power off printer for 30 seconds, then restart
   // Wait for initialization
   await _printerContext.UntilInitialized(cancellationToken);
   ```

2. **Check print head**
   - Clean print head with approved cleaning solution
   - Check for debris or damage
   - Verify print head is properly seated

3. **Contact technical support**
   - Mechanical failures usually require professional service
   - Do not attempt to disassemble printer

### Fiscal Day Issues

#### Problem: "Sales over 24 hours - day must be closed"
**Symptoms:**
- `SalesOver24HoursError` in operations
- Status shows `SalesOver24Hours = true`
- Cannot process new transactions

**Solutions:**
1. **Immediate Z-report printing**
   ```csharp
   public async Task<Result> ForceEndOfDayAsync(CancellationToken cancellationToken)
   {
       var result = await _fiscalPrinter.PrintCloseDayAsync(cancellationToken);
       if (result.IsSuccess)
       {
           // Day closed successfully, can now open new day
           return await OpenNewFiscalDayAsync(cancellationToken);
       }
       return result;
   }
   ```

2. **Review daily closure procedures**
   - Implement automated end-of-day procedures
   - Set up alerts before 24-hour limit
   - Train staff on daily closure requirements

3. **Automated closure scheduling**
   ```csharp
   public class AutomaticClosureService : BackgroundService
   {
       protected override async Task ExecuteAsync(CancellationToken stoppingToken)
       {
           while (!stoppingToken.IsCancellationRequested)
           {
               var now = DateTime.Now;
               var closureTime = new DateTime(now.Year, now.Month, now.Day, 23, 30, 0); // 11:30 PM
               
               if (now >= closureTime && _printerContext.Status?.DayOpened == true)
               {
                   await _fiscalPrinter.PrintCloseDayAsync(stoppingToken);
               }
               
               await Task.Delay(TimeSpan.FromMinutes(30), stoppingToken);
           }
       }
   }
   ```

#### Problem: "Fiscal day not open"
**Symptoms:**
- `FiscalDayNotOpenError` in operations
- Status shows `DayOpened = false`
- Cannot process sales transactions

**Solutions:**
1. **Open day with pay-in**
   ```csharp
   public async Task<Result> OpenFiscalDayAsync(
       decimal openingAmount,
       CancellationToken cancellationToken)
   {
       var tenders = new List<Tender>
       {
           new Tender { PaidMode = PaidMode.LocalCash, Amount = openingAmount }
       };
       
       return await _fiscalPrinter.PayInReceiptAsync(
           tenders, "Day opening", cancellationToken);
   }
   ```

2. **Verify printer date/time**
   - Check if printer system time is correct
   - Synchronize with system time if needed

3. **Check for system clock issues**
   - Ensure application server time is correct
   - Check for timezone mismatches

### Transaction Errors

#### Problem: "Receipt number error"
**Symptoms:**
- `ReceiptNumberError` in operations
- Invalid receipt number format
- Duplicate receipt numbers

**Solutions:**
1. **Verify receipt number format**
   ```csharp
   public bool ValidateReceiptNumber(string receiptNumber)
   {
       // Expected format: CCCC/RRRRR (closure/receipt)
       var pattern = @"^\d{4}/\d{5}$";
       return Regex.IsMatch(receiptNumber, pattern);
   }
   ```

2. **Check for duplicate receipt numbers**
   - Receipt numbers are generated automatically
   - Do not manually set receipt numbers
   - Ensure sequential numbering

3. **Review transaction logging**
   ```csharp
   public async Task<Result<string>> ReadReceiptSafelyAsync(
       string receiptNumber,
       CancellationToken cancellationToken)
   {
       if (!ValidateReceiptNumber(receiptNumber))
       {
           return Result.Fail("Invalid receipt number format");
       }
       
       var parts = receiptNumber.Split('/');
       var closureNumber = int.Parse(parts[0]);
       var receiptNum = int.Parse(parts[1]);
       
       return await _fiscalPrinter.ReadReceiptAsync(
           ReceiptModes.SaleReceipt, closureNumber, receiptNum, cancellationToken);
   }
   ```

#### Problem: "Drawer content mismatch"
**Symptoms:**
- `DrawerContentError` in operations
- Cash amounts don't balance
- Discrepancies in cash reporting

**Solutions:**
1. **Perform manual cash count**
   ```csharp
   public async Task<Result<ReconciliationReport>> ReconcileCashDrawerAsync(
       decimal physicalCashCount,
       CancellationToken cancellationToken)
   {
       var xDataResult = await _fiscalPrinter.ReadXDataAsync(cancellationToken);
       if (xDataResult.IsFailed) return Result.Fail(xDataResult.Errors);
       
       var systemCash = xDataResult.Value
           .Where(p => p.PaidMode == PaidMode.LocalCash)
           .Sum(p => p.Amount);
       
       var difference = physicalCashCount - systemCash;
       
       return Result.Ok(new ReconciliationReport
       {
           PhysicalCount = physicalCashCount,
           SystemAmount = systemCash,
           Difference = difference,
           RequiresAdjustment = Math.Abs(difference) > 0.01m
       });
   }
   ```

2. **Identify discrepancy source**
   - Review recent cash operations
   - Check for unreported cash movements
   - Verify all transactions were properly recorded

3. **Adjust with pay-in/pay-out if needed**
   ```csharp
   public async Task<Result> AdjustCashDrawerAsync(
       decimal adjustmentAmount,
       string reason,
       CancellationToken cancellationToken)
   {
       var tenders = new List<Tender>
       {
           new Tender { PaidMode = PaidMode.LocalCash, Amount = Math.Abs(adjustmentAmount) }
       };
       
       if (adjustmentAmount > 0)
       {
           return await _fiscalPrinter.PayInReceiptAsync(tenders, reason, cancellationToken);
       }
       else
       {
           return await _fiscalPrinter.PayOutReceiptAsync(tenders, reason, cancellationToken);
       }
   }
   ```

## 🔍 Diagnostic Commands

### Basic Connectivity Tests

```csharp
public class FiscalPrinterDiagnostics
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPrinterContext _printerContext;

    public async Task<DiagnosticResults> RunCompleteDiagnosticsAsync(
        CancellationToken cancellationToken)
    {
        var results = new DiagnosticResults();
        
        // Test 1: Basic connectivity
        results.ConnectivityTest = await TestConnectivityAsync(cancellationToken);
        
        // Test 2: Status refresh
        results.StatusTest = await TestStatusRefreshAsync(cancellationToken);
        
        // Test 3: Configuration reading
        results.ConfigurationTest = await TestConfigurationReadingAsync(cancellationToken);
        
        // Test 4: Basic operation
        results.OperationTest = await TestBasicOperationAsync(cancellationToken);
        
        return results;
    }

    private async Task<TestResult> TestConnectivityAsync(CancellationToken cancellationToken)
    {
        try
        {
            var diagResult = await _fiscalPrinter.ReadDiagnAsync(cancellationToken);
            return new TestResult
            {
                Passed = diagResult.IsSuccess,
                Message = diagResult.IsSuccess ? "Connectivity OK" : $"Failed: {diagResult.Errors}",
                Details = diagResult.IsSuccess ? diagResult.Value : null
            };
        }
        catch (Exception ex)
        {
            return new TestResult
            {
                Passed = false,
                Message = $"Connectivity failed: {ex.Message}",
                Exception = ex
            };
        }
    }

    private async Task<TestResult> TestStatusRefreshAsync(CancellationToken cancellationToken)
    {
        try
        {
            var statusResult = await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
            return new TestResult
            {
                Passed = statusResult.IsSuccess,
                Message = statusResult.IsSuccess ? "Status refresh OK" : $"Failed: {statusResult.Errors}",
                Details = _printerContext.Status?.ToString()
            };
        }
        catch (Exception ex)
        {
            return new TestResult
            {
                Passed = false,
                Message = $"Status refresh failed: {ex.Message}",
                Exception = ex
            };
        }
    }

    private async Task<TestResult> TestConfigurationReadingAsync(CancellationToken cancellationToken)
    {
        try
        {
            var tasks = new[]
            {
                _fiscalPrinter.ReadEuroRateAsync(cancellationToken),
                _fiscalPrinter.ReadCustomPaymentNameAsync(cancellationToken),
                _fiscalPrinter.ReadSubTotalLimitAsync(cancellationToken)
            };

            await Task.WhenAll(tasks);

            var allSucceeded = tasks.All(t => t.Result.IsSuccess);
            return new TestResult
            {
                Passed = allSucceeded,
                Message = allSucceeded ? "Configuration reading OK" : "Some configuration reads failed",
                Details = $"Euro rate: {tasks[0].Result.IsSuccess}, " +
                         $"Custom payments: {tasks[1].Result.IsSuccess}, " +
                         $"Subtotal limit: {tasks[2].Result.IsSuccess}"
            };
        }
        catch (Exception ex)
        {
            return new TestResult
            {
                Passed = false,
                Message = $"Configuration reading failed: {ex.Message}",
                Exception = ex
            };
        }
    }

    private async Task<TestResult> TestBasicOperationAsync(CancellationToken cancellationToken)
    {
        try
        {
            // Test reading X-data (non-destructive operation)
            var xDataResult = await _fiscalPrinter.ReadXDataAsync(cancellationToken);
            return new TestResult
            {
                Passed = xDataResult.IsSuccess,
                Message = xDataResult.IsSuccess ? "Basic operation OK" : $"Failed: {xDataResult.Errors}",
                Details = xDataResult.IsSuccess ? $"Found {xDataResult.Value.Count} payment methods" : null
            };
        }
        catch (Exception ex)
        {
            return new TestResult
            {
                Passed = false,
                Message = $"Basic operation failed: {ex.Message}",
                Exception = ex
            };
        }
    }
}

public class DiagnosticResults
{
    public TestResult ConnectivityTest { get; set; } = new();
    public TestResult StatusTest { get; set; } = new();
    public TestResult ConfigurationTest { get; set; } = new();
    public TestResult OperationTest { get; set; } = new();
    
    public bool AllTestsPassed => new[] { ConnectivityTest, StatusTest, ConfigurationTest, OperationTest }
        .All(t => t.Passed);
}

public class TestResult
{
    public bool Passed { get; set; }
    public string Message { get; set; } = "";
    public string? Details { get; set; }
    public Exception? Exception { get; set; }
}
```

### Network Diagnostics

```csharp
public class NetworkDiagnostics
{
    public async Task<NetworkTestResult> TestNetworkConnectivityAsync(
        string printerHost,
        int printerPort = 8080)
    {
        var result = new NetworkTestResult { Host = printerHost, Port = printerPort };
        
        try
        {
            // Test 1: Ping test
            using var ping = new Ping();
            var pingReply = await ping.SendPingAsync(printerHost, 5000);
            result.PingSucceeded = pingReply.Status == IPStatus.Success;
            result.PingTime = pingReply.RoundtripTime;

            // Test 2: Port connectivity
            using var tcpClient = new TcpClient();
            var connectTask = tcpClient.ConnectAsync(printerHost, printerPort);
            var timeoutTask = Task.Delay(TimeSpan.FromSeconds(10));
            
            var completedTask = await Task.WhenAny(connectTask, timeoutTask);
            if (completedTask == connectTask && tcpClient.Connected)
            {
                result.PortConnectable = true;
                result.ConnectionTime = DateTime.UtcNow;
            }

            // Test 3: HTTP endpoint test
            using var httpClient = new HttpClient();
            httpClient.Timeout = TimeSpan.FromSeconds(10);
            
            try
            {
                var response = await httpClient.GetAsync($"http://{printerHost}:{printerPort}/");
                result.HttpEndpointResponds = response.IsSuccessStatusCode;
                result.HttpStatusCode = response.StatusCode;
            }
            catch (HttpRequestException)
            {
                result.HttpEndpointResponds = false;
            }

        }
        catch (Exception ex)
        {
            result.Exception = ex;
        }

        return result;
    }
}

public class NetworkTestResult
{
    public string Host { get; set; } = "";
    public int Port { get; set; }
    public bool PingSucceeded { get; set; }
    public long PingTime { get; set; }
    public bool PortConnectable { get; set; }
    public DateTime? ConnectionTime { get; set; }
    public bool HttpEndpointResponds { get; set; }
    public HttpStatusCode? HttpStatusCode { get; set; }
    public Exception? Exception { get; set; }
    
    public bool AllTestsPassed => PingSucceeded && PortConnectable && HttpEndpointResponds;
}
```

## 🔧 System Configuration Verification

### Configuration Validation

```csharp
public class ConfigurationValidator
{
    public async Task<ConfigurationValidationResult> ValidateCompleteSetupAsync(
        CancellationToken cancellationToken)
    {
        var result = new ConfigurationValidationResult();
        
        // Validate printer connectivity
        var diagnostics = new FiscalPrinterDiagnostics(_fiscalPrinter, _printerContext);
        var diagnosticResults = await diagnostics.RunCompleteDiagnosticsAsync(cancellationToken);
        result.ConnectivityValid = diagnosticResults.AllTestsPassed;
        
        // Validate transaction limits
        result.TransactionLimitsValid = await ValidateTransactionLimitsAsync(cancellationToken);
        
        // Validate currency configuration
        result.CurrencyConfigValid = await ValidateCurrencyConfigurationAsync(cancellationToken);
        
        // Validate payment methods
        result.PaymentMethodsValid = await ValidatePaymentMethodsAsync(cancellationToken);
        
        return result;
    }

    private async Task<bool> ValidateTransactionLimitsAsync(CancellationToken cancellationToken)
    {
        try
        {
            var receiptLimitResult = await _fiscalPrinter.ReadSubTotalLimitAsync(cancellationToken);
            var invoiceLimitResult = await _fiscalPrinter.ReadInvoiceSubTotalLimitAsync(cancellationToken);
            
            return receiptLimitResult.IsSuccess && receiptLimitResult.Value > 0 &&
                   invoiceLimitResult.IsSuccess && invoiceLimitResult.Value > 0;
        }
        catch
        {
            return false;
        }
    }

    private async Task<bool> ValidateCurrencyConfigurationAsync(CancellationToken cancellationToken)
    {
        try
        {
            var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
            return euroRateResult.IsSuccess && euroRateResult.Value > 0;
        }
        catch
        {
            return false;
        }
    }

    private async Task<bool> ValidatePaymentMethodsAsync(CancellationToken cancellationToken)
    {
        try
        {
            var customPaymentsResult = await _fiscalPrinter.ReadCustomPaymentNameAsync(cancellationToken);
            if (customPaymentsResult.IsSuccess && customPaymentsResult.Value.Any())
            {
                // First payment must be "AFR"
                return customPaymentsResult.Value[0] == "AFR";
            }
            return true; // No custom payments configured is valid
        }
        catch
        {
            return false;
        }
    }
}

public class ConfigurationValidationResult
{
    public bool ConnectivityValid { get; set; }
    public bool TransactionLimitsValid { get; set; }
    public bool CurrencyConfigValid { get; set; }
    public bool PaymentMethodsValid { get; set; }
    
    public bool AllValid => ConnectivityValid && TransactionLimitsValid && 
                           CurrencyConfigValid && PaymentMethodsValid;
}
```

## 📱 Integration-Specific Issues

### Blazor-Specific Issues

#### Problem: SignalR connection failures
**Solutions:**
```csharp
// Implement reconnection logic
public class ResilientSignalRConnection
{
    private HubConnection? _connection;
    private readonly ILogger _logger;

    public async Task StartWithRetryAsync(int maxRetries = 5)
    {
        for (int i = 0; i < maxRetries; i++)
        {
            try
            {
                _connection = new HubConnectionBuilder()
                    .WithUrl("/fiscalprinter-hub")
                    .WithAutomaticReconnect(new[] { TimeSpan.Zero, TimeSpan.FromSeconds(2), TimeSpan.FromSeconds(10) })
                    .Build();

                await _connection.StartAsync();
                _logger.LogInformation("SignalR connected successfully");
                return;
            }
            catch (Exception ex)
            {
                _logger.LogWarning($"SignalR connection attempt {i + 1} failed: {ex.Message}");
                if (i == maxRetries - 1) throw;
                await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, i)));
            }
        }
    }
}
```

### MAUI-Specific Issues

#### Problem: Platform-specific compilation errors
**Solutions:**
```csharp
// Use conditional compilation for platform-specific code
#if ANDROID
    // Android-specific implementation
#elif IOS
    // iOS-specific implementation
#elif WINDOWS
    // Windows-specific implementation
#endif
```

## 📊 Performance Issues

### Slow Response Times

**Symptoms:**
- Operations take longer than expected
- Timeouts in user interface
- Poor user experience

**Solutions:**
1. **Implement connection pooling**
   ```csharp
   services.Configure<HttpClientFactoryOptions>(options =>
   {
       options.HttpClientActions.Add(client =>
       {
           client.Timeout = TimeSpan.FromSeconds(30);
       });
   });
   ```

2. **Use async operations properly**
   ```csharp
   // Good: Proper async usage
   public async Task<Result> ProcessReceiptAsync()
   {
       var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
       return result;
   }

   // Bad: Blocking async calls
   public Result ProcessReceiptBad()
   {
       var result = _fiscalPrinter.PrintReceiptAsync(receipt, null, false, CancellationToken.None).Result;
       return result;
   }
   ```

3. **Cache frequently accessed data**
   ```csharp
   public class CachedConfigurationService
   {
       private readonly IMemoryCache _cache;
       
       public async Task<decimal> GetEuroRateAsync()
       {
           if (_cache.TryGetValue("euro_rate", out decimal rate))
               return rate;
               
           var result = await _fiscalPrinter.ReadEuroRateAsync(CancellationToken.None);
           if (result.IsSuccess)
           {
               _cache.Set("euro_rate", result.Value, TimeSpan.FromMinutes(5));
               return result.Value;
           }
           
           return 0;
       }
   }
   ```

## 📞 When to Contact Support

### Technical Support Scenarios

Contact technical support when you encounter:

1. **Hardware Failures**
   - Printing mechanism errors that persist after power cycling
   - Sensor malfunctions (cover, paper sensors)
   - Physical damage to printer components

2. **Firmware Issues**
   - Printer responds but gives unexpected results
   - Firmware corruption symptoms
   - Need for firmware updates

3. **Configuration Problems**
   - Unable to configure printer despite following documentation
   - Regulatory compliance questions
   - Custom integration requirements

### Information to Provide

When contacting support, include:

```csharp
public class SupportInformation
{
    public string PrinterModel { get; set; }
    public string FirmwareVersion { get; set; }
    public string LibraryVersion { get; set; }
    public string ApplicationFramework { get; set; } // Blazor, MAUI, etc.
    public List<string> RecentErrors { get; set; }
    public string NetworkConfiguration { get; set; }
    public DiagnosticResults DiagnosticResults { get; set; }
}

// Generate support information
public async Task<SupportInformation> GenerateSupportInfoAsync()
{
    var diagnostics = new FiscalPrinterDiagnostics(_fiscalPrinter, _printerContext);
    var diagnosticResults = await diagnostics.RunCompleteDiagnosticsAsync(CancellationToken.None);
    
    return new SupportInformation
    {
        PrinterModel = "FisCat Printer", // Get from printer diagnostics
        FirmwareVersion = "1.0.0", // Extract from diagnostic data
        LibraryVersion = Assembly.GetAssembly(typeof(IFiscalPrinterService))?.GetName().Version?.ToString(),
        ApplicationFramework = "Blazor Server/.NET 9",
        RecentErrors = GetRecentErrors(),
        NetworkConfiguration = GetNetworkConfig(),
        DiagnosticResults = diagnosticResults
    };
}
```

## 🏁 Best Practices for Prevention

### Proactive Monitoring

1. **Implement health checks**
   ```csharp
   public class FiscalPrinterHealthCheck : IHealthCheck
   {
       public async Task<HealthCheckResult> CheckHealthAsync(
           HealthCheckContext context,
           CancellationToken cancellationToken = default)
       {
           try
           {
               await _printerContext.UntilInitialized(cancellationToken);
               
               if (_printerContext.State == PrinterStatusType.Usable)
                   return HealthCheckResult.Healthy("Fiscal printer operational");
               else
                   return HealthCheckResult.Degraded($"Fiscal printer status: {_printerContext.State}");
           }
           catch (Exception ex)
           {
               return HealthCheckResult.Unhealthy("Fiscal printer not accessible", ex);
           }
       }
   }
   ```

2. **Set up automated alerts**
3. **Regular configuration backups**
4. **Scheduled maintenance windows**
5. **Staff training on common procedures**

## Related Topics

- **[Error Handling](Error-Handling.md)** - Comprehensive error management strategies
- **[Best Practices](Best-Practices.md)** - Operational excellence guidelines
- **[System Configuration](../Configuration/System-Configuration.md)** - Proper configuration setup
- **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Real-time monitoring implementation
