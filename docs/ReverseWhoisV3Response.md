# WhoisFreaks.Model.ReverseWhoisV3Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **bool** |  | [optional] 
**TotalRecords** | **long** | Approximate number of distinct matching domains | [optional] 
**CurrentPage** | **long** |  | [optional] 
**TotalPages** | **long** |  | [optional] 
**HasNextPage** | **bool** | True when nextPageToken is set. The page after the last full page can come back empty. | [optional] 
**NextPageToken** | **string** | Pass as pageToken to get the next page | [optional] 
**Data** | [**List&lt;WhoisRecordV3&gt;**](WhoisRecordV3.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

