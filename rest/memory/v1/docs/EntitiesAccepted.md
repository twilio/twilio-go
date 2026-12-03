# EntitiesAccepted

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **string** |  |[optional] 
**OperationId** | **string** | Identifies the operation that tracks the request until it is applied. |
**EntityIds** | **[]string** | The identifier of each entity, in the order they were sent. An entity that names its own `id`, or whose type declares no keys, has its identifier here. An entity whose type declares keys and that names no `id` is `null`: if its keys already identify an entity, the write keeps that entity's identifier, so read it by its keys instead. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


