# ExtractDocumentJobStatusResult

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**successful** | **bool** | True if the operation to check the status of the job was successful, false otherwise | [optional] 
**async_job_status** | **string** | Returns the job status of the Async Job, if applicable.  Possible states are STARTED and COMPLETED | [optional] 
**async_job_id** | **string** | Job ID | [optional] 
**extract_text_result** | [**\Swagger\Client\Model\ExtractTextResponse**](ExtractTextResponse.md) |  | [optional] 
**extract_fields_and_tables_result** | [**\Swagger\Client\Model\ExtractFieldsAndTablesResponse**](ExtractFieldsAndTablesResponse.md) |  | [optional] 
**extract_fields_result** | [**\Swagger\Client\Model\ExtractFieldsResponse**](ExtractFieldsResponse.md) |  | [optional] 
**extract_classification_result** | [**\Swagger\Client\Model\DocumentClassificationResult**](DocumentClassificationResult.md) |  | [optional] 
**error_message** | **string** | Error message (if any) | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


