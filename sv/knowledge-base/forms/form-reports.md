---
description: >-
  Hitta svaren som har skickats in till ett formulär. Fliken Summary visar
  diagram över svaren på varje fråga, och fliken Spreadsheet listar varje svar
  med dess källa.
---

# Formulärrapporter

Varje formulär har en rapport med de svar som har skickats in. Den här artikeln visar hur du öppnar den och vad flikarna Summary och Spreadsheet visar.

Använd rapporten för att följa upp anmälningar, läsa enkätresultat eller exportera svar till andra verktyg. Artikeln gäller formulär som du har skapat i den nuvarande formuläreditorn. Legacy-formulär har en annan rapport.

## Öppna ett formulärs rapport

1. Öppna kampanjen som formuläret ligger i.
2. Klicka på **Reports** (ikonen med skrivplattan) på formulärets kort i vyn Components. Du kan också öppna kortets meny More actions (tre punkter) och välja **Reports**.

Rapporten har två flikar: **Summary** och **Spreadsheet**. Med menyn **Report** bredvid formulärets namn når du formulärets andra vyer: **Shared Reports**, **Edit Form**, **Open/Close Form** och **Publish Form**.

Om du vill se svaren från en enskild kontakt öppnar du kontaktkortet och går till fliken **Timeline**. Leta upp formulärsvaret och klicka på **More information**.

## Fliken Summary

Fliken Summary visar ett kort per fråga, med ett diagram över alla svar på frågan.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/form-reports-summary-tab.png" alt="Fliken Summary i en formulärrapport, med ett ordmoln för en textfråga, cirkeldiagram för två samtyckesfrågor och ett diagram över de språk som använts"></div>

* Frågor med fasta svarsalternativ, till exempel kryssrutor, visas som ett diagram. Använd menyn på kortet för att växla mellan **Pie**, **Bar** och **Doughnut**.
* Textfrågor visas som ett **Wordcloud** med de ord som används mest. Välj **Texts in table** för att läsa hela svaren.
* **Language** visar vilket språk de svarande använde. Du kan visa det som ett diagram eller en tabell och ändra sorteringsordningen.

En fråga som ingen har svarat på visar "There are no results yet".

## Fliken Spreadsheet

Fliken Spreadsheet listar alla svar i en tabell, ett svar per rad. Kolumnerna är formulärets frågor, sedan **Date Submitted**, **Language** och de fem källkolumnerna som beskrivs nedan.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/form-reports-spreadsheet-source-columns.png" alt="Fliken Spreadsheet i en formulärrapport med exportknapparna, kolumnen Date Submitted och de fem källkolumnerna, från Traffic source till Taken from"></div>

* **Sök:** sökrutan ovanför tabellen söker i alla svar. Varje kolumn har också en egen sökruta.
* **Sortera och flytta:** klicka på pilarna i en kolumnrubrik för att sortera på den kolumnen. Dra i flyttikonen för att flytta kolumnen.
* **Dölj en kolumn:** klicka på ögonikonen i kolumnrubriken. Visa den igen med **Show column**. eMarketeer kommer ihåg vilka kolumner du har dolt för det formuläret, i den webbläsaren.
* **Rader per sida:** välj hur många svar som visas med **Show … entries** och bläddra med pilarna.
* **Change Locale:** för ett formulär på flera språk visar den frågornas rubriker på ett annat språk.
* **Exportera:** klicka på **PDF**, **Excel** eller **CSV** för att ladda ner svaren. Excel- och CSV-filerna innehåller de kolumner som visas, med fullständiga värden.

Om du vill ta bort ett svar klickar du på **⋯** först på raden. Se [Så tar du bort ett formulärsvar](how-to-delete-a-form-answer.md).

Ett formulär utan svar visar "No answers yet".

## Se var varje svar kom ifrån

De fem sista kolumnerna visar var varje svar kom ifrån när det skickades. Använd dem för att se vilka kampanjer och kanaler som ger svar, till exempel för att matcha formulärsvar mot försäljning.

| Kolumn | Vad den visar |
| --- | --- |
| **Traffic source** | Kanalen, till exempel Paid Search, Email Marketing, Organic Search eller Direct Traffic. |
| **Marketing source** | Det som skickade besökaren: source-taggen på länken (till exempel "adwords"), den sociala webbplatsen, den hänvisande domänen, AI-tjänsten eller sökmotorn. |
| **Campaign** | Kampanjtaggen på länken (`utm_campaign`). |
| **Source detail** | Innehållstaggen på länken (`utm_content`). |
| **Taken from** | Var eMarketeer hittade källan: **Form page link** eller **Latest website visit**. |

Namnen är desamma som i [Trafikanalysatorn](../dashboards/traffic-analyzer.md). Ett tomt värde visas som "–" i tabellen och som en tom cell i exporten.

### Så hittar eMarketeer källan

När någon skickar formuläret använder eMarketeer det första av följande som finns:

1. Kampanjtaggarna (UTM-taggarna) på länken till sidan med formuläret. **Taken from** visar **Form page link**.
2. Besökarens pågående besök på webbplatsen, från eMarketeers [Web Tracker](../../documentation/web-tracker/). **Taken from** visar **Latest website visit**.
3. Sidan som länkade till formulärsidan, eller **Direct Traffic** om det inte finns någon. **Taken from** visar **Latest website visit**.

Kampanjtaggar på länken kräver inget samtycke till spårning, så de sparas även för besökare som tackar nej till spårning. För ett formulär som är inbäddat på din webbplats läser eMarketeer taggarna på den webbsida som visar formuläret.

Källan sparas med svaret och ändras aldrig, inte ens om kontakten senare besöker webbplatsen via en annan kanal.

### Äldre svar

* Svar från före den 15 april 2025 har ingen sparad källa. De visar "No source".
* Svar från före den 17 oktober 2025 har inga sparade kampanjtaggar. För Paid Search, Email Marketing och Other Campaigns visar de "–" i **Marketing source** och **Campaign**.

## Dela rapporten

Om du vill ge personer utanför eMarketeer en live-vy av svaren öppnar du menyn **Report** och väljer **Shared Reports**. Delade formulärrapporter visar också källkolumnerna. Se [Shared Reports](../../documentation/shared-reports.md).
