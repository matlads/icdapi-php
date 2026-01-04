# # LinearizationEntity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**at_context** | **string** | JSON-LD Context for the endpoint | [optional]
**at_id** | **string** | unique id for this linearization entity (URI) | [optional]
**title** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**definition** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**long_definition** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**fully_specified_name** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**diagnostic_criteria** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**source** | **string** | URI of the foundation entity that this entity is derived from | [optional]
**code** | **string** | Code for the ICD-11 category | [optional]
**coding_note** | [**\OpenAPI\Client\Model\LanguageSpecificText**](LanguageSpecificText.md) |  | [optional]
**block_id** | **string** | Block id for the block (only applicable to the blocks (groupings). e.g. BlockL2-1A0 | [optional]
**code_range** | **string** | Code range for the block (only applicable to the blocks (groupings) e.g. 1A00-1A0Z | [optional]
**class_kind** | **string** | Class kind for the category. It could be one of the following  - chapter : if the entity is a chapter. (i.e. at the top level of the classification  - block : higher level entity which don&#39;t have codes  - category : An ICD entity that bears a code  - window : A special type of grouping which don;t have children underneath but just foundationChildElsewhere | [optional]
**child** | **string[]** | List of URIs for the child entities | [optional]
**parent** | **string[]** | List of URIs for the parent entity | [optional]
**ancestor** | **string[]** | List of ancestors. Provided only with include&#x3D;ancestor | [optional]
**descendant** | **string[]** | List of descendants. Provided only with include&#x3D;descendant | [optional]
**foundation_child_elsewhere** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | ICD-11 Foundation allows multiple parenting which means a category could be located in more than place in   the foundation component. However, this is not possible for ICD-11 linearizations such as in ICD-11 MMS   in which a category must be located at a single location. When looking at a linearization entity, this   property would list the foundation children that are not children in the linearization. | [optional]
**index_term** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | ICD-11 Index terms are generated from the terms (titles, inclusions, narrower terms) included in the entity  as well as from the foundation entities under the linearization shore line. The IndexTerm property includes   all of the index terms of a linearization entity in one place. | [optional]
**inclusion** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of inclusions for this entity | [optional]
**exclusion** | [**\OpenAPI\Client\Model\Term[]**](Term.md) | List of exclusions for this entity | [optional]
**related_entities_in_maternal_chapter** | **string[]** | Related entities from the maternal chapter (J) | [optional]
**related_entities_in_perinatal_chapter** | **string[]** | Related entities from the perinatal chapter (K) | [optional]
**postcoordination_scale** | [**\OpenAPI\Client\Model\PostcoordinationScaleInfo[]**](PostcoordinationScaleInfo.md) | Contains information on which axes allows or requires postcoordination for an entity   together with the value set that could be used for the postcoordination | [optional]
**browser_url** | **string** | ICD Browser is a web site that allows users see the ICD in its hierarchical structure at the same time providing search and post-coordination features.  Browser URL property provides a direct link to the classification in the WHO&#39;s on-line ICD Browser. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
