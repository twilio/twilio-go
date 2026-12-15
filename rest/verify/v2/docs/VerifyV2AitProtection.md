# VerifyV2AitProtection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountSid** | Pointer to **string** | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Service resource. |
**ServiceSid** | Pointer to **string** | The SID of the [Service](https://www.twilio.com/docs/verify/api/service) that the resource is associated with. |
**Channel** | Pointer to **string** | The channel the configuration applies to. Only `sms` is supported. |
**Enabled** | Pointer to **bool** | Whether AIT Protection is enabled for the channel. |
**Mode** | Pointer to **string** | The AIT Protection protection mode of the service, which is `basic`, `standard` or `max`. It is a service-level setting that applies to every channel where AIT Protection is available. |
**Url** | Pointer to **string** | The absolute URL of this resource. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


