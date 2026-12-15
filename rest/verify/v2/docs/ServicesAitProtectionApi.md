# ServicesAitProtectionApi

All URIs are relative to *https://verify.twilio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FetchAitProtection**](ServicesAitProtectionApi.md#FetchAitProtection) | **Get** /v2/Services/{ServiceSid}/AitProtection/{Channel} | Fetch the AIT Protection configuration of a channel of the service.
[**UpdateAitProtection**](ServicesAitProtectionApi.md#UpdateAitProtection) | **Put** /v2/Services/{ServiceSid}/AitProtection/{Channel} | Replace the AIT Protection configuration of a channel of the service.



## FetchAitProtection

> VerifyV2AitProtection FetchAitProtection(ctx, ServiceSidChannel)

Fetch the AIT Protection configuration of a channel of the service.

Fetch the AIT Protection configuration of a channel of the service. If the channel has not been configured, the default effective state of the channel is returned.

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ServiceSid** | **string** | The SID of the [Service](https://www.twilio.com/docs/verify/api/service) that the resource is associated with.
**Channel** | **string** | The channel whose AIT Protection configuration is fetched or updated. Only `sms` is supported.

### Other Parameters

Other parameters are passed through a pointer to a FetchAitProtectionParams struct


Name | Type | Description
------------- | ------------- | -------------

### Return type

[**VerifyV2AitProtection**](VerifyV2AitProtection.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAitProtection

> VerifyV2AitProtection UpdateAitProtection(ctx, ServiceSidChanneloptional)

Replace the AIT Protection configuration of a channel of the service.

Replace the AIT Protection configuration of a channel of the service and return the resulting state. Both `Enabled` and `Mode` are required.

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ServiceSid** | **string** | The SID of the [Service](https://www.twilio.com/docs/verify/api/service) that the resource is associated with.
**Channel** | **string** | The channel whose AIT Protection configuration is fetched or updated. Only `sms` is supported.

### Other Parameters

Other parameters are passed through a pointer to a UpdateAitProtectionParams struct


Name | Type | Description
------------- | ------------- | -------------
**Enabled** | **bool** | Whether AIT Protection is enabled for the channel.
**Mode** | **string** | The AIT Protection protection mode to apply.

### Return type

[**VerifyV2AitProtection**](VerifyV2AitProtection.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

