# MessagingSmsPumpingProtectionApi

All URIs are relative to *https://accounts.twilio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FetchMessagingSmsPumpingProtection**](MessagingSmsPumpingProtectionApi.md#FetchMessagingSmsPumpingProtection) | **Get** /v1/Messaging/SmsPumpingProtection | 
[**UpdateMessagingSmsPumpingProtection**](MessagingSmsPumpingProtectionApi.md#UpdateMessagingSmsPumpingProtection) | **Post** /v1/Messaging/SmsPumpingProtection | 



## FetchMessagingSmsPumpingProtection

> AccountsV1MessagingSmsPumpingProtection FetchMessagingSmsPumpingProtection(ctx, )





### Path Parameters

This endpoint does not need any path parameter.

### Other Parameters

Other parameters are passed through a pointer to a FetchMessagingSmsPumpingProtectionParams struct


### Return type

[**AccountsV1MessagingSmsPumpingProtection**](AccountsV1MessagingSmsPumpingProtection.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateMessagingSmsPumpingProtection

> AccountsV1MessagingSmsPumpingProtection UpdateMessagingSmsPumpingProtection(ctx, optional)





### Path Parameters

This endpoint does not need any path parameter.

### Other Parameters

Other parameters are passed through a pointer to a UpdateMessagingSmsPumpingProtectionParams struct


Name | Type | Description
------------- | ------------- | -------------
**ProtectionMode** | **string** | Protection mode for SMS pumping protection. Options: sms-pumping-protection, disabled.
**DefaultProtectionLevel** | **string** | Required when protection_mode is \\\"sms-pumping-protection\\\". Default SMS pumping protection level. Options: low, medium, high. Must be omitted when protection_mode is \\\"disabled\\\".
**MessageIntent** | **string** | Required when protection_mode is \\\"sms-pumping-protection\\\". Message intent/purpose for SMS pumping protection. Example: otp, marketing, etc. Options: otp, notifications, fraud, security, customercare, delivery, education, events, polling, announcement, marketing, ai_classification. Must be omitted when protection_mode is \\\"disabled\\\".
**CountrySpecificProtectionLevel** | [**interface{}**](interface{}.md) | Required when protection_mode is \\\"sms-pumping-protection\\\". JSON object mapping protection levels to country arrays. Must contain all four keys (low, medium, high, disabled) with their respective country arrays. Must be omitted when protection_mode is \\\"disabled\\\".

### Return type

[**AccountsV1MessagingSmsPumpingProtection**](AccountsV1MessagingSmsPumpingProtection.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

