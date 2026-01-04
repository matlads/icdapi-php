# # PostcoordinationScaleInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**axis_name** | **string** | postcoordination axis name (a URI that uniquely identifies the axis) | [optional]
**required_postcoordination** | **string** | If the post-coordination is required or just allowed. \&quot;true\&quot; means it is a required postcoordination | [optional]
**allow_multiple_values** | **string** | Shows the behaviour of the postcoordination  - &#39;AllowAlways&#39; means the user could post-coordinate multiple times using this axis.  - &#39;NotAllowed&#39; means the user only post-coordinate once using this axis  - &#39;AllowedExceptFromSameBlock&#39; means multiple values are allowed only if they are coming from different blocks within the value set | [optional]
**scale_entity** | **string[]** | List of allowed values during postcoordination.   Note that these are hierarchical starting points of the allowed value set. i.e. any descendant of the entities provided under the   &#x60;scaleEntity&#x60; property can be used during postcoordination. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
