# Aufbau mobiles Sendegrafik-Equipment #

### TV-Aufbau ###
Aufbau mit zwei Macbooks und Blackmagic Ultrastudio 4K, zur Ausgabe von SDI-Key und -Fill in HD oder SD.

Bild 1 zeigt den Gesamtaufbau, Bild 2 die Rückseite des Blackmagic Ultrastudio 4K.

![Bild 1](handbuch/sg1schrift.jpg)
[größer] (handbuch/sg1.jpg)

* Beide Rechner mit Netzteil und Strom sowie Ethernet verbinden.
* Den Senderechner via Thunderbolt mit Blackmagic Ultrastudio 4K verbinden.
* Anmeldung für beide Macs: SDI Video Playout (onair), Passwort: onair

***Tipp***: Es kann vorkommen, dass die Macbook-Akkus leer sind. In diesem Fall bitte 5 Minuten ans Netzteil hängen und dann lange auf den Einschaltknopf drücken, um den jeweiligen Rechner zu starten.

![Bild 2](handbuch/sg2.jpg) 
[größer] (handbuch/sg2.jpg)

* Blackmagic Ultrastudio 4K mit Strom verbinden.
* Thunderbolt anschließen (Blitz-Icon)
* SDI-Kabel aus der Senderegie an `Out A` (Fill) und `Out B` (Key) anschließen.

***Tipp***: Falls bei der Regie nur ein weißes Bild ankommt, sind die beiden SDI-Kabel vertauscht.

***Tipp 2***: Falls nach erfolgreichem Aufbau und Laden eines Templates auf dem Senderechner der Knopf "Video Card" rot bleibt und keine SDI-Ausgabe erfolgt: Der Senderechner kann keine Verbindung zur Blackmagic herstellen. Bitte Thunderbolt-Kabel entfernen, Senderechner und Blackmagic ausschalten. Beide neu starten **und erst dann das Thunderboltkabel verbinden**. 

***Noch ein Tipp***: Falls ein Kabel für "Sync" bereitliegt: das kann an `Ref In` angeschlossen werden.

### Alternativ: TV-Aufbau mit Blackmagic Ultrastudio Express ###

Alternativ zum Ultrastudio 4K kann ein SDI-Sendebild auch mit den kleinen "Express"-Boxen von Blackmagic ausgegeben werden (nur Fill). Der Rechner-Aufbau entspricht dem bereits gezeigten, die Blackmagic-Box bezieht Strom über das Thunderbolt-Kabel vom Rechner. Da kein Key-Signal ausgegeben wird, ist das Senden von Bauchbinden u.ä. mit diesem Setup nicht möglich.

![Bild 3](handbuch/sg3.jpg) 
[größer] (handbuch/sg3.jpg)

* Thunderbolt an Blackmagic Ultrastudio Express anschließen (Blitz-Icon)
* SDI-Kabel aus der Senderegie an `SDI Out` (Fill) anschließen.

### Software-Einstellungen: FlypCaster und MaongoPlayer ###

#### Senderechner ####
Auf dem **Senderechner** muss die Software `MaongoPlayer` laufen. Ist dies nicht der Fall, rufen Sie bitte den Support an!

Bitte öffnen Sie die Systemeinstellungen (Apfel-Menü > Systemeinstellungen >  Netzwerk), vergewissern Sie sich, dass Ethernet "Verbunden" anzeigt, wählen Sie Ethernet an und notieren Sie die IP-Adresse (192.168.0.13 o.ä.). 

***Trouble***: Falls Ethernet nicht verbunden ist, bitte Netzwerk (Kabel, Router, Konnektivität) überprüfen (lassen).

#### Steuerrechner ####
Starten Sie die Software `FlypCaster`. (`flypcaster_aktuell.jar` doppelklicken)
* Dialog `Event wählen`: Falls Sie hier nicht die gewünschte Autorisierung vorfinden, fügen Sie eine Autorisierung hinzu und starten Sie den FlypCaster neu. Danach werden in diesem Dialog Ihr Token und die zugehörigen Events angezeigt.

***Tipp***: Wenn eine Autorisierung vorhanden ist, für diese aber keine Events aufgelistet werden, existiert sehr wahrscheinlich keine Internet-Verbindung.

* Klicken Sie auf das Settings-Icon rechts unten und tragen Sie im Settings-Dialog die eben notierte IP-Adresse des Senderechners ein (zwei Mal, in die Felder `IP-Adresse`). Bestätigen Sie mit OK und starten Sie den FlypCaster neu.
* Schalten Sie zum Test einmal im Aufklapper `Template-Auswahl` das Grafiktemplate um. Am Senderechner sehen Sie dann, dass der MaongoPlayer sich beendet und nach wenigen Augenblicken mit dem gewählten Template neu startet. 

***Trouble***: Wenn der MaongoPlayer nicht reagiert: Auch hier das Netzwerk überprüfen (Kabel, Router, Konnektivität). Beide Rechner müssen im selben Netz sein. Im Notfall den Support anrufen.



### Homepage-Element auf SDI ausgeben (LED-Wand-Bespielung) ###

Das Homepage-Element aus FlypSite ist eine Browser-Anwendung, die im Browser ins Vollbild geschaltet werden kann (Chrome: `cmd-Shift-F` am Mac, `F11` unter Windows). Verfügt die Regie über einen Scanconverter, so kann sie dieses Bild direkt abnehmen.

Alternativ bieten wir ein Hardware-Setup zur Ausgabe von SDI an, bestehend aus einem fertig konfigurierten Macbook mit HDMI-Ausgang und einem Blackmagic HDMI-SDI-Mini-Converter.

![Bild 4](handbuch/sg4.jpg) 
[größer] (handbuch/sg4.jpg)

* Blackmagic Mini Converter mit Netzteil/Strom verbinden.
* Macbook mit Mini Converter verbinden (HDMI-Kabel)
* SDI-Kabel (Fill) an einen der Ausgänge `SDI Out` anschließen

[Packlisten](Sendegrafik-Packlisten).

Diese Seite als [PDF downloaden/drucken](Sendegrafik-Aufbau.pdf).

Fotos: Benjamin Hüllenkremer / bigbasspic.de