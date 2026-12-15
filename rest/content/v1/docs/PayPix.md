# PayPix

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | ORDER_DETAILS or ORDER_STATUS. Variables are not supported. |
**Code** | **string** | The Pix code string. Required with key and key_type when type is ORDER_DETAILS. |[optional] 
**Key** | **string** | The Pix key value. Required with code and key_type when type is ORDER_DETAILS. |[optional] 
**KeyType** | **string** | CPF, CNPJ, EMAIL, PHONE or EVP. Required with code and key when type is ORDER_DETAILS. |[optional] 
**Status** | **string** | Order status, one of pending, processing, partially-shipped, shipped, completed or canceled. Required when type is ORDER_STATUS. |[optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


