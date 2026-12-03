# AccountsV1MessagingSmsPumpingProtection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProtectionMode** | Pointer to **string** | Protection mode for SMS pumping protection (sms-pumping-protection or disabled). |
**DefaultProtectionLevel** | Pointer to **string** | Required when protection_mode is \"sms-pumping-protection\". Default SMS pumping protection level. Options: low, medium, high. Must be omitted when protection_mode is \"disabled\". |
**MessageIntent** | Pointer to **string** | Required when protection_mode is \"sms-pumping-protection\". Message intent/purpose for SMS pumping protection. Example: otp, marketing, etc. Options: otp, notifications, fraud, security, customercare, delivery, education, events, polling, announcement, marketing, ai_classification. Must be omitted when protection_mode is \"disabled\". |
**CountrySpecificProtectionLevel** | Pointer to [**AccountsV1MessagingSmsPumpingProtectionCountrySpecificProtectionLevel**](AccountsV1MessagingSmsPumpingProtectionCountrySpecificProtectionLevel.md) |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


