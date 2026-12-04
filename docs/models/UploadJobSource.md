# DocSpring.Client.Model.UploadJobSource
A file you uploaded to the URL from GET /uploads/presign.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CacheId** | **string** | For an `upload` input, the `fields.key` from GET /uploads/presign, once you've uploaded the file to its URL. Up to 100 MB. | 
**Type** | **string** | Must be `upload`. | [default to "upload"]
**Filename** | **string** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

