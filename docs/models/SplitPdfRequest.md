# DocSpring.Client.Model.SplitPdfRequest
The PDF to split, and where to split it. A job makes at most 100 files.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**Metadata** | **Dictionary&lt;string, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**ExpiresIn** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**PagesPerFile** | **int** | Split into files of this many pages (the last one can have fewer). Default 1, a file per page. | [optional] 
**Ranges** | **List&lt;string&gt;** | One file per range instead, in order, such as `["1-2", "3-z"]`. Pages can be in more than one range. Don't send it with `pages_per_file`. | [optional] 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

