---
hidden: true
description: >-
  Skapa en e-post i den nya e-postredigeraren. Låt eMMa, eMarketeers
  AI-assistent, skriva den utifrån en kort beskrivning, eller bygg den själv av
  block i ditt varumärkes stil.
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
  - email
---

# Skapa din första AI-e-post

Den här guiden visar hur du skapar en e-post i den nya e-postredigeraren och låter eMMa, eMarketeers AI-assistent, skriva den första versionen.

Den nya redigeraren bygger e-posten av färdiga block i ditt varumärkes färger, typsnitt och logotyp. eMMa kan skriva e-posten utifrån några rader, en webbsida eller en fil, eller så bygger du den själv.

{% hint style="info" %}
AI-e-post är i beta. Om du inte ser **AI Email (Beta)** under **Add component** är ditt konto inte med i betan än.
{% endhint %}

## Innan du börjar

* **En kampanj.** Du skapar e-posten i en kampanj. Se [Så här skapar du en ny kampanj](create-new-campaign.md).
* **Ett varumärke.** Varje AI-e-post får utseendet från ett varumärke. Öppna **Brands** i menyn och klicka på **New brand**. Skapa varumärket från din webbplats, så läser eMarketeer in din logotyp, dina färger och typsnitt, eller skapa det från grunden. Klicka sedan på **Save brand**.
* **AI-krediter.** När eMMa skriver eller ändrar e-posten används AI-krediter, och hon behöver minst 20 för att börja. Att skriva e-posten själv är gratis. Se [Krediter](../account-admin/credits.md).

{% stepper %}
{% step %}
### Lägg till en AI-e-post i kampanjen

Klicka på **Add component** på kampanjsidan och sedan på **AI Email (Beta)**. Dialogen **New AI email (Beta)** öppnas.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-placeholder.png" alt="Menyn Add component på kampanjsidan med AI Email (Beta)"></div>
{% endstep %}

{% step %}
### Namnge e-posten, välj varumärke och berätta för eMMa vad den ska handla om

* **Email name:** ett namn som hjälper dig att hitta e-posten senare. Dina kontakter ser det inte.
* **Brand:** varumärket vars färger, typsnitt och logotyp e-posten använder. Ditt standardvarumärke är förvalt.
* **Tell eMMa about it:** några rader om vad e-posten ska säga. Du kan också klistra in en länk till en webbsida, så läser eMMa sidans text och bilder.
* **+**: lägg till upp till tre filer som eMMa kan läsa, till exempel en PDF, en Word- eller Excel-fil eller en bild. Varje fil kan vara upp till 3,5 MB.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-placeholder.png" alt="Dialogen New AI email (Beta) med ett e-postnamn, ett varumärke, en kort beskrivning till eMMa och en bifogad fil"></div>

Välj sedan hur du vill börja:

* **Let eMMa write it:** eMMa skriver en första version. Knappen fungerar när du har skrivit något eller lagt till en fil.
* **I'll write it myself:** öppnar en tom e-post i ditt varumärkes stil. Inga krediter används.
{% endstep %}

{% step %}
### Låt eMMa skriva den första versionen

Redigeraren öppnas, och eMMa arbetar i chatten till höger. E-posten visas när hon är klar, och hon talar om att den första versionen är färdig.

Ladda inte om sidan medan eMMa skriver. Om du gör det förblir e-posten tom, och krediterna används ändå.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-placeholder.png" alt="E-postredigeraren med blockbiblioteket till vänster, e-posten som eMMa skrev i mitten och eMMa-chatten till höger"></div>
{% endstep %}

{% step %}
### Granska och redigera e-posten

Redigeraren har tre delar:

* **Vänster:** fliken **Content** med färdiga block, och fliken **Styles** med ditt varumärkes färger och typsnitt.
* **Mitten:** e-posten. Fliken **Settings** ovanför den innehåller e-postinställningarna.
* **Höger:** eMMa, AI-assistenten.

Om du vill ändra ett block själv klickar du på det i e-posten. Blockets fält öppnas till vänster, där du redigerar text, länkar, bilder och knappar. Om du vill lägga till ett block drar du det från **Content** till e-posten. Använd knapparna på ramen runt ett markerat block för att flytta, duplicera eller ta bort det.

Om du vill att eMMa ändrar e-posten skriver du vad du vill i **Ask eMMa…**, till exempel "Gör inledningen kortare". Om ett block är markerat ändrar eMMa bara det blocket. Stäng meddelandet ovanför chattrutan om du vill att hon ska arbeta med hela e-posten igen. Varje meddelande till eMMa använder AI-krediter.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-placeholder.png" alt="Ett markerat block med sina fält till vänster och ett meddelande i eMMa-chatten om att hennes ändringar gäller det blocket"></div>

Färger och typsnitt kommer från varumärket. Om du vill ändra dem redigerar du varumärket under **Brands**, eller väljer ett annat varumärke på fliken **Styles**.
{% endstep %}

{% step %}
### Fyll i e-postinställningarna

Klicka på fliken **Settings** ovanför e-posten och fyll i:

* **Subject line:** krävs innan du kan testa eller skicka e-posten.
* **From name** och **From address:** välj domänen bland dina godkända e-postdomäner. Se [Lägg till e-postdomän](../email-deliverability/authorize-email-domain.md).
* **Email type:** en **Marketing**-e-post följer dina kontakters samtycke till marknadsföring. En **Transactional**-e-post skickas oavsett samtycke till marknadsföring.
* **Valfritt:** **Preheader**, **Reply-to address**, **Subscription category** och **Language**. Language anger språket för de texter som eMarketeer lägger till i e-posten, till exempel avregistreringslänken.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/basics-creating-ai-email-placeholder.png" alt="Fliken Settings med ämnesrad, avsändare, e-posttyp och övriga e-postinställningar"></div>

Klicka på **Save**.
{% endstep %}

{% step %}
### Testa och skicka

Använd knapparna **Desktop** och **Mobile**, eller **Preview**, för att se hur e-posten ser ut. Klicka på **Test Send** för att skicka en testkopia till dig själv. Om e-posten inte är klar talar meddelandet om vad som saknas, till exempel ämnesraden.

När e-posten är klar klickar du på **Send email**, väljer mottagare och skickar direkt eller schemalägger utskicket. eMMa skickar aldrig e-posten åt dig.
{% endstep %}
{% endstepper %}

## Om något inte fungerar

* **Båda skapa-knapparna är gråa.** Ditt konto har inget varumärke än. Klicka på **Go to Brands** och skapa ett.
* **Let eMMa write it är grå.** Skriv något i rutan eller lägg till en fil. Om själva rutan är grå har du färre än 20 AI-krediter. Köp krediter, eller klicka på **I'll write it myself**.
* **eMMa struntade i din webbsida.** Hon kunde inte öppna den, till exempel för att den kräver inloggning. Klistra in texten i stället, eller lägg till en fil.
* **Din fil godtogs inte.** eMMa läser PDF-, Word-, Excel-, CSV-, text- och bildfiler på upp till 3,5 MB, högst tre åt gången.
