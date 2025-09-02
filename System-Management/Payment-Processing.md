# Payment Processing

The CronisNext Fiscal Printer Library provides **comprehensive payment processing** capabilities supporting **24 different payment methods**, **multi-currency transactions**, and **real-time cash drawer management** for robust point-of-sale operations.

## Payment Processing Architecture

Payment processing follows a **tender-based approach** where each payment method is represented by a `Tender` object containing both the payment mode and amount:

```mermaid
graph TD
    A[Payment Request] → B[Tender Collection]
    B → C[Payment Method Validation]
    C → D[Currency Conversion]
    D → E[Drawer Balance Update]
    E → F[Transaction Recording]
    F → G[Receipt Generation]
    
    H[Exchange Rates] -.-> D
    I[Custom Payment Config] -.-> C
    J[Cash Drawer State] -.-> E
```

### Core Payment Components

| Component | Purpose | Responsibility |
|-----------|---------|----------------|
| **Tender** | Payment representation | Amount and payment method |
| **Payment Validator** | Validation logic | Method availability and limits |
| **Currency Converter** | Multi-currency support | Real-time conversion |
| **Drawer Manager** | Cash tracking | Balance updates and reconciliation |

## Payment Method Categories

The system supports **24 payment methods** organized into four distinct categories:

### Core Payment Types (3 Methods)
```csharp
PaidMode.LocalCash          // "P"  - Local currency cash
PaidMode.CreditCard         // "N"  - Credit/debit cards
PaidMode.ForeignCash        // "F0" - Euro currency
```

### Foreign Currencies (5 Custom)
```csharp
PaidMode.CustomForeignCurrency01  // "F1" - Custom currency 1 (e.g., USD)
PaidMode.CustomForeignCurrency02  // "F2" - Custom currency 2 (e.g., GBP)
PaidMode.CustomForeignCurrency03  // "F3" - Custom currency 3 (e.g., CHF)
PaidMode.CustomForeignCurrency04  // "F4" - Custom currency 4 (e.g., JPY)
PaidMode.CustomForeignCurrency05  // "F5" - Custom currency 5 (e.g., CAD)
```

### Other Payment Methods (8 Predefined)
```csharp
PaidMode.OtherPayment01     // "O1" - Vouchers, gift cards
PaidMode.OtherPayment02     // "O2" - Loyalty points
PaidMode.OtherPayment03     // "O3" - Store credit
PaidMode.OtherPayment04     // "O4" - Corporate accounts
// ... up to OtherPayment08
```

### Custom Payment Methods (8 Configurable)
```csharp
PaidMode.CustomPayment01    // "U1" - First custom (must be "AFR")
PaidMode.CustomPayment02    // "U2" - Second custom (e.g., "Bank Transfer")
PaidMode.CustomPayment03    // "U3" - Third custom (e.g., "Mobile Pay")
// ... up to CustomPayment08
```

## Payment Processing Service

### Core Payment Processor

```csharp
public class PaymentProcessor
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ICurrencyService _currencyService;
    private readonly IPaymentValidator _paymentValidator;
    private readonly ILogger<PaymentProcessor> _logger;

    public async Task<Result<PaymentResult>> ProcessPaymentAsync(
        List<PaymentInfo> paymentMethods,
        decimal totalAmount,
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Processing payment: Amount={Amount}, Methods={MethodCount}", 
                totalAmount, paymentMethods.Count);

            // Step 1: Convert payment info to tenders
            var tenders = new List<Tender>();
            var totalPaidLocal = 0m;

            foreach (var payment in paymentMethods)
            {
                // Validate payment method
                var validationResult = await _paymentValidator.ValidatePaymentMethodAsync(
                    payment.PaymentMethod, payment.Amount, cancellationToken);
                if (validationResult.IsFailed)
                {
                    return Result.Fail($"Payment validation failed: {validationResult.Errors}");
                }

                // Convert foreign currencies to local equivalent for verification
                var localEquivalent = await _currencyService.ConvertToLocalCurrencyAsync(
                    payment.Amount, payment.PaymentMethod, cancellationToken);
                if (localEquivalent.IsFailed)
                {
                    return Result.Fail($"Currency conversion failed: {localEquivalent.Errors}");
                }

                totalPaidLocal += localEquivalent.Value;
                tenders.Add(new Tender
                {
                    PaidMode = payment.PaymentMethod,
                    Amount = payment.Amount
                });
            }

            // Step 2: Verify total matches expected amount
            if (Math.Abs(totalPaidLocal - totalAmount) > 0.01m)
            {
                return Result.Fail($"Payment total mismatch: Expected {totalAmount:N2}, Got {totalPaidLocal:N2}");
            }

            // Step 3: Calculate change if overpaid
            var changeAmount = Math.Max(0, totalPaidLocal - totalAmount);

            var result = new PaymentResult
            {
                Tenders = tenders,
                TotalAmount = totalPaidLocal,
                ChangeAmount = changeAmount,
                IsExactPayment = Math.Abs(changeAmount) < 0.01m,
                ProcessedAt = DateTime.UtcNow
            };

            _logger.LogInformation("Payment processed successfully: Total={Total}, Change={Change}", 
                totalPaidLocal, changeAmount);

            return Result.Ok(result);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during payment processing");
            return Result.Fail($"Payment processing failed: {ex.Message}");
        }
    }
}

public class PaymentInfo
{
    public decimal Amount { get; set; }
    public PaidMode PaymentMethod { get; set; }
    public string? Description { get; set; }
}

public class PaymentResult
{
    public List<Tender> Tenders { get; set; } = new();
    public decimal TotalAmount { get; set; }
    public decimal ChangeAmount { get; set; }
    public bool IsExactPayment { get; set; }
    public DateTime ProcessedAt { get; set; }
    public List<CurrencyConversionDetail> CurrencyConversions { get; set; } = new();
}
```

## Payment Validation

### Comprehensive Payment Validation

```csharp
public class PaymentValidator : IPaymentValidator
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ILogger<PaymentValidator> _logger;

    public async Task<Result> ValidatePaymentMethodAsync(
        PaidMode paymentMode,
        decimal amount,
        CancellationToken cancellationToken)
    {
        try
        {
            // Basic amount validation
            if (amount <= 0)
            {
                return Result.Fail("Payment amount must be positive");
            }

            // Check payment method availability
            switch (paymentMode)
            {
                case PaidMode.LocalCash:
                    return ValidateLocalCashPayment(amount);

                case PaidMode.ForeignCash:
                    return await ValidateForeignCashPaymentAsync(cancellationToken);

                case var mode when mode >= PaidMode.CustomPayment01 && mode <= PaidMode.CustomPayment08:
                    return await ValidateCustomPaymentAsync(mode, cancellationToken);

                case var mode when mode >= PaidMode.CustomForeignCurrency01 && mode <= PaidMode.CustomForeignCurrency05:
                    return await ValidateCustomCurrencyAsync(mode, cancellationToken);

                case PaidMode.CreditCard:
                    return ValidateElectronicPayment(amount);

                default:
                    return Result.Ok(); // Other payment methods are generally valid
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during payment validation for {PaymentMode}", paymentMode);
            return Result.Fail($"Payment validation exception: {ex.Message}");
        }
    }

    private Result ValidateLocalCashPayment(decimal amount)
    {
        // Check for reasonable cash amount limits
        if (amount > 1000000m) // 1 million limit
        {
            return Result.Fail("Cash amount exceeds maximum limit of 1,000,000");
        }

        return Result.Ok();
    }

    private async Task<Result> ValidateForeignCashPaymentAsync(CancellationToken cancellationToken)
    {
        // Verify Euro exchange rate is configured
        var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
        if (euroRateResult.IsFailed || euroRateResult.Value <= 0)
        {
            return Result.Fail("Euro exchange rate not configured");
        }

        return Result.Ok();
    }

    private async Task<Result> ValidateCustomPaymentAsync(
        PaidMode paymentMode,
        CancellationToken cancellationToken)
    {
        // Check if custom payment method is configured
        var customPaymentsResult = await _fiscalPrinter.ReadCustomPaymentNameAsync(cancellationToken);
        if (customPaymentsResult.IsFailed)
        {
            return Result.Fail("Unable to verify custom payment configuration");
        }

        var paymentIndex = (int)paymentMode - (int)PaidMode.CustomPayment01;
        if (paymentIndex >= customPaymentsResult.Value.Count)
        {
            return Result.Fail($"Custom payment method {paymentMode} not configured");
        }

        return Result.Ok();
    }

    private async Task<Result> ValidateCustomCurrencyAsync(
        PaidMode paymentMode,
        CancellationToken cancellationToken)
    {
        // Check if custom currency is configured
        var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
        if (customCurrenciesResult.IsFailed)
        {
            return Result.Fail("Unable to verify custom currency configuration");
        }

        var currencyIndex = (int)paymentMode - (int)PaidMode.CustomForeignCurrency01;
        if (currencyIndex >= customCurrenciesResult.Value.Count)
        {
            return Result.Fail($"Custom currency {paymentMode} not configured");
        }

        return Result.Ok();
    }

    private Result ValidateElectronicPayment(decimal amount)
    {
        // Electronic payments typically have higher limits
        if (amount > 10000000m) // 10 million limit
        {
            return Result.Fail("Electronic payment amount exceeds maximum limit");
        }

        return Result.Ok();
    }
}
```

## Multi-Currency Processing

### Currency Conversion Service

```csharp
public class CurrencyService : ICurrencyService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IMemoryCache _cache;
    private readonly ILogger<CurrencyService> _logger;

    public async Task<Result<decimal>> ConvertToLocalCurrencyAsync(
        decimal amount,
        PaidMode paymentMode,
        CancellationToken cancellationToken)
    {
        try
        {
            switch (paymentMode)
            {
                case PaidMode.LocalCash:
                case PaidMode.CreditCard:
                    return Result.Ok(amount); // Already local currency

                case PaidMode.ForeignCash:
                    return await ConvertEuroToLocalAsync(amount, cancellationToken);

                case var mode when mode >= PaidMode.CustomForeignCurrency01 && mode <= PaidMode.CustomForeignCurrency05:
                    return await ConvertCustomCurrencyToLocalAsync(amount, mode, cancellationToken);

                default:
                    return Result.Ok(amount); // Assume local currency for other methods
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during currency conversion");
            return Result.Fail($"Currency conversion failed: {ex.Message}");
        }
    }

    private async Task<Result<decimal>> ConvertEuroToLocalAsync(
        decimal euroAmount,
        CancellationToken cancellationToken)
    {
        // Try to get rate from cache first
        var cacheKey = "euro_exchange_rate";
        if (_cache.TryGetValue(cacheKey, out decimal cachedRate) && cachedRate > 0)
        {
            return Result.Ok(euroAmount * cachedRate);
        }

        // Get rate from fiscal printer
        var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
        if (euroRateResult.IsFailed)
        {
            return Result.Fail("Euro exchange rate not available");
        }

        // Cache the rate for 5 minutes
        _cache.Set(cacheKey, euroRateResult.Value, TimeSpan.FromMinutes(5));

        return Result.Ok(euroAmount * euroRateResult.Value);
    }

    private async Task<Result<decimal>> ConvertCustomCurrencyToLocalAsync(
        decimal amount,
        PaidMode paymentMode,
        CancellationToken cancellationToken)
    {
        var currencyIndex = (int)paymentMode - (int)PaidMode.CustomForeignCurrency01;
        var cacheKey = $"custom_currency_{currencyIndex}";

        // Try cache first
        if (_cache.TryGetValue(cacheKey, out Currency cachedCurrency) && cachedCurrency.ExchangeRate > 0)
        {
            return Result.Ok(amount * cachedCurrency.ExchangeRate);
        }

        // Get currencies from fiscal printer
        var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
        if (customCurrenciesResult.IsFailed)
        {
            return Result.Fail("Custom currencies not available");
        }

        if (currencyIndex >= customCurrenciesResult.Value.Count)
        {
            return Result.Fail($"Custom currency index {currencyIndex} not configured");
        }

        var currency = customCurrenciesResult.Value[currencyIndex];
        
        // Cache the currency info for 5 minutes
        _cache.Set(cacheKey, currency, TimeSpan.FromMinutes(5));

        return Result.Ok(amount * currency.ExchangeRate);
    }
}
```

## Change Calculation

### Advanced Change Calculator

```csharp
public class ChangeCalculator
{
    private readonly ICurrencyService _currencyService;
    private readonly ILogger<ChangeCalculator> _logger;

    public async Task<Result<ChangeCalculationResult>> CalculateChangeAsync(
        List<PaymentInfo> payments,
        decimal totalDue,
        CancellationToken cancellationToken)
    {
        try
        {
            var result = new ChangeCalculationResult
            {
                TotalDue = totalDue,
                Payments = new List<PaymentDetail>()
            };

            var totalPaidLocal = 0m;

            foreach (var payment in payments)
            {
                var localAmountResult = await _currencyService.ConvertToLocalCurrencyAsync(
                    payment.Amount, payment.PaymentMethod, cancellationToken);
                if (localAmountResult.IsFailed)
                {
                    return Result.Fail(localAmountResult.Errors);
                }

                var localAmount = localAmountResult.Value;
                totalPaidLocal += localAmount;

                var paymentDetail = new PaymentDetail
                {
                    PaymentMethod = payment.PaymentMethod,
                    OriginalAmount = payment.Amount,
                    LocalAmount = localAmount,
                    Description = payment.Description ?? GetPaymentMethodDescription(payment.PaymentMethod)
                };

                // Track foreign currency details for receipt printing
                if (payment.PaymentMethod == PaidMode.ForeignCash || 
                    (payment.PaymentMethod >= PaidMode.CustomForeignCurrency01 && 
                     payment.PaymentMethod <= PaidMode.CustomForeignCurrency05))
                {
                    paymentDetail.IsForeignCurrency = true;
                    paymentDetail.ExchangeRate = localAmount / payment.Amount;
                }

                result.Payments.Add(paymentDetail);
            }

            result.TotalPaidLocal = totalPaidLocal;
            result.ChangeAmount = Math.Max(0, totalPaidLocal - totalDue);
            result.IsExactPayment = Math.Abs(totalPaidLocal - totalDue) < 0.01m;
            result.IsOverpayment = totalPaidLocal > totalDue;
            result.IsUnderpayment = totalPaidLocal < totalDue;

            return Result.Ok(result);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during change calculation");
            return Result.Fail($"Change calculation failed: {ex.Message}");
        }
    }

    private string GetPaymentMethodDescription(PaidMode paymentMethod)
    {
        return paymentMethod switch
        {
            PaidMode.LocalCash => "Cash",
            PaidMode.CreditCard => "Credit Card",
            PaidMode.ForeignCash => "Euro Cash",
            _ => paymentMethod.ToString()
        };
    }
}

public class ChangeCalculationResult
{
    public decimal TotalDue { get; set; }
    public decimal TotalPaidLocal { get; set; }
    public decimal ChangeAmount { get; set; }
    public bool IsExactPayment { get; set; }
    public bool IsOverpayment { get; set; }
    public bool IsUnderpayment { get; set; }
    public List<PaymentDetail> Payments { get; set; } = new();
}

public class PaymentDetail
{
    public PaidMode PaymentMethod { get; set; }
    public decimal OriginalAmount { get; set; }
    public decimal LocalAmount { get; set; }
    public string Description { get; set; } = "";
    public bool IsForeignCurrency { get; set; }
    public decimal ExchangeRate { get; set; } = 1.0m;
}
```

## Split Payment Scenarios

### Complex Payment Processing

```csharp
public class SplitPaymentProcessor
{
    private readonly PaymentProcessor _paymentProcessor;
    private readonly ChangeCalculator _changeCalculator;
    private readonly ILogger<SplitPaymentProcessor> _logger;

    public async Task<Result<SplitPaymentResult>> ProcessSplitPaymentAsync(
        decimal totalAmount,
        List<PaymentInfo> paymentMethods,
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Processing split payment: Amount={Amount}, Methods={Count}", 
                totalAmount, paymentMethods.Count);

            // Step 1: Calculate change and validate payments
            var changeResult = await _changeCalculator.CalculateChangeAsync(
                paymentMethods, totalAmount, cancellationToken);
            if (changeResult.IsFailed)
            {
                return Result.Fail(changeResult.Errors);
            }

            var changeCalculation = changeResult.Value;

            // Step 2: Handle underpayment
            if (changeCalculation.IsUnderpayment)
            {
                var shortfall = totalAmount - changeCalculation.TotalPaidLocal;
                return Result.Fail($"Insufficient payment. Shortfall: {shortfall:N2}");
            }

            // Step 3: Process payment
            var paymentResult = await _paymentProcessor.ProcessPaymentAsync(
                paymentMethods, totalAmount, cancellationToken);
            if (paymentResult.IsFailed)
            {
                return Result.Fail(paymentResult.Errors);
            }

            // Step 4: Create split payment result
            var result = new SplitPaymentResult
            {
                TotalAmount = totalAmount,
                PaymentBreakdown = changeCalculation.Payments,
                ChangeAmount = changeCalculation.ChangeAmount,
                TotalPaid = changeCalculation.TotalPaidLocal,
                Tenders = paymentResult.Value.Tenders,
                ProcessedAt = DateTime.UtcNow
            };

            // Step 5: Generate payment summary for receipt
            result.PaymentSummary = GeneratePaymentSummary(changeCalculation.Payments);

            _logger.LogInformation("Split payment processed successfully: Methods={Count}, Change={Change}", 
                paymentMethods.Count, changeCalculation.ChangeAmount);

            return Result.Ok(result);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during split payment processing");
            return Result.Fail($"Split payment processing failed: {ex.Message}");
        }
    }

    private string GeneratePaymentSummary(List<PaymentDetail> payments)
    {
        var summary = new List<string>();
        
        foreach (var payment in payments)
        {
            if (payment.IsForeignCurrency)
            {
                summary.Add($"{payment.Description}: {payment.OriginalAmount:N2} " +
                           $"(= {payment.LocalAmount:N2} local, rate: {payment.ExchangeRate:N4})");
            }
            else
            {
                summary.Add($"{payment.Description}: {payment.LocalAmount:N2}");
            }
        }

        return string.Join(", ", summary);
    }
}

public class SplitPaymentResult
{
    public decimal TotalAmount { get; set; }
    public decimal TotalPaid { get; set; }
    public decimal ChangeAmount { get; set; }
    public List<PaymentDetail> PaymentBreakdown { get; set; } = new();
    public List<Tender> Tenders { get; set; } = new();
    public string PaymentSummary { get; set; } = "";
    public DateTime ProcessedAt { get; set; }
}
```

## Integration Examples

### Blazor Payment Component

```razor
@* PaymentProcessingComponent.razor *@
@inject PaymentProcessor PaymentProcessor
@inject NotificationService NotificationService

<div class="payment-processing">
    <div class="card">
        <div class="card-header">
            <h5>Payment Processing</h5>
            <span class="badge badge-info">Total: @TotalAmount.ToString("N2")</span>
        </div>
        <div class="card-body">
            <!-- Payment Methods -->
            <div class="payment-methods mb-3">
                <h6>Payment Methods</h6>
                @foreach (var payment in PaymentMethods.Select((p, i) => new { Payment = p, Index = i }))
                {
                    <div class="payment-method-row mb-2">
                        <div class="row">
                            <div class="col-md-4">
                                <select class="form-control" @bind="payment.Payment.PaymentMethod">
                                    <option value="@PaidMode.LocalCash">Cash</option>
                                    <option value="@PaidMode.CreditCard">Credit Card</option>
                                    <option value="@PaidMode.ForeignCash">Euro</option>
                                    <option value="@PaidMode.CustomPayment02">Bank Transfer</option>
                                </select>
                            </div>
                            <div class="col-md-4">
                                <input type="number" class="form-control" @bind="payment.Payment.Amount" 
                                       placeholder="Amount" step="0.01" />
                            </div>
                            <div class="col-md-3">
                                <input type="text" class="form-control" @bind="payment.Payment.Description" 
                                       placeholder="Description" />
                            </div>
                            <div class="col-md-1">
                                <button class="btn btn-outline-danger btn-sm" 
                                        @onclick="() => RemovePaymentMethod(payment.Index)">
                                    <i class="fas fa-trash"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                }
                
                <button class="btn btn-outline-primary btn-sm" @onclick="AddPaymentMethod">
                    <i class="fas fa-plus"></i> Add Payment Method
                </button>
            </div>

            <!-- Payment Summary -->
            @if (PaymentMethods.Any())
            {
                <div class="payment-summary mb-3">
                    <div class="row">
                        <div class="col-md-6">
                            <strong>Total Paid: @PaymentMethods.Sum(p => p.Amount).ToString("N2")</strong>
                        </div>
                        <div class="col-md-6">
                            @{
                                var totalPaid = PaymentMethods.Sum(p => p.Amount);
                                var change = Math.Max(0, totalPaid - TotalAmount);
                            }
                            <strong>Change: @change.ToString("N2")</strong>
                        </div>
                    </div>
                </div>
            }

            <!-- Process Payment Button -->
            <div class="text-center">
                <button class="btn btn-success" @onclick="ProcessPaymentAsync" 
                        disabled="@(IsProcessing || !PaymentMethods.Any())">
                    @if (IsProcessing)
                    {
                        <i class="fas fa-spinner fa-spin"></i> Processing...
                    }
                    else
                    {
                        <i class="fas fa-credit-card"></i> Process Payment
                    }
                </button>
            </div>
        </div>
    </div>
</div>

@code {
    [Parameter] public decimal TotalAmount { get; set; }
    [Parameter] public EventCallback<SplitPaymentResult> OnPaymentProcessed { get; set; }

    private List<PaymentInfo> PaymentMethods { get; set; } = new();
    private bool IsProcessing { get; set; }

    protected override void OnInitialized()
    {
        // Start with one payment method
        AddPaymentMethod();
    }

    private void AddPaymentMethod()
    {
        PaymentMethods.Add(new PaymentInfo 
        { 
            PaymentMethod = PaidMode.LocalCash,
            Amount = PaymentMethods.Any() ? 0 : TotalAmount
        });
    }

    private void RemovePaymentMethod(int index)
    {
        if (PaymentMethods.Count > 1)
        {
            PaymentMethods.RemoveAt(index);
        }
    }

    private async Task ProcessPaymentAsync()
    {
        if (!PaymentMethods.Any(p => p.Amount > 0))
        {
            await NotificationService.ShowErrorAsync("Please enter payment amounts");
            return;
        }

        IsProcessing = true;
        try
        {
            var result = await PaymentProcessor.ProcessPaymentAsync(
                PaymentMethods, TotalAmount, CancellationToken.None);

            if (result.IsSuccess)
            {
                await NotificationService.ShowSuccessAsync("Payment processed successfully");
                
                if (OnPaymentProcessed.HasDelegate)
                {
                    var splitResult = new SplitPaymentResult
                    {
                        TotalAmount = TotalAmount,
                        TotalPaid = result.Value.TotalAmount,
                        ChangeAmount = result.Value.ChangeAmount,
                        Tenders = result.Value.Tenders,
                        ProcessedAt = result.Value.ProcessedAt
                    };
                    await OnPaymentProcessed.InvokeAsync(splitResult);
                }
            }
            else
            {
                await NotificationService.ShowErrorAsync(
                    $"Payment processing failed: {string.Join(", ", result.Errors)}");
            }
        }
        finally
        {
            IsProcessing = false;
        }
    }
}
```

## Error Handling and Recovery

### Payment Error Handling

```csharp
public class PaymentErrorHandler
{
    public async Task<Result<PaymentResult>> HandlePaymentWithRetryAsync(
        List<PaymentInfo> payments,
        decimal totalAmount,
        int maxRetries = 3,
        CancellationToken cancellationToken = default)
    {
        var attempt = 0;
        var lastError = "";

        while (attempt < maxRetries)
        {
            attempt++;
            
            try
            {
                var result = await _paymentProcessor.ProcessPaymentAsync(
                    payments, totalAmount, cancellationToken);

                if (result.IsSuccess)
                {
                    return result;
                }

                // Check for retryable errors
                if (IsRetryableError(result))
                {
                    lastError = string.Join(", ", result.Errors);
                    await Task.Delay(TimeSpan.FromSeconds(1 * attempt), cancellationToken);
                    continue;
                }

                // Non-retryable error
                return result;
            }
            catch (Exception ex) when (IsRetryableException(ex))
            {
                lastError = ex.Message;
                if (attempt >= maxRetries)
                {
                    return Result.Fail($"Payment processing failed after {maxRetries} attempts: {lastError}");
                }
                
                await Task.Delay(TimeSpan.FromSeconds(2 * attempt), cancellationToken);
            }
        }

        return Result.Fail($"Payment processing failed after {maxRetries} attempts: {lastError}");
    }

    private bool IsRetryableError(Result result)
    {
        return result.HasError<CommunicationTimeoutError>() ||
               result.HasError<ConnectionRefusedError>();
    }

    private bool IsRetryableException(Exception ex)
    {
        return ex is HttpRequestException ||
               ex is TaskCanceledException ||
               ex is SocketException;
    }
}
```

## Best Practices

### Payment Processing

1. **Validation First**: Always validate payment methods before processing
2. **Currency Conversion**: Handle multi-currency transactions correctly
3. **Change Calculation**: Implement accurate change calculation logic
4. **Error Handling**: Provide clear error messages and recovery options
5. **Audit Trail**: Log all payment operations for compliance

### Performance Optimization

1. **Caching**: Cache exchange rates and payment configurations
2. **Async Operations**: Use async/await throughout
3. **Batching**: Group related operations when possible
4. **Validation**: Pre-validate to avoid printer errors
5. **Connection Pooling**: Reuse HTTP connections

### Security Considerations

1. **Data Validation**: Validate all payment data
2. **Amount Precision**: Handle decimal precision correctly
3. **Audit Logging**: Log sensitive operations securely
4. **Access Control**: Restrict payment processing permissions
5. **Transaction Integrity**: Ensure atomic operations

## Related Topics

- **[Payment Methods](../Core-Concepts/Payment-Methods.md)** - Complete payment method configuration
- **[Currency Handling](../Core-Concepts/Currency-Handling.md)** - Multi-currency support and exchange rates
- **[Sales Receipts](../Document-Processing/Sales-Receipts.md)** - Using payments in receipt transactions
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
