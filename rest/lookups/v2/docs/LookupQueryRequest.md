# LookupQueryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PhoneNumber** | **string** | The phone number to lookup in E.164 or national format. Default country code is +1 (North America). |
**CountryCode** | **string** | The [country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) used if the phone number provided is in national format. |[optional] 
**Fields** | **[]string** | Packages of information to return for the phone number. Each package needs to be listed once. When no package is sent, only number validation is performed. |[optional] 
**IdentityMatch** | Pointer to [**IdentityMatchParameters**](IdentityMatchParameters.md) |  |
**ReassignedNumber** | Pointer to [**ReassignedNumberParameters**](ReassignedNumberParameters.md) |  |
**SmsPumpingRisk** | Pointer to [**RiskParameters**](RiskParameters.md) |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


