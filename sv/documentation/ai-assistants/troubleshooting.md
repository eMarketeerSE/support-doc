---
description: Lösningar på vanliga problem när du använder eMarketeer från Claude eller ChatGPT.
---

# AI-assistenter: felsökning

Lösningar på de vanligaste problemen när du använder eMarketeer från en AI-assistent.

## Claude säger "Organization owner must add this for the team"

Ditt företag hanterar Claude, så bara en ägare kan lägga till kopplingar. Du behöver inte lägga till en egen. Öppna **Customize** i Claude, välj **Connectors** och sedan **Yours**. Välj eMarketeer-kopplingen som din organisation har lagt till och välj **Connect**. Om den inte finns där ber du ägaren av er Claude-organisation att lägga till den. Se [Koppla Claude till eMarketeer](connect-claude.md).

## Du kan inte logga in med Microsoft eller SuperOffice

Kopplingen stöder bara inloggning med e-postadress och lösenord. Logga in med din e-postadress och ditt lösenord för eMarketeer. Om du inte har något lösenord, fråga din administratör.

## Assistenten säger att den inte kan göra ändringar

För att ändra saker, till exempel skapa en kampanj eller tagga en kontakt, behöver du rollen Marketing User eller Administrator på det kontot. Om du inte har någon av rollerna på något av dina konton erbjuder assistenten inte de här åtgärderna alls. Be din administratör om rollen.

## Fel konto svarar, eller kontot är inte tillgängligt

Du tillhör flera konton, så assistenten behöver veta vilket du menar. Ange kontot i din fråga, eller fråga: "Vilka eMarketeer-konton har jag åtkomst till?"

## En kontakt hittas inte

Assistenten hittar kontakter på deras exakta e-postadress. Kontrollera stavningen av adressen och försök igen.

## Inga besökssiffror per sida för äldre datum

Besökssiffror per sida finns från och med den 2 oktober 2026. De kräver också att Web Tracker finns på din webbplats. Se [Installera Web Tracker-skriptet på din webbplats](../../documentation/web-tracker/installing-the-web-tracker-script-on-your-website.md).

## Kopplingen slutade fungera

Koppla från eMarketeer i assistentens inställningar och anslut sedan igen. Se [Koppla Claude till eMarketeer](connect-claude.md) eller [Koppla ChatGPT till eMarketeer](connect-chatgpt.md).

Om ditt konto kräver multifaktorautentisering (MFA) och du inte har konfigurerat den slutar kopplingen fungera. Logga in i eMarketeer i en webbläsare, konfigurera MFA och anslut sedan igen. Se [Multi-factor authentication](../accounts-auth/multi-factor-authentication.md).

## Fortfarande problem

Kontakta eMarketeers support. Berätta vilken assistent du använde, när det hände, vilket konto du frågade om och vad du frågade.
