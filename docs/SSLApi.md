# WhoisFreaks.Api.SSLApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**SslLookup**](SSLApi.md#ssllookup) | **GET** /v1.0/ssl/live | SSL Certificate Lookup |
| [**SslLookupV2**](SSLApi.md#ssllookupv2) | **GET** /v2.0/ssl/live | SSL certificate lookup (v2.0) |

<a id="ssllookup"></a>
# **SslLookup**
> SslResponse SslLookup (string domainName, bool? chain = null, bool? sslRaw = null, string? format = null)

SSL Certificate Lookup

Real-time SSL cert with optional chain.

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
    public class SslLookupExample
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
            var apiInstance = new SSLApi(httpClient, config, httpClientHandler);
            var domainName = "whoisfreaks.com";  // string | 
            var chain = false;  // bool? |  (optional)  (default to false)
            var sslRaw = false;  // bool? |  (optional)  (default to false)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // SSL Certificate Lookup
                SslResponse result = apiInstance.SslLookup(domainName, chain, sslRaw, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling SSLApi.SslLookup: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the SslLookupWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // SSL Certificate Lookup
    ApiResponse<SslResponse> response = apiInstance.SslLookupWithHttpInfo(domainName, chain, sslRaw, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling SSLApi.SslLookupWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** |  |  |
| **chain** | **bool?** |  | [optional] [default to false] |
| **sslRaw** | **bool?** |  | [optional] [default to false] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**SslResponse**](SslResponse.md)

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

<a id="ssllookupv2"></a>
# **SslLookupV2**
> SslResponseV2 SslLookupV2 (string domainName, bool? chain = null, bool? sslRaw = null, string? format = null)

SSL certificate lookup (v2.0)

Real-time SSL certificates for a domain, fetched both with SNI and without SNI from the domain's IP address. 1 credit per certificate returned, or 0.5 per certificate with chain=true.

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
    public class SslLookupV2Example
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
            var apiInstance = new SSLApi(httpClient, config, httpClientHandler);
            var domainName = "whoisfreaks.com";  // string | Domain to fetch the certificates for
            var chain = false;  // bool? | Set true to include the full certificate chain, up to the root. (optional)  (default to false)
            var sslRaw = false;  // bool? | Set true to include the raw PEM text of the certificates. (optional)  (default to false)
            var format = "json";  // string? |  (optional)  (default to json)

            try
            {
                // SSL certificate lookup (v2.0)
                SslResponseV2 result = apiInstance.SslLookupV2(domainName, chain, sslRaw, format);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling SSLApi.SslLookupV2: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the SslLookupV2WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // SSL certificate lookup (v2.0)
    ApiResponse<SslResponseV2> response = apiInstance.SslLookupV2WithHttpInfo(domainName, chain, sslRaw, format);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling SSLApi.SslLookupV2WithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** | Domain to fetch the certificates for |  |
| **chain** | **bool?** | Set true to include the full certificate chain, up to the root. | [optional] [default to false] |
| **sslRaw** | **bool?** | Set true to include the raw PEM text of the certificates. | [optional] [default to false] |
| **format** | **string?** |  | [optional] [default to json] |

### Return type

[**SslResponseV2**](SslResponseV2.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | SNI and non-SNI SSL certificates |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

