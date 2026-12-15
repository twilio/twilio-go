# EntityKeyDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of a key or property declared by an Entity Type. |
**DataType** | **string** | The kind of value this key holds. `REFERENCE` holds a pointer to another entity rather than a literal value. |
**Description** | **string** | A human-readable description of what this key holds. |[optional] 
**Required** | **bool** | Whether an entity of this type must carry a value for this key. The first key must be required. |[optional] [default to false]
**ValidationRule** | Pointer to [**EntityValidationRule**](EntityValidationRule.md) |  |
**EntityTypes** | **[]string** | The entity types a `REFERENCE` key is allowed to point at, validated the same way as for a `REFERENCE` property. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


