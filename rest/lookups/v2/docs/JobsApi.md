# JobsApi

All URIs are relative to *https://lookups.twilio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateLookupBulkJob**](JobsApi.md#CreateLookupBulkJob) | **Post** /v2/Jobs | 
[**FetchLookupBulkJob**](JobsApi.md#FetchLookupBulkJob) | **Get** /v2/Jobs/{JobSid} | 
[**ListLookupBulkJobs**](JobsApi.md#ListLookupBulkJobs) | **Get** /v2/Jobs | 



## CreateLookupBulkJob

> LookupJobResponse CreateLookupBulkJob(ctx, optional)



create a lookup job

### Path Parameters

This endpoint does not need any path parameter.

### Other Parameters

Other parameters are passed through a pointer to a CreateLookupBulkJobParams struct


Name | Type | Description
------------- | ------------- | -------------
**LookupJobRequest** | [**LookupJobRequest**](LookupJobRequest.md) | 

### Return type

[**LookupJobResponse**](LookupJobResponse.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## FetchLookupBulkJob

> LookupJobResponse FetchLookupBulkJob(ctx, JobSid)



fetch previously created lookup job

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**JobSid** | **string** | job sid

### Other Parameters

Other parameters are passed through a pointer to a FetchLookupBulkJobParams struct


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


## ListLookupBulkJobs

> []LookupJobResponse ListLookupBulkJobs(ctx, optional)



fetch all previously created Jobs

### Path Parameters

This endpoint does not need any path parameter.

### Other Parameters

Other parameters are passed through a pointer to a ListLookupBulkJobsParams struct


Name | Type | Description
------------- | ------------- | -------------
**PageSize** | **int** | Number of jobs retrieved per page. Between 1 and 1000, defaults to 50.
**Limit** | **int** | Max number of records to return.

### Return type

[**[]LookupJobResponse**](LookupJobResponse.md)

### Authorization

[accountSid_authToken](../README.md#accountSid_authToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

