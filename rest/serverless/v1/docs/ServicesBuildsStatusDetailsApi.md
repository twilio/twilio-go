# ServicesBuildsStatusDetailsApi

All URIs are relative to *https://serverless.twilio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FetchBuildStatusDetails**](ServicesBuildsStatusDetailsApi.md#FetchBuildStatusDetails) | **Get** /v1/Services/{ServiceSid}/Builds/{Sid}/StatusDetails | Retrieve the detailed status of a specific Build resource.



## FetchBuildStatusDetails

> ServerlessV1BuildStatusDetails FetchBuildStatusDetails(ctx, ServiceSidSid)

Retrieve the detailed status of a specific Build resource.

Retrieve the detailed status of a specific Build resource, including the error code and message when the build has failed.

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ServiceSid** | **string** | The SID of the Service to fetch the Build resource from.
**Sid** | **string** | The SID of the Build resource to fetch.

### Other Parameters

Other parameters are passed through a pointer to a FetchBuildStatusDetailsParams struct


Name | Type | Description
------------- | ------------- | -------------

### Return type

[**ServerlessV1BuildStatusDetails**](ServerlessV1BuildStatusDetails.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

