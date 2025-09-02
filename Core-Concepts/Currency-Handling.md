# Currency Handling

The CronisNext Fiscal Printer Library provides comprehensive **multi-currency support** with automatic conversion, exchange rate management, and real-time currency validation for international business operations.

## Currency Architecture

The system supports **multiple currency layers** with different purposes and configuration requirements:

```mermaid
graph TD
    A[Currency System] → B[Local Currency<br/>Primary]
    A → C[Euro Currency<br/>Built-in]
    A → D[Custom Currencies<br/>Up to 5]
    
    B → E[Direct Processing]
    C → F[Configurable Rate]
    D → G[Custom Rates]
    
    F → H[Auto Conversion]
    G → H
    H → I[Local Currency Reporting]
```

## Local Currency (Base Currency)

The **local currency** serves as the foundation for all fiscal operations:

### Characteristics
- **Primary currency** for all calculations and reporting
- **No conversion required** - direct processing
- **Cash drawer impact** - direct balance updates
- **Tax calculations** - base for all VAT computations
- **Change amounts** - always given in local currency

### Usage
```csharp
var localPayment = new Receipt.Payment
{
    Amount = 1500.00m,  // 1500 in local currency
    PaidMode = PaidMode.LocalCash
};
```

## Euro Currency (Built-in Support)

**Euro** has special built-in support with dedicated configuration:

### Configuration

**Set Euro Exchange Rate:**
```csharp
// Set exchange rate: 1 EUR = 405.50 local currency units
await _fiscalPrinter.SetEuroRateAsync(405.50m, cancellationToken);
```

**Read Current Euro Rate:**
```csharp
var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
if (euroRateResult.IsSuccess)
{
    Console.WriteLine($"Current Euro rate: 1 EUR = {euroRateResult.Value} local currency");
}
```

### Euro Transaction Processing

**Euro Payment:**
```csharp
var euroPayment = new Receipt.Payment
{
    Amount = 25.00m,                    // 25 EUR
    PaidMode = PaidMode.ForeignCash     // Automatically converted
};

// Automatic conversion: 25 EUR × 405.50 = 10,137.50 local currency
```

**Euro Validation:**
```csharp
public async Task<Result> ValidateEuroPaymentAsync(
    decimal euroAmount,
    CancellationToken cancellationToken)
{
    var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
    if (euroRateResult.IsFailed)
    {
        return Result.Fail("Euro exchange rate not configured");
    }
    
    if (euroRateResult.Value <= 0)
    {
        return Result.Fail("Invalid Euro exchange rate");
    }
    
    var localEquivalent = euroAmount * euroRateResult.Value;
    Console.WriteLine($"{euroAmount} EUR = {localEquivalent:N2} local currency");
    
    return Result.Ok();
}
```

## Custom Foreign Currencies

Support for **up to 5 additional foreign currencies** beyond Euro:

### Supported Custom Currencies

| Payment Mode | Code | Purpose |
|--------------|------|---------|
| `CustomForeignCurrency01` | F1 | First custom currency (e.g., USD) |
| `CustomForeignCurrency02` | F2 | Second custom currency (e.g., GBP) |
| `CustomForeignCurrency03` | F3 | Third custom currency (e.g., CHF) |
| `CustomForeignCurrency04` | F4 | Fourth custom currency (e.g., JPY) |
| `CustomForeignCurrency05` | F5 | Fifth custom currency (e.g., CAD) |

### Configuration

**Set Multiple Custom Currencies:**
```csharp
public async Task<Result> ConfigureCustomCurrenciesAsync(
    CancellationToken cancellationToken)
{
    var currencies = new List<Currency>
    {
        new Currency { Name = "USD", ExchangeRate = 380.00m },  // US Dollar
        new Currency { Name = "GBP", ExchangeRate = 485.75m },  // British Pound
        new Currency { Name = "CHF", ExchangeRate = 425.30m },  // Swiss Franc
        new Currency { Name = "JPY", ExchangeRate = 2.65m },    // Japanese Yen
        new Currency { Name = "CAD", ExchangeRate = 285.40m }   // Canadian Dollar
    };
    
    return await _fiscalPrinter.SetCustomForeignCurrencyAsync(currencies, cancellationToken);
}
```

**Read Current Custom Currencies:**
```csharp
var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
if (customCurrenciesResult.IsSuccess)
{
    Console.WriteLine("Configured custom currencies:");
    for (int i = 0; i < customCurrenciesResult.Value.Count; i++)
    {
        var currency = customCurrenciesResult.Value[i];
        var paymentMode = (PaidMode)((int)PaidMode.CustomForeignCurrency01 + i);
        Console.WriteLine($"{paymentMode}: {currency.Name} = {currency.ExchangeRate}");
    }
}
```

### Custom Currency Transactions

**Use Custom Currency in Payment:**
```csharp
var usdPayment = new Receipt.Payment
{
    Amount = 100.00m,                               // 100 USD
    PaidMode = PaidMode.CustomForeignCurrency01     // USD (F1)
};

// Automatic conversion: 100 USD × 380.00 = 38,000 local currency
```

**Multi-Currency Transaction:**
```csharp
var multiCurrencyPayments = new[]
{
    new Receipt.Payment { Amount = 50.00m, PaidMode = PaidMode.ForeignCash },              // 50 EUR
    new Receipt.Payment { Amount = 100.00m, PaidMode = PaidMode.CustomForeignCurrency01 }, // 100 USD  
    new Receipt.Payment { Amount = 75.00m, PaidMode = PaidMode.CustomForeignCurrency02 },  // 75 GBP
    new Receipt.Payment { Amount = 2000.00m, PaidMode = PaidMode.LocalCash }               // Local remainder
};
```

## Exchange Rate Management

### Real-Time Rate Updates

**Update All Exchange Rates:**
```csharp
public class CurrencyRateManager
{
    public async Task<Result> UpdateAllExchangeRatesAsync(
        Dictionary<string, decimal> newRates,
        CancellationToken cancellationToken)
    {
        var results = new List<Result>();
        
        // Update Euro rate if provided
        if (newRates.TryGetValue("EUR", out var euroRate))
        {
            var euroResult = await _fiscalPrinter.SetEuroRateAsync(euroRate, cancellationToken);
            results.Add(euroResult);
        }
        
        // Update custom currencies
        var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
        if (customCurrenciesResult.IsSuccess)
        {
            var updatedCurrencies = customCurrenciesResult.Value.Select(currency =>
                new Currency
                {
                    Name = currency.Name,
                    ExchangeRate = newRates.TryGetValue(currency.Name, out var rate) 
                        ? rate 
                        : currency.ExchangeRate
                }).ToList();
            
            var updateResult = await _fiscalPrinter.SetCustomForeignCurrencyAsync(updatedCurrencies, cancellationToken);
            results.Add(updateResult);
        }
        
        // Check if any updates failed
        var failedResults = results.Where(r => r.IsFailed).ToList();
        return failedResults.Any() 
            ? Result.Fail(failedResults.SelectMany(r => r.Errors).ToList())
            : Result.Ok();
    }
}
```

**Scheduled Rate Updates:**
```csharp
public class ExchangeRateUpdateService : BackgroundService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IExchangeRateProvider _rateProvider;
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                // Update rates every hour
                await UpdateExchangeRatesAsync(stoppingToken);
                await Task.Delay(TimeSpan.FromHours(1), stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error updating exchange rates");
                await Task.Delay(TimeSpan.FromMinutes(15), stoppingToken);
            }
        }
    }
    
    private async Task UpdateExchangeRatesAsync(CancellationToken cancellationToken)
    {
        // Fetch latest rates from external provider
        var latestRates = await _rateProvider.GetLatestRatesAsync(cancellationToken);
        
        if (latestRates.ContainsKey("EUR"))
        {
            await _fiscalPrinter.SetEuroRateAsync(latestRates["EUR"], cancellationToken);
        }
        
        // Update custom currencies
        var customRates = latestRates.Where(r => r.Key != "EUR").ToList();
        if (customRates.Any())
        {
            var currencies = customRates.Select(r => new Currency 
            { 
                Name = r.Key, 
                ExchangeRate = r.Value 
            }).ToList();
            
            await _fiscalPrinter.SetCustomForeignCurrencyAsync(currencies, cancellationToken);
        }
    }
}
```

## Currency Conversion

### Automatic Conversion

The fiscal printer automatically converts foreign currencies to local currency equivalents:

**Conversion Flow:**
```mermaid
graph LR
    A[Foreign Payment] → B[Identify Currency]
    B → C[Get Exchange Rate]
    C → D[Calculate Local Equivalent]
    D → E[Update Cash Drawer]
    E → F[Generate Receipt]
    
    G[Rate Validation] -.-> C
    H[Rounding Rules] -.-> D
```

### Manual Conversion Calculation

**Convert Any Currency to Local:**
```csharp
public async Task<Result<CurrencyConversionResult>> ConvertToLocalCurrencyAsync(
    decimal foreignAmount,
    string currencyCode,
    CancellationToken cancellationToken)
{
    if (currencyCode.Equals("LOCAL", StringComparison.OrdinalIgnoreCase))
    {
        return Result.Ok(new CurrencyConversionResult
        {
            OriginalAmount = foreignAmount,
            OriginalCurrency = currencyCode,
            LocalAmount = foreignAmount,
            ExchangeRate = 1.0m,
            ConversionTime = DateTime.UtcNow
        });
    }
    
    if (currencyCode.Equals("EUR", StringComparison.OrdinalIgnoreCase))
    {
        var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
        if (euroRateResult.IsFailed)
            return Result.Fail("Euro exchange rate not available");
            
        return Result.Ok(new CurrencyConversionResult
        {
            OriginalAmount = foreignAmount,
            OriginalCurrency = "EUR",
            LocalAmount = foreignAmount * euroRateResult.Value,
            ExchangeRate = euroRateResult.Value,
            ConversionTime = DateTime.UtcNow
        });
    }
    
    // Check custom currencies
    var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
    if (customCurrenciesResult.IsSuccess)
    {
        var currency = customCurrenciesResult.Value
            .FirstOrDefault(c => c.Name.Equals(currencyCode, StringComparison.OrdinalIgnoreCase));
            
        if (currency != null)
        {
            return Result.Ok(new CurrencyConversionResult
            {
                OriginalAmount = foreignAmount,
                OriginalCurrency = currency.Name,
                LocalAmount = foreignAmount * currency.ExchangeRate,
                ExchangeRate = currency.ExchangeRate,
                ConversionTime = DateTime.UtcNow
            });
        }
    }
    
    return Result.Fail($"Currency '{currencyCode}' not configured");
}

public class CurrencyConversionResult
{
    public decimal OriginalAmount { get; set; }
    public string OriginalCurrency { get; set; } = "";
    public decimal LocalAmount { get; set; }
    public decimal ExchangeRate { get; set; }
    public DateTime ConversionTime { get; set; }
}
```

## Multi-Currency Transaction Processing

### Transaction Validation

**Validate Multi-Currency Receipt:**
```csharp
public async Task<Result> ValidateMultiCurrencyReceiptAsync(
    Receipt receipt,
    CancellationToken cancellationToken)
{
    var totalLocalAmount = 0m;
    var conversionDetails = new List<string>();
    
    foreach (var payment in receipt.Payments)
    {
        var localAmount = await ConvertPaymentToLocalAsync(payment, cancellationToken);
        if (localAmount.IsFailed)
            return localAmount;
            
        totalLocalAmount += localAmount.Value.LocalAmount;
        
        if (localAmount.Value.ExchangeRate != 1.0m)
        {
            conversionDetails.Add(
                $"{payment.Amount} {localAmount.Value.OriginalCurrency} = " +
                $"{localAmount.Value.LocalAmount:N2} local (rate: {localAmount.Value.ExchangeRate})");
        }
    }
    
    // Validate total matches receipt amount
    if (Math.Abs(totalLocalAmount - receipt.TotalAmount) > 0.01m)
    {
        return Result.Fail(
            $"Payment total mismatch: Expected {receipt.TotalAmount:N2}, " +
            $"Got {totalLocalAmount:N2} (after conversion)");
    }
    
    if (conversionDetails.Any())
    {
        _logger.LogInformation("Currency conversions: {Conversions}", 
            string.Join("; ", conversionDetails));
    }
    
    return Result.Ok();
}

private async Task<Result<CurrencyConversionResult>> ConvertPaymentToLocalAsync(
    Receipt.Payment payment,
    CancellationToken cancellationToken)
{
    return payment.PaidMode switch
    {
        PaidMode.LocalCash => Result.Ok(new CurrencyConversionResult
        {
            OriginalAmount = payment.Amount,
            OriginalCurrency = "LOCAL",
            LocalAmount = payment.Amount,
            ExchangeRate = 1.0m
        }),
        
        PaidMode.ForeignCash => await ConvertToLocalCurrencyAsync(payment.Amount, "EUR", cancellationToken),
        
        var mode when mode >= PaidMode.CustomForeignCurrency01 && mode <= PaidMode.CustomForeignCurrency05
            => await ConvertCustomCurrencyPaymentAsync(payment, cancellationToken),
            
        _ => Result.Ok(new CurrencyConversionResult
        {
            OriginalAmount = payment.Amount,
            OriginalCurrency = "LOCAL",
            LocalAmount = payment.Amount,
            ExchangeRate = 1.0m
        })
    };
}
```

### Change Calculation with Multiple Currencies

**Calculate Change for Multi-Currency Payment:**
```csharp
public async Task<Result<ChangeCalculationResult>> CalculateMultiCurrencyChangeAsync(
    List<Receipt.Payment> payments,
    decimal totalDue,
    CancellationToken cancellationToken)
{
    var result = new ChangeCalculationResult();
    var totalPaidLocal = 0m;
    
    foreach (var payment in payments)
    {
        var conversionResult = await ConvertPaymentToLocalAsync(payment, cancellationToken);
        if (conversionResult.IsFailed)
            return Result.Fail(conversionResult.Errors);
        
        totalPaidLocal += conversionResult.Value.LocalAmount;
        
        // Track foreign currency details for receipt printing
        if (conversionResult.Value.ExchangeRate != 1.0m)
        {
            result.ForeignCurrencyDetails.Add(new ForeignCurrencyDetail
            {
                PaymentMethod = payment.PaidMode,
                ForeignAmount = payment.Amount,
                ForeignCurrency = conversionResult.Value.OriginalCurrency,
                LocalEquivalent = conversionResult.Value.LocalAmount,
                ExchangeRate = conversionResult.Value.ExchangeRate,
                ConversionTime = conversionResult.Value.ConversionTime
            });
        }
    }
    
    result.TotalPaidLocal = totalPaidLocal;
    result.TotalDue = totalDue;
    result.ChangeAmount = Math.Max(0, totalPaidLocal - totalDue);
    result.IsExactPayment = Math.Abs(totalPaidLocal - totalDue) < 0.01m;
    
    return Result.Ok(result);
}

public class ChangeCalculationResult
{
    public decimal TotalPaidLocal { get; set; }
    public decimal TotalDue { get; set; }
    public decimal ChangeAmount { get; set; }
    public bool IsExactPayment { get; set; }
    public List<ForeignCurrencyDetail> ForeignCurrencyDetails { get; set; } = [];
}

public class ForeignCurrencyDetail
{
    public PaidMode PaymentMethod { get; set; }
    public decimal ForeignAmount { get; set; }
    public string ForeignCurrency { get; set; } = "";
    public decimal LocalEquivalent { get; set; }
    public decimal ExchangeRate { get; set; }
    public DateTime ConversionTime { get; set; }
}
```

## Currency Validation and Error Handling

### Validation Rules

**Comprehensive Currency Validation:**
```csharp
public async Task<Result> ValidateCurrencyConfigurationAsync(
    CancellationToken cancellationToken)
{
    var validationErrors = new List<string>();
    
    // Validate Euro configuration
    var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
    if (euroRateResult.IsFailed || euroRateResult.Value <= 0)
    {
        validationErrors.Add("Euro exchange rate not configured or invalid");
    }
    
    // Validate custom currencies
    var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
    if (customCurrenciesResult.IsSuccess)
    {
        foreach (var currency in customCurrenciesResult.Value)
        {
            if (string.IsNullOrWhiteSpace(currency.Name))
            {
                validationErrors.Add("Currency name cannot be empty");
            }
            
            if (currency.ExchangeRate <= 0)
            {
                validationErrors.Add($"Invalid exchange rate for {currency.Name}: {currency.ExchangeRate}");
            }
            
            if (currency.Name.Length > 3)
            {
                validationErrors.Add($"Currency code '{currency.Name}' should be 3 characters or less");
            }
        }
        
        // Check for duplicate currency codes
        var duplicates = customCurrenciesResult.Value
            .GroupBy(c => c.Name.ToUpperInvariant())
            .Where(g => g.Count() > 1)
            .Select(g => g.Key);
            
        foreach (var duplicate in duplicates)
        {
            validationErrors.Add($"Duplicate currency code: {duplicate}");
        }
    }
    
    return validationErrors.Any() 
        ? Result.Fail(validationErrors) 
        : Result.Ok();
}
```

### Error Recovery

**Handle Currency Errors Gracefully:**
```csharp
public async Task<Result<decimal>> SafeCurrencyConversionAsync(
    decimal amount,
    PaidMode paymentMode,
    CancellationToken cancellationToken)
{
    try
    {
        switch (paymentMode)
        {
            case PaidMode.ForeignCash:
                var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
                if (euroRateResult.IsFailed)
                {
                    _logger.LogWarning("Euro rate unavailable, treating as local currency");
                    return Result.Ok(amount); // Fallback to local currency
                }
                return Result.Ok(amount * euroRateResult.Value);
                
            case var mode when mode >= PaidMode.CustomForeignCurrency01 && mode <= PaidMode.CustomForeignCurrency05:
                var customResult = await ConvertCustomCurrencyAsync(amount, mode, cancellationToken);
                if (customResult.IsFailed)
                {
                    _logger.LogWarning("Custom currency rate unavailable for {PaymentMode}, treating as local currency", mode);
                    return Result.Ok(amount); // Fallback to local currency
                }
                return customResult;
                
            default:
                return Result.Ok(amount); // Local currency or non-foreign payment
        }
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Exception during currency conversion for {PaymentMode}", paymentMode);
        return Result.Ok(amount); // Fallback to local currency
    }
}
```

## Best Practices

### Exchange Rate Management

1. **Regular Updates**: Update exchange rates frequently (hourly or daily)
2. **Validation**: Validate rates before applying them
3. **Fallback**: Have fallback strategies for rate service failures
4. **Logging**: Log all rate changes for audit purposes
5. **Monitoring**: Monitor for significant rate fluctuations

### Transaction Processing

1. **Validation**: Always validate currency configurations before transactions
2. **Rounding**: Use consistent rounding rules for conversions
3. **Documentation**: Clearly document conversion details on receipts
4. **Error Handling**: Implement graceful fallbacks for currency errors
5. **Testing**: Test with various currency combinations

### Security and Compliance

1. **Rate Sources**: Use reliable exchange rate providers
2. **Audit Trail**: Maintain complete audit trail of all currency operations
3. **Access Control**: Limit who can modify exchange rates
4. **Backup**: Regular backups of currency configurations
5. **Monitoring**: Monitor for unusual currency transaction patterns

## Related Topics

- **[Payment Methods](Payment-Methods.md)** - Complete payment method configuration
- **[Sales Receipts](../Document-Processing/Sales-Receipts.md)** - Using multi-currency in receipts
- **[Payment Processing](../System-Management/Payment-Processing.md)** - Transaction processing with currencies
- **[Currency Configuration](../Configuration/Currency-Configuration.md)** - Advanced currency setup
