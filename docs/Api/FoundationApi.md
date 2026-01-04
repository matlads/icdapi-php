# OpenAPI\Client\FoundationApi



All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**autoCodeFoundation()**](FoundationApi.md#autoCodeFoundation) | **GET** /icd/entity/autocode | Provides the best matching classification entity (its code and URI) for the provided diagnostic text. see AutoCodingSearchResult  schema for information on the response. |
| [**getFoundation()**](FoundationApi.md#getFoundation) | **GET** /icd/entity | This endpoint returns basic information on the latest release of the ICD-11 Foundation together with the top level Foundation entities. |
| [**getFoundationEntity()**](FoundationApi.md#getFoundationEntity) | **GET** /icd/entity/{id} | This endpoint provides you information on a specific ICD-11 foundation entity |
| [**searchFoundation()**](FoundationApi.md#searchFoundation) | **GET** /icd/entity/search | This endpoint is for searching the foundation component of the ICD-11. The search can be customized using the parameters as described. Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K |
| [**searchFoundation_0()**](FoundationApi.md#searchFoundation_0) | **POST** /icd/entity/search | This endpoint is for searching the foundation component of the ICD-11. The search can be customized using the parameters as described. Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K |


## `autoCodeFoundation()`

```php
autoCodeFoundation($api_version, $accept_language, $search_text, $release_id, $subtrees_filter, $match_threshold): \OpenAPI\Client\Model\AutoCodingSearchResult
```

Provides the best matching classification entity (its code and URI) for the provided diagnostic text. see AutoCodingSearchResult  schema for information on the response.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\FoundationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$search_text = 'search_text_example'; // string | Input text for which the matching entity to be provided
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$subtrees_filter = 'subtrees_filter_example'; // string | Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants
$match_threshold = 3.4; // float | score is a value between 0 and 1 that indicates the similarity between the input text and the matched term. matchThreshold the minimum score to be included in the output. The API will use default value if not provided

try {
    $result = $apiInstance->autoCodeFoundation($api_version, $accept_language, $search_text, $release_id, $subtrees_filter, $match_threshold);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FoundationApi->autoCodeFoundation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **search_text** | **string**| Input text for which the matching entity to be provided | [optional] |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | [optional] |
| **subtrees_filter** | **string**| Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants | [optional] |
| **match_threshold** | **float**| score is a value between 0 and 1 that indicates the similarity between the input text and the matched term. matchThreshold the minimum score to be included in the output. The API will use default value if not provided | [optional] |

### Return type

[**\OpenAPI\Client\Model\AutoCodingSearchResult**](../Model/AutoCodingSearchResult.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFoundation()`

```php
getFoundation($api_version, $accept_language, $release_id): \OpenAPI\Client\Model\TopLevel
```

This endpoint returns basic information on the latest release of the ICD-11 Foundation together with the top level Foundation entities.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\FoundationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$release_id = 'release_id_example'; // string | This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications

try {
    $result = $apiInstance->getFoundation($api_version, $accept_language, $release_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FoundationApi->getFoundation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **release_id** | **string**| This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | [optional] |

### Return type

[**\OpenAPI\Client\Model\TopLevel**](../Model/TopLevel.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFoundationEntity()`

```php
getFoundationEntity($id, $api_version, $accept_language, $release_id, $include): \OpenAPI\Client\Model\FoundationEntity
```

This endpoint provides you information on a specific ICD-11 foundation entity

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\FoundationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Numeric part at the end of the URI for an entity
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$release_id = 'release_id_example'; // string | This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$include = 'include_example'; // string | Some property values such as ancestor and decendant lists are not provided in the response by default. However, it is possible              to request them. These properties are <i>ancestor, descendant and diagnosticCriteria.</i> For example, if you set include=ancestor the returned response will               include all ancestor entity URIs for the requested entity.              A comma separated list could be used to request multiple optional property values. e.g. include=ancestor,descendant

try {
    $result = $apiInstance->getFoundationEntity($id, $api_version, $accept_language, $release_id, $include);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FoundationApi->getFoundationEntity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Numeric part at the end of the URI for an entity | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **release_id** | **string**| This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | [optional] |
| **include** | **string**| Some property values such as ancestor and decendant lists are not provided in the response by default. However, it is possible              to request them. These properties are &lt;i&gt;ancestor, descendant and diagnosticCriteria.&lt;/i&gt; For example, if you set include&#x3D;ancestor the returned response will               include all ancestor entity URIs for the requested entity.              A comma separated list could be used to request multiple optional property values. e.g. include&#x3D;ancestor,descendant | [optional] |

### Return type

[**\OpenAPI\Client\Model\FoundationEntity**](../Model/FoundationEntity.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchFoundation()`

```php
searchFoundation($api_version, $accept_language, $q, $subtrees_filter, $chapter_filter, $use_flexisearch, $flat_results, $properties_to_be_searched, $release_id, $highlighting_enabled): \OpenAPI\Client\Model\ISearchResult
```

This endpoint is for searching the foundation component of the ICD-11. The search can be customized using the parameters as described. Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\FoundationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$q = 'q_example'; // string | Text to be searched. Having the character % at the end will be regarded as a wild card for that word
$subtrees_filter = 'subtrees_filter_example'; // string | Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants
$chapter_filter = 'chapter_filter_example'; // string | Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters
$use_flexisearch = false; // bool | Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you've used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result
$flat_results = true; // bool | Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches
$properties_to_be_searched = 'properties_to_be_searched_example'; // string | The properties to be searched. By default the system searches, Title, Synonyms and FullySpecifiedName.              The valid values that could be used are: \"Title\", \"Synonym\", \"NarrowerTerm\", \"FullySpecifiedName\", \"Definition\" and \"Exclusion\"              More than one property could be used with \",\" as the separator. In this case the results will include matches from any one of these properties
$release_id = 'release_id_example'; // string | This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$highlighting_enabled = true; // bool | Optional. Default is true, if set to false the search result highlighting is turned off              and the results don't contain special tags for highlighting where the results are found within the text

try {
    $result = $apiInstance->searchFoundation($api_version, $accept_language, $q, $subtrees_filter, $chapter_filter, $use_flexisearch, $flat_results, $properties_to_be_searched, $release_id, $highlighting_enabled);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FoundationApi->searchFoundation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **q** | **string**| Text to be searched. Having the character % at the end will be regarded as a wild card for that word | [optional] |
| **subtrees_filter** | **string**| Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants | [optional] |
| **chapter_filter** | **string**| Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters | [optional] |
| **use_flexisearch** | **bool**| Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you&#39;ve used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result | [optional] [default to false] |
| **flat_results** | **bool**| Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches | [optional] [default to true] |
| **properties_to_be_searched** | **string**| The properties to be searched. By default the system searches, Title, Synonyms and FullySpecifiedName.              The valid values that could be used are: \&quot;Title\&quot;, \&quot;Synonym\&quot;, \&quot;NarrowerTerm\&quot;, \&quot;FullySpecifiedName\&quot;, \&quot;Definition\&quot; and \&quot;Exclusion\&quot;              More than one property could be used with \&quot;,\&quot; as the separator. In this case the results will include matches from any one of these properties | [optional] |
| **release_id** | **string**| This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | [optional] |
| **highlighting_enabled** | **bool**| Optional. Default is true, if set to false the search result highlighting is turned off              and the results don&#39;t contain special tags for highlighting where the results are found within the text | [optional] [default to true] |

### Return type

[**\OpenAPI\Client\Model\ISearchResult**](../Model/ISearchResult.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchFoundation_0()`

```php
searchFoundation_0($api_version, $accept_language, $q, $subtrees_filter, $chapter_filter, $use_flexisearch, $flat_results, $properties_to_be_searched, $release_id, $highlighting_enabled): \OpenAPI\Client\Model\ISearchResult
```

This endpoint is for searching the foundation component of the ICD-11. The search can be customized using the parameters as described. Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\FoundationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$q = 'q_example'; // string | Text to be searched. Having the character % at the end will be regarded as a wild card for that word
$subtrees_filter = 'subtrees_filter_example'; // string | Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants
$chapter_filter = 'chapter_filter_example'; // string | Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters
$use_flexisearch = false; // bool | Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you've used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result
$flat_results = true; // bool | Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches
$properties_to_be_searched = 'properties_to_be_searched_example'; // string | The properties to be searched. By default the system searches, Title, Synonyms and FullySpecifiedName.              The valid values that could be used are: \"Title\", \"Synonym\", \"NarrowerTerm\", \"FullySpecifiedName\", \"Definition\" and \"Exclusion\"              More than one property could be used with \",\" as the separator. In this case the results will include matches from any one of these properties
$release_id = 'release_id_example'; // string | This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$highlighting_enabled = true; // bool | Optional. Default is true, if set to false the search result highlighting is turned off              and the results don't contain special tags for highlighting where the results are found within the text

try {
    $result = $apiInstance->searchFoundation_0($api_version, $accept_language, $q, $subtrees_filter, $chapter_filter, $use_flexisearch, $flat_results, $properties_to_be_searched, $release_id, $highlighting_enabled);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FoundationApi->searchFoundation_0: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **q** | **string**| Text to be searched. Having the character % at the end will be regarded as a wild card for that word | [optional] |
| **subtrees_filter** | **string**| Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants | [optional] |
| **chapter_filter** | **string**| Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters | [optional] |
| **use_flexisearch** | **bool**| Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you&#39;ve used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result | [optional] [default to false] |
| **flat_results** | **bool**| Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches | [optional] [default to true] |
| **properties_to_be_searched** | **string**| The properties to be searched. By default the system searches, Title, Synonyms and FullySpecifiedName.              The valid values that could be used are: \&quot;Title\&quot;, \&quot;Synonym\&quot;, \&quot;NarrowerTerm\&quot;, \&quot;FullySpecifiedName\&quot;, \&quot;Definition\&quot; and \&quot;Exclusion\&quot;              More than one property could be used with \&quot;,\&quot; as the separator. In this case the results will include matches from any one of these properties | [optional] |
| **release_id** | **string**| This is an optional parameter and if ignored, the API will return values from the latest released version of the Foundation.              If provided, the API will respond using that particular release. The values are like 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | [optional] |
| **highlighting_enabled** | **bool**| Optional. Default is true, if set to false the search result highlighting is turned off              and the results don&#39;t contain special tags for highlighting where the results are found within the text | [optional] [default to true] |

### Return type

[**\OpenAPI\Client\Model\ISearchResult**](../Model/ISearchResult.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
