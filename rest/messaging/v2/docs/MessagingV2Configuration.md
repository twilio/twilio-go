# MessagingV2Configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**WabaId** | Pointer to **string** | The ID of the WhatsApp Business Account (WABA) to use for this sender. |
**VerificationMethod** | Pointer to **string** | The verification method. |[default to "sms"]
**VerificationCode** | Pointer to **string** | The verification code. |
**VoiceApplicationSid** | Pointer to **string** | The SID of the Twilio Voice application. |
**AccountType** | Pointer to **string** | The account type for ISV Account Type Migration. Set to 'ISV' or 'ISVSubAccount' to configure, empty string to clear, or omit to preserve the existing value. |
**UserAccessToken** | Pointer to **string** | A user access token for the sender. Write-only; it is never returned in responses. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


