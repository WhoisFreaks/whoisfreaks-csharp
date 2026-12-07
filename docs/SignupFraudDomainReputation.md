# WhoisFreaks.Model.SignupFraudDomainReputation
Summary of the Domain Reputation API for this domain. Absent when the lookup was skipped or did not answer in time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Verdict** | **string** | Domain Reputation verdict. | [optional] 
**Severity** | **string** | Severity of the main threat. | [optional] 
**Confidence** | **decimal** | Confidence of the verdict, 0 to 1. | [optional] 
**TrustScore** | **int** | 0 to 100; higher is more trustworthy. | [optional] 
**TrustBand** | **string** | Band of trust_score. | [optional] 
**IsDga** | **bool** | The name looks algorithmically generated. | [optional] 
**DgaScore** | **decimal** | 0 to 1 DGA likelihood. | [optional] 
**ThreatTypes** | **List&lt;string&gt;** | Threat categories matched, such as phishing or spam. | [optional] 
**PivotMatches** | [**List&lt;SignupFraudDomainReputationPivotMatchesInner&gt;**](SignupFraudDomainReputationPivotMatchesInner.md) | Infrastructure shared with known malicious domains. | [optional] 
**RecommendedAction** | **string** | Domain Reputation&#39;s own recommendation. | [optional] 
**DeliverabilityScore** | **int** | Email setup score, 0 to 100. | [optional] 
**DeliverabilityGrade** | **string** | Grade of deliverability_score. | [optional] 
**DkimFound** | **bool** | A DKIM selector was found. | [optional] 
**WhyFlagged** | **List&lt;string&gt;** | Human-readable reasons from Domain Reputation. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

