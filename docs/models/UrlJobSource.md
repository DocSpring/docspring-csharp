# DocSpring.Client.Model.UrlJobSource
A file to download from a URL (up to 100 MB).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | For a `url` input, the URL to download the file from. Removed once the job expires. | 
**Type** | **string** | Must be `url`. | [default to "url"]
**Filename** | **string** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

