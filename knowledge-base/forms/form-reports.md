---
description: >-
  Find the answers people submitted to a form. The Summary tab charts the
  answers to each question, and the Spreadsheet tab lists every answer with its
  source.
---

# Form reports

Every form has a report with the answers people have submitted. This article shows how to open it and what the Summary and Spreadsheet tabs show.

Use the report to follow up on registrations, read survey results, or export answers to use in other tools. It covers forms made in the current form editor. Legacy forms have a different report.

## Open a form's report

1. Open the campaign that contains the form.
2. In the Components view, click **Reports** (the clipboard icon) on the form's card. You can also open the card's More actions menu (three dots) and choose **Reports**.

The report has two tabs: **Summary** and **Spreadsheet**. The **Report** menu next to the form name takes you to the form's other views: **Shared Reports**, **Edit Form**, **Open/Close Form** and **Publish Form**.

To see the answers of one contact, open the contact card and go to the **Timeline** tab. Find the form submission and click **More information**.

## The Summary tab

The Summary tab shows one card per question, with a chart of all the answers to it.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/form-reports-summary-tab.png" alt="The Summary tab of a form report, with a word cloud for a text question, pie charts for two consent questions and a chart of the languages used"></div>

* Questions with set options, such as checkboxes, show a chart. Use the menu on the card to switch between **Pie**, **Bar** and **Doughnut**.
* Text questions show a **Wordcloud** of the words used most. Choose **Texts in table** to read the answers in full.
* **Language** shows which language respondents used. You can show it as a chart or a table, and change the sort order.

A question that nobody has answered shows "There are no results yet".

## The Spreadsheet tab

The Spreadsheet tab lists every answer in a table, one row per answer. The columns are the form's questions, then **Date Submitted**, **Language** and the five source columns described below.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/form-reports-spreadsheet-source-columns.png" alt="The Spreadsheet tab of a form report with the export buttons, the Date Submitted column and the five source columns, from Traffic source to Taken from"></div>

* **Search:** the search box above the table searches all answers. Each column also has its own search box.
* **Sort and arrange:** click the arrows in a column header to sort by that column. Drag the move icon to put the column in another place.
* **Hide a column:** click the eye icon in its header. To bring it back, use **Show column**. eMarketeer remembers your hidden columns for that form, in that browser.
* **Rows per page:** choose how many answers to show with **Show … entries**, and use the arrows to page through them.
* **Change Locale:** for a form in more than one language, shows the question titles in another language.
* **Export:** click **PDF**, **Excel** or **CSV** to download the answers. The Excel and CSV files include the columns that are shown, with their full values.

To delete an answer, click **⋯** at the start of its row. See [How to delete a form answer](how-to-delete-a-form-answer.md).

A form with no answers shows "No answers yet".

## See where each answer came from

The last five columns show where each answer came from when it was sent. Use them to see which campaigns and channels bring in answers, for example to match form answers against sales.

| Column | What it shows |
| --- | --- |
| **Traffic source** | The channel, for example Paid Search, Email Marketing, Organic Search or Direct Traffic. |
| **Marketing source** | What sent the visitor: the source tag on the link (for example "adwords"), the social site, the referring domain, the AI service or the search engine. |
| **Campaign** | The campaign tag on the link (`utm_campaign`). |
| **Source detail** | The content tag on the link (`utm_content`). |
| **Taken from** | Where eMarketeer found the source: **Form page link** or **Latest website visit**. |

The names match the [Traffic Analyzer](../dashboards/traffic-analyzer.md). An empty value shows "–" in the table and an empty cell in the export.

### How eMarketeer finds the source

When someone submits the form, eMarketeer uses the first of these that exists:

1. The campaign tags (UTM tags) on the link to the page with the form. **Taken from** shows **Form page link**.
2. The visitor's current website visit, from the eMarketeer [Web Tracker](../../documentation/web-tracker/). **Taken from** shows **Latest website visit**.
3. The page that linked to the form page, or **Direct Traffic** when there is none. **Taken from** shows **Latest website visit**.

Campaign tags on the link don't need tracking consent, so they're saved also for visitors who decline tracking. For a form embedded on your website, eMarketeer reads the tags on the website page that shows the form.

The source is saved with the answer and never changes, even if the contact later visits from another channel.

### Older answers

* Answers from before 15 April 2025 have no saved source. They show "No source".
* Answers from before 17 October 2025 have no saved campaign tags. For Paid Search, Email Marketing and Other Campaigns, they show "–" in **Marketing source** and **Campaign**.

## Share the report

To give people outside eMarketeer a live view of the answers, open the **Report** menu and choose **Shared Reports**. Shared form reports show the source columns too. See [Shared Reports](../../documentation/shared-reports.md).
