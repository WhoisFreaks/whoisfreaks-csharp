# WhoisFreaks.Api.DNSApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**DnsBulk**](DNSApi.md#dnsbulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup |
| [**DnsHistorical**](DNSApi.md#dnshistorical) | **GET** /v2.0/dns/historical | Historical DNS Lookup |
| [**DnsHistoricalV22**](DNSApi.md#dnshistoricalv22) | **GET** /v2.2/dns/historical | Historical DNS Lookup (v2.2) |
| [**DnsHistoricalV23**](DNSApi.md#dnshistoricalv23) | **GET** /v2.3/dns/historical | Historical DNS Lookup (v2.3) |
| [**DnsHistoricalV24**](DNSApi.md#dnshistoricalv24) | **GET** /v2.4/dns/historical | Historical DNS Lookup (v2.4) |
| [**DnsLive**](DNSApi.md#dnslive) | **GET** /v2.0/dns/live | Live DNS Lookup |
| [**DnsReverse**](DNSApi.md#dnsreverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup |
| [**DnsReverseV22**](DNSApi.md#dnsreversev22) | **GET** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2) |
| [**DnsReverseV23**](DNSApi.md#dnsreversev23) | **GET** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3) |
| [**DnsReverseV24**](DNSApi.md#dnsreversev24) | **GET** /v2.4/dns/reverse | Reverse DNS Lookup (v2.4) |

<a id="dnsbulk"></a>
# **DnsBulk**
> BulkDnsResponse DnsBulk (string type, DnsBulkRequest dnsBulkRequest, string? format = null, int? cnameDepth = null, bool? isAuthoritative = null)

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
            var type = "A,MX,TXT";  // string | 
            var dnsBulkRequest = new DnsBulkRequest(); // DnsBulkRequest | 
            var format = "json";  // string? |  (optional)  (default to json)
            var cnameDepth = 0;  // int? | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative=true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth. (optional)  (default to 0)
            var isAuthoritative = false;  // bool? | Set true to read the records from each zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database. (optional)  (default to false)

            try
            {
                // Bulk DNS Lookup
                BulkDnsResponse result = apiInstance.DnsBulk(type, dnsBulkRequest, format, cnameDepth, isAuthoritative);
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
    ApiResponse<BulkDnsResponse> response = apiInstance.DnsBulkWithHttpInfo(type, dnsBulkRequest, format, cnameDepth, isAuthoritative);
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
| **type** | **string** |  |  |
| **dnsBulkRequest** | [**DnsBulkRequest**](DnsBulkRequest.md) |  |  |
| **format** | **string?** |  | [optional] [default to json] |
| **cnameDepth** | **int?** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative&#x3D;true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth. | [optional] [default to 0] |
| **isAuthoritative** | **bool?** | Set true to read the records from each zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database. | [optional] [default to false] |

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
            var type = "A,MX,TXT";  // string | 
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
| **type** | **string** |  |  |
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
            var type = "A,MX,TXT";  // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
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
| **type** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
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
            var type = "A,MX,TXT";  // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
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
| **type** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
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

<a id="dnshistoricalv24"></a>
# **DnsHistoricalV24**
> HistoricalDnsResponseV24 DnsHistoricalV24 (string domainName, string type, int? page = null, string? sort = null, string? sortBy = null, string? format = null)

Historical DNS Lookup (v2.4)

Every record carries its own firstSeen and lastSeen. An entry still groups the records last seen on the same day, and its firstSeen is the earliest one among them. Up to v2.3 only the entry had dates, so records that shared a last seen day also shared one firstSeen. A name without history and a page after the last one both return HTTP 404. 2 credits per page (100 records/page).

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
    public class DnsHistoricalV24Example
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
            var type = "A,MX,TXT";  // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
            var page = 1;  // int? | Page of results to return. Defaults to 1. (optional)  (default to 1)
            var sort = "asc";  // string? | Sort direction. Omit to leave the results unsorted. (optional) 
            var sortBy = "firstSeen";  // string? | Field to sort on. Only applies when sort is given. (optional)  (default to lastSeen)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Historical DNS Lookup (v2.4)
                HistoricalDnsResponseV24 result = apiInstance.DnsHistoricalV24(domainName, type, page, sort, sortBy, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsHistoricalV24: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsHistoricalV24WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Historical DNS Lookup (v2.4)
    ApiResponse<HistoricalDnsResponseV24> response = apiInstance.DnsHistoricalV24WithHttpInfo(domainName, type, page, sort, sortBy, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsHistoricalV24WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** | Domain to look up. |  |
| **type** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
| **page** | **int?** | Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string?** | Sort direction. Omit to leave the results unsorted. | [optional]  |
| **sortBy** | **string?** | Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**HistoricalDnsResponseV24**](HistoricalDnsResponseV24.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **404** | No records match, or the page is after the last one |  -  |
| **408** | The query ran past the server time limit and was cancelled |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="dnslive"></a>
# **DnsLive**
> DnsResponse DnsLive (string type, string? domainName = null, string? ipAddress = null, string? format = null, int? cnameDepth = null, bool? relativeRecords = null, bool? isAuthoritative = null)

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
            var type = "A,MX,TXT";  // string | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
            var domainName = "whoisfreaks.com";  // string? |  (optional) 
            var ipAddress = "8.8.8.8";  // string? | Use for PTR lookups (optional) 
            var format = "json";  // string? |  (optional)  (default to json)
            var cnameDepth = 1;  // int? | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords=false or isAuthoritative=true to leave them out. (optional)  (default to 0)
            var relativeRecords = true;  // bool? | Keeps the records picked up for other names along the way, such as a CNAME target's own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way. (optional)  (default to true)
            var isAuthoritative = false;  // bool? | Set true to read the records from the zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database. (optional)  (default to false)

            try
            {
                // Live DNS Lookup
                DnsResponse result = apiInstance.DnsLive(type, domainName, ipAddress, format, cnameDepth, relativeRecords, isAuthoritative);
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
    ApiResponse<DnsResponse> response = apiInstance.DnsLiveWithHttpInfo(type, domainName, ipAddress, format, cnameDepth, relativeRecords, isAuthoritative);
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
| **type** | **string** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
| **domainName** | **string?** |  | [optional]  |
| **ipAddress** | **string?** | Use for PTR lookups | [optional]  |
| **format** | **string?** |  | [optional] [default to json] |
| **cnameDepth** | **int?** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords&#x3D;false or isAuthoritative&#x3D;true to leave them out. | [optional] [default to 0] |
| **relativeRecords** | **bool?** | Keeps the records picked up for other names along the way, such as a CNAME target&#39;s own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way. | [optional] [default to true] |
| **isAuthoritative** | **bool?** | Set true to read the records from the zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database. | [optional] [default to false] |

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
            var value = "8.8.8.8";  // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
| **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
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
            var value = "8.8.8.8";  // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
| **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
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
            var value = "8.8.8.8";  // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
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
| **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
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

<a id="dnsreversev24"></a>
# **DnsReverseV24**
> ReverseDnsResponseV24 DnsReverseV24 (string value, string type, bool? exact = null, int? page = null, string? sort = null, string? sortBy = null, string? format = null)

Reverse DNS Lookup (v2.4)

Same search as /v2.3/dns/reverse. Every record carries its own firstSeen and lastSeen, and the dates of an entry span all of its records. The total still stops at 10,000 and totalRecordsCapped reports whether it did. A search without matches and a page after the last one both return HTTP 404. 5 credits per page.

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
    public class DnsReverseV24Example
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
            var value = "8.8.8.8";  // string | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
            var type = "a";  // string | DNS record type to search by.
            var exact = false;  // bool? | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP. (optional)  (default to false)
            var page = 1;  // int? | Page of results to return. Defaults to 1. (optional)  (default to 1)
            var sort = "asc";  // string? | Sort direction. Omit to leave the results unsorted. (optional) 
            var sortBy = "firstSeen";  // string? | Field to sort on. Only applies when sort is given. (optional)  (default to lastSeen)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // Reverse DNS Lookup (v2.4)
                ReverseDnsResponseV24 result = apiInstance.DnsReverseV24(value, type, exact, page, sort, sortBy, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DNSApi.DnsReverseV24: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DnsReverseV24WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Reverse DNS Lookup (v2.4)
    ApiResponse<ReverseDnsResponseV24> response = apiInstance.DnsReverseV24WithHttpInfo(value, type, exact, page, sort, sortBy, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DNSApi.DnsReverseV24WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **value** | **string** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
| **type** | **string** | DNS record type to search by. |  |
| **exact** | **bool?** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional] [default to false] |
| **page** | **int?** | Page of results to return. Defaults to 1. | [optional] [default to 1] |
| **sort** | **string?** | Sort direction. Omit to leave the results unsorted. | [optional]  |
| **sortBy** | **string?** | Field to sort on. Only applies when sort is given. | [optional] [default to lastSeen] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**ReverseDnsResponseV24**](ReverseDnsResponseV24.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **404** | No records match, or the page is after the last one |  -  |
| **408** | The query ran past the server time limit and was cancelled |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

