---
description: >-
  How SMS and AI credits work in eMarketeer: the monthly free quota, buying
  credits, automatic refill, what credits are used for and when AI credits
  expire.
---

# Credits

Credits pay for sending SMS and for using AI features in eMarketeer. This article explains how they work, how the free quota is used and how to buy more.

You find your credits under **Account Settings** → **Credits**. Everyone on the account can see the balances, but only administrators can buy credits.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/credits-account-settings-credits-page.png" alt="Credits page in Account Settings with an SMS credits card, an AI credits card and the transaction history filters"></div>

## SMS credits and AI credits

Your account has two separate pools of credits:

* **SMS credits** pay for SMS messages, both in campaigns and in transactional messages.
* **AI credits** pay for AI features, such as drafting and generating content.

The pools are kept apart. You can't use SMS credits for AI features or AI credits for SMS, and you can't move credits from one pool to the other.

Each card shows the credits **Available now**: your remaining free quota for the month plus the credits you've bought.

## What credits are used for

### SMS

Every SMS you send uses SMS credits. What a message costs depends on:

* **Its length.** A long message is split into several parts, and each part costs credits.
* **Its destination.** Messages to other countries usually cost more than messages within Sweden.

That's why one SMS usually costs more than one credit.

If you run out of SMS credits during a campaign, eMarketeer sends to as many recipients as your credits cover. The rest aren't sent, and the campaign report marks them as credit denied. Buy more credits before you send to them again.

### AI

AI credits are used whenever an AI feature does work for you, for example when you:

* ask eMMa, the AI assistant
* create email content with AI
* generate a custom content block
* scan your website to create a brand kit
* extract content from a web page

Creating or editing a brand kit by hand is free.

What a task costs depends on how much work it takes. A short request may use a few credits, and a larger task many more. The transaction history shows what each task cost.

### Minimum needed to use AI tools

You need at least 20 AI credits available to start an AI tool. With fewer, the tool doesn't start and tells you that you're out of AI credits. Administrators also get a link to buy more.

## How the free quota works

Your plan includes a number of free AI credits each month. The amount depends on your plan.

{% hint style="info" %}
The free quota only applies to AI credits. Plans don't include free SMS credits, so you buy all your SMS credits.
{% endhint %}

* The free quota is always used first. Credits you've bought are only used once this month's free quota runs out.
* The free quota resets at midnight, Swedish time, on the 1st of every month. This applies to monthly and yearly plans alike.
* Unused free credits don't carry over to the next month.

After the free quota, eMarketeer uses the AI credits that expire soonest. It makes no difference whether you bought them or eMarketeer granted them to you.

## Buy credits

You need to be an administrator to buy credits.

1. Click the gear icon at the top right and select **Account Settings**.
2. Open **Credits** in the left menu.
3. Click **Buy SMS credits** or **Buy AI credits**.
4. Pick a package or enter your own amount. You can buy 100 to 100,000 AI credits, in steps of 100. You can buy 1,000 to 1,000,000 SMS credits, in steps of 1,000.
5. Check your balance after the purchase and the total, then click **Continue to payment**.
6. Pay on the next step.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/credits-buy-ai-credits-dialog.png" alt="Buy AI credits dialog with three packages, a field for your own amount, the balance after purchase, the valid-until date and the total"></div>

The dialog shows the price in your account's currency, excluding VAT. Your credits are added as soon as the payment is confirmed.

## Set up automatic refill

Instead of buying credits by hand, you can let eMarketeer buy credits automatically when your balance runs low. Refills are charged to a card registered on the account.

1. On the SMS credits or AI credits card, click **Set up automatic refill**.
2. If the account has no card registered, click **Add a card** and add one first.
3. In **Refill when balance drops below**, enter the balance that should trigger a refill. eMarketeer checks your balance every few minutes.
4. In **Credits per refill**, enter how many credits to buy each time.
5. In **Monthly spending limit**, enter the most automatic refill may spend in a calendar month, excluding VAT. The limit resets on the 1st of every month.
6. Check the summary at the top of the dialog, then click **Turn on automatic refill**.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/credits-automatic-refill-dialog.png" alt="Automatic refill for AI credits dialog with a prompt to add a card, a summary of the settings, and fields for the refill level, credits per refill and monthly spending limit"></div>

Each automatic purchase shows up in the transaction history. Administrators get a notification with the amount and the cost.

Automatic refill pauses if it reaches the monthly limit, or if your card is declined. All administrators are notified, and the Credits page shows why it paused. Raise the limit or update the card, and automatic refill resumes on its own.

You can turn automatic refill off at any time. Turning it off doesn't buy anything.

## When credits expire

* **Free AI credits** expire at the end of each month.
* **AI credits you buy** are valid for 12 months from the purchase date. The buy dialog shows the date under **Valid until**.
* **AI credits that eMarketeer grants you**, for example after a support case, can be valid for a shorter time.
* **SMS credits** never expire.

eMarketeer uses the AI credits that expire soonest first. You get a reminder 30 days and 7 days before AI credits expire, and the AI credits card shows when credits are about to expire. Expired credits are removed and can't be restored.

If your subscription ends, unused credits are not refunded.

## Transaction history

**Transaction history**, at the bottom of the Credits page, lists every change to your credits. That includes purchases, usage, automatic refills, credits granted by eMarketeer, refunds and expired credits.

Each row shows the date, the user, a description, the pool, the amount and the balance after the change. Click the arrow at the start of a row to see more.

To find a transaction:

* Use the arrows next to the month to move between months.
* Use **User** to show one user's transactions.
* Use **Type** to show one kind of transaction.
* Click **All**, **SMS** or **AI** to show one pool.

## Notifications

eMarketeer notifies you in the Inbox when your credits run low or run out, and before AI credits expire. Each notification links to the Credits page. See [Notification system](../../documentation/notification-system.md).
