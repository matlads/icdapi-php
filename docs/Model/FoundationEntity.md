# # FoundationEntity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**definition** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**long_definition** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**fully_specified_name** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**diagnostic_criteria** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**child** | **string[]** | List of URIs for the child entities | [optional]
**parent** | **string[]** | List of URIs for the parent entities | [optional]
**ancestor** | **string[]** | List of ancestors. Provided only with include&#x3D;ancestor | [optional]
**descendant** | **string[]** | List of descendants. Provided only with include&#x3D;descendant | [optional]
**synonym** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of synonyms for this entity | [optional]
**narrower_term** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of narrower terms for this entity | [optional]
**inclusion** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of inclusions for this entity | [optional]
**exclusion** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of exclusions for this entity | [optional]
**browser_url** | **string** | ICD Browser is a web site that allows users see the ICD in its hierarchical structure at the same time providing search and post-coordination features.  Browser URL property provides a direct link to the classification in the WHO&#39;s on-line ICD Browser. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
