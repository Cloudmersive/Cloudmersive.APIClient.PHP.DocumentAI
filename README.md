# cloudmersive_documentai_api_client
Extract structured data including named fields, tables, barcodes, classifications, and summaries from common document formats, scanned documents, and photos of documents using AI.  Also supports handwriting and low quality photos and scans, as well as digital document input.  Supports a wide range of languages, and is able to analyze and infer semantic structure from the visual layout for documents.

[Cloudmersive Document AI API](https://cloudmersive.com/document-ai-api) provides advanced field and data extraction capabilities.

- API version: v1
- Package version: 3.2.1

For more information, please visit [https://www.cloudmersive.com](https://www.cloudmersive.com)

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
$body = new \Swagger\Client\Model\DocumentQuestionsRequest(); // \Swagger\Client\Model\DocumentQuestionsRequest | Input request, including document and questions

try {
    $result = $apiInstance->answerQuestions($body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyzeApi->answerQuestions: ', $e->getMessage(), PHP_EOL;
}

?>
```

## Documentation for API Endpoints

All URIs are relative to *https://api.cloudmersive.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AnalyzeApi* | [**answerQuestions**](docs/Api/AnalyzeApi.md#answerquestions) | **POST** /document-ai/document/analyze/answer-questions | Answer Questions about a Document in a structured way using Advanced AI
*AnalyzeApi* | [**applyRules**](docs/Api/AnalyzeApi.md#applyrules) | **POST** /document-ai/document/analyze/enforce-policy | Enforce Policies to a Document to allow or block it using Advanced AI
*ExtractApi* | [**extractAllFieldsAndTables**](docs/Api/ExtractApi.md#extractallfieldsandtables) | **POST** /document-ai/document/extract/all | Extract All Fields and Tables of Data from a Document using AI
*ExtractApi* | [**extractBarcodes**](docs/Api/ExtractApi.md#extractbarcodes) | **POST** /document-ai/document/extract/barcodes | Extract Barcodes of from a Document using AI
*ExtractApi* | [**extractClassification**](docs/Api/ExtractApi.md#extractclassification) | **POST** /document-ai/document/extract/classify | Extract Classification or Category from a Document using AI
*ExtractApi* | [**extractClassificationAdvanced**](docs/Api/ExtractApi.md#extractclassificationadvanced) | **POST** /document-ai/document/extract/classify/advanced | Extract Classification or Category from a Document using Advanced AI
*ExtractApi* | [**extractFields**](docs/Api/ExtractApi.md#extractfields) | **POST** /document-ai/document/extract/fields | Extract Field Values from a Document using AI
*ExtractApi* | [**extractFieldsAdvanced**](docs/Api/ExtractApi.md#extractfieldsadvanced) | **POST** /document-ai/document/extract/fields/advanced | Extract Field Values from a Document using Advanced AI
*ExtractApi* | [**extractSplit**](docs/Api/ExtractApi.md#extractsplit) | **POST** /document-ai/document/extract/split | Intelligently Split a Combined Document into Sub-Documents using AI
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
 - [DocumentQuestionAnswerItem](docs/Model/DocumentQuestionAnswerItem.md)
 - [DocumentQuestionAnswersResult](docs/Model/DocumentQuestionAnswersResult.md)
 - [DocumentQuestionBoolean](docs/Model/DocumentQuestionBoolean.md)
 - [DocumentQuestionChoiceItem](docs/Model/DocumentQuestionChoiceItem.md)
 - [DocumentQuestionFreeResponse](docs/Model/DocumentQuestionFreeResponse.md)
 - [DocumentQuestionMultipleChoice](docs/Model/DocumentQuestionMultipleChoice.md)
 - [DocumentQuestionsRequest](docs/Model/DocumentQuestionsRequest.md)
 - [ExtractBarcodesAiResponse](docs/Model/ExtractBarcodesAiResponse.md)
 - [ExtractDocumentBatchJobResult](docs/Model/ExtractDocumentBatchJobResult.md)
 - [ExtractDocumentJobStatusResult](docs/Model/ExtractDocumentJobStatusResult.md)
 - [ExtractFieldsAdvancedResponse](docs/Model/ExtractFieldsAdvancedResponse.md)
 - [ExtractFieldsAndTablesResponse](docs/Model/ExtractFieldsAndTablesResponse.md)
 - [ExtractFieldsResponse](docs/Model/ExtractFieldsResponse.md)
 - [ExtractTablesResponse](docs/Model/ExtractTablesResponse.md)
 - [ExtractTextResponse](docs/Model/ExtractTextResponse.md)
 - [ExtractedBarcodeItem](docs/Model/ExtractedBarcodeItem.md)
 - [ExtractedTextPage](docs/Model/ExtractedTextPage.md)
 - [FieldAdvancedValue](docs/Model/FieldAdvancedValue.md)
 - [FieldToExtract](docs/Model/FieldToExtract.md)
 - [FieldValue](docs/Model/FieldValue.md)
 - [PolicyRule](docs/Model/PolicyRule.md)
 - [PolicyRuleViolation](docs/Model/PolicyRuleViolation.md)
 - [SplitDocumentResponse](docs/Model/SplitDocumentResponse.md)
 - [SubDocument](docs/Model/SubDocument.md)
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

support@cloudmersive.com


