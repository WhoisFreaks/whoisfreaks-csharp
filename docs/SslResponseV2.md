# WhoisFreaks.Model.SslResponseV2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DomainName** | **string** |  | [optional] 
**QueryTime** | **string** | yyyy-MM-dd HH:mm:ss | [optional] 
**IpAddress** | **string** | IP address the non-SNI certificates were fetched from | [optional] 
**SniSslCertificates** | [**List&lt;SslCertificate&gt;**](SslCertificate.md) |  | [optional] 
**NonSniSslCertificates** | [**List&lt;SslCertificate&gt;**](SslCertificate.md) |  | [optional] 
**SniSslRaw** | **string** | Raw PEM of the SNI certificates, with sslRaw&#x3D;true | [optional] 
**NonSniSslRaw** | **string** | Raw PEM of the non-SNI certificates, with sslRaw&#x3D;true | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

