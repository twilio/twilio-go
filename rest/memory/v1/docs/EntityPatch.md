# EntityPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Source** | **string** | Where this entity came from, as `{company}/{product}/{version}`, optionally followed by further path segments. The `twilio` company namespace is reserved for entities written by Twilio itself. |
**OccurredAt** | [**time.Time**](time.Time.md) | When this change was observed or produced, as distinct from when the request was received. It becomes the entity's `updatedAt`, and defaults to the time the request is processed. The change applies only when this is later than the entity's present `updatedAt`. Required for `twilio-consent`. |[optional] 
**Properties** | **map[string]interface{}** | The properties to change, merged over the entity's present values. A property set to `null` is removed. The merged result is validated against the entity type. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


