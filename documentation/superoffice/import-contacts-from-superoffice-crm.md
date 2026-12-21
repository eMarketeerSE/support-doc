---
description: >-
  When you import contacts from a SuperOffice CRM selection or project, you can
  include or exclude contacts that lack consent for e-marketing. Also covers the
  imported fields and postal address.
---

# Import contacts from SuperOffice CRM

In SuperOffice CRM, each contact has a "master switch" for e-marketing on the interests tab. We call this the "e-marketing consent switch".

If the contact has no legal basis for e-marketing emails, the switch is off (gray). If the contact has a legal basis that allows e-marketing, the switch is on (green).

<div data-with-frame="true" align="left"><img src="../../.gitbook/assets/Ska_CC_88rmavbild-2019-11-01-kl.-11.54.25.png" alt="SuperOffice e-marketing consent switch on a contact card"></div>

## Choose which contacts to import

When you import SuperOffice CRM contacts into eMarketeer, you can skip or include contacts whose e-marketing switch is off.

* If the checkbox is selected, only contacts with the e-marketing switch on are imported.
* If the checkbox is not selected, all contacts in the selection or project are imported.

## Large selections

When you send to a large selection or project, the send wizard shows the import's progress, for example "15 000 of 32 447". You don't have to wait for it: click **Send**, and the message goes out when the import is done. A notification tells you the result.

## How contacts are identified

Imported contacts are identified in eMarketeer by their primary email address, not by the SuperOffice Contact ID. If the email is not already in eMarketeer, a new contact card is created using that email as the identifier.

Every eMarketeer contact with that email address is updated, and the SuperOffice Contact ID is saved as the contact's External ID. See [How contacts are matched between eMarketeer and SuperOffice](superoffice-contact-matching.md).

## Imported fields

The import fills these fields on the eMarketeer contact:

| eMarketeer | SuperOffice |
| --- | --- |
| First name | First name |
| Last name | Last name |
| Email | E-mail |
| Telephone | Phone - Direct |
| Mobile | Phone - Mobile |
| Title | Title |
| Company | Company (from the company card) |
| External ID | Contact ID |

There is no custom field mapping. For an overview of how contacts move between eMarketeer and SuperOffice, see [The SuperOffice Integration - features and flows](integration-features-and-flows.md#import-and-export-of-contacts).

### Postal address

By default, eMarketeer imports the postal address of the contact's company.

If **Use as postal address** is selected for the contact in SuperOffice, eMarketeer imports the contact's own postal address instead. This is the same setting SuperOffice uses to decide which address to use for mailings.
