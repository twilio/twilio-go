# MessagingGeoPermissionsInheritanceApi

All URIs are relative to *https://accounts.twilio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FetchMessagingGeopermissionsInheritance**](MessagingGeoPermissionsInheritanceApi.md#FetchMessagingGeopermissionsInheritance) | **Get** /v1/Messaging/GeoPermissions/Inheritance | Fetch SMS Geo Permissions inheritance
[**UpdateMessagingGeopermissionsInheritance**](MessagingGeoPermissionsInheritanceApi.md#UpdateMessagingGeopermissionsInheritance) | **Put** /v1/Messaging/GeoPermissions/Inheritance | Update SMS Geo Permissions inheritance



## FetchMessagingGeopermissionsInheritance

> AccountsV1MessagingGeopermissionsInheritance FetchMessagingGeopermissionsInheritance(ctx, )

Fetch SMS Geo Permissions inheritance

Retrieve whether the account inherits the SMS Geo Permissions of its parent account. Any account can call it. `inheritance` is `true` if the inheritance flag is set on the sub-account or on its parent; for an account with no parent account it is `false`.

### Path Parameters

This endpoint does not need any path parameter.

### Other Parameters

Other parameters are passed through a pointer to a FetchMessagingGeopermissionsInheritanceParams struct


### Return type

[**AccountsV1MessagingGeopermissionsInheritance**](AccountsV1MessagingGeopermissionsInheritance.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateMessagingGeopermissionsInheritance

> AccountsV1MessagingGeopermissionsInheritance UpdateMessagingGeopermissionsInheritance(ctx, optional)

Update SMS Geo Permissions inheritance

Enable or disable inheritance of the parent account's SMS Geo Permissions. Only a sub-account can call it. Disabling copies the parent's current SMS Geo Permissions to the sub-account, which can then be changed independently, and also clears the inheritance flag on the parent account, so other sub-accounts that inherit only through the parent's flag stop inheriting. Enabling applies the parent's SMS Geo Permissions in place of the sub-account's own. Idempotent.

### Path Parameters

This endpoint does not need any path parameter.

### Other Parameters

Other parameters are passed through a pointer to a UpdateMessagingGeopermissionsInheritanceParams struct


Name | Type | Description
------------- | ------------- | -------------
**UpdateMessagingGeopermissionsInheritanceRequest** | [**UpdateMessagingGeopermissionsInheritanceRequest**](UpdateMessagingGeopermissionsInheritanceRequest.md) | 

### Return type

[**AccountsV1MessagingGeopermissionsInheritance**](AccountsV1MessagingGeopermissionsInheritance.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

