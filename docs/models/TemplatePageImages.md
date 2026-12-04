# DocSpring.Client.Model.TemplatePageImages
A JPEG image of each page of a PDF template, at 140 DPI (a US Letter page is 1190 x 1540 pixels), to see the pages that fields are placed on. They're the pages its generated PDFs have, in their order: a template with a `page_list` leaves out its deleted pages, and a blank page that was added has no image file (its `download_url` is null, and the page is white, `width` by `height` pixels). Fields are placed in units where every page is 2480 wide: to place a field at a point on an image, multiply the point's pixel coordinates by 2480 and divide them by the image's `width`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TemplateId** | **string** | The template's ID. | 
**PageCount** | **int** | How many pages the template's generated PDFs have. With a `page_list`, this can differ from the PDF's own `document.page_count`. | 
**Pages** | [**List&lt;PageImage&gt;**](PageImage.md) | An image of each page, in order: `pages[0]` is page 1, the page a field's `page` 1 is. Their `download_url`s expire, so get them again when you need them. | 
**VarVersion** | **string** | The published version the images are of, such as `1.2.0`. Null for the draft. | 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

