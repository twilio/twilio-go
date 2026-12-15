# ChatSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ChatId** | **string** | The conversation's chat. Maps 1:1 to the AgentCore `runtimeSessionId`. |
**Title** | Pointer to **string** | The chat title, set from the first user message. Null for a chat with no messages. |
**LastMessagePreview** | Pointer to **string** | A short preview of the most recent message. Null for a chat with no messages. |
**LastMessageAt** | [**time.Time**](time.Time.md) | When the most recent message was sent, or when the chat was created if it has no messages. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


