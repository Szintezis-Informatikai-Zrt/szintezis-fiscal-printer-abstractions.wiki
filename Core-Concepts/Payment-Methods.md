# Payment Methods

The CronisNext Fiscal Printer Library supports **24 different payment methods** to accommodate diverse business requirements and customer preferences. This comprehensive payment system enables everything from simple cash transactions to complex multi-currency payments.

## Payment Method Architecture

The payment system is organized into **four distinct categories** with specific purposes and configuration requirements:

```mermaid
graph TD
    A[24 Payment Methods] → B[Core Payments - 3]
    A → C[Foreign Currencies - 5]
    A → D[Other Payments - 8]
    A → E[Custom Payments - 8]
    
    B → F[LocalCash, CreditCard, ForeignCash]
    C → G[CustomForeignCurrency01-05]
    D → H[OtherPayment01-08]
    E → I[CustomPayment01-08]
```

## Core Payment Types (3 Methods)

These are the **fundamental payment methods** available in every fiscal printer installation:

### LocalCash ("P")
```csharp
PaidMode.LocalCash
```
- **Purpose**: Local currency cash transactions
- **Configuration**: None required
- **Cash Drawer**: Direct impact on drawer balance
- **Change**: Automatic change calculation supported
- **Usage**: Standard cash payments in local currency

### CreditCard ("N")
```csharp
PaidMode.CreditCard
```
- **Purpose**: Credit and debit card transactions
- **Configuration**: None required
- **Cash Drawer**: No impact (electronic payment)
- **Change**: Typically exact amount transactions
- **Usage**: All card-based payments

### ForeignCash ("F0")
```csharp
PaidMode.ForeignCash
```
- **Purpose**: Euro currency transactions
- **Configuration**: Euro exchange rate required
- **Cash Drawer**: Converted to local currency equivalent
- **Change**: Given in local currency
- **Usage**: Euro cash payments with automatic conversion

### Core Payment Example
```csharp
var payments = new[]
{
    new Receipt.Payment { Amount = 1000.00m, PaidMode = PaidMode.LocalCash },
    new Receipt.Payment { Amount = 50.00m, PaidMode = PaidMode.CreditCard },
    new Receipt.Payment { Amount = 10.00m, PaidMode = PaidMode.ForeignCash } // 10 EUR
};
```

## Foreign Currencies (5 Custom Methods)

Additional foreign currency support beyond Euro:

### CustomForeignCurrency01-05 ("F1" to "F5")
```csharp
PaidMode.CustomForeignCurrency01  // "F1" - First custom currency
PaidMode.CustomForeignCurrency02  // "F2" - Second custom currency
PaidMode.CustomForeignCurrency03  // "F3" - Third custom currency
PaidMode.CustomForeignCurrency04  // "F4" - Fourth custom currency
PaidMode.CustomForeignCurrency05  // "F5" - Fifth custom currency
```

### Configuration Requirements

**Set Exchange Rates:**
```csharp
await _fiscalPrinter.SetCustomForeignCurrencyAsync(
    currencies: [
        new Currency { Name = "USD", ExchangeRate = 380.00m },  // F1
        new Currency { Name = "GBP", ExchangeRate = 485.00m },  // F2
        new Currency { Name = "CHF", ExchangeRate = 425.00m },  // F3
        new Currency { Name = "JPY", ExchangeRate = 2.65m },    // F4
        new Currency { Name = "CAD", ExchangeRate = 285.00m }   // F5
    ],
    cancellationToken);
```

**Usage in Transactions:**
```csharp
var payment = new Receipt.Payment
{
    Amount = 100.00m,  // 100 USD
    PaidMode = PaidMode.CustomForeignCurrency01  // Automatically converted
};
```

### Foreign Currency Features

- **Automatic Conversion**: Real-time conversion to local currency
- **Exchange Rate Management**: Configurable and updateable rates
- **Reporting**: Both foreign amount and local equivalent tracked
- **Validation**: Exchange rate must be configured before use

## Other Payment Methods (8 Predefined)

Pre-configured payment methods for common business scenarios:

### OtherPayment01-08 ("O1" to "O8")
```csharp
PaidMode.OtherPayment01     // "O1" - Vouchers, gift cards
PaidMode.OtherPayment02     // "O2" - Loyalty points
PaidMode.OtherPayment03     // "O3" - Store credit
PaidMode.OtherPayment04     // "O4" - Corporate account
PaidMode.OtherPayment05     // "O5" - Other method 5
PaidMode.OtherPayment06     // "O6" - Other method 6
PaidMode.OtherPayment07     // "O7" - Other method 7
PaidMode.OtherPayment08     // "O8" - Other method 8
```

### Common Use Cases

| Payment Method | Typical Usage | Business Type |
|----------------|---------------|---------------|
| **OtherPayment01** | Gift cards, vouchers | Retail stores |
| **OtherPayment02** | Loyalty points | Customer loyalty programs |
| **OtherPayment03** | Store credit | Returns and exchanges |
| **OtherPayment04** | Corporate accounts | B2B transactions |
| **OtherPayment05-08** | Custom business needs | Various |

### Other Payment Example
```csharp
var loyaltyPayment = new Receipt.Payment
{
    Amount = 500.00m,
    PaidMode = PaidMode.OtherPayment02  // Loyalty points
};
```

## Custom Payment Methods (8 Configurable)

Fully customizable payment methods for business-specific requirements:

### CustomPayment01-08 ("U1" to "U8")
```csharp
PaidMode.CustomPayment01    // "U1" - First custom (must be "AFR")
PaidMode.CustomPayment02    // "U2" - Second custom
PaidMode.CustomPayment03    // "U3" - Third custom
PaidMode.CustomPayment04    // "U4" - Fourth custom
PaidMode.CustomPayment05    // "U5" - Fifth custom
PaidMode.CustomPayment06    // "U6" - Sixth custom
PaidMode.CustomPayment07    // "U7" - Seventh custom
PaidMode.CustomPayment08    // "U8" - Eighth custom
```

### Configuration Requirements

**Mandatory First Payment:**
```csharp
// First custom payment MUST be "AFR" for regulatory compliance
var customPaymentNames = new List<string>
{
    "AFR",              // REQUIRED as first payment
    "Bank Transfer",    // CustomPayment02
    "Mobile Pay",       // CustomPayment03
    "Corporate Card",   // CustomPayment04
    "Digital Wallet",   // CustomPayment05
    "Crypto Payment",   // CustomPayment06
    "Store Account",    // CustomPayment07
    "Employee Discount" // CustomPayment08
};

await _fiscalPrinter.WriteCustomPaymentNameAsync(customPaymentNames, cancellationToken);
```

### Configuration Validation

```csharp
public async Task<Result> ConfigureCustomPaymentsAsync(
    List<string> paymentNames,
    CancellationToken cancellationToken)
{
    // Validate first payment
    if (paymentNames.Count > 0 && paymentNames[0] != "AFR")
    {
        return Result.Fail("First custom payment must be 'AFR' for regulatory compliance");
    }
    
    // Validate length constraints
    var invalidNames = paymentNames.Where(name => name.Length > 13).ToList();
    if (invalidNames.Any())
    {
        return Result.Fail($"Payment names exceed 13 character limit: {string.Join(", ", invalidNames)}");
    }
    
    // Validate count
    if (paymentNames.Count > 8)
    {
        return Result.Fail("Maximum 8 custom payment methods allowed");
    }
    
    return await _fiscalPrinter.WriteCustomPaymentNameAsync(paymentNames, cancellationToken);
}
```

### Reading Current Configuration

```csharp
public async Task<Result<List<string>>> GetConfiguredPaymentsAsync(
    CancellationToken cancellationToken)
{
    var result = await _fiscalPrinter.ReadCustomPaymentNameAsync(cancellationToken);
    
    if (result.IsSuccess)
    {
        Console.WriteLine("Configured custom payments:");
        for (int i = 0; i < result.Value.Count; i++)
        {
            var paymentMode = (PaidMode)((int)PaidMode.CustomPayment01 + i);
            Console.WriteLine($"{paymentMode}: {result.Value[i]}");
        }
    }
    
    return result;
}
```

## Payment Method Selection Strategies

### Business Type Recommendations

**Retail Store:**
```csharp
var retailPayments = new[]
{
    "AFR",           // Required
    "Gift Card",     // Store gift cards
    "Store Credit",  // Returns/exchanges
    "Loyalty Points" // Customer rewards
};
```

**Restaurant:**
```csharp
var restaurantPayments = new[]
{
    "AFR",              // Required
    "Meal Vouchers",    // Employee benefits
    "Corporate Tab",    // Business accounts
    "Delivery App"      // Third-party delivery
};
```

**B2B Service Provider:**
```csharp
var b2bPayments = new[]
{
    "AFR",              // Required
    "Bank Transfer",    // Direct transfers
    "Corporate Account", // Account customers
    "Invoice Payment"   // Deferred payment
};
```

### Payment Validation

Validate payment methods before processing:

```csharp
public async Task<Result> ValidatePaymentMethodAsync(
    PaidMode paymentMode,
    decimal amount,
    CancellationToken cancellationToken)
{
    switch (paymentMode)
    {
        case PaidMode.LocalCash:
            return ValidateLocalCashPayment(amount);
            
        case PaidMode.ForeignCash:
            return await ValidateForeignCashAsync(cancellationToken);
            
        case var mode when mode >= PaidMode.CustomPayment01 && mode <= PaidMode.CustomPayment08:
            return await ValidateCustomPaymentAsync(mode, cancellationToken);
            
        case var mode when mode >= PaidMode.CustomForeignCurrency01 && mode <= PaidMode.CustomForeignCurrency05:
            return await ValidateCustomCurrencyAsync(mode, cancellationToken);
            
        default:
            return Result.Ok();
    }
}

private async Task<Result> ValidateCustomPaymentAsync(
    PaidMode paymentMode,
    CancellationToken cancellationToken)
{
    var customPaymentsResult = await _fiscalPrinter.ReadCustomPaymentNameAsync(cancellationToken);
    if (customPaymentsResult.IsFailed)
        return customPaymentsResult;
    
    var paymentIndex = (int)paymentMode - (int)PaidMode.CustomPayment01;
    if (paymentIndex >= customPaymentsResult.Value.Count)
    {
        return Result.Fail($"Custom payment method {paymentMode} not configured");
    }
    
    return Result.Ok();
}
```

## Multi-Currency Payment Processing

### Exchange Rate Management

**Configure All Currencies:**
```csharp
public async Task<Result> SetupCompleteCurrencyConfigurationAsync(
    CancellationToken cancellationToken)
{
    // Set Euro rate (built-in currency)
    var euroResult = await _fiscalPrinter.SetEuroRateAsync(405.50m, cancellationToken);
    if (euroResult.IsFailed) return euroResult;
    
    // Set custom foreign currencies
    var customCurrencies = new List<Currency>
    {
        new Currency { Name = "USD", ExchangeRate = 380.00m },
        new Currency { Name = "GBP", ExchangeRate = 485.75m },
        new Currency { Name = "CHF", ExchangeRate = 425.30m }
    };
    
    return await _fiscalPrinter.SetCustomForeignCurrencyAsync(customCurrencies, cancellationToken);
}
```

**Real-Time Rate Updates:**
```csharp
public async Task<Result> UpdateExchangeRatesAsync(
    Dictionary<string, decimal> newRates,
    CancellationToken cancellationToken)
{
    // Update Euro rate if provided
    if (newRates.TryGetValue("EUR", out var euroRate))
    {
        var euroResult = await _fiscalPrinter.SetEuroRateAsync(euroRate, cancellationToken);
        if (euroResult.IsFailed) return euroResult;
    }
    
    // Update custom currencies
    var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
    if (customCurrenciesResult.IsFailed) return customCurrenciesResult;
    
    var updatedCurrencies = customCurrenciesResult.Value.Select(currency =>
        new Currency
        {
            Name = currency.Name,
            ExchangeRate = newRates.TryGetValue(currency.Name, out var rate) ? rate : currency.ExchangeRate
        }).ToList();
    
    return await _fiscalPrinter.SetCustomForeignCurrencyAsync(updatedCurrencies, cancellationToken);
}
```

### Currency Conversion

**Automatic Conversion:**
```csharp
public async Task<Result<decimal>> ConvertToLocalCurrencyAsync(
    decimal foreignAmount,
    PaidMode paymentMode,
    CancellationToken cancellationToken)
{
    switch (paymentMode)
    {
        case PaidMode.ForeignCash:
            var euroRate = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
            return euroRate.IsSuccess 
                ? Result.Ok(foreignAmount * euroRate.Value)
                : Result.Fail("Euro rate not configured");
                
        case var mode when mode >= PaidMode.CustomForeignCurrency01 && mode <= PaidMode.CustomForeignCurrency05:
            var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
            if (customCurrenciesResult.IsFailed) return Result.Fail(customCurrenciesResult.Errors);
            
            var currencyIndex = (int)mode - (int)PaidMode.CustomForeignCurrency01;
            if (currencyIndex < customCurrenciesResult.Value.Count)
            {
                var currency = customCurrenciesResult.Value[currencyIndex];
                return Result.Ok(foreignAmount * currency.ExchangeRate);
            }
            return Result.Fail("Custom currency not configured");
            
        default:
            return Result.Ok(foreignAmount); // Already local currency
    }
}
```

## Advanced Payment Scenarios

### Split Payments

Handle transactions with multiple payment methods:

```csharp
public async Task<Result<PrintResponse>> ProcessSplitPaymentAsync(
    Receipt receipt,
    List<PaymentInfo> paymentMethods,
    CancellationToken cancellationToken)
{
    // Validate payment total matches receipt total
    var totalPaid = 0m;
    var payments = new List<Receipt.Payment>();
    
    foreach (var payment in paymentMethods)
    {
        // Validate payment method
        var validationResult = await ValidatePaymentMethodAsync(
            payment.PaymentMethod, payment.Amount, cancellationToken);
        if (validationResult.IsFailed) return Result.Fail(validationResult.Errors);
        
        // Convert foreign currencies
        var localAmount = await ConvertToLocalCurrencyAsync(
            payment.Amount, payment.PaymentMethod, cancellationToken);
        if (localAmount.IsFailed) return Result.Fail(localAmount.Errors);
        
        totalPaid += localAmount.Value;
        payments.Add(new Receipt.Payment
        {
            Amount = payment.Amount,
            PaidMode = payment.PaymentMethod
        });
    }
    
    // Verify total balance
    if (Math.Abs(totalPaid - receipt.TotalAmount) > 0.01m)
    {
        return Result.Fail($"Payment total ({totalPaid}) does not match receipt total ({receipt.TotalAmount})");
    }
    
    receipt.Payments = payments;
    return await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
}
```

### Change Calculation

Calculate change for overpayments:

```csharp
public class ChangeCalculationResult
{
    public decimal ChangeAmount { get; set; }
    public bool ExactPayment { get; set; }
    public List<ForeignCurrencyDetail> ForeignPayments { get; set; } = [];
}

public async Task<Result<ChangeCalculationResult>> CalculateChangeAsync(
    List<PaymentInfo> payments,
    decimal totalDue,
    CancellationToken cancellationToken)
{
    var result = new ChangeCalculationResult();
    var totalPaidLocal = 0m;
    
    foreach (var payment in payments)
    {
        var localAmount = await ConvertToLocalCurrencyAsync(
            payment.Amount, payment.PaymentMethod, cancellationToken);
        if (localAmount.IsFailed) return Result.Fail(localAmount.Errors);
        
        totalPaidLocal += localAmount.Value;
        
        // Track foreign currency details
        if (payment.PaymentMethod == PaidMode.ForeignCash || 
            (payment.PaymentMethod >= PaidMode.CustomForeignCurrency01 && 
             payment.PaymentMethod <= PaidMode.CustomForeignCurrency05))
        {
            result.ForeignPayments.Add(new ForeignCurrencyDetail
            {
                PaymentMethod = payment.PaymentMethod,
                ForeignAmount = payment.Amount,
                LocalEquivalent = localAmount.Value
            });
        }
    }
    
    result.ChangeAmount = Math.Max(0, totalPaidLocal - totalDue);
    result.ExactPayment = Math.Abs(totalPaidLocal - totalDue) < 0.01m;
    
    return Result.Ok(result);
}
```

## Best Practices

### Configuration Management

1. **Regular Updates**: Keep exchange rates current
2. **Validation**: Always validate payment methods before use
3. **Backup**: Store payment configuration backups
4. **Documentation**: Document custom payment purposes
5. **Testing**: Test all configured payment methods

### Security Considerations

1. **Access Control**: Limit who can modify payment configurations
2. **Audit Trail**: Log all payment configuration changes
3. **Validation**: Implement business rule validation
4. **Monitoring**: Monitor for unusual payment patterns

### Performance Optimization

1. **Caching**: Cache frequently accessed payment configurations
2. **Batch Updates**: Group exchange rate updates
3. **Validation**: Pre-validate payment methods during setup
4. **Error Handling**: Implement graceful fallbacks for payment issues

## Related Topics

- **[Currency Handling](Currency-Handling.md)** - Detailed currency configuration and management
- **[Payment Processing](../System-Management/Payment-Processing.md)** - Transaction processing and validation
- **[Sales Receipts](../Document-Processing/Sales-Receipts.md)** - Using payments in receipt transactions
- **[System Configuration](../Configuration/Payment-Configuration.md)** - Payment system configuration
