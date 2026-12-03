# ChatResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChatId** | **string** | The conversation's chat. Maps 1:1 to the AgentCore `runtimeSessionId`. |
**Token** | **string** | Token the Chat SDK uses to subscribe to the chat's events. Scoped to this single `chatId` and **subscribe-only**. This is a credential. It must not be logged by any component on the path.  |
**TtlSeconds** | **int** | Seconds until `token` expires. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


