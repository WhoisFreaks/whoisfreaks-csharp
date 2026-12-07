# WhoisFreaks.Api.SignupFraudDetectionApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**SignupFraudCheck**](SignupFraudDetectionApi.md#signupfraudcheck) | **POST** /v1.0/signup/fraud | Signup Fraud Check |

<a id="signupfraudcheck"></a>
# **SignupFraudCheck**
> SignupFraudResponse SignupFraudCheck (SignupFraudRequest signupFraudRequest)

Signup Fraud Check

Send the email address from your signup form, and optionally the signup IP and the country the user gave, and get back one decision (allow, review or block), a risk score from 0 to 100 and the reasons behind it. The mailbox, the email's domain (WHOIS, DNS and Domain Reputation) and the IP (IP Reputation) are checked in parallel; the answer comes within 5 seconds, or 15 seconds with deep_search. If one check is slow or fails, the API still answers 200 with a verdict from the checks that completed. Emails and IPs are not stored or logged.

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
    public class SignupFraudCheckExample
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
            var apiInstance = new SignupFraudDetectionApi(httpClient, config, httpClientHandler);
            var signupFraudRequest = new SignupFraudRequest(); // SignupFraudRequest | 

            try
            {
                // Signup Fraud Check
                SignupFraudResponse result = apiInstance.SignupFraudCheck(signupFraudRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling SignupFraudDetectionApi.SignupFraudCheck: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the SignupFraudCheckWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Signup Fraud Check
    ApiResponse<SignupFraudResponse> response = apiInstance.SignupFraudCheckWithHttpInfo(signupFraudRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling SignupFraudDetectionApi.SignupFraudCheckWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **signupFraudRequest** | [**SignupFraudRequest**](SignupFraudRequest.md) |  |  |

### Return type

[**SignupFraudResponse**](SignupFraudResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Bad request |  -  |
| **401** | Invalid API key |  -  |
| **408** | The checks did not finish in time |  -  |
| **415** | The request body was not sent as application/json |  -  |
| **429** | Too many requests |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

