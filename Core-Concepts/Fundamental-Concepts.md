# Fundamental Concepts

Understanding the core concepts of fiscal printer operations is essential for effective integration and compliance with regulatory requirements.

## Fiscal Day Lifecycle

The fiscal printer operates within a **daily cycle** that controls when transactions can be processed:

```mermaid
graph TD
    A[Day Closed] → B[Open Day]
    B → C[Process Transactions]
    C → C
    C → D[Print Z-Report]
    D → A
    
    E[Pay-In Operations] → B
    F[X-Reports] -.-> C
```

### Day States

| State | Description | Allowed Operations |
|-------|-------------|-------------------|
| **Day Closed** | No fiscal day active | Pay-in to open day |
| **Day Open** | Active fiscal day | All transactions, reports |
| **Day Over 24h** | Mandatory closure required | Limited operations |

### Key Operations

**Day Opening:**
- `PayInReceiptAsync()` automatically opens the fiscal day with initial cash amounts
- Must be performed before any sales transactions
- Establishes the starting cash drawer balance

```csharp
// Open day with initial cash
var openResult = await _fiscalPrinter.PayInReceiptAsync(
    tenders: [new Tender { PaidMode = PaidMode.LocalCash, Amount = 50000.00m }],
    note: "Opening amount",
    cancellationToken);
```

**Transaction Processing:**
- All receipts, invoices, and operations during the day
- Sales can continue until day closure
- Real-time tracking of all monetary movements

**Interim Reports (X-Reports):**
- `PrintCashierReportAsync()` prints interim reports
- Do not close the fiscal day
- Used for shift changes and management oversight

**Day Closing:**
- `PrintCloseDayAsync()` prints Z-report and closes the fiscal day
- **Mandatory after 24 hours** of sales activity
- Archives all daily data and resets counters

```csharp
// Close day with Z-report
var closeResult = await _fiscalPrinter.PrintCloseDayAsync(cancellationToken);
```

## Document Types

The fiscal printer supports **12 distinct document types** defined by `ReceiptType`:

| Type | Code | Purpose | Customer Info | Reference Required |
|------|------|---------|---------------|-------------------|
| **Normal** | 0 | Standard retail receipts | Optional | No |
| **Invoice** | 1 | Business-to-business sales | Required | No |
| **Return** | 3 | Merchandise returns | Optional | Original receipt |
| **Storno** | 4 | Document cancellations | Optional | Original document |
| **EmptiesTicket** | 11 | Container deposit returns | No | No |
| **Cash** | 9 | Drawer operations | No | No |
| **NonFiscal** | 10 | Promotional printing | No | No |

### Document Categories

**Sales Documents:**
- **Normal receipts**: Standard retail transactions
- **Invoices**: B2B sales with full customer data
- **Empties tickets**: Container deposit returns

**Correction Documents:**
- **Returns**: Customer merchandise returns
- **Storno**: Document cancellations for compliance

**Administrative Documents:**
- **Cash operations**: Pay-in/pay-out for drawer management
- **Non-fiscal**: Promotional materials and information

### Document Selection

Document types are automatically determined by the method used:

```csharp
// Document type determined by method
await _fiscalPrinter.PrintReceiptAsync(receipt);        // ReceiptType.Normal
await _fiscalPrinter.PrintInvoiceAsync(invoice);        // ReceiptType.Invoice  
await _fiscalPrinter.PrintReturnAsync(returnReceipt);   // ReceiptType.Return
await _fiscalPrinter.PrintStornoAsync(stornoReceipt);   // ReceiptType.Storno
await _fiscalPrinter.PrintEmptiesTicketAsync(empties);  // ReceiptType.EmptiesTicket
```

## Payment Methods

The system supports **24 payment methods** via the `PaidMode` enum, organized into four categories:

### Core Payment Types (3)
```csharp
PaidMode.LocalCash          // "P"  - Local currency cash
PaidMode.CreditCard         // "N"  - Credit/debit cards
PaidMode.ForeignCash        // "F0" - Foreign currency (Euro)
```

### Foreign Currencies (5 custom)
```csharp
PaidMode.CustomForeignCurrency01  // "F1" - Custom currency 1
PaidMode.CustomForeignCurrency02  // "F2" - Custom currency 2
PaidMode.CustomForeignCurrency03  // "F3" - Custom currency 3
PaidMode.CustomForeignCurrency04  // "F4" - Custom currency 4
PaidMode.CustomForeignCurrency05  // "F5" - Custom currency 5
```

### Other Payment Methods (8 predefined)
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

### Custom Payment Methods (8 configurable)
```csharp
PaidMode.CustomPayment01    // "U1" - First custom payment (AFR)
PaidMode.CustomPayment02    // "U2" - Second custom payment
PaidMode.CustomPayment03    // "U3" - Third custom payment
PaidMode.CustomPayment04    // "U4" - Fourth custom payment
PaidMode.CustomPayment05    // "U5" - Fifth custom payment
PaidMode.CustomPayment06    // "U6" - Sixth custom payment
PaidMode.CustomPayment07    // "U7" - Seventh custom payment
PaidMode.CustomPayment08    // "U8" - Eighth custom payment
```

### Payment Configuration

Configure custom payment names for business-specific requirements:

```csharp
// Configure custom payment names
await _fiscalPrinter.WriteCustomPaymentNameAsync(
    customPaymentNames: ["AFR", "Bank Transfer", "Mobile Pay", "Corporate Card"],
    cancellationToken);

// Use in transactions
var payment = new Receipt.Payment
{
    Amount = 5000.00m,
    PaidMode = PaidMode.CustomPayment02  // "Bank Transfer"
};
```

**Important Rules:**
- First custom payment must be "AFR" for regulatory compliance
- Payment names limited to 13 characters maximum
- Up to 8 custom payment methods can be configured

## VAT Categories

**Five VAT codes** determine tax rates for all items:

| Code | Typical Rate | Usage | Example Items |
|------|-------------|-------|---------------|
| **A** | 27% | Standard rate goods | Electronics, clothing, general merchandise |
| **B** | 18% | Reduced rate items | Books, newspapers, certain services |
| **C** | 5% | Essential goods | Basic food items, medicine, necessities |
| **D** | 0% | Tax-exempt items | Medical services, education |
| **E** | Special | Custom/variable rates | Special categories, promotions |

### VAT Code Selection

Choose the appropriate VAT code based on the product category:

```csharp
var item = new Receipt.Item
{
    ShortName = "Example Product",
    VatCode = "A",      // Standard 27% rate
    GrossPrice = 350.00m,
    GrossValue = 350.00m,
    // ... other properties
};
```

### VAT Calculation

- **Gross prices** include VAT (tax-inclusive pricing)
- VAT amount calculated automatically by the printer
- Different items can have different VAT codes in same receipt
- VAT totals reported in daily closure reports

## Currency Handling

The system supports **multi-currency transactions** with automatic conversion:

### Local Currency
- All amounts in local currency (typically forint/cent)
- Direct cash drawer impact
- No conversion required
- Base currency for all calculations

### Foreign Currencies

**Euro (Built-in):**
- Built-in support with configurable exchange rate
- Real-time conversion during transactions
- Automatic local currency equivalent calculation

**Custom Currencies:**
- Up to 5 additional foreign currencies
- Configurable exchange rates
- Automatic conversion to local currency for reporting

### Currency Configuration

```csharp
// Configure Euro exchange rate
await _fiscalPrinter.SetEuroRateAsync(euroRate: 400.50m, cancellationToken);

// Configure custom currencies
await _fiscalPrinter.SetCustomForeignCurrencyAsync(
    currencies: [
        new Currency { Name = "USD", ExchangeRate = 380.00m },
        new Currency { Name = "GBP", ExchangeRate = 480.00m },
        new Currency { Name = "CHF", ExchangeRate = 425.00m }
    ],
    cancellationToken);
```

### Multi-Currency Transactions

```csharp
// Customer pays with multiple currencies
var payments = new[]
{
    new Receipt.Payment 
    { 
        Amount = 25.00m,                    // 25 EUR
        PaidMode = PaidMode.ForeignCash     // Auto-converted to local
    },
    new Receipt.Payment 
    { 
        Amount = 50.00m,                    // 50 USD
        PaidMode = PaidMode.CustomForeignCurrency01  // Auto-converted
    },
    new Receipt.Payment 
    { 
        Amount = 5000.00m,                  // Local currency remainder
        PaidMode = PaidMode.LocalCash 
    }
};
```

## Transaction Integrity

### Amount Validation

All transactions must balance correctly:

```csharp
// Receipt total must equal sum of items minus discounts
var itemsTotal = receipt.Items.Sum(i => i.GrossValue);
var discountsTotal = receipt.Items.SelectMany(i => i.Discounts ?? []).Sum(d => d.Amount);
var calculatedTotal = itemsTotal - discountsTotal;

// Payment total must equal receipt total
var paymentTotal = receipt.Payments.Sum(p => p.Amount);

// Must balance (allowing for small rounding differences)
var isValid = Math.Abs(calculatedTotal - paymentTotal) < 0.01m;
```

### Sequential Numbering

- Receipt numbers generated automatically by printer
- Sequential numbering enforced for audit compliance
- Format: "CCCC/RRRRR" (closure/receipt)
- Cannot be manually set or skipped

### Audit Trail

- All transactions permanently stored in printer memory
- Accessible via document retrieval methods
- Required for tax compliance and business audits
- Tamper-proof storage in fiscal hardware

## Regulatory Compliance

### Mandatory Features

**24-Hour Rule:**
- Fiscal day must be closed within 24 hours of first transaction
- Automatic enforcement prevents non-compliance
- Z-report generation required for closure

**Document Integrity:**
- All fiscal documents stored permanently
- Sequential numbering cannot be interrupted
- Original documents cannot be modified after printing

**Tax Reporting:**
- VAT totals calculated and reported automatically
- Daily closure reports include comprehensive tax breakdown
- Audit trail maintained for regulatory inspection

### Best Practices

1. **Regular Day Closure**: Close fiscal days promptly at end of business
2. **Backup Procedures**: Maintain regular backups of configuration
3. **Staff Training**: Ensure operators understand fiscal requirements
4. **Monitor Status**: Implement real-time status monitoring
5. **Error Handling**: Plan for hardware failures and recovery procedures

## Related Topics

- **[Payment Methods](Payment-Methods.md)** - Detailed payment configuration
- **[Currency Handling](Currency-Handling.md)** - Multi-currency setup and management
- **[Sales Receipts](../Document-Processing/Sales-Receipts.md)** - Basic transaction processing
- **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Hardware monitoring and initialization
