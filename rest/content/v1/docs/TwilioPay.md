# TwilioPay

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PaymentId** | **string** | Unique identifier for the order or payment, provided by the business. Maximum 35 characters, using letters, digits, dot, underscore and hyphen. |
**Body** | **string** | Body text of the message. Maximum 1,024 characters. |
**MerchantName** | **string** | Name of the merchant, business or seller. Maximum 64 characters. |
**MerchantIdentifier** | **string** | Identifier of the merchant. |[optional] 
**CountryCode** | **string** | ISO 3166-1 alpha-2 country code, for example BR. |
**CurrencyCode** | **string** | ISO 4217 currency code, for example BRL. |
**Items** | **string** | A stringified array of items. Each item has label (maximum 60 characters), amount (not negative, up to 2 decimal places), and optionally id and quantity (not negative). For example \"[{\\\"label\\\":\\\"Apple\\\",\\\"amount\\\":\\\"3.00\\\",\\\"id\\\":\\\"apple\\\",\\\"quantity\\\":\\\"1\\\"}]\". |
**PaymentUrl** | **string** | An http or https payment URL. |[optional] 
**Pix** | Pointer to [**PayPix**](PayPix.md) |  |
**Boleto** | Pointer to [**PayBoleto**](PayBoleto.md) |  |
**PaymentLink** | Pointer to [**PayPaymentLink**](PayPaymentLink.md) |  |
**PaymentOffsiteCard** | Pointer to [**PayPaymentOffsiteCard**](PayPaymentOffsiteCard.md) |  |
**OrderExpiration** | **string** | Integer of at least 300 that sets when the order expires. |[optional] 
**OrderExpirationDescription** | **string** | Text explaining when the order expires. Maximum 120 characters. |[optional] 
**SubtotalAmount** | **string** | Total cost of the items. |[optional] 
**TotalLabel** | **string** | Label for the total. Maximum 60 characters. |[optional] 
**TotalAmount** | **string** | Total cost of the items and all fees. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


