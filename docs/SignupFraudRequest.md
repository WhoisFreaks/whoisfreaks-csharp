# WhoisFreaks.Model.SignupFraudRequest
Request body for POST /v1.0/signup/fraud.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Email** | **string** | The email address typed into your signup form. An invalid address returns 400 and nothing is checked. | 
**Ip** | **string** | The IP address the signup request came from, IPv4 or IPv6. Leave it out to skip the IP checks. Private and reserved IPs are not looked up (private_ip). | [optional] 
**Country** | **string** | The country the user gave at signup, as a two-letter ISO 3166-1 code (case-insensitive; XK is accepted and UK is read as GB). When ip is also sent and the IP is in a different country, country_mismatch is added. Any other value returns 400. | [optional] 
**DeepSearch** | **bool** | true also validates the mailbox itself for every domain (exists, catch-all, full). Takes up to 15 seconds instead of 5. Well-established providers such as Gmail and Outlook always get the mailbox check. | [optional] [default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

