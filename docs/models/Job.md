# DocSpring.Client.Model.Job
A PDF tool that DocSpring ran on your files: split a PDF, render its pages as images, encrypt it, add a watermark, convert HTML or Markdown to PDF, and so on. Create one with the tool's endpoint (POST /jobs/split_pdf, ...). Its files are kept until it expires: `expires_in` seconds after it finishes, or else by the account's expiry setting for the PDF tools.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The job's ID. | 
**Operation** | **JobOperation** | The tool the job runs, from the endpoint that created it (`split_pdf` for POST /jobs/split_pdf). | 
**State** | **JobState** | `pending` until the job has run, then `processed`, or `error` when it couldn't run (`error_message` says why). | 
**Inputs** | [**List&lt;JobSource&gt;**](JobSource.md) | The files the job reads, in order. Empty for an html_to_pdf or markdown_to_pdf job whose request sent the document itself. | 
**Options** | [**JobOptions**](JobOptions.md) | The tool's options, as they were sent. Passwords are never shown, and options left out aren't either. | 
**Files** | [**List&lt;JobFile&gt;**](JobFile.md) | The files the job made, in order. Empty until it has run, and once it has expired. | 
**Metadata** | **Dictionary&lt;string, Object&gt;** | Your own data about the job, such as an ID from your app. Up to 50 keys. | 
**Expired** | **bool** | An expired job's files, metadata and input URLs have been deleted. | 
**CreatedAt** | **DateTime** | When the job was created. | 
**UpdatedAt** | **DateTime** | When the job was last updated. | 
**Credits** | **int** | The credits the job used: one unit of the tool's price for up to 10 pages, more for longer or larger files. Null until it has run. | 
**ErrorMessage** | **string** | Why the job couldn't run, when `state` is `error`. | 
**ExpiresAt** | **DateTime** | When the job's files are deleted. Null until it finishes. | 
**ProcessedAt** | **DateTime** | When the job ran. Null until then. | 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

