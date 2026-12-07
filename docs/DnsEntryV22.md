# WhoisFreaks.Model.DnsEntryV22
DNS entry as returned from v2.2 onwards. The single queryTime of earlier versions is replaced by the firstSeen and lastSeen pair.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | **string** |  | [optional] 
**IpAddress** | **string** |  | [optional] 
**FirstSeen** | **string** | Date the record was first observed (yyyy-MM-dd) | [optional] 
**LastSeen** | **string** | Date the record was last observed (yyyy-MM-dd) | [optional] 
**Status** | **bool** |  | [optional] 
**DomainRegistered** | **bool** |  | [optional] 
**DnsTypes** | **Object** |  | [optional] 
**DnsRecords** | [**List&lt;DnsRecord&gt;**](DnsRecord.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

