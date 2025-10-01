---
title: Format a Slack message
deprecated: false
hidden: false
metadata:
  robots: index
---
If a [Slack integration](https://help.sigmacomputing.com/docs/manage-slack-integration) is enabled for your organization, you can send notifications to Slack users from a Slack export or Slack notification action. See [Send notifications by Slack](https://help.sigmacomputing.com/docs/create-actions-that-download-and-export-data#send-notifications-by-slack) and [Export to Slack](https://help.sigmacomputing.com/docs/export-to-slack). 

This document describes specific syntax you can use to format text, create hyperlinks, and tag users when sending Slack notifications from Sigma.

## System and user requirements

The ability to send Slack notifications requires the following:

* The [Slack integration](doc:manage-slack-integration) must be enabled for your organization. If you want to send notifications to a private channel, you must also add Sigma to the private channel. See [Adding Sigma to a private Slack channel](doc:manage-slack-integration#adding-sigma-to-a-private-slack-channel). Only one Sigma organization can connect to one Slack workspace.
* You must be assigned an [account type](doc:license-and-account-type-overview) with the **Export to Slack** permission enabled.

## Supported syntax

Slack supports specific markup formatting for Slack notifications.

When adding text to a message body, you can use the following syntax to format text, create hyperlinks, and tag users and groups:

| Formatting          | Syntax                | Details                                                                                                                                                                               |
| ------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Notify a user       | `&lt;@user_id&gt;`          | Get the Slack member ID for the user from their Slack user profile. <Image src="https://files.readme.io/829a9a6400a830731e64493d0211e29b39bd36d703cfa8dc9b511cac0ffd7294-slack-member-id.png" alt="Slack member ID location" /> |
| Notify a channel    | `@here` or `@channel` | See [Notify a channel or workspace](https://slack.com/help/articles/202009646-Notify-a-channel-or-workspace) in the Slack Help Center.                                                |
| Hyperlink text      | `&lt;URL|text&gt;`          | For example, to hyperlink the Sigma documentation, type `&lt;https://help.sigmacomputing.com|Sigma Documentation&gt;`                                                                       |
| Bold text           | `*text*`              | Bold the enclosed text (**text**) in your message.                                                                                                                                    |
| Strikethrough text  | `~text~`              | Strikethrough the enclosed text (~~text~~) in your message.                                                                                                                           |
| Format text as code | `` `text` ``              | Format the enclosed text (`text`) as code in your message.                                                                                                                            |

See <a href="https://slack.com/help/articles/202288908-Format-your-messages" target="_blank">Format your messages</a> in the Slack Help Center for additional reference. Sigma does not support all Slack markup.