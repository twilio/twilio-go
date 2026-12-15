# EntityTypeCore

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | A human-readable description of this Entity Type, up to 512 characters. |[optional] 
**MaxEntitiesPerSubject** | **int** | The most entities of this type one subject may hold, such as the most consents one profile may have. Defaults to 100.  A write that would add an entity past the limit is not applied. Replacing or updating an entity the subject already holds is always allowed. When profiles are merged, the merged profile keeps its most recently updated entities up to the limit.  Lowering the limit removes nothing straight away. A subject already over it can't add entities until it is back under the limit, and the next merge into a profile brings that profile down to the limit. |[optional] 
**Properties** | [**map[string]EntityPropertyDefinition**](EntityPropertyDefinition.md) | The properties an entity of this type carries, as a map of property name to its definition. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


