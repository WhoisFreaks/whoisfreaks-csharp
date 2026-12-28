# WhoisFreaks.Model.DnsRecordV24
A DNS record of any type (A/AAAA/MX/NS/CNAME/TXT/SPF/SOA) with the dates it was seen.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **int** | Numeric DNS record type: 1 A, 2 NS, 5 CNAME, 6 SOA, 12 PTR, 15 MX, 16 TXT, 28 AAAA, 99 SPF. | [optional] 
**DnsType** | **string** | Record type name, e.g. A, MX, TXT | [optional] 
**Name** | **string** |  | [optional] 
**Ttl** | **int** |  | [optional] 
**RawText** | **string** | The record in zone-file format | [optional] 
**RRsetType** | **int** |  | [optional] 
**FirstSeen** | **string** | Date this record was first observed (yyyy-MM-dd). null for a few old records whose first day is not known | [optional] 
**LastSeen** | **string** | Date this record was last observed (yyyy-MM-dd) | [optional] 
**SingleName** | **string** | Target host for NS, CNAME and PTR records | [optional] 
**Address** | **string** |  | [optional] 
**Priority** | **int** |  | [optional] 
**Exchange** | **string** |  | [optional] 
**Target** | **string** |  | [optional] 
**Strings** | **List&lt;string&gt;** |  | [optional] 
**Host** | **string** |  | [optional] 
**Admin** | **string** |  | [optional] 
**Serial** | **long** | SOA serial; values above 2^31 are common, so it is 64-bit | [optional] 
**Refresh** | **int** |  | [optional] 
**Retry** | **int** |  | [optional] 
**Expire** | **int** |  | [optional] 
**Minimum** | **int** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

