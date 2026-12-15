# IamV1AuthorizedConnectApp

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConnectAppSid** | **string** | The Connect App that was authorized. |[optional] 
**AccountSid** | **string** | The Connect subaccount created for this authorization, through which the app has access. |[optional] 
**FriendlyName** | Pointer to **string** | The Connect App's name. |
**CompanyName** | **string** | The name of the company that publishes the Connect App. |[optional] 
**Description** | Pointer to **string** | A description of what the Connect App does. |
**HomepageUrl** | **string** | The public homepage of the Connect App. |[optional] 
**TosUrl** | Pointer to **string** | The terms of service for the Connect App. |
**Permissions** | **[]string** | The permissions the account granted, which can differ from the ones the app asks for today if its owner changed them after the grant. |[optional] 
**PresignedImageUrl** | Pointer to **string** | A short-lived URL to download the app logo. Returned only when fetching a single authorized app, and only if the app has a logo. Do not cache it. |
**DateAuthorized** | [**time.Time**](time.Time.md) | When the account first authorized the Connect App. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


