# # ISimpleEntity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | URI of the Entity | [optional]
**title** | **string** | Title of the Entity. The matched part of the title has a special markup for highlighting.   For example when searched for the cholera the title Vibrio cholera will be like Vibrio &lt;em class&#x3D;\&quot;found\&quot;&gt;cholera&lt;/em&gt; | [optional]
**stem_id** | **string** | If the search result is composed of multiple URIs (i.e. postcoordinated result), Stem Id contains the URI of the stem code  This field contains the same information as Id in foundation search results | [optional]
**is_leaf** | **bool** | Shows whether the entity is a leaf node (i.e. does not have any children) | [optional]
**postcoordination_availability** | [**\OpenAPI\Client\Model\PostcoordinationAvailabilityEnum**](PostcoordinationAvailabilityEnum.md) |  | [optional]
**has_coding_note** | **bool** | Shows whether there is a coding note attached to the item | [optional]
**has_maternal_chapter_link** | **bool** | Shows whether the entity has maternal chapter link | [optional]
**has_perinatal_chapter_link** | **bool** |  | [optional]
**matching_pvs** | [**\OpenAPI\Client\Model\ISimplePropertyValue[]**](ISimplePropertyValue.md) | List of property values that match the search string | [optional] [readonly]
**properties_truncated** | **bool** | Shows if the list of matching property values is truncated as a result of too many maching property values | [optional] [readonly]
**is_residual_other** | **bool** | Shows if this entity is an other specified residual category. (Not applicable for foundation search ) | [optional] [readonly]
**is_residual_unspecified** | **bool** | Shows if this entity is an unspecified residual category. (Not applicable for foundation search ) | [optional] [readonly]
**chapter** | **string** | The chapter code for the entity | [optional] [readonly]
**the_code** | **string** | The code for the entity (Not applicable for foundation ) | [optional] [readonly]
**score** | **float** | Shows how good is the search result. Higher numbers are better matches. There is no other meaning to this value than its relative value | [optional] [readonly]
**title_is_a_search_result** | **bool** | Shows whether the title of the entity is among the search results | [optional] [readonly]
**title_is_top_score** | **bool** | Shows whether the title is the top scored search result | [optional] [readonly]
**entity_type** | [**\OpenAPI\Client\Model\EntityTypeEnum**](EntityTypeEnum.md) |  | [optional]
**important** | **bool** | Identifies a very good match. The result matches all words from the search query. | [optional] [readonly]
**descendants** | [**\OpenAPI\Client\Model\ISimpleEntity[]**](ISimpleEntity.md) | Used when the search result is not represented as flat list but rather organized according to ICD hierarchy | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
