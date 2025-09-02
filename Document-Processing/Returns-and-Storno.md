# Returns and Storno

Returns and Storno operations handle **transaction corrections** and **customer refunds** with different use cases and regulatory requirements. Understanding when to use each type is crucial for proper fiscal compliance and customer service.

## Overview of Correction Types

```mermaid
graph TD
    A[Transaction Corrections] → B[Returns]
    A → C[Storno]
    
    B → D[Customer Returns Goods]
    B → E[Merchandise Refunds]
    B → F[Defective Products]
    
    C → G[Document Cancellation]
    C → H[Compliance Corrections]
    C → I[Same-Day Corrections]
```

### Key Differences

| Aspect | Returns | Storno |
|--------|---------|--------|
| **Purpose** | Merchandise returns with refunds | Document cancellations for compliance |
| **Timing** | Any time after original sale | Typically same fiscal day |
| **Items** | Specific returned items | Entire document cancellation |
| **Customer** | Gets refund for returned goods | Correction for regulatory compliance |
| **Reference** | Original receipt required | Original document details required |

## Return Receipts

**Return receipts** handle customer merchandise returns with proper refund processing:

### Return Receipt Structure

```csharp
public class ReturnReceipt
{
    public decimal TotalAmount { get; set; }               // Total refund amount (typically negative)
    public string ReturnReason { get; set; }               // Reason for return
    public Customer? Customer { get; set; }                // Customer information (optional)
    public OriginalDocument OriginalDocument { get; set; } // Reference to original receipt
    public List<Item> Items { get; set; }                  // Items being returned
    public List<Tender> Tenders { get; set; }              // Refund methods
    
    public class Item
    {
        public int Index { get; set; }                     // Position in original receipt
        public string ShortName { get; set; }              // Product name
        public string SalesUnitTypeCode { get; set; }      // Unit of measure
        public decimal Quantity { get; set; }              // Quantity being returned
        public decimal GrossPrice { get; set; }            // Original unit price
        public string? ProductCode { get; set; }           // Product SKU (if available)
        public string VatCode { get; set; }                // VAT category
    }
}

public class OriginalDocument
{
    public string ReceiptNo { get; set; }                  // Original receipt number
    public DateOnly ReceiptDate { get; set; }              // Original transaction date
    public decimal OriginalAmount { get; set; }            // Original total amount
    // Additional reference fields as needed
}
```

### Return Processing Workflow

```csharp
public class ReturnProcessingService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IReceiptLookupService _receiptLookup;
    private readonly ILogger<ReturnProcessingService> _logger;

    public async Task<Result<PrintResponse>> ProcessCustomerReturnAsync(
        CustomerReturnRequest request,
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Processing return for receipt: {OriginalReceiptNo}", 
                request.OriginalReceiptNumber);

            // Step 1: Validate original receipt
            var originalReceipt = await ValidateOriginalReceiptAsync(
                request.OriginalReceiptNumber, cancellationToken);
            if (originalReceipt.IsFailed)
            {
                return Result.Fail(originalReceipt.Errors);
            }

            // Step 2: Validate return items
            var itemValidation = ValidateReturnItems(request.ReturnItems, originalReceipt.Value);
            if (itemValidation.IsFailed)
            {
                return Result.Fail(itemValidation.Errors);
            }

            // Step 3: Calculate refund amount
            var refundAmount = CalculateRefundAmount(request.ReturnItems);

            // Step 4: Create return receipt
            var returnReceipt = new ReturnReceipt
            {
                TotalAmount = refundAmount,
                ReturnReason = request.ReturnReason,
                Customer = request.Customer,
                OriginalDocument = new OriginalDocument
                {
                    ReceiptNo = request.OriginalReceiptNumber,
                    ReceiptDate = originalReceipt.Value.Date,
                    OriginalAmount = originalReceipt.Value.TotalAmount
                },
                Items = request.ReturnItems.Select(MapToReturnItem).ToList(),
                Tenders = 
                [
                    new Tender 
                    { 
                        PaidMode = PaidMode.LocalCash, 
                        Amount = refundAmount 
                    }
                ]
            };

            // Step 5: Print return receipt
            var printResult = await _fiscalPrinter.PrintReturnAsync(
                returnReceipt, null, false, cancellationToken);

            if (printResult.IsSuccess)
            {
                _logger.LogInformation("Return processed successfully: {ReturnReceiptNo}", 
                    printResult.Value.ReceiptNo);
            }

            return printResult;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during return processing");
            return Result.Fail($"Return processing failed: {ex.Message}");
        }
    }

    private ReturnReceipt.Item MapToReturnItem(ReturnItemInfo item)
    {
        return new ReturnReceipt.Item
        {
            Index = item.OriginalLineIndex,
            ShortName = item.ProductName,
            SalesUnitTypeCode = item.Unit,
            Quantity = item.ReturnQuantity,
            GrossPrice = item.OriginalUnitPrice,
            ProductCode = item.ProductCode,
            VatCode = item.VatCategory
        };
    }

    private decimal CalculateRefundAmount(List<ReturnItemInfo> returnItems)
    {
        return returnItems.Sum(item => item.ReturnQuantity * item.OriginalUnitPrice);
    }
}
```

### Return Validation

```csharp
public async Task<Result<OriginalReceiptInfo>> ValidateOriginalReceiptAsync(
    string receiptNumber,
    CancellationToken cancellationToken)
{
    // Parse receipt number format "CCCC/RRRRR"
    if (!TryParseReceiptNumber(receiptNumber, out var closureNumber, out var receiptNum))
    {
        return Result.Fail("Invalid receipt number format. Expected: CCCC/RRRRR");
    }

    // Read original receipt from fiscal printer
    var receiptResult = await _fiscalPrinter.ReadReceiptAsync(
        ReceiptModes.SaleReceipt, closureNumber, receiptNum, cancellationToken);

    if (receiptResult.IsFailed)
    {
        return Result.Fail($"Cannot find original receipt: {receiptNumber}");
    }

    // Parse receipt data
    var receiptInfo = ParseReceiptData(receiptResult.Value);
    
    // Validate receipt is eligible for returns
    if (receiptInfo.Date < DateOnly.FromDateTime(DateTime.Now.AddDays(-30)))
    {
        return Result.Fail("Receipt is too old for returns (30-day limit)");
    }

    return Result.Ok(receiptInfo);
}

public Result ValidateReturnItems(
    List<ReturnItemInfo> returnItems, 
    OriginalReceiptInfo originalReceipt)
{
    var validationErrors = new List<string>();

    foreach (var returnItem in returnItems)
    {
        // Find corresponding item in original receipt
        var originalItem = originalReceipt.Items.FirstOrDefault(i => 
            i.LineIndex == returnItem.OriginalLineIndex);

        if (originalItem == null)
        {
            validationErrors.Add($"Item at line {returnItem.OriginalLineIndex} not found in original receipt");
            continue;
        }

        // Validate return quantity
        if (returnItem.ReturnQuantity <= 0)
        {
            validationErrors.Add($"Return quantity must be positive for item: {returnItem.ProductName}");
        }

        if (returnItem.ReturnQuantity > originalItem.Quantity)
        {
            validationErrors.Add($"Cannot return more than originally purchased for item: {returnItem.ProductName}");
        }

        // Validate prices match
        if (Math.Abs(returnItem.OriginalUnitPrice - originalItem.UnitPrice) > 0.01m)
        {
            validationErrors.Add($"Price mismatch for item: {returnItem.ProductName}");
        }
    }

    return validationErrors.Any() ? Result.Fail(validationErrors) : Result.Ok();
}
```

## Storno Receipts

**Storno receipts** handle document cancellations for compliance and regulatory corrections:

### Storno Receipt Structure

```csharp
public class StornoReceipt
{
    public string ApNumber { get; set; }                   // Original fiscal memory number
    public string ReceiptNo { get; set; }                  // Original receipt number
    public DateOnly ReceiptDate { get; set; }              // Original receipt date
    public OriginalReceiptType OriginalReceiptType { get; set; } // Type of original document
    public decimal Amount { get; set; }                    // Amount to cancel
    public string StornoReason { get; set; }               // Reason for cancellation
    public Customer? Customer { get; set; }                // Customer information (optional)
}

public enum OriginalReceiptType
{
    FiscalReceipt,                                         // Standard receipt
    Invoice,                                               // Business invoice
    EmptiesTicket                                          // Container deposit ticket
}
```

### Storno Processing

```csharp
public class StornoProcessingService
{
    public async Task<Result<PrintResponse>> ProcessStornoAsync(
        StornoRequest request,
        CancellationToken cancellationToken)
    {
        try
        {
            _logger.LogInformation("Processing storno for document: {DocumentNumber}", 
                request.OriginalDocumentNumber);

            // Step 1: Validate storno eligibility
            var validation = await ValidateStornoEligibilityAsync(request, cancellationToken);
            if (validation.IsFailed)
            {
                return Result.Fail(validation.Errors);
            }

            // Step 2: Create storno receipt
            var stornoReceipt = new StornoReceipt
            {
                ApNumber = request.ApNumber,
                ReceiptNo = request.OriginalDocumentNumber,
                ReceiptDate = request.OriginalDate,
                OriginalReceiptType = request.DocumentType,
                Amount = request.CancellationAmount,
                StornoReason = request.StornoReason,
                Customer = request.Customer
            };

            // Step 3: Print storno receipt
            var printResult = await _fiscalPrinter.PrintStornoAsync(stornoReceipt, cancellationToken);

            if (printResult.IsSuccess)
            {
                _logger.LogInformation("Storno processed successfully: {StornoReceiptNo}", 
                    printResult.Value.ReceiptNo);
            }

            return printResult;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during storno processing");
            return Result.Fail($"Storno processing failed: {ex.Message}");
        }
    }

    private async Task<Result> ValidateStornoEligibilityAsync(
        StornoRequest request,
        CancellationToken cancellationToken)
    {
        var validationErrors = new List<string>();

        // Validate timing (typically same fiscal day)
        if (request.OriginalDate != DateOnly.FromDateTime(DateTime.Today))
        {
            validationErrors.Add("Storno typically only allowed for same-day transactions");
        }

        // Validate cancellation amount
        if (request.CancellationAmount <= 0)
        {
            validationErrors.Add("Cancellation amount must be positive");
        }

        // Validate reason
        if (string.IsNullOrWhiteSpace(request.StornoReason))
        {
            validationErrors.Add("Storno reason is required");
        }

        // Additional business-specific validations
        var businessValidation = await ValidateBusinessRulesAsync(request, cancellationToken);
        if (businessValidation.IsFailed)
        {
            validationErrors.AddRange(businessValidation.Errors);
        }

        return validationErrors.Any() ? Result.Fail(validationErrors) : Result.Ok();
    }
}
```

### Storno Reasons

Common reasons for storno operations:

```csharp
public static class StornoReasons
{
    public const string OperatorError = "Operator error";
    public const string SystemError = "System malfunction";
    public const string CustomerCancellation = "Customer cancellation";
    public const string ComplianceCorrection = "Compliance correction";
    public const string DuplicateTransaction = "Duplicate transaction";
    public const string IncorrectAmount = "Incorrect amount";
    public const string IncorrectCustomer = "Incorrect customer data";
    public const string TechnicalIssue = "Technical issue";
}

public class StornoRequest
{
    public string ApNumber { get; set; }
    public string OriginalDocumentNumber { get; set; }
    public DateOnly OriginalDate { get; set; }
    public OriginalReceiptType DocumentType { get; set; }
    public decimal CancellationAmount { get; set; }
    public string StornoReason { get; set; }
    public Customer? Customer { get; set; }
}
```

## Practical Examples

### Customer Return Scenario

```csharp
public async Task<Result<PrintResponse>> ProcessDefectiveProductReturnAsync(
    string originalReceiptNumber,
    string productCode,
    int defectiveQuantity,
    Customer customer,
    CancellationToken cancellationToken)
{
    var returnRequest = new CustomerReturnRequest
    {
        OriginalReceiptNumber = originalReceiptNumber,
        ReturnReason = "Defective product",
        Customer = customer,
        ReturnItems = 
        [
            new ReturnItemInfo
            {
                ProductCode = productCode,
                ProductName = "Defective Product",
                ReturnQuantity = defectiveQuantity,
                OriginalLineIndex = 1,     // Assuming first item
                OriginalUnitPrice = 1000.00m,  // Price from original receipt
                Unit = "PCS",
                VatCategory = "A"
            }
        ]
    };

    return await ProcessCustomerReturnAsync(returnRequest, cancellationToken);
}
```

### Same-Day Correction Storno

```csharp
public async Task<Result<PrintResponse>> CorrectOperatorErrorAsync(
    string receiptNumber,
    decimal incorrectAmount,
    string apNumber,
    CancellationToken cancellationToken)
{
    var stornoRequest = new StornoRequest
    {
        ApNumber = apNumber,
        OriginalDocumentNumber = receiptNumber,
        OriginalDate = DateOnly.FromDateTime(DateTime.Today),  // Same day
        DocumentType = OriginalReceiptType.FiscalReceipt,
        CancellationAmount = incorrectAmount,
        StornoReason = StornoReasons.OperatorError,
        Customer = null  // No customer info needed for operator error
    };

    return await ProcessStornoAsync(stornoRequest, cancellationToken);
}
```

### Exchange Transaction

For customer exchanges (return + new sale):

```csharp
public async Task<Result<ExchangeResult>> ProcessExchangeTransactionAsync(
    ExchangeRequest request,
    CancellationToken cancellationToken)
{
    var result = new ExchangeResult();

    try
    {
        // Step 1: Process return for original items
        var returnResult = await ProcessCustomerReturnAsync(request.ReturnRequest, cancellationToken);
        if (returnResult.IsFailed)
        {
            return Result.Fail($"Return processing failed: {returnResult.Errors}");
        }
        result.ReturnReceiptNo = returnResult.Value.ReceiptNo;

        // Step 2: Process new sale for replacement items
        var newSaleResult = await _salesService.ProcessSaleAsync(request.NewSaleRequest, cancellationToken);
        if (newSaleResult.IsFailed)
        {
            return Result.Fail($"New sale processing failed: {newSaleResult.Errors}");
        }
        result.NewSaleReceiptNo = newSaleResult.Value.ReceiptNo;

        // Step 3: Calculate net amount difference
        result.NetAmountDifference = request.NewSaleRequest.TotalAmount - request.ReturnRequest.TotalRefund;
        
        if (result.NetAmountDifference > 0)
        {
            result.AdditionalPaymentRequired = result.NetAmountDifference;
        }
        else if (result.NetAmountDifference < 0)
        {
            result.RefundToCustomer = Math.Abs(result.NetAmountDifference);
        }

        _logger.LogInformation("Exchange completed: Return {ReturnReceipt}, New Sale {NewSaleReceipt}", 
            result.ReturnReceiptNo, result.NewSaleReceiptNo);

        return Result.Ok(result);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Exception during exchange transaction");
        return Result.Fail($"Exchange transaction failed: {ex.Message}");
    }
}

public class ExchangeResult
{
    public string? ReturnReceiptNo { get; set; }
    public string? NewSaleReceiptNo { get; set; }
    public decimal NetAmountDifference { get; set; }
    public decimal AdditionalPaymentRequired { get; set; }
    public decimal RefundToCustomer { get; set; }
}
```

## Error Handling

### Return and Storno Error Handling

```csharp
public async Task<Result<PrintResponse>> SafeReturnProcessingAsync(
    CustomerReturnRequest request,
    CancellationToken cancellationToken)
{
    try
    {
        var result = await ProcessCustomerReturnAsync(request, cancellationToken);

        if (result.IsSuccess)
        {
            return result;
        }

        // Handle specific return errors
        if (result.HasError<BadReceiptNoError>())
        {
            return Result.Fail("Invalid receipt number. Please verify the original receipt number.");
        }

        if (result.HasError<BadClosureNumberError>())
        {
            return Result.Fail("Receipt not found. The receipt may be from a different fiscal period.");
        }

        if (result.HasError<ReceiptNumberError>())
        {
            return Result.Fail("Receipt number format error. Use format CCCC/RRRRR.");
        }

        // Generic error handling
        var errorMessage = string.Join(", ", result.Errors.Select(e => e.Message));
        return Result.Fail($"Return processing failed: {errorMessage}");
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Exception during return processing");
        return Result.Fail($"Return processing exception: {ex.Message}");
    }
}
```

## Integration Examples

### Blazor Return Form

```razor
@page "/returns/process"
@inject ReturnProcessingService ReturnService

<h3>Process Customer Return</h3>

<EditForm Model="ReturnModel" OnValidSubmit="ProcessReturnAsync">
    <DataAnnotationsValidator />
    
    <div class="card mb-3">
        <div class="card-header">Original Receipt Information</div>
        <div class="card-body">
            <div class="row">
                <div class="col-md-6">
                    <label>Original Receipt Number *</label>
                    <InputText @bind-Value="ReturnModel.OriginalReceiptNumber" 
                              class="form-control" placeholder="CCCC/RRRRR" />
                    <ValidationMessage For="@(() => ReturnModel.OriginalReceiptNumber)" />
                </div>
                <div class="col-md-6">
                    <label>Return Reason *</label>
                    <InputSelect @bind-Value="ReturnModel.ReturnReason" class="form-control">
                        <option value="">Select reason...</option>
                        <option value="Defective product">Defective product</option>
                        <option value="Wrong size">Wrong size</option>
                        <option value="Customer changed mind">Customer changed mind</option>
                        <option value="Not as described">Not as described</option>
                    </InputSelect>
                </div>
            </div>
        </div>
    </div>

    <div class="card mb-3">
        <div class="card-header">
            Return Items
            <button type="button" class="btn btn-sm btn-primary float-end" @onclick="AddReturnItem">
                Add Item
            </button>
        </div>
        <div class="card-body">
            @foreach (var item in ReturnModel.ReturnItems.Select((item, index) => new { item, index }))
            {
                <div class="row mb-2">
                    <div class="col-md-3">
                        <label>Product Name</label>
                        <InputText @bind-Value="item.item.ProductName" class="form-control" />
                    </div>
                    <div class="col-md-2">
                        <label>Quantity to Return</label>
                        <InputNumber @bind-Value="item.item.ReturnQuantity" class="form-control" />
                    </div>
                    <div class="col-md-2">
                        <label>Original Price</label>
                        <InputNumber @bind-Value="item.item.OriginalUnitPrice" class="form-control" />
                    </div>
                    <div class="col-md-2">
                        <label>Refund Amount</label>
                        <input class="form-control" readonly 
                               value="@((item.item.ReturnQuantity * item.item.OriginalUnitPrice).ToString("N2"))" />
                    </div>
                    <div class="col-md-3">
                        <button type="button" class="btn btn-danger btn-sm mt-4" 
                                @onclick="() => RemoveReturnItem(item.index)">
                            Remove
                        </button>
                    </div>
                </div>
            }
        </div>
    </div>

    <button type="submit" class="btn btn-primary" disabled="@IsProcessing">
        @if (IsProcessing)
        {
            <i class="fas fa-spinner fa-spin"></i> Processing Return...
        }
        else
        {
            <i class="fas fa-undo"></i> Process Return
        }
    </button>
</EditForm>

@code {
    private CustomerReturnModel ReturnModel { get; set; } = new();
    private bool IsProcessing { get; set; }

    private async Task ProcessReturnAsync()
    {
        IsProcessing = true;
        
        try
        {
            var request = new CustomerReturnRequest
            {
                OriginalReceiptNumber = ReturnModel.OriginalReceiptNumber,
                ReturnReason = ReturnModel.ReturnReason,
                ReturnItems = ReturnModel.ReturnItems
            };

            var result = await ReturnService.ProcessCustomerReturnAsync(request, CancellationToken.None);
            
            if (result.IsSuccess)
            {
                await ShowSuccessMessage($"Return processed: {result.Value.ReceiptNo}");
                ReturnModel = new(); // Reset form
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

    private void AddReturnItem()
    {
        ReturnModel.ReturnItems.Add(new ReturnItemInfo());
    }

    private void RemoveReturnItem(int index)
    {
        ReturnModel.ReturnItems.RemoveAt(index);
    }
}
```

## Best Practices

### Returns Processing

1. **Validation**: Always validate original receipts before processing returns
2. **Time Limits**: Implement reasonable return time limits (e.g., 30 days)
3. **Item Tracking**: Track returned items for inventory management
4. **Receipt Reference**: Maintain clear references to original transactions

### Storno Operations

1. **Timing**: Prefer same-day storno for compliance corrections
2. **Documentation**: Require clear reasons for all storno operations
3. **Authorization**: Implement approval workflow for storno operations
4. **Audit Trail**: Maintain complete audit trail for all corrections

### Error Prevention

1. **Pre-validation**: Validate all data before processing
2. **User Training**: Train staff on proper return and storno procedures
3. **Business Rules**: Implement clear business rules for returns and corrections
4. **Error Recovery**: Have procedures for handling processing failures

## Related Topics

- **[Sales Receipts](Sales-Receipts.md)** - Original transaction processing
- **[Business Invoices](Business-Invoices.md)** - B2B transaction corrections
- **[Error Handling](../Reference/Error-Handling.md)** - Comprehensive error management
- **[Fundamental Concepts](../Core-Concepts/Fundamental-Concepts.md)** - Document types and lifecycle
