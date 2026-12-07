# WhoisFreaks.Api.ContactDetailsApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**ContactDetails**](ContactDetailsApi.md#contactdetails) | **GET** /v1.0/contact-details | Contact Details Lookup |

<a id="contactdetails"></a>
# **ContactDetails**
> ContactDetailsResponse ContactDetails (string domainName, string? type = null, int? page = null)

Contact Details Lookup

Returns the emails, phone numbers and fax numbers a website publishes for itself, each with the page it was found on and the dates it was first and last seen in our crawl. Phone and fax numbers are in E.164 form. Contacts that belong to someone else (other companies' emails, values from long lists and directories, values shared by many websites, and people-search or public-records sites) are filtered out. Up to 100 contacts per page.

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
    public class ContactDetailsExample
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
            var apiInstance = new ContactDetailsApi(httpClient, config, httpClientHandler);
            var domainName = "cloudflare.com";  // string | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record.
            var type = "email";  // string? | Returns only that type (any case), best first, with only that type's total. Leave it out to get all three types in one list, with a total for each. (optional) 
            var page = 1;  // int? | Page number, starting at 1. Each page holds up to 100 contacts. (optional)  (default to 1)

            try
            {
                // Contact Details Lookup
                ContactDetailsResponse result = apiInstance.ContactDetails(domainName, type, page);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling ContactDetailsApi.ContactDetails: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ContactDetailsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Contact Details Lookup
    ApiResponse<ContactDetailsResponse> response = apiInstance.ContactDetailsWithHttpInfo(domainName, type, page);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling ContactDetailsApi.ContactDetailsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **domainName** | **string** | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record. |  |
| **type** | **string?** | Returns only that type (any case), best first, with only that type&#39;s total. Leave it out to get all three types in one list, with a total for each. | [optional]  |
| **page** | **int?** | Page number, starting at 1. Each page holds up to 100 contacts. | [optional] [default to 1] |

### Return type

[**ContactDetailsResponse**](ContactDetailsResponse.md)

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

