# ServerlessV1BuildStatusDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Sid** | Pointer to **string** | The unique string that we created to identify the Build resource. |
**AccountSid** | Pointer to **string** | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Build resource. |
**ServiceSid** | Pointer to **string** | The SID of the Service that the Build resource is associated with. |
**Status** | Pointer to [**string**](BuildStatusEnumStatus.md) |  |
**ErrorCode** | Pointer to **int** | The code of the error that failed the build. Only present when `status` is `failed`, otherwise `null`. See the [Twilio error codes](https://www.twilio.com/docs/api/errors) for the meaning of each code. |
**ErrorMessage** | Pointer to **string** | A message that describes why the build failed. Only present when `status` is `failed`, otherwise `null`. It does not include stack traces or internal paths. |
**Url** | Pointer to **string** | The absolute URL of the Build Status Details resource. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


