# WhoisFreaks.Model.ReverseDnsResponseV24

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalRecords** | **int** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. | [optional] 
**TotalRecordsCapped** | **bool** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 onwards. | [optional] 
**TotalPages** | **int** |  | [optional] 
**CurrentPage** | **int** |  | [optional] 
**ReverseDnsRecords** | [**List&lt;DnsEntryV24&gt;**](DnsEntryV24.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

