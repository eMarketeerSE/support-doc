---
description: >-
  Multi-factor authentication (MFA) lägger till ett andra verifieringssteg vid
  din inloggning till eMarketeer för att skydda ditt konto mot obehörig åtkomst.
---

# Multi-factor authentication

Den här artikeln förklarar hur MFA fungerar och hur du aktiverar det för dig själv eller framtvingar det för hela kontot.

## Vad MFA är

MFA kräver två eller fler verifieringsfaktorer innan åtkomst till en resurs ges. Istället för enbart användarnamn och lösenord frågar MFA också efter ytterligare en faktor, vilket minskar risken för en lyckad attack.

## Så fungerar MFA

MFA fungerar genom att kräva extra verifieringsinformation. En vanlig faktor är ett engångslösenord (OTP) — en kod på 4 till 8 siffror som levereras via e-post, SMS eller en mobilapp. En ny kod genereras periodiskt eller varje gång du loggar in. En angripare skulle behöva både ditt lösenord och åtkomst till din MFA-validator (mobilnummer, mobil enhet eller e-postkonto) för att ta sig in.

## Aktivera MFA för ditt användarkonto

1. Klicka på din avatar uppe till höger och välj **My Profile**.
2. Öppna fliken **Security** och slå på **Multi-factor authentication**.

MFA är inaktiverat som standard om inte din administratör har framtvingat det för alla på kontot. Nästa gång du loggar in ombeds du att konfigurera din authenticator. För att göra det nu, logga ut och logga in igen.

## Framtvinga MFA för alla användare på ditt konto

Administratörsbehörighet krävs.

1. Gå till **Account settings** i eMarketeer och öppna **User Accounts**.
2. Aktivera alternativet att framtvinga MFA för alla användare.

När det är framtvingat konfigurerar varje användare som loggar in med e-postadress och lösenord MFA vid sin nästa inloggning. Konfigurationen startar direkt efter lösenordet. MFA förblir sedan aktiverat för den användaren i alla konton som användaren tillhör.

Användare som loggar in via SuperOffice eller Microsoft ombeds inte att konfigurera MFA. Deras identitetsleverantör hanterar MFA.

En ansluten AI-assistent, till exempel Claude eller ChatGPT, slutar fungera för en användare som inte har konfigurerat MFA. Användaren loggar in i eMarketeer i en webbläsare, konfigurerar MFA och ansluter assistenten igen.

## Återställ MFA för en användare

Om en användare inte längre kan logga in med sin authenticator-app, till exempel efter att ha bytt till en ny telefon, kan en administratör återställa användarens MFA. Se [Återställ MFA för en användare (administratör)](../../knowledge-base/account-admin/reset-mfa-for-a-user.md).
