# VoiceV2Configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConfigurationType** | **string** | The configuration type discriminator. Always \"Recording\" for this resource. |
**CompositionPolicy** | Pointer to [**VoiceV2CompositionPolicy**](VoiceV2CompositionPolicy.md) |  |
**CallRecordingStatusCallback** | Pointer to [**VoiceV2StatusCallback**](VoiceV2StatusCallback.md) |  |
**ConferenceRecordingStatusCallback** | Pointer to [**VoiceV2StatusCallback**](VoiceV2StatusCallback.md) |  |
**Features** | Pointer to [**[]VoiceV2Feature**](VoiceV2Feature.md) | The features to apply to this recording. |
**MediaTransformations** | Pointer to [**[]VoiceV2MediaTransformation**](VoiceV2MediaTransformation.md) | The media transformations to apply to this recording. |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


