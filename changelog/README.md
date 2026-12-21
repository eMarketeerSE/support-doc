---
description: New updates and improvements
layout:
  width: wide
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
    visible: false
  tags:
    visible: true
  actions:
    visible: true
---

# Product updates

{% updates format="full" %}
{% update date="2026-12-18" tags="new-release,feature,improvement,fix" %}
## AI in eMarketeer: eMMa, AI emails and brands

eMarketeer's AI features are now on in every account. Ask eMMa, our AI assistant, about your marketing, let her write your emails in the new email editor, and give every email your look with brands. This post also lists the other updates released since the December 11 post.

AI features use AI credits. See [Credits](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/guides/account-admin/credits). To get started, see [AI](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/guides/ai).

### eMMa, your AI assistant

* Click the sparkle icon in the top bar to ask eMMa about your contacts, campaigns, emails, forms, journeys and reports. Write the way you would ask a colleague. See [Getting started with eMMa](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/guides/ai/getting-started-with-emma).
* eMMa can also do some of the work for you, for example save a segment, create a campaign, write a note on a contact card or open and close a form. She works with your permissions and never sends an email until you approve it in the chat.
* **Ask eMMa** is also in the help menu, on email reports and on journeys.
* On the Operational Report, the **What changed this week?** card has eMMa compare this week with last week.

### AI email

AI email is a new campaign component that eMMa can build and edit for you. It is the first eMarketeer component you can create with AI. Add it to a campaign with **Add Component** on the campaign page, or ask eMMa to draft it from the chat. See [Creating your first AI email](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/getting-started/campaign-basics/basics-creating-ai-email).

### Brands

A brand holds your company's look: your logo, colours and fonts, and email templates. Campaigns and AI emails use a brand, so your emails match your website without extra design work. Find it under **Brands** in the menu, and create a brand from your website or from scratch. See [Set up your brand](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/getting-started/account-setup/brands).

### Company research

* Click **Research with AI** in a company card to let AI look the company up. It finds what the company does, key people, financials and buying signals such as recent news. This uses AI credits.

### Turn off AI for your account

* Admins can turn off all AI features for their account in **Account settings** › **AI**. A second switch stops AI tools such as Claude or ChatGPT from connecting to the account. Both are on by default. When AI is off, AI buttons are greyed out. Emails, brands and research that AI already made are kept.

### Other updates since December 11

* **MFA:** if a company you belong to requires MFA, you set it up the first time you log in with email and password. You can't skip it. Logins through SuperOffice or Microsoft aren't asked, because they handle MFA themselves. **Activate MFA** and the MFA switch in **My Profile** apply to your email and password login. See [Multi-factor authentication](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/references/references/accounts-auth/multi-factor-authentication).
* **SuperOffice:** a SuperOffice selection or project of any size imports in one go. The send wizard shows the import's progress. You can click Send before the import is done, and the email goes out when it finishes. See [Import contacts from SuperOffice CRM](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/integrations/superoffice/import-contacts-from-superoffice-crm).
* **Automation emails:** these now follow your account's consent settings, the same as manual sendouts. If the account blocks contacts with no marketing consent, those contacts don't get automation emails either.
{% endupdate %}

{% update date="2026-12-11" tags="feature,improvement,fix" %}
## Updates since the November release

New features, improvements and fixes released after the November 16 release. All of them are live.

### SMS

* Every SMS has an **SMS type**, **Marketing** or **Transactional**, that you choose in the SMS editor. A Marketing SMS follows your account's consent settings. A Transactional SMS is sent regardless of marketing consent. The type applies in the send wizard, automations and Journeys. See [Creating your first SMS](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/getting-started/campaign-basics/basics-creating-sms).

### Forms

* The Spreadsheet tab of a form report shows where each answer came from: the traffic source, marketing source, campaign and source detail. The columns are included in the export. See [Form reports](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/guides/guides/forms/form-reports).
* Images you upload to a form are saved in a hidden folder in **Files**. Large images no longer stop a form from being saved.

### Reports

* Shared report links use a new, more secure format. Links you copied before 8 December 2026 stop working on 1 March 2027. Copy the report's new link in the Shared Reports view, and replace the old link wherever you've posted or sent it. See [Shared reports](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/references/references/shared-reports).
* Clicks from more email security scanners, such as Hornetsecurity, are recognized as automated and left out of click counts. Scanner clicks counted before the fix were removed from email reports and contact activity.
* The device chart in the email report counts every opener. Opens from devices it can't identify count as **Other**, so the total matches the number of opened emails.
* In the Operational Report, the **Scheduled** tab of **Recent Sendouts** lists each scheduled email once, instead of once per contact waiting in an automation.

### Contacts

* When several contacts share an email address, every part of eMarketeer now picks the same contact. See [How contacts are matched](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/guides/contacts-lists/how-contacts-are-matched).
* When a question in a Meta (Facebook) lead form has the same name as a custom contact card field, the answer is saved to that field.
* Contact counts in the contact list load much faster on large accounts.

### Email

* Quick send in the send wizard takes at most five addresses and respects your contact limit.
* If your contacts' legal basis can't be verified against your CRM, the sendout is stopped instead of sent.

### SuperOffice

* In **Add to project**, project member functions are shown in folders when your SuperOffice function list uses groups.
* Contacts that a SuperOffice signal creates in eMarketeer get their legal basis from SuperOffice.
* Companies that a Journey creates in SuperOffice get the contact's country.

### Account and security

* If a company you belong to requires MFA, the MFA switch in **My Profile** is locked, and a line next to it names the company. See [Multi-factor authentication](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/references/references/accounts-auth/multi-factor-authentication).
* Only users with the Developer role can create, edit or delete component templates.
* On the contact card's Lead tab, only sales users see **Mark as lost** and **Hide lead**.
* **Create User** tells you why a user can't be created, for example when a user with that email address already exists.
* In dark mode (beta), the notification inbox follows the dark theme.

### Notable fixes

* Links in emails built through the Campaigns API no longer lead to an error page.
* A from address with capital letters in the domain, such as `info@Example.com`, is accepted when the domain is authenticated.
* Fixed an issue where **Required** on contact field questions in a form was in some cases not saved.
* Fixed an issue where "Set interest" automations did not update SuperOffice.
* Consent sync and contact export work again for SuperOffice on-premise installations whose firewall allows only 54.155.30.167.

<details>
<summary>Journeys</summary>

* A Journey's in-progress count goes down when you remove contacts from it.
* Pausing and reactivating a Journey no longer raises the **Done** count on wait steps.
* Journeys with steps that use a form answer condition can be activated again.
* The **Add to SuperOffice project** step works when no project member function is set.
* SuperOffice steps in a Journey update the SuperOffice person the contact is linked to, not another person with the same email address.

</details>

<details>
<summary>SuperOffice and CRM</summary>

* Updating a person in SuperOffice no longer writes the country code into the **County** field.
* The automation log shows the right result for SuperOffice automations. Failed actions are no longer reported as successful, and successful actions are no longer reported as failed.
* **Notify salesperson** in the new automation editor has the activity type list again.

</details>

<details>
<summary>Email and forms</summary>

* **Subscription category** in the email editor is a list of your categories again, instead of a text field.
* Opening a Mobile App page in the page editor no longer logs you out.
* Country values with several words, such as `united_states_of_america`, are saved to the contact when a form is submitted.

</details>
{% endupdate %}

{% update date="2026-11-16" tags="new-release,feature,improvement,fix" %}
## November release

This release brings an updated design to the email, landing page and SMS editors, and to the legacy form editor, and a dark mode you can try as a beta. It also makes campaigns and folders easier to work with, adds new SuperOffice options, and includes many fixes. The fixes released since the October 15 post are listed here too.

### Campaigns and navigation

* Move a whole folder to another folder, or to the top level, in Campaigns, Contacts and Journeys.
* The browser address now includes the folder, so you can bookmark a folder or share the link with a colleague.
* Open your favorite campaigns from the star icon next to the breadcrumbs.
* The sort order you choose in the Contacts, Campaigns and Journeys lists is remembered.
* When you hover over a campaign's name, an edit icon and **Rename campaign** appear, so it is clear how to rename it.
* Browser tabs show which page you are on, instead of only "eMarketeer".
* The email, landing page and SMS editors, and the legacy form editor, now match the new interface.

### SuperOffice

* **Add to project** can set the project member's function, such as Invited, Registered or Attended. If the contact is already in the project, the function is updated. This works in campaign automations and Journeys.
* The SuperOffice **Create Activity** Journey step has a title field, to match the activity in SuperOffice. A long description no longer spills into the title.
* Contact imports take the postal address from the company, unless **Use as postal address** is ticked on the contact in SuperOffice.
* Consent is set in SuperOffice when you share or import a contact, and kept in sync afterwards.

### Dark mode (beta)

* eMarketeer has a dark mode. Turn it on with the toggle in the top bar, and turn it off the same way.

### Forms

* The captcha is added to the last page of a form automatically. You no longer add it in the editor.
* The text of a consent question can contain links, for example to your privacy policy.
* The email address question can be optional, so people can answer without giving their email address.

### Email

* When you schedule an email, the checklist shows the scheduled date and time.

### SMS

* The SMS editor has an emoji menu, and newer emoji are supported.

### Journeys

* Journey steps and If/Else conditions can use **Outbound email** conditions, like segments.

### API

* Contacts API v2 has consistent ids, working pagination and the lists each contact belongs to. Version 1 still works but is deprecated.
* When you send an email to a contact list through the Campaigns API, you can skip contacts who already got it, like the **Exclude recipients who previously got this e-mail** send option.

### Notable fixes

* Contacts saved from a form or through the API no longer lose their custom field values when the email address contains a capital letter.
* The contact card no longer shows another contact's custom field values after you switch contacts.
* Genuine email clicks are no longer discarded as bot clicks when a mail scanner checks the links at the same time.
* The Journeys page loads even when one Journey has a step with a problem.
* Some UK mobile numbers saved without a country code are no longer treated as Swedish numbers.
* SMS short links now use https.

<details>
<summary>Contacts and imports</summary>

* The contact list keeps your search and filter when you reload the page.
* The contacts view refreshes by itself when an import finishes.
* XLS imports have the **First row is header** option, like CSV imports.
* Imports add the contacts to the list you choose.
* Lead score is included again when you export contacts.
* When you pick a component in an engagement filter, the newest components are listed first.
* Segment filters with "is not" conditions and a time frame are much faster on large accounts.
* The contact card says **Saved** only when a change is saved, and tells you when a save fails.
* Custom date fields in older formats are shown on the contact card instead of an empty field.
* Contact field groups show their fields again.
* A lead's stage and its stage history agree, and adding a lead no longer creates duplicate history entries.
* Contacts removed from a Journey on the contact card are no longer listed in the Journey.
* **More information** on the timeline works for all form answers, and form previews on the timeline open the form.

</details>

<details>
<summary>Email and SMS</summary>

* The email checklist counts contacts who are in more than one recipient source as duplicates.
* Email health names the exact subdomain that needs an SPF record.
* If consent can't be checked when an email is sent, the sendout stops instead of risking a send to contacts who withdrew consent.
* The SMS checklist leaves out contacts excluded by consent, the same way the sendout does.
* The new email dialog shows long names and domains in full.
* Creating an email with a subject line that is too long shows a message instead of doing nothing.
* The image picker in the email editor opens and loads images faster.
* Fixed an issue where form links in some emails showed an error instead of the form.

</details>

<details>
<summary>Forms</summary>

* Dragging fields in **Edit Contact Registration** reorders them again.
* A shared form report stays open until the end of its expiry day.
* A form answer delete that fails is shown as failed.

</details>

<details>
<summary>SuperOffice and CRM</summary>

* The SuperOffice web panel no longer keeps asking you to log in.
* The SuperOffice Create Activity Journey step works for contacts with an apostrophe in their email address.
* SuperOffice Create Task automations no longer skip every contact as "limited to once per contact".
* When SuperOffice automations can't run because the account is over its contact limit, the automation log shows the reason.
* The CRM timeline panel in SuperOffice and Dynamics no longer shows an error for some contacts.
* Creating a contact from the CRM panel explains why it failed when the CRM contact has no email address, and shows when it worked.
* You are told when a CRM import fails.
* Component reports can export contacts to CRM again.

</details>

<details>
<summary>Account and notifications</summary>

* Links in the notification inbox open the right page.
* Notifications and notification settings are shown in your language.
* Turning on MFA in your profile explains the next step, and the switch always matches whether MFA is enforced.
* Saving account settings no longer overwrites the account's mobile number with the Office fax field.

</details>
{% endupdate %}

{% update date="2026-10-23" tags="api,feature" %}
## New Campaigns API

The new Campaigns API lets your own systems work with campaign components. You can copy, rename and move emails, SMS, forms and landing pages, fill in the content of emails and landing pages, and send an email to a contact list, right away or at a scheduled time.

A typical use is to copy a template email, fill in its content blocks, and send the copy to a contact list. The Campaigns API uses the same API key as the other eMarketeer APIs.

See [API endpoints overview](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/references/apis-developer/api-endpoints-overview) for the endpoints, and the [Campaigns definition](https://api-doc.emarketeer.com/?urls.primaryName=Campaigns) in the API portal to browse and test the calls.
{% endupdate %}

{% update date="2026-10-15" tags="fix,improvement" %}
## Fixes and improvements since the October 2 release

Fixes and improvements released after the October 2 release. All of them are live.

### Notable fixes

* Submitting a legacy form with blank fields, such as name or mobile number, no longer removes that data from the contact card.
* Campaign automations can be opened and edited again.
* Fixed an issue where a Wait step with a decimal value, such as 1.5 hours, stopped the Journeys list from loading for the whole account.
* Excel exports of form answers now open correctly in Excel.
* **Select all** in campaign contacts now selects every contact, not only the first page. Bulk actions and exports now cover the full list.

<details>

<summary>Forms</summary>

* Rules on legacy forms now save correctly.
* The **Close form on date** setting now saves, whatever your date format or language.
* Fixed a captcha error that could stop legacy forms from being submitted.
* Fixed embedded forms that didn't load on some websites.
* The forms script loads faster on your website, which improves page speed scores.
* Legacy form reports: columns are clickable again and show the contacts who gave each answer. Questions with many options can be scrolled sideways again, and the campaign field is shown again.
* Form confirmation emails: font and colour settings now apply to the answers section. A new line in the text no longer causes an error.
* Form notifications now show question titles instead of internal question names.

</details>

<details>

<summary>Email</summary>

* The **Save** button in the email editor is no longer hidden at some window sizes or zoom levels.
* The **Preview email** button is back on the send page, so you can step through recipients before sending.
* Mail reports show correct unique counts while a sendout is still in progress.
* Fixed an issue where some users were logged out while editing certain emails.

</details>

<details>

<summary>Campaign automations</summary>

* Notifications addressed to several email addresses now work.
* The email screenshot in notifications is now a thumbnail and no longer covers the rest of the message.
* SuperOffice automations: the project and selection fields search for matches as you type. Create Sale, Create Task and Notify Salesperson now include the optional **Add to project/selection** field.

</details>

<details>

<summary>Journeys</summary>

* In a copied Journey, the SuperOffice **Add to project** and **Add to selection** steps can now be changed.

</details>

<details>

<summary>Contacts and imports</summary>

* A notification is now sent when a contact upload fails because the account has reached its contact limit.
* **View report** now works on notifications that arrive while the page is open.
* Segments saved before the update now work with export and bulk actions.
* SuperOffice on-premise imports show the selection name again instead of "SuperOffice7".
* Bulk actions and export on component reports now work the same way as in Contacts.

</details>

<details>

<summary>Other</summary>

* Several wording fixes in the interface.

</details>
{% endupdate %}

{% update date="2026-10-14" tags="new-release,feature" %}
## Connect Claude or ChatGPT to eMarketeer

You can now connect Claude or ChatGPT to your eMarketeer account and ask about your marketing in plain language. The assistant reads your reports, contacts, journeys, campaigns and forms. Marketing Users and Administrators can also ask it to make changes, such as creating a campaign or closing a form.

See [AI assistants](https://app.gitbook.com/s/0ywqCs3au1x0DqPhEJTR/integrations/ai-assistants) to get started.
{% endupdate %}

{% update date="2026-10-02" tags="new-release,feature,improvement,fix" %}
## The new eMarketeer

eMarketeer has been rebuilt with a new interface across the whole app. This is our biggest update since eMarketeer first launched, so this post covers the highlights rather than every change.

### Interface and language

* New interface and navigation across the app.
* The app is now fully available in Swedish, Norwegian, Danish and Finnish.
* Improved performance: pages and lists load faster.

### Help assistant

* A help assistant is now available inside the app. Ask questions in plain language and get answers from the documentation without leaving the page.

### Campaigns

* Redesigned and simplified campaign view.
* Improved folder management.
* Filter campaigns by creator, tags and latest activity.
* Search across campaigns and their components.

### Contacts

* New contact card with an overview of contact details at the top.
* Notes can now be added to contacts.
* New Journeys tab showing the current step for each journey the contact has not yet completed.
* The Lead tab is now always available, so a lead can be created from any contact card.
* The contact list now shows the newest contacts first by default.

<details>

<summary>Moved and renamed</summary>

* Saved filters are now called **Segments**.
* **Lead Scoring** and **Lead Streams** have moved to **Account Settings**.

</details>

<details>

<summary>Improved</summary>

* Tags can be created by typing directly on contacts and campaigns, with no need to set them up first.
* Files can be uploaded by drag and drop, and sorted and searched.
* Journeys can be organized into folders, with new filter and sort options.
* Columns on all four dashboards can now be sorted, pinned, removed and filtered.
* The default form language can now be set when you create a form.

</details>

<details>

<summary>Fixed</summary>

* Fixed an issue where SuperOffice activities created by campaign automations on new forms showed "Details not available" in the activity web panel.
* SuperOffice journey steps no longer match company records when looking up a contact by email.
* The "Create sale" journey step now fills in the sale text in SuperOffice.
* Failed journey steps now show a readable error message explaining the cause.
* Fixed an issue where the Telephone and Mobile number fields in forms showed a placeholder that could not be removed.
* Fixed an issue where hidden form questions with values were not saved.
* Fixed an issue where recently saved consents could be missed by the consent sync.

</details>
{% endupdate %}

{% update date="2026-04-14" tags="feature,improvement,fix,form,journey,integrations" %}
## Forms, Journeys, and Dynamics 365

### Forms

* Forms can now send confirmation emails on submission.
* Campaign fields and personalization tokens can now be used in forms.
* Additional language options added; default translations expanded.

### Journeys

* Journeys now report status per individual step.

### Dynamics 365

* Choose an owner when creating a lead in Dynamics.
* Lead ID from Dynamics is now shown on the contact card.
* Activities created with journey steps can now be scheduled.
* Share to CRM — eMarketeer contacts can now be shared or created in Dynamics.
* Web panels are now created automatically as Dynamics views on integration.

<details>

<summary>Fixed</summary>

* Fixed an issue where the "I'm not a robot" reCAPTCHA text was not translated with form language versions.
* Fixed a server error when adding large background images to forms.
* Resolved display issues with form themes.
* Fixed a duplicate email error in the form editor.
* Options now load correctly in custom contact card field dropdowns.
* Fixed an issue where journeys could get stuck in a loop on signal triggers.
* Improved journey conditional logic for contacts that have submitted the same form multiple times.
* Fixed a bug where if/else steps failed to save.
* Fixed an issue where the listing of Dynamics marketing lists was sometimes empty.
* Fixed an issue where Dynamics activities sometimes failed to be created.
* Fixed an issue where exporting contacts from the checklist to SuperOffice failed.
* Fixed an issue where campaign fields were not copied when duplicating a campaign.
* The deprecated old Zapier API endpoint has been removed.

</details>
{% endupdate %}

{% update date="2026-03-10" tags="feature,improvement,fix,new-release" %}
## Operational Report dashboard

A new Dashboard report gives you a full account-wide view of campaign activity.

* **Sendouts and Web Sessions** — a timeline of sendouts over time alongside website session data.
* **Recent Sendouts** — the five most recent email and SMS sendouts, plus upcoming scheduled sendouts.
* **Latest Form Submits** — the five latest form submissions with links to contacts.
* **Active Campaigns** — most recently active campaigns with links.
* **Recent Created work** — most recently created components.
* **Active Journeys** — most recently active journeys with links.

<details>

<summary>Improved</summary>

* Forms (not legacy) are now compliant by default with the European Accessibility Act.

</details>

<details>

<summary>Fixed</summary>

* Fixed UI issues with the email checklist.
* Fixed an issue where journeys failed to send emails.

</details>
{% endupdate %}

{% update date="2026-02-23" tags="feature,improvement,fix" %}
## Dynamics 365 journey steps, drilldown reports, and dashboard exports

### Dynamics 365 integration: six new journey steps

* Create/Update Lead
* Add Activity
* Add Lead activity
* Add Contact activity
* Add Lead to Marketing List
* Add Contact to Marketing List

### Reports

* **Email checklist contacts drilldown** — bulk actions and export directly from the checklist.
* **Dashboard report contacts drilldown** — click any number to see the identified contacts.
* **Dashboard report export** — export dashboard data.

<details>

<summary>Fixed</summary>

* Further improvements to the email domain authentication process.
* Fixed an issue where bulk actions failed to update legal basis.
* Improvements to the Traffic Analyzer drilldown panels while filtered.
* Manage automations now lists up to 50 contacts per page.
* The LinkedIn integration can now be connected to organisation Brand pages.
* Fixed an issue where the original traffic source was sometimes not set correctly.
* Fixed an issue where a paused SuperOffice automation did not resume after a contact was created in SuperOffice.
* The SuperOffice Legal basis sync now updates all SuperOffice contacts with a matching email address.

</details>
{% endupdate %}

{% update date="2026-01-26" tags="feature,improvement,fix" %}
## Traffic Analyzer drilldown and Email Reputation

* **Traffic Analyzer drilldown** — click any segment to view details or filter the entire report by that segment.
* **Email Reputation** — the Email Health report now includes a "Reputation findings" widget, reporting domain issues that may affect deliverability.

<details>

<summary>Improved</summary>

* Improvements to email domain authentication and validation — more scenarios covered, additional checks, and easier to restart.

</details>

<details>

<summary>Fixed</summary>

* Fixed a timezone mismatch between the contact timeline and the detailed event description.
* Fixed an issue where "Original Traffic Source" could be overwritten when a contact gained a "Created Source".

</details>
{% endupdate %}
{% endupdates %}
