---
description: >-
  Kampanjautomatisering som skickar ett e-postmeddelande från kampanjen till den kontakt som utlöste den.
---

# Send email-automation

Automatiseringen Send email är en [kampanjautomatisering](campaign-automations.md) som skickar ett e-postmeddelande från kampanjen till den kontakt som utlöste den.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/campaign-automation-send-email-settings.png" alt="Inställningarna för automatiseringen Send email med namn, e-postmeddelande att skicka, Delay action och Do only once per contact"></div>

## Inställningar

* **Name** — ett namn för automatiseringen, som visas i kampanjens lista **Automation rules**.
* **Select E-Mail to send** — välj det e-postmeddelande som ska skickas.
* **Delay action** — hur länge det ska dröja efter utlösaren innan meddelandet skickas. Ange ett tal och välj en enhet, till exempel timmar.
* **Do only once per contact** — valt som standard, så att automatiseringen körs högst en gång för varje kontakt.

E-postmeddelandet måste redan finnas. Du kan inte skapa ett e-postmeddelande från automatiseringen.

Automatiseringen följer dina kontakters marknadsföringssamtycke, på samma sätt som ett manuellt utskick. Den skickar aldrig e-postmeddelandet till kontakter som har återkallat sitt marknadsföringssamtycke eller avprenumererat. Om **Samtyckesinställningar** under **Kontoinställningar › Regelefterlevnad** kräver samtycke får kontakter utan marknadsföringssamtycke det inte heller. Använd ett [transaktionellt e-postmeddelande](../../documentation/email-sms/transactional-sendouts.md) om du vill skicka oavsett marknadsföringssamtycke.

## Utlösare

Välj den komponent och händelse som kör automatiseringen under **When this happens**. Se [Välj utlösare](campaign-automations.md#valj-utlosare).

**Relaterat Journey-steg:** [Send Email](../../documentation/journeys/journey-step-send-email.md)
