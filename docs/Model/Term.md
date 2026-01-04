# # Term

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**foundation_reference** | **string** | In some cases such as in exclusions or index terms, the term itself could be coming from another entity in the classification  In these cases foundationReference holds the foundation URI for that entity  Index terms generated from foundation entities that are not located in the linearization have this reference | [optional]
**linearization_reference** | **string** | In some cases such as in exclusions or index terms, the term itself could be coming from another entity in the classification  In these cases linearizationReference holds the linearization (or release) URI for that entity | [optional]
**deprecated** | **bool** | If the term has been deprecated, this flag is set to true | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
