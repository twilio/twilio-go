# ConversationsContextsApi

All URIs are relative to *https://conversations.twilio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateContextInConversation**](ConversationsContextsApi.md#CreateContextInConversation) | **Post** /v2/Conversations/{conversationId}/Contexts | Create Context
[**DeleteContext**](ConversationsContextsApi.md#DeleteContext) | **Delete** /v2/Conversations/{conversationId}/Contexts/{contextId} | Delete Context
[**FetchContext**](ConversationsContextsApi.md#FetchContext) | **Get** /v2/Conversations/{conversationId}/Contexts/{contextId} | Fetch Context
[**ListContextByConversation**](ConversationsContextsApi.md#ListContextByConversation) | **Get** /v2/Conversations/{conversationId}/Contexts | List Contexts



## CreateContextInConversation

> CreateContextInConversationResponse CreateContextInConversation(ctx, ConversationIdoptional)

Create Context

Create a Context in a Conversation. Contexts are immutable: they can be created or deleted, but not updated.  `data` accepts any JSON object, with no schema enforcement, and is limited to 32 KB serialized. A Conversation can hold at most 500 Contexts. 

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ConversationId** | **string** | 

### Other Parameters

Other parameters are passed through a pointer to a CreateContextInConversationParams struct


Name | Type | Description
------------- | ------------- | -------------
**IdempotencyKey** | **string** | Client-generated UUID key to ensure idempotent behavior. Submitting the same key returns the original response without creating a duplicate operation. Keys are scoped to account + region with a 24-hour TTL.
**CreateContextInConversationRequest** | [**CreateContextInConversationRequest**](CreateContextInConversationRequest.md) | 

### Return type

[**CreateContextInConversationResponse**](CreateContextInConversation201Response.md)

### Authorization

[basic_apikey_or_accountsid](../README.md#basic_apikey_or_accountsid)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteContext

> DeleteContext(ctx, ConversationIdContextId)

Delete Context

Delete a Context.

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ConversationId** | **string** | 
**ContextId** | **string** | 

### Other Parameters

Other parameters are passed through a pointer to a DeleteContextParams struct


Name | Type | Description
------------- | ------------- | -------------

### Return type

 (empty response body)

### Authorization

[basic_apikey_or_accountsid](../README.md#basic_apikey_or_accountsid)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## FetchContext

> CreateContextInConversationResponse FetchContext(ctx, ConversationIdContextId)

Fetch Context

Retrieve a Context.

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ConversationId** | **string** | 
**ContextId** | **string** | 

### Other Parameters

Other parameters are passed through a pointer to a FetchContextParams struct


Name | Type | Description
------------- | ------------- | -------------

### Return type

[**CreateContextInConversationResponse**](CreateContextInConversation201Response.md)

### Authorization

[basic_apikey_or_accountsid](../README.md#basic_apikey_or_accountsid)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListContextByConversation

> []ListContextByConversationResponseContexts ListContextByConversation(ctx, ConversationIdoptional)

List Contexts

Retrieve a list of Contexts in a Conversation, newest first by default. Use `order=ASC` to list the oldest Contexts first.

### Path Parameters


Name | Type | Description
------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ConversationId** | **string** | 

### Other Parameters

Other parameters are passed through a pointer to a ListContextByConversationParams struct


Name | Type | Description
------------- | ------------- | -------------
**Order** | **string** | Sort order by creation time: `DESC` (newest first) or `ASC` (oldest first). Ignored when `pageToken` is set; the page continues in the order of the request that issued it. 
**PageSize** | **int** | Maximum number of items to return
**PageToken** | **string** | Page token for pagination. Pages continue in the order of the request that issued the token.
**Limit** | **int** | Max number of records to return.

### Return type

[**[]ListContextByConversationResponseContexts**](ListContextByConversationResponseContexts.md)

### Authorization

[basic_apikey_or_accountsid](../README.md#basic_apikey_or_accountsid)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

