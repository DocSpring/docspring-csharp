# DocSpring.Client.Model.SlackNotification
Posts a message to a Slack channel when something happens to a template's submissions or signature requests, such as a document that was generated, a submission that failed, or a signer who signed. A Slack notification belongs to a template's draft, or to your account (an account Slack notification, with no `template_id`), which posts for every template or for the templates and folders it lists. Each template can turn an account Slack notification off or change its settings for that template only (`customization`). It posts to a webhook URL, which is never returned. Slack notifications are on every plan. On a plan with a limit on active integrations, each channel that notifications post to counts as one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The Slack notification's ID. | 
**TemplateIds** | **List&lt;string&gt;** | For an account Slack notification: the IDs of the templates it posts for. With `folder_ids`, it posts for a template that either list includes. Both empty posts for every template. Always empty for a template's own Slack notification. | 
**FolderIds** | **List&lt;string&gt;** | For an account Slack notification: the IDs of folders whose templates it posts for, including the templates in the folders inside them. Always empty for a template's own Slack notification. | 
**Enabled** | **bool** | Whether it posts messages. DocSpring turns a Slack notification off after 3 days of failed messages, or straight away when Slack says its webhook no longer works, such as when the channel was archived or the webhook removed. | 
**Events** | [**List&lt;SlackNotificationEvent&gt;**](SlackNotificationEvent.md) | The events it posts a message for. Each one is posted when a webhook for the same event would be sent. A new Slack notification posts for `submission.processed` only. | 
**Messages** | **Dictionary&lt;string, string&gt;** | Your own message for any of the events, by event name, such as `{"submission.failed": "{{ template.name }} failed: {{ submission.error }}"}`. An event without one posts its default message. Each message is a Liquid template with the variables `account.name`, `template.name`, `template.id`, `template.url`, `submission.id`, `submission.url`, `submission.document` ("PDF" or "Word document"), `submission.error` (why a submission failed), `event.name`, the submission's values as `data.&lt;field name&gt;` (`data["field name"]` for a name with spaces) and its metadata as `metadata.&lt;key&gt;`. A signature request's events also have `signer.name`, `signer.email` and `signer.description`, such as "Ada Lovelace (ada@example.com)". The text is Slack's mrkdwn, so it can use `*bold*` and `&lt;url|text&gt;` links. Every value a variable prints is escaped, so it shows as text and never as a mention or a link. Sending `messages` replaces all of them. | 
**IncludeLinks** | **bool** | Whether each message has links under it to the submission in the dashboard, and to its files once they're generated. True for a new Slack notification. | 
**SubmissionType** | **SlackNotificationSubmissionType** | Which submissions post messages: `live`, `test` or `all`. A new Slack notification posts for `live` submissions. | 
**FailureNotificationsEnabled** | **bool** | Whether the account's owner gets an email when the Slack notification's messages keep failing. | 
**ConsecutiveFailures** | **int** | How many messages in a row have failed. | 
**CreatedAt** | **DateTime** | When the Slack notification was created. | 
**UpdatedAt** | **DateTime** | When the Slack notification was last changed. | 
**TemplateId** | **string** | The ID of the template it belongs to. Null for an account Slack notification, which posts for many templates. | 
**Name** | **string** | A name for the Slack notification, shown in the dashboard. Null shows its channel instead. | 
**Channel** | **string** | The Slack channel and workspace it posts to, such as "#errors in Acme", for a Slack notification that was connected with Add to Slack in the dashboard. Null for one that was given a webhook URL. | 
**FailingSince** | **DateTime** | When the current run of failures started. Null when the last message was posted. | 
**LastFailureAt** | **DateTime** | When a message last failed. | 
**LastFailureMessage** | **string** | Why the last failed message failed. | 
**DisabledAt** | **DateTime** | When the Slack notification was turned off. Null while it is on. | 
**DisabledReason** | **string** | Why DocSpring turned the Slack notification off, such as after 3 days of failed messages or a webhook that Slack says no longer works. | 
**Customization** | [**SlackNotificationCustomization**](SlackNotificationCustomization.md) | In a template's list of Slack notifications, its changes to an account Slack notification, or null when it changes nothing. The Slack notification's settings are then the ones it posts with for that template. Null everywhere else. | 

[[Back to Model list]](../../README.md#methods) [[Back to API list]](../../README.md#methods) [[Back to README]](../../README.md)

