# Cash Operations

Cash operations manage the **cash drawer** and handle non-sales monetary transactions essential for daily cash management, fiscal day operations, and drawer reconciliation.

## Cash Operations Overview

Cash operations are fundamental to fiscal printer functionality, controlling the cash drawer state and enabling proper fiscal day management:

```mermaid
graph TD
    A[Cash Operations] → B[Pay-In Operations]
    A → C[Pay-Out Operations]
    A → D[Drawer Reading]
    
    B → E[Day Opening]
    B → F[Cash Deposits]
    B → G[Change Fund Addition]
    
    C → H[Cash Removal]
    C → I[Bank Deposits]
    C → J[Petty Cash Withdrawal]
    
    D → K[X-Data Reading]
    D → L[Drawer Reconciliation]
```

### Operation Categories

| Operation Type | Purpose | Cash Drawer Impact | Fiscal Day Effect |
|----------------|---------|-------------------|-------------------|
| **Pay-In** | Add cash to drawer | Increases balance | Can open fiscal day |
| **Pay-Out** | Remove cash from drawer | Decreases balance | Requires open day |
| **X-Data Reading** | Check drawer contents | No impact | Information only |

## Pay-In Operations

**Pay-in operations** add cash to the drawer and are essential for opening fiscal days and managing cash flow:

### Pay-In Structure

```csharp
public class PayInOperation
{
    public List<Tender> Tenders { get; set; }          // Payment methods and amounts
    public string Note { get; set; }                   // Description/reason for operation
    public DateTime Timestamp { get; set; }            // When operation occurred
    public string OperatorId { get; set; }             // Who performed the operation
}

public class Tender
{
    public PaidMode PaidMode { get; set; }              // Payment method type
    public decimal Amount { get; set; }                 // Amount being added
}
```

### Day Opening with Pay-In

The most common pay-in operation is **opening the fiscal day**:

```csharp
public class FiscalDayManager
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPrinterContext _printerContext;
    private readonly ILogger<FiscalDayManager> _logger;

    public async Task<Result<string>> OpenFiscalDayAsync(
        decimal openingAmount,
        string cashierName,
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Opening fiscal day with amount: {Amount} by {Cashier}", 
                openingAmount, cashierName);

            // Check if day is already open
            if (_printerContext.Status?.DayOpened == true)
            {
                return Result.Fail("Fiscal day is already open");
            }

            // Prepare opening tenders
            var tenders = new List<Tender>
            {
                new Tender 
                { 
                    PaidMode = PaidMode.LocalCash, 
                    Amount = openingAmount 
                }
            };

            // Perform pay-in operation (automatically opens day)
            var result = await _fiscalPrinter.PayInReceiptAsync(
                tenders, 
                $"Day opening by {cashierName}", 
                cancellationToken);

            if (result.IsSuccess)
            {
                _logger.LogInformation("Fiscal day opened successfully: {ReceiptNo}", result.Value);
                return Result.Ok(result.Value);
            }
            else
            {
                _logger.LogError("Failed to open fiscal day: {Errors}", 
                    string.Join(", ", result.Errors));
                return Result.Fail(result.Errors);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during fiscal day opening");
            return Result.Fail($"Day opening failed: {ex.Message}");
        }
    }
}
```

### Multi-Currency Pay-In

Pay-in operations can handle multiple currencies simultaneously:

```csharp
public async Task<Result<string>> AddMultiCurrencyCashAsync(
    decimal localCashAmount,
    decimal euroAmount,
    decimal usdAmount,
    string reason,
    CancellationToken cancellationToken)
{
    var tenders = new List<Tender>();

    // Add local currency
    if (localCashAmount > 0)
    {
        tenders.Add(new Tender 
        { 
            PaidMode = PaidMode.LocalCash, 
            Amount = localCashAmount 
        });
    }

    // Add Euro currency
    if (euroAmount > 0)
    {
        tenders.Add(new Tender 
        { 
            PaidMode = PaidMode.ForeignCash, 
            Amount = euroAmount 
        });
    }

    // Add USD (assuming it's configured as CustomForeignCurrency01)
    if (usdAmount > 0)
    {
        tenders.Add(new Tender 
        { 
            PaidMode = PaidMode.CustomForeignCurrency01, 
            Amount = usdAmount 
        });
    }

    if (!tenders.Any())
    {
        return Result.Fail("No cash amounts specified for pay-in operation");
    }

    return await _fiscalPrinter.PayInReceiptAsync(tenders, reason, cancellationToken);
}
```

### Common Pay-In Scenarios

**Change Fund Replenishment:**
```csharp
public async Task<Result<string>> ReplenishChangeFundAsync(
    decimal replenishmentAmount,
    CancellationToken cancellationToken)
{
    var tenders = new List<Tender>
    {
        new Tender 
        { 
            PaidMode = PaidMode.LocalCash, 
            Amount = replenishmentAmount 
        }
    };

    return await _fiscalPrinter.PayInReceiptAsync(
        tenders, 
        "Change fund replenishment", 
        cancellationToken);
}
```

**Bank Deposit Return:**
```csharp
public async Task<Result<string>> ProcessBankDepositReturnAsync(
    decimal returnAmount,
    string bankReference,
    CancellationToken cancellationToken)
{
    var tenders = new List<Tender>
    {
        new Tender 
        { 
            PaidMode = PaidMode.LocalCash, 
            Amount = returnAmount 
        }
    };

    return await _fiscalPrinter.PayInReceiptAsync(
        tenders, 
        $"Bank deposit return - Ref: {bankReference}", 
        cancellationToken);
}
```

## Pay-Out Operations

**Pay-out operations** remove cash from the drawer for various business purposes:

### Pay-Out Implementation

```csharp
public class CashWithdrawalService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ICashValidationService _cashValidation;
    private readonly ILogger<CashWithdrawalService> _logger;

    public async Task<Result<string>> ProcessCashWithdrawalAsync(
        decimal withdrawalAmount,
        string reason,
        string authorizedBy,
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Processing cash withdrawal: {Amount} for {Reason} by {AuthorizedBy}", 
                withdrawalAmount, reason, authorizedBy);

            // Validate withdrawal amount
            var validationResult = await _cashValidation.ValidateWithdrawalAsync(
                withdrawalAmount, cancellationToken);
            if (validationResult.IsFailed)
            {
                return Result.Fail(validationResult.Errors);
            }

            // Check available cash in drawer
            var drawerCheck = await CheckAvailableCashAsync(cancellationToken);
            if (drawerCheck.IsFailed)
            {
                return Result.Fail(drawerCheck.Errors);
            }

            if (drawerCheck.Value < withdrawalAmount)
            {
                return Result.Fail($"Insufficient cash in drawer. Available: {drawerCheck.Value:N2}, Requested: {withdrawalAmount:N2}");
            }

            // Prepare withdrawal tenders
            var tenders = new List<Tender>
            {
                new Tender 
                { 
                    PaidMode = PaidMode.LocalCash, 
                    Amount = withdrawalAmount 
                }
            };

            // Perform pay-out operation
            var result = await _fiscalPrinter.PayOutReceiptAsync(
                tenders, 
                $"{reason} - Authorized by: {authorizedBy}", 
                cancellationToken);

            if (result.IsSuccess)
            {
                _logger.LogInformation("Cash withdrawal completed successfully: {ReceiptNo}", result.Value);
                return Result.Ok(result.Value);
            }
            else
            {
                _logger.LogError("Cash withdrawal failed: {Errors}", 
                    string.Join(", ", result.Errors));
                return Result.Fail(result.Errors);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during cash withdrawal");
            return Result.Fail($"Cash withdrawal failed: {ex.Message}");
        }
    }

    private async Task<Result<decimal>> CheckAvailableCashAsync(CancellationToken cancellationToken)
    {
        var xDataResult = await _fiscalPrinter.ReadXDataAsync(cancellationToken);
        if (xDataResult.IsFailed)
        {
            return Result.Fail("Unable to read drawer contents");
        }

        var localCashAmount = xDataResult.Value
            .Where(p => p.PaidMode == PaidMode.LocalCash)
            .Sum(p => p.Amount);

        return Result.Ok(localCashAmount);
    }
}
```

### Common Pay-Out Scenarios

**Bank Deposit Preparation:**
```csharp
public async Task<Result<string>> PrepareBankDepositAsync(
    decimal depositAmount,
    string depositSlipNumber,
    CancellationToken cancellationToken)
{
    var tenders = new List<Tender>
    {
        new Tender 
        { 
            PaidMode = PaidMode.LocalCash, 
            Amount = depositAmount 
        }
    };

    return await _fiscalPrinter.PayOutReceiptAsync(
        tenders, 
        $"Bank deposit preparation - Slip: {depositSlipNumber}", 
        cancellationToken);
}
```

**Petty Cash Withdrawal:**
```csharp
public async Task<Result<string>> ProcessPettyCashWithdrawalAsync(
    decimal pettyCashAmount,
    string purpose,
    string employeeName,
    CancellationToken cancellationToken)
{
    var tenders = new List<Tender>
    {
        new Tender 
        { 
            PaidMode = PaidMode.LocalCash, 
            Amount = pettyCashAmount 
        }
    };

    return await _fiscalPrinter.PayOutReceiptAsync(
        tenders, 
        $"Petty cash - {purpose} - {employeeName}", 
        cancellationToken);
}
```

**Cash Skimming (Excess Removal):**
```csharp
public async Task<Result<string>> PerformCashSkimmingAsync(
    decimal targetDrawerAmount,
    CancellationToken cancellationToken)
{
    // Read current drawer amount
    var currentAmountResult = await CheckAvailableCashAsync(cancellationToken);
    if (currentAmountResult.IsFailed)
    {
        return Result.Fail(currentAmountResult.Errors);
    }

    var excessAmount = currentAmountResult.Value - targetDrawerAmount;
    if (excessAmount <= 0)
    {
        return Result.Fail("No excess cash to skim");
    }

    var tenders = new List<Tender>
    {
        new Tender 
        { 
            PaidMode = PaidMode.LocalCash, 
            Amount = excessAmount 
        }
    };

    return await _fiscalPrinter.PayOutReceiptAsync(
        tenders, 
        $"Cash skimming - Target drawer: {targetDrawerAmount:N2}", 
        cancellationToken);
}
```

## Drawer Content Reading

**X-Data reading** provides real-time information about cash drawer contents:

### Reading Drawer Contents

```csharp
public class DrawerMonitoringService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ILogger<DrawerMonitoringService> _logger;

    public async Task<Result<DrawerStatus>> GetCurrentDrawerStatusAsync(
        CancellationToken cancellationToken)
    {
        try
        {
            var xDataResult = await _fiscalPrinter.ReadXDataAsync(cancellationToken);
            if (xDataResult.IsFailed)
            {
                return Result.Fail(xDataResult.Errors);
            }

            var drawerStatus = new DrawerStatus
            {
                ReadTime = DateTime.UtcNow,
                PaymentTotals = new Dictionary<string, decimal>()
            };

            // Categorize payments by type
            foreach (var payment in xDataResult.Value)
            {
                drawerStatus.PaymentTotals[payment.Name] = payment.Amount;
                
                switch (payment.PaidMode)
                {
                    case PaidMode.LocalCash:
                        drawerStatus.LocalCashTotal += payment.Amount;
                        break;
                    case PaidMode.ForeignCash:
                        drawerStatus.ForeignCashTotal += payment.Amount;
                        break;
                    case PaidMode.CreditCard:
                        drawerStatus.ElectronicTotal += payment.Amount;
                        break;
                    default:
                        drawerStatus.OtherPaymentsTotal += payment.Amount;
                        break;
                }
            }

            drawerStatus.TotalCashValue = drawerStatus.LocalCashTotal + drawerStatus.ForeignCashTotal;
            drawerStatus.GrandTotal = drawerStatus.TotalCashValue + drawerStatus.ElectronicTotal + drawerStatus.OtherPaymentsTotal;

            return Result.Ok(drawerStatus);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception reading drawer status");
            return Result.Fail($"Failed to read drawer status: {ex.Message}");
        }
    }

    public async Task<Result<List<DrawerDiscrepancy>>> DetectDrawerDiscrepanciesAsync(
        decimal expectedCashAmount,
        CancellationToken cancellationToken)
    {
        var drawerStatusResult = await GetCurrentDrawerStatusAsync(cancellationToken);
        if (drawerStatusResult.IsFailed)
        {
            return Result.Fail(drawerStatusResult.Errors);
        }

        var discrepancies = new List<DrawerDiscrepancy>();
        var actualCash = drawerStatusResult.Value.LocalCashTotal;
        var difference = actualCash - expectedCashAmount;

        if (Math.Abs(difference) > 0.01m) // Allow for small rounding differences
        {
            discrepancies.Add(new DrawerDiscrepancy
            {
                PaymentType = "Local Cash",
                ExpectedAmount = expectedCashAmount,
                ActualAmount = actualCash,
                Difference = difference,
                DiscrepancyType = difference > 0 ? DiscrepancyType.Overage : DiscrepancyType.Shortage
            });
        }

        return Result.Ok(discrepancies);
    }
}

public class DrawerStatus
{
    public DateTime ReadTime { get; set; }
    public decimal LocalCashTotal { get; set; }
    public decimal ForeignCashTotal { get; set; }
    public decimal ElectronicTotal { get; set; }
    public decimal OtherPaymentsTotal { get; set; }
    public decimal TotalCashValue { get; set; }
    public decimal GrandTotal { get; set; }
    public Dictionary<string, decimal> PaymentTotals { get; set; } = new();
}

public class DrawerDiscrepancy
{
    public string PaymentType { get; set; } = "";
    public decimal ExpectedAmount { get; set; }
    public decimal ActualAmount { get; set; }
    public decimal Difference { get; set; }
    public DiscrepancyType DiscrepancyType { get; set; }
}

public enum DiscrepancyType
{
    Overage,
    Shortage
}
```

## Cash Reconciliation

### End-of-Shift Reconciliation

```csharp
public class CashReconciliationService
{
    public async Task<Result<ReconciliationReport>> PerformShiftReconciliationAsync(
        decimal physicalCashCount,
        string cashierName,
        CancellationToken cancellationToken)
    {
        try
        {
            var report = new ReconciliationReport
            {
                CashierName = cashierName,
                ReconciliationTime = DateTime.UtcNow,
                PhysicalCashCount = physicalCashCount
            };

            // Get current drawer contents
            var drawerStatusResult = await _drawerMonitoring.GetCurrentDrawerStatusAsync(cancellationToken);
            if (drawerStatusResult.IsFailed)
            {
                return Result.Fail(drawerStatusResult.Errors);
            }

            report.SystemCashAmount = drawerStatusResult.Value.LocalCashTotal;
            report.CashDifference = physicalCashCount - report.SystemCashAmount;
            report.ReconciliationStatus = Math.Abs(report.CashDifference) <= 0.01m 
                ? ReconciliationStatus.Balanced 
                : ReconciliationStatus.Unbalanced;

            // Generate detailed breakdown
            report.PaymentBreakdown = drawerStatusResult.Value.PaymentTotals
                .ToDictionary(kvp => kvp.Key, kvp => kvp.Value);

            // Log reconciliation
            _logger.LogInformation("Shift reconciliation completed: Cashier={Cashier}, Status={Status}, Difference={Difference}",
                cashierName, report.ReconciliationStatus, report.CashDifference);

            return Result.Ok(report);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during cash reconciliation");
            return Result.Fail($"Reconciliation failed: {ex.Message}");
        }
    }
}

public class ReconciliationReport
{
    public string CashierName { get; set; } = "";
    public DateTime ReconciliationTime { get; set; }
    public decimal PhysicalCashCount { get; set; }
    public decimal SystemCashAmount { get; set; }
    public decimal CashDifference { get; set; }
    public ReconciliationStatus ReconciliationStatus { get; set; }
    public Dictionary<string, decimal> PaymentBreakdown { get; set; } = new();
}

public enum ReconciliationStatus
{
    Balanced,
    Unbalanced,
    PendingReview
}
```

## Error Handling for Cash Operations

### Cash Operation Error Handling

```csharp
public async Task<Result<string>> SafeCashOperationAsync(
    Func<Task<Result<string>>> operation,
    string operationName,
    CancellationToken cancellationToken)
{
    try
    {
        var result = await operation();

        if (result.IsSuccess)
        {
            return result;
        }

        // Handle specific cash operation errors
        if (result.HasError<DayClosedError>())
        {
            return Result.Fail("Cannot perform cash operations when fiscal day is closed. Please open the day first.");
        }

        if (result.HasError<DrawerContentError>())
        {
            return Result.Fail("Cash drawer content mismatch detected. Please verify drawer contents.");
        }

        if (result.HasError<PrintingMechanismError>())
        {
            return Result.Fail("Printer hardware failure. Cash operation cannot be completed.");
        }

        // Generic error handling
        var errorMessage = string.Join(", ", result.Errors.Select(e => e.Message));
        return Result.Fail($"{operationName} failed: {errorMessage}");
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Exception during {OperationName}", operationName);
        return Result.Fail($"{operationName} exception: {ex.Message}");
    }
}
```

## Integration Examples

### Blazor Cash Management Interface

```razor
@page "/cash-management"
@inject CashWithdrawalService CashService
@inject DrawerMonitoringService DrawerService

<h3>Cash Drawer Management</h3>

<div class="row">
    <div class="col-md-6">
        <div class="card">
            <div class="card-header">Current Drawer Status</div>
            <div class="card-body">
                @if (DrawerStatus != null)
                {
                    <table class="table">
                        <tr><td>Local Cash:</td><td>@DrawerStatus.LocalCashTotal.ToString("N2")</td></tr>
                        <tr><td>Foreign Cash:</td><td>@DrawerStatus.ForeignCashTotal.ToString("N2")</td></tr>
                        <tr><td>Electronic:</td><td>@DrawerStatus.ElectronicTotal.ToString("N2")</td></tr>
                        <tr><td><strong>Total Cash:</strong></td><td><strong>@DrawerStatus.TotalCashValue.ToString("N2")</strong></td></tr>
                    </table>
                    <button class="btn btn-primary" @onclick="RefreshDrawerStatus">
                        <i class="fas fa-refresh"></i> Refresh
                    </button>
                }
                else
                {
                    <div class="text-center">
                        <button class="btn btn-primary" @onclick="RefreshDrawerStatus">
                            <i class="fas fa-cash-register"></i> Check Drawer
                        </button>
                    </div>
                }
            </div>
        </div>
    </div>

    <div class="col-md-6">
        <div class="card">
            <div class="card-header">Cash Operations</div>
            <div class="card-body">
                <div class="mb-3">
                    <label>Operation Type</label>
                    <select class="form-control" @bind="SelectedOperation">
                        <option value="PayIn">Pay In (Add Cash)</option>
                        <option value="PayOut">Pay Out (Remove Cash)</option>
                    </select>
                </div>
                <div class="mb-3">
                    <label>Amount</label>
                    <input type="number" class="form-control" @bind="OperationAmount" step="0.01" />
                </div>
                <div class="mb-3">
                    <label>Reason/Note</label>
                    <input type="text" class="form-control" @bind="OperationNote" />
                </div>
                <button class="btn btn-success" @onclick="ProcessCashOperation" disabled="@IsProcessing">
                    @if (IsProcessing)
                    {
                        <i class="fas fa-spinner fa-spin"></i> Processing...
                    }
                    else
                    {
                        <i class="fas fa-money-bill"></i> Process @SelectedOperation
                    }
                </button>
            </div>
        </div>
    </div>
</div>

@code {
    private DrawerStatus? DrawerStatus { get; set; }
    private string SelectedOperation { get; set; } = "PayIn";
    private decimal OperationAmount { get; set; }
    private string OperationNote { get; set; } = "";
    private bool IsProcessing { get; set; }

    protected override async Task OnInitializedAsync()
    {
        await RefreshDrawerStatus();
    }

    private async Task RefreshDrawerStatus()
    {
        var result = await DrawerService.GetCurrentDrawerStatusAsync(CancellationToken.None);
        if (result.IsSuccess)
        {
            DrawerStatus = result.Value;
            StateHasChanged();
        }
    }

    private async Task ProcessCashOperation()
    {
        if (OperationAmount <= 0 || string.IsNullOrWhiteSpace(OperationNote))
        {
            await ShowErrorMessage("Please enter valid amount and note");
            return;
        }

        IsProcessing = true;
        try
        {
            Result<string> result;
            
            if (SelectedOperation == "PayIn")
            {
                result = await CashService.ProcessPayInAsync(OperationAmount, OperationNote, CancellationToken.None);
            }
            else
            {
                result = await CashService.ProcessCashWithdrawalAsync(OperationAmount, OperationNote, "Admin", CancellationToken.None);
            }

            if (result.IsSuccess)
            {
                await ShowSuccessMessage($"Operation completed: {result.Value}");
                OperationAmount = 0;
                OperationNote = "";
                await RefreshDrawerStatus();
            }
            else
            {
                await ShowErrorMessage(string.Join(", ", result.Errors));
            }
        }
        finally
        {
            IsProcessing = false;
        }
    }
}
```

## Best Practices

### Cash Security

1. **Authorization**: Require proper authorization for cash operations
2. **Audit Trail**: Maintain complete records of all cash movements
3. **Dual Control**: Consider dual authorization for large amounts
4. **Regular Reconciliation**: Perform frequent cash reconciliations
5. **Limits**: Set appropriate limits for cash operations

### Operational Procedures

1. **Day Opening**: Always open fiscal day with appropriate starting cash
2. **Regular Monitoring**: Check drawer contents periodically
3. **Documentation**: Provide clear reasons for all cash operations
4. **Error Handling**: Implement robust error handling and recovery
5. **Training**: Train staff on proper cash handling procedures

### Technical Implementation

1. **Validation**: Validate all amounts before processing
2. **Error Recovery**: Handle hardware and communication errors gracefully
3. **Logging**: Log all cash operations for audit purposes
4. **Performance**: Use async operations for all I/O
5. **Testing**: Test cash operations thoroughly with various scenarios

## Related Topics

- **[Fundamental Concepts](../Core-Concepts/Fundamental-Concepts.md)** - Fiscal day lifecycle and operations
- **[Payment Methods](../Core-Concepts/Payment-Methods.md)** - Understanding payment types in cash operations
- **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Monitoring printer status during operations
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management for cash operations
