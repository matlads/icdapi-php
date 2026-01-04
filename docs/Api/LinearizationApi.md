# OpenAPI\Client\LinearizationApi



All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**autoCode()**](LinearizationApi.md#autoCode) | **GET** /icd/release/11/{releaseId}/{linearizationname}/autocode | Provides the best matching classification classification entity (its code, linearization URI, foundation URI and other related information) for the provided search text.   see AutoCodingSearchResult schema for information on the response. |
| [**describe()**](LinearizationApi.md#describe) | **GET** /icd/release/11/{releaseId}/{linearizationname}/describe | This endpoint provides information on a given code, uri or combination of them.   For postcoordinated code combinations, it provides  more information on the code combination such as which axes are   used and what values do they have. If the input is a code string such as 1A00&amp;XN62R than it should be provided at the code paramter.  If the input is a uri string such as http://id.who.int/icd/... then it should be provided at the uri parameter.  The uri parameter accepts both foundation or linearization uris.  During the process, if the postcoordination combination has an equivalent precoordinated entity, the system will return the information on the precoordinated entity. |
| [**getAvailableReleasesForLinearizationEntity()**](LinearizationApi.md#getAvailableReleasesForLinearizationEntity) | **GET** /icd/release/11/{linearizationname}/{id} | This endpoint returns lists the URIs of the entity in the available releases |
| [**getAvailableReleasesForLinearizationResidualEntity()**](LinearizationApi.md#getAvailableReleasesForLinearizationResidualEntity) | **GET** /icd/release/11/{linearizationname}/{id}/{residual} | This endpoint returns the list of the URIs of the residual entity in the available releases. |
| [**getCodeInfo()**](LinearizationApi.md#getCodeInfo) | **GET** /icd/release/11/{releaseId}/{linearizationname}/codeinfo/{code} | This endpoint allows looking up an entity from its code. For postcoordinated code combinations, it provides   more information on the code combination such as which axes are used and what values do they have |
| [**getLinearization()**](LinearizationApi.md#getLinearization) | **GET** /icd/release/11/{releaseId}/{linearizationname} | This endpoint returns basic information on the released linearization (such as MMS) together with the chapters in it |
| [**getLinearizationEntity()**](LinearizationApi.md#getLinearizationEntity) | **GET** /icd/release/11/{releaseId}/{linearizationname}/{id} | This endpoint return information on a linearization entity |
| [**getLinearizationResidualEntity()**](LinearizationApi.md#getLinearizationResidualEntity) | **GET** /icd/release/11/{releaseId}/{linearizationname}/{id}/{residual} | This endpoint return information on a residual linearization entity |
| [**getReleasesForLinerization()**](LinearizationApi.md#getReleasesForLinerization) | **GET** /icd/release/11/{linearizationname} | This endpoint returns basic information on the linearization such as MMS together with the list of   available releases |
| [**lookup()**](LinearizationApi.md#lookup) | **GET** /icd/release/11/{releaseId}/{linearizationname}/lookup | This endpoint allows looking up a foundation entity within a linearization and returns where that entity is coded in this linearization. |
| [**searchLinearization()**](LinearizationApi.md#searchLinearization) | **GET** /icd/release/11/{releaseId}/{linearizationname}/search | This endpoint is for searching the linearization (such as MMS). The search can be customized using the parameters as described  Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K |
| [**searchLinearization_0()**](LinearizationApi.md#searchLinearization_0) | **POST** /icd/release/11/{releaseId}/{linearizationname}/search | This endpoint is for searching the linearization (such as MMS). The search can be customized using the parameters as described  Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K |
| [**underlyingCauseOfDeathDetection()**](LinearizationApi.md#underlyingCauseOfDeathDetection) | **POST** /icd/release/11/{releaseId}/doris | Underlying cause of death detection using the rules of the Doris system (https://icd.who.int/doris)   The structure of the posted death certificate could be found at https://icd.who.int/docs/doris/en/json-format |
| [**underlyingCauseOfDeathDetection1()**](LinearizationApi.md#underlyingCauseOfDeathDetection1) | **GET** /icd/release/11/{releaseId}/doris | Underlying cause of death detection using the rules of the Doris system (https://icd.who.int/doris)     The fields provided are fields of a standard death certificate. You don&#39;t need to provide causeOfDeathUri fields if you provide causeOfDeathCode fields or vice versa |


## `autoCode()`

```php
autoCode($linearizationname, $release_id, $api_version, $accept_language, $search_text, $subtrees_filter, $match_threshold): \OpenAPI\Client\Model\AutoCodingSearchResult
```

Provides the best matching classification classification entity (its code, linearization URI, foundation URI and other related information) for the provided search text.   see AutoCodingSearchResult schema for information on the response.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$search_text = 'search_text_example'; // string | Input text for which the matching entity to be provided.
$subtrees_filter = 'subtrees_filter_example'; // string | Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants.               When searching mms, by default chapters 26, V and X are not included
$match_threshold = 3.4; // float | score is a value between 0 and 1 that indicates the similarity between the input text and the matched term. matchThreshold the minimum score to be included in the output. The API will use default value if not provided

try {
    $result = $apiInstance->autoCode($linearizationname, $release_id, $api_version, $accept_language, $search_text, $subtrees_filter, $match_threshold);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->autoCode: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **search_text** | **string**| Input text for which the matching entity to be provided. | [optional] |
| **subtrees_filter** | **string**| Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants.               When searching mms, by default chapters 26, V and X are not included | [optional] |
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

## `describe()`

```php
describe($linearizationname, $release_id, $api_version, $accept_language, $code, $uri, $simplify, $flexiblemode, $convert_to_terminal_codes): \OpenAPI\Client\Model\PostcoordinationSet
```

This endpoint provides information on a given code, uri or combination of them.   For postcoordinated code combinations, it provides  more information on the code combination such as which axes are   used and what values do they have. If the input is a code string such as 1A00&XN62R than it should be provided at the code paramter.  If the input is a uri string such as http://id.who.int/icd/... then it should be provided at the uri parameter.  The uri parameter accepts both foundation or linearization uris.  During the process, if the postcoordination combination has an equivalent precoordinated entity, the system will return the information on the precoordinated entity.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2021-05. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$code = 'code_example'; // string | The code or code combination that will be looked up. (The & and / characters need to be URL encoded)
$uri = 'uri_example'; // string | Either foundation or linearization uri or uri combination that will be looked up. (The & and / characters need to be URL encoded)
$simplify = false; // bool | If set to true the postcoordinated code set will be simplified. For example, if GC08&XN6P4 is provided (Urinary tract infection & Escherichia coli), with simplified option, the result will be one code (GC08.0 Urinary tract infection, site not specified, due to Escherichia coli)
$flexiblemode = false; // bool | Normally, codeInfo returns an error when the provided code combination includes codes that are not in the predefined suggested value sets of the entity.              If the flexibleMode is set to true, it will return a result even when some of the postcoordination values are not in these defined value sets. In this case, the codes              whose postcoordination axis cannot be detected ('/' postcoordination) will be placed under otherPostcoordination rubric.
$convert_to_terminal_codes = false; // bool | by default it is false, if set to true, the codes and linearization URIs in the respone will be changed to use the terminal codes (leaf nodes in the hierarchy).              In most cases this is done by changing the code to the unspecified resisual child. This does not affect the foundation URIs provided in the response

try {
    $result = $apiInstance->describe($linearizationname, $release_id, $api_version, $accept_language, $code, $uri, $simplify, $flexiblemode, $convert_to_terminal_codes);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->describe: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2021-05. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **code** | **string**| The code or code combination that will be looked up. (The &amp; and / characters need to be URL encoded) | [optional] |
| **uri** | **string**| Either foundation or linearization uri or uri combination that will be looked up. (The &amp; and / characters need to be URL encoded) | [optional] |
| **simplify** | **bool**| If set to true the postcoordinated code set will be simplified. For example, if GC08&amp;XN6P4 is provided (Urinary tract infection &amp; Escherichia coli), with simplified option, the result will be one code (GC08.0 Urinary tract infection, site not specified, due to Escherichia coli) | [optional] [default to false] |
| **flexiblemode** | **bool**| Normally, codeInfo returns an error when the provided code combination includes codes that are not in the predefined suggested value sets of the entity.              If the flexibleMode is set to true, it will return a result even when some of the postcoordination values are not in these defined value sets. In this case, the codes              whose postcoordination axis cannot be detected (&#39;/&#39; postcoordination) will be placed under otherPostcoordination rubric. | [optional] [default to false] |
| **convert_to_terminal_codes** | **bool**| by default it is false, if set to true, the codes and linearization URIs in the respone will be changed to use the terminal codes (leaf nodes in the hierarchy).              In most cases this is done by changing the code to the unspecified resisual child. This does not affect the foundation URIs provided in the response | [optional] [default to false] |

### Return type

[**\OpenAPI\Client\Model\PostcoordinationSet**](../Model/PostcoordinationSet.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAvailableReleasesForLinearizationEntity()`

```php
getAvailableReleasesForLinearizationEntity($linearizationname, $id, $api_version, $accept_language): \OpenAPI\Client\Model\MultiVersion
```

This endpoint returns lists the URIs of the entity in the available releases

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$id = 'id_example'; // string | Numeric part at the end of the URI for an entity
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getAvailableReleasesForLinearizationEntity($linearizationname, $id, $api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->getAvailableReleasesForLinearizationEntity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **id** | **string**| Numeric part at the end of the URI for an entity | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

### Return type

[**\OpenAPI\Client\Model\MultiVersion**](../Model/MultiVersion.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAvailableReleasesForLinearizationResidualEntity()`

```php
getAvailableReleasesForLinearizationResidualEntity($linearizationname, $id, $residual, $api_version, $accept_language): \OpenAPI\Client\Model\MultiVersion
```

This endpoint returns the list of the URIs of the residual entity in the available releases.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$id = 'id_example'; // string | Numeric part at the end of the URI for an entity.  For residual categories this number is the same as its parent but the residual categories also have other or unspecified at the end
$residual = 'residual_example'; // string | For residual categories:              - this could be 'other' for other specified residual category              - or 'unspecified' for the unspecified residual category
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getAvailableReleasesForLinearizationResidualEntity($linearizationname, $id, $residual, $api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->getAvailableReleasesForLinearizationResidualEntity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **id** | **string**| Numeric part at the end of the URI for an entity.  For residual categories this number is the same as its parent but the residual categories also have other or unspecified at the end | |
| **residual** | **string**| For residual categories:              - this could be &#39;other&#39; for other specified residual category              - or &#39;unspecified&#39; for the unspecified residual category | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

### Return type

[**\OpenAPI\Client\Model\MultiVersion**](../Model/MultiVersion.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCodeInfo()`

```php
getCodeInfo($linearizationname, $release_id, $code, $api_version, $accept_language, $flexiblemode, $convert_to_terminal_codes): \OpenAPI\Client\Model\CodeInfo
```

This endpoint allows looking up an entity from its code. For postcoordinated code combinations, it provides   more information on the code combination such as which axes are used and what values do they have

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2021-05. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$code = 'code_example'; // string | The code or code combination that will be looked up. (The & and / characters need to be URL encoded)
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$flexiblemode = false; // bool | Normally, codeInfo returns an error when the provided code combination includes codes that are not in the predefined suggested value sets of the entity.              If the flexibleMode is set to true, it will return a result even when some of the postcoordination values are not in these defined value sets. In this case, the codes              whose postcoordination axis cannot be detected ('/' postcoordination) will be placed under otherPostcoordination rubric.
$convert_to_terminal_codes = false; // bool | by default it is false, if set to true, the codes will be changed to use the terminal codes (leaf nodes in the hierarchy).              In most cases this is done by changing the code to the unspecified resisual child

try {
    $result = $apiInstance->getCodeInfo($linearizationname, $release_id, $code, $api_version, $accept_language, $flexiblemode, $convert_to_terminal_codes);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->getCodeInfo: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2021-05. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **code** | **string**| The code or code combination that will be looked up. (The &amp; and / characters need to be URL encoded) | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **flexiblemode** | **bool**| Normally, codeInfo returns an error when the provided code combination includes codes that are not in the predefined suggested value sets of the entity.              If the flexibleMode is set to true, it will return a result even when some of the postcoordination values are not in these defined value sets. In this case, the codes              whose postcoordination axis cannot be detected (&#39;/&#39; postcoordination) will be placed under otherPostcoordination rubric. | [optional] [default to false] |
| **convert_to_terminal_codes** | **bool**| by default it is false, if set to true, the codes will be changed to use the terminal codes (leaf nodes in the hierarchy).              In most cases this is done by changing the code to the unspecified resisual child | [optional] [default to false] |

### Return type

[**\OpenAPI\Client\Model\CodeInfo**](../Model/CodeInfo.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinearization()`

```php
getLinearization($linearizationname, $release_id, $api_version, $accept_language): \OpenAPI\Client\Model\TopLevel
```

This endpoint returns basic information on the released linearization (such as MMS) together with the chapters in it

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getLinearization($linearizationname, $release_id, $api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->getLinearization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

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

## `getLinearizationEntity()`

```php
getLinearizationEntity($linearizationname, $release_id, $id, $api_version, $accept_language, $include): \OpenAPI\Client\Model\LinearizationEntity
```

This endpoint return information on a linearization entity

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$id = 'id_example'; // string | Numeric part at the end of the URI for an entity
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$include = 'include_example'; // string | Some property values such as ancestor and decendant lists are not provided in the response by default. However, it is possible              to request them. These properties are ancestor, descendant and diagnosticCriteria. For example, if you set include=ancestor, the returned response will               include all ancestor entity URIs for the requested entity.              A comma separated list could be used to request multiple optional property values. e.g: include=ancestor,descendant

try {
    $result = $apiInstance->getLinearizationEntity($linearizationname, $release_id, $id, $api_version, $accept_language, $include);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->getLinearizationEntity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **id** | **string**| Numeric part at the end of the URI for an entity | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **include** | **string**| Some property values such as ancestor and decendant lists are not provided in the response by default. However, it is possible              to request them. These properties are ancestor, descendant and diagnosticCriteria. For example, if you set include&#x3D;ancestor, the returned response will               include all ancestor entity URIs for the requested entity.              A comma separated list could be used to request multiple optional property values. e.g: include&#x3D;ancestor,descendant | [optional] |

### Return type

[**\OpenAPI\Client\Model\LinearizationEntity**](../Model/LinearizationEntity.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinearizationResidualEntity()`

```php
getLinearizationResidualEntity($linearizationname, $release_id, $id, $residual, $api_version, $accept_language, $include): \OpenAPI\Client\Model\LinearizationEntity
```

This endpoint return information on a residual linearization entity

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04
$id = 'id_example'; // string | Numeric part at the end of the URI for an entity. For residual categories this number is the same as its parent but the residual categories also have other or unspecified at the end
$residual = 'residual_example'; // string | For residual categories:              - this could be 'other' for other specified residual category              - or 'unspecified' for the unspecified residual category
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$include = 'include_example'; // string | Some property values such as ancestor and decendant lists are not provided in the response by default. However, it is possible              to request them. For example, if you set include=ancestor the returned response will include all ancestor entity URIs for the requested entity.              A comma separated list could be used to request multiple optional property values. (e.g. include=ancestor,descendant

try {
    $result = $apiInstance->getLinearizationResidualEntity($linearizationname, $release_id, $id, $residual, $api_version, $accept_language, $include);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->getLinearizationResidualEntity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04 | |
| **id** | **string**| Numeric part at the end of the URI for an entity. For residual categories this number is the same as its parent but the residual categories also have other or unspecified at the end | |
| **residual** | **string**| For residual categories:              - this could be &#39;other&#39; for other specified residual category              - or &#39;unspecified&#39; for the unspecified residual category | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **include** | **string**| Some property values such as ancestor and decendant lists are not provided in the response by default. However, it is possible              to request them. For example, if you set include&#x3D;ancestor the returned response will include all ancestor entity URIs for the requested entity.              A comma separated list could be used to request multiple optional property values. (e.g. include&#x3D;ancestor,descendant | [optional] |

### Return type

[**\OpenAPI\Client\Model\LinearizationEntity**](../Model/LinearizationEntity.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getReleasesForLinerization()`

```php
getReleasesForLinerization($linearizationname, $api_version, $accept_language): \OpenAPI\Client\Model\MultiVersion
```

This endpoint returns basic information on the linearization such as MMS together with the list of   available releases

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getReleasesForLinerization($linearizationname, $api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->getReleasesForLinerization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

### Return type

[**\OpenAPI\Client\Model\MultiVersion**](../Model/MultiVersion.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `lookup()`

```php
lookup($linearizationname, $release_id, $api_version, $accept_language, $foundation_uri): \OpenAPI\Client\Model\LinearizationEntity
```

This endpoint allows looking up a foundation entity within a linearization and returns where that entity is coded in this linearization.

<br>If the foundation entity is included in the linearization and has a code then that linearization entity is returned.               If the foundation entity in included in the linearization but it is a grouping without a code then the system will return the unspecified               residual category under that grouping.                 <br>If the entity is not included in the linearization then the system checks where that entity is aggregated to and then              returns that entity.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$foundation_uri = 'foundation_uri_example'; // string | The uri of the foundation entity that you'd like to map to this linearization

try {
    $result = $apiInstance->lookup($linearizationname, $release_id, $api_version, $accept_language, $foundation_uri);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->lookup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **foundation_uri** | **string**| The uri of the foundation entity that you&#39;d like to map to this linearization | [optional] |

### Return type

[**\OpenAPI\Client\Model\LinearizationEntity**](../Model/LinearizationEntity.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/ld+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchLinearization()`

```php
searchLinearization($linearizationname, $release_id, $api_version, $accept_language, $q, $subtrees_filter, $subtree_filter_uses_foundation_descendants, $include_keyword_result, $chapter_filter, $use_flexisearch, $flat_results, $highlighting_enabled, $medical_coding_mode, $properties_to_be_searched): \OpenAPI\Client\Model\ISearchResult
```

This endpoint is for searching the linearization (such as MMS). The search can be customized using the parameters as described  Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$q = 'q_example'; // string | Text to be searched. Having the character % at the end will be regarded as a wild card for that word
$subtrees_filter = 'subtrees_filter_example'; // string | Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants
$subtree_filter_uses_foundation_descendants = false; // bool | When a subtree filter is used the search looks at the linearization descendants of the entities in the subtreefilter.              If subtreeFilterUsesFoundationDescendants is set to true, the search looks at the foundation descendants of the entities in the subtreefilter
$include_keyword_result = false; // bool | Optional parameter. Default false.               If set to true, the search result will also include keyword list               - if the last word provided is incomplete, keyword list includes all words that start with the incomplete word (word completion mode)              - if the last word is complete, the keyword list will provide suggested additional words that could be added to the search query. (word suggestion mode)              The behavior can be seen in the 1st column of the ICD-11 Coding Tool search results
$chapter_filter = 'chapter_filter_example'; // string | Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters.              If medicalCodingMode=true, the chapterFilter is set to not include all chapters but chapters 26, V and X
$use_flexisearch = false; // bool | Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you've used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result
$flat_results = true; // bool | Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches
$highlighting_enabled = true; // bool | Optional. Default is true, if set to false the search result highlighting is turned off              and the results don't contain special tags for highlighting where the results are found within the text
$medical_coding_mode = true; // bool | This mode is the default and it should be used when searching the classification for medical coding purposes.               In this mode, the search gives results only from the entities that have a code. The system will search all index terms of an entity.              i.e. titles, synonyms, fully specified term, all terms of other entities that are in the foundation and aggregated into this entity              By default The chapters 26, V and X are not included in the search results
$properties_to_be_searched = 'properties_to_be_searched_example'; // string | The properties to be included in the search. Used only when medicalCodingMode=false.              For example, if you'd like to search the definitions, then you need to set medicalCodingMode=false and propertiesToBeSearched=Definition               The valid values that could be used are: \"Title\", \"FullySpecifiedName\", \"Definition\", \"Exclusion\" and \"IndexTerm\" (if \"IndexTerm\" is used, the search will be performed               on all Titles, Synonyms and FullySpecifiedNames including the ones that are under shoreline (i.e Entities in the foundation but not in MMS. ) In such cases              the results will be shown based on where the match is aggregated into in MMS.              More than one property could be used with \",\" as the separator. In this case the results will include matches from any one of these properties

try {
    $result = $apiInstance->searchLinearization($linearizationname, $release_id, $api_version, $accept_language, $q, $subtrees_filter, $subtree_filter_uses_foundation_descendants, $include_keyword_result, $chapter_filter, $use_flexisearch, $flat_results, $highlighting_enabled, $medical_coding_mode, $properties_to_be_searched);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->searchLinearization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **q** | **string**| Text to be searched. Having the character % at the end will be regarded as a wild card for that word | [optional] |
| **subtrees_filter** | **string**| Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants | [optional] |
| **subtree_filter_uses_foundation_descendants** | **bool**| When a subtree filter is used the search looks at the linearization descendants of the entities in the subtreefilter.              If subtreeFilterUsesFoundationDescendants is set to true, the search looks at the foundation descendants of the entities in the subtreefilter | [optional] [default to false] |
| **include_keyword_result** | **bool**| Optional parameter. Default false.               If set to true, the search result will also include keyword list               - if the last word provided is incomplete, keyword list includes all words that start with the incomplete word (word completion mode)              - if the last word is complete, the keyword list will provide suggested additional words that could be added to the search query. (word suggestion mode)              The behavior can be seen in the 1st column of the ICD-11 Coding Tool search results | [optional] [default to false] |
| **chapter_filter** | **string**| Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters.              If medicalCodingMode&#x3D;true, the chapterFilter is set to not include all chapters but chapters 26, V and X | [optional] |
| **use_flexisearch** | **bool**| Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you&#39;ve used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result | [optional] [default to false] |
| **flat_results** | **bool**| Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches | [optional] [default to true] |
| **highlighting_enabled** | **bool**| Optional. Default is true, if set to false the search result highlighting is turned off              and the results don&#39;t contain special tags for highlighting where the results are found within the text | [optional] [default to true] |
| **medical_coding_mode** | **bool**| This mode is the default and it should be used when searching the classification for medical coding purposes.               In this mode, the search gives results only from the entities that have a code. The system will search all index terms of an entity.              i.e. titles, synonyms, fully specified term, all terms of other entities that are in the foundation and aggregated into this entity              By default The chapters 26, V and X are not included in the search results | [optional] [default to true] |
| **properties_to_be_searched** | **string**| The properties to be included in the search. Used only when medicalCodingMode&#x3D;false.              For example, if you&#39;d like to search the definitions, then you need to set medicalCodingMode&#x3D;false and propertiesToBeSearched&#x3D;Definition               The valid values that could be used are: \&quot;Title\&quot;, \&quot;FullySpecifiedName\&quot;, \&quot;Definition\&quot;, \&quot;Exclusion\&quot; and \&quot;IndexTerm\&quot; (if \&quot;IndexTerm\&quot; is used, the search will be performed               on all Titles, Synonyms and FullySpecifiedNames including the ones that are under shoreline (i.e Entities in the foundation but not in MMS. ) In such cases              the results will be shown based on where the match is aggregated into in MMS.              More than one property could be used with \&quot;,\&quot; as the separator. In this case the results will include matches from any one of these properties | [optional] |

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

## `searchLinearization_0()`

```php
searchLinearization_0($linearizationname, $release_id, $api_version, $accept_language, $q, $subtrees_filter, $subtree_filter_uses_foundation_descendants, $include_keyword_result, $chapter_filter, $use_flexisearch, $flat_results, $highlighting_enabled, $medical_coding_mode, $properties_to_be_searched): \OpenAPI\Client\Model\ISearchResult
```

This endpoint is for searching the linearization (such as MMS). The search can be customized using the parameters as described  Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$linearizationname = 'linearizationname_example'; // string | Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics
$release_id = 'release_id_example'; // string | The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$q = 'q_example'; // string | Text to be searched. Having the character % at the end will be regarded as a wild card for that word
$subtrees_filter = 'subtrees_filter_example'; // string | Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants
$subtree_filter_uses_foundation_descendants = false; // bool | When a subtree filter is used the search looks at the linearization descendants of the entities in the subtreefilter.              If subtreeFilterUsesFoundationDescendants is set to true, the search looks at the foundation descendants of the entities in the subtreefilter
$include_keyword_result = false; // bool | Optional parameter. Default false.               If set to true, the search result will also include keyword list               - if the last word provided is incomplete, keyword list includes all words that start with the incomplete word (word completion mode)              - if the last word is complete, the keyword list will provide suggested additional words that could be added to the search query. (word suggestion mode)              The behavior can be seen in the 1st column of the ICD-11 Coding Tool search results
$chapter_filter = 'chapter_filter_example'; // string | Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters.              If medicalCodingMode=true, the chapterFilter is set to not include all chapters but chapters 26, V and X
$use_flexisearch = false; // bool | Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you've used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result
$flat_results = true; // bool | Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches
$highlighting_enabled = true; // bool | Optional. Default is true, if set to false the search result highlighting is turned off              and the results don't contain special tags for highlighting where the results are found within the text
$medical_coding_mode = true; // bool | This mode is the default and it should be used when searching the classification for medical coding purposes.               In this mode, the search gives results only from the entities that have a code. The system will search all index terms of an entity.              i.e. titles, synonyms, fully specified term, all terms of other entities that are in the foundation and aggregated into this entity              By default The chapters 26, V and X are not included in the search results
$properties_to_be_searched = 'properties_to_be_searched_example'; // string | The properties to be included in the search. Used only when medicalCodingMode=false.              For example, if you'd like to search the definitions, then you need to set medicalCodingMode=false and propertiesToBeSearched=Definition               The valid values that could be used are: \"Title\", \"FullySpecifiedName\", \"Definition\", \"Exclusion\" and \"IndexTerm\" (if \"IndexTerm\" is used, the search will be performed               on all Titles, Synonyms and FullySpecifiedNames including the ones that are under shoreline (i.e Entities in the foundation but not in MMS. ) In such cases              the results will be shown based on where the match is aggregated into in MMS.              More than one property could be used with \",\" as the separator. In this case the results will include matches from any one of these properties

try {
    $result = $apiInstance->searchLinearization_0($linearizationname, $release_id, $api_version, $accept_language, $q, $subtrees_filter, $subtree_filter_uses_foundation_descendants, $include_keyword_result, $chapter_filter, $use_flexisearch, $flat_results, $highlighting_enabled, $medical_coding_mode, $properties_to_be_searched);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->searchLinearization_0: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **linearizationname** | **string**| Short name for the linearization. e.g. mms for ICD Mortality and Morbidity Statistics | |
| **release_id** | **string**| The id for the release. This is generally formatted like this: 2019-04. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **q** | **string**| Text to be searched. Having the character % at the end will be regarded as a wild card for that word | [optional] |
| **subtrees_filter** | **string**| Optional parameter. Comma separated list of URIs. If provided, the search will be performed on the entities provided and their descendants | [optional] |
| **subtree_filter_uses_foundation_descendants** | **bool**| When a subtree filter is used the search looks at the linearization descendants of the entities in the subtreefilter.              If subtreeFilterUsesFoundationDescendants is set to true, the search looks at the foundation descendants of the entities in the subtreefilter | [optional] [default to false] |
| **include_keyword_result** | **bool**| Optional parameter. Default false.               If set to true, the search result will also include keyword list               - if the last word provided is incomplete, keyword list includes all words that start with the incomplete word (word completion mode)              - if the last word is complete, the keyword list will provide suggested additional words that could be added to the search query. (word suggestion mode)              The behavior can be seen in the 1st column of the ICD-11 Coding Tool search results | [optional] [default to false] |
| **chapter_filter** | **string**| Optional, comma or semicolon separated list of chapter codes eg:01;02;21 When provided, the search will be performed only on these chapters.              If medicalCodingMode&#x3D;true, the chapterFilter is set to not include all chapters but chapters 26, V and X | [optional] |
| **use_flexisearch** | **bool**| Changes the search mode to flexible search.              - In the regular search mode, the Coding Tool will only give you results that contain all of the words that you&#39;ve used in your search. It accepts different variants or               synonyms of the words but essentially it searches for a result that contains all components of your search. Whereas in flexible search mode, the results do not have to               contain all of the words that are typed. It would still try to find the best matching phrase but there may be words in your search that are not matched at all              - It is recommended to use flexible search only when regular search does not provide a result | [optional] [default to false] |
| **flat_results** | **bool**| Optional parameter. Default value false. If set to true the search result entities are provided in a nested data structure              representing the ICD-11 hierarchy. Otherwise they are listed as flat list of matches | [optional] [default to true] |
| **highlighting_enabled** | **bool**| Optional. Default is true, if set to false the search result highlighting is turned off              and the results don&#39;t contain special tags for highlighting where the results are found within the text | [optional] [default to true] |
| **medical_coding_mode** | **bool**| This mode is the default and it should be used when searching the classification for medical coding purposes.               In this mode, the search gives results only from the entities that have a code. The system will search all index terms of an entity.              i.e. titles, synonyms, fully specified term, all terms of other entities that are in the foundation and aggregated into this entity              By default The chapters 26, V and X are not included in the search results | [optional] [default to true] |
| **properties_to_be_searched** | **string**| The properties to be included in the search. Used only when medicalCodingMode&#x3D;false.              For example, if you&#39;d like to search the definitions, then you need to set medicalCodingMode&#x3D;false and propertiesToBeSearched&#x3D;Definition               The valid values that could be used are: \&quot;Title\&quot;, \&quot;FullySpecifiedName\&quot;, \&quot;Definition\&quot;, \&quot;Exclusion\&quot; and \&quot;IndexTerm\&quot; (if \&quot;IndexTerm\&quot; is used, the search will be performed               on all Titles, Synonyms and FullySpecifiedNames including the ones that are under shoreline (i.e Entities in the foundation but not in MMS. ) In such cases              the results will be shown based on where the match is aggregated into in MMS.              More than one property could be used with \&quot;,\&quot; as the separator. In this case the results will include matches from any one of these properties | [optional] |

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

## `underlyingCauseOfDeathDetection()`

```php
underlyingCauseOfDeathDetection($release_id, $api_version, $accept_language, $body): \OpenAPI\Client\Model\UnderlyingCauseOfDeath
```

Underlying cause of death detection using the rules of the Doris system (https://icd.who.int/doris)   The structure of the posted death certificate could be found at https://icd.who.int/docs/doris/en/json-format

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$release_id = 'release_id_example'; // string
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$body = NULL; // mixed

try {
    $result = $apiInstance->underlyingCauseOfDeathDetection($release_id, $api_version, $accept_language, $body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->underlyingCauseOfDeathDetection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **release_id** | **string**|  | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **body** | **mixed**|  | [optional] |

### Return type

[**\OpenAPI\Client\Model\UnderlyingCauseOfDeath**](../Model/UnderlyingCauseOfDeath.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `underlyingCauseOfDeathDetection1()`

```php
underlyingCauseOfDeathDetection1($release_id, $api_version, $accept_language, $sex, $estimated_age, $date_birth, $date_death, $cause_of_death_code_a, $cause_of_death_code_b, $cause_of_death_code_c, $cause_of_death_code_d, $cause_of_death_code_e, $cause_of_death_uri_a, $cause_of_death_uri_b, $cause_of_death_uri_c, $cause_of_death_uri_d, $cause_of_death_uri_e, $cause_of_death_code_part2, $cause_of_death_uri_part2, $interval_a, $interval_b, $interval_c, $interval_d, $interval_e, $surgery_was_performed, $surgery_date, $surgery_reason, $autopsy_was_requested, $autopsy_findings, $manner_of_death, $manner_of_death_date_of_external_cause_or_poisoning, $manner_of_death_description_external_cause, $manner_of_death_place_of_occurance_external_cause, $fetal_or_infant_death_multiple_pregnancy, $fetal_or_infant_death_stillborn, $fetal_or_infant_death_death_within24h, $fetal_or_infant_death_birth_weight, $fetal_or_infant_death_pregnancy_weeks, $fetal_or_infant_death_age_mother, $fetal_or_infant_death_perinatal_description, $maternal_death_was_pregnant, $maternal_death_time_from_pregnancy, $maternal_death_pregnancy_contribute): \OpenAPI\Client\Model\UnderlyingCauseOfDeath
```

Underlying cause of death detection using the rules of the Doris system (https://icd.who.int/doris)     The fields provided are fields of a standard death certificate. You don't need to provide causeOfDeathUri fields if you provide causeOfDeathCode fields or vice versa

<strong>IMPORTANT! This endpoint is pre-release.</strong> The results may have issues and the API may change in the next releases.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\LinearizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$release_id = 'release_id_example'; // string | The id for the ICD release. This is generally formatted like this: 2025-01. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.
$sex = 56; // int | 1:Male, 2:Female, 9:Unknown
$estimated_age = 'estimated_age_example'; // string | Provided in ISO_8601 format https://en.wikipedia.org/wiki/ISO_8601#Durations.              E.g. P10YD 10 years, P9M 9 months, P5D 5 days, PT10H 10 hours, PT10M 10 minutes
$date_birth = ''; // string | The date field used in the certificate is using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime)
$date_death = ''; // string | The date field used in the certificate is using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime)
$cause_of_death_code_a = 'cause_of_death_code_a_example'; // string | Cause field A. Classification codes comma separated. Post coordinated codes can be used
$cause_of_death_code_b = 'cause_of_death_code_b_example'; // string | Cause field B. Classification codes comma separated. Post coordinated codes can be used
$cause_of_death_code_c = 'cause_of_death_code_c_example'; // string | Cause field C. Classification codes comma separated. Post coordinated codes can be used
$cause_of_death_code_d = 'cause_of_death_code_d_example'; // string | Cause field D. Classification codes comma separated. Post coordinated codes can be used
$cause_of_death_code_e = 'cause_of_death_code_e_example'; // string | Cause field E. Classification codes comma separated. Post coordinated codes can be used
$cause_of_death_uri_a = 'cause_of_death_uri_a_example'; // string | Cause field A. Classification URIs comma separated. Post coordinated URI strings can be used
$cause_of_death_uri_b = 'cause_of_death_uri_b_example'; // string | Cause field B. Classification URIs comma separated. Post coordinated URI strings can be used
$cause_of_death_uri_c = 'cause_of_death_uri_c_example'; // string | Cause field C. Classification URIs comma separated. Post coordinated URI strings can be used
$cause_of_death_uri_d = 'cause_of_death_uri_d_example'; // string | Cause field D. Classification URIs comma separated. Post coordinated URI strings can be used
$cause_of_death_uri_e = 'cause_of_death_uri_e_example'; // string | Cause field E. Classification URIs comma separated. Post coordinated URI strings can be used
$cause_of_death_code_part2 = 'cause_of_death_code_part2_example'; // string | Cause field Part2. Classification codes comma separated. Post coordinated codes can be used
$cause_of_death_uri_part2 = 'cause_of_death_uri_part2_example'; // string | Cause field Part2. Classification URIs comma separated. Post coordinated URI strings can be used
$interval_a = 'interval_a_example'; // string | Time interval from onset to death for Field A.  Provided in ISO_8601 format https://en.wikipedia.org/wiki/ISO_8601#Durations.              E.g. P10YD 10 years, P9M 9 months, P5D 5 days, PT10H 10 hours, PT10M 10 minutes
$interval_b = 'interval_b_example'; // string | Time interval from onset to death for Field B. Format same as IntervalA
$interval_c = 'interval_c_example'; // string | Time interval from onset to death for Field C. Format same as IntervalA
$interval_d = 'interval_d_example'; // string | Time interval from onset to death for Field D. Format same as IntervalA
$interval_e = 'interval_e_example'; // string | Time interval from onset to death for Field E. Format same as IntervalA
$surgery_was_performed = 56; // int | 0: No, 1: Yes - 9: Unknown
$surgery_date = 'surgery_date_example'; // string | Surgery date using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime)
$surgery_reason = 'surgery_reason_example'; // string | Reason for surgery
$autopsy_was_requested = 56; // int | 0: No, 1: Yes, 9: Unknown
$autopsy_findings = 56; // int | 0: No, 1: Yes, 9: Unknown
$manner_of_death = 56; // int | 0: Disease, 1: Accident, 2: Intentional self harm, 3: Assault, 4: Legal intervention, 5: War, 6: Could not be determined, 7: Pending investigation, 9: Unknown
$manner_of_death_date_of_external_cause_or_poisoning = 'manner_of_death_date_of_external_cause_or_poisoning_example'; // string | Date of external cause or poisoning using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime)
$manner_of_death_description_external_cause = 'manner_of_death_description_external_cause_example'; // string | Description external cause
$manner_of_death_place_of_occurance_external_cause = 56; // int | 0: At home, 1: Residential institution, 2: School, other institution, public administration area, 3: Sports and athletics area, 4: Street and highway, 5: Trade and service area, 6: Industrial and construction area, 7: Farm, 8: Other place, 9: Unknown
$fetal_or_infant_death_multiple_pregnancy = 56; // int | 0: No, 1: Yes, 9: Unknown
$fetal_or_infant_death_stillborn = 56; // int | 0: No, 1: Yes, 9: Unknown
$fetal_or_infant_death_death_within24h = 56; // int | If death within 24h specify number of hours survived.
$fetal_or_infant_death_birth_weight = 56; // int | Birth weight (in grams).
$fetal_or_infant_death_pregnancy_weeks = 56; // int | Number of completed weeks of pregnancy.
$fetal_or_infant_death_age_mother = 56; // int | Age of mother (years).
$fetal_or_infant_death_perinatal_description = 'fetal_or_infant_death_perinatal_description_example'; // string | If death was perinatal, please state condition of mother that affected the fetus and newborn.
$maternal_death_was_pregnant = 56; // int | For women, was the deceased pregnant  0: No, 1: Yes, - 9: Unknown
$maternal_death_time_from_pregnancy = 56; // int | 0: \"At time of death\", - 1: \"Within 42 days before the death\", - 2: \"Between 43 days up to 1 year before death\", - 3: \"One year or more before death\", - 9: Unknown
$maternal_death_pregnancy_contribute = 56; // int | Did pregnancy contribute to death   0: No, 1: Yes, - 9: Unknown

try {
    $result = $apiInstance->underlyingCauseOfDeathDetection1($release_id, $api_version, $accept_language, $sex, $estimated_age, $date_birth, $date_death, $cause_of_death_code_a, $cause_of_death_code_b, $cause_of_death_code_c, $cause_of_death_code_d, $cause_of_death_code_e, $cause_of_death_uri_a, $cause_of_death_uri_b, $cause_of_death_uri_c, $cause_of_death_uri_d, $cause_of_death_uri_e, $cause_of_death_code_part2, $cause_of_death_uri_part2, $interval_a, $interval_b, $interval_c, $interval_d, $interval_e, $surgery_was_performed, $surgery_date, $surgery_reason, $autopsy_was_requested, $autopsy_findings, $manner_of_death, $manner_of_death_date_of_external_cause_or_poisoning, $manner_of_death_description_external_cause, $manner_of_death_place_of_occurance_external_cause, $fetal_or_infant_death_multiple_pregnancy, $fetal_or_infant_death_stillborn, $fetal_or_infant_death_death_within24h, $fetal_or_infant_death_birth_weight, $fetal_or_infant_death_pregnancy_weeks, $fetal_or_infant_death_age_mother, $fetal_or_infant_death_perinatal_description, $maternal_death_was_pregnant, $maternal_death_time_from_pregnancy, $maternal_death_pregnancy_contribute);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LinearizationApi->underlyingCauseOfDeathDetection1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **release_id** | **string**| The id for the ICD release. This is generally formatted like this: 2025-01. All releases are listed at https://icd.who.int/docs/icd-api/SupportedClassifications | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |
| **sex** | **int**| 1:Male, 2:Female, 9:Unknown | [optional] |
| **estimated_age** | **string**| Provided in ISO_8601 format https://en.wikipedia.org/wiki/ISO_8601#Durations.              E.g. P10YD 10 years, P9M 9 months, P5D 5 days, PT10H 10 hours, PT10M 10 minutes | [optional] |
| **date_birth** | **string**| The date field used in the certificate is using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime) | [optional] [default to &#39;&#39;] |
| **date_death** | **string**| The date field used in the certificate is using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime) | [optional] [default to &#39;&#39;] |
| **cause_of_death_code_a** | **string**| Cause field A. Classification codes comma separated. Post coordinated codes can be used | [optional] |
| **cause_of_death_code_b** | **string**| Cause field B. Classification codes comma separated. Post coordinated codes can be used | [optional] |
| **cause_of_death_code_c** | **string**| Cause field C. Classification codes comma separated. Post coordinated codes can be used | [optional] |
| **cause_of_death_code_d** | **string**| Cause field D. Classification codes comma separated. Post coordinated codes can be used | [optional] |
| **cause_of_death_code_e** | **string**| Cause field E. Classification codes comma separated. Post coordinated codes can be used | [optional] |
| **cause_of_death_uri_a** | **string**| Cause field A. Classification URIs comma separated. Post coordinated URI strings can be used | [optional] |
| **cause_of_death_uri_b** | **string**| Cause field B. Classification URIs comma separated. Post coordinated URI strings can be used | [optional] |
| **cause_of_death_uri_c** | **string**| Cause field C. Classification URIs comma separated. Post coordinated URI strings can be used | [optional] |
| **cause_of_death_uri_d** | **string**| Cause field D. Classification URIs comma separated. Post coordinated URI strings can be used | [optional] |
| **cause_of_death_uri_e** | **string**| Cause field E. Classification URIs comma separated. Post coordinated URI strings can be used | [optional] |
| **cause_of_death_code_part2** | **string**| Cause field Part2. Classification codes comma separated. Post coordinated codes can be used | [optional] |
| **cause_of_death_uri_part2** | **string**| Cause field Part2. Classification URIs comma separated. Post coordinated URI strings can be used | [optional] |
| **interval_a** | **string**| Time interval from onset to death for Field A.  Provided in ISO_8601 format https://en.wikipedia.org/wiki/ISO_8601#Durations.              E.g. P10YD 10 years, P9M 9 months, P5D 5 days, PT10H 10 hours, PT10M 10 minutes | [optional] |
| **interval_b** | **string**| Time interval from onset to death for Field B. Format same as IntervalA | [optional] |
| **interval_c** | **string**| Time interval from onset to death for Field C. Format same as IntervalA | [optional] |
| **interval_d** | **string**| Time interval from onset to death for Field D. Format same as IntervalA | [optional] |
| **interval_e** | **string**| Time interval from onset to death for Field E. Format same as IntervalA | [optional] |
| **surgery_was_performed** | **int**| 0: No, 1: Yes - 9: Unknown | [optional] |
| **surgery_date** | **string**| Surgery date using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime) | [optional] |
| **surgery_reason** | **string**| Reason for surgery | [optional] |
| **autopsy_was_requested** | **int**| 0: No, 1: Yes, 9: Unknown | [optional] |
| **autopsy_findings** | **int**| 0: No, 1: Yes, 9: Unknown | [optional] |
| **manner_of_death** | **int**| 0: Disease, 1: Accident, 2: Intentional self harm, 3: Assault, 4: Legal intervention, 5: War, 6: Could not be determined, 7: Pending investigation, 9: Unknown | [optional] |
| **manner_of_death_date_of_external_cause_or_poisoning** | **string**| Date of external cause or poisoning using the format defined in the W3C (https://www.w3.org/TR/NOTE-datetime) | [optional] |
| **manner_of_death_description_external_cause** | **string**| Description external cause | [optional] |
| **manner_of_death_place_of_occurance_external_cause** | **int**| 0: At home, 1: Residential institution, 2: School, other institution, public administration area, 3: Sports and athletics area, 4: Street and highway, 5: Trade and service area, 6: Industrial and construction area, 7: Farm, 8: Other place, 9: Unknown | [optional] |
| **fetal_or_infant_death_multiple_pregnancy** | **int**| 0: No, 1: Yes, 9: Unknown | [optional] |
| **fetal_or_infant_death_stillborn** | **int**| 0: No, 1: Yes, 9: Unknown | [optional] |
| **fetal_or_infant_death_death_within24h** | **int**| If death within 24h specify number of hours survived. | [optional] |
| **fetal_or_infant_death_birth_weight** | **int**| Birth weight (in grams). | [optional] |
| **fetal_or_infant_death_pregnancy_weeks** | **int**| Number of completed weeks of pregnancy. | [optional] |
| **fetal_or_infant_death_age_mother** | **int**| Age of mother (years). | [optional] |
| **fetal_or_infant_death_perinatal_description** | **string**| If death was perinatal, please state condition of mother that affected the fetus and newborn. | [optional] |
| **maternal_death_was_pregnant** | **int**| For women, was the deceased pregnant  0: No, 1: Yes, - 9: Unknown | [optional] |
| **maternal_death_time_from_pregnancy** | **int**| 0: \&quot;At time of death\&quot;, - 1: \&quot;Within 42 days before the death\&quot;, - 2: \&quot;Between 43 days up to 1 year before death\&quot;, - 3: \&quot;One year or more before death\&quot;, - 9: Unknown | [optional] |
| **maternal_death_pregnancy_contribute** | **int**| Did pregnancy contribute to death   0: No, 1: Yes, - 9: Unknown | [optional] |

### Return type

[**\OpenAPI\Client\Model\UnderlyingCauseOfDeath**](../Model/UnderlyingCauseOfDeath.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
