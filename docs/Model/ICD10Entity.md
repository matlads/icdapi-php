# # ICD10Entity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**definition** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**long_definition** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**fully_specified_name** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**source** | **string** | URI of the foundation entity that this entity is derived from | [optional]
**code** | **string** | Code for the ICD-11 category | [optional]
**note** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**coding_hint** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**class_kind** | **string** | Class kind for the category. It could be one of the following  - chapter : if the entity is a chapter. (i.e. at the top level of the classification  - block : huger level entity which don&#39;t have codes  - category : An ICD entity that bears a code | [optional]
**child** | **string[]** | List of URIs for the child entities | [optional]
**parent** | **string** | List of URIs for the parent entity | [optional]
**index_term** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | ICD-11 Index terms are generated from the terms (titles, inclusions, narrower terms) included in the entity  as well as from the foundation entities under the linearization shore line. The IndexTerm property includes   all of the index terms of a linearization entity in one place. | [optional]
**inclusion** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of inclusions for this entity | [optional]
**exclusion** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of exclusions for this entity | [optional]
**browser_url** | **string** | ICD Browser is a web site that allows users see the ICD in its hierarchical structure at the same time providing search and post-coordination features.  Browser URL property provides a direct link to the classification in the WHO&#39;s on-line ICD Browser. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
