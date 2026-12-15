# EntityPropertyDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DataType** | **string** | The kind of value this property holds. `REFERENCE` holds a pointer to another entity rather than a literal value. |
**Description** | **string** | A human-readable description of what this property holds. |[optional] 
**Required** | **bool** | Whether an entity of this type must carry a value for this property. |[optional] [default to false]
**ValidationRule** | Pointer to [**EntityValidationRule**](EntityValidationRule.md) |  |
**EntityTypes** | **[]string** | The entity types a `REFERENCE` property is allowed to point at. Declaring them here is what lets an entity carry just the referenced identifier, without naming the type again on every value. A reference to a built-in type that names a resource the platform already holds, such as a profile or a conversation, is validated against that resource's identifier format rather than against the store's entities. A referenced entity must be held under the same subject as the entity referencing it. Every reference property can also be read in reverse, from the entity it points at. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


