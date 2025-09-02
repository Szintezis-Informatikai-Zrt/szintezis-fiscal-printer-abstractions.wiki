# Sales Receipts

Sales receipts are the most common transaction type for retail operations. This guide covers everything you need to know about creating, printing, and managing sales receipts.

## Overview

Sales receipts follow a **build-and-print** pattern where you create a complete receipt object with all items and payments, then print it in a single atomic operation.

```mermaid
graph TD
    A[Create Receipt Object] → B[Add Items with VAT Codes]
    B → C[Apply Discounts if needed]
    C → D[Add Payment Methods]
    D → E[Print Receipt]
    E → F{Success?}
    F →|Yes| G[Receipt Number Generated]
    F →|No| H[Handle Error]
    
    I[Customer Display] -.-> B
    I -.-> C
    I -.-> D
```

## Basic Receipt Structure

### Minimal Receipt

The simplest possible receipt with one item and cash payment:

```csharp
var receipt = new Receipt
{
    Barcode = "TEST123456789",          // Unique tracking identifier
    TotalAmount = 500.00m,              // 500 currency units total
    Items = 
    [
        new Receipt.Item
        {
            ShortName = "Test Product",  // Product name
            SalesUnitTypeCode = "PCS",   // Unit of measure
            Precision = 0,               // No decimal places for quantity
            Quantity = 1,                // Sell 1 piece
            GrossPrice = 500.00m,        // 500 per piece
            GrossValue = 500.00m,        // 1 × 500 = 500
            VatCode = "A"                // Standard VAT rate
        }
    ],
    Payments = 
    [
        new Receipt.Payment
        {
            Amount = 500.00m,            // Customer pays 500
            PaidMode = PaidMode.LocalCash // Cash payment
        }
    ]
};

var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
```

### Complete Receipt Example

A more complex receipt with multiple items, discounts, and mixed payments:

```csharp
public async Task<Result<PrintResponse>> CreateSampleReceiptAsync(
    CancellationToken cancellationToken)
{
    var receipt = new Receipt
    {
        Barcode = $"SAMPLE{DateTime.Now:yyyyMMddHHmmss}",
        TotalAmount = 2350.00m,
        Items = 
        [
            new Receipt.Item
            {
                ShortName = "Product A",
                SalesUnitTypeCode = "PCS",
                Precision = 0,
                Quantity = 2,
                GrossPrice = 500.00m,
                GrossValue = 1000.00m,
                VatCode = "A",
                ProductCode = "PROD-A-001"
            },
            new Receipt.Item
            {
                ShortName = "Product B",
                SalesUnitTypeCode = "PCS",
                Precision = 0,
                Quantity = 1,
                GrossPrice = 750.00m,
                GrossValue = 750.00m,
                VatCode = "B",
                ProductCode = "PROD-B-002",
                Discounts = 
                [
                    new Discount 
                    { 
                        DiscountType = DiscountType.Amount, 
                        Amount = 50.00m,
                        Description = "Item discount"
                    }
                ]
            },
            new Receipt.Item
            {
                ShortName = "Product C",
                SalesUnitTypeCode = "PCS",
                Precision = 0,
                Quantity = 3,
                GrossPrice = 200.00m,
                GrossValue = 600.00m,
                VatCode = "C",
                ProductCode = "PROD-C-003"
            }
        ],
        Payments = 
        [
            new Receipt.Payment { Amount = 1500.00m, PaidMode = PaidMode.LocalCash },
            new Receipt.Payment { Amount = 850.00m, PaidMode = PaidMode.CreditCard }
        ]
    };

    return await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
}
```

## Item Configuration

### Product Information

Each receipt item requires specific product details:

```csharp
new Receipt.Item
{
    ShortName = "Example Product Name",     // Product name (max 40 characters)
    SalesUnitTypeCode = "PCS",              // Unit: PCS, KG, L, M, etc.
    Precision = 0,                          // Decimal places for quantity
    Quantity = 2,                           // Quantity sold
    GrossPrice = 450.00m,                   // Price per unit (including VAT)
    GrossValue = 900.00m,                   // Extended total (Quantity × GrossPrice)
    VatCode = "A",                          // VAT category
    ProductCode = "SKU-12345"               // Optional SKU/barcode
}
```

### Unit Types and Precision

Common unit types and their typical precision settings:

| Unit Code | Description | Precision | Example Quantity |
|-----------|-------------|-----------|------------------|
| **PCS** | Pieces/Items | 0 | 1, 2, 3 |
| **KG** | Kilograms | 3 | 0.250, 1.500 |
| **L** | Liters | 2 | 0.50, 1.00 |
| **M** | Meters | 2 | 1.50, 2.25 |
| **M2** | Square meters | 3 | 0.500, 12.750 |

```csharp
// Selling 1.250 kg of a product
new Receipt.Item
{
    ShortName = "Bulk Product",
    SalesUnitTypeCode = "KG",
    Precision = 3,                  // 3 decimal places
    Quantity = 1.250m,              // 1.250 kg
    GrossPrice = 1000.00m,          // 1000 per kg
    GrossValue = 1250.00m,          // 1.250 × 1000 = 1250
    VatCode = "A"
}
```

### VAT Categories

Choose the appropriate VAT code for each item:

```csharp
// Standard rate items (highest rate)
new Receipt.Item { VatCode = "A", /* electronics, general goods */ }

// Reduced rate items (medium rate)  
new Receipt.Item { VatCode = "B", /* books, services */ }

// Essential goods (low rate)
new Receipt.Item { VatCode = "C", /* food, necessities */ }

// Tax-exempt items (0%)
new Receipt.Item { VatCode = "D", /* exempt services */ }

// Special/variable rates
new Receipt.Item { VatCode = "E", /* custom rates */ }
```

## Discount Handling

### Item-Level Discounts

Apply discounts to individual items:

```csharp
new Receipt.Item
{
    ShortName = "Discounted Product",
    SalesUnitTypeCode = "PCS",
    Precision = 0,
    Quantity = 1,
    GrossPrice = 1000.00m,          // Original price
    GrossValue = 800.00m,           // After discount: 1000 - 200 = 800
    VatCode = "A",
    Discounts = 
    [
        new Discount
        {
            DiscountType = DiscountType.Amount,
            Amount = 200.00m,        // 200 discount
            Description = "Special offer"
        }
    ]
}
```

### Percentage Discounts

```csharp
new Discount
{
    DiscountType = DiscountType.Percentage,
    Amount = 15.00m,                // 15% discount
    Description = "Customer discount"
}
```

### Receipt-Level Discounts

Apply discounts to the entire receipt:

```csharp
var receipt = new Receipt
{
    // ... items and other properties
    ReceiptDiscounts = 
    [
        new Discount
        {
            DiscountType = DiscountType.Amount,
            Amount = 100.00m,
            Description = "Store promotion"
        }
    ]
};
```

## Payment Methods

### Single Payment

Most common scenario - customer pays with one method:

```csharp
Payments = 
[
    new Receipt.Payment 
    { 
        Amount = 1500.00m, 
        PaidMode = PaidMode.LocalCash 
    }
]
```

### Multiple Payment Methods

Customer pays with combination of payment methods:

```csharp
Payments = 
[
    new Receipt.Payment { Amount = 1000.00m, PaidMode = PaidMode.LocalCash },
    new Receipt.Payment { Amount = 500.00m, PaidMode = PaidMode.CreditCard }
]
```

### Foreign Currency Payments

```csharp
Payments = 
[
    new Receipt.Payment 
    { 
        Amount = 50.00m,                    // 50 EUR
        PaidMode = PaidMode.ForeignCash     // Automatically converted
    },
    new Receipt.Payment 
    { 
        Amount = 500.00m,                   // Local currency remainder
        PaidMode = PaidMode.LocalCash 
    }
]
```

### Custom Payment Methods

```csharp
// After configuring custom payment names
await _fiscalPrinter.WriteCustomPaymentNameAsync([
    "AFR", "Gift Card", "Store Credit", "Loyalty Points"
], cancellationToken);

// Use in receipt
Payments = 
[
    new Receipt.Payment 
    { 
        Amount = 1000.00m, 
        PaidMode = PaidMode.CustomPayment02  // "Gift Card"
    }
]
```

## Amount Calculations

### Total Validation

The receipt total must equal the sum of item values minus discounts:

```csharp
public decimal CalculateTotalAmount(List<Receipt.Item> items, List<Discount>? receiptDiscounts = null)
{
    var itemsTotal = items.Sum(item => item.GrossValue);
    var receiptDiscountTotal = receiptDiscounts?.Sum(d => d.Amount) ?? 0;
    
    return itemsTotal - receiptDiscountTotal;
}

public bool ValidateReceiptTotals(Receipt receipt)
{
    var calculatedTotal = CalculateTotalAmount(receipt.Items, receipt.ReceiptDiscounts);
    var paymentTotal = receipt.Payments.Sum(p => p.Amount);
    
    // Allow for small rounding differences
    return Math.Abs(calculatedTotal - receipt.TotalAmount) < 0.01m &&
           Math.Abs(paymentTotal - receipt.TotalAmount) < 0.01m;
}
```

### Change Calculation

When customer overpays, the system automatically handles change:

```csharp
var receipt = new Receipt
{
    TotalAmount = 1750.00m,             // Amount due
    Payments = 
    [
        new Receipt.Payment 
        { 
            Amount = 2000.00m,           // Customer pays 2000
            PaidMode = PaidMode.LocalCash 
        }
    ]
    // Change of 250 will be calculated automatically
};
```

## Real-World Examples

### General Store Receipt

```csharp
var storeReceipt = new Receipt
{
    Barcode = $"STORE{DateTime.Now:yyyyMMddHHmmss}",
    TotalAmount = 1840.00m,
    Items = 
    [
        new Receipt.Item
        {
            ShortName = "Basic Item A",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 2,
            GrossPrice = 280.00m,
            GrossValue = 560.00m,
            VatCode = "C",
            ProductCode = "ITEM-A-001"
        },
        new Receipt.Item
        {
            ShortName = "Standard Item B",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 3,
            GrossPrice = 320.00m,
            GrossValue = 960.00m,
            VatCode = "A",
            ProductCode = "ITEM-B-002"
        },
        new Receipt.Item
        {
            ShortName = "Premium Item C",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 1,
            GrossPrice = 320.00m,
            GrossValue = 320.00m,
            VatCode = "A",
            ProductCode = "ITEM-C-003"
        }
    ],
    Payments = 
    [
        new Receipt.Payment { Amount = 1840.00m, PaidMode = PaidMode.CreditCard }
    ]
};
```

### Service Receipt with Discounts

```csharp
var serviceReceipt = new Receipt
{
    Barcode = $"SERVICE{DateTime.Now:yyyyMMddHHmmss}",
    TotalAmount = 1800.00m,             // After 10% discount
    Items = 
    [
        new Receipt.Item
        {
            ShortName = "Service A",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 2,
            GrossPrice = 600.00m,
            GrossValue = 1200.00m,
            VatCode = "A"
        },
        new Receipt.Item
        {
            ShortName = "Service B",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 1,
            GrossPrice = 800.00m,
            GrossValue = 800.00m,
            VatCode = "A"
        }
    ],
    ReceiptDiscounts = 
    [
        new Discount
        {
            DiscountType = DiscountType.Percentage,
            Amount = 10.00m,            // 10% discount
            Description = "Customer discount"
        }
    ],
    Payments = 
    [
        new Receipt.Payment { Amount = 1800.00m, PaidMode = PaidMode.LocalCash }
    ]
};
```

### Mixed Payment Receipt

```csharp
var mixedPaymentReceipt = new Receipt
{
    Barcode = $"MIXED{DateTime.Now:yyyyMMddHHmmss}",
    TotalAmount = 2500.00m,
    Items = 
    [
        new Receipt.Item
        {
            ShortName = "Product X",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 1,
            GrossPrice = 1500.00m,
            GrossValue = 1500.00m,
            VatCode = "A",
            ProductCode = "PROD-X-100"
        },
        new Receipt.Item
        {
            ShortName = "Product Y",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 2,
            GrossPrice = 500.00m,
            GrossValue = 1000.00m,
            VatCode = "B",
            ProductCode = "PROD-Y-200"
        }
    ],
    Payments = 
    [
        new Receipt.Payment { Amount = 1000.00m, PaidMode = PaidMode.LocalCash },
        new Receipt.Payment { Amount = 1500.00m, PaidMode = PaidMode.CreditCard }
    ]
};
```

## Error Handling

### Common Receipt Errors

Handle typical receipt printing issues:

```csharp
public async Task<Result<string>> PrintReceiptWithErrorHandlingAsync(
    Receipt receipt, 
    CancellationToken cancellationToken)
{
    // Validate receipt before printing
    var validationResult = ValidateReceipt(receipt);
    if (validationResult.IsFailed)
    {
        return Result.Fail(validationResult.Errors);
    }

    var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);

    if (result.IsSuccess)
    {
        return Result.Ok(result.Value.ReceiptNo ?? "Unknown");
    }

    // Handle specific errors
    if (result.HasError<PrinterCoverOpenError>())
    {
        return Result.Fail("Please close the printer cover and try again");
    }
    
    if (result.HasError<PaperError>())
    {
        return Result.Fail("Please check paper supply and try again");
    }
    
    if (result.HasError<FiscalDayNotOpenError>())
    {
        // Attempt to open day automatically
        var openDayResult = await OpenFiscalDayAsync(cancellationToken);
        if (openDayResult.IsSuccess)
        {
            // Retry the receipt
            return await PrintReceiptWithErrorHandlingAsync(receipt, cancellationToken);
        }
    }

    return Result.Fail($"Receipt printing failed: {string.Join(", ", result.Errors)}");
}

private Result ValidateReceipt(Receipt receipt)
{
    var errors = new List<string>();

    if (string.IsNullOrWhiteSpace(receipt.Barcode))
        errors.Add("Receipt barcode is required");

    if (receipt.Items == null || !receipt.Items.Any())
        errors.Add("Receipt must have at least one item");

    if (receipt.Payments == null || !receipt.Payments.Any())
        errors.Add("Receipt must have at least one payment");

    if (!ValidateReceiptTotals(receipt))
        errors.Add("Receipt totals do not balance");

    return errors.Any() ? Result.Fail(errors) : Result.Ok();
}

private async Task<Result> OpenFiscalDayAsync(CancellationToken cancellationToken)
{
    return await _fiscalPrinter.PayInReceiptAsync([
        new Tender { PaidMode = PaidMode.LocalCash, Amount = 0.00m }
    ], "Day opening", cancellationToken);
}
```

## Best Practices

### Receipt Design

1. **Keep product names under 40 characters** for proper printing
2. **Use meaningful barcodes** with timestamps or counters
3. **Validate totals** before printing
4. **Handle precision correctly** for weight-based items

### Performance

1. **Pre-validate receipts** to avoid printer errors
2. **Cache configuration data** (VAT rates, payment methods)
3. **Use async operations** throughout
4. **Implement retry logic** for transient errors

### User Experience

1. **Provide clear error messages** for common issues
2. **Show progress indicators** during printing
3. **Handle change calculations** transparently
4. **Support receipt reprinting** when needed

## Related Topics

- **[Payment Methods](../Core-Concepts/Payment-Methods.md)** - All 24 payment types
- **[Currency Handling](../Core-Concepts/Currency-Handling.md)** - Multi-currency transactions
- **[Business Invoices](Business-Invoices.md)** - B2B transactions
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
- **[API Reference](../Reference/API-Reference.md)** - Complete Receipt model documentation
