# WhoisFreaks.Model.SignupFraudDomain
What the email's domain shows (WHOIS, DNS and Domain Reputation). For well-established providers only name, is_trusted_provider, is_known_abusive and is_risky_tld are returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The email&#39;s domain. | [optional] 
**IsTrustedProvider** | **bool** | Well-established email provider. | [optional] 
**IsKnownAbusive** | **bool** | Known disposable or abusive email provider (a hard block). | [optional] 
**Registered** | **bool** | The domain is registered. | [optional] 
**CreatedDate** | **DateOnly** | Registration date. | [optional] 
**UpdatedDate** | **DateOnly** | Last update of the registration. | [optional] 
**ExpiryDate** | **DateOnly** | Expiry date. | [optional] 
**AgeDays** | **int** | Days since registration. | [optional] 
**Registrar** | **string** | Registrar name. | [optional] 
**PrivacyWhois** | **bool** | The registrant is hidden or redacted. | [optional] 
**MxRecords** | **List&lt;string&gt;** | The domain&#39;s mail servers. | [optional] 
**MxProvider** | **string** | Mail provider recognised from the MX records, such as google, microsoft, zoho, proofpoint. | [optional] 
**HasNullMx** | **bool** | The domain publishes a null MX and accepts no email (a hard block). | [optional] 
**DisposableMxHost** | **string** | The mail server shared with known disposable services, when one is found. | [optional] 
**HasSpf** | **bool** | The domain publishes an SPF record. | [optional] 
**HasDmarc** | **bool** | The domain publishes a DMARC record. | [optional] 
**DmarcPolicy** | **string** | The DMARC policy, when DMARC exists. | [optional] 
**IsRiskyTld** | **bool** | The TLD is frequently abused. | [optional] 
**IsSpamListed** | **bool** | The domain is listed in spam databases. | [optional] 
**Reputation** | [**SignupFraudDomainReputation**](SignupFraudDomainReputation.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

