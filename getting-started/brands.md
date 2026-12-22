---
description: >-
  Create a brand with your logo, colours and fonts. eMarketeer uses it to give
  AI emails, email templates and campaigns your look.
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
---

# Set up your brand

This guide shows you how to create a brand in eMarketeer and set its logo, colours and fonts.

A brand holds your company's look. AI emails, the brand's email templates and eMMa use it, so your emails match your website without extra design work. You can have more than one brand, for example one per company or product.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-brand-page.png" alt="The Brands page with two brands and New brand, and the Company, Look and Templates tabs of the open brand"></div>

## Create a brand

1. Click **Brands** in the menu.
2. Click **New brand**, then choose how to start:
   * **From website:** enter your website address and click **Scan**. eMarketeer reads your logo, colours and fonts from the site. This uses AI credits. See [Credits](../knowledge-base/account-admin/credits.md).
   * **From scratch:** start with an empty brand and fill it in yourself. This is free.
3. Review the **Company** and **Look** tabs. If you started from your website, eMarketeer has already filled them in. Check that the brand is right, and adjust what you need.
4. Click **Save brand**.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-new-brand-menu.png" alt="The New brand menu with From website and From scratch boxed"></div>

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-scan-from-website.png" alt="The Scan from website panel with a website address and the Scan button"></div>

## Company

The **Company** tab holds information about your company, such as its name and what it does. eMMa uses it as context, so the emails she writes fit your business. If you created the brand from your website, the tab is already filled in. You can change it at any time.

## Look

On the **Look** tab, you set how the brand's emails look.

* **Logo:** upload your logo. It appears in email headers, landing pages and other templates. The recommended size is 800 × 220 px.
* **Fonts:** the fonts of the brand's emails. Pick a built-in font, or upload your own as OTF, TTF or WOFF2 files of up to 3 MB each. Add Regular, Bold and their italics.
  * For each font, pick a **Fallback**. Gmail, Outlook for Windows and other apps without web fonts show the fallback instead.
  * If you created the brand from your website and it uses a custom web font, one that isn't freely available such as on Google Fonts, upload the font files with **Add files** next to the font. Otherwise the font won't work in your emails.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-look-logo-fonts.png" alt="The Look tab with the brand logo and the Inter font with its fallback"></div>

* **Colours, text and buttons:** on the **Content**, **Accent**, **Header** and **Footer** tabs, you set:
  * the colours for the background, headings, body text and links;
  * the heading and body fonts with their size and weight;
  * the button style.

  **Preview** shows an email with your choices.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-look-colours.png" alt="The Content tab with colours, typography and button style, and the email preview on the right"></div>

## Templates

Each brand has its own email templates on the **Templates** tab.

Templates keep different types of emails consistent, such as newsletters or event invitations. A template is a set of blocks — the parts an email is built from, such as a header, a stories block or a footer — in a fixed order.

When you create an AI email with that brand, its templates show under **Start from**. See [Creating your first AI email](../knowledge-base/getting-started/basics-creating-ai-email.md).

### How eMMa uses a template

When an email starts from a template, eMMa keeps the template's blocks: the same block types, in the same order. She writes your brief into those blocks as new content, instead of swapping them for other blocks. Blocks you haven't pinned or locked carry no special weighting. eMMa keeps them because the template defines them, not because she scores them.

She changes the structure only when the brief calls for it:

* She adds a block only if the brief has content that none of the existing blocks can hold.
* She removes a block only if the brief leaves nothing to put in it.
* She makes a structural change when you ask for one, for example "remove the FAQ" or "turn the stories into a features block".

eMMa chooses block types freely only when the email is empty and there is no template. Then she picks from the whole block library, guided by your brief, your account's context and your AI instructions.

### Pin and lock blocks

Pinning and locking blocks controls what eMMa may change:

* **Pinned blocks** stay where they are. eMMa adds new blocks only between the top and bottom pinned blocks, never outside them.
* **Locked blocks** can't be edited by eMMa. They stay exactly as they are.

You pin or lock from the top and bottom of the email inward. You can pin or lock the top block, the bottom block, and any block next to one that is already pinned or locked.

### Who can manage templates

Administrators and Developers can create, edit, copy and delete templates, and copy a template to another brand. Other users can only see them.

## The default brand

One brand is your default, marked **Default** on its card. New campaigns and new AI emails start with it selected. To make another brand the default, open it and click **Default**.

## Use a brand in a campaign

Each campaign can have a brand. New emails in the campaign use it, and you pick it when you [create the campaign](../knowledge-base/getting-started/create-new-campaign.md).

To change it later, click the brand next to the campaign name. Emails already in the campaign keep their look, and new emails use the new brand. A campaign doesn't need a brand, but AI emails do. See [Campaign Interface explained](../knowledge-base/campaigns/campaign-interface-explained.md).
