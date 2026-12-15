# AccountsV1BlockListNetwork

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Sid** | Pointer to **string** | The unique string that we created to identify the block. |
**AccountSid** | Pointer to **string** | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that owns the block. |
**BlockType** | Pointer to **string** | Always `network` for a network block. |
**Value** | Pointer to **string** | The blocked network as `<mcc>-<mnc>`, for example `262-02`. |
**Mcc** | Pointer to **string** | The Mobile Country Code of the blocked network: 3 digits. |
**Mnc** | Pointer to **string** | The Mobile Network Code of the blocked network: 2 or 3 digits, with any leading zero kept. |
**Country** | Pointer to **string** | The network's country as an [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) code, from the catalog. Empty when the MCC-MNC is not in the catalog. |
**NetworkName** | Pointer to **string** | The network's name, from the catalog. Empty when the MCC-MNC is not in the catalog. |
**Channel** | Pointer to **string** | The blocked channel. |
**Direction** | Pointer to **string** | The blocked direction. |
**Ttl** | Pointer to **int** | Seconds from when the block was added until it expires. Absent for a permanent block. |
**ExpiresAt** | Pointer to [**time.Time**](time.Time.md) | The date and time in UTC when the block expires, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. Absent for a permanent block. |
**Reason** | Pointer to **string** | Why the network is blocked. |
**Source** | Pointer to **string** | Whether the block was added through the API or Console. |
**CreatedAt** | Pointer to [**time.Time**](time.Time.md) | The date and time in UTC when the block was added, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
**UpdatedAt** | Pointer to [**time.Time**](time.Time.md) | The date and time in UTC when the block was last updated, in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


