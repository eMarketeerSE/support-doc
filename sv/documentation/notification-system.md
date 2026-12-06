---
description: >-
  Vilka notiser eMarketeer skickar i notiscentret och via e-post, hur de är
  grupperade och hur du stänger av e-post- eller in-app-versionen.
---

# Notissystemet

eMarketeer meddelar dig om problem i ditt konto, om dina krediter och om uppgifter du har startat, både i notiscentret och via e-post.

Notiserna är grupperade i tre kategorier: viktiga problem, uppdateringar och information om uppgifter du har startat. För varje kategori väljer du om du får dem via e-post, i notiscentret eller båda.

{% hint style="info" %}
Det här är eMarketeers egna notiser om ditt konto och dina uppgifter. Aviseringar om kontakter som du själv ställer in, med kampanjautomatiseringen [Send notification](../knowledge-base/campaigns/campaign-automation-send-notification.md) eller Journey-steget [Notify stakeholder](journeys/journey-step-notify-stakeholder.md), ställs in i kampanjen eller Journeyn, inte här.
{% endhint %}

## Notiscentret

Klicka på klockikonen i den övre menyraden för att öppna **Inbox**. Där listas dina notiser, de senaste först. Många notiser har en knapp som tar dig till rätt sida, till exempel **View report** efter en kontaktimport.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/notification-system-inbox.png" alt="Inbox öppnad från klockikonen i den övre menyraden, med notisen Export to SuperOffice completed och ikonen för inställningar i Inbox-huvudet"></div>

## Notiskategorier

Varje notis tillhör en av tre kategorier. Du kan slå på eller av notiser via e-post och in-app för varje kategori. I notismejlen visas kategorin fortfarande som System Message.

### Important notifications (Viktiga aviseringar)

Problem som gör att något slutar fungera. De flesta skickas till alla användare i kontot.

| Notis | När den skickas |
|---|---|
| LinkedIn integration issue detected | LinkedIn-integrationen slutar fungera. Notisen innehåller orsaken. |
| Facebook connection expired, Facebook integration issue, Facebook page access expired, Facebook webhook authentication failed | Facebook-anslutningen går ut, integrationen slutar fungera, sidåtkomsten går ut eller webhook-autentiseringen misslyckas. |
| Domain Verification Failed – Email Sending Not Working | Den dagliga kontrollen visar att DKIM-posten för en av dina [e-postdomäner](../knowledge-base/email-deliverability/authorize-email-domain.md) inte fungerar, eller att domänens verifiering har stoppats. |
| Email Sending Disabled | eMarketeer pausar e-postutskicken för kontot, till exempel på grund av för många studsar eller spamklagomål. Se [Automatisk pausning av utskick](email-sms/automatic-send-pause.md). |
| Email Reputation Warning | Studsar eller spamklagomål från dina utskick närmar sig nivån där e-postutskicken pausas. |
| SMS sendout stopped — out of credits, SMS sendout stopped — subscription not active | Ett SMS-utskick stoppas eftersom kontot har slut på SMS-krediter eller eftersom prenumerationen inte är aktiv. Skickas till administratörer. Andra användare får samma meddelande under Informational notifications. |

### Updates (Uppdateringar)

Statusuppdateringar, rekommendationer och notiser om dina [krediter](../knowledge-base/account-admin/credits.md). Vem som får dem beror på notisen:

* Notiser om integrationer, e-postdomäner och e-postutskick går till alla användare i kontot.
* Notiser om en import, en export eller ett utskick går bara till användaren som startade det.
* Notiser om krediter går till administratörer, om inte tabellen säger något annat. Användare som inte är administratörer får kopior av vissa av dem under Informational notifications, utan knapp, eftersom bara administratörer kan köpa krediter.

| Notis | När den skickas |
|---|---|
| LinkedIn integration recovered | LinkedIn-integrationen fungerar igen. |
| Facebook connection restored | Facebook-anslutningen fungerar igen. |
| Domain Configuration Recommendation | DMARC- eller MAIL FROM-posten för en e-postdomän saknas eller fungerar inte. |
| Email delivery issue | Du skickar från en e-postdomän som inte är verifierad för utskick. Skickas en gång per domän. |
| Email Sending Restored | E-postutskicken är påslagna igen för kontot. |
| Email Reputation Recovered | Studsar och spamklagomål är tillbaka på en normal nivå. |
| Contact import completed, Contact import failed, CRM import completed, CRM import failed | En [kontaktimport](../knowledge-base/contacts-lists/import-contacts-from-excel.md) eller en import från ditt CRM blir klar eller misslyckas. |
| Contact export completed | En kontaktexport är klar att ladda ned. |
| Your email was not sent, Your SMS was not sent | Något gick fel när utskicket förbereddes, innan någon mottagare hade lagts i utskickskön, så ingen fick det. eMarketeer försöker igen i upp till en timme efter den planerade sändningstiden, och notisen betyder att försöken inte hjälpte. Den orsak du själv kan åtgärda är ett marknadsföringsmejl som är byggt i den nya e-postredigeraren och saknar avregistreringslänk. Det utskicket görs inte om. |
| Your email may not have reached everyone, Your SMS may not have reached everyone | Något gick fel medan mottagarna lades i utskickskön, så vissa fick det och andra inte. Kontrollera rapporten innan du skickar igen, annars kan vissa kontakter få det två gånger. |
| SMS credits running low, AI credits running low | Dina tillgängliga krediter sjunker under varningsnivån. Administratörer får knappen **Buy SMS credits** eller **Buy AI credits**. |
| SMS credits used up, AI credits used up | Dina krediter tar slut. |
| AI credits expiring soon | 30 dagar och 7 dagar innan AI-krediter går ut. Skickas till alla användare. |
| SMS credits added to your account, AI credits added to your account | eMarketeer lägger till krediter på ditt konto, till exempel efter ett supportärende. |
| Automatic refill: credits added | Den automatiska påfyllningen köper krediter. |
| Automatic refill paused | Den automatiska påfyllningen pausas eftersom den har nått månadsgränsen eller kortet har nekats. |
| More credits requested | En användare som inte är administratör har slut på krediter och ber administratörerna om fler. |

### Informational notifications (Informationsaviseringar)

Resultat av uppgifter du har startat. De går bara till dig. Här hamnar också de kopior av kreditnotiser och SMS-stoppnotiser som användare som inte är administratörer får. De har ingen knapp, eftersom bara administratörer kan köpa krediter.

| Notis | När den skickas |
|---|---|
| Export to SuperOffice completed, Export to Microsoft Dynamics completed | En export av kontakter till ditt CRM blir klar. |
| CRM export completed, CRM export failed | En CRM-export blir klar med kontakter som inte matchades, eller misslyckas. |
| Bulk action completed, Bulk action failed | En [massåtgärd](../knowledge-base/contacts-lists/bulk-actions-tool.md) på kontakter blir klar eller misslyckas. |
| Campaign copy completed | En kampanj som du har kopierat är klar. |

## Slå på eller av notiser

Alla notiser är påslagna som standard, både via e-post och in-app. Så här ändrar du det:

1. Klicka på klockikonen i den övre menyraden.
2. Klicka på sexhörningsikonen i **Inbox**-huvudet för att öppna **Preferences**.
3. Slå av eller på **Email** eller **In-App** under kategorin.

<div data-with-frame="true" align="left"><img src="../.gitbook/assets/notification-system-preferences-categories.png" alt="Panelen Preferences med reglagen Email och In-App för Global preferences, Important notifications, Updates och Informational notifications, med Email avslaget under Informational notifications"></div>

Om du till exempel vill sluta få mejl när en massåtgärd är klar slår du av **Email** under **Informational notifications**. Notiserna visas fortfarande i Inbox.

**Global preferences** stänger av en kanal helt, för alla kategorier. Om du slår av **Email** där slutar alla notismejl att skickas.
