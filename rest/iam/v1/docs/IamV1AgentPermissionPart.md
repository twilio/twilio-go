# IamV1AgentPermissionPart

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RouteCategory** | Pointer to **string** | The route category of the part's context in the category, for example ACCOUNT_MCP, ORGANIZATION_MCP, USER_MCP or ACCOUNT_CLI. Set in a response, null when the service that answered does not return it yet, and ignored in a request. |
**Mode** | **string** |  |
**Permissions** | Pointer to **[]string** | The selected permissions, as /namespace/product/name/action, at most 2000. Required and not empty for SPECIFIC, empty or absent for the other modes. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


