---
description: >-
  Vilken SPF-post eMarketeer kontrollerar för din e-postdomän, och hur du sätter
  upp den korrekt.
---

# SPF-uppsättning

SPF (Sender Policy Framework) är ett protokoll för e-postautentisering. Domänägaren publicerar en TXT-post i DNS som listar de servrar som får skicka e-post för domänen. Mottagande e-postservrar använder den för att kontrollera var ett mejl kommer ifrån.

eMarketeer kontrollerar SPF på din MAIL FROM-domän, `feedback.dindomän.se`, inte på din huvuddomän. Studsar går tillbaka till den här adressen, och mottagande servrar läser dess SPF-post. Du sätter upp den tillsammans med MX-posten för MAIL FROM.

### Varför det är viktigt

* Mottagande e-postservrar kan bekräfta att mejlet kommer från en tillåten avsändare.
* Din MAIL FROM-domän matchar din From-adress, vilket hjälper DMARC.
* Studsmeddelanden visar din egen domän, inte en delad avsändardomän.

### Din huvuddomän

Du behöver inte lägga till eMarketeer i SPF-posten för din huvuddomän. Behåll de poster som dina andra e-posttjänster behöver, och ta inte bort något.

### Så sätter du upp den

1. Gå till [Email Domain settings](https://app.emarketeer.com/account/settings?section=domains) i ditt eMarketeer-konto (administratörsbehörighet krävs).
2. Klicka på **Check authentication** för domänen.
3. Leta upp MAIL FROM-posterna i dialogen. TXT-posten är SPF-posten.
4. Lägg till TXT-posten på `feedback.dindomän.se` i din DNS-leverantörs kontrollpanel, med värdet som dialogen visar. Exempel: `v=spf1 include:amazonses.com ~all`
5. Spara DNS-ändringarna och vänta på spridning (upp till 48 timmar).
6. Klicka på **Authenticate** i dialogen. MAIL FROM-posterna får en grön bock när de är korrekta.

Posten kan också nå `amazonses.com` via en annan include. eMarketeer följer dessa include, precis som mottagande servrar gör.

En saknad MAIL FROM-post stoppar inte dina utskick. eMarketeer skickar i stället notisen Domain Configuration Recommendation.

Om du inte hanterar DNS själv klickar du på **Click here to generate an email** i dialogen för att skicka posterna till den som gör det.

För hela uppsättningen av e-postdomän, se [Lägg till e-postdomän](authorize-email-domain.md).

Om du behöver hjälp, kontakta [support@emarketeer.com](mailto:support@emarketeer.com).
