---
description: >-
  A sign-up process where the contact confirms their subscription in two steps,
  verifying the address belongs to the person who submitted the form.
---

# Double opt-in subscription

To build this in eMarketeer, first decide where to store verified contacts. Common choices include adding them to a campaign, adding them to a contact list, or ticking a checkbox on the contact card.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/double-opt-in-flow.png" alt="Double opt-in flow: the sign-up form sends a confirmation email, the link in the email opens the confirmation page and adds the contact to a contact list"></div>

## How the process works

The double opt-in consists of three components:

* The sign-up form, placed on your website.
* The confirmation email, sent after the form is submitted. It contains a link such as "Click to verify your email."
* The landing page, which confirms the click with a message like "Thank you. You are now subscribed to our newsletter."

## Create the double opt-in

1. Create the components:
   * The sign-up form to publish on your website.
   * The confirmation email that thanks the contact and links to the confirmation landing page.
   * The confirmation landing page that confirms the sign-up is complete.
2. Create the automations:
   * Send email — sends the confirmation email when the sign-up form is submitted. A new contact has no marketing consent yet. If your account requires consent, select **Transactional email**. See [Marketing or transactional](../campaigns/campaign-automation-send-email.md#marketing-or-transactional).
   * Add to list — triggers when any link in the confirmation email is clicked. You can swap this for Add to campaign, Update contact card, or another action that fits your setup.

When the form is submitted, the confirmation email goes out. When the contact clicks the link, they land on the confirmation page and the automation adds them to your contact list.
