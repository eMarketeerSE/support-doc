---
description: >-
  Campaign automation that sends a text message (SMS) to the contact who triggered it.
---

# Send SMS automation

The Send SMS automation is a [campaign automation](campaign-automations.md) that sends a text message (SMS) to the contact who triggered it.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/campaign-automation-send-sms-settings.png" alt="Send SMS automation settings with the name, the SMS to send, Delay action and Do only once per contact"></div>

## Settings

* **Name** — a name for the automation, shown in the campaign's **Automation rules** list.
* **Select SMS to send** — choose the SMS to send.
* **Delay action** — how long to wait after the trigger before the message is sent. Enter a number and choose a unit, such as hours.
* **Do only once per contact** — selected by default, so the automation runs at most once for each contact.

The SMS must already exist. You can't create an SMS from the automation.

The automation sends the SMS as the [SMS type](../getting-started/basics-creating-sms.md) chosen in the SMS editor. A **Marketing** SMS never goes to contacts who have withdrawn their marketing consent. If **Email and SMS blocking settings** under **Account settings › Compliance** require consent, contacts without marketing consent don't get it either. A **Transactional** SMS is sent regardless of marketing consent. When consent stops an SMS, the contact's history shows `SMS '<name>' was not sent: no marketing consent`.

## Trigger

Choose the component and event that run the automation under **When this happens**. See [Choose the trigger](campaign-automations.md#choose-the-trigger).

**Related Journey step:** [Send SMS / Text message](../../documentation/journeys/journey-step-send-sms.md)
