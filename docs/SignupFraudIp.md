# WhoisFreaks.Model.SignupFraudIp
What the signup IP shows (IP Reputation). Absent when no ip was sent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | **string** | The IP as sent. | [optional] 
**IsPublic** | **bool** | false for private or reserved IPs; then no IP lookup is made and private_ip is added. | [optional] 
**CountryCode** | **string** | ISO 3166-1 alpha-2 country of the IP. | [optional] 
**CountryName** | **string** | Country name. | [optional] 
**Asn** | **string** | Autonomous system number. | [optional] 
**AsOrganization** | **string** | Organization that owns the AS. | [optional] 
**AsType** | **string** | Type of network, as reported by the IP Reputation API. | [optional] 
**ThreatScore** | **int** | 0 to 100; 50 or more adds elevated_threat_ip, 75 or more high_threat_ip. | [optional] 
**IsVpn** | **bool** | VPN service. | [optional] 
**IsProxy** | **bool** | Proxy. | [optional] 
**IsResidentialProxy** | **bool** | Residential proxy network. | [optional] 
**IsTor** | **bool** | Tor exit node. | [optional] 
**IsRelay** | **bool** | Privacy relay egress, such as iCloud Private Relay. | [optional] 
**IsAnonymous** | **bool** | Any anonymizer (VPN, proxy, Tor or relay). | [optional] 
**IsKnownAttacker** | **bool** | Known source of attacks. | [optional] 
**IsBot** | **bool** | Bot activity seen from this IP. | [optional] 
**IsKnownGoodBot** | **bool** | A known good bot, such as a search engine crawler. | [optional] 
**IsSpam** | **bool** | Associated with spam. | [optional] 
**IsCloudProvider** | **bool** | Cloud or hosting provider. | [optional] 
**CloudProvider** | **string** | Name of the cloud provider, when known. | [optional] 
**IsCorporateGateway** | **bool** | Corporate secure web gateway (Zscaler, Netskope...); lowers the score. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

