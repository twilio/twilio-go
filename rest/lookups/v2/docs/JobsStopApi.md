# JobsStopApi

All URIs are relative to *https://lookups.twilio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**PatchLookupBulkJob**](JobsStopApi.md#PatchLookupBulkJob) | **Patch** /v2/Jobs/{JobSid}/stop | 



## PatchLookupBulkJob

> LookupJobResponse PatchLookupBulkJob(ctx, JobSid)



stop previously created lookup job

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**JobSid** | **string** | job sid

### Other Parameters

Other parameters are passed through a pointer to a PatchLookupBulkJobParams struct


Name | Type | Description
------------- | ------------- | -------------

### Return type

[**LookupJobResponse**](LookupJobResponse.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

