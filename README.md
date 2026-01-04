# OpenAPIClient-php


<p>
ICD-API is a REST API that allows programmatic access to the International Classification of Diseases (ICD).
</p><p>
For most users that require accessing the ICD-11 statistical classification with codes, you need to use the <b>Linearization</b> endpoints with the linearizationId set to <b>mms</b>
</p><p>
<b>Foundation</b> endpoints provide information on the Foundation Component of ICD-11. 
</p><p>
<b>ICD10</b> endpoints serves ICD-10 releases. Please note that functionality on the ICD-10 endpoints are limited. (i.e. the search is not provided)
</p><p>
For more information on the API please see the <a href=\"https://icd.who.int/icdapi\">ICD-API home page </a>
</p>



## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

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

## API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*FoundationApi* | [**autoCodeFoundation**](docs/Api/FoundationApi.md#autocodefoundation) | **GET** /icd/entity/autocode | Provides the best matching classification entity (its code and URI) for the provided diagnostic text. see AutoCodingSearchResult  schema for information on the response.
*FoundationApi* | [**getFoundation**](docs/Api/FoundationApi.md#getfoundation) | **GET** /icd/entity | This endpoint returns basic information on the latest release of the ICD-11 Foundation together with the top level Foundation entities.
*FoundationApi* | [**getFoundationEntity**](docs/Api/FoundationApi.md#getfoundationentity) | **GET** /icd/entity/{id} | This endpoint provides you information on a specific ICD-11 foundation entity
*FoundationApi* | [**searchFoundation**](docs/Api/FoundationApi.md#searchfoundation) | **GET** /icd/entity/search | This endpoint is for searching the foundation component of the ICD-11. The search can be customized using the parameters as described. Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K
*FoundationApi* | [**searchFoundation_0**](docs/Api/FoundationApi.md#searchfoundation_0) | **POST** /icd/entity/search | This endpoint is for searching the foundation component of the ICD-11. The search can be customized using the parameters as described. Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K
*ICD10Api* | [**getAvailableReleasesForICD10Entity**](docs/Api/ICD10Api.md#getavailablereleasesforicd10entity) | **GET** /icd/release/10/{code} | Lists the available ICD-10 releases for the requested category
*ICD10Api* | [**getICD10Entity**](docs/Api/ICD10Api.md#geticd10entity) | **GET** /icd/release/10/{releaseId}/{code} | This endpoint returns  information on the category together with its children categories
*ICD10Api* | [**getICD10Release**](docs/Api/ICD10Api.md#geticd10release) | **GET** /icd/release/10/{releaseId} | This endpoint returns basic information on the released version of ICD-10 together with the chapters in it
*ICD10Api* | [**getICD10Releases**](docs/Api/ICD10Api.md#geticd10releases) | **GET** /icd/release/10 | Lists the available ICD-10 releases
*LinearizationApi* | [**autoCode**](docs/Api/LinearizationApi.md#autocode) | **GET** /icd/release/11/{releaseId}/{linearizationname}/autocode | Provides the best matching classification classification entity (its code, linearization URI, foundation URI and other related information) for the provided search text.   see AutoCodingSearchResult schema for information on the response.
*LinearizationApi* | [**describe**](docs/Api/LinearizationApi.md#describe) | **GET** /icd/release/11/{releaseId}/{linearizationname}/describe | This endpoint provides information on a given code, uri or combination of them.   For postcoordinated code combinations, it provides  more information on the code combination such as which axes are   used and what values do they have. If the input is a code string such as 1A00&amp;XN62R than it should be provided at the code paramter.  If the input is a uri string such as http://id.who.int/icd/... then it should be provided at the uri parameter.  The uri parameter accepts both foundation or linearization uris.  During the process, if the postcoordination combination has an equivalent precoordinated entity, the system will return the information on the precoordinated entity.
*LinearizationApi* | [**getAvailableReleasesForLinearizationEntity**](docs/Api/LinearizationApi.md#getavailablereleasesforlinearizationentity) | **GET** /icd/release/11/{linearizationname}/{id} | This endpoint returns lists the URIs of the entity in the available releases
*LinearizationApi* | [**getAvailableReleasesForLinearizationResidualEntity**](docs/Api/LinearizationApi.md#getavailablereleasesforlinearizationresidualentity) | **GET** /icd/release/11/{linearizationname}/{id}/{residual} | This endpoint returns the list of the URIs of the residual entity in the available releases.
*LinearizationApi* | [**getCodeInfo**](docs/Api/LinearizationApi.md#getcodeinfo) | **GET** /icd/release/11/{releaseId}/{linearizationname}/codeinfo/{code} | This endpoint allows looking up an entity from its code. For postcoordinated code combinations, it provides   more information on the code combination such as which axes are used and what values do they have
*LinearizationApi* | [**getLinearization**](docs/Api/LinearizationApi.md#getlinearization) | **GET** /icd/release/11/{releaseId}/{linearizationname} | This endpoint returns basic information on the released linearization (such as MMS) together with the chapters in it
*LinearizationApi* | [**getLinearizationEntity**](docs/Api/LinearizationApi.md#getlinearizationentity) | **GET** /icd/release/11/{releaseId}/{linearizationname}/{id} | This endpoint return information on a linearization entity
*LinearizationApi* | [**getLinearizationResidualEntity**](docs/Api/LinearizationApi.md#getlinearizationresidualentity) | **GET** /icd/release/11/{releaseId}/{linearizationname}/{id}/{residual} | This endpoint return information on a residual linearization entity
*LinearizationApi* | [**getReleasesForLinerization**](docs/Api/LinearizationApi.md#getreleasesforlinerization) | **GET** /icd/release/11/{linearizationname} | This endpoint returns basic information on the linearization such as MMS together with the list of   available releases
*LinearizationApi* | [**lookup**](docs/Api/LinearizationApi.md#lookup) | **GET** /icd/release/11/{releaseId}/{linearizationname}/lookup | This endpoint allows looking up a foundation entity within a linearization and returns where that entity is coded in this linearization.
*LinearizationApi* | [**searchLinearization**](docs/Api/LinearizationApi.md#searchlinearization) | **GET** /icd/release/11/{releaseId}/{linearizationname}/search | This endpoint is for searching the linearization (such as MMS). The search can be customized using the parameters as described  Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K
*LinearizationApi* | [**searchLinearization_0**](docs/Api/LinearizationApi.md#searchlinearization_0) | **POST** /icd/release/11/{releaseId}/{linearizationname}/search | This endpoint is for searching the linearization (such as MMS). The search can be customized using the parameters as described  Search endpoint accepts both GET and POST requests. If the size of the request is too large, you may need to use POST  as HTTP GET has a size limit of 2K
*LinearizationApi* | [**underlyingCauseOfDeathDetection**](docs/Api/LinearizationApi.md#underlyingcauseofdeathdetection) | **POST** /icd/release/11/{releaseId}/doris | Underlying cause of death detection using the rules of the Doris system (https://icd.who.int/doris)   The structure of the posted death certificate could be found at https://icd.who.int/docs/doris/en/json-format
*LinearizationApi* | [**underlyingCauseOfDeathDetection1**](docs/Api/LinearizationApi.md#underlyingcauseofdeathdetection1) | **GET** /icd/release/11/{releaseId}/doris | Underlying cause of death detection using the rules of the Doris system (https://icd.who.int/doris)     The fields provided are fields of a standard death certificate. You don&#39;t need to provide causeOfDeathUri fields if you provide causeOfDeathCode fields or vice versa

## Models

- [AutoCodingSearchResult](docs/Model/AutoCodingSearchResult.md)
- [CodeInfo](docs/Model/CodeInfo.md)
- [EntityTypeEnum](docs/Model/EntityTypeEnum.md)
- [FoundationEntity](docs/Model/FoundationEntity.md)
- [GuessTypeEnum](docs/Model/GuessTypeEnum.md)
- [GuessWord](docs/Model/GuessWord.md)
- [ICD10Entity](docs/Model/ICD10Entity.md)
- [ISearchResult](docs/Model/ISearchResult.md)
- [ISimpleEntity](docs/Model/ISimpleEntity.md)
- [ISimplePropertyValue](docs/Model/ISimplePropertyValue.md)
- [LanguageSpecificText](docs/Model/LanguageSpecificText.md)
- [LinearizationEntity](docs/Model/LinearizationEntity.md)
- [MatchLevelEnum](docs/Model/MatchLevelEnum.md)
- [MultiVersion](docs/Model/MultiVersion.md)
- [PostcoordinationAvailabilityEnum](docs/Model/PostcoordinationAvailabilityEnum.md)
- [PostcoordinationScaleInfo](docs/Model/PostcoordinationScaleInfo.md)
- [PostcoordinationSet](docs/Model/PostcoordinationSet.md)
- [PostcoordinationValue](docs/Model/PostcoordinationValue.md)
- [PropertyValueTypeEnum](docs/Model/PropertyValueTypeEnum.md)
- [Term](docs/Model/Term.md)
- [TopLevel](docs/Model/TopLevel.md)
- [UnderlyingCauseOfDeath](docs/Model/UnderlyingCauseOfDeath.md)

## Authorization

Authentication schemes defined for the API:
### oauth2

- **Type**: `OAuth`
- **Flow**: `application`
- **Authorization URL**: ``
- **Scopes**: 
    - **icdapi_access**: 

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `v2.5.0`
    - Generator version: `7.18.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
