# Currency Configuration

The CronisNext Fiscal Printer Library provides **comprehensive currency configuration** capabilities for **multi-currency operations**, **exchange rate management**, and **foreign currency transaction processing** in international point-of-sale environments.

## Currency Configuration Architecture

Currency configuration enables seamless multi-currency operations with real-time exchange rate management:

```mermaid
graph TD
    A[Currency Configuration] → B[Base Currency Setup]
    A → C[Foreign Currency Config]
    A → D[Exchange Rate Management]
    
    B → E[Local Currency Settings]
    B → F[Default Currency Rules]
    
    C → G[Euro Configuration]
    C → H[Custom Currencies]
    C → I[Currency Mapping]
    
    D → J[Rate Updates]
    D → K[Conversion Logic]
    D → L[Rate Validation]
```

### Supported Currency Types

| Currency Type | Configuration Method | Exchange Rate | Usage |
|---------------|---------------------|---------------|--------|
| **Local Currency** | System default | 1.0 (base) | Primary business currency |
| **Euro (EUR)** | Built-in support | Configurable | Standard European currency |
| **Custom Currency 1-5** | Manual configuration | User-defined | USD, GBP, CHF, JPY, CAD, etc. |
| **Transaction Currency** | Runtime selection | Automatic conversion | Per-transaction basis |

## Base Currency Configuration

### Local Currency Setup

```csharp
public class BaseCurrencyConfigurationService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly ILogger<BaseCurrencyConfigurationService> _logger;

    public async Task<Result<CurrencySettings>> GetCurrentCurrencySettingsAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            var settings = new CurrencySettings
            {
                LocalCurrency = new LocalCurrencyInfo
                {
                    Code = "RON", // Romanian Leu - adjust for your region
                    Symbol = "LEI",
                    DecimalPlaces = 2,
                    ExchangeRate = 1.0m // Base currency always 1.0
                }
            };

            // Read Euro configuration
            var euroRateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
            if (euroRateResult.IsSuccess)
            {
                settings.EuroConfiguration = new EuroCurrencyInfo
                {
                    Code = "EUR",
                    Symbol = "€",
                    DecimalPlaces = 2,
                    ExchangeRate = euroRateResult.Value,
                    LastUpdated = DateTime.UtcNow
                };
            }

            // Read custom currencies
            var customCurrenciesResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
            if (customCurrenciesResult.IsSuccess)
            {
                settings.CustomCurrencies = customCurrenciesResult.Value
                    .Select(c => new CustomCurrencyInfo
                    {
                        Code = c.Name,
                        Symbol = GetCurrencySymbol(c.Name),
                        DecimalPlaces = 2,
                        ExchangeRate = c.ExchangeRate,
                        LastUpdated = DateTime.UtcNow
                    }).ToList();
            }

            return Result.Ok(settings);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to read currency settings");
            return Result.Fail($"Currency settings read failed: {ex.Message}");
        }
    }

    private string GetCurrencySymbol(string currencyCode)
    {
        return currencyCode switch
        {
            "USD" => "$",
            "GBP" => "£",
            "CHF" => "CHF",
            "JPY" => "¥",
            "CAD" => "C$",
            "AUD" => "A$",
            "SEK" => "kr",
            "NOK" => "kr",
            "DKK" => "kr",
            "PLN" => "zł",
            "CZK" => "Kč",
            "HUF" => "Ft",
            "BGN" => "лв",
            "HRK" => "kn",
            "RSD" => "дин",
            _ => currencyCode
        };
    }
}

public class CurrencySettings
{
    public LocalCurrencyInfo LocalCurrency { get; set; } = new();
    public EuroCurrencyInfo? EuroConfiguration { get; set; }
    public List<CustomCurrencyInfo> CustomCurrencies { get; set; } = new();
    public CurrencyDisplaySettings DisplaySettings { get; set; } = new();
}

public class LocalCurrencyInfo
{
    public string Code { get; set; } = "";
    public string Symbol { get; set; } = "";
    public int DecimalPlaces { get; set; } = 2;
    public decimal ExchangeRate { get; set; } = 1.0m;
}

public class EuroCurrencyInfo
{
    public string Code { get; set; } = "EUR";
    public string Symbol { get; set; } = "€";
    public int DecimalPlaces { get; set; } = 2;
    public decimal ExchangeRate { get; set; }
    public DateTime LastUpdated { get; set; }
    public bool IsActive { get; set; } = true;
}

public class CustomCurrencyInfo
{
    public string Code { get; set; } = "";
    public string Symbol { get; set; } = "";
    public int DecimalPlaces { get; set; } = 2;
    public decimal ExchangeRate { get; set; }
    public DateTime LastUpdated { get; set; }
    public bool IsActive { get; set; } = true;
    public string? Description { get; set; }
}

public class CurrencyDisplaySettings
{
    public bool ShowCurrencySymbol { get; set; } = true;
    public bool ShowCurrencyCode { get; set; } = false;
    public CurrencyPosition SymbolPosition { get; set; } = CurrencyPosition.Before;
    public string DecimalSeparator { get; set; } = ".";
    public string ThousandSeparator { get; set; } = ",";
}

public enum CurrencyPosition
{
    Before,
    After
}
```

## Euro Currency Configuration

### Euro Exchange Rate Management

```csharp
public class EuroCurrencyConfigurationService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IExchangeRateProvider _exchangeRateProvider;
    private readonly ILogger<EuroCurrencyConfigurationService> _logger;

    public async Task<Result> ConfigureEuroRateAsync(
        decimal exchangeRate,
        CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Configuring Euro exchange rate: {Rate}", exchangeRate);

            // Validate exchange rate
            var validationResult = ValidateExchangeRate(exchangeRate, "EUR");
            if (validationResult.IsFailed)
            {
                return validationResult;
            }

            // Set Euro rate on fiscal printer
            var setRateResult = await _fiscalPrinter.SetEuroRateAsync(exchangeRate, cancellationToken);
            if (setRateResult.IsFailed)
            {
                _logger.LogError("Failed to set Euro rate: {Errors}", 
                    string.Join(", ", setRateResult.Errors));
                return setRateResult;
            }

            // Verify the rate was set correctly
            var verifyResult = await VerifyEuroRateAsync(exchangeRate, cancellationToken);
            if (verifyResult.IsFailed)
            {
                return verifyResult;
            }

            _logger.LogInformation("Euro exchange rate configured successfully: {Rate}", exchangeRate);
            return Result.Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during Euro rate configuration");
            return Result.Fail($"Euro rate configuration failed: {ex.Message}");
        }
    }

    public async Task<Result> UpdateEuroRateFromProviderAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Updating Euro rate from external provider");

            // Get current rate from provider
            var currentRate = await _exchangeRateProvider.GetExchangeRateAsync("EUR", cancellationToken);
            if (currentRate.IsFailed)
            {
                return Result.Fail($"Failed to get Euro rate: {currentRate.Errors}");
            }

            // Apply rate with validation
            return await ConfigureEuroRateAsync(currentRate.Value, cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during Euro rate update from provider");
            return Result.Fail($"Euro rate update failed: {ex.Message}");
        }
    }

    public async Task<Result<EuroRateInfo>> GetEuroRateInfoAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            var rateResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
            if (rateResult.IsFailed)
            {
                return Result.Fail("Failed to read Euro rate");
            }

            var euroInfo = new EuroRateInfo
            {
                ExchangeRate = rateResult.Value,
                LastUpdated = DateTime.UtcNow, // Would need to track this separately
                IsConfigured = rateResult.Value > 0,
                Status = rateResult.Value > 0 ? "Active" : "Not Configured"
            };

            return Result.Ok(euroInfo);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception reading Euro rate info");
            return Result.Fail($"Euro rate read failed: {ex.Message}");
        }
    }

    private async Task<Result> VerifyEuroRateAsync(
        decimal expectedRate,
        CancellationToken cancellationToken)
    {
        var readResult = await _fiscalPrinter.ReadEuroRateAsync(cancellationToken);
        if (readResult.IsFailed)
        {
            return Result.Fail("Failed to verify Euro rate");
        }

        if (Math.Abs(readResult.Value - expectedRate) > 0.0001m)
        {
            return Result.Fail($"Euro rate verification failed: Expected {expectedRate}, Got {readResult.Value}");
        }

        return Result.Ok();
    }

    private Result ValidateExchangeRate(decimal rate, string currencyCode)
    {
        if (rate <= 0)
        {
            return Result.Fail($"Exchange rate must be positive for {currencyCode}");
        }

        if (rate > 1000)
        {
            return Result.Fail($"Exchange rate seems unusually high for {currencyCode}: {rate}");
        }

        if (rate < 0.0001m)
        {
            return Result.Fail($"Exchange rate seems unusually low for {currencyCode}: {rate}");
        }

        return Result.Ok();
    }
}

public class EuroRateInfo
{
    public decimal ExchangeRate { get; set; }
    public DateTime LastUpdated { get; set; }
    public bool IsConfigured { get; set; }
    public string Status { get; set; } = "";
}
```

## Custom Currency Configuration

### Multi-Currency Setup Service

```csharp
public class CustomCurrencyConfigurationService
{
    private readonly IFiscalPrinterService _fiscalPrinter;
    private readonly IExchangeRateProvider _exchangeRateProvider;
    private readonly ICurrencyRepository _currencyRepository;
    private readonly ILogger<CustomCurrencyConfigurationService> _logger;

    public async Task<Result> ConfigureCustomCurrenciesAsync(
        List<CustomCurrencyDefinition> currencies,
        CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Configuring {Count} custom currencies", currencies.Count);

            if (currencies.Count > 5)
            {
                return Result.Fail("Maximum 5 custom currencies supported");
            }

            // Validate all currencies first
            foreach (var currency in currencies)
            {
                var validation = ValidateCurrencyDefinition(currency);
                if (validation.IsFailed)
                {
                    return Result.Fail($"Currency validation failed for {currency.Code}: {validation.Errors}");
                }
            }

            // Prepare currency list for fiscal printer
            var fiscalCurrencies = new List<Currency>();
            
            for (int i = 0; i < 5; i++)
            {
                if (i < currencies.Count)
                {
                    var currency = currencies[i];
                    fiscalCurrencies.Add(new Currency
                    {
                        Name = currency.Code,
                        ExchangeRate = currency.ExchangeRate
                    });
                }
                else
                {
                    // Fill empty slots
                    fiscalCurrencies.Add(new Currency
                    {
                        Name = "",
                        ExchangeRate = 0
                    });
                }
            }

            // Set custom currencies on fiscal printer
            var setResult = await _fiscalPrinter.SetCustomForeignCurrencyAsync(fiscalCurrencies, cancellationToken);
            if (setResult.IsFailed)
            {
                _logger.LogError("Failed to set custom currencies: {Errors}", 
                    string.Join(", ", setResult.Errors));
                return setResult;
            }

            // Store configuration in repository for future reference
            await _currencyRepository.SaveCurrencyConfigurationAsync(currencies, cancellationToken);

            _logger.LogInformation("Custom currencies configured successfully");
            return Result.Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during custom currency configuration");
            return Result.Fail($"Custom currency configuration failed: {ex.Message}");
        }
    }

    public async Task<Result<List<CustomCurrencyDefinition>>> GetConfiguredCustomCurrenciesAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            var readResult = await _fiscalPrinter.ReadCustomForeignCurrencyAsync(cancellationToken);
            if (readResult.IsFailed)
            {
                return Result.Fail("Failed to read custom currencies");
            }

            var configuredCurrencies = readResult.Value
                .Where(c => !string.IsNullOrEmpty(c.Name) && c.ExchangeRate > 0)
                .Select(c => new CustomCurrencyDefinition
                {
                    Code = c.Name,
                    ExchangeRate = c.ExchangeRate,
                    Symbol = GetCurrencySymbol(c.Name),
                    Description = GetCurrencyDescription(c.Name),
                    IsActive = true
                }).ToList();

            return Result.Ok(configuredCurrencies);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception reading custom currencies");
            return Result.Fail($"Custom currency read failed: {ex.Message}");
        }
    }

    public async Task<Result> UpdateCurrencyRatesFromProviderAsync(
        CancellationToken cancellationToken = default)
    {
        try
        {
            _logger.LogInformation("Updating currency rates from external provider");

            // Get current configuration
            var currentCurrenciesResult = await GetConfiguredCustomCurrenciesAsync(cancellationToken);
            if (currentCurrenciesResult.IsFailed)
            {
                return currentCurrenciesResult;
            }

            var updatedCurrencies = new List<CustomCurrencyDefinition>();

            foreach (var currency in currentCurrenciesResult.Value)
            {
                if (currency.IsActive)
                {
                    var newRateResult = await _exchangeRateProvider.GetExchangeRateAsync(
                        currency.Code, cancellationToken);
                    
                    if (newRateResult.IsSuccess)
                    {
                        currency.ExchangeRate = newRateResult.Value;
                        currency.LastUpdated = DateTime.UtcNow;
                        _logger.LogInformation("Updated {Currency} rate to {Rate}", 
                            currency.Code, currency.ExchangeRate);
                    }
                    else
                    {
                        _logger.LogWarning("Failed to update {Currency} rate: {Error}", 
                            currency.Code, string.Join(", ", newRateResult.Errors));
                    }
                }

                updatedCurrencies.Add(currency);
            }

            // Apply updated rates
            return await ConfigureCustomCurrenciesAsync(updatedCurrencies, cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during currency rate update");
            return Result.Fail($"Currency rate update failed: {ex.Message}");
        }
    }

    public async Task<Result> ConfigureCommonCurrenciesAsync(
        List<string> currencyCodes,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var currencies = new List<CustomCurrencyDefinition>();

            foreach (var code in currencyCodes.Take(5)) // Max 5 currencies
            {
                var rateResult = await _exchangeRateProvider.GetExchangeRateAsync(code, cancellationToken);
                if (rateResult.IsSuccess)
                {
                    currencies.Add(new CustomCurrencyDefinition
                    {
                        Code = code,
                        ExchangeRate = rateResult.Value,
                        Symbol = GetCurrencySymbol(code),
                        Description = GetCurrencyDescription(code),
                        IsActive = true
                    });
                }
                else
                {
                    _logger.LogWarning("Failed to get rate for {Currency}: {Error}", 
                        code, string.Join(", ", rateResult.Errors));
                }
            }

            if (!currencies.Any())
            {
                return Result.Fail("No valid exchange rates obtained for specified currencies");
            }

            return await ConfigureCustomCurrenciesAsync(currencies, cancellationToken);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception during common currencies configuration");
            return Result.Fail($"Common currencies configuration failed: {ex.Message}");
        }
    }

    private Result ValidateCurrencyDefinition(CustomCurrencyDefinition currency)
    {
        if (string.IsNullOrWhiteSpace(currency.Code))
        {
            return Result.Fail("Currency code cannot be empty");
        }

        if (currency.Code.Length != 3)
        {
            return Result.Fail($"Currency code must be 3 characters: {currency.Code}");
        }

        if (currency.ExchangeRate <= 0)
        {
            return Result.Fail($"Exchange rate must be positive for {currency.Code}");
        }

        return Result.Ok();
    }

    private string GetCurrencySymbol(string currencyCode)
    {
        return currencyCode switch
        {
            "USD" => "$",
            "GBP" => "£",
            "CHF" => "CHF",
            "JPY" => "¥",
            "CAD" => "C$",
            "AUD" => "A$",
            "SEK" => "kr",
            "NOK" => "kr",
            "DKK" => "kr",
            "PLN" => "zł",
            "CZK" => "Kč",
            "HUF" => "Ft",
            "BGN" => "лв",
            "HRK" => "kn",
            "RSD" => "дин",
            _ => currencyCode
        };
    }

    private string GetCurrencyDescription(string currencyCode)
    {
        return currencyCode switch
        {
            "USD" => "US Dollar",
            "GBP" => "British Pound",
            "CHF" => "Swiss Franc",
            "JPY" => "Japanese Yen",
            "CAD" => "Canadian Dollar",
            "AUD" => "Australian Dollar",
            "SEK" => "Swedish Krona",
            "NOK" => "Norwegian Krone",
            "DKK" => "Danish Krone",
            "PLN" => "Polish Zloty",
            "CZK" => "Czech Koruna",
            "HUF" => "Hungarian Forint",
            "BGN" => "Bulgarian Lev",
            "HRK" => "Croatian Kuna",
            "RSD" => "Serbian Dinar",
            _ => $"{currencyCode} Currency"
        };
    }
}

public class CustomCurrencyDefinition
{
    public string Code { get; set; } = "";
    public decimal ExchangeRate { get; set; }
    public string Symbol { get; set; } = "";
    public string Description { get; set; } = "";
    public bool IsActive { get; set; } = true;
    public DateTime LastUpdated { get; set; } = DateTime.UtcNow;
}
```

## Exchange Rate Providers

### External Exchange Rate Integration

```csharp
public interface IExchangeRateProvider
{
    Task<Result<decimal>> GetExchangeRateAsync(string currencyCode, CancellationToken cancellationToken = default);
    Task<Result<Dictionary<string, decimal>>> GetMultipleRatesAsync(List<string> currencyCodes, CancellationToken cancellationToken = default);
    Task<bool> IsAvailableAsync(CancellationToken cancellationToken = default);
}

public class ExchangeRateProvider : IExchangeRateProvider
{
    private readonly HttpClient _httpClient;
    private readonly IConfiguration _configuration;
    private readonly IMemoryCache _cache;
    private readonly ILogger<ExchangeRateProvider> _logger;

    public ExchangeRateProvider(
        HttpClient httpClient,
        IConfiguration configuration,
        IMemoryCache cache,
        ILogger<ExchangeRateProvider> logger)
    {
        _httpClient = httpClient;
        _configuration = configuration;
        _cache = cache;
        _logger = logger;
    }

    public async Task<Result<decimal>> GetExchangeRateAsync(
        string currencyCode, 
        CancellationToken cancellationToken = default)
    {
        try
        {
            // Check cache first
            var cacheKey = $"exchange_rate_{currencyCode}";
            if (_cache.TryGetValue(cacheKey, out decimal cachedRate))
            {
                _logger.LogDebug("Using cached exchange rate for {Currency}: {Rate}", currencyCode, cachedRate);
                return Result.Ok(cachedRate);
            }

            // Get base currency from configuration
            var baseCurrency = _configuration.GetValue<string>("Currency:BaseCurrency", "RON");
            
            // For demo purposes - in real implementation, call actual exchange rate API
            var rate = await GetRateFromApiAsync(baseCurrency, currencyCode, cancellationToken);
            
            if (rate.IsSuccess)
            {
                // Cache for 1 hour
                _cache.Set(cacheKey, rate.Value, TimeSpan.FromHours(1));
                _logger.LogInformation("Retrieved exchange rate for {Currency}: {Rate}", currencyCode, rate.Value);
            }

            return rate;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Exception getting exchange rate for {Currency}", currencyCode);
            return Result.Fail($"Exchange rate retrieval failed: {ex.Message}");
        }
    }

    public async Task<Result<Dictionary<string, decimal>>> GetMultipleRatesAsync(
        List<string> currencyCodes, 
        CancellationToken cancellationToken = default)
    {
        var rates = new Dictionary<string, decimal>();
        var errors = new List<string>();

        foreach (var currencyCode in currencyCodes)
        {
            var rateResult = await GetExchangeRateAsync(currencyCode, cancellationToken);
            if (rateResult.IsSuccess)
            {
                rates[currencyCode] = rateResult.Value;
            }
            else
            {
                errors.AddRange(rateResult.Errors);
            }
        }

        return errors.Any() && !rates.Any() 
            ? Result.Fail(errors) 
            : Result.Ok(rates);
    }

    public async Task<bool> IsAvailableAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            // Simple availability check
            var testResult = await GetExchangeRateAsync("USD", cancellationToken);
            return testResult.IsSuccess;
        }
        catch
        {
            return false;
        }
    }

    private async Task<Result<decimal>> GetRateFromApiAsync(
        string baseCurrency, 
        string targetCurrency, 
        CancellationToken cancellationToken)
    {
        // Mock implementation - replace with actual API calls
        // Examples: exchangerate-api.com, fixer.io, currencylayer.com
        
        var mockRates = new Dictionary<string, decimal>
        {
            ["USD"] = 4.85m,   // RON to USD
            ["EUR"] = 4.97m,   // RON to EUR  
            ["GBP"] = 5.82m,   // RON to GBP
            ["CHF"] = 5.35m,   // RON to CHF
            ["JPY"] = 0.032m,  // RON to JPY
            ["CAD"] = 3.58m,   // RON to CAD
            ["AUD"] = 3.15m,   // RON to AUD
        };

        await Task.Delay(100, cancellationToken); // Simulate API call

        if (mockRates.TryGetValue(targetCurrency, out var rate))
        {
            return Result.Ok(rate);
        }

        return Result.Fail($"Exchange rate not available for {targetCurrency}");
    }
}
```

## Blazor Currency Configuration UI

### Currency Management Component

```razor
@* CurrencyConfigurationComponent.razor *@
@inject EuroCurrencyConfigurationService EuroService
@inject CustomCurrencyConfigurationService CustomCurrencyService
@inject BaseCurrencyConfigurationService BaseCurrencyService

<div class="currency-configuration">
    <div class="row">
        <div class="col-md-6">
            <div class="card">
                <div class="card-header">
                    <h5>Euro Configuration</h5>
                </div>
                <div class="card-body">
                    @if (EuroInfo != null)
                    {
                        <div class="current-rate mb-3">
                            <label>Current Euro Rate:</label>
                            <div class="input-group">
                                <input type="number" class="form-control" @bind="EuroRate" 
                                       step="0.0001" min="0" placeholder="Exchange rate" />
                                <button class="btn btn-primary" @onclick="UpdateEuroRateAsync">
                                    Update Rate
                                </button>
                            </div>
                            <small class="text-muted">
                                Last updated: @EuroInfo.LastUpdated.ToString("yyyy-MM-dd HH:mm")
                            </small>
                        </div>
                        
                        <button class="btn btn-secondary" @onclick="RefreshEuroRateAsync">
                            <i class="fas fa-refresh"></i> Refresh from Provider
                        </button>
                    }
                    else
                    {
                        <button class="btn btn-primary" @onclick="LoadEuroInfoAsync">
                            Load Euro Configuration
                        </button>
                    }
                </div>
            </div>
        </div>

        <div class="col-md-6">
            <div class="card">
                <div class="card-header">
                    <h5>Custom Currencies</h5>
                </div>
                <div class="card-body">
                    @if (CustomCurrencies != null && CustomCurrencies.Any())
                    {
                        <div class="currency-list">
                            @foreach (var currency in CustomCurrencies)
                            {
                                <div class="currency-item mb-2 p-2 border rounded">
                                    <div class="row align-items-center">
                                        <div class="col-md-3">
                                            <strong>@currency.Code</strong><br>
                                            <small class="text-muted">@currency.Symbol</small>
                                        </div>
                                        <div class="col-md-6">
                                            <input type="number" class="form-control form-control-sm" 
                                                   @bind="currency.ExchangeRate" step="0.0001" />
                                        </div>
                                        <div class="col-md-3">
                                            <button class="btn btn-sm btn-outline-danger" 
                                                    @onclick="() => RemoveCurrency(currency)">
                                                <i class="fas fa-trash"></i>
                                            </button>
                                        </div>
                                    </div>
                                </div>
                            }
                        </div>
                        
                        <button class="btn btn-success" @onclick="SaveCustomCurrenciesAsync">
                            <i class="fas fa-save"></i> Save Changes
                        </button>
                    }
                    
                    <button class="btn btn-outline-primary" @onclick="ShowAddCurrencyModal">
                        <i class="fas fa-plus"></i> Add Currency
                    </button>
                    
                    <button class="btn btn-outline-secondary" @onclick="UpdateAllRatesAsync">
                        <i class="fas fa-refresh"></i> Update All Rates
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Quick Setup Section -->
    <div class="row mt-3">
        <div class="col-12">
            <div class="card">
                <div class="card-header">
                    <h5>Quick Setup</h5>
                </div>
                <div class="card-body">
                    <div class="row">
                        <div class="col-md-6">
                            <h6>Common Currency Sets</h6>
                            <div class="btn-group-vertical w-100">
                                <button class="btn btn-outline-info" @onclick="() => SetupCommonCurrencies(EuropeanCurrencies)">
                                    European Currencies (USD, GBP, CHF, PLN)
                                </button>
                                <button class="btn btn-outline-info" @onclick="() => SetupCommonCurrencies(GlobalCurrencies)">
                                    Global Currencies (USD, GBP, JPY, CAD, AUD)
                                </button>
                                <button class="btn btn-outline-info" @onclick="() => SetupCommonCurrencies(BalkanCurrencies)">
                                    Balkan Currencies (USD, EUR, HRK, RSD, BGN)
                                </button>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <h6>Currency Status</h6>
                            @if (CurrencySettings != null)
                            {
                                <div class="currency-status">
                                    <div class="status-item">
                                        <span class="badge badge-primary">Local:</span> 
                                        @CurrencySettings.LocalCurrency.Code (@CurrencySettings.LocalCurrency.Symbol)
                                    </div>
                                    @if (CurrencySettings.EuroConfiguration?.IsActive == true)
                                    {
                                        <div class="status-item">
                                            <span class="badge badge-success">Euro:</span> 
                                            @CurrencySettings.EuroConfiguration.ExchangeRate.ToString("N4")
                                        </div>
                                    }
                                    <div class="status-item">
                                        <span class="badge badge-info">Custom:</span> 
                                        @CurrencySettings.CustomCurrencies.Count(c => c.IsActive) active
                                    </div>
                                </div>
                            }
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

@code {
    private EuroRateInfo? EuroInfo { get; set; }
    private decimal EuroRate { get; set; }
    private List<CustomCurrencyDefinition>? CustomCurrencies { get; set; }
    private CurrencySettings? CurrencySettings { get; set; }

    private readonly List<string> EuropeanCurrencies = ["USD", "GBP", "CHF", "PLN"];
    private readonly List<string> GlobalCurrencies = ["USD", "GBP", "JPY", "CAD", "AUD"];
    private readonly List<string> BalkanCurrencies = ["USD", "EUR", "HRK", "RSD", "BGN"];

    protected override async Task OnInitializedAsync()
    {
        await LoadAllConfigurationsAsync();
    }

    private async Task LoadAllConfigurationsAsync()
    {
        await LoadEuroInfoAsync();
        await LoadCustomCurrenciesAsync();
        await LoadCurrencySettingsAsync();
    }

    private async Task LoadEuroInfoAsync()
    {
        try
        {
            var result = await EuroService.GetEuroRateInfoAsync();
            if (result.IsSuccess)
            {
                EuroInfo = result.Value;
                EuroRate = EuroInfo.ExchangeRate;
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Failed to load Euro info: {ex.Message}");
        }
        StateHasChanged();
    }

    private async Task LoadCustomCurrenciesAsync()
    {
        try
        {
            var result = await CustomCurrencyService.GetConfiguredCustomCurrenciesAsync();
            if (result.IsSuccess)
            {
                CustomCurrencies = result.Value;
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Failed to load custom currencies: {ex.Message}");
        }
        StateHasChanged();
    }

    private async Task LoadCurrencySettingsAsync()
    {
        try
        {
            var result = await BaseCurrencyService.GetCurrentCurrencySettingsAsync();
            if (result.IsSuccess)
            {
                CurrencySettings = result.Value;
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Failed to load currency settings: {ex.Message}");
        }
        StateHasChanged();
    }

    private async Task UpdateEuroRateAsync()
    {
        try
        {
            var result = await EuroService.ConfigureEuroRateAsync(EuroRate);
            if (result.IsSuccess)
            {
                await ShowSuccessMessage("Euro rate updated successfully");
                await LoadEuroInfoAsync();
            }
            else
            {
                await ShowErrorMessage($"Failed to update Euro rate: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Error updating Euro rate: {ex.Message}");
        }
    }

    private async Task RefreshEuroRateAsync()
    {
        try
        {
            var result = await EuroService.UpdateEuroRateFromProviderAsync();
            if (result.IsSuccess)
            {
                await ShowSuccessMessage("Euro rate refreshed from provider");
                await LoadEuroInfoAsync();
            }
            else
            {
                await ShowErrorMessage($"Failed to refresh Euro rate: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Error refreshing Euro rate: {ex.Message}");
        }
    }

    private async Task SaveCustomCurrenciesAsync()
    {
        if (CustomCurrencies == null) return;

        try
        {
            var result = await CustomCurrencyService.ConfigureCustomCurrenciesAsync(CustomCurrencies);
            if (result.IsSuccess)
            {
                await ShowSuccessMessage("Custom currencies saved successfully");
                await LoadCustomCurrenciesAsync();
            }
            else
            {
                await ShowErrorMessage($"Failed to save custom currencies: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Error saving custom currencies: {ex.Message}");
        }
    }

    private async Task SetupCommonCurrencies(List<string> currencyCodes)
    {
        try
        {
            var result = await CustomCurrencyService.ConfigureCommonCurrenciesAsync(currencyCodes);
            if (result.IsSuccess)
            {
                await ShowSuccessMessage($"Configured {currencyCodes.Count} currencies successfully");
                await LoadCustomCurrenciesAsync();
            }
            else
            {
                await ShowErrorMessage($"Failed to setup currencies: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Error setting up currencies: {ex.Message}");
        }
    }

    private async Task UpdateAllRatesAsync()
    {
        try
        {
            var result = await CustomCurrencyService.UpdateCurrencyRatesFromProviderAsync();
            if (result.IsSuccess)
            {
                await ShowSuccessMessage("All currency rates updated successfully");
                await LoadCustomCurrenciesAsync();
            }
            else
            {
                await ShowErrorMessage($"Failed to update rates: {string.Join(", ", result.Errors)}");
            }
        }
        catch (Exception ex)
        {
            await ShowErrorMessage($"Error updating rates: {ex.Message}");
        }
    }

    private void RemoveCurrency(CustomCurrencyDefinition currency)
    {
        CustomCurrencies?.Remove(currency);
        StateHasChanged();
    }

    private void ShowAddCurrencyModal()
    {
        // Implementation for add currency modal
    }
}
```

## Best Practices

### Currency Configuration

1. **Validation**: Always validate exchange rates before applying
2. **Backup**: Backup currency configuration before changes
3. **Monitoring**: Monitor exchange rate changes and updates
4. **Fallbacks**: Implement fallback mechanisms for rate providers
5. **Audit Trail**: Log all currency configuration changes

### Exchange Rate Management

1. **Frequency**: Update rates at appropriate intervals (daily/hourly)
2. **Caching**: Cache rates to reduce API calls
3. **Validation**: Validate rates against reasonable ranges
4. **Multiple Sources**: Use multiple rate providers for reliability
5. **Error Handling**: Handle rate provider failures gracefully

### Multi-Currency Operations

1. **Consistency**: Ensure consistent currency handling across the application
2. **Rounding**: Handle currency rounding correctly
3. **Display**: Format currencies according to local conventions
4. **Conversion**: Provide clear conversion information to users
5. **Compliance**: Follow local regulations for currency handling

## Related Topics

- **[Payment Configuration](Payment-Configuration.md)** - Custom payment methods setup
- **[Currency Handling](../Core-Concepts/Currency-Handling.md)** - Multi-currency transaction processing
- **[Payment Processing](../System-Management/Payment-Processing.md)** - Comprehensive payment handling
- **[System Configuration](System-Configuration.md)** - General system settings
