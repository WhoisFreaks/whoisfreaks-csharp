# WhoisFreaks.Model.ContactDetailsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | **string** | The hostname that was looked up, lowercased, with a leading www. removed and an internationalized name in its xn- - form. | [optional] 
**Page** | **int** | The page returned, starting at 1. | [optional] 
**TotalPages** | **int** | Number of pages for the contacts you asked for (all types, or only the type you passed), at up to 100 contacts per page. | [optional] 
**TotalEmails** | **int** | Number of emails the site has. Left out when type is phone or fax. | [optional] 
**TotalPhones** | **int** | Number of phone numbers the site has. Left out when type is email or fax. | [optional] 
**TotalFaxes** | **int** | Number of fax numbers the site has. Left out when type is email or phone. | [optional] 
**Contacts** | [**List&lt;ContactDetail&gt;**](ContactDetail.md) | The site&#39;s contacts on this page. Without type, all three types are mixed in a fixed order, so paging never repeats or skips a contact. With type, they are ranked best first. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

