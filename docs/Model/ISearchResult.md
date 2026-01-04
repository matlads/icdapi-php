# # ISearchResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**destination_entities** | [**\OpenAPI\Client\Model\ISimpleEntity[]**](ISimpleEntity.md) | List of entities that match the search query | [optional] [readonly]
**error** | **bool** | Returns true if an error is occurred during the search | [optional] [readonly]
**error_message** | **string** | Error message if there was an error | [optional] [readonly]
**result_chopped** | **bool** | If the search matches too many results, then the result is chopped | [optional] [readonly]
**word_suggestions_chopped** | **bool** | Shows if the word suggestion list is chopped as a result of too many matching words. | [optional] [readonly]
**guess_type** | [**\OpenAPI\Client\Model\GuessTypeEnum**](GuessTypeEnum.md) |  | [optional]
**unique_search_id** | **string** |  | [optional]
**words** | [**\OpenAPI\Client\Model\GuessWord[]**](GuessWord.md) | List of word suggestions if the search had includeKeywordResult parameter set to true | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
