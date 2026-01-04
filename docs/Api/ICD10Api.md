# OpenAPI\Client\ICD10Api



All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAvailableReleasesForICD10Entity()**](ICD10Api.md#getAvailableReleasesForICD10Entity) | **GET** /icd/release/10/{code} | Lists the available ICD-10 releases for the requested category |
| [**getICD10Entity()**](ICD10Api.md#getICD10Entity) | **GET** /icd/release/10/{releaseId}/{code} | This endpoint returns  information on the category together with its children categories |
| [**getICD10Release()**](ICD10Api.md#getICD10Release) | **GET** /icd/release/10/{releaseId} | This endpoint returns basic information on the released version of ICD-10 together with the chapters in it |
| [**getICD10Releases()**](ICD10Api.md#getICD10Releases) | **GET** /icd/release/10 | Lists the available ICD-10 releases |


## `getAvailableReleasesForICD10Entity()`

```php
getAvailableReleasesForICD10Entity($code, $api_version, $accept_language): \OpenAPI\Client\Model\MultiVersion
```

Lists the available ICD-10 releases for the requested category

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ICD10Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$code = 'code_example'; // string | ICD-10 category code. For blocks the code range
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getAvailableReleasesForICD10Entity($code, $api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ICD10Api->getAvailableReleasesForICD10Entity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**| ICD-10 category code. For blocks the code range | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

### Return type

[**\OpenAPI\Client\Model\MultiVersion**](../Model/MultiVersion.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getICD10Entity()`

```php
getICD10Entity($release_id, $code, $api_version, $accept_language): \OpenAPI\Client\Model\ICD10Entity
```

This endpoint returns  information on the category together with its children categories

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ICD10Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$release_id = 'release_id_example'; // string | The id for the release. For ICD-10, this is generally the year e.g. 2016
$code = 'code_example'; // string | ICD-10 category code. For blocks the code range
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getICD10Entity($release_id, $code, $api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ICD10Api->getICD10Entity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **release_id** | **string**| The id for the release. For ICD-10, this is generally the year e.g. 2016 | |
| **code** | **string**| ICD-10 category code. For blocks the code range | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

### Return type

[**\OpenAPI\Client\Model\ICD10Entity**](../Model/ICD10Entity.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getICD10Release()`

```php
getICD10Release($release_id, $api_version, $accept_language): \OpenAPI\Client\Model\TopLevel
```

This endpoint returns basic information on the released version of ICD-10 together with the chapters in it

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ICD10Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$release_id = 'release_id_example'; // string | The id for the release. For ICD-10, this is generally the year e.g. 2016
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getICD10Release($release_id, $api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ICD10Api->getICD10Release: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **release_id** | **string**| The id for the release. For ICD-10, this is generally the year e.g. 2016 | |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

### Return type

[**\OpenAPI\Client\Model\TopLevel**](../Model/TopLevel.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getICD10Releases()`

```php
getICD10Releases($api_version, $accept_language): \OpenAPI\Client\Model\MultiVersion
```

Lists the available ICD-10 releases

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ICD10Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$api_version = 'api_version_example'; // string | Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API
$accept_language = 'accept_language_example'; // string | ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc.

try {
    $result = $apiInstance->getICD10Releases($api_version, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ICD10Api->getICD10Releases: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **api_version** | **string**| Version of the API. Values are like v1,v2.  For example, if you provide value v2, the API will respond in the format of the version 2 of the API | |
| **accept_language** | **string**| ICD-API is multi-lingual. By changing this header, you may make the API respond in different languages Languages will be available as the translations of ICD-11 completes.  The values are language codes such as en, es, zh, etc. | |

### Return type

[**\OpenAPI\Client\Model\MultiVersion**](../Model/MultiVersion.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
