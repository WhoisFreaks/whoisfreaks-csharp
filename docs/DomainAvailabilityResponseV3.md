# WhoisFreaks.Model.DomainAvailabilityResponseV3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | **string** |  | [optional] 
**Availability** | **string** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] 
**LifecycleStage** | **string** | UNAVAILABLE domains only: registered, expired, redemption, pending_delete or restricted. See DomainAvailabilityItemV3. | [optional] 
**ExpiryDate** | **string** | UNAVAILABLE domains only. The expiry date from the live WHOIS record. | [optional] 
**DomainStatus** | **List&lt;string&gt;** | UNAVAILABLE domains only. The record&#39;s status codes, in lower case. | [optional] 
**Message** | **string** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] 
**DomainAvailableResponse** | [**List&lt;DomainAvailabilityItemV3&gt;**](DomainAvailabilityItemV3.md) | Returned instead of domain and availability when sug&#x3D;true. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

