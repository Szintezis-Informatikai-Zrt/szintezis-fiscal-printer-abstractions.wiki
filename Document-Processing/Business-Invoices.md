# Business Invoices

Business invoices represent **business-to-business (B2B) transactions** that require comprehensive customer information and detailed product data for compliance with tax regulations and business accounting requirements.

## Invoice Overview

Business invoices differ from standard receipts in several key requirements:

```mermaid
graph TD
    A[Business Invoice] → B[Complete Customer Data]
    A → C[Product Codes Required]
    A → D[Higher Value Limits]
    A → E[Enhanced Audit Trail]
    
    B → F[Tax Registration Number]
    B → G[Full Business Address]
    C → H[SKU/Product Identification]
    D → I[Increased Transaction Limits]
    E → J[Detailed Business Records]
```

### Key Differences from Receipts

| Aspect | Standard Receipt | Business Invoice |
|--------|------------------|------------------|
| **Customer Info** | Optional | **Required** |
| **Tax Number** | Not required | **Mandatory** |
| **Product Codes** | Optional | **Required** |
| **Address Details** | Not needed | **Complete address** |
| **Transaction Limits** | Standard limits | **Higher limits** |
| **Audit Requirements** | Basic | **Enhanced** |

## Invoice Structure

### Complete Invoice Model

```csharp
public class Invoice
{
    public string Barcode { get; set; }                    // Invoice tracking barcode
    public decimal TotalAmount { get; set; }               // Total amount (including VAT)
    public InvoiceCustomer Customer { get; set; }          // Required business customer data
    public List<Item> Items { get; set; }                  // Invoice items with product codes
    public List<Payment> Payments { get; set; }            // Payment methods
    
    public class InvoiceCustomer
    {
        public string TaxRefNum { get; set; }               // Business tax registration number
        public string CustomerName { get; set; }            // Legal company name
        public string PostCode { get; set; }                // Postal/ZIP code
        public string City { get; set; }                    // City name
        public string Address { get; set; }                 // Street address
        public string StreetType { get; set; }              // Street, Avenue, Boulevard, etc.
        public string HouseNumber { get; set; }             // Building/house number
        public string? Comment { get; set; }                // Additional information (optional)
    }
    
    public class Item
    {
        public string ShortName { get; set; }               // Product/service name
        public string ProductCode { get; set; }             // Required: SKU/product identifier
        public string SalesUnitTypeCode { get; set; }       // Unit of measure
        public int Precision { get; set; }                  // Decimal precision for quantity
        public decimal Quantity { get; set; }               // Quantity sold
        public decimal GrossPrice { get; set; }             // Unit price (including VAT)
        public decimal GrossValue { get; set; }             // Extended total (Quantity × GrossPrice)
        public string VatCode { get; set; }                 // VAT category (A, B, C, D, E)
    }
    
    public class Payment
    {
        public decimal Amount { get; set; }                 // Payment amount
        public PaidMode PaidMode { get; set; }              // Payment method
    }
}
```

## Customer Information Requirements

### Mandatory Customer Data

All business invoices **must include complete customer information**:

```csharp
public async Task<Result<Invoice.InvoiceCustomer>> ValidateCustomerDataAsync(
    BusinessCustomerInfo customerInfo)
{
    var validationErrors = new List<string>();
    
    // Tax registration number validation
    if (string.IsNullOrWhiteSpace(customerInfo.TaxNumber))
    {
        validationErrors.Add("Business tax registration number is required");
    }
    else if (!IsValidTaxNumber(customerInfo.TaxNumber))
    {
        validationErrors.Add("Invalid tax registration number format");
    }
    
    // Company name validation
    if (string.IsNullOrWhiteSpace(customerInfo.CompanyName))
    {
        validationErrors.Add("Company name is required");
    }
    
    // Address validation
    if (string.IsNullOrWhiteSpace(customerInfo.PostalCode))
        validationErrors.Add("Postal code is required");
    if (string.IsNullOrWhiteSpace(customerInfo.City))
        validationErrors.Add("City is required");
    if (string.IsNullOrWhiteSpace(customerInfo.StreetAddress))
        validationErrors.Add("Street address is required");
    if (string.IsNullOrWhiteSpace(customerInfo.StreetType))
        validationErrors.Add("Street type is required");
    if (string.IsNullOrWhiteSpace(customerInfo.HouseNumber))
        validationErrors.Add("House number is required");
    
    if (validationErrors.Any())
    {
        return Result.Fail(validationErrors);
    }
    
    return Result.Ok(new Invoice.InvoiceCustomer
    {
        TaxRefNum = customerInfo.TaxNumber,
        CustomerName = customerInfo.CompanyName,
        PostCode = customerInfo.PostalCode,
        City = customerInfo.City,
        Address = customerInfo.StreetAddress,
        StreetType = customerInfo.StreetType,
        HouseNumber = customerInfo.HouseNumber,
        Comment = customerInfo.AdditionalInfo
    });
}

private bool IsValidTaxNumber(string taxNumber)
{
    // Implement tax number validation logic based on country requirements
    // Example for Hungarian tax numbers: XXXXXXXX-Y-ZZ format
    var pattern = @"^\d{8}-\d{1}-\d{2}$";
    return System.Text.RegularExpressions.Regex.IsMatch(taxNumber, pattern);
}
```

### Customer Data Examples

**Valid Customer Information:**
```csharp
var customer = new Invoice.InvoiceCustomer
{
    TaxRefNum = "12345678-1-23",        // Valid tax registration number
    CustomerName = "Example Corp Ltd.",  // Legal company name
    PostCode = "1234",                   // Postal code
    City = "Budapest",                   // City
    Address = "Váci út",                 // Street name
    StreetType = "street",               // Street type
    HouseNumber = "123",                 // Building number
    Comment = "Building A, Floor 2"      // Optional additional info
};
```

## Product Code Requirements

### Mandatory Product Identification

**All invoice items must include product codes** for business audit and inventory tracking:

```csharp
public Result ValidateInvoiceItems(List<Invoice.Item> items)
{
    var validationErrors = new List<string>();
    
    foreach (var item in items.Select((item, index) => new { item, index }))
    {
        // Product code is mandatory for invoices
        if (string.IsNullOrWhiteSpace(item.item.ProductCode))
        {
            validationErrors.Add($"Item {item.index + 1}: Product code is required for business invoices");
        }
        
        // Product name validation
        if (string.IsNullOrWhiteSpace(item.item.ShortName))
        {
            validationErrors.Add($"Item {item.index + 1}: Product name is required");
        }
        
        // Quantity and pricing validation
        if (item.item.Quantity <= 0)
        {
            validationErrors.Add($"Item {item.index + 1}: Quantity must be greater than zero");
        }
        
        if (item.item.GrossPrice <= 0)
        {
            validationErrors.Add($"Item {item.index + 1}: Price must be greater than zero");
        }
        
        // Verify extended total calculation
        var expectedTotal = item.item.Quantity * item.item.GrossPrice;
        if (Math.Abs(expectedTotal - item.item.GrossValue) > 0.01m)
        {
            validationErrors.Add($"Item {item.index + 1}: Gross value calculation mismatch");
        }
    }
    
    return validationErrors.Any() ? Result.Fail(validationErrors) : Result.Ok();
}
```

### Product Code Examples

**Proper Invoice Items:**
```csharp
var invoiceItems = new List<Invoice.Item>
{
    new Invoice.Item
    {
        ShortName = "Office Software License",
        ProductCode = "SW-OFFICE-2024-PRO",        // Required: Clear product identifier
        SalesUnitTypeCode = "PCS",
        Precision = 0,
        Quantity = 5,
        GrossPrice = 25000.00m,
        GrossValue = 125000.00m,                   // 5 × 25,000 = 125,000
        VatCode = "A"                              // 27% VAT for software
    },
    new Invoice.Item
    {
        ShortName = "Consulting Services",
        ProductCode = "SVC-CONSULT-HOUR",          // Required: Service identifier
        SalesUnitTypeCode = "HRS",                 // Hours unit
        Precision = 2,                             // 2 decimal places for hours
        Quantity = 12.50m,                         // 12.5 hours
        GrossPrice = 8000.00m,                     // 8,000 per hour
        GrossValue = 100000.00m,                   // 12.5 × 8,000 = 100,000
        VatCode = "A"                              // 27% VAT for services
    }
};
```

## Invoice Processing Workflow

### Complete Invoice Processing

```csharp
public class BusinessInvoiceService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IBusinessCustomerService _customerService;
    private readonly ILogger<BusinessInvoiceService> _logger;

    public async Task<Result<PrintResponse>> ProcessBusinessInvoiceAsync(
        BusinessInvoiceRequest request,
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Processing business invoice for customer: {CustomerName}", 
                request.Customer.CompanyName);

            // Step 1: Validate customer information
            var customerValidation = await ValidateCustomerDataAsync(request.Customer);
            if (customerValidation.IsFailed)
            {
                return Result.Fail($"Customer validation failed: {customerValidation.Errors}");
            }

            // Step 2: Validate invoice items
            var itemsValidation = ValidateInvoiceItems(request.Items);
            if (itemsValidation.IsFailed)
            {
                return Result.Fail($"Items validation failed: {itemsValidation.Errors}");
            }

            // Step 3: Create invoice object
            var invoice = new Invoice
            {
                Barcode = GenerateInvoiceBarcode(),
                TotalAmount = request.Items.Sum(i => i.Total),
                Customer = customerValidation.Value,
                Items = request.Items.Select(MapToInvoiceItem).ToList(),
                Payments = request.Payments.Select(MapToInvoicePayment).ToList()
            };

            // Step 4: Validate invoice totals
            var totalsValidation = ValidateInvoiceTotals(invoice);
            if (totalsValidation.IsFailed)
            {
                return Result.Fail(totalsValidation.Errors);
            }

            // Step 5: Print invoice
            var printResult = await _fiscalPrinter.PrintInvoiceAsync(
                invoice, null, false, cancellationToken);

            if (printResult.IsSuccess)
            {
                _logger.LogInformation("Business invoice printed successfully: {InvoiceNumber}", 
                    printResult.Value.ReceiptNo);

                // Step 6: Record invoice in business system
                await RecordInvoiceAsync(invoice, printResult.Value, cancellationToken);
            }

            return printResult;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during business invoice processing");
            return Result.Fail($"Invoice processing failed: {ex.Message}");
        }
    }

    private Invoice.Item MapToInvoiceItem(BusinessInvoiceItem item)
    {
        return new Invoice.Item
        {
            ShortName = TruncateProductName(item.ProductName),
            ProductCode = item.ProductCode,              // Required for invoices
            SalesUnitTypeCode = item.UnitOfMeasure,
            Precision = DeterminePrecision(item.UnitOfMeasure),
            Quantity = item.Quantity,
            GrossPrice = item.UnitPrice,
            GrossValue = item.ExtendedPrice,
            VatCode = item.VatCategory
        };
    }

    private string GenerateInvoiceBarcode()
    {
        // Generate unique invoice barcode
        return $"INV{DateTime.Now:yyyyMMddHHmmss}{Random.Shared.Next(100, 999)}";
    }
}
```

### Invoice Validation

```csharp
public Result ValidateInvoiceTotals(Invoice invoice)
{
    var validationErrors = new List<string>();
    
    // Calculate expected total from items
    var itemsTotal = invoice.Items.Sum(i => i.GrossValue);
    
    // Verify invoice total matches items total
    if (Math.Abs(itemsTotal - invoice.TotalAmount) > 0.01m)
    {
        validationErrors.Add($"Invoice total mismatch: Items total {itemsTotal:N2}, " +
                           $"Invoice total {invoice.TotalAmount:N2}");
    }
    
    // Calculate payment total
    var paymentsTotal = invoice.Payments.Sum(p => p.Amount);
    
    // Verify payments match invoice total
    if (Math.Abs(paymentsTotal - invoice.TotalAmount) > 0.01m)
    {
        validationErrors.Add($"Payment total mismatch: Expected {invoice.TotalAmount:N2}, " +
                           $"Got {paymentsTotal:N2}");
    }
    
    // Validate individual items
    foreach (var item in invoice.Items.Select((item, index) => new { item, index }))
    {
        var expectedValue = item.item.Quantity * item.item.GrossPrice;
        if (Math.Abs(expectedValue - item.item.GrossValue) > 0.01m)
        {
            validationErrors.Add($"Item {item.index + 1} calculation error: " +
                               $"Expected {expectedValue:N2}, Got {item.item.GrossValue:N2}");
        }
    }
    
    return validationErrors.Any() ? Result.Fail(validationErrors) : Result.Ok();
}
```

## Advanced Invoice Scenarios

### Multi-Line Service Invoice

```csharp
public async Task<Result<PrintResponse>> CreateServiceInvoiceAsync(
    BusinessCustomerInfo customer,
    List<ServiceLineItem> services,
    CancellationToken cancellationToken)
{
    var invoice = new Invoice
    {
        Barcode = $"SVC{DateTime.Now:yyyyMMddHHmmss}",
        TotalAmount = services.Sum(s => s.TotalAmount),
        Customer = new Invoice.InvoiceCustomer
        {
            TaxRefNum = customer.TaxNumber,
            CustomerName = customer.CompanyName,
            PostCode = customer.PostalCode,
            City = customer.City,
            Address = customer.StreetAddress,
            StreetType = "street",
            HouseNumber = customer.HouseNumber,
            Comment = "Professional services"
        },
        Items = services.Select(service => new Invoice.Item
        {
            ShortName = service.ServiceDescription,
            ProductCode = service.ServiceCode,           // Required service identifier
            SalesUnitTypeCode = "HRS",                   // Hours for services
            Precision = 2,                               // 2 decimal places for hours
            Quantity = service.Hours,
            GrossPrice = service.HourlyRate,
            GrossValue = service.TotalAmount,
            VatCode = "A"                                // Standard VAT for services
        }).ToList(),
        Payments = 
        [
            new Invoice.Payment 
            { 
                Amount = services.Sum(s => s.TotalAmount), 
                PaidMode = PaidMode.CustomPayment02      // e.g., "Bank Transfer"
            }
        ]
    };

    return await _fiscalPrinter.PrintInvoiceAsync(invoice, null, false, cancellationToken);
}
```

### Product Sales Invoice

```csharp
public async Task<Result<PrintResponse>> CreateProductInvoiceAsync(
    BusinessCustomerInfo customer,
    List<ProductLineItem> products,
    List<PaymentInfo> payments,
    CancellationToken cancellationToken)
{
    var invoice = new Invoice
    {
        Barcode = $"PROD{DateTime.Now:yyyyMMddHHmmss}",
        TotalAmount = products.Sum(p => p.ExtendedPrice),
        Customer = new Invoice.InvoiceCustomer
        {
            TaxRefNum = customer.TaxNumber,
            CustomerName = customer.CompanyName,
            PostCode = customer.PostalCode,
            City = customer.City,
            Address = customer.StreetAddress,
            StreetType = customer.StreetType,
            HouseNumber = customer.HouseNumber
        },
        Items = products.Select(product => new Invoice.Item
        {
            ShortName = product.ProductName,
            ProductCode = product.SKU,                   // Required product SKU
            SalesUnitTypeCode = product.Unit,
            Precision = GetPrecisionForUnit(product.Unit),
            Quantity = product.Quantity,
            GrossPrice = product.UnitPrice,
            GrossValue = product.ExtendedPrice,
            VatCode = product.VatCategory
        }).ToList(),
        Payments = payments.Select(p => new Invoice.Payment
        {
            Amount = p.Amount,
            PaidMode = p.PaymentMethod
        }).ToList()
    };

    return await _fiscalPrinter.PrintInvoiceAsync(invoice, null, false, cancellationToken);
}
```

## Error Handling for Invoices

### Invoice-Specific Error Handling

```csharp
public async Task<Result<PrintResponse>> PrintInvoiceWithErrorHandlingAsync(
    Invoice invoice,
    CancellationToken cancellationToken)
{
    try
    {
        // Pre-validate invoice
        var validationResult = await ValidateCompleteInvoiceAsync(invoice, cancellationToken);
        if (validationResult.IsFailed)
        {
            return Result.Fail($"Invoice validation failed: {validationResult.Errors}");
        }

        // Attempt to print invoice
        var printResult = await _fiscalPrinter.PrintInvoiceAsync(invoice, null, false, cancellationToken);

        if (printResult.IsSuccess)
        {
            _logger.LogInformation("Invoice printed successfully: {InvoiceNumber}", 
                printResult.Value.ReceiptNo);
            return printResult;
        }

        // Handle specific invoice printing errors
        if (printResult.HasError<SubTotalMisMatchError>())
        {
            return Result.Fail("Invoice totals do not balance. Please verify calculations.");
        }

        if (printResult.HasError<InvalidVatCodeError>())
        {
            return Result.Fail("Invalid VAT code detected. Please verify product tax categories.");
        }

        if (printResult.HasError<BadAPNumberError>())
        {
            return Result.Fail("Invalid business tax number. Please verify customer information.");
        }

        // Generic error handling
        var errorMessage = string.Join(", ", printResult.Errors.Select(e => e.Message));
        return Result.Fail($"Invoice printing failed: {errorMessage}");
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Exception during invoice printing");
        return Result.Fail($"Invoice printing exception: {ex.Message}");
    }
}

private async Task<Result> ValidateCompleteInvoiceAsync(
    Invoice invoice,
    CancellationToken cancellationToken)
{
    var validationResults = new List<Result>
    {
        ValidateCustomerInformation(invoice.Customer),
        ValidateInvoiceItems(invoice.Items),
        ValidateInvoiceTotals(invoice)
    };

    var failedValidations = validationResults.Where(r => r.IsFailed).ToList();
    return failedValidations.Any() 
        ? Result.Fail(failedValidations.SelectMany(r => r.Errors).ToList())
        : Result.Ok();
}
```

## Integration Examples

### Blazor Invoice Form

```razor
@page "/invoice/create"
@inject BusinessInvoiceService InvoiceService

<h3>Create Business Invoice</h3>

<EditForm Model="InvoiceModel" OnValidSubmit="CreateInvoiceAsync">
    <DataAnnotationsValidator />
    
    <!-- Customer Information -->
    <div class="card mb-3">
        <div class="card-header">Customer Information</div>
        <div class="card-body">
            <div class="row">
                <div class="col-md-6">
                    <label>Tax Registration Number *</label>
                    <InputText @bind-Value="InvoiceModel.Customer.TaxNumber" class="form-control" />
                    <ValidationMessage For="@(() => InvoiceModel.Customer.TaxNumber)" />
                </div>
                <div class="col-md-6">
                    <label>Company Name *</label>
                    <InputText @bind-Value="InvoiceModel.Customer.CompanyName" class="form-control" />
                    <ValidationMessage For="@(() => InvoiceModel.Customer.CompanyName)" />
                </div>
            </div>
            <!-- Additional customer fields... -->
        </div>
    </div>
    
    <!-- Invoice Items -->
    <div class="card mb-3">
        <div class="card-header">
            Invoice Items
            <button type="button" class="btn btn-sm btn-primary float-end" @onclick="AddItem">
                Add Item
            </button>
        </div>
        <div class="card-body">
            @foreach (var item in InvoiceModel.Items.Select((item, index) => new { item, index }))
            {
                <div class="row mb-2">
                    <div class="col-md-3">
                        <label>Product Name *</label>
                        <InputText @bind-Value="item.item.ProductName" class="form-control" />
                    </div>
                    <div class="col-md-2">
                        <label>Product Code *</label>
                        <InputText @bind-Value="item.item.ProductCode" class="form-control" />
                    </div>
                    <div class="col-md-1">
                        <label>Quantity</label>
                        <InputNumber @bind-Value="item.item.Quantity" class="form-control" />
                    </div>
                    <div class="col-md-2">
                        <label>Unit Price</label>
                        <InputNumber @bind-Value="item.item.UnitPrice" class="form-control" />
                    </div>
                    <div class="col-md-2">
                        <label>Total</label>
                        <input class="form-control" readonly 
                               value="@((item.item.Quantity * item.item.UnitPrice).ToString("N2"))" />
                    </div>
                    <div class="col-md-2">
                        <button type="button" class="btn btn-danger btn-sm mt-4" 
                                @onclick="() => RemoveItem(item.index)">
                            Remove
                        </button>
                    </div>
                </div>
            }
        </div>
    </div>
    
    <!-- Payment Information -->
    <div class="card mb-3">
        <div class="card-header">Payment</div>
        <div class="card-body">
            <div class="row">
                <div class="col-md-6">
                    <label>Payment Method</label>
                    <InputSelect @bind-Value="InvoiceModel.PaymentMethod" class="form-control">
                        <option value="@PaidMode.CustomPayment02">Bank Transfer</option>
                        <option value="@PaidMode.CustomPayment03">Corporate Account</option>
                        <option value="@PaidMode.CreditCard">Credit Card</option>
                    </InputSelect>
                </div>
                <div class="col-md-6">
                    <label>Total Amount</label>
                    <input class="form-control" readonly 
                           value="@(InvoiceModel.Items.Sum(i => i.Quantity * i.UnitPrice).ToString("N2"))" />
                </div>
            </div>
        </div>
    </div>
    
    <button type="submit" class="btn btn-primary" disabled="@IsProcessing">
        @if (IsProcessing)
        {
            <i class="fas fa-spinner fa-spin"></i> Processing...
        }
        else
        {
            <i class="fas fa-print"></i> Create Invoice
        }
    </button>
</EditForm>

@code {
    private BusinessInvoiceModel InvoiceModel { get; set; } = new();
    private bool IsProcessing { get; set; }

    private async Task CreateInvoiceAsync()
    {
        IsProcessing = true;
        
        try
        {
            var request = new BusinessInvoiceRequest
            {
                Customer = InvoiceModel.Customer,
                Items = InvoiceModel.Items,
                Payments = [new PaymentInfo 
                { 
                    Amount = InvoiceModel.Items.Sum(i => i.Quantity * i.UnitPrice),
                    PaymentMethod = InvoiceModel.PaymentMethod 
                }]
            };

            var result = await InvoiceService.ProcessBusinessInvoiceAsync(request, CancellationToken.None);
            
            if (result.IsSuccess)
            {
                // Success handling
                await ShowSuccessMessage($"Invoice created: {result.Value.ReceiptNo}");
                InvoiceModel = new(); // Reset form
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

    private void AddItem()
    {
        InvoiceModel.Items.Add(new BusinessInvoiceItem());
    }

    private void RemoveItem(int index)
    {
        InvoiceModel.Items.RemoveAt(index);
    }
}
```

## Best Practices

### Data Validation

1. **Customer Verification**: Always validate business tax numbers
2. **Product Codes**: Ensure all items have valid product identifiers
3. **Address Completeness**: Require full business addresses
4. **Total Verification**: Double-check all calculations before printing

### Compliance

1. **Tax Requirements**: Follow local tax regulations for B2B transactions
2. **Record Keeping**: Maintain detailed records of all business invoices
3. **Audit Trail**: Ensure complete audit trail for business transactions
4. **Legal Requirements**: Meet legal requirements for business documentation

### Error Prevention

1. **Pre-validation**: Validate all data before printing
2. **Business Rules**: Implement business-specific validation rules
3. **Fallback Procedures**: Have procedures for handling printing failures
4. **User Training**: Train users on proper invoice creation procedures

## Related Topics

- **[Sales Receipts](Sales-Receipts.md)** - Standard retail transactions
- **[Returns and Storno](Returns-and-Storno.md)** - Handling invoice corrections
- **[Payment Methods](../Core-Concepts/Payment-Methods.md)** - Business payment options
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
