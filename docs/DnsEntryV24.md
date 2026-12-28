# WhoisFreaks.Model.DnsEntryV24
DNS entry as returned from v2.4. Each record in dnsRecords has its own dates, and the entry's dates span them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | **string** |  | [optional] 
**IpAddress** | **string** |  | [optional] 
**FirstSeen** | **string** | Earliest firstSeen among dnsRecords (yyyy-MM-dd). null when none of them has one | [optional] 
**LastSeen** | **string** | Latest lastSeen among dnsRecords (yyyy-MM-dd) | [optional] 
**Status** | **bool** |  | [optional] 
**DomainRegistered** | **bool** |  | [optional] 
**DnsTypes** | **Object** |  | [optional] 
**DnsRecords** | [**List&lt;DnsRecordV24&gt;**](DnsRecordV24.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

