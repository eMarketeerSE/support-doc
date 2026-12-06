---
description: >-
  Which SPF record eMarketeer checks for your email domain, and how to set it up
  correctly.
---

# SPF setup

SPF (Sender Policy Framework) is an email authentication protocol. A domain owner publishes a TXT record in DNS that lists the servers allowed to send email for the domain. Receiving mail servers use it to check where an email comes from.

eMarketeer checks SPF on your MAIL FROM domain, `feedback.yourdomain.com`, not on your main domain. Bounces return to this address, and receiving servers read its SPF record. You set it up together with the MAIL FROM MX record.

### Why it matters

* Receiving mail servers can confirm that the email comes from an allowed sender.
* Your MAIL FROM domain matches your From address, which helps DMARC.
* Bounce messages show your own domain, not a shared sending domain.

### Your main domain

You do not need to add eMarketeer to the SPF record of your main domain. Keep the records your other email services need, and remove nothing.

### How to set it up

1. Go to [Email Domain settings](https://app.emarketeer.com/account/settings?section=domains) in your eMarketeer account (admin access required).
2. Click **Check Authentication** for the domain, or **Authenticate** if it is not authenticated yet.
3. Find the MAIL FROM records in the dialog. The TXT record is the SPF record.
4. In your DNS provider's control panel, add the TXT record on `feedback.yourdomain.com` with the value the dialog shows. Example: `v=spf1 include:amazonses.com ~all`
5. Save the DNS changes and wait for propagation (up to 48 hours).
6. Click **Authenticate** in the dialog. Then open the dialog again: each MAIL FROM record that is correct shows a green check mark.

The record can also reach `amazonses.com` through another include. eMarketeer follows nested includes.

A missing MAIL FROM record does not stop your sending. eMarketeer can send you a Domain Configuration Recommendation notification instead.

If you don't manage DNS yourself, click **Click here to generate an email** in the dialog to send the records to the person who does.

For the full email domain setup, see [Add Email domain](authorize-email-domain.md).

If you need help, contact [support@emarketeer.com](mailto:support@emarketeer.com).
