---
description: >-
  Kampanjautomatisering som skickar ett textmeddelande (SMS) till den kontakt som utlöste den.
---

# Send SMS-automation

Automatiseringen Send SMS är en [kampanjautomatisering](campaign-automations.md) som skickar ett textmeddelande (SMS) till den kontakt som utlöste den.

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/campaign-automation-send-sms-settings.png" alt="Inställningarna för automatiseringen Send SMS med namn, SMS att skicka, Delay action och Do only once per contact"></div>

## Inställningar

* **Name** — ett namn för automatiseringen, som visas i kampanjens lista **Automation rules**.
* **Select SMS to send** — välj det SMS som ska skickas.
* **Delay action** — hur länge det ska dröja efter utlösaren innan meddelandet skickas. Ange ett tal och välj en enhet, till exempel timmar.
* **Do only once per contact** — valt som standard, så att automatiseringen körs högst en gång för varje kontakt.

SMS:et måste redan finnas. Du kan inte skapa ett SMS från automatiseringen.

Automatiseringen skickar alltid SMS:et som ett marknadsföringsutskick. Det finns inget transaktionellt alternativ. Kontakter som har återkallat sitt marknadsföringssamtycke får det aldrig. Om **Samtyckesinställningar** under **Kontoinställningar › Regelefterlevnad** kräver samtycke får kontakter utan marknadsföringssamtycke det inte heller.

## Utlösare

Välj den komponent och händelse som kör automatiseringen under **When this happens**. Se [Välj utlösare](campaign-automations.md#valj-utlosare).

**Relaterat Journey-steg:** [Send SMS / Text message](../../documentation/journeys/journey-step-send-sms.md)
