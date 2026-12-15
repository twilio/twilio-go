# IamV1AgentAccountAccessRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | **string** | ALL_ACCOUNTS, every account and subaccount of the organization, including ones created later. SPECIFIC_ACCOUNTS, only the accounts in accountSids. Each account is chosen by itself, so choosing a main account does not choose its subaccounts, and choosing a subaccount does not choose its parent. |
**AccountSids** | **[]string** | The accounts, main or sub, from 1 to 100. A subaccount is chosen by itself. Replaces the saved list. Required and not empty for SPECIFIC_ACCOUNTS (to take the limit off, send ALL_ACCOUNTS), empty or absent for ALL_ACCOUNTS. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


