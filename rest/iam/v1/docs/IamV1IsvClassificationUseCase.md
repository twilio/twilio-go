# IamV1IsvClassificationUseCase

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MultiTenant** | **string** |  |[optional] 
**OnBehalfOf** | **string** | Absent when multi_tenant is no |[optional] 
**Result** | **string** | The account model the answers pick. no and own give direct, customers gives isv, both gives isvWithOwnTraffic |[optional] 
**Pcp** | **string** | The PCP classification when the answers were saved. Absent when there was none |[optional] 
**Preclassification** | **string** | The email-domain preclassification when the answers were saved, as stored. Absent when there was none |[optional] 
**AnsweredAt** | [**time.Time**](time.Time.md) | When the answers were saved, in whole seconds |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


