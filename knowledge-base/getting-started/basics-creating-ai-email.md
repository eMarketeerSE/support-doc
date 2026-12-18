---
description: >-
  Create an email in the new email editor. Let eMMa, eMarketeer's AI assistant,
  write it from a short brief, or build it yourself from blocks in your brand's
  look.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: false
  actions:
    visible: true
tags:
  - email
---

# Creating your first AI email

This guide shows you how to create an email in the new email editor and let eMMa, eMarketeer's AI assistant, write the first version.

The new editor builds the email from ready-made blocks in your brand's colours, fonts and logo. eMMa can write the email from a few lines, a web page or a file, or you can build it yourself.

{% hint style="info" %}
AI email is in beta. If you don't see **AI Email (Beta)** under **Add Component**, your account isn't part of the beta yet.
{% endhint %}

## Before you start

* **A campaign.** You create the email in a campaign. See [How to create a new campaign](create-new-campaign.md).
* **A brand.** Every AI email takes the look of a brand. Open **Brands** in the menu and click **New brand**. Create the brand from your website, and eMarketeer reads your logo, colours and fonts, or create it from scratch. Then click **Save brand**.
* **AI credits.** Letting eMMa write or change the email uses AI credits, and she needs at least 20 to start. Writing the email yourself is free. See [Credits](../account-admin/credits.md).

{% stepper %}
{% step %}
### Add an AI email to the campaign

On the campaign page, click **Add Component**, then **AI Email (Beta)**. The **New AI email (Beta)** dialog opens.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-add-component.png" alt="Add Component menu on the campaign page with AI Email (Beta) boxed"></div>
{% endstep %}

{% step %}
### Name the email, pick a brand and tell eMMa about it

* **Email name:** a name that helps you find the email later. Your contacts don't see it.
* **Brand:** the brand whose colours, fonts and logo the email uses. Your default brand is preselected.
* **Start from:** **Blank email**, or one of the brand's email templates if it has any.
* **Tell eMMa about it:** a few lines about what the email should say. You can also paste a link to a web page, and eMMa reads its text and images.
* **+**: add up to three files for eMMa to read, such as a PDF, a Word or Excel file, or an image. Each file can be up to 3.5 MB.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-new-dialog.png" alt="New AI email (Beta) dialog with an email name, a brand, Start from set to Blank email, and a brief for eMMa with a link to a blog post"></div>

Then choose how to start:

* **Let eMMa write it:** eMMa writes a first version. The button works once you've written something or added a file.
* **I'll write it myself:** opens an empty email in your brand's look. No credits are used.
{% endstep %}

{% step %}
### Let eMMa write the first version

The editor opens, and eMMa works in the chat on the right. The email appears when she's done, and she tells you that the first version is ready.

Don't reload the page while eMMa writes. If you do, the email stays empty and the credits are still used.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-editor.png" alt="The email editor with the block library on the left, the email eMMa wrote in the middle and the eMMa chat on the right"></div>
{% endstep %}

{% step %}
### Review and edit the email

The editor has three parts:

* **Left:** the **Content** tab with ready-made blocks, and the **Styles** tab with your brand's colours and fonts.
* **Middle:** the email. The **Settings** tab above it holds the email settings.
* **Right:** eMMa, the AI assistant.

To change a block yourself, click it in the email. Its fields open on the left, where you edit the text, links, images and buttons. To add a block, drag it from **Content** into the email. To move, duplicate or delete a selected block, use the buttons on its frame.

To let eMMa change the email, type what you want in **Ask eMMa…**, for example "Make the intro shorter". If a block is selected, eMMa changes only that block. To let her work on the whole email again, close the note above the chat box. Every message to eMMa uses AI credits.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-block-selected.png" alt="A selected block with its fields on the left and a note in the eMMa chat that her changes apply to that block"></div>

Colours and fonts come from the brand. To change them, edit the brand under **Brands**, or pick another brand on the **Styles** tab.
{% endstep %}

{% step %}
### Fill in the email settings

Click the **Settings** tab above the email and fill in:

* **Subject line:** required before you can test or send the email.
* **Preheader (optional):** the short text most inboxes show after the subject line.
* **From name** and **From address:** pick the domain from your authorized email domains. See [Add Email domain](../email-deliverability/authorize-email-domain.md).

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-settings-sender.png" alt="Email Settings with the subject line, preheader, from name and from address"></div>

{% hint style="info" %}
eMMa can suggest a subject line and preheader. Ask her in the chat, for example "Suggest a subject line and preheader for this email".
{% endhint %}

* **Reply-to address (optional):** replies go to this address instead of the from address.
* **Email type:** a **Marketing** email follows your contacts' marketing consent. A **Transactional** email is sent regardless of marketing consent.
* **Subscription category:** lets contacts who unsubscribe leave one category instead of all marketing emails. The default is **No category**.
* **Language:** the language of the texts eMarketeer adds to the email, such as **Unsubscribe** in the footer.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-settings-type.png" alt="Email Settings with reply-to address, email type set to Marketing, subscription category and language"></div>

* **Instructions to eMMa (optional):** rules eMMa follows every time she writes or changes this email, for example "Use a playful tone. Never use emojis."

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-settings-emma-instructions.png" alt="The Instructions to eMMa field in Email Settings"></div>

Click **Save**.
{% endstep %}

{% step %}
### Test and send

To check how the email looks, use the **Desktop** and **Mobile** buttons, or **Preview**. Click **Test Send** to send yourself a test copy. If the email isn't ready, the message names what's missing, such as the subject line.

When the email is ready, click **Send email**, choose the recipients, and send it now or schedule it. eMMa never sends the email for you.
{% endstep %}
{% endstepper %}

## If something doesn't work

* **Both create buttons are greyed out.** Your account has no brand yet. Click **Go to Brands** and create one.
* **Let eMMa write it is greyed out.** Write something in the box or add a file. If the box itself is greyed out, you have fewer than 20 AI credits. Buy credits, or click **I'll write it myself**.
* **eMMa ignored your web page.** She couldn't open it, for example because it needs a login. Paste the text instead, or add a file.
* **Your file was refused.** eMMa reads PDF, Word, Excel, CSV, text and image files up to 3.5 MB, at most three at a time.
