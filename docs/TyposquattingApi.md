# WhoisFreaks.Api.TyposquattingApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**SubdomainTyposquatting**](TyposquattingApi.md#subdomaintyposquatting) | **GET** /v3.0/subdomains/typos | Subdomain Typosquatting Lookup |
| [**Typosquatting**](TyposquattingApi.md#typosquatting) | **GET** /v3.0/domain/typos | Typosquatting Lookup |
| [**TyposquattingV31**](TyposquattingApi.md#typosquattingv31) | **GET** /v3.1/domain/typos | Typosquatting Lookup with Variant Type (v3.1) |

<a id="subdomaintyposquatting"></a>
# **SubdomainTyposquatting**
> TyposquatSubdomainsResponse SubdomainTyposquatting (string? keyword = null, string? pattern = null, string? pageToken = null, int? fetchSize = null)

Subdomain Typosquatting Lookup

Find subdomains that carry a typo variant of a brand as one of their labels, such as login.paypa1.example.com. Phishing pages often hide the brand in the subdomain of an unrelated domain, so these hosts never show up in a domain typosquatting search. Pass either keyword or pattern, not both. 5 credits per page.

### Example
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using WhoisFreaks.Api;
using WhoisFreaks.Client;
using WhoisFreaks.Model;

namespace Example
{
    public class SubdomainTyposquattingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // Configure API key authorization: ApiKeyAuth
            config.AddApiKey("apiKey", "YOUR_API_KEY");
            // Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
            // config.AddApiKeyPrefix("apiKey", "Bearer");

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new TyposquattingApi(httpClient, config, httpClientHandler);
            var keyword = "paypal";  // string? | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. (optional) 
            var pattern = "paypa*";  // string? | Wildcard search string, where '*' matches any characters and '?' matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. (optional) 
            var pageToken = "pageToken_example";  // string? | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. (optional) 
            var fetchSize = 100;  // int? | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. (optional)  (default to 100)

            try
            {
                // Subdomain Typosquatting Lookup
                TyposquatSubdomainsResponse result = apiInstance.SubdomainTyposquatting(keyword, pattern, pageToken, fetchSize);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling TyposquattingApi.SubdomainTyposquatting: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the SubdomainTyposquattingWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Subdomain Typosquatting Lookup
    ApiResponse<TyposquatSubdomainsResponse> response = apiInstance.SubdomainTyposquattingWithHttpInfo(keyword, pattern, pageToken, fetchSize);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling TyposquattingApi.SubdomainTyposquattingWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **keyword** | **string?** | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. | [optional]  |
| **pattern** | **string?** | Wildcard search string, where &#39;*&#39; matches any characters and &#39;?&#39; matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. | [optional]  |
| **pageToken** | **string?** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. | [optional]  |
| **fetchSize** | **int?** | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. | [optional] [default to 100] |

### Return type

[**TyposquatSubdomainsResponse**](TyposquatSubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Bad request |  -  |
| **401** | Invalid API key |  -  |
| **404** | Not found |  -  |
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="typosquatting"></a>
# **Typosquatting**
> TyposquattingResponse Typosquatting (string? keyword = null, string? pattern = null, string? pageToken = null, bool? includeCombos = null)

Typosquatting Lookup

Find typo variants of a brand. 5 credits per page.

### Example
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using WhoisFreaks.Api;
using WhoisFreaks.Client;
using WhoisFreaks.Model;

namespace Example
{
    public class TyposquattingExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // Configure API key authorization: ApiKeyAuth
            config.AddApiKey("apiKey", "YOUR_API_KEY");
            // Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
            // config.AddApiKeyPrefix("apiKey", "Bearer");

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new TyposquattingApi(httpClient, config, httpClientHandler);
            var keyword = "whoisfreaks";  // string? |  (optional) 
            var pattern = "whois*";  // string? |  (optional) 
            var pageToken = "pageToken_example";  // string? |  (optional) 
            var includeCombos = false;  // bool? | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. (optional)  (default to false)

            try
            {
                // Typosquatting Lookup
                TyposquattingResponse result = apiInstance.Typosquatting(keyword, pattern, pageToken, includeCombos);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling TyposquattingApi.Typosquatting: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the TyposquattingWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Typosquatting Lookup
    ApiResponse<TyposquattingResponse> response = apiInstance.TyposquattingWithHttpInfo(keyword, pattern, pageToken, includeCombos);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling TyposquattingApi.TyposquattingWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **keyword** | **string?** |  | [optional]  |
| **pattern** | **string?** |  | [optional]  |
| **pageToken** | **string?** |  | [optional]  |
| **includeCombos** | **bool?** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [optional] [default to false] |

### Return type

[**TyposquattingResponse**](TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Bad request |  -  |
| **401** | Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="typosquattingv31"></a>
# **TyposquattingV31**
> TyposquattingResponseV31 TyposquattingV31 (string? keyword = null, string? pattern = null, string? pageToken = null, bool? includeCombos = null)

Typosquatting Lookup with Variant Type (v3.1)

Find registered domains that look like a brand. Same request, results and price as v3.0; v3.1 also returns variantType for each domain, which says what kind of lookalike it is. Pass either keyword or pattern, not both. 5 credits per page.

### Example
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using WhoisFreaks.Api;
using WhoisFreaks.Client;
using WhoisFreaks.Model;

namespace Example
{
    public class TyposquattingV31Example
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // Configure API key authorization: ApiKeyAuth
            config.AddApiKey("apiKey", "YOUR_API_KEY");
            // Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
            // config.AddApiKeyPrefix("apiKey", "Bearer");

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new TyposquattingApi(httpClient, config, httpClientHandler);
            var keyword = "whoisfreaks";  // string? | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both. (optional) 
            var pattern = "whois*";  // string? | Wildcard search string, where '*' matches any characters. Pass either keyword or pattern, not both. (optional) 
            var pageToken = "pageToken_example";  // string? | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it. (optional) 
            var includeCombos = false;  // bool? | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. (optional)  (default to false)

            try
            {
                // Typosquatting Lookup with Variant Type (v3.1)
                TyposquattingResponseV31 result = apiInstance.TyposquattingV31(keyword, pattern, pageToken, includeCombos);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling TyposquattingApi.TyposquattingV31: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the TyposquattingV31WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Typosquatting Lookup with Variant Type (v3.1)
    ApiResponse<TyposquattingResponseV31> response = apiInstance.TyposquattingV31WithHttpInfo(keyword, pattern, pageToken, includeCombos);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling TyposquattingApi.TyposquattingV31WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **keyword** | **string?** | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both. | [optional]  |
| **pattern** | **string?** | Wildcard search string, where &#39;*&#39; matches any characters. Pass either keyword or pattern, not both. | [optional]  |
| **pageToken** | **string?** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it. | [optional]  |
| **includeCombos** | **bool?** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [optional] [default to false] |

### Return type

[**TyposquattingResponseV31**](TyposquattingResponseV31.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Bad request |  -  |
| **401** | Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

