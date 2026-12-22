---
description: >-
  Skapa ett varumärke med din logotyp, dina färger och typsnitt. eMarketeer
  använder det för att ge AI-e-post, e-postmallar och kampanjer ditt utseende.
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

# Skapa ditt varumärke

Den här guiden visar hur du skapar ett varumärke i eMarketeer och anger dess logotyp, färger och typsnitt.

Ett varumärke rymmer ditt företags utseende. AI-e-post, varumärkets e-postmallar och eMMa använder det, så att din e-post matchar din webbplats utan extra designarbete. Du kan ha flera varumärken, till exempel ett per företag eller produkt.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-brand-page.png" alt="Sidan Brands med två varumärken och New brand, samt flikarna Company, Look och Templates för det öppna varumärket"></div>

## Skapa ett varumärke

1. Klicka på **Brands** i menyn.
2. Klicka på **New brand** och välj hur du vill börja:
   * **From website:** ange adressen till din webbplats och klicka på **Scan**. eMarketeer läser in din logotyp, dina färger och typsnitt från webbplatsen. Det använder AI-krediter. Se [Krediter](../knowledge-base/account-admin/credits.md).
   * **From scratch:** börja med ett tomt varumärke och fyll i det själv. Det är gratis.
3. Gå igenom flikarna **Company** och **Look**. Om du började från din webbplats har eMarketeer redan fyllt i dem. Kontrollera att varumärket stämmer och justera det som behövs.
4. Klicka på **Save brand**.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-new-brand-menu.png" alt="Menyn New brand med From website och From scratch markerade"></div>

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-scan-from-website.png" alt="Panelen Scan from website med en webbplatsadress och knappen Scan"></div>

## Company

Fliken **Company** innehåller information om ditt företag, till exempel namnet och vad företaget gör. eMMa använder den som sammanhang, så att e-posten hon skriver passar din verksamhet. Om du skapade varumärket från din webbplats är fliken redan ifylld. Du kan ändra den när som helst.

## Look

På fliken **Look** anger du hur varumärkets e-post ser ut.

* **Logotyp:** ladda upp din logotyp. Den visas i sidhuvudet i e-post, på landningssidor och i andra mallar. Rekommenderad storlek är 800 × 220 px.
* **Typsnitt:** typsnitten i varumärkets e-post. Välj ett inbyggt typsnitt, eller ladda upp egna som OTF-, TTF- eller WOFF2-filer på högst 3 MB vardera. Lägg till Regular, Bold och deras kursiva varianter.
  * Välj en **Fallback** för varje typsnitt. Gmail, Outlook för Windows och andra appar utan webbtypsnitt visar reservtypsnittet i stället.
  * Om du skapade varumärket från din webbplats och den använder ett eget webbtypsnitt, ett som inte finns fritt tillgängligt, till exempel på Google Fonts, laddar du upp typsnittsfilerna med **Add files** bredvid typsnittet. Annars fungerar typsnittet inte i din e-post.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-look-logo-fonts.png" alt="Fliken Look med varumärkets logotyp och typsnittet Inter med sitt reservtypsnitt"></div>

* **Färger, text och knappar:** på flikarna **Content**, **Accent**, **Header** och **Footer** anger du:
  * färgerna för bakgrund, rubriker, brödtext och länkar;
  * typsnitten för rubriker och brödtext, med storlek och vikt;
  * knapparnas stil.

  **Preview** visar en e-post med dina val.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/brands-look-colours.png" alt="Fliken Content med färger, typografi och knappstil, och förhandsvisningen av e-posten till höger"></div>

## Mallar

Varje varumärke har sina egna e-postmallar på fliken **Templates**.

Mallar håller olika typer av e-post enhetliga, till exempel nyhetsbrev eller eventinbjudningar. En mall är en uppsättning block — delarna som en e-post byggs av, till exempel ett header-, ett stories- eller ett footer-block — i en fast ordning.

När du skapar en AI-e-post med det varumärket visas dess mallar under **Start from**. Se [Skapa din första AI-e-post](../knowledge-base/getting-started/basics-creating-ai-email.md).

### Så använder eMMa en mall

När en e-post utgår från en mall behåller eMMa mallens block: samma blocktyper, i samma ordning. Hon skriver in din brief i de blocken som nytt innehåll, i stället för att byta ut dem mot andra block. Block som du inte har fäst eller låst har ingen särskild vikt. eMMa behåller dem för att mallen definierar dem, inte för att hon poängsätter dem.

Hon ändrar strukturen bara när briefen kräver det:

* Hon lägger till ett block bara om briefen har innehåll som inget av de befintliga blocken kan rymma.
* Hon tar bort ett block bara om briefen inte lämnar något att lägga i det.
* Hon gör en strukturell ändring när du ber om det, till exempel "ta bort FAQ:n" eller "gör om stories-blocken till ett features-block".

eMMa väljer blocktyper fritt bara när e-posten är tom och det inte finns någon mall. Då väljer hon från hela blockbiblioteket, utifrån din brief, ditt kontos kontext och dina AI-instruktioner.

### Fäst och lås block

Att fästa och låsa block styr vad eMMa får ändra:

* **Fästa block** stannar där de är. eMMa lägger bara till nya block mellan de översta och nedersta fästa blocken, aldrig utanför dem.
* **Låsta block** kan inte redigeras av eMMa. De förblir exakt som de är.

Du fäster eller låser från e-postens över- och underkant och inåt. Du kan fästa eller låsa det översta blocket, det nedersta blocket och alla block som ligger intill ett som redan är fäst eller låst.

### Vem kan hantera mallar

Administratörer och utvecklare kan skapa, redigera, kopiera och ta bort mallar, och kopiera en mall till ett annat varumärke. Andra användare kan bara se dem.

## Standardvarumärket

Ett varumärke är ditt standardvarumärke, märkt **Default** på sitt kort. Nya kampanjer och nya AI-e-post har det förvalt. Om du vill göra ett annat varumärke till standard öppnar du det och klickar på **Default**.

## Använd ett varumärke i en kampanj

Varje kampanj kan ha ett varumärke. Ny e-post i kampanjen använder det, och du väljer det när du [skapar kampanjen](../knowledge-base/getting-started/create-new-campaign.md).

Om du vill ändra det senare klickar du på varumärket bredvid kampanjnamnet. E-post som redan finns i kampanjen behåller sitt utseende, och ny e-post använder det nya varumärket. En kampanj behöver inget varumärke, men AI-e-post gör det. Se [Kampanjgränssnittet förklarat](../knowledge-base/campaigns/campaign-interface-explained.md).
