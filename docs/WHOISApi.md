# WhoisFreaks.Api.WHOISApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**BulkWhois**](WHOISApi.md#bulkwhois) | **POST** /v2.0/bulkwhois/live | Bulk WHOIS Lookup |
| [**WhoisHistory**](WHOISApi.md#whoishistory) | **GET** /v2.0/whois/history | Historical WHOIS records for a domain |
| [**WhoisLive**](WHOISApi.md#whoislive) | **GET** /v2.0/whois/live | Live WHOIS Lookup |
| [**WhoisReverse**](WHOISApi.md#whoisreverse) | **GET** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword, email, owner or company |
| [**WhoisReverseCount**](WHOISApi.md#whoisreversecount) | **GET** /v2.0/whois/reverse/count | Count reverse WHOIS matches |
| [**WhoisReverseV3**](WHOISApi.md#whoisreversev3) | **GET** /v3.0/whois/reverse | Reverse WHOIS lookup by email (v3.0) |

<a id="bulkwhois"></a>
# **BulkWhois**
> BulkWhoisResponse BulkWhois (BulkWhoisRequest bulkWhoisRequest, string? format = null)

Bulk WHOIS Lookup

Up to 100 domains in one request. 1 credit per successful domain.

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
    public class BulkWhoisExample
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
            var apiInstance = new WHOISApi(httpClient, config, httpClientHandler);
            var bulkWhoisRequest = new BulkWhoisRequest(); // BulkWhoisRequest | 
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Bulk WHOIS Lookup
                BulkWhoisResponse result = apiInstance.BulkWhois(bulkWhoisRequest, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling WHOISApi.BulkWhois: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the BulkWhoisWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Bulk WHOIS Lookup
    ApiResponse<BulkWhoisResponse> response = apiInstance.BulkWhoisWithHttpInfo(bulkWhoisRequest, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling WHOISApi.BulkWhoisWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **bulkWhoisRequest** | [**BulkWhoisRequest**](BulkWhoisRequest.md) |  |  |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**BulkWhoisResponse**](BulkWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="whoishistory"></a>
# **WhoisHistory**
> WhoisHistoricalResponse WhoisHistory (string domainName, string? format = null)

Historical WHOIS records for a domain

Every WHOIS record captured for the domain since 1986, in one response (no pagination). Cost 2 credits.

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
    public class WhoisHistoryExample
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
            var apiInstance = new WHOISApi(httpClient, config, httpClientHandler);
            var domainName = "whoisfreaks.com";  // string | Domain to fetch historical WHOIS records for
            var format = "json";  // string? |  (optional) 

            try
            {
                // Historical WHOIS records for a domain
                WhoisHistoricalResponse result = apiInstance.WhoisHistory(domainName, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling WHOISApi.WhoisHistory: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the WhoisHistoryWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Historical WHOIS records for a domain
    ApiResponse<WhoisHistoricalResponse> response = apiInstance.WhoisHistoryWithHttpInfo(domainName, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling WHOISApi.WhoisHistoryWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** | Domain to fetch historical WHOIS records for |  |
| **format** | **string?** |  | [optional]  |

### Return type

[**WhoisHistoricalResponse**](WhoisHistoricalResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Historical WHOIS records |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="whoislive"></a>
# **WhoisLive**
> WhoisResponse WhoisLive (string domainName, string? format = null)

Live WHOIS Lookup

Real-time WHOIS lookup from authoritative servers. Cost 1 credit.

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
    public class WhoisLiveExample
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
            var apiInstance = new WHOISApi(httpClient, config, httpClientHandler);
            var domainName = "whoisfreaks.com";  // string | 
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Live WHOIS Lookup
                WhoisResponse result = apiInstance.WhoisLive(domainName, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling WHOISApi.WhoisLive: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the WhoisLiveWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Live WHOIS Lookup
    ApiResponse<WhoisResponse> response = apiInstance.WhoisLiveWithHttpInfo(domainName, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling WHOISApi.WhoisLiveWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** |  |  |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**WhoisResponse**](WhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **401** | Invalid API key |  -  |
| **404** | Not found |  -  |
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="whoisreverse"></a>
# **WhoisReverse**
> ReverseWhoisResponse WhoisReverse (string? keyword = null, int? page = null, string? format = null, string? email = null, string? owner = null, string? company = null, string? mode = null, bool? exact = null)

Reverse WHOIS lookup by keyword, email, owner or company

Find every domain whose WHOIS record carries a keyword, email, owner name or company. Pass exactly one of keyword, email, owner or company. Results are paginated 100 domains per page.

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
    public class WhoisReverseExample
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
            var apiInstance = new WHOISApi(httpClient, config, httpClientHandler);
            var keyword = "whoisfreaks";  // string? | Domain keyword to search for. Matches every domain that contains it unless exact is true. (optional) 
            var page = 1;  // int? | Page number (optional) 
            var format = "json";  // string? |  (optional) 
            var email = "email_example";  // string? | Email address in the WHOIS record, matched exactly or as a regex. (optional) 
            var owner = "owner_example";  // string? | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. (optional) 
            var company = "company_example";  // string? | Company name in the WHOIS record. Matched as a phrase unless exact is true. (optional) 
            var mode = "default";  // string? | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant's name, email and company_name. (optional)  (default to default)
            var exact = false;  // bool? | Set true to match keyword, owner or company exactly. Defaults to false. (optional)  (default to false)

            try
            {
                // Reverse WHOIS lookup by keyword, email, owner or company
                ReverseWhoisResponse result = apiInstance.WhoisReverse(keyword, page, format, email, owner, company, mode, exact);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling WHOISApi.WhoisReverse: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the WhoisReverseWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Reverse WHOIS lookup by keyword, email, owner or company
    ApiResponse<ReverseWhoisResponse> response = apiInstance.WhoisReverseWithHttpInfo(keyword, page, format, email, owner, company, mode, exact);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling WHOISApi.WhoisReverseWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **keyword** | **string?** | Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional]  |
| **page** | **int?** | Page number | [optional]  |
| **format** | **string?** |  | [optional]  |
| **email** | **string?** | Email address in the WHOIS record, matched exactly or as a regex. | [optional]  |
| **owner** | **string?** | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional]  |
| **company** | **string?** | Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional]  |
| **mode** | **string?** | default returns each full WHOIS record. mini returns only num, domain_name, create_date, update_date, expiry_date and the registrant&#39;s name, email and company_name. | [optional] [default to default] |
| **exact** | **bool?** | Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to false] |

### Return type

[**ReverseWhoisResponse**](ReverseWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Reverse WHOIS results (paginated) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="whoisreversecount"></a>
# **WhoisReverseCount**
> ReverseWhoisCountResponse WhoisReverseCount (string? keyword = null, string? email = null, string? owner = null, string? company = null, string? mode = null, bool? exact = null, string? includes = null, string? format = null)

Count reverse WHOIS matches

Count the domains a reverse WHOIS search by keyword, email, owner or company would return, without fetching them. Pass exactly one of keyword, email, owner or company. Above 500,000 matches the count is an estimate. 5 credits per call.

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
    public class WhoisReverseCountExample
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
            var apiInstance = new WHOISApi(httpClient, config, httpClientHandler);
            var keyword = "whoisfreaks";  // string? | Domain keyword to search for. Matches every domain that contains it unless exact is true. (optional) 
            var email = "email_example";  // string? | Email address in the WHOIS record, matched exactly or with * as a wildcard. (optional) 
            var owner = "owner_example";  // string? | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. (optional) 
            var company = "company_example";  // string? | Company name in the WHOIS record. Matched as a phrase unless exact is true. (optional) 
            var mode = "default";  // string? | Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. (optional)  (default to default)
            var exact = false;  // bool? | Set true to match keyword, owner or company exactly. Defaults to false. (optional)  (default to false)
            var includes = "\"registrant\"";  // string? | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode=mini. (optional)  (default to "registrant")
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Count reverse WHOIS matches
                ReverseWhoisCountResponse result = apiInstance.WhoisReverseCount(keyword, email, owner, company, mode, exact, includes, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling WHOISApi.WhoisReverseCount: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the WhoisReverseCountWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Count reverse WHOIS matches
    ApiResponse<ReverseWhoisCountResponse> response = apiInstance.WhoisReverseCountWithHttpInfo(keyword, email, owner, company, mode, exact, includes, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling WHOISApi.WhoisReverseCountWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **keyword** | **string?** | Domain keyword to search for. Matches every domain that contains it unless exact is true. | [optional]  |
| **email** | **string?** | Email address in the WHOIS record, matched exactly or with * as a wildcard. | [optional]  |
| **owner** | **string?** | Owner (registrant) name in the WHOIS record. Matched as a phrase unless exact is true. | [optional]  |
| **company** | **string?** | Company name in the WHOIS record. Matched as a phrase unless exact is true. | [optional]  |
| **mode** | **string?** | Count with the same matching as the default or mini reverse WHOIS mode. In mini mode an email search looks in the registrant contact only. | [optional] [default to default] |
| **exact** | **bool?** | Set true to match keyword, owner or company exactly. Defaults to false. | [optional] [default to false] |
| **includes** | **string?** | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. Not available with mode&#x3D;mini. | [optional] [default to &quot;registrant&quot;] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**ReverseWhoisCountResponse**](ReverseWhoisCountResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Number of matching domains |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="whoisreversev3"></a>
# **WhoisReverseV3**
> ReverseWhoisV3Response WhoisReverseV3 (string email, string? includes = null, string? pageToken = null, string? format = null)

Reverse WHOIS lookup by email (v3.0)

Find every domain whose WHOIS contacts carry an email address, from the search index. Results come 50 domains per page; pass nextPageToken from one response as pageToken to get the next page. totalRecords is approximate. 5 credits per page.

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
    public class WhoisReverseV3Example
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
            var apiInstance = new WHOISApi(httpClient, config, httpClientHandler);
            var email = "admin@example.com";  // string | Email address to search for, matched exactly or with * as a wildcard.
            var includes = "\"registrant\"";  // string? | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. (optional)  (default to "registrant")
            var pageToken = "pageToken_example";  // string? | nextPageToken from the previous response. Leave out for the first page. (optional) 
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Reverse WHOIS lookup by email (v3.0)
                ReverseWhoisV3Response result = apiInstance.WhoisReverseV3(email, includes, pageToken, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling WHOISApi.WhoisReverseV3: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the WhoisReverseV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Reverse WHOIS lookup by email (v3.0)
    ApiResponse<ReverseWhoisV3Response> response = apiInstance.WhoisReverseV3WithHttpInfo(email, includes, pageToken, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling WHOISApi.WhoisReverseV3WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **email** | **string** | Email address to search for, matched exactly or with * as a wildcard. |  |
| **includes** | **string?** | Contact types an email search looks in: a comma-separated list of registrant, technical, admin and billing, or all. Defaults to registrant. | [optional] [default to &quot;registrant&quot;] |
| **pageToken** | **string?** | nextPageToken from the previous response. Leave out for the first page. | [optional]  |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**ReverseWhoisV3Response**](ReverseWhoisV3Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Reverse WHOIS results (cursor paginated) |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

