# API Reference

Complete reference for the CronisNext Fiscal Printer Library interfaces, methods, models, and enums.

## Core Interfaces

### IFiscalPrinterService

The main service interface providing all fiscal printer operations.

#### Document Printing Methods

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `PrintReceiptAsync` | Print sales receipt | `Receipt`, `receiptNo?`, `canceled`, `CancellationToken` | `Result<PrintResponse>` |
| `PrintInvoiceAsync` | Print business invoice | `Invoice`, `receiptNo?`, `canceled`, `CancellationToken` | `Result<PrintResponse>` |
| `PrintReturnAsync` | Print return receipt | `ReturnReceipt`, `receiptNo?`, `canceled`, `CancellationToken` | `Result<PrintResponse>` |
| `PrintStornoAsync` | Print storno receipt | `StornoReceipt`, `CancellationToken` | `Result<PrintResponse>` |
| `PrintEmptiesTicketAsync` | Print empties ticket | `EmptiesTicket`, `receiptNo?`, `canceled`, `CancellationToken` | `Result<PrintResponse>` |
| `PrintNonFiscalAsync` | Print non-fiscal document | `NonFiscal`, `CancellationToken` | `Result<PrintResponse>` |

#### Cash Operations

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `PayInReceiptAsync` | Cash drawer pay-in | `IList<Tender>`, `note`, `CancellationToken` | `Result<string>` |
| `PayOutReceiptAsync` | Cash drawer pay-out | `IList<Tender>`, `note`, `CancellationToken` | `Result<string>` |

#### Reporting Methods

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `PrintCashierReportAsync` | Print X-report (interim) | `CancellationToken` | `Result` |
| `PrintCloseDayAsync` | Print Z-report & close day | `CancellationToken` | `Result` |
| `ReadXDataAsync` | Read drawer contents | `CancellationToken` | `Result<List<PaymentResponse>>` |
| `ReadReceiptAsync` | Read historical receipt | `ReceiptModes`, `closureNumber`, `receiptNumber`, `CancellationToken` | `Result<string>` |

#### Status & Monitoring

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `RefreshStatusAsync` | Update printer status | `CancellationToken` | `Result` |
| `ReadDiagnAsync` | Read diagnostic info | `CancellationToken` | `Result<string>` |

#### Configuration Methods

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `WriteCustomPaymentNameAsync` | Configure custom payments | `IList<string>`, `CancellationToken` | `Result` |
| `ReadCustomPaymentNameAsync` | Read custom payment names | `CancellationToken` | `Result<List<string>>` |
| `SetEuroRateAsync` | Set Euro exchange rate | `decimal`, `CancellationToken` | `Result` |
| `ReadEuroRateAsync` | Read Euro exchange rate | `CancellationToken` | `Result<decimal>` |
| `SetCustomForeignCurrencyAsync` | Configure custom currencies | `IList<Currency>`, `CancellationToken` | `Result` |
| `ReadCustomForeignCurrencyAsync` | Read custom currencies | `CancellationToken` | `Result<List<Currency>>` |

### IPrinterContext

Manages printer state and initialization.

| Property/Method | Type | Description |
|-----------------|------|-------------|
| `Initialized` | `bool` | Whether printer is ready for operations |
| `State` | `PrinterStatusType` | Current operational state |
| `Status` | `PrinterStatus?` | Detailed hardware status |
| `Initialize()` | `void` | Start initialization process |
| `UntilInitialized(CancellationToken)` | `Task` | Wait for initialization completion |
| `SetStatus(PrinterStatus?)` | `void` | Update hardware status |
| `SetErrorState()` | `void` | Set error condition |

## Core Models

### Receipt

Model for standard sales receipts.

```csharp
public class Receipt
{
    public string Barcode { get; set; }                    // Receipt tracking barcode
    public decimal TotalAmount { get; set; }               // Total amount (must match items + payments)
    public List<Item> Items { get; set; }                  // Receipt items
    public List<Payment> Payments { get; set; }            // Payment methods
    public List<Discount>? ReceiptDiscounts { get; set; }  // Receipt-level discounts
    
    public class Item
    {
        public string ShortName { get; set; }               // Product name (max 40 chars)
        public string SalesUnitTypeCode { get; set; }       // Unit: PCS, KG, L, etc.
        public int Precision { get; set; }                  // Decimal places for quantity
        public decimal Quantity { get; set; }               // Quantity sold
        public decimal GrossPrice { get; set; }             // Unit price (with VAT)
        public decimal GrossValue { get; set; }             // Extended total
        public string VatCode { get; set; }                 // VAT category: A, B, C, D, E
        public string? ProductCode { get; set; }            // Optional product SKU
        public List<Discount>? Discounts { get; set; }      // Item-level discounts
    }
    
    public class Payment
    {
        public decimal Amount { get; set; }                 // Payment amount
        public PaidMode PaidMode { get; set; }              // Payment method
    }
}
```

### Invoice

Model for business-to-business invoices.

```csharp
public class Invoice
{
    public string Barcode { get; set; }                    // Invoice tracking barcode
    public decimal TotalAmount { get; set; }               // Total amount
    public InvoiceCustomer Customer { get; set; }          // Business customer data
    public List<Item> Items { get; set; }                  // Invoice items
    public List<Payment> Payments { get; set; }            // Payment methods
    
    public class InvoiceCustomer
    {
        public string TaxRefNum { get; set; }               // Business tax number
        public string CustomerName { get; set; }            // Company name
        public string PostCode { get; set; }                // Postal code
        public string City { get; set; }                    // City name
        public string Address { get; set; }                 // Street address
        public string StreetType { get; set; }              // Street, Avenue, etc.
        public string HouseNumber { get; set; }             // Building number
        public string? Comment { get; set; }                // Additional info
    }
    
    public class Item
    {
        public string ShortName { get; set; }               // Product name
        public string ProductCode { get; set; }             // Required: Product SKU
        public string SalesUnitTypeCode { get; set; }       // Unit of measure
        public int Precision { get; set; }                  // Decimal precision
        public decimal Quantity { get; set; }               // Quantity
        public decimal GrossPrice { get; set; }             // Unit price
        public decimal GrossValue { get; set; }             // Extended total
        public string VatCode { get; set; }                 // VAT category
    }
}
```

### PrinterStatus

Detailed hardware status information.

```csharp
public class PrinterStatus
{
    public bool VfdDisplayDisconnected { get; set; }       // Customer display offline
    public bool PrinterCover { get; set; }                 // Cover is open
    public bool PaperError { get; set; }                   // Paper issues
    public bool SalesOver24Hours { get; set; }             // Day not closed in 24h
    public bool PrintingMechanismFailure { get; set; }     // Hardware failure
    public bool LowBattery { get; set; }                   // Backup battery low
    public bool UserSuspend { get; set; }                  // Manually suspended
    public bool DayOpened { get; set; }                    // Fiscal day is open
    public bool ErrorComm { get; set; }                    // Communication error
}
```

### Tender

Payment method and amount for cash operations.

```csharp
public class Tender
{
    public PaidMode PaidMode { get; set; }                 // Payment method type
    public decimal Amount { get; set; }                    // Payment amount
}
```

### PaymentResponse

Cash drawer content by payment method.

```csharp
public class PaymentResponse
{
    public string Name { get; set; }                       // Payment method name
    public decimal Amount { get; set; }                    // Total amount in drawer
    public PaidMode? PaidMode { get; set; }                // Payment method enum
}
```

### PrintResponse

Result of document printing operations.

```csharp
public class PrintResponse
{
    public string? ReceiptNo { get; set; }                 // Generated receipt number
    public DateTime PrintedAt { get; set; }                // Print timestamp
    public bool Success { get; set; }                      // Operation success flag
}
```

## Enumerations

### PaidMode

24 different payment methods supported by the fiscal printer.

```csharp
public enum PaidMode
{
    // Core payment types
    LocalCash,                          // "P"  - Local currency cash
    CreditCard,                         // "N"  - Credit/debit cards
    ForeignCash,                        // "F0" - Euro currency
    
    // Foreign currencies (5 custom)
    CustomForeignCurrency01,            // "F1" - Custom currency 1
    CustomForeignCurrency02,            // "F2" - Custom currency 2
    CustomForeignCurrency03,            // "F3" - Custom currency 3
    CustomForeignCurrency04,            // "F4" - Custom currency 4
    CustomForeignCurrency05,            // "F5" - Custom currency 5
    
    // Other payment methods (8 predefined)
    OtherPayment01,                     // "O1" - Vouchers, gift cards
    OtherPayment02,                     // "O2" - Loyalty points
    OtherPayment03,                     // "O3" - Store credit
    OtherPayment04,                     // "O4" - Corporate account
    OtherPayment05,                     // "O5" - Other method 5
    OtherPayment06,                     // "O6" - Other method 6
    OtherPayment07,                     // "O7" - Other method 7
    OtherPayment08,                     // "O8" - Other method 8
    
    // Custom payment methods (8 configurable)
    CustomPayment01,                    // "U1" - First custom (must be "AFR")
    CustomPayment02,                    // "U2" - Second custom
    CustomPayment03,                    // "U3" - Third custom
    CustomPayment04,                    // "U4" - Fourth custom
    CustomPayment05,                    // "U5" - Fifth custom
    CustomPayment06,                    // "U6" - Sixth custom
    CustomPayment07,                    // "U7" - Seventh custom
    CustomPayment08                     // "U8" - Eighth custom
}
```

### ReceiptType

Document types supported by the fiscal printer.

```csharp
public enum ReceiptType
{
    Normal = 0,                         // Standard retail receipts
    Invoice = 1,                        // Business-to-business sales
    Return = 3,                         // Merchandise returns
    Storno = 4,                         // Document cancellations
    Cash = 9,                           // Drawer operations
    NonFiscal = 10,                     // Promotional printing
    EmptiesTicket = 11                  // Container deposit returns
}
```

### PrinterStatusType

High-level printer operational states.

```csharp
public enum PrinterStatusType
{
    Usable,                             // Ready for operations
    Warning,                            // Non-critical issues
    Error                               // Critical issues preventing operations
}
```

### ReceiptModes

Receipt reading modes for document retrieval.

```csharp
public enum ReceiptModes
{
    SaleReceipt,                        // Normal sales receipts
    Invoice,                            // Business invoices
    ReturnReceipt,                      // Return documents
    StornoReceipt                       // Storno documents
}
```

## Error Types

### Hardware Errors

```csharp
public class PrinterCoverOpenError : Error              // Printer cover is open
public class PaperError : Error                         // Paper supply/jam issues
public class PrintingMechanismError : Error             // Hardware failure
public class LowBatteryError : Error                    // Backup battery low
```

### Communication Errors

```csharp
public class CommunicationTimeoutError : Error          // Network timeout
public class ConnectionRefusedError : Error             // Cannot connect
public class InvalidResponseError : Error               // Malformed response
```

### Business Logic Errors

```csharp
public class ReceiptNumberError : Error                 // Invalid receipt number
public class DrawerContentError : Error                 // Cash drawer mismatch
public class InvalidTransactionError : Error            // Transaction validation failed
public class FiscalDayNotOpenError : Error              // Day not open for operations
```

### Configuration Errors

```csharp
public class InvalidConfigurationError : Error          // Invalid configuration
public class MissingSettingsError : Error               // Required settings missing
public class PaymentMethodNotConfiguredError : Error    // Payment method not set up
```

## VAT Categories

String-based VAT codes for tax calculations:

| Code | Typical Rate | Usage | Example Items |
|------|-------------|-------|---------------|
| **"A"** | 27% | Standard rate goods | Electronics, general merchandise |
| **"B"** | 18% | Reduced rate items | Books, services |
| **"C"** | 5% | Essential goods | Basic necessities |
| **"D"** | 0% | Tax-exempt items | Exempt services |
| **"E"** | Special | Custom/variable rates | Special categories |

## Usage Examples

### Basic Receipt Printing

```csharp
var receipt = new Receipt
{
    Barcode = "TEST123456789",
    TotalAmount = 1000.00m,
    Items = 
    [
        new Receipt.Item
        {
            ShortName = "Sample Product",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 2,
            GrossPrice = 500.00m,
            GrossValue = 1000.00m,
            VatCode = "A"
        }
    ],
    Payments = 
    [
        new Receipt.Payment 
        { 
            Amount = 1000.00m, 
            PaidMode = PaidMode.LocalCash 
        }
    ]
};

var result = await fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);
```

### Error Handling

```csharp
if (result.IsSuccess)
{
    Console.WriteLine($"Receipt printed: {result.Value.ReceiptNo}");
}
else if (result.HasError<PrinterCoverOpenError>())
{
    Console.WriteLine("Please close the printer cover");
}
else
{
    Console.WriteLine($"Print failed: {string.Join(", ", result.Errors)}");
}
```

### Multi-Currency Payment

```csharp
var payments = new[]
{
    new Receipt.Payment { Amount = 50.00m, PaidMode = PaidMode.ForeignCash },     // 50 EUR
    new Receipt.Payment { Amount = 500.00m, PaidMode = PaidMode.LocalCash }       // 500 local currency
};
```

### Custom Payment Configuration

```csharp
await fiscalPrinter.WriteCustomPaymentNameAsync([
    "AFR",              // Required first payment
    "Gift Card",
    "Store Credit",
    "Loyalty Points"
], cancellationToken);
```

### Invoice Printing

```csharp
var invoice = new Invoice
{
    Barcode = "INV123456789",
    TotalAmount = 1500.00m,
    Customer = new Invoice.InvoiceCustomer
    {
        TaxRefNum = "12345678-1-23",
        CustomerName = "Example Company Ltd.",
        PostCode = "1234",
        City = "Example City",
        Address = "Main Street",
        StreetType = "Street",
        HouseNumber = "123"
    },
    Items = 
    [
        new Invoice.Item
        {
            ShortName = "Business Product",
            ProductCode = "BUS-PROD-001",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 1,
            GrossPrice = 1500.00m,
            GrossValue = 1500.00m,
            VatCode = "A"
        }
    ],
    Payments = 
    [
        new Invoice.Payment 
        { 
            Amount = 1500.00m, 
            PaidMode = PaidMode.CreditCard 
        }
    ]
};

var result = await fiscalPrinter.PrintInvoiceAsync(invoice, null, false, cancellationToken);
```

### Cash Operations

```csharp
// Pay-in operation (add cash to drawer)
var payInResult = await fiscalPrinter.PayInReceiptAsync([
    new Tender { PaidMode = PaidMode.LocalCash, Amount = 10000.00m }
], "Opening cash", cancellationToken);

// Pay-out operation (remove cash from drawer)
var payOutResult = await fiscalPrinter.PayOutReceiptAsync([
    new Tender { PaidMode = PaidMode.LocalCash, Amount = 5000.00m }
], "Cash deposit", cancellationToken);

// Read drawer contents
var drawerResult = await fiscalPrinter.ReadXDataAsync(cancellationToken);
if (drawerResult.IsSuccess)
{
    foreach (var payment in drawerResult.Value)
    {
        Console.WriteLine($"{payment.Name}: {payment.Amount}");
    }
}
```

## Related Documentation

- **[Quick Start Guide](../Getting-Started/Quick-Start-Guide.md)** - Basic usage examples
- **[Error Handling](Error-Handling.md)** - Comprehensive error management
- **[Document Processing](../Document-Processing/)** - Document-specific guides
- **[Configuration](../Configuration/)** - System configuration options
