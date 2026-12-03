# EntityQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EntityType** | **string** | The name of an Entity Type registered for the store. Names beginning `twilio-` are built-in types. |
**Subject** | **string** | The identifier of the subject to read under, such as the profile a consent is held for. |
**Keys** | **map[string]interface{}** | Key values, as a map of key name to value. On an entity these are the values that identify it; in a query they narrow the results, and any key you leave out is unconstrained. Entity types that declare no keys have none. A reference key carries the referenced identifier, or the resolved reference when the read set `expand`. |[optional] 
**OccurredAfter** | [**time.Time**](time.Time.md) | Only return entities whose `updatedAt` is at or after this time. |[optional] 
**OccurredBefore** | [**time.Time**](time.Time.md) | Only return entities whose `updatedAt` is before this time. |[optional] 
**PageSize** | **int** | The maximum number of entities to return per page. |[optional] [default to 50]
**PageToken** | **string** | The token for the page of results to retrieve. |[optional] 
**OrderBy** | **string** | The order of results by `updatedAt`. Defaults to newest first. |[optional] [default to "DESC"]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


