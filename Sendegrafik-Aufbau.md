# Aufbau mobiles Sendegrafik-Equipment #

### TV-Aufbau ###
Aufbau mit zwei Macbooks und Blackmagic Ultrastudio 4K, zur Ausgabe von SDI-Key und -Fill in HD oder SD.

Bild 1 zeigt den Gesamtaufbau, Bild 2 die Rückseite des Blackmagic Ultrastudio 4K.

![Bild 1](handbuch/sg1schrift.jpg)
[größer] (handbuch/sg1.jpg)

* Beide Rechner mit Netzteil und Strom sowie Ethernet verbinden.
* Den Senderechner via Thunderbolt mit Blackmagic Ultrastudio 4K verbinden.

![Bild 2](handbuch/sg2.jpg) 
[größer] (handbuch/sg2.jpg)

* Blackmagic Ultrastudio 4K mit Strom verbinden.
* Thunderbolt anschließen (Blitz-Icon)
* SDI-Kabel aus der Senderegie an `Out A` (Fill) und `Out B` (Key) anschließen.

***Tipp***: Falls bei der Regie nur ein weißes Bild ankommt, sind die beiden SDI-Kabel vertauscht.

***Noch ein Tipp***: Falls ein Kabel für "Sync" bereitliegt: das kann an `Ref In` angeschlossen werden.

### Alternativ: TV-Aufbau mit Blackmagic Ultrastudio Express ###

Alternativ zum Ultrastudio 4K kann ein SDI-Sendebild auch mit den kleinen "Express"-Boxen von Blackmagic ausgegeben werden (nur Fill). Der Rechner-Aufbau entspricht dem bereits gezeigten, die Blackmagic-Box bezieht Strom über das Thunderbolt-Kabel vom Rechner. Da kein Key-Signal ausgegeben wird, ist das Senden von Bauchbinden u.ä. mit diesem Setup nicht möglich.

![Bild 3](handbuch/sg3.jpg) 
[größer] (handbuch/sg3.jpg)

* Thunderbolt an Blackmagic Ultrastudio Express anschließen (Blitz-Icon)
* SDI-Kabel aus der Senderegie an `SDI Out` (Fill) anschließen.

### Software-Einstellungen: FlypCaster und MaongoPlayer ###

### Homepage-Element auf SDI ausgeben (LED-Wand-Bespielung) ###

Das Homepage-Element aus FlypSite ist eine Browser-Anwendung, die im Browser ins Vollbild geschaltet werden kann (Chrome: `cmd-Shift-F` am Mac, `F11` unter Windows). Verfügt die Regie über einen Scanconverter, so kann sie dieses Bild direkt abnehmen.

Alternativ bieten wir ein Hardware-Setup zur Ausgabe von SDI an, bestehend aus einem fertig konfigurierten Macbook mit HDMI-Ausgang und einem Blackmagic HDMI-SDI-Mini-Converter.

![Bild 4](handbuch/sg4.jpg) 
[größer] (handbuch/sg4.jpg)

* Blackmagic Mini Converter mit Netzteil/Strom verbinden.
* Macbook mit Mini Converter verbinden (HDMI-Kabel)
* SDI-Kabel (Fill) an einen der Ausgänge `SDI Out` anschließen



