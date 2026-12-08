# DocSpring.Client.Model.SlackNotificationCustomization
A template's changes to an account Slack notification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Whether the account Slack notification posts for this template. It also needs to be on itself (`enabled`). | 
**Customized** | [**List&lt;SlackNotificationSetting&gt;**](SlackNotificationSetting.md) | The settings this template changes. The others follow the account Slack notification. | 
**CreatedAt** | **DateTime** | When the template first changed the Slack notification. | 
**UpdatedAt** | **DateTime** | When the template's changes last changed. | 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

