# WhoisFreaks.Api.DatabasesStreamingApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**StreamDomainerCctld**](DatabasesStreamingApi.md#streamdomainercctld) | **GET** /v3.3/stream/domainer/cctld | Stream newly registered ccTLD domains (CSV) |
| [**StreamDomainerCctldCleaned**](DatabasesStreamingApi.md#streamdomainercctldcleaned) | **GET** /v3.3/stream/domainer/cctld/cleaned | Stream cleaned newly registered ccTLD domains (CSV) |
| [**StreamDomainerCctldCleanedEmail**](DatabasesStreamingApi.md#streamdomainercctldcleanedemail) | **GET** /v3.3/stream/domainer/cctld/cleaned/email | Stream cleaned newly registered ccTLD domains with an email (CSV) |
| [**StreamDomainerCctldCleanedPhone**](DatabasesStreamingApi.md#streamdomainercctldcleanedphone) | **GET** /v3.3/stream/domainer/cctld/cleaned/phone | Stream cleaned newly registered ccTLD domains with a phone (CSV) |
| [**StreamDomainerCctldCleanedSample**](DatabasesStreamingApi.md#streamdomainercctldcleanedsample) | **GET** /v3.3/stream/domainer/sample/cctld/cleaned | Stream a sample of cleaned newly registered ccTLD domains (CSV) |
| [**StreamDomainerCctldSample**](DatabasesStreamingApi.md#streamdomainercctldsample) | **GET** /v3.3/stream/domainer/sample/cctld | Stream a sample of newly registered ccTLD domains (CSV) |
| [**StreamDomainerDropped**](DatabasesStreamingApi.md#streamdomainerdropped) | **GET** /v3.3/stream/domainer/dropped | Stream dropped domains (CSV) |
| [**StreamDomainerDroppedBacklinks**](DatabasesStreamingApi.md#streamdomainerdroppedbacklinks) | **GET** /v3.3/stream/domainer/dropped/backlinks | Stream dropped domains with backlinks (CSV) |
| [**StreamDomainerDroppedBacklinksSample**](DatabasesStreamingApi.md#streamdomainerdroppedbacklinkssample) | **GET** /v3.3/stream/domainer/sample/dropped/backlinks | Stream a sample of dropped domains with backlinks (CSV) |
| [**StreamDomainerDroppedSample**](DatabasesStreamingApi.md#streamdomainerdroppedsample) | **GET** /v3.3/stream/domainer/sample/dropped | Stream a sample of dropped domains (CSV) |
| [**StreamDomainerExpired**](DatabasesStreamingApi.md#streamdomainerexpired) | **GET** /v3.3/stream/domainer/expired | Stream expiring domains (CSV) |
| [**StreamDomainerExpiredCleaned**](DatabasesStreamingApi.md#streamdomainerexpiredcleaned) | **GET** /v3.3/stream/domainer/expired/cleaned | Stream cleaned expiring domains (CSV) |
| [**StreamDomainerExpiredCleanedEmail**](DatabasesStreamingApi.md#streamdomainerexpiredcleanedemail) | **GET** /v3.3/stream/domainer/expired/cleaned/email | Stream cleaned expiring domains with an email (CSV) |
| [**StreamDomainerExpiredCleanedPhone**](DatabasesStreamingApi.md#streamdomainerexpiredcleanedphone) | **GET** /v3.3/stream/domainer/expired/cleaned/phone | Stream cleaned expiring domains with a phone (CSV) |
| [**StreamDomainerExpiredCleanedSample**](DatabasesStreamingApi.md#streamdomainerexpiredcleanedsample) | **GET** /v3.3/stream/domainer/sample/expired/cleaned | Stream a sample of cleaned expiring domains (CSV) |
| [**StreamDomainerExpiredSample**](DatabasesStreamingApi.md#streamdomainerexpiredsample) | **GET** /v3.3/stream/domainer/sample/expired | Stream a sample of expiring domains (CSV) |
| [**StreamDomainerGtld**](DatabasesStreamingApi.md#streamdomainergtld) | **GET** /v3.3/stream/domainer/gtld | Stream newly registered gTLD domains (CSV) |
| [**StreamDomainerGtldCleaned**](DatabasesStreamingApi.md#streamdomainergtldcleaned) | **GET** /v3.3/stream/domainer/gtld/cleaned | Stream cleaned newly registered gTLD domains (CSV) |
| [**StreamDomainerGtldCleanedEmail**](DatabasesStreamingApi.md#streamdomainergtldcleanedemail) | **GET** /v3.3/stream/domainer/gtld/cleaned/email | Stream cleaned newly registered gTLD domains with an email (CSV) |
| [**StreamDomainerGtldCleanedPhone**](DatabasesStreamingApi.md#streamdomainergtldcleanedphone) | **GET** /v3.3/stream/domainer/gtld/cleaned/phone | Stream cleaned newly registered gTLD domains with a phone (CSV) |
| [**StreamDomainerGtldCleanedSample**](DatabasesStreamingApi.md#streamdomainergtldcleanedsample) | **GET** /v3.3/stream/domainer/sample/gtld/cleaned | Stream a sample of cleaned newly registered gTLD domains (CSV) |
| [**StreamDomainerGtldSample**](DatabasesStreamingApi.md#streamdomainergtldsample) | **GET** /v3.3/stream/domainer/sample/gtld | Stream a sample of newly registered gTLD domains (CSV) |
| [**StreamThreatFeedMalware**](DatabasesStreamingApi.md#streamthreatfeedmalware) | **GET** /v3.4/stream/threat-feed/malware | Stream the daily malware threat feed (CSV) |
| [**StreamThreatFeedMalwareSample**](DatabasesStreamingApi.md#streamthreatfeedmalwaresample) | **GET** /v3.4/stream/threat-feed/malware/sample | Stream a sample of the malware threat feed (CSV) |
| [**StreamThreatFeedPhishing**](DatabasesStreamingApi.md#streamthreatfeedphishing) | **GET** /v3.4/stream/threat-feed/phishing | Stream the daily phishing threat feed (CSV) |
| [**StreamThreatFeedPhishingSample**](DatabasesStreamingApi.md#streamthreatfeedphishingsample) | **GET** /v3.4/stream/threat-feed/phishing/sample | Stream a sample of the phishing threat feed (CSV) |
| [**StreamThreatFeedSpam**](DatabasesStreamingApi.md#streamthreatfeedspam) | **GET** /v3.4/stream/threat-feed/spam | Stream the daily spam threat feed (CSV) |
| [**StreamThreatFeedSpamSample**](DatabasesStreamingApi.md#streamthreatfeedspamsample) | **GET** /v3.4/stream/threat-feed/spam/sample | Stream a sample of the spam threat feed (CSV) |

<a id="streamdomainercctld"></a>
# **StreamDomainerCctld**
> string StreamDomainerCctld (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream newly registered ccTLD domains (CSV)

Streams the daily file of newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerCctldExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream newly registered ccTLD domains (CSV)
                string result = apiInstance.StreamDomainerCctld(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctld: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerCctldWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream newly registered ccTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerCctldWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainercctldcleaned"></a>
# **StreamDomainerCctldCleaned**
> string StreamDomainerCctldCleaned (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned newly registered ccTLD domains (CSV)

Streams the daily file of cleaned newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerCctldCleanedExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned newly registered ccTLD domains (CSV)
                string result = apiInstance.StreamDomainerCctldCleaned(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleaned: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerCctldCleanedWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned newly registered ccTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerCctldCleanedWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleanedWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainercctldcleanedemail"></a>
# **StreamDomainerCctldCleanedEmail**
> string StreamDomainerCctldCleanedEmail (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned newly registered ccTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerCctldCleanedEmailExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned newly registered ccTLD domains with an email (CSV)
                string result = apiInstance.StreamDomainerCctldCleanedEmail(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleanedEmail: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerCctldCleanedEmailWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned newly registered ccTLD domains with an email (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerCctldCleanedEmailWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleanedEmailWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainercctldcleanedphone"></a>
# **StreamDomainerCctldCleanedPhone**
> string StreamDomainerCctldCleanedPhone (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned newly registered ccTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerCctldCleanedPhoneExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned newly registered ccTLD domains with a phone (CSV)
                string result = apiInstance.StreamDomainerCctldCleanedPhone(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleanedPhone: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerCctldCleanedPhoneWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned newly registered ccTLD domains with a phone (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerCctldCleanedPhoneWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleanedPhoneWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainercctldcleanedsample"></a>
# **StreamDomainerCctldCleanedSample**
> string StreamDomainerCctldCleanedSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of cleaned newly registered ccTLD domains (CSV)

Streams a fixed sample of cleaned newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerCctldCleanedSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of cleaned newly registered ccTLD domains (CSV)
                string result = apiInstance.StreamDomainerCctldCleanedSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleanedSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerCctldCleanedSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of cleaned newly registered ccTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerCctldCleanedSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldCleanedSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainercctldsample"></a>
# **StreamDomainerCctldSample**
> string StreamDomainerCctldSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of newly registered ccTLD domains (CSV)

Streams a fixed sample of newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerCctldSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of newly registered ccTLD domains (CSV)
                string result = apiInstance.StreamDomainerCctldSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerCctldSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of newly registered ccTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerCctldSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerCctldSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerdropped"></a>
# **StreamDomainerDropped**
> string StreamDomainerDropped (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream dropped domains (CSV)

Streams the daily file of dropped domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerDroppedExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream dropped domains (CSV)
                string result = apiInstance.StreamDomainerDropped(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDropped: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerDroppedWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream dropped domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerDroppedWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDroppedWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerdroppedbacklinks"></a>
# **StreamDomainerDroppedBacklinks**
> string StreamDomainerDroppedBacklinks (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream dropped domains with backlinks (CSV)

Streams the daily file of dropped domains with backlinks for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerDroppedBacklinksExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream dropped domains with backlinks (CSV)
                string result = apiInstance.StreamDomainerDroppedBacklinks(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDroppedBacklinks: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerDroppedBacklinksWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream dropped domains with backlinks (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerDroppedBacklinksWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDroppedBacklinksWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerdroppedbacklinkssample"></a>
# **StreamDomainerDroppedBacklinksSample**
> string StreamDomainerDroppedBacklinksSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of dropped domains with backlinks (CSV)

Streams a fixed sample of dropped domains with backlinks. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerDroppedBacklinksSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of dropped domains with backlinks (CSV)
                string result = apiInstance.StreamDomainerDroppedBacklinksSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDroppedBacklinksSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerDroppedBacklinksSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of dropped domains with backlinks (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerDroppedBacklinksSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDroppedBacklinksSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerdroppedsample"></a>
# **StreamDomainerDroppedSample**
> string StreamDomainerDroppedSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of dropped domains (CSV)

Streams a fixed sample of dropped domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerDroppedSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of dropped domains (CSV)
                string result = apiInstance.StreamDomainerDroppedSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDroppedSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerDroppedSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of dropped domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerDroppedSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerDroppedSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerexpired"></a>
# **StreamDomainerExpired**
> string StreamDomainerExpired (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream expiring domains (CSV)

Streams the daily file of expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerExpiredExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream expiring domains (CSV)
                string result = apiInstance.StreamDomainerExpired(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpired: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerExpiredWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream expiring domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerExpiredWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerexpiredcleaned"></a>
# **StreamDomainerExpiredCleaned**
> string StreamDomainerExpiredCleaned (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned expiring domains (CSV)

Streams the daily file of cleaned expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerExpiredCleanedExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned expiring domains (CSV)
                string result = apiInstance.StreamDomainerExpiredCleaned(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleaned: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerExpiredCleanedWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned expiring domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerExpiredCleanedWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleanedWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerexpiredcleanedemail"></a>
# **StreamDomainerExpiredCleanedEmail**
> string StreamDomainerExpiredCleanedEmail (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned expiring domains with an email (CSV)

Streams the daily file of cleaned expiring domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerExpiredCleanedEmailExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned expiring domains with an email (CSV)
                string result = apiInstance.StreamDomainerExpiredCleanedEmail(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleanedEmail: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerExpiredCleanedEmailWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned expiring domains with an email (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerExpiredCleanedEmailWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleanedEmailWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerexpiredcleanedphone"></a>
# **StreamDomainerExpiredCleanedPhone**
> string StreamDomainerExpiredCleanedPhone (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned expiring domains with a phone (CSV)

Streams the daily file of cleaned expiring domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerExpiredCleanedPhoneExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned expiring domains with a phone (CSV)
                string result = apiInstance.StreamDomainerExpiredCleanedPhone(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleanedPhone: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerExpiredCleanedPhoneWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned expiring domains with a phone (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerExpiredCleanedPhoneWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleanedPhoneWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerexpiredcleanedsample"></a>
# **StreamDomainerExpiredCleanedSample**
> string StreamDomainerExpiredCleanedSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of cleaned expiring domains (CSV)

Streams a fixed sample of cleaned expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerExpiredCleanedSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of cleaned expiring domains (CSV)
                string result = apiInstance.StreamDomainerExpiredCleanedSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleanedSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerExpiredCleanedSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of cleaned expiring domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerExpiredCleanedSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredCleanedSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainerexpiredsample"></a>
# **StreamDomainerExpiredSample**
> string StreamDomainerExpiredSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of expiring domains (CSV)

Streams a fixed sample of expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerExpiredSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of expiring domains (CSV)
                string result = apiInstance.StreamDomainerExpiredSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerExpiredSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of expiring domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerExpiredSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerExpiredSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainergtld"></a>
# **StreamDomainerGtld**
> string StreamDomainerGtld (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream newly registered gTLD domains (CSV)

Streams the daily file of newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerGtldExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream newly registered gTLD domains (CSV)
                string result = apiInstance.StreamDomainerGtld(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtld: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerGtldWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream newly registered gTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerGtldWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainergtldcleaned"></a>
# **StreamDomainerGtldCleaned**
> string StreamDomainerGtldCleaned (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned newly registered gTLD domains (CSV)

Streams the daily file of cleaned newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerGtldCleanedExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned newly registered gTLD domains (CSV)
                string result = apiInstance.StreamDomainerGtldCleaned(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleaned: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerGtldCleanedWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned newly registered gTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerGtldCleanedWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleanedWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainergtldcleanedemail"></a>
# **StreamDomainerGtldCleanedEmail**
> string StreamDomainerGtldCleanedEmail (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned newly registered gTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered gTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerGtldCleanedEmailExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned newly registered gTLD domains with an email (CSV)
                string result = apiInstance.StreamDomainerGtldCleanedEmail(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleanedEmail: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerGtldCleanedEmailWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned newly registered gTLD domains with an email (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerGtldCleanedEmailWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleanedEmailWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainergtldcleanedphone"></a>
# **StreamDomainerGtldCleanedPhone**
> string StreamDomainerGtldCleanedPhone (DateOnly date, bool? whois = null, long? offset = null, long? limit = null)

Stream cleaned newly registered gTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered gTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerGtldCleanedPhoneExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream cleaned newly registered gTLD domains with a phone (CSV)
                string result = apiInstance.StreamDomainerGtldCleanedPhone(date, whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleanedPhone: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerGtldCleanedPhoneWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream cleaned newly registered gTLD domains with a phone (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerGtldCleanedPhoneWithHttpInfo(date, whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleanedPhoneWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainergtldcleanedsample"></a>
# **StreamDomainerGtldCleanedSample**
> string StreamDomainerGtldCleanedSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of cleaned newly registered gTLD domains (CSV)

Streams a fixed sample of cleaned newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerGtldCleanedSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of cleaned newly registered gTLD domains (CSV)
                string result = apiInstance.StreamDomainerGtldCleanedSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleanedSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerGtldCleanedSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of cleaned newly registered gTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerGtldCleanedSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldCleanedSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamdomainergtldsample"></a>
# **StreamDomainerGtldSample**
> string StreamDomainerGtldSample (bool? whois = null, long? offset = null, long? limit = null)

Stream a sample of newly registered gTLD domains (CSV)

Streams a fixed sample of newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamDomainerGtldSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var whois = true;  // bool? | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. (optional)  (default to false)
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of newly registered gTLD domains (CSV)
                string result = apiInstance.StreamDomainerGtldSample(whois, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamDomainerGtldSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of newly registered gTLD domains (CSV)
    ApiResponse<string> response = apiInstance.StreamDomainerGtldSampleWithHttpInfo(whois, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamDomainerGtldSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **whois** | **bool?** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional] [default to false] |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamthreatfeedmalware"></a>
# **StreamThreatFeedMalware**
> string StreamThreatFeedMalware (DateOnly date, long? offset = null, long? limit = null)

Stream the daily malware threat feed (CSV)

Streams the daily malware threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamThreatFeedMalwareExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream the daily malware threat feed (CSV)
                string result = apiInstance.StreamThreatFeedMalware(date, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedMalware: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamThreatFeedMalwareWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream the daily malware threat feed (CSV)
    ApiResponse<string> response = apiInstance.StreamThreatFeedMalwareWithHttpInfo(date, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedMalwareWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamthreatfeedmalwaresample"></a>
# **StreamThreatFeedMalwareSample**
> string StreamThreatFeedMalwareSample (long? offset = null, long? limit = null)

Stream a sample of the malware threat feed (CSV)

Streams a fixed sample of the malware threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamThreatFeedMalwareSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of the malware threat feed (CSV)
                string result = apiInstance.StreamThreatFeedMalwareSample(offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedMalwareSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamThreatFeedMalwareSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of the malware threat feed (CSV)
    ApiResponse<string> response = apiInstance.StreamThreatFeedMalwareSampleWithHttpInfo(offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedMalwareSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamthreatfeedphishing"></a>
# **StreamThreatFeedPhishing**
> string StreamThreatFeedPhishing (DateOnly date, long? offset = null, long? limit = null)

Stream the daily phishing threat feed (CSV)

Streams the daily phishing threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamThreatFeedPhishingExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream the daily phishing threat feed (CSV)
                string result = apiInstance.StreamThreatFeedPhishing(date, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedPhishing: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamThreatFeedPhishingWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream the daily phishing threat feed (CSV)
    ApiResponse<string> response = apiInstance.StreamThreatFeedPhishingWithHttpInfo(date, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedPhishingWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamthreatfeedphishingsample"></a>
# **StreamThreatFeedPhishingSample**
> string StreamThreatFeedPhishingSample (long? offset = null, long? limit = null)

Stream a sample of the phishing threat feed (CSV)

Streams a fixed sample of the phishing threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamThreatFeedPhishingSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of the phishing threat feed (CSV)
                string result = apiInstance.StreamThreatFeedPhishingSample(offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedPhishingSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamThreatFeedPhishingSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of the phishing threat feed (CSV)
    ApiResponse<string> response = apiInstance.StreamThreatFeedPhishingSampleWithHttpInfo(offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedPhishingSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamthreatfeedspam"></a>
# **StreamThreatFeedSpam**
> string StreamThreatFeedSpam (DateOnly date, long? offset = null, long? limit = null)

Stream the daily spam threat feed (CSV)

Streams the daily spam threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamThreatFeedSpamExample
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
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var date = DateOnly.Parse("2026-10-01");  // DateOnly | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream the daily spam threat feed (CSV)
                string result = apiInstance.StreamThreatFeedSpam(date, offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedSpam: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamThreatFeedSpamWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream the daily spam threat feed (CSV)
    ApiResponse<string> response = apiInstance.StreamThreatFeedSpamWithHttpInfo(date, offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedSpamWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **date** | **DateOnly** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="streamthreatfeedspamsample"></a>
# **StreamThreatFeedSpamSample**
> string StreamThreatFeedSpamSample (long? offset = null, long? limit = null)

Stream a sample of the spam threat feed (CSV)

Streams a fixed sample of the spam threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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
    public class StreamThreatFeedSpamSampleExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://api.whoisfreaks.com";
            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            HttpClient httpClient = new HttpClient(httpClientHandler);
            var apiInstance = new DatabasesStreamingApi(httpClient, config, httpClientHandler);
            var offset = 0;  // long? | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. (optional) 
            var limit = 100;  // long? | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own. (optional) 

            try
            {
                // Stream a sample of the spam threat feed (CSV)
                string result = apiInstance.StreamThreatFeedSpamSample(offset, limit);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedSpamSample: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StreamThreatFeedSpamSampleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stream a sample of the spam threat feed (CSV)
    ApiResponse<string> response = apiInstance.StreamThreatFeedSpamSampleWithHttpInfo(offset, limit);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling DatabasesStreamingApi.StreamThreatFeedSpamSampleWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **offset** | **long?** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional]  |
| **limit** | **long?** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional]  |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plain CSV text, streamed as the file is read |  -  |
| **4XX** | Error response (4XX) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

