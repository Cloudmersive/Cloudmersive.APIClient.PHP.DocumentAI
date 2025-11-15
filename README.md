# cloudmersive_documentai_api_client
Use next-generation AI to extract data, fields, insights and text from documents. Instantly.

[Cloudmersive Document AI API](https://cloudmersive.com/document-ai-api) provides advanced field and data extraction capabilities.

- API version: v1
- Package version: 3.2.0


## Requirements

PHP 5.5 and later

## Installation & Usage
### Composer

To install the bindings via [Composer](http://getcomposer.org/), add the following to `composer.json`:

```
{
  "repositories": [
    {
      "type": "git",
      "url": "https://github.com/cloudmersive/cloudmersive_documentai_api_client.git"
    }
  ],
  "require": {
    "cloudmersive/cloudmersive_documentai_api_client": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
    require_once('/path/to/cloudmersive_documentai_api_client/vendor/autoload.php');
```

## Tests

To run the unit tests:

```
composer install
./vendor/bin/phpunit
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure API key authorization: Apikey
$config = Swagger\Client\Configuration::getDefaultConfiguration()->setApiKey('Apikey', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Swagger\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Apikey', 'Bearer');

$apiInstance = new Swagger\Client\Api\AnalyzeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$body = new \Swagger\Client\Model\DocumentPolicyRequest(); // \Swagger\Client\Model\DocumentPolicyRequest | Input request, including document and policy rules

try {
    $result = $apiInstance->applyRules($body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyzeApi->applyRules: ', $e->getMessage(), PHP_EOL;
}

?>
```

## Documentation for API Endpoints

All URIs are relative to *https://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AnalyzeApi* | [**applyRules**](docs/Api/AnalyzeApi.md#applyrules) | **POST** /document-ai/document/analyze/enforce-policy | Enforce Policies to a Document to allow or block it using Advanced AI
*ExtractApi* | [**extractAllFieldsAndTables**](docs/Api/ExtractApi.md#extractallfieldsandtables) | **POST** /document-ai/document/extract/all | Extract All Fields and Tables of Data from a Document using AI
*ExtractApi* | [**extractBarcodes**](docs/Api/ExtractApi.md#extractbarcodes) | **POST** /document-ai/document/extract/barcodes | Extract Barcodes of from a Document using AI
*ExtractApi* | [**extractClassification**](docs/Api/ExtractApi.md#extractclassification) | **POST** /document-ai/document/extract/classify | Extract Classification or Category from a Document using AI
*ExtractApi* | [**extractClassificationAdvanced**](docs/Api/ExtractApi.md#extractclassificationadvanced) | **POST** /document-ai/document/extract/classify/advanced | Extract Classification or Category from a Document using Advanced AI
*ExtractApi* | [**extractFields**](docs/Api/ExtractApi.md#extractfields) | **POST** /document-ai/document/extract/fields | Extract Field Values from a Document using AI
*ExtractApi* | [**extractFieldsAdvanced**](docs/Api/ExtractApi.md#extractfieldsadvanced) | **POST** /document-ai/document/extract/fields/advanced | Extract Field Values from a Document using Advanced AI
*ExtractApi* | [**extractSummary**](docs/Api/ExtractApi.md#extractsummary) | **POST** /document-ai/document/extract/summary | Extract Summary from a Document using AI
*ExtractApi* | [**extractTables**](docs/Api/ExtractApi.md#extracttables) | **POST** /document-ai/document/extract/tables | Extract Tables of Data from a Document using AI
*ExtractApi* | [**extractText**](docs/Api/ExtractApi.md#extracttext) | **POST** /document-ai/document/extract/text | Extract Text from a Document using AI
*RunBatchJobApi* | [**extractAllFieldsAndTablesFromDocumentBatchJob**](docs/Api/RunBatchJobApi.md#extractallfieldsandtablesfromdocumentbatchjob) | **POST** /document-ai/document/batch-job/extract/all | Extract All Fields and Tables of Data from a Document using AI as a Batch Job
*RunBatchJobApi* | [**extractClassificationFromDocumentBatchJob**](docs/Api/RunBatchJobApi.md#extractclassificationfromdocumentbatchjob) | **POST** /document-ai/document/batch-job/extract/classify | Extract Classification or Category from a Document using AI as a Batch Job
*RunBatchJobApi* | [**extractFieldsFromDocumentAdvancedBatchJob**](docs/Api/RunBatchJobApi.md#extractfieldsfromdocumentadvancedbatchjob) | **POST** /document-ai/document/batch-job/extract/fields/advanced | Extract Field Values from a Document using Advanced AI as a Batch Job
*RunBatchJobApi* | [**extractTextFromDocumentBatchJob**](docs/Api/RunBatchJobApi.md#extracttextfromdocumentbatchjob) | **POST** /document-ai/document/batch-job/extract/text | Extract Text from a Document using AI as a Batch Job
*RunBatchJobApi* | [**getAsyncJobStatus**](docs/Api/RunBatchJobApi.md#getasyncjobstatus) | **GET** /document-ai/document/batch-job/batch-job/status | Get the status and result of an Extract Document Batch Job


## Documentation For Models

 - [AdvancedExtractClassificationRequest](docs/Model/AdvancedExtractClassificationRequest.md)
 - [AdvancedExtractFieldsRequest](docs/Model/AdvancedExtractFieldsRequest.md)
 - [DocumentAdvancedClassificationResult](docs/Model/DocumentAdvancedClassificationResult.md)
 - [DocumentCategories](docs/Model/DocumentCategories.md)
 - [DocumentClassificationResult](docs/Model/DocumentClassificationResult.md)
 - [DocumentPolicyRequest](docs/Model/DocumentPolicyRequest.md)
 - [DocumentPolicyResult](docs/Model/DocumentPolicyResult.md)
 - [ExtractBarcodesAiResponse](docs/Model/ExtractBarcodesAiResponse.md)
 - [ExtractDocumentBatchJobResult](docs/Model/ExtractDocumentBatchJobResult.md)
 - [ExtractDocumentJobStatusResult](docs/Model/ExtractDocumentJobStatusResult.md)
 - [ExtractFieldsAndTablesResponse](docs/Model/ExtractFieldsAndTablesResponse.md)
 - [ExtractFieldsResponse](docs/Model/ExtractFieldsResponse.md)
 - [ExtractTablesResponse](docs/Model/ExtractTablesResponse.md)
 - [ExtractTextResponse](docs/Model/ExtractTextResponse.md)
 - [ExtractedBarcodeItem](docs/Model/ExtractedBarcodeItem.md)
 - [ExtractedTextPage](docs/Model/ExtractedTextPage.md)
 - [FieldToExtract](docs/Model/FieldToExtract.md)
 - [FieldValue](docs/Model/FieldValue.md)
 - [PolicyRule](docs/Model/PolicyRule.md)
 - [PolicyRuleViolation](docs/Model/PolicyRuleViolation.md)
 - [SummarizeDocumentResponse](docs/Model/SummarizeDocumentResponse.md)
 - [TableResult](docs/Model/TableResult.md)
 - [TableResultCell](docs/Model/TableResultCell.md)
 - [TableResultRow](docs/Model/TableResultRow.md)


## Documentation For Authorization


## Apikey

- **Type**: API key
- **API key parameter name**: Apikey
- **Location**: HTTP header


## Author




