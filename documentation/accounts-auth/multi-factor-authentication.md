---
description: >-
  Multi-factor authentication (MFA) adds a second verification step to your
  eMarketeer login to protect your account from unauthorised access.
---

# Multi-factor authentication

This article explains how MFA works and how to enable it for yourself or enforce it across your account.

## What MFA is

MFA requires two or more verification factors before granting access to a resource. Instead of only a username and password, MFA also asks for an additional factor, which reduces the risk of a successful attack.

## How MFA works

MFA works by requiring extra verification information. A common factor is a one-time password (OTP) — a 4 to 8 digit code delivered via email, SMS, or a mobile app. A new code is generated periodically or each time you sign in. An attacker would need both your password and access to your MFA validator (mobile number, mobile device, or email account) to get in.

## Enable MFA for your user account

1. Click your avatar at the top right and choose **My Profile**.
2. Open the **Security** tab and switch on **Multi-factor authentication**.

MFA is set to disabled by default unless your administrator has enforced it for everyone on the account. The next time you sign in, you are prompted to configure your authenticator. To do it now, sign out and sign back in.

## Enforce MFA for all users on your account

Administrator privileges are required.

1. In eMarketeer, go to **Account settings** and open **User Accounts**.
2. Enable the option to enforce MFA for all users.

When enforced, every user who logs in with an email address and password sets up MFA at their next login. The setup starts right after the password. MFA then stays on for that user in every account they belong to.

Users who log in through SuperOffice or Microsoft are not asked to set up MFA. Their identity provider handles MFA.

A connected AI assistant, such as Claude or ChatGPT, stops working for a user who has not set up MFA. The user logs in to eMarketeer in a browser, sets up MFA and connects the assistant again.

## Reset MFA for a user

If a user can't sign in with their authenticator app any more, for example after switching to a new phone, an administrator can reset their MFA. See [Reset MFA for a user (administrator)](../../knowledge-base/account-admin/reset-mfa-for-a-user.md).
