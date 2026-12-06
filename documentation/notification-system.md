---
description: >-
  Which notifications eMarketeer sends in the notification center and by email,
  how they are grouped, and how to turn the email or in-app version off.
---

# Notification system

eMarketeer notifies you about problems in your account, about your credits and about tasks you have started, both in the notification center and by email.

Notifications are grouped into three categories: important problems, updates and information about tasks you started. You can choose, for each category, whether you get them by email, in the notification center, or both.

{% hint style="info" %}
These are eMarketeer's own notifications about your account and your tasks. Notifications about contacts that you set up yourself, with the [Send notification](../knowledge-base/campaigns/campaign-automation-send-notification.md) campaign automation or the [Notify stakeholder](journeys/journey-step-notify-stakeholder.md) Journey step, are set in the campaign or Journey, not here.
{% endhint %}

## The notification center

Click the bell icon in the top bar to open the **Inbox**. It lists your notifications, newest first. Many notifications have a button that takes you to the right page, for example **View report** after a contact import.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/notification-system-inbox.png" alt="The Inbox opened from the bell icon in the top bar, with an Export to SuperOffice completed notification and the preferences icon in the Inbox header"></div>

## Notification categories

Every notification belongs to one of three categories. You can turn email and in-app notifications on or off for each category. Notification emails still show the category as System Message.

### Important notifications

Problems that stop something from working. Most of them go to every user in the account.

| Notification | When it's sent |
|---|---|
| LinkedIn integration issue detected | The LinkedIn integration fails. The notification includes the reason. |
| Facebook connection expired, Facebook integration issue, Facebook page access expired, Facebook webhook authentication failed | The Facebook connection expires, the integration fails, page access expires or webhook authentication fails. |
| Domain Verification Failed – Email Sending Not Working | The daily check finds that the DKIM record of one of your [email domains](../knowledge-base/email-deliverability/authorize-email-domain.md) fails, or that the domain's verification stopped. |
| Email Sending Disabled | eMarketeer pauses email sending for the account, for example because of too many bounces or spam complaints. See [Automatic send pause](email-sms/automatic-send-pause.md). |
| Email Reputation Warning | Bounces or spam complaints from your sends are getting close to the level where email sending is paused. |
| SMS sendout stopped — out of credits, SMS sendout stopped — subscription not active | An SMS sendout stops because the account has run out of SMS credits, or because the subscription isn't active. Sent to administrators. Other users get the same message under Informational notifications. |

### Updates

Status updates, recommendations and notifications about your [credits](../knowledge-base/account-admin/credits.md). Who gets them depends on the notification:

* Notifications about integrations, email domains and email sending go to every user in the account.
* Notifications about an import, an export or a send go only to the user who started it.
* Notifications about credits go to administrators, unless the table says otherwise. Users who aren't administrators get copies of some of them under Informational notifications, without a button, because only administrators can buy credits.

| Notification | When it's sent |
|---|---|
| LinkedIn integration recovered | The LinkedIn integration works again. |
| Facebook connection restored | The Facebook connection works again. |
| Domain Configuration Recommendation | The DMARC or MAIL FROM record of an email domain is missing or fails. |
| Email delivery issue | You send from an email domain that isn't verified for sending. Sent once per domain. |
| Email Sending Restored | Email sending is turned back on for the account. |
| Email Reputation Recovered | Bounces and spam complaints are back at a normal level. |
| Contact import completed, Contact import failed, CRM import completed, CRM import failed | A [contact import](../knowledge-base/contacts-lists/import-contacts-from-excel.md) or an import from your CRM finishes or fails. |
| Contact export completed | A contact export is ready to download. |
| Your email was not sent, Your SMS was not sent | Something went wrong while the send was being prepared, before any recipient was added to the send queue, so nobody got it. eMarketeer retries for up to an hour after the planned send time, and this notification means the retries didn't help. The one cause you can fix yourself is a marketing email built in the new email editor that has no unsubscribe link. That send is not retried. |
| Your email may not have reached everyone, Your SMS may not have reached everyone | Something went wrong while recipients were being added to the send queue, so some got it and some didn't. Check the report before you send again, or some contacts get it twice. |
| SMS credits running low, AI credits running low | Your available credits drop below the warning level. Administrators get a **Buy SMS credits** or **Buy AI credits** button. |
| SMS credits used up, AI credits used up | Your credits run out. |
| AI credits expiring soon | 30 days and 7 days before AI credits expire. Sent to every user. |
| SMS credits added to your account, AI credits added to your account | eMarketeer adds credits to your account, for example after a support case. |
| Automatic refill: credits added | Automatic refill buys credits. |
| Automatic refill paused | Automatic refill pauses because it reached its monthly limit or the card was declined. |
| More credits requested | A user who isn't an administrator runs out of credits and asks the administrators for more. |

### Informational notifications

Results of tasks you started. These go only to you. This category also holds the copies of credit notifications and SMS-stopped notifications that users who aren't administrators get. They have no button, because only administrators can buy credits.

| Notification | When it's sent |
|---|---|
| Export to SuperOffice completed, Export to Microsoft Dynamics completed | An export of contacts to your CRM finishes. |
| CRM export completed, CRM export failed | A CRM export finishes with contacts that had no match, or fails. |
| Bulk action completed, Bulk action failed | A [bulk action](../knowledge-base/contacts-lists/bulk-actions-tool.md) on contacts finishes or fails. |
| Campaign copy completed | A campaign you copied is ready. |

## Turn notifications on or off

All notifications are on by default, both by email and in-app. To change this:

1. Click the bell icon in the top bar.
2. Click the hexagon icon in the **Inbox** header to open **Preferences**.
3. Under the category, turn **Email** or **In-App** off or on.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/notification-system-preferences-categories.png" alt="Preferences panel with Email and In-App switches for Global preferences, Important notifications, Updates and Informational notifications, with Email turned off under Informational notifications"></div>

For example, to stop the emails you get when a bulk action finishes, turn off **Email** under **Informational notifications**. The notifications still appear in the Inbox.

**Global preferences** turns a channel off completely, for every category. Turning off **Email** there stops all notification emails.
