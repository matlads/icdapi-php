# # ISimplePropertyValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**property_id** | **string** | Id of the property | [optional] [readonly]
**label** | **string** | Label that matches the search query. The matched part of the label has a special markup for highlighting.   For example when searched for the cholera the Vibrio cholera will be like Vibrio &lt;em class&#x3D;\&quot;found\&quot;&gt;cholera&lt;/em&gt; | [optional] [readonly]
**score** | **float** | Score of the match for this particular property value | [optional] [readonly]
**important** | **bool** | Identifies a very good match. The result matches all words from the search query. | [optional] [readonly]
**foundation_uri** | **string** | Only used when searching a linearization  The foundation URI in which the property value is located.  This is filled in only during a linearization search when this property value is coming from an under shoreline entity. | [optional]
**property_value_type** | [**\OpenAPI\Client\Model\PropertyValueTypeEnum**](PropertyValueTypeEnum.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
