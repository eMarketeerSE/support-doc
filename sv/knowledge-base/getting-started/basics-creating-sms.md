---
description: >-
  En steg-för-steg-guide för att skapa ett SMS i eMarketeer och förbereda det
  för utskick.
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
  - sms
---

# Skapa din första SMS

{% hint style="warning" %}
För att skapa ett nytt SMS måste du skapa en kampanj först.
{% endhint %}

Den här guiden tar dig genom hur du skapar en SMS i eMarketeer — för att lansera en app, informera om ett event eller någon annan användning.

Att skicka SMS är bara några få steg när meddelandet är uppsatt. När du är klar med guiden har du ett meddelande redo att skickas.

{% stepper %}
{% step %}
### Lägg till SMS:et från kampanjsidan

Klicka på **Add Component** på kampanjsidan och sedan på **SMS**.

* Om du behöver skapa kampanjen först, se [Så här skapar du en ny kampanj](create-new-campaign.md).

<div align="left" data-with-frame="true"><img src="../../.gitbook/assets/basics-creating-sms-add-component-sms.png" alt="Menyn Add Component på kampanjsidan med SMS markerat"></div>
{% endstep %}

{% step %}
### Fyll i inställningar, välj en mall och skapa SMS:et

<div align="left" data-with-frame="true"><img src="../../.gitbook/assets/basics-creating-sms-add-sms-dialog.png" alt="Dialogrutan Add SMS med namnfält och mallval"></div>

**Inställningar**

* **Name your SMS:** Ge SMS:et ett unikt namn så att du hittar det senare. Beskriv syftet i kampanjen — till exempel "Inbjudan" för en eventinbjudan. Bara du ser namnet; det visas inte för dina kontakter.

**Mall**

Välj en mall från någon av flikarna som utgångspunkt. Den här guiden använder **Mobile App Delivery**. Egna mallar som sparats på ditt konto visas under **My Templates**.

**Skapa SMS-komponent**

När inställningar och mall är klara klickar du på **Create** för att skapa komponenten.
{% endstep %}

{% step %}
### SMS-redigeraren

När du klickat på **Create** öppnas redigeraren. Du skriver meddelandet i rutan **Message** i mitten. **Preview** till höger visar hur det ser ut på en telefon.

Panelen till vänster innehåller resten av inställningarna:

* **Sender ID** — namnet på avsändaren som visas på mottagarens telefon. Standard är `eMarketeer`. Du kan begära ett eget Sender ID — se [den här artikeln](../../documentation/email-sms/sender-id.md).
* **SMS type** — avgör vilka kontakter som kan få SMS:et. Välj en typ innan du skickar.
  * **Marketing** — SMS:et följer kontots samtyckesinställningar. Kontakter som har återkallat sitt samtycke till marknadsföring får det inte.
  * **Transactional** — SMS:et skickas oavsett marknadsföringssamtycke. Använd det bara när kontakten verkligen behöver informationen, till exempel en bekräftelse.

  Typen gäller överallt där SMS:et skickas: i utskicksguiden, i automatiseringar och i Journeys.
* **Test send** — skicka SMS:et till ditt eget mobilnummer för att se hur det ser ut när det kommer fram. Länkar i test-SMS fungerar inte — skicka SMS:et på vanligt sätt om du behöver testa länkar.

<div align="left" data-with-frame="true"><img src="../../.gitbook/assets/basics-creating-sms-editor-sms-type.png" alt="SMS-redigeraren med infogningsverktyg, Sender ID, SMS type och testskick till vänster, meddelanderutan i mitten och en telefonförhandsvisning"></div>
{% endstep %}

{% step %}
### Redigera SMS-innehållet

Skriv meddelandet i rutan **Message**. Under **Insert** i panelen till vänster använder du **Personalize** för att lägga till personaliserad text som kontaktens förnamn, **Insert link** för att lägga till en länk och **Emoji** för att lägga till en emoji.

Under rutan ser du hur många tecken som finns kvar, hur många SMS meddelandet delas upp i och vilken teckenuppsättning det använder: GSM eller Unicode. En emoji gör att meddelandet byter till Unicode. Ett Unicode-SMS rymmer färre tecken, så meddelandet kan behöva fler delar.

Om meddelandet är personaliserat varierar längden för varje kontakt, så siffrorna är ungefärliga.

Länkar till andra eMarketeer-komponenter personaliseras per kontakt. Om du till exempel skickar en länk till en mobilappskomponent för ett event kan den innehålla en unik QR-kod eller bricka som kontakten använder för att identifiera sig på eventet.

Klicka på **Done editing** för att spara dina ändringar.
{% endstep %}

{% step %}
### Skicka ditt SMS

Att skicka en SMS fungerar i stort sett som att skicka en e-post och har många av samma alternativ. Se [Så här skickar du en e-post](basics-send-email.md) för en fullständig genomgång.

Utskicksguiden visar den SMS-typ du valde. Om du vill ändra den öppnar du SMS:et i redigeraren.

Telefonnummer måste innehålla landskod och följa [standardformat](../../documentation/email-sms/mobile-number-validation.md) innan du skickar. Till exempel: `+46701231231`.
{% endstep %}
{% endstepper %}
