# DocSpring.Client.Model.HtmlEngineOptionsInput
How an HTML template's PDFs are printed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Format** | **PageFormat** | The paper size. `Custom` uses `width` and `height`. | [optional] 
**Width** | **string** | The page width for the `Custom` format, with a unit (`8.5in`, `210mm`), from 0.05in to 200in. | [optional] 
**Height** | **string** | The page height for the `Custom` format, with a unit, from 0.05in to 200in. | [optional] 
**Scale** | **decimal** | How much to scale the page, from 0.1 to 2, such as `0.8`. `1` prints it at its normal size. | [optional] 
**Landscape** | **bool** | Print pages in landscape orientation. | [optional] 
**PrintBackground** | **bool** | Print the background the template's CSS gives the whole page (on `html` or `body`), inside the page margins. Other elements' backgrounds always print. | [optional] 
**MarginTop** | **string** | The top margin, with a unit, such as `1in` or `20mm`. The top and bottom margins together must be less than the page's height. | [optional] 
**MarginBottom** | **string** | The bottom margin, with a unit. | [optional] 
**MarginLeft** | **string** | The left margin, with a unit. The left and right margins together must be less than the page's width. | [optional] 
**MarginRight** | **string** | The right margin, with a unit. | [optional] 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

