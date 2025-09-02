# Quick Start Guide

Get up and running with the CronisNext Fiscal Printer Library in just a few minutes. This guide shows you how to print your first fiscal receipt.

## Prerequisites

- ✅ [Installation & Setup](Installation-and-Setup.md) completed
- ✅ FisCat printer service running
- ✅ Basic understanding of dependency injection

## Your First Receipt

### Step 1: Create a Basic Service

```csharp
public class ReceiptService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IPrinterContext _printerContext;
    private readonly ILogger<ReceiptService> _logger;

    public ReceiptService(
        IFiscalPrinterService fiscalPrinter,
        IPrinterContext printerContext,
        ILogger<ReceiptService> logger)
    {
        _fiscalPrinter = fiscalPrinter;
        _printerContext = printerContext;
        _logger = logger;
    }

    public async Task<Result<string>> PrintSimpleReceiptAsync(
        CancellationToken cancellationToken = default)
    {
        // Ensure printer is initialized
        await _printerContext.UntilInitialized(cancellationToken);

        if (!_printerContext.Initialized || _printerContext.State != PrinterStatusType.Usable)
        {
            return Result.Fail("Printer is not ready for operations");
        }

        // Create a simple receipt
        var receipt = new Receipt
        {
            Barcode = $"TEST{DateTime.Now:yyyyMMddHHmmss}",
            TotalAmount = 1200.00m,
            Items = 
            [
                new Receipt.Item
                {
                    ShortName = "Test Product A",
                    SalesUnitTypeCode = "PCS",
                    Precision = 0,
                    Quantity = 2,
                    GrossPrice = 400.00m,
                    GrossValue = 800.00m,
                    VatCode = "A"
                },
                new Receipt.Item
                {
                    ShortName = "Test Product B",
                    SalesUnitTypeCode = "PCS", 
                    Precision = 0,
                    Quantity = 1,
                    GrossPrice = 400.00m,
                    GrossValue = 400.00m,
                    VatCode = "B"
                }
            ],
            Payments = 
            [
                new Receipt.Payment
                {
                    Amount = 1200.00m,
                    PaidMode = PaidMode.LocalCash
                }
            ]
        };

        // Print the receipt
        var result = await _fiscalPrinter.PrintReceiptAsync(
            receipt, 
            receiptNo: null,
            canceled: false, 
            cancellationToken);

        if (result.IsSuccess)
        {
            var receiptNumber = result.Value.ReceiptNo ?? "Unknown";
            _logger.LogInformation("✅ Receipt printed successfully: {ReceiptNumber}", receiptNumber);
            return Result.Ok(receiptNumber);
        }
        else
        {
            var errors = string.Join(", ", result.Errors.Select(e => e.Message));
            _logger.LogError("❌ Receipt printing failed: {Errors}", errors);
            return Result.Fail(errors);
        }
    }
}
```

### Step 2: Register the Service

```csharp
// In your DI configuration (Program.cs or Startup.cs)
services.AddScoped<ReceiptService>();
```

### Step 3: Use the Service

#### In a Console Application

```csharp
// Program.cs
var serviceProvider = app.Services;
var receiptService = serviceProvider.GetRequiredService<ReceiptService>();

try
{
    var result = await receiptService.PrintSimpleReceiptAsync();
    
    if (result.IsSuccess)
    {
        Console.WriteLine($"🎉 Success! Receipt number: {result.Value}");
    }
    else
    {
        Console.WriteLine($"💥 Failed: {string.Join(", ", result.Errors)}");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"💥 Exception: {ex.Message}");
}
```

#### In a Blazor Component

```razor
@page "/receipt-test"
@inject ReceiptService ReceiptService
@inject ILogger<ReceiptTestPage> Logger

<h3>Receipt Test</h3>

@if (IsLoading)
{
    <div class="alert alert-info">
        <i class="fas fa-spinner fa-spin"></i> Printing receipt...
    </div>
}

@if (!string.IsNullOrEmpty(ErrorMessage))
{
    <div class="alert alert-danger">
        <strong>Error:</strong> @ErrorMessage
    </div>
}

@if (!string.IsNullOrEmpty(SuccessMessage))
{
    <div class="alert alert-success">
        <strong>Success:</strong> @SuccessMessage
    </div>
}

<button class="btn btn-primary" @onclick="PrintReceiptAsync" disabled="@IsLoading">
    <i class="fas fa-print"></i> Print Test Receipt
</button>

@code {
    private bool IsLoading { get; set; }
    private string? ErrorMessage { get; set; }
    private string? SuccessMessage { get; set; }

    private async Task PrintReceiptAsync()
    {
        try
        {
            IsLoading = true;
            ErrorMessage = null;
            SuccessMessage = null;
            StateHasChanged();

            var result = await ReceiptService.PrintSimpleReceiptAsync();

            if (result.IsSuccess)
            {
                SuccessMessage = $"Receipt printed successfully! Number: {result.Value}";
            }
            else
            {
                ErrorMessage = string.Join(", ", result.Errors);
            }
        }
        catch (Exception ex)
        {
            Logger.LogError(ex, "Exception during receipt printing");
            ErrorMessage = "An unexpected error occurred";
        }
        finally
        {
            IsLoading = false;
            StateHasChanged();
        }
    }
}
```

#### In a MAUI Page

```csharp
public partial class ReceiptTestPage : ContentPage
{
    private readonly ReceiptService _receiptService;

    public ReceiptTestPage(ReceiptService receiptService)
    {
        InitializeComponent();
        _receiptService = receiptService;
    }

    private async void OnPrintReceiptClicked(object sender, EventArgs e)
    {
        try
        {
            PrintButton.IsEnabled = false;
            StatusLabel.Text = "Printing receipt...";

            var result = await _receiptService.PrintSimpleReceiptAsync();

            if (result.IsSuccess)
            {
                StatusLabel.Text = $"✅ Success! Receipt: {result.Value}";
                StatusLabel.TextColor = Colors.Green;
            }
            else
            {
                StatusLabel.Text = $"❌ Failed: {string.Join(", ", result.Errors)}";
                StatusLabel.TextColor = Colors.Red;
            }
        }
        catch (Exception ex)
        {
            StatusLabel.Text = $"💥 Exception: {ex.Message}";
            StatusLabel.TextColor = Colors.Red;
        }
        finally
        {
            PrintButton.IsEnabled = true;
        }
    }
}
```

## Understanding the Receipt Structure

### Required Properties

Every receipt must have these essential properties:

```csharp
var receipt = new Receipt
{
    // Unique identifier for tracking
    Barcode = "TEST123456789",
    
    // Must equal sum of item values
    TotalAmount = 1000.00m,
    
    // At least one item
    Items = [ /* items */ ],
    
    // Payment total must equal TotalAmount  
    Payments = [ /* payments */ ]
};
```

### Item Properties

Each item requires:

```csharp
new Receipt.Item
{
    ShortName = "Example Product",         // Display name (required)
    SalesUnitTypeCode = "PCS",            // Unit: PCS, KG, L, etc.
    Precision = 0,                        // Decimal places for quantity
    Quantity = 1,                         // Amount sold
    GrossPrice = 100.00m,                 // Price per unit (with VAT)
    GrossValue = 100.00m,                 // Extended total (Quantity × GrossPrice)
    VatCode = "A"                         // Tax category: A, B, C, D, E
}
```

### VAT Codes

| Code | Typical Rate | Usage |
|------|-------------|-------|
| **A** | 27% | Standard rate goods |
| **B** | 18% | Reduced rate items |
| **C** | 5% | Essential goods (food, medicine) |
| **D** | 0% | Tax-exempt items |
| **E** | Special | Custom/variable rates |

### Payment Methods

Most common payment types:

```csharp
// Cash payment
new Receipt.Payment 
{ 
    Amount = 1000.00m, 
    PaidMode = PaidMode.LocalCash 
}

// Card payment
new Receipt.Payment 
{ 
    Amount = 1000.00m, 
    PaidMode = PaidMode.CreditCard 
}

// Foreign currency (Euro)
new Receipt.Payment 
{ 
    Amount = 25.00m,        // 25 EUR
    PaidMode = PaidMode.ForeignCash 
}
```

## Common Patterns

### Multi-Item Receipt

```csharp
var receipt = new Receipt
{
    Barcode = $"MULTI{DateTime.Now:yyyyMMddHHmmss}",
    TotalAmount = 1850.00m,
    Items = 
    [
        new Receipt.Item
        {
            ShortName = "Product A",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 2,
            GrossPrice = 300.00m,
            GrossValue = 600.00m,
            VatCode = "C"
        },
        new Receipt.Item
        {
            ShortName = "Product B",
            SalesUnitTypeCode = "PCS", 
            Precision = 0,
            Quantity = 3,
            GrossPrice = 250.00m,
            GrossValue = 750.00m,
            VatCode = "C"
        },
        new Receipt.Item
        {
            ShortName = "Product C",
            SalesUnitTypeCode = "PCS",
            Precision = 0,
            Quantity = 1,
            GrossPrice = 500.00m,
            GrossValue = 500.00m,
            VatCode = "A"
        }
    ],
    Payments = 
    [
        new Receipt.Payment { Amount = 1850.00m, PaidMode = PaidMode.LocalCash }
    ]
};
```

### Mixed Payment Methods

```csharp
var receipt = new Receipt
{
    Barcode = $"MIXED{DateTime.Now:yyyyMMddHHmmss}",
    TotalAmount = 2000.00m,
    Items = [ /* items totaling 2000 */ ],
    Payments = 
    [
        new Receipt.Payment { Amount = 1200.00m, PaidMode = PaidMode.LocalCash },
        new Receipt.Payment { Amount = 800.00m, PaidMode = PaidMode.CreditCard }
    ]
};
```

## Error Handling

Always handle potential errors:

```csharp
var result = await _fiscalPrinter.PrintReceiptAsync(receipt, null, false, cancellationToken);

if (result.IsSuccess)
{
    // Success - receipt printed
    var receiptNumber = result.Value.ReceiptNo;
    Console.WriteLine($"Receipt printed: {receiptNumber}");
}
else
{
    // Handle specific errors
    foreach (var error in result.Errors)
    {
        if (error is PrinterCoverOpenError)
        {
            Console.WriteLine("Please close the printer cover");
        }
        else if (error is PaperError)
        {
            Console.WriteLine("Please check paper supply");
        }
        else
        {
            Console.WriteLine($"Error: {error.Message}");
        }
    }
}
```

## Next Steps

Now that you can print basic receipts, explore these topics:

### Core Concepts
- **[Fundamental Concepts](../Core-Concepts/Fundamental-Concepts.md)** - Fiscal day lifecycle and document types
- **[Payment Methods](../Core-Concepts/Payment-Methods.md)** - All 24 payment types and configuration

### Document Types
- **[Business Invoices](../Document-Processing/Business-Invoices.md)** - B2B transactions with customer data
- **[Returns & Storno](../Document-Processing/Returns-and-Storno.md)** - Handle refunds and cancellations

### System Management
- **[Status Monitoring](../System-Management/Status-Monitoring.md)** - Monitor printer health
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management

### Integration
- **[Blazor Integration](../Integration/Blazor-Integration.md)** - Web application patterns
- **[MAUI Integration](../Integration/MAUI-Integration.md)** - Mobile and desktop apps

## Troubleshooting Quick Start

### Receipt Won't Print

1. **Check printer status**:
   ```csharp
   await _fiscalPrinter.RefreshStatusAsync(cancellationToken);
   var state = _printerContext.State;
   var status = _printerContext.Status;
   ```

2. **Verify fiscal day is open**:
   ```csharp
   if (_printerContext.Status?.DayOpened != true)
   {
       // Need to open day with pay-in
       await _fiscalPrinter.PayInReceiptAsync([
           new Tender { PaidMode = PaidMode.LocalCash, Amount = 10000.00m }
       ], "Opening amount", cancellationToken);
   }
   ```

3. **Check totals match**:
   ```csharp
   var itemTotal = receipt.Items.Sum(i => i.GrossValue);
   var paymentTotal = receipt.Payments.Sum(p => p.Amount);
   
   if (Math.Abs(itemTotal - paymentTotal) > 0.01m)
   {
       // Totals don't match
   }
   ```

For more help, see the [Troubleshooting Guide](../Reference/Troubleshooting-Guide.md).
