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
* **Transactional email** — inte vald som standard. Välj den för att skicka e-postmeddelandet som transaktionellt. Se [Marknadsföring eller transaktionellt](#marknadsforing-eller-transaktionellt).
* **Delay action** — hur länge det ska dröja efter utlösaren innan meddelandet skickas. Ange ett tal och välj en enhet, till exempel timmar.
* **Do only once per contact** — valt som standard, så att automatiseringen körs högst en gång för varje kontakt.

E-postmeddelandet måste redan finnas. Du kan inte skapa ett e-postmeddelande från automatiseringen.

## Marknadsföring eller transaktionellt

Som standard skickar automatiseringen e-postmeddelandet som marknadsföring. Ett marknadsföringsmeddelande skickas aldrig till kontakter som har återkallat sitt marknadsföringssamtycke eller avregistrerat sig från e-postmeddelandets [prenumerationskategori](../account-admin/subscriptions.md).

Om **Blockering av e-post och SMS** under **Kontoinställningar › Regelefterlevnad** kräver samtycke skickas ett e-postmeddelande från den nya e-postredigeraren inte heller till kontakter utan marknadsföringssamtycke. Ett e-postmeddelande från den gamla redigeraren skickas fortfarande till dem.

Ett marknadsföringsmeddelande från den nya e-postredigeraren måste ha en avregistreringslänk. Utan den skickar automatiseringen det inte.

Välj **Transactional email** för att skicka e-postmeddelandet oavsett marknadsföringssamtycke och avregistreringar. Adresser som är markerade som ej levererbara och blockerade domäner hoppas fortfarande över. Använd det bara för meddelanden som kontakten behöver, till exempel en bekräftelse eller ett kvitto, inte för marknadsföring. Se [Transaktionella utskick](../../documentation/email-sms/transactional-sendouts.md).

Om e-postmeddelandet är skapat i den nya e-postredigeraren och markerat som transaktionellt där, är **Transactional email** vald och låst. Texten under den säger att e-postmeddelandet alltid skickas som transaktionellt.

## Utlösare

Välj den komponent och händelse som kör automatiseringen under **When this happens**. Se [Välj utlösare](campaign-automations.md#valj-utlosare).

**Relaterat Journey-steg:** [Send Email](../../documentation/journeys/journey-step-send-email.md)
