# DocSpring.Client.Model.JobFile
A file a job made.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DownloadUrl** | **string** | A temporary link to download the file. Get the job again for a new one. | 
**Filename** | **string** | The file's name, such as `contract-1.pdf` or `contract-page-3.png`. | 
**ContentType** | **string** | The file's media type, such as `application/pdf` or `image/png`. | 
**Size** | **int** | The file's size in bytes. | 
**Sha256** | **string** | The SHA-256 hash of the file. | 
**Pages** | **List&lt;int&gt;** | The input's pages in this file, such as `[3]` for page 3's image or `[1, 2, 3]` for the first part of a split. Null when the file isn't made from particular pages. | 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

