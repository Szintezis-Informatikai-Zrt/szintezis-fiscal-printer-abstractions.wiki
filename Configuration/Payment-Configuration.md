# Payment Configuration

The CronisNext Fiscal Printer Library provides **comprehensive payment configuration** capabilities for **custom payment methods**, **payment method mapping**, and **advanced payment processing** in diverse point-of-sale environments.

## Payment Configuration Architecture

Payment configuration enables flexible payment method management with custom definitions and business rule enforcement:

```mermaid
graph TD
    A[Payment Configuration] → B[Core Payment Types]
    A → C[Custom Payment Methods]
    A → D[Payment Rules Engine]
    
    B → E[Cash Payments]
    B → F[Card Payments]
    B → G[Foreign Currency]
    
    C → H[Custom Payment Names]
    C → I[Business-Specific Methods]
    C → J[Integration Mappings]
    
    D → K[Validation Rules]
    D → L[Limits & Restrictions]
    D → M[Approval Workflows]
```

### Payment Method Hierarchy

| Payment Category | Fiscal Printer Code | Configuration Method | Count |
|------------------|-------------------|---------------------|-------|
| **Core Methods** | P, N, F0 | Built-in | 3 |
| **Foreign Currencies** | F1-F5 | System configured | 5 |
| **Other Payments** | O1-O8 | Predefined slots | 8 |
| **Custom Payments** | U1-U8 | User configurable | 8 |
| **Total** | - | - | **24** |

## Custom Payment Method Configuration

### Custom Payment Names Service

```csharp
public class CustomPaymentConfigurationService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPaymentMethodRepository _paymentRepository;
    private readonly ILogger<CustomPaymentConfigurationService> _logger;

    public async Task<Result> ConfigureCustomPaymentMethodsAsync(
        List<CustomPaymentDefinition> paymentMethods,
        CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Configuring {Count} custom payment methods", paymentMethods.Count);

            // Validate input
            var validationResult = ValidateCustomPayments(paymentMethods);
            if (validationResult.IsFailed)
            {
                return validationResult;
            }

            // Prepare payment names for fiscal printer (8 slots)
            var paymentNames = new List<string>();
            
            for (int i = 0; i < 8; i++)
            {
                if (i == 0)
                {
                    // First slot must always be "AFR" for compatibility
                    paymentNames.Add("AFR");
                }
                else if (i - 1 < paymentMethods.Count)
                {
                    paymentNames.Add(paymentMethods[i - 1].Name);
                }
                else
                {
                    // Fill empty slots with placeholder
                    paymentNames.Add("");
                }
            }

            // Set custom payment names on fiscal printer
            var setResult = await _fiscalPrinter.WriteCustomPaymentNameAsync(paymentNames, cancellationToken);
            if (setResult.IsFailed)
            {
                _logger.LogError("Failed to set custom payment names: {Errors}", 
                    string.Join(", ", setResult.Errors));
                return setResult;
            }

            // Store configuration in repository for business logic
            await _paymentRepository.SavePaymentConfigurationAsync(paymentMethods, cancellationToken);

            // Create payment mappings
            await CreatePaymentMappingsAsync(paymentMethods, cancellationToken);

            _logger.LogInformation("Custom payment methods configured successfully");
            return Result.Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during custom payment configuration");
            return Result.Fail($"Payment configuration failed: {ex.Message}");
        }
    }

    public async Task<Result<List<CustomPaymentDefinition>>> GetConfiguredPaymentMethodsAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            var readResult = await _fiscalPrinter.ReadCustomPaymentNameAsync(cancellationToken);
            if (readResult.IsFailed)
            {
                return Result.Fail("Failed to read custom payment names");
            }

            var paymentMethods = new List<CustomPaymentDefinition>();

            // Skip first slot (AFR) and process others
            for (int i = 1; i < readResult.Value.Count && i < 8; i++)
            {
                var paymentName = readResult.Value[i];
                if (!string.IsNullOrEmpty(paymentName))
                {
                    var paymentMode = (PaidMode)((int)PaidMode.CustomPayment01 + (i - 1));
                    
                    paymentMethods.Add(new CustomPaymentDefinition
                    {
                        Name = paymentName,
                        PaymentMode = paymentMode,
                        DisplayName = FormatDisplayName(paymentName),
                        IsActive = true,
                        ConfigurationSlot = i
                    });
                }
            }

            // Enrich with repository data if available
            await EnrichWithRepositoryDataAsync(paymentMethods, cancellationToken);

            return Result.Ok(paymentMethods);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception reading payment methods");
            return Result.Fail($"Payment method read failed: {ex.Message}");
        }
    }

    public async Task<Result<PaymentMethodMapping>> GetPaymentMethodMappingsAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            var customPayments = await GetConfiguredPaymentMethodsAsync(cancellationToken);
            if (customPayments.IsFailed)
            {
                return Result.Fail("Failed to get custom payments");
            }

            var mapping = new PaymentMethodMapping
            {
                CoreMethods = GetCorePaymentMethods(),
                CustomMethods = customPayments.Value,
                AllMethods = new Dictionary<PaidMode, PaymentMethodInfo>()
            };

            // Build complete mapping
            foreach (var coreMethod in mapping.CoreMethods)
            {
                mapping.AllMethods[coreMethod.PaymentMode] = coreMethod;
            }

            foreach (var customMethod in mapping.CustomMethods)
            {
                mapping.AllMethods[customMethod.PaymentMode] = new PaymentMethodInfo
                {
                    PaymentMode = customMethod.PaymentMode,
                    Name = customMethod.Name,
                    DisplayName = customMethod.DisplayName,
                    Category = PaymentCategory.Custom,
                    IsActive = customMethod.IsActive
                };
            }

            return Result.Ok(mapping);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception creating payment method mappings");
            return Result.Fail($"Payment mapping failed: {ex.Message}");
        }
    }

    private Result ValidateCustomPayments(List<CustomPaymentDefinition> paymentMethods)
    {
        if (paymentMethods.Count > 7) // Max 7 custom (slot 0 is reserved for AFR)
        {
            return Result.Fail("Maximum 7 custom payment methods supported");
        }

        var duplicateNames = paymentMethods
            .GroupBy(p => p.Name.ToUpper())
            .Where(g => g.Count() > 1)
            .Select(g => g.Key);

        if (duplicateNames.Any())
        {
            return Result.Fail($"Duplicate payment method names: {string.Join(", ", duplicateNames)}");
        }

        foreach (var payment in paymentMethods)
        {
            if (string.IsNullOrWhiteSpace(payment.Name))
            {
                return Result.Fail("Payment method name cannot be empty");
            }

            if (payment.Name.Length > 20)
            {
                return Result.Fail($"Payment method name too long: {payment.Name} (max 20 characters)");
            }

            if (payment.Name.ToUpper() == "AFR")
            {
                return Result.Fail("Payment method name 'AFR' is reserved");
            }
        }

        return Result.Ok();
    }

    private async Task CreatePaymentMappingsAsync(
        List<CustomPaymentDefinition> paymentMethods,
        CancellationToken cancellationToken)
    {
        var mappings = new List<PaymentMethodMapping>();

        for (int i = 0; i < paymentMethods.Count; i++)
        {
            var payment = paymentMethods[i];
            var paymentMode = (PaidMode)((int)PaidMode.CustomPayment01 + i);
            
            payment.PaymentMode = paymentMode;
            payment.ConfigurationSlot = i + 1; // +1 because slot 0 is AFR
        }

        await _paymentRepository.SavePaymentMappingsAsync(paymentMethods, cancellationToken);
    }

    private async Task EnrichWithRepositoryDataAsync(
        List<CustomPaymentDefinition> paymentMethods,
        CancellationToken cancellationToken)
    {
        var repositoryData = await _paymentRepository.GetPaymentConfigurationAsync(cancellationToken);
        if (repositoryData != null)
        {
            foreach (var payment in paymentMethods)
            {
                var repositoryPayment = repositoryData.FirstOrDefault(p => p.Name == payment.Name);
                if (repositoryPayment != null)
                {
                    payment.DisplayName = repositoryPayment.DisplayName;
                    payment.Description = repositoryPayment.Description;
                    payment.ValidationRules = repositoryPayment.ValidationRules;
                    payment.BusinessRules = repositoryPayment.BusinessRules;
                }
            }
        }
    }

    private List<PaymentMethodInfo> GetCorePaymentMethods()
    {
        return new List<PaymentMethodInfo>
        {
            new() { PaymentMode = PaidMode.LocalCash, Name = "LocalCash", DisplayName = "Cash", Category = PaymentCategory.Core },
            new() { PaymentMode = PaidMode.CreditCard, Name = "CreditCard", DisplayName = "Credit Card", Category = PaymentCategory.Core },
            new() { PaymentMode = PaidMode.ForeignCash, Name = "ForeignCash", DisplayName = "Euro Cash", Category = PaymentCategory.Core }
        };
    }

    private string FormatDisplayName(string paymentName)
    {
        return paymentName switch
        {
            "CARD" => "Bank Card",
            "VOUCHER" => "Gift Voucher",
            "LOYALTY" => "Loyalty Points",
            "TRANSFER" => "Bank Transfer",
            "MOBILE" => "Mobile Payment",
            "CHECK" => "Check Payment",
            "CREDIT" => "Store Credit",
            _ => paymentName.ToTitleCase()
        };
    }
}

public class CustomPaymentDefinition
{
    public string Name { get; set; } = "";
    public string DisplayName { get; set; } = "";
    public string? Description { get; set; }
    public PaidMode PaymentMode { get; set; }
    public bool IsActive { get; set; } = true;
    public int ConfigurationSlot { get; set; }
    public PaymentValidationRules? ValidationRules { get; set; }
    public PaymentBusinessRules? BusinessRules { get; set; }
}

public class PaymentMethodMapping
{
    public List<PaymentMethodInfo> CoreMethods { get; set; } = new();
    public List<CustomPaymentDefinition> CustomMethods { get; set; } = new();
    public Dictionary<PaidMode, PaymentMethodInfo> AllMethods { get; set; } = new();
}

public class PaymentMethodInfo
{
    public PaidMode PaymentMode { get; set; }
    public string Name { get; set; } = "";
    public string DisplayName { get; set; } = "";
    public PaymentCategory Category { get; set; }
    public bool IsActive { get; set; } = true;
}

public enum PaymentCategory
{
    Core,
    ForeignCurrency,
    Other,
    Custom
}
```

## Payment Validation Rules

### Advanced Payment Validation

```csharp
public class PaymentValidationService
{
    private readonly IPaymentMethodRepository _paymentRepository;
    private readonly ILogger<PaymentValidationService> _logger;

    public async Task<Result> ValidatePaymentAsync(
        PaymentValidationRequest request,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var paymentConfig = await _paymentRepository.GetPaymentConfigurationAsync(cancellationToken);
            var paymentMethod = paymentConfig?.FirstOrDefault(p => p.PaymentMode == request.PaymentMode);

            if (paymentMethod?.ValidationRules == null)
            {
                return Result.Ok(); // No specific rules, allow payment
            }

            var rules = paymentMethod.ValidationRules;
            var errors = new List<string>();

            // Amount validation
            if (rules.MinimumAmount.HasValue && request.Amount < rules.MinimumAmount.Value)
            {
                errors.Add($"Payment amount {request.Amount:C} below minimum {rules.MinimumAmount.Value:C}");
            }

            if (rules.MaximumAmount.HasValue && request.Amount > rules.MaximumAmount.Value)
            {
                errors.Add($"Payment amount {request.Amount:C} exceeds maximum {rules.MaximumAmount.Value:C}");
            }

            // Time-based validation
            if (!IsWithinAllowedTimeRange(rules.AllowedTimeRange))
            {
                errors.Add($"Payment method {paymentMethod.DisplayName} not allowed at this time");
            }

            // Transaction count validation
            if (rules.MaxDailyTransactions.HasValue)
            {
                var dailyCount = await GetDailyTransactionCountAsync(request.PaymentMode, cancellationToken);
                if (dailyCount >= rules.MaxDailyTransactions.Value)
                {
                    errors.Add($"Daily transaction limit reached for {paymentMethod.DisplayName}");
                }
            }

            // User-specific validation
            if (rules.RequiresAuthorization && !request.IsAuthorized)
            {
                errors.Add($"Payment method {paymentMethod.DisplayName} requires authorization");
            }

            // Custom validation rules
            if (rules.CustomValidations?.Any() == true)
            {
                var customErrors = await ApplyCustomValidationsAsync(rules.CustomValidations, request, cancellationToken);
                errors.AddRange(customErrors);
            }

            return errors.Any() ? Result.Fail(errors) : Result.Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during payment validation");
            return Result.Fail($"Payment validation failed: {ex.Message}");
        }
    }

    public async Task<Result<PaymentProcessingRules>> GetPaymentProcessingRulesAsync(
        PaidMode paymentMode,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var paymentConfig = await _paymentRepository.GetPaymentConfigurationAsync(cancellationToken);
            var paymentMethod = paymentConfig?.FirstOrDefault(p => p.PaymentMode == paymentMode);

            if (paymentMethod?.BusinessRules == null)
            {
                return Result.Ok(new PaymentProcessingRules()); // Default rules
            }

            var rules = new PaymentProcessingRules
            {
                RequiresSignature = paymentMethod.BusinessRules.RequiresSignature,
                RequiresReceipt = paymentMethod.BusinessRules.RequiresReceipt,
                RequiresCustomerInfo = paymentMethod.BusinessRules.RequiresCustomerInfo,
                ProcessingTimeout = paymentMethod.BusinessRules.ProcessingTimeout,
                RetryAttempts = paymentMethod.BusinessRules.RetryAttempts,
                AutoReversal = paymentMethod.BusinessRules.AutoReversal,
                NotificationRequired = paymentMethod.BusinessRules.NotificationRequired
            };

            return Result.Ok(rules);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception getting payment processing rules");
            return Result.Fail($"Failed to get processing rules: {ex.Message}");
        }
    }

    private bool IsWithinAllowedTimeRange(TimeRange? timeRange)
    {
        if (timeRange == null) return true;

        var now = DateTime.Now.TimeOfDay;
        return now >= timeRange.StartTime && now <= timeRange.EndTime;
    }

    private async Task<int> GetDailyTransactionCountAsync(
        PaidMode paymentMode,
        CancellationToken cancellationToken)
    {
        // Implementation would query transaction history
        return await Task.FromResult(0);
    }

    private async Task<List<string>> ApplyCustomValidationsAsync(
        List<CustomValidationRule> customValidations,
        PaymentValidationRequest request,
        CancellationToken cancellationToken)
    {
        var errors = new List<string>();

        foreach (var validation in customValidations)
        {
            var result = await ExecuteCustomValidationAsync(validation, request, cancellationToken);
            if (result.IsFailed)
            {
                errors.AddRange(result.Errors);
            }
        }

        return errors;
    }

    private async Task<Result> ExecuteCustomValidationAsync(
        CustomValidationRule validation,
        PaymentValidationRequest request,
        CancellationToken cancellationToken)
    {
        // Implement custom validation logic based on validation.RuleType
        return await Task.FromResult(Result.Ok());
    }
}

public class PaymentValidationRequest
{
    public PaidMode PaymentMode { get; set; }
    public decimal Amount { get; set; }
    public string? UserId { get; set; }
    public DateTime TransactionTime { get; set; } = DateTime.UtcNow;
    public bool IsAuthorized { get; set; }
    public Dictionary<string, object> CustomData { get; set; } = new();
}

public class PaymentValidationRules
{
    public decimal? MinimumAmount { get; set; }
    public decimal? MaximumAmount { get; set; }
    public TimeRange? AllowedTimeRange { get; set; }
    public int? MaxDailyTransactions { get; set; }
    public bool RequiresAuthorization { get; set; }
    public List<CustomValidationRule>? CustomValidations { get; set; }
}

public class PaymentBusinessRules
{
    public bool RequiresSignature { get; set; }
    public bool RequiresReceipt { get; set; } = true;
    public bool RequiresCustomerInfo { get; set; }
    public TimeSpan ProcessingTimeout { get; set; } = TimeSpan.FromSeconds(30);
    public int RetryAttempts { get; set; } = 3;
    public bool AutoReversal { get; set; } = true;
    public bool NotificationRequired { get; set; }
}

public class PaymentProcessingRules
{
    public bool RequiresSignature { get; set; }
    public bool RequiresReceipt { get; set; } = true;
    public bool RequiresCustomerInfo { get; set; }
    public TimeSpan ProcessingTimeout { get; set; } = TimeSpan.FromSeconds(30);
    public int RetryAttempts { get; set; } = 3;
    public bool AutoReversal { get; set; } = true;
    public bool NotificationRequired { get; set; }
}

public class TimeRange
{
    public TimeSpan StartTime { get; set; }
    public TimeSpan EndTime { get; set; }
}

public class CustomValidationRule
{
    public string RuleType { get; set; } = "";
    public Dictionary<string, object> Parameters { get; set; } = new();
    public string ErrorMessage { get; set; } = "";
}
```

## Payment Method Templates

### Predefined Payment Configurations

```csharp
public class PaymentMethodTemplateService
{
    public async Task<Result> ApplyPaymentTemplateAsync(
        PaymentTemplate template,
        CancellationToken cancellationToken = default)
    {
        var paymentMethods = template switch
        {
            PaymentTemplate.Retail => GetRetailPaymentMethods(),
            PaymentTemplate.Restaurant => GetRestaurantPaymentMethods(),
            PaymentTemplate.Hotel => GetHotelPaymentMethods(),
            PaymentTemplate.Pharmacy => GetPharmacyPaymentMethods(),
            PaymentTemplate.GasStation => GetGasStationPaymentMethods(),
            PaymentTemplate.Supermarket => GetSupermarketPaymentMethods(),
            _ => throw new ArgumentException($"Unknown template: {template}")
        };

        var configService = new CustomPaymentConfigurationService(_fiscalPrinter, _paymentRepository, _logger);
        return await configService.ConfigureCustomPaymentMethodsAsync(paymentMethods, cancellationToken);
    }

    private List<CustomPaymentDefinition> GetRetailPaymentMethods()
    {
        return new List<CustomPaymentDefinition>
        {
            new()
            {
                Name = "CARD",
                DisplayName = "Bank Card",
                Description = "Debit/Credit card payments",
                ValidationRules = new PaymentValidationRules
                {
                    MinimumAmount = 1.00m,
                    MaximumAmount = 10000.00m
                }
            },
            new()
            {
                Name = "VOUCHER",
                DisplayName = "Gift Voucher",
                Description = "Store gift vouchers",
                ValidationRules = new PaymentValidationRules
                {
                    RequiresAuthorization = true
                }
            },
            new()
            {
                Name = "LOYALTY",
                DisplayName = "Loyalty Points",
                Description = "Customer loyalty program points",
                ValidationRules = new PaymentValidationRules
                {
                    MinimumAmount = 5.00m,
                    MaximumAmount = 500.00m
                }
            }
        };
    }

    private List<CustomPaymentDefinition> GetRestaurantPaymentMethods()
    {
        return new List<CustomPaymentDefinition>
        {
            new()
            {
                Name = "CARD",
                DisplayName = "Payment Card",
                BusinessRules = new PaymentBusinessRules
                {
                    RequiresSignature = true,
                    ProcessingTimeout = TimeSpan.FromSeconds(45)
                }
            },
            new()
            {
                Name = "VOUCHER",
                DisplayName = "Meal Voucher",
                ValidationRules = new PaymentValidationRules
                {
                    AllowedTimeRange = new TimeRange 
                    { 
                        StartTime = TimeSpan.FromHours(11), 
                        EndTime = TimeSpan.FromHours(15) 
                    }
                }
            },
            new()
            {
                Name = "CORPORATE",
                DisplayName = "Corporate Account",
                BusinessRules = new PaymentBusinessRules
                {
                    RequiresCustomerInfo = true,
                    RequiresSignature = true
                }
            }
        };
    }

    private List<CustomPaymentDefinition> GetHotelPaymentMethods()
    {
        return new List<CustomPaymentDefinition>
        {
            new()
            {
                Name = "ROOM",
                DisplayName = "Room Charge",
                BusinessRules = new PaymentBusinessRules
                {
                    RequiresCustomerInfo = true,
                    RequiresSignature = true
                }
            },
            new()
            {
                Name = "TRANSFER",
                DisplayName = "Bank Transfer",
                ValidationRules = new PaymentValidationRules
                {
                    MinimumAmount = 100.00m,
                    RequiresAuthorization = true
                }
            },
            new()
            {
                Name = "CRYPTO",
                DisplayName = "Cryptocurrency",
                ValidationRules = new PaymentValidationRules
                {
                    MinimumAmount = 50.00m,
                    RequiresAuthorization = true
                }
            }
        };
    }

    private List<CustomPaymentDefinition> GetPharmacyPaymentMethods()
    {
        return new List<CustomPaymentDefinition>
        {
            new()
            {
                Name = "INSURANCE",
                DisplayName = "Health Insurance",
                BusinessRules = new PaymentBusinessRules
                {
                    RequiresCustomerInfo = true,
                    RequiresReceipt = true
                }
            },
            new()
            {
                Name = "PRESCRIPTION",
                DisplayName = "Prescription Card",
                ValidationRules = new PaymentValidationRules
                {
                    RequiresAuthorization = true
                }
            }
        };
    }

    private List<CustomPaymentDefinition> GetGasStationPaymentMethods()
    {
        return new List<CustomPaymentDefinition>
        {
            new()
            {
                Name = "FLEET",
                DisplayName = "Fleet Card",
                BusinessRules = new PaymentBusinessRules
                {
                    RequiresCustomerInfo = true
                }
            },
            new()
            {
                Name = "MOBILE",
                DisplayName = "Mobile Payment",
                ValidationRules = new PaymentValidationRules
                {
                    MaximumAmount = 500.00m
                }
            }
        };
    }

    private List<CustomPaymentDefinition> GetSupermarketPaymentMethods()
    {
        return new List<CustomPaymentDefinition>
        {
            new()
            {
                Name = "CARD",
                DisplayName = "Payment Card"
            },
            new()
            {
                Name = "MOBILE",
                DisplayName = "Mobile Pay"
            },
            new()
            {
                Name = "VOUCHER",
                DisplayName = "Food Voucher"
            },
            new()
            {
                Name = "LOYALTY",
                DisplayName = "Loyalty Points"
            }
        };
    }
}

public enum PaymentTemplate
{
    Retail,
    Restaurant,
    Hotel,
    Pharmacy,
    GasStation,
    Supermarket
}
```

## Blazor Payment Configuration UI

### Payment Configuration Component

```razor
@* PaymentConfigurationComponent.razor *@
@inject CustomPaymentConfigurationService PaymentConfigService
@inject PaymentMethodTemplateService TemplateService

<div class="payment-configuration">
    <div class="row">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">
                    <h5>Custom Payment Methods</h5>
                    <small class="text-muted">Configure up to 7 custom payment methods (slot 1 reserved for AFR)</small>
                </div>
                <div class="card-body">
                    @if (PaymentMethods != null)
                    {
                        <div class="payment-methods-list">
                            @for (int i = 0; i < PaymentMethods.Count; i++)
                            {
                                var index = i;
                                var payment = PaymentMethods[index];
                                
                                <div class="payment-method-item mb-3 p-3 border rounded">
                                    <div class="row">
                                        <div class="col-md-3">
                                            <label>Payment Name:</label>
                                            <input type="text" class="form-control" @bind="payment.Name" 
                                                   maxlength="20" placeholder="e.g., CARD, VOUCHER" />
                                        </div>
                                        <div class="col-md-3">
                                            <label>Display Name:</label>
                                            <input type="text" class="form-control" @bind="payment.DisplayName" 
                                                   placeholder="e.g., Bank Card" />
                                        </div>
                                        <div class="col-md-4">
                                            <label>Description:</label>
                                            <input type="text" class="form-control" @bind="payment.Description" 
                                                   placeholder="Optional description" />
                                        </div>
                                        <div class="col-md-2">
                                            <label>Active:</label><br>
                                            <div class="form-check">
                                                <input type="checkbox" class="form-check-input" @bind="payment.IsActive" />
                                                <label class="form-check-label">Enabled</label>
                                            </div>
                                            <button class="btn btn-sm btn-outline-danger mt-1" 
                                                    @onclick="() => RemovePaymentMethod(index)">
                                                <i class="fas fa-trash"></i>
                                            </button>
                                        </div>
                                    </div>
                                    
                                    <!-- Validation Rules -->
                                    <div class="row mt-2">
                                        <div class="col-md-6">
                                            <h6>Validation Rules</h6>
                                            <div class="row">
                                                <div class="col-md-6">
                                                    <label>Min Amount:</label>
                                                    <input type="number" class="form-control form-control-sm" 
                                                           @bind="payment.ValidationRules.MinimumAmount" 
                                                           step="0.01" placeholder="Optional" />
                                                </div>
                                                <div class="col-md-6">
                                                    <label>Max Amount:</label>
                                                    <input type="number" class="form-control form-control-sm" 
                                                           @bind="payment.ValidationRules.MaximumAmount" 
                                                           step="0.01" placeholder="Optional" />
                                                </div>
                                            </div>
                                            <div class="form-check mt-2">
                                                <input type="checkbox" class="form-check-input" 
                                                       @bind="payment.ValidationRules.RequiresAuthorization" />
                                                <label class="form-check-label">Requires Authorization</label>
                                            </div>
                                        </div>
                                        <div class="col-md-6">
                                            <h6>Business Rules</h6>
                                            <div class="form-check">
                                                <input type="checkbox" class="form-check-input" 
                                                       @bind="payment.BusinessRules.RequiresSignature" />
                                                <label class="form-check-label">Requires Signature</label>
                                            </div>
                                            <div class="form-check">
                                                <input type="checkbox" class="form-check-input" 
                                                       @bind="payment.BusinessRules.RequiresCustomerInfo" />
                                                <label class="form-check-label">Requires Customer Info</label>
                                            </div>
                                            <div class="form-check">
                                                <input type="checkbox" class="form-check-input" 
                                                       @bind="payment.BusinessRules.RequiresReceipt" />
                                                <label class="form-check-label">Requires Receipt</label>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            }
                        </div>
                        
                        <div class="action-buttons">
                            @if (PaymentMethods.Count < 7)
                            {
                                <button class="btn btn-outline-primary" @onclick="AddPaymentMethod">
                                    <i class="fas fa-plus"></i> Add Payment Method
                                </button>
                            }
                            
                            <button class="btn btn-success" @onclick="SaveConfigurationAsync">
                                <i class="fas fa-save"></i> Save Configuration
                            </button>
                            
                            <button class="btn btn-secondary" @onclick="LoadCurrentConfigurationAsync">
                                <i class="fas fa-refresh"></i> Reload
                            </button>
                        </div>
                    }
                    else
                    {
                        <button class="btn btn-primary" @onclick="LoadCurrentConfigurationAsync">
                            Load Current Configuration
                        </button>
                    }
                </div>
            </div>
        </div>
        
        <div class="col-md-4">
            <div class="card">
                <div class="card-header">
                    <h5>Quick Templates</h5>
                </div>
                <div class="card-body">
                    <h6>Industry Templates</h6>
                    <div class="template-buttons">
                        <button class="btn btn-outline-info w-100 mb-2" 
                                @onclick="() => ApplyTemplateAsync(PaymentTemplate.Retail)">
                            <i class="fas fa-store"></i> Retail Store
                        </button>
                        <button class="btn btn-outline-info w-100 mb-2" 
                                @onclick="() => ApplyTemplateAsync(PaymentTemplate.Restaurant)">
                            <i class="fas fa-utensils"></i> Restaurant
                        </button>
                        <button class="btn btn-outline-info w-100 mb-2" 
                                @onclick="() => ApplyTemplateAsync(PaymentTemplate.Hotel)">
                            <i class="fas fa-bed"></i> Hotel
                        </button>
                        <button class="btn btn-outline-info w-100 mb-2" 
                                @onclick="() => ApplyTemplateAsync(PaymentTemplate.Pharmacy)">
                            <i class="fas fa-pills"></i> Pharmacy
                        </button>
                        <button class="btn btn-outline-info w-100 mb-2" 
                                @onclick="() => ApplyTemplateAsync(PaymentTemplate.GasStation)">
                            <i class="fas fa-gas-pump"></i> Gas Station
                        </button>
                        <button class="btn btn-outline-info w-100 mb-2" 
                                @onclick="() => ApplyTemplateAsync(PaymentTemplate.Supermarket)">
                            <i class="fas fa-shopping-cart"></i> Supermarket
                        </button>
                    </div>
                </div>
            </div>
            
            <div class="card mt-3">
                <div class="card-header">
                    <h5>Current Mapping</h5>
                </div>
                <div class="card-body">
                    @if (PaymentMapping != null)
                    {
                        <h6>Core Methods</h6>
                        @foreach (var method in PaymentMapping.CoreMethods)
                        {
                            <div class="mapping-item">
                                <span class="badge badge-primary">@method.PaymentMode</span>
                                @method.DisplayName
                            </div>
                        }
                        
                        <h6 class="mt-3">Custom Methods</h6>
                        @foreach (var method in PaymentMapping.CustomMethods)
                        {
                            <div class="mapping-item">
                                <span class="badge badge-success">@method.PaymentMode</span>
                                @method.DisplayName
                            </div>
                        }
                    }
                </div>
            </div>
        </div>
    </div>
</div>

@code {
    private List<CustomPaymentDefinition>? PaymentMethods { get; set; }
    private PaymentMethodMapping? PaymentMapping { get; set; }

    protected override async Task OnInitializedAsync()
    {
        await LoadCurrentConfigurationAsync();
        await LoadPaymentMappingAsync();
    }

    private async Task LoadCurrentConfigurationAsync()
    {
        try
        {
            var result = await PaymentConfigService.GetConfiguredPaymentMethodsAsync();
            if (result.IsSuccess)
            {
                PaymentMethods = result.Value;
                
                // Ensure we have default validation and business rules
                foreach (var payment in PaymentMethods)
                {
                    payment.ValidationRules ??= new PaymentValidationRules();
                    payment.BusinessRules ??= new PaymentBusinessRules();
                }
            }
            else
            {
                PaymentMethods = new List<CustomPaymentDefinition>();
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Failed to load configuration: {ex.Message}");
            PaymentMethods = new List<CustomPaymentDefinition>();
        }
        
        StateHasChanged();
    }

    private async Task LoadPaymentMappingAsync()
    {
        try
        {
            var result = await PaymentConfigService.GetPaymentMethodMappingsAsync();
            if (result.IsSuccess)
            {
                PaymentMapping = result.Value;
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Failed to load payment mapping: {ex.Message}");
        }
        
        StateHasChanged();
    }

    private void AddPaymentMethod()
    {
        if (PaymentMethods?.Count < 7)
        {
            PaymentMethods.Add(new CustomPaymentDefinition
            {
                ValidationRules = new PaymentValidationRules(),
                BusinessRules = new PaymentBusinessRules()
            });
            StateHasChanged();
        }
    }

    private void RemovePaymentMethod(int index)
    {
        if (PaymentMethods != null && index >= 0 && index < PaymentMethods.Count)
        {
            PaymentMethods.RemoveAt(index);
            StateHasChanged();
        }
    }

    private async Task SaveConfigurationAsync()
    {
        if (PaymentMethods == null) return;

        try
        {
            var activePayments = PaymentMethods.Where(p => !string.IsNullOrWhiteSpace(p.Name)).ToList();
            var result = await PaymentConfigService.ConfigureCustomPaymentMethodsAsync(activePayments);
            
            if (result.IsSuccess)
            {
                await ShowSuccessMessage("Payment configuration saved successfully");
                await LoadPaymentMappingAsync();
            }
            else
            {
                await ShowErrorMessage($"Failed to save configuration: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Error saving configuration: {ex.Message}");
        }
    }

    private async Task ApplyTemplateAsync(PaymentTemplate template)
    {
        try
        {
            var result = await TemplateService.ApplyPaymentTemplateAsync(template);
            if (result.IsSuccess)
            {
                await ShowSuccessMessage($"Applied {template} template successfully");
                await LoadCurrentConfigurationAsync();
                await LoadPaymentMappingAsync();
            }
            else
            {
                await ShowErrorMessage($"Failed to apply template: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Error applying template: {ex.Message}");
        }
    }
}
```

## Best Practices

### Payment Configuration

1. **Naming Convention**: Use consistent, descriptive payment method names
2. **Validation Rules**: Implement appropriate validation for each payment type
3. **Business Rules**: Define clear business rules for payment processing
4. **Documentation**: Document custom payment method purposes and usage
5. **Testing**: Thoroughly test payment configurations before deployment

### Configuration Management

1. **Backup**: Always backup current configuration before changes
2. **Versioning**: Track configuration changes and versions
3. **Rollback**: Implement rollback procedures for failed configurations
4. **Monitoring**: Monitor payment method usage and success rates
5. **Security**: Secure payment configuration data appropriately

### Integration Patterns

1. **Mapping**: Maintain clear mapping between payment modes and business logic
2. **Validation**: Implement comprehensive payment validation
3. **Error Handling**: Handle configuration errors gracefully
4. **Performance**: Cache payment configurations for better performance
5. **Compliance**: Ensure payment configurations meet regulatory requirements

## Related Topics

- **[Payment Methods](../Core-Concepts/Payment-Methods.md)** - Complete payment method overview
- **[Payment Processing](../System-Management/Payment-Processing.md)** - Payment transaction handling
- **[Currency Configuration](Currency-Configuration.md)** - Multi-currency setup
- **[System Configuration](System-Configuration.md)** - General system settings
