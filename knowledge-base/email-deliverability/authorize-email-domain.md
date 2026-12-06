---
description: >-
  Step-by-step instructions for adding an email domain to your eMarketeer
  account.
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
  - account-settings
---

# Add Email domain

{% hint style="info" %}
An authorized email domain is required to send emails from eMarketeer. Without one, outgoing email is not available on your account.
{% endhint %}

This guide walks you through authenticating your domain so you can send email from your own address with the best possible deliverability.

{% stepper %}
{% step %}
### Open Email Domains

In eMarketeer, click the gear icon in the top right and choose **Account Settings**. Open **Email Domains** and click **Add A Domain**.
{% endstep %}

{% step %}
### Enter your domain

Enter the domain you want to authorize (for example, `yourdomain.com`) in the **Domain** field of the Add Domain dialog and click **Add**.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/authorize-email-domain-add-domain-dialog.png" alt="Add Domain dialog with the Domain field filled in and the Cancel and Add buttons"></div>
{% endstep %}

{% step %}
### Add DNS records

The new domain appears in the list with the status Pending, and the Authenticate Domain dialog opens automatically. It lists the DNS records to add: DKIM (mandatory), DMARC, and MAIL FROM. Add them to your DNS. If you do not have access to your company's DNS — often the IT department owns it — click **Click here to generate an email** at the bottom of the dialog to send the records to the person in charge. This opens a new email in your email program with the records already filled in.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/authorize-email-domain-domain-authenticate-failing-dkim-only.png" alt="Authenticate Domain dialog listing the DKIM, DMARC and MAIL FROM records, not yet verified"></div>

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/authorize-email-domain-generate-email-to-it.png" alt="New email in the email program with the DNS records filled in, opened from the Authenticate Domain dialog"></div>
{% endstep %}

{% step %}
### Click Authenticate

Once the records are in place, open the domain's Authenticate Domain dialog again and click **Authenticate**.
{% endstep %}

{% step %}
### Confirm authentication

If the DKIM records are correct, the dialog closes and the domain status changes to Authenticated. Open the dialog again to see a green check mark on each correct record. If DKIM is wrong, the dialog stays open and DKIM shows a red cross. A failing DMARC or MAIL FROM record shows a blue info icon, and does not stop your sending. If eMarketeer cannot verify the records within 72 hours, the domain shows Failed: click **Restart Validation** to try again.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/authorize-email-domain-domain-authenticate-records-dkim-only.png" alt="Authenticate Domain dialog with green check marks on the DKIM, DMARC and MAIL FROM records"></div>

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/authorize-email-domain-email-domains-list.png" alt="Email Domains list with domains marked Authenticated, Pending and Failed"></div>
{% endstep %}
{% endstepper %}

{% hint style="info" %}
DNS changes usually propagate quickly, but allow up to 48 hours.
{% endhint %}

Once the domain is authenticated, you can send from eMarketeer using your domain as the From address with the best possible deliverability. You can repeat this process for as many domains as you need. If you run into questions, email [support@emarketeer.com](mailto:support@emarketeer.com).
