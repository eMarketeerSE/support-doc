---
description: Fixes for common problems when using eMarketeer from Claude or ChatGPT.
---

# AI assistants: troubleshooting

Fixes for the most common problems when you use eMarketeer from an AI assistant.

## Claude says "Organization owner must add this for the team"

Your company manages Claude, so only an owner can add connectors. You don't need to add your own. In Claude, open **Customize**, select **Connectors**, then **Yours**. Select the eMarketeer connector your organization added and choose **Connect**. If it isn't there, ask your Claude organization owner to add it. See [Connect Claude to eMarketeer](connect-claude.md).

## You can't log in with Microsoft or SuperOffice

The connector supports only email and password logins. Log in with your eMarketeer email address and password. If you don't have a password, ask your administrator.

## The assistant says it can't make changes

Changing things, such as creating a campaign or tagging a contact, needs the Marketing User or Administrator role on that account. If you have neither role on any of your accounts, the assistant doesn't offer these actions at all. Ask your administrator for the role.

## The wrong account answers, or the account isn't available

You belong to several accounts, so the assistant needs to know which one you mean. Name the account in your request, or ask: "Which eMarketeer accounts do I have access to?"

## A contact can't be found

The assistant finds contacts by their exact email address. Check the spelling of the address and try again.

## No website page figures for older dates

Visit figures per page start on 2 October 2026. They also need the web tracker on your website. See [Installing the web tracker script on your website](../../documentation/web-tracker/installing-the-web-tracker-script-on-your-website.md).

## The connector stopped working

Disconnect eMarketeer in your assistant's settings, then connect again. See [Connect Claude to eMarketeer](connect-claude.md) or [Connect ChatGPT to eMarketeer](connect-chatgpt.md).

If your account requires multi-factor authentication and you have not set it up, the connector stops working. Log in to eMarketeer in a browser, set up multi-factor authentication, then connect again. See [Multi-factor authentication](../accounts-auth/multi-factor-authentication.md).

## Still stuck

Contact eMarketeer support. Tell us which assistant you used, when it happened, which account you asked about and what you asked.
