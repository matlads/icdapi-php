# # PostcoordinationSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** | Full code string for the postcoordination combination | [optional]
**linearization_uri** | **string** | Full linearization URI string for the postcoordination combination | [optional]
**foundation_uri** | **string** | Full foundation URI string for the postcoordination combination | [optional]
**label** | **string** | Label representing the postcoordination combination containing the titles of the stem code all postcoordination values inluding nested values | [optional]
**stem_code** | **string** | Code of the stem for the postcoordination combination  stemCode is not provided if the postcoordinationset is a plain entity without postcoordination.   In that case code can be used instead | [optional]
**stem_linearization_uri** | **string** | Linearization URI string for the stem of the postcoordination combination.   StemLinearizationUri is not provided if the postcoordinationset is a plain entity without postcoordination.   In that case LinearizationUri can be used instead | [optional]
**stem_foundation_uri** | **string** | Foundation URI string for the stem of the postcoordination combination  StemFoundationUri is not provided if the postcoordinationset is a plain entity without postcoordination.   In that case FoundationUri can be used instead | [optional]
**stem_label** | **string** | Label representing the stem of the postcoordination combination  StemLabel is not provided if the postcoordinationset is a plain entity without postcoordination.   In that case Label can be used instead | [optional]
**postcoordination_values** | [**\OpenAPI\Client\Model\PostcoordinationValue[]**](PostcoordinationValue.md) | List of axes and values added to the stem which builds the postcoordination combination | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
