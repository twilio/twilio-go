# EntityInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EntityType** | **string** | The name of an Entity Type registered for the store. Names beginning `twilio-` are built-in types. |
**Subject** | **string** | The profile or other entity this entity is held under, which has to be one of the entity type's subject types. It decides where the entity is stored and cannot be changed once written. |
**Source** | **string** | Where this entity came from, as `{company}/{product}/{version}`, optionally followed by further path segments. The `twilio` company namespace is reserved for entities written by Twilio itself. |
**OccurredAt** | [**time.Time**](time.Time.md) | When this entity's values were observed or produced, as distinct from when the write was received. It becomes the entity's `updatedAt`, and defaults to the time the request is processed. A write replaces the stored values only when this is later than their `updatedAt`. Required for `twilio-consent`. |[optional] 
**Id** | **string** | An optional caller-supplied identifier, so that an entity later in the same request can reference this one. It is kept for the entity's lifetime. For a keyed type, the first write of a key fixes the entity's identifier, later writes of that key keep it, and a write naming a different one is rejected. Omit it to have one assigned. |[optional] 
**Properties** | **map[string]interface{}** | The entity's values, validated against its type. |
**Keys** | **map[string]interface{}** | The values that identify this entity, validated against the keys its type declares. The first key is required; a later one may be left out. Omit this for a type that declares no keys. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


