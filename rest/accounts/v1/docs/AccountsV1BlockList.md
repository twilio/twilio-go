# AccountsV1BlockList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Sid** | Pointer to **string** | The unique string that we created to identify the block. |
**AccountSid** | Pointer to **string** | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that owns the block. |
**BlockType** | Pointer to **string** | Whether `value` is a phone number or a phone number 1k prefix. |
**Value** | Pointer to **string** | The blocked phone number, or phone number 1k prefix with the last 3 digits as `xxx`, in E.164 format. |
**Channel** | Pointer to **string** | The blocked channel. |
**Direction** | Pointer to **string** | The blocked direction. |
**Ttl** | Pointer to **int** | Seconds from when the block was added until it expires. Absent for a permanent block. |
**ExpiresAt** | Pointer to [**time.Time**](time.Time.md) | The date and time in UTC when the block expires, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. Absent for a permanent block. |
**Reason** | Pointer to **string** | Why the number is blocked. |
**Source** | Pointer to **string** | Whether the block was added through the API or Console. |
**CreatedAt** | Pointer to [**time.Time**](time.Time.md) | The date and time in UTC when the block was added, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
**UpdatedAt** | Pointer to [**time.Time**](time.Time.md) | The date and time in UTC when the block was last updated, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


