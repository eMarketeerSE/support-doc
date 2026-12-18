---
description: >-
  Campaign automation that sends an email from the campaign to the contact who triggered it.
---

# Send email automation

The Send email automation is a [campaign automation](campaign-automations.md) that sends an email from the campaign to the contact who triggered it.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/campaign-automation-send-email-settings.png" alt="Send email automation settings with the name, the email to send, Delay action and Do only once per contact"></div>

## Settings

* **Name** — a name for the automation, shown in the campaign's **Automation rules** list.
* **Select E-Mail to send** — choose the email to send.
* **Transactional email** — not selected by default. Select it to send the email as transactional. See [Marketing or transactional](#marketing-or-transactional).
* **Delay action** — how long to wait after the trigger before the message is sent. Enter a number and choose a unit, such as hours.
* **Do only once per contact** — selected by default, so the automation runs at most once for each contact.

The email must already exist. You can't create an email from the automation.

## Marketing or transactional

By default, the automation sends the email as marketing. A marketing email never goes to contacts who have withdrawn their marketing consent or unsubscribed from the email's [subscription category](../account-admin/subscriptions.md).

If **Email and SMS blocking settings** under **Account settings › Compliance** require consent, an email made in the new email editor doesn't go to contacts without marketing consent either. An email made in the old editor still goes to them.

A marketing email made in the new email editor must have an unsubscribe link. Without one, the automation doesn't send it.

Select **Transactional email** to send the email regardless of marketing consent and unsubscribes. Undeliverable addresses and blocked domains are still skipped. Use it only for messages the contact needs, such as a confirmation or a receipt, not for marketing. See [Transactional sendouts](../../documentation/email-sms/transactional-sendouts.md).

If the email was made in the new email editor and is marked as transactional there, **Transactional email** is selected and locked. The text under it says that the email is always sent as transactional.

## Trigger

Choose the component and event that run the automation under **When this happens**. See [Choose the trigger](campaign-automations.md#choose-the-trigger).

**Related Journey step:** [Send Email](../../documentation/journeys/journey-step-send-email.md)
