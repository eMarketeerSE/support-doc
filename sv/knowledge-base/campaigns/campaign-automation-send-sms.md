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

Automatiseringen skickar SMS:et med den [SMS type](../getting-started/basics-creating-sms.md) som är vald i SMS-redigeraren. Ett **Marketing**-SMS skickas aldrig till kontakter som har återkallat sitt marknadsföringssamtycke. Om **Blockering av e-post och SMS** under **Kontoinställningar › Regelefterlevnad** kräver samtycke får kontakter utan marknadsföringssamtycke det inte heller. Ett **Transactional**-SMS skickas oavsett marknadsföringssamtycke. När samtycket stoppar ett SMS visar kontaktens historik `SMS '<name>' was not sent: no marketing consent`.

## Utlösare

Välj den komponent och händelse som kör automatiseringen under **When this happens**. Se [Välj utlösare](campaign-automations.md#valj-utlosare).

**Relaterat Journey-steg:** [Send SMS / Text message](../../documentation/journeys/journey-step-send-sms.md)
