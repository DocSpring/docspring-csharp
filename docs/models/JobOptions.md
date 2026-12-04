# DocSpring.Client.Model.JobOptions
A job's options. Each tool has its own; a job has only its tool's.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Pages** | **string** | The pages the tool used, such as `1-3,5,8-z`. | [optional] 
**PagesPerFile** | **int** | split_pdf's pages per file. | [optional] 
**Ranges** | **List&lt;string&gt;** | split_pdf's ranges, one per file. | [optional] 
**Angle** | **decimal** | rotate_pages' turn in degrees clockwise, or watermark_pdf's angle in degrees anticlockwise. | [optional] 
**Permissions** | [**PdfPermissions**](PdfPermissions.md) | encrypt_pdf's permissions. | [optional] 
**Text** | **string** | watermark_pdf's text, or add_page_numbers' label. | [optional] 
**FontSize** | **decimal** | The text's size in points. | [optional] 
**Color** | **string** | watermark_pdf's text color. | [optional] 
**Opacity** | **decimal** | watermark_pdf's opacity. | [optional] 
**Layer** | **string** | Whether watermark_pdf put its text `over` or `under` the page content. | [optional] 
**Position** | **string** | Where add_page_numbers put the numbers, such as `bottom_center`. | [optional] 
**StartAt** | **int** | add_page_numbers' first number. | [optional] 
**Format** | **string** | pdf_to_images' image format, `png` or `jpg`. | [optional] 
**Dpi** | **int** | pdf_to_images' resolution in dots per inch. | [optional] 
**Quality** | **int** | pdf_to_images' JPEG quality. | [optional] 
**PageSize** | **string** | images_to_pdf's page size, or html_to_pdf's and markdown_to_pdf's paper size. | [optional] 
**Width** | **string** | html_to_pdf's and markdown_to_pdf's custom page width. | [optional] 
**Height** | **string** | html_to_pdf's and markdown_to_pdf's custom page height. | [optional] 
**Landscape** | **bool** | Whether html_to_pdf or markdown_to_pdf turned the page on its side. | [optional] 
**Margin** | **Dictionary&lt;string, Object&gt;** | html_to_pdf's and markdown_to_pdf's page margins (`top`, `right`, `bottom`, `left`). | [optional] 
**PrintBackground** | **bool** | Whether html_to_pdf or markdown_to_pdf printed the page's own background. | [optional] 
**Engine** | **string** | The engine an html_to_pdf job asked for, `standard` or `chromium`. | [optional] 
**Scale** | **decimal** | html_to_pdf's scale on Chromium. | [optional] 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

