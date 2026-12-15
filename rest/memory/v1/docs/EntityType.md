# EntityType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | A human-readable description of this Entity Type, up to 512 characters. |[optional] 
**MaxEntitiesPerSubject** | **int** | The most entities of this type one subject may hold, such as the most consents one profile may have. Defaults to 100.  A write that would add an entity past the limit is not applied. Replacing or updating an entity the subject already holds is always allowed. When profiles are merged, the merged profile keeps its most recently updated entities up to the limit.  Lowering the limit removes nothing straight away. A subject already over it can't add entities until it is back under the limit, and the next merge into a profile brings that profile down to the limit. |[optional] 
**Properties** | [**map[string]EntityPropertyDefinition**](EntityPropertyDefinition.md) | The properties an entity of this type carries, as a map of property name to its definition. At least one is required. |
**DisplayName** | **string** | The name of an Entity Type registered for the store. Names beginning `twilio-` are built-in types. |
**SubjectTypes** | **[]string** | The entity types an entity of this type may be held under, as its `subject`. Every entity of this type names a subject, and reading every entity held under one subject, such as every consent held for one profile, is a direct read rather than a search.  Name at least one when creating an entity type. The built-in `twilio-profile` and `twilio-conversation` types are only referenced, never written, so they list none.  This cannot be changed after the entity type is created, because entities already written are stored under their subject. |
**Keys** | [**[]EntityKeyDefinition**](EntityKeyDefinition.md) | The values that together identify an entity of this type, in order from broadest to most specific. Writing an entity whose keys match a stored one replaces its values, and the entity keeps its identifier.  The first key must be required. Later ones may be optional, and an entity that leaves one out has a different identity from every entity that gives it, so a consent with no scope is a separate entity from one with a scope of marketing. A key cannot share its name with a property.  Omit this to make the type accumulate, where every write is a separate entity and nothing is replaced.  A read narrowed by the leading keys is cheaper than one narrowed by a later key alone, so put the key a caller most often knows first.  Keys cannot be changed after the entity type is created, because entities already written are stored under their original keys. |[optional] 
**Id** | **string** | The unique identifier for the Entity Type. |
**CreatedAt** | [**time.Time**](time.Time.md) | The ISO 8601 timestamp when the Entity Type was created. |
**UpdatedAt** | [**time.Time**](time.Time.md) | The ISO 8601 timestamp when the Entity Type was last updated. |
**Version** | **int** | The current version number. Incremented on each successful update. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


