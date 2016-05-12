Über die Medienklammer lässt sich einer Nachricht im Publisher eine Bild-URL zuweisen. Wenn die Bild-URL einen QR-Code erzeugt – dann haben wir ruck-zuck auch einen QR-Code in FlypSite:

http://chart.apis.google.com/chart?chs=300x150&cht=qr&chld=L&chl=http://twitter.com/joachimgo

Die Größe (hier 300x150) gerne als flaches Rechteck wählen. In `chl` den Inhalt des QR-Codes, idealerweise mit `encodeUriComponent()`, eine einfache URL geht aber auch so... 

Doku der als "deprecated" gekennzeichneten Google-API-FUnktion (leider gibt es keinen https-API-Aufruf, deshalb am besten downloaden und in FlypSite wieder uploaden!): [QR-Codes](https://developers.google.com/chart/infographics/docs/qr_codes).