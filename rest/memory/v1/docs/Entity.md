# Entity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The unique identifier for this entity, which does not change when its values do. |
**EntityType** | **string** | The name of an Entity Type registered for the store. Names beginning `twilio-` are built-in types. |
**Subject** | **string** | The profile or other entity this entity is held under. |
**Source** | **string** | Where this entity came from, as `{company}/{product}/{version}`, optionally followed by further path segments. The `twilio` company namespace is reserved for entities written by Twilio itself. |
**CreatedAt** | [**time.Time**](time.Time.md) | When this entity was first stored. |
**UpdatedAt** | [**time.Time**](time.Time.md) | When this entity's present values were observed: the `occurredAt` of the write that set them, or the time it was processed if it gave none. |
**DeletedAt** | [**time.Time**](time.Time.md) | When this entity was deleted. Absent unless it has been. A deleted entity keeps its identifier, and stops appearing in lists and queries. |[optional] 
**Keys** | **map[string]interface{}** | The values that identify this entity. Absent for a type that declares no keys. |[optional] 
**Properties** | **map[string]interface{}** | The entity's values. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


