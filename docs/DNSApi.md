# WhoisFreaks.Api.DNSApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**DnsBulk**](DNSApi.md#dnsbulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup |
| [**DnsHistorical**](DNSApi.md#dnshistorical) | **GET** /v2.0/dns/historical | Historical DNS Lookup |
| [**DnsHistoricalV22**](DNSApi.md#dnshistoricalv22) | **GET** /v2.2/dns/historical | Historical DNS Lookup (v2.2) |
| [**DnsHistoricalV23**](DNSApi.md#dnshistoricalv23) | **GET** /v2.3/dns/historical | Historical DNS Lookup (v2.3) |
| [**DnsLive**](DNSApi.md#dnslive) | **GET** /v2.0/dns/live | Live DNS Lookup |
| [**DnsReverse**](DNSApi.md#dnsreverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup |
| [**DnsReverseV22**](DNSApi.md#dnsreversev22) | **GET** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2) |
| [**DnsReverseV23**](DNSApi.md#dnsreversev23) | **GET** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3) |

<a id="dnsbulk"></a>
# **DnsBulk**
> BulkDnsResponse DnsBulk (string type, DnsBulkRequest dnsBulkRequest, string? format = null)

Bulk DNS Lookup

Up to 100 domains + 100 IPs in one request.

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
    public class DnsBulkExample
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var type = "A,MX,TXT";  // string |  (default to "all")
            var dnsBulkRequest = new DnsBulkRequest(); // DnsBulkRequest | 
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Bulk DNS Lookup
                BulkDnsResponse result = apiInstance.DnsBulk(type, dnsBulkRequest, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsBulk: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsBulkWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Bulk DNS Lookup
    ApiResponse<BulkDnsResponse> response = apiInstance.DnsBulkWithHttpInfo(type, dnsBulkRequest, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsBulkWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **type** | **string** |  | [default to &quot;all&quot;] |
| **dnsBulkRequest** | [**DnsBulkRequest**](DnsBulkRequest.md) |  |  |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**BulkDnsResponse**](BulkDnsResponse.md)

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

<a id="dnshistorical"></a>
# **DnsHistorical**
> HistoricalDnsResponse DnsHistorical (string domainName, string type, int? page = null, string? format = null)

Historical DNS Lookup

All historical DNS records. 2 credits per page (100 records/page).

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
    public class DnsHistoricalExample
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var domainName = "whoisfreaks.com";  // string | 
            var type = "A,MX,TXT";  // string |  (default to "all")
            var page = 1;  // int? |  (optional)  (default to 1)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Historical DNS Lookup
                HistoricalDnsResponse result = apiInstance.DnsHistorical(domainName, type, page, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsHistorical: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsHistoricalWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Historical DNS Lookup
    ApiResponse<HistoricalDnsResponse> response = apiInstance.DnsHistoricalWithHttpInfo(domainName, type, page, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsHistoricalWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** |  |  |
| **type** | **string** |  | [default to &quot;all&quot;] |
| **page** | **int?** |  | [optional] [default to 1] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**HistoricalDnsResponse**](HistoricalDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="dnshistoricalv22"></a>
# **DnsHistoricalV22**
> HistoricalDnsResponseV22 DnsHistoricalV22 (string domainName, string type, int? page = null, string? sort = null, string? sortBy = null, string? format = null)

Historical DNS Lookup (v2.2)

Same records as /v2.0/dns/historical, with two differences. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 2 credits per page (100 records/page).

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
    public class DnsHistoricalV22Example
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var domainName = "whoisfreaks.com";  // string | Domain to look up.
            var type = "A,MX,TXT";  // string | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. (default to "all")
            var page = 1;  // int? | Page of results to return. Defaults to 1. (optional)  (default to 1)
            var sort = "asc";  // string? | Sort direction. Omit to leave the results unsorted. (optional) 
            var sortBy = "firstSeen";  // string? | Field to sort on. Only applies when sort is given. (optional)  (default to lastSeen)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Historical DNS Lookup (v2.2)
                HistoricalDnsResponseV22 result = apiInstance.DnsHistoricalV22(domainName, type, page, sort, sortBy, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsHistoricalV22: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsHistoricalV22WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Historical DNS Lookup (v2.2)
    ApiResponse<HistoricalDnsResponseV22> response = apiInstance.DnsHistoricalV22WithHttpInfo(domainName, type, page, sort, sortBy, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsHistoricalV22WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** | Domain to look up. |  |
| **type** | **string** | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &quot;all&quot;] |
| **page** | **int?** | Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string?** | Sort direction. Omit to leave the results unsorted. | [optional]  |
| **sortBy** | **string?** | Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="dnshistoricalv23"></a>
# **DnsHistoricalV23**
> HistoricalDnsResponseV22 DnsHistoricalV23 (string domainName, string type, int? page = null, string? sort = null, string? sortBy = null, string? format = null)

Historical DNS Lookup (v2.3)

Same response as /v2.2/dns/historical. The difference is in error handling. Up to v2.2 a query that failed or ran past the server time limit still returned HTTP 200 with totalRecords 0, which was indistinguishable from a domain with no history. From v2.3 that case returns HTTP 408 instead. 2 credits per page (100 records/page).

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
    public class DnsHistoricalV23Example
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var domainName = "whoisfreaks.com";  // string | Domain to look up.
            var type = "A,MX,TXT";  // string | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. (default to "all")
            var page = 1;  // int? | Page of results to return. Defaults to 1. (optional)  (default to 1)
            var sort = "asc";  // string? | Sort direction. Omit to leave the results unsorted. (optional) 
            var sortBy = "firstSeen";  // string? | Field to sort on. Only applies when sort is given. (optional)  (default to lastSeen)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Historical DNS Lookup (v2.3)
                HistoricalDnsResponseV22 result = apiInstance.DnsHistoricalV23(domainName, type, page, sort, sortBy, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsHistoricalV23: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsHistoricalV23WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Historical DNS Lookup (v2.3)
    ApiResponse<HistoricalDnsResponseV22> response = apiInstance.DnsHistoricalV23WithHttpInfo(domainName, type, page, sort, sortBy, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsHistoricalV23WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** | Domain to look up. |  |
| **type** | **string** | Comma separated DNS record types to return, for example A,MX,TXT. Defaults to all. | [default to &quot;all&quot;] |
| **page** | **int?** | Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string?** | Sort direction. Omit to leave the results unsorted. | [optional]  |
| **sortBy** | **string?** | Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **408** | The query ran past the server time limit and was cancelled |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="dnslive"></a>
# **DnsLive**
> DnsResponse DnsLive (string type, string? domainName = null, string? ipAddress = null, string? format = null)

Live DNS Lookup

Real-time DNS record lookup. 1 credit per query.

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
    public class DnsLiveExample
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var type = "A,MX,TXT";  // string | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME (default to "all")
            var domainName = "whoisfreaks.com";  // string? |  (optional) 
            var ipAddress = "8.8.8.8";  // string? | Use for PTR lookups (optional) 
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Live DNS Lookup
                DnsResponse result = apiInstance.DnsLive(type, domainName, ipAddress, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsLive: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsLiveWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Live DNS Lookup
    ApiResponse<DnsResponse> response = apiInstance.DnsLiveWithHttpInfo(type, domainName, ipAddress, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsLiveWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **type** | **string** | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME | [default to &quot;all&quot;] |
| **domainName** | **string?** |  | [optional]  |
| **ipAddress** | **string?** | Use for PTR lookups | [optional]  |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**DnsResponse**](DnsResponse.md)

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
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="dnsreverse"></a>
# **DnsReverse**
> ReverseDnsResponse DnsReverse (string value, string type, bool? exact = null, int? page = null, string? format = null, string? sort = null)

Reverse DNS Lookup

Search domains by IP or DNS value. 5 credits per page.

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
    public class DnsReverseExample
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var value = "8.8.8.8";  // string | IP, CIDR, or record value
            var type = "a";  // string | 
            var exact = false;  // bool? | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional)  (default to false)
            var page = 1;  // int? |  (optional)  (default to 1)
            var format = "json";  // string? |  (optional)  (default to json)
            var sort = "asc";  // string? | Sort direction. Omit to leave the results unsorted. (optional) 

            try
            {
                // Reverse DNS Lookup
                ReverseDnsResponse result = apiInstance.DnsReverse(value, type, exact, page, format, sort);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsReverse: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsReverseWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Reverse DNS Lookup
    ApiResponse<ReverseDnsResponse> response = apiInstance.DnsReverseWithHttpInfo(value, type, exact, page, format, sort);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsReverseWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **value** | **string** | IP, CIDR, or record value |  |
| **type** | **string** |  |  |
| **exact** | **bool?** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **int?** |  | [optional] [default to 1] |
| **format** | **string?** |  | [optional] [default to json] |
| **sort** | **string?** | Sort direction. Omit to leave the results unsorted. | [optional]  |

### Return type

[**ReverseDnsResponse**](ReverseDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="dnsreversev22"></a>
# **DnsReverseV22**
> ReverseDnsResponseV22 DnsReverseV22 (string value, string type, bool? exact = null, int? page = null, string? sort = null, string? sortBy = null, string? format = null)

Reverse DNS Lookup (v2.2)

Same search as /v2.1/dns/reverse. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 5 credits per page.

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
    public class DnsReverseV22Example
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var value = "8.8.8.8";  // string | IP, CIDR, or record value
            var type = "a";  // string | DNS record type to search by.
            var exact = false;  // bool? | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional)  (default to false)
            var page = 1;  // int? | Page of results to return. Defaults to 1. (optional)  (default to 1)
            var sort = "asc";  // string? | Sort direction. Omit to leave the results unsorted. (optional) 
            var sortBy = "firstSeen";  // string? | Field to sort on. Only applies when sort is given. (optional)  (default to lastSeen)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Reverse DNS Lookup (v2.2)
                ReverseDnsResponseV22 result = apiInstance.DnsReverseV22(value, type, exact, page, sort, sortBy, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsReverseV22: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsReverseV22WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Reverse DNS Lookup (v2.2)
    ApiResponse<ReverseDnsResponseV22> response = apiInstance.DnsReverseV22WithHttpInfo(value, type, exact, page, sort, sortBy, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsReverseV22WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **value** | **string** | IP, CIDR, or record value |  |
| **type** | **string** | DNS record type to search by. |  |
| **exact** | **bool?** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **int?** | Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string?** | Sort direction. Omit to leave the results unsorted. | [optional]  |
| **sortBy** | **string?** | Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**ReverseDnsResponseV22**](ReverseDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="dnsreversev23"></a>
# **DnsReverseV23**
> ReverseDnsResponseV23 DnsReverseV23 (string value, string type, bool? exact = null, int? page = null, string? sort = null, string? sortBy = null, string? format = null)

Reverse DNS Lookup (v2.3)

Same search as /v2.2/dns/reverse, with a bounded total. Counting every match of a broad search can take minutes, so from v2.3 the count stops at 10,000 and totalRecordsCapped reports whether it did. When totalRecordsCapped is true the real total is higher than totalRecords and totalPages is capped with it. Earlier versions still return the exact total. A query that runs past the server time limit returns HTTP 408. 5 credits per page.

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
    public class DnsReverseV23Example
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
            var apiInstance = new DNSApi(httpClient, config, httpClientHandler);
            var value = "8.8.8.8";  // string | IP, CIDR, or record value
            var type = "a";  // string | DNS record type to search by.
            var exact = false;  // bool? | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional)  (default to false)
            var page = 1;  // int? | Page of results to return. Defaults to 1. (optional)  (default to 1)
            var sort = "asc";  // string? | Sort direction. Omit to leave the results unsorted. (optional) 
            var sortBy = "firstSeen";  // string? | Field to sort on. Only applies when sort is given. (optional)  (default to lastSeen)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Reverse DNS Lookup (v2.3)
                ReverseDnsResponseV23 result = apiInstance.DnsReverseV23(value, type, exact, page, sort, sortBy, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsReverseV23: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsReverseV23WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Reverse DNS Lookup (v2.3)
    ApiResponse<ReverseDnsResponseV23> response = apiInstance.DnsReverseV23WithHttpInfo(value, type, exact, page, sort, sortBy, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsReverseV23WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **value** | **string** | IP, CIDR, or record value |  |
| **type** | **string** | DNS record type to search by. |  |
| **exact** | **bool?** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **int?** | Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string?** | Sort direction. Omit to leave the results unsorted. | [optional]  |
| **sortBy** | **string?** | Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**ReverseDnsResponseV23**](ReverseDnsResponseV23.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **408** | The query ran past the server time limit and was cancelled |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

