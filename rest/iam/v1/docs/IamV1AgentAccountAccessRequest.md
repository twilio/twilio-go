# IamV1AgentAccountAccessRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | **string** | ALL_ACCOUNTS, every account and subaccount of the organization, including ones created later. SPECIFIC_ACCOUNTS, only the accounts in accountSids and their subaccounts. A chosen account covers its subaccounts, so a subaccount is not listed. |
**AccountSids** | **[]string** | The main accounts, from 1 to 20. A subaccount is a 400, choose its parent. Replaces the saved list. Required and not empty for SPECIFIC_ACCOUNTS (to take the limit off, send ALL_ACCOUNTS), empty or absent for ALL_ACCOUNTS. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


