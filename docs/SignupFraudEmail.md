# WhoisFreaks.Model.SignupFraudEmail
What the address itself shows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | **string** | The address as sent. | [optional] 
**Normalized** | **string** | The address with +tags removed (and dots removed for Gmail). | [optional] 
**IsFreeProvider** | **bool** | The domain is a free mail provider such as Gmail or Outlook. | [optional] 
**IsDisposable** | **bool** | The domain is a disposable or temporary email service. | [optional] 
**IsRole** | **bool** | Role or shared address (admin@, info@, support@...). | [optional] 
**IsSubaddressed** | **bool** | The address uses a +tag. | [optional] 
**IsRelay** | **bool** | Privacy relay or alias, such as Apple Hide My Email. | [optional] 
**UsernameRandomScore** | **decimal** | 0 to 1, how machine-generated the username looks. Higher is more random. | [optional] 
**DidYouMean** | **string** | The likely intended address when the domain looks like a typo of a popular mail domain. Present only then. | [optional] 
**Deliverability** | **string** | Result of the mailbox check. Present only when the mailbox was checked. | [optional] 
**IsCatchAll** | **bool** | The domain accepts mail for any address. Mailbox check only. | [optional] 
**IsMailboxFull** | **bool** | The mailbox is full, often a sign it is abandoned. Mailbox check only. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

