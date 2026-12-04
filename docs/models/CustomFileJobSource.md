# DocSpring.Client.Model.CustomFileJobSource
A custom file you uploaded (POST /custom_files).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the custom file, submission, combined PDF or job. | 
**Type** | **string** | Must be `custom_file`. | [default to "custom_file"]
**Filename** | **string** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

