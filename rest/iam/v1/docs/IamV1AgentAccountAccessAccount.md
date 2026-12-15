# IamV1AgentAccountAccessAccount

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountSid** | **string** |  |
**FriendlyName** | Pointer to **string** | The account's friendly name. Null when it could not be read. |
**AccountType** | Pointer to **string** | Whether the account is a subaccount of another, ACCOUNT for a main account and SUBACCOUNT for a subaccount. Null when it could not be read. |
**AddedBy** | Pointer to **string** | The name of the user who added the account to the selection, looked up when the selection is read. Null for an account chosen before this was recorded, or when the name could not be looked up. |
**AddedBySid** | Pointer to **string** | The SID of the user who added the account to the selection. Null for an account chosen before this was recorded. An account that stays in the selection when it is saved again keeps its added_by_sid. |
**DateAdded** | Pointer to [**time.Time**](time.Time.md) | When the account was added to the selection. Null for an account chosen before this was recorded. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


