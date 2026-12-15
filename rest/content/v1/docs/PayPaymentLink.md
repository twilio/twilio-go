# PayPaymentLink

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | ORDER_DETAILS or ORDER_STATUS. Variables are not supported. |
**Uri** | **string** | The payment link, opened in the user's browser when they tap the button. Required when type is ORDER_DETAILS, and not allowed when type is ORDER_STATUS. |[optional] 
**Status** | **string** | Order status, one of pending, processing, partially-shipped, shipped, completed or canceled. Required when type is ORDER_STATUS, and not allowed when type is ORDER_DETAILS. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


