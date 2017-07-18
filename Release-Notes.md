Neueste oben...

### 2.5. - 2.5.5 (2017-07)

- Eventtyp "Classic extended" bietet neue Kachelclients für Web und Signage-Displays (3x1, 3x2, 4x2)
- FlypBox is here: FlypSite im Intranet mit internen Quellen betreiben!
- CSS-Styleswitch auf der Clients-Seite: 15 frische Optiken für Ihre Clients, von "Hamburger Jung" bis "Kämpferisch Rot".
- Neuer Videoplayer für Facebook-Videos: Nach Facebook-seitiger Änderung des Embeddable Video Players zeigen wir nun einen anderen Player an, bei dem Play-Button und -Branding funktionieren.
- Facebook-Caroussels (eine Werbeform) werden nun als Slideshows importiert.
- Extended Tweets: Unter bestimmten Voraussetzungen können Tweets länger sein als 140 Zeichen. FlypSite nutzt seit einiger Zeit die neuen API-Funktionen und stellt die längeren Tweets vollständig dar.
- Twolist-Client: Spaltenbreiten können jetzt konfiguriert werden. Mehr "Hidden Treasures" sind hier [dokumentiert](https://docs.google.com/document/d/1niBKY9xldHJJIjMoDzkX2QOyd_LXiHgWPgWpaCOU2wE/).


### 2.5

- FlypSite-Journal: neuer Client
- Nachrichten im Publisher umsortieren


### 2.4.5 (2016-08) Instagram, Drag & Drop, Banner, Video, Bildskalierung

- Instagram-Nachrichten werden nun mit Instagram verlinkt
- Der Drag & Drop Editor funktioniert nun auch auf Touch-Devices
- Skalierte / gecroppte Banner werden beim Skalieren der Seite nun richtig mitskaliert 
- #scrollToTopBtn richtig platziert
- NaN Problem beim Nachladen gefixt
- Pollzeit angepasst
- Bildskalierung im Teaserlayout gefixt
- Nun mögliche Videoformate: youtube, vimeo, twitter, facebook, instagram, raw mp4 URLs, vine, periscope
- FlypCaster kann ebenfalls oben angegebene Formate abzüglich vine und periscope ausspielen.

### 2.4.2 (2016-06) Instagram, Datenschutz, Slack, Scribble...

- **Neue Instagram-API:** Zum 1. Juni stellte Instagram auf neue Autorisierungsmechanismen und ein neues Rechtesystem um. Der FlypSite-Sammler wurde reviewed und freigeschaltet. Kunden müssen [die FlypSite-App auf Ihrem Instagram-Account de-autorisieren](Instagram-deautorisieren) und dann die neue Rechteanfrage (public posts) akzeptieren.
- **Aktualisierte Datenschutzerklärung:** [Die FlypSite-Datenschutzerklärung](Datenverarbeitung-und-Datenschutz) wurde auf aktuellen Stand gebracht und um eine Erklärung für die Browser-Extensions erweitert.
- **Neue Kollektoren:** Wer möchte, kann nun auch Slack-Nachrichten einsammeln und ScribbleLive-API-Anfragen machen! Die Kollektoren werden auf Wunsch von 4=1 bereitgestellt, einfach bei uns anfragen! Auch für hochfrequente Twitter-Sammler (#em2016 !!) und für komplexe Facebook-Sammler gibt es bei uns praktische Unterstützung.
- Die **Strings** in den Clients können nun modifiziert/übersetzt werden: [Doku](Client-Strings-anpassen).
- **Questions&Answers:** Neue Funktion und [Doku](Nachrichten-mit-Sublisten).
- Im Listenclient Nachrichten **festpinnen**: Es gibt eine neue Liste "Pinned Content", die über der redaktionellen Ausgangsliste angezeigt wird – und zum Festpinnen über der sozialen Ausgangsliste ist die Liste "Chateingabe" geeignet. Gleich ausprobieren!
- Zum Abspielen von youtube-Videos wird nun der "**No-Cookie-Player**" genutzt (vgl. [hier](http://www.heise.de/ct/ausgabe/2016-1-YouTube-Videos-datenschutzkonform-einbetten-3046316.html#p_12) )

 

### 2.4 (2016-04) HTTPS, Delfine, Logo, Homepage-Modul

- **HTTPS:** Die Ausspielung wurde umgestellt, neue und alte FlypSites sind nun über https:// erreichbar. Die Links im Backend wurden dementsprechend angepasst. Die [JavaScript-iFrame-Einbindung](Dynamischer-iFrame-leicht-gemacht) wurde aktualisiert.
- **Die Delfine sind da!** Das FlypSite-Logo hat sich geändert: Sagt Hallo zu diesem kleinen, türkisen Delphin! 
- Der **Flypsite Teaser**-Client hat ein Facelift erhalten: Via URL-Parameter steuerbare Optionen und ein neuer Überblendmodus für Bilder. Außerdem ist der Client jetzt in jedem Event
- **Zählpixel:**: feinere Steuerung, wann welches Zählpixel abgerufen werden soll
- **Im Publisher** können Style, Layout und Größe einer Nachricht nun über Aufklapper verändert werden. Wir finden: Très chic! 
- **Sharing-Funktionen erweitert:** Pinterest-Sharing ist jetzt in der "Menüleiste" der Clients verfügbar.
- **Heartbeat:** Die Clientzählung wurde auf eine eigene Lösung umgestellt, die Zuverlässigkeit der Reports wurde verbessert. 
- **Github-Handbuch:** Das FlypSite-Handbuch wird nach der Umstellung auf das Github-Wiki ständig verbessert und erweitert.
- **Bugfixes:** Kleinere Bugfixes, die hier keine besondere Erwähnung finden

#### 2.3 (2015-10-14) Responsive Tiles, HTTPS vor der Tür

- Responsive Tiles *beta*: Für neu angelegte Listenevents gibt es nun einen neuen Web-Client mit quadratischen Kacheln, voll-responsiv, hübsch ;-)
- In diesem Release ist alles für die HTTPS-Auslieferung vorbereitet; sobald weitere vorbereitende Schritte im Livesystem erledigt sind, wird HTTPS für alle Clients zur Verfügung freigeschaltet.
- Asset-Manager ergänzt den CSS-Editor: Die Kombination von Uploadmöglichkeit und CSS-Editor für Event- und Owner-Styles eröffnet noch mehr Möglichkeiten, FlypSites an CI-Erfordernise anzupassen - oder einfach fancy aussehen zu lassen...
- Default-Client: jetzt tatsächlich für Experten erreichbar (in 2.2.1 angekündigt, aber noch versteckt)
- Fix Bug 14: Fehler bei der Report-Generierung
- Fix Bug 15: Facebook-Darstellung: Strip HTML
- Fix Bug 18: Facebook-Sammler (User beim initialen Sammeln)


#### 2.2.1 (2015-08-04) Reports, SEO, Default-Client

- **Die Reports-Seite** ist nun (für "Experten") unter dem Menüeintrag "Specials" erreichbar. Sie können für den Gesamt-Eventzeitraum oder für Teile selbst detaillierte Reports generieren. Eine optimierte Druckansicht bringt das alles auch hübsch auf's Papier. 
- **SEO**/noscript: Ein kleiner Satz an aktuellen Nachrichten wird nun in allen Clients initial im &lt;noscript&gt;-Tag ausgeliefert. Das führt zu besserer Indizierbarkeit der FlypSite durch Bots, da wir damit den Suchmaschinen auch sich ändernde Nachrichteninhalte im HTML anbieten. Auch User, die Javascript ausgeschaltet haben, sehen diese Nachrichten.
- Auswahl des **Default-Clients**: Es gibt nun für Experten unter "Clients" eine neue Möglichkeit festzulegen, welcher Client unter der index.html eines jeden Events ausgeliefert werden soll. Browserweichen für den Classic-Client können dabei als Default-Client ausgewählt werden.
- "Twolist with video" und "Classic with a little space" sind nun in neu angelegten Events verfügbar (and als Default-Clients auswählbar).
- Verbesserung des Nachrichtenhandlings im Grid des Classic-Clients: Die Nachrichten können nun aktualisiert werden, ohne sie neu zu veröffentlichen.
- Fix Collectors/Facebook-Kommentare: [Bug 12](https://github.com/flypsite/general/issues/12)
- Fix Collectors/Instagram Error Condition: [Bug 11](https://github.com/flypsite/general/issues/11)
- Fix Collectors/Twitter Anim. GIFs: [Bug 7](https://github.com/flypsite/general/issues/7)
- Bugfixes und Verbesserungen an allen HTML-Clients

#### 2.2.0 (2015-07-12) Der Klempner ist da!

- **Der Plumber ist da!** Aus einer Funktion, die bisher nur 4=1 bei der Event-Einrichtung nutzen konnte, ist nun ein echtes Feature geworden. Mit dem Plumber können nun alle FlypSite-Experten Klempner spielen und Rohre verlegen. Oder eher Pfeile ziehen und damit automatische Weiterleitungen von Nachrichten aus einer Quelle in eine Liste oder von Liste zu Liste bewirken. Dabei können Filter für die Nachrichten und Modifikatoren aktiviert werden: ein mächtiges Feature für alle, die sich bisher schon mit Auto-Forwarding u.ä. beschäftigt haben. Dokumentiert (mit Anwendungsbeispiel) im Handbuch: [Plumber](Plumber).
- **Homepage-Element:** Schon länger verfügbar, aber noch nicht dokumentiert. Mit dem Homepage-Element können Sie eine automatisch ablaufende Slideshow der neuesten Nachrichten einer öffentlichen Liste als Standalone-Client oder als JavaScript-Include nutzen. Unterstützt werden Bild- und Textnachrichten, die in optimaler Größe zur Anzeige gebracht werden.
- **Github:** Die Kommunikation zu FlypSite soll öffentlicher werden, zugänglicher und interaktiver. Ausgehend von dieser Maxime haben wir uns für Github entschieden, wo es nun den öffentlichen [flypsite/general](/flypsite/general) und den privaten [flypsite/private](/flypsite/private) Bereich gibt. Im ***öffentlichen*** Bereich sind für jeden zugänglich:

    - Bugtracking
    - das Wiki mit Tipps und Tricks und neu geschriebener Dokumentation
    - Codeschnipsel und mehr

    Wollen Sie Bugs reporten, benötigen Sie einen Github-Account.
    Der ***private*** Bereich ist (vor allem) für diejenigen Kunden gedacht, die sicherheitsrelevante oder in anderer Weise problematische Bugs melden wollen. Zugriff haben nur FlypSite-Kunden mit dauerhafter Buchung; bitte teilen Sie uns Ihren Github-Useraccount mit, damit wir Sie freischalten können.
- **Die Collectors-Seite wurde überarbeitet**, insbesondere gibt es nun ein besseres Handling der Status- und Fehlermeldungen der verschiedenen Services.
- **Haupt-Menü im Backend aufgeräumt:** Für "Autoren" sind nun Dashboard, Collectors, Publisher und ggf. DnD (Drag-n-Drop-Publisher) verfügbar; "Experten" sehen  Dashboard, Collectors, Streams, Plumber, Publisher, (DnD), Special. Damit ist die Aufgabenverteilung aus unserer Sicht so, dass der "Autor" Nachrichten sammelt/erstellt und publiziert, während der "Experte" zusätzlich weitere Listen einrichtet, komplexere Weiterleitungen und Automatismen einrichtet und die Ausspielung konfiguriert (via Clients und Specials/CSS-Editor).
- neuer **Classic-Client** mit mehr Luft zwischen den Kacheln - verfügbar, wenn Sie einen neuen Classic-Event anlegen!

#### 2.1.0 (2015-04-15)			
- **Neuer Facebook-Kollektor**
  Facebook stellt zum 1. Mai einige API-Features um, die bisher von Flypsite genutzt wurden. 
  Wir haben das zum Anlass genommen, unsere Sammler-Infrastruktur zu überarbeiten und den 
  Facebook-Sammler komplett zu erneuern. Das Sammeln von Kommentaren ist ab jetzt optional 
  und lässt sich im Backend konfigurieren. Außerdem haben wir uns bemüht, die Qualität von 
  Fehlermeldungen deutlich zu verbessern, um direkt sehen zu können, woran es liegt, wenn 
  mal was nicht funktioniert.
- **Neuer Bild-Upload**
  Beim Anlegen einer neuen Nachricht im Publisher lassen sich jetzt auch Bilder direkt hochladen. 
  Zudem können die Felder "Info" und "Link" direkt mit angegeben werden.
- **"Two List with Video“-Client**
  Neben dem normalen Two List-Client gibt es jetzt einen neuen responsiven Two List-Client 
  mit der Möglichkeit einen Livestream einzubinden. Ein Banner wurde ebenfalls integriert.
- **Signage-Ausspielung des Classic-Clients**
  Zusätzlich zur normalen Ausspielung des Classic-Clients haben wir eine Signage-Variante ins Backend integriert. 
  Diese stellt nur die sieben Kacheln des Hauptgrids dar und zentriert sich immer automatisch in der Bildmitte.
  Diese lässt sich im Backend über das Dashboard aufrufen. 
- **Autoforward-Funktionalität**
  In der Kollektor-Konfiguration lässt sich eine Weiterleitung für die Nachrichten
  des entsprechenden Kollektors einstellen. Dabei kann es sich sowohl um eine Weiterleitung
  in eine öffentliche wie auch in eine private Liste handeln.
- **CSS-Editor**
  Für alle Kunden die selbst am Erscheinungsbild ihrer FlypSite arbeiten wollen, haben
  wir einen CSS-Editor im Special-Menu integriert, mit dem sich sowohl das Kundendesign als auch
  das event-spezifische Design konfigurieren lässt.

#### 2.0.6 (2014-10-22)
- An Nachrichten kann eine Liste angehängt werden. Diese wird im Classic-Client im Overlay angezeigt. 
  Im Publisher wird die Anzahl der Einträge angezeigt, und die Liste kann rechts angezeigt werden
- Die Overlay-Anzeige der Bilder im Publisher wurde verschönert
- "postcard_text" Kacheln rendern nun auch ohne Bild

#### 2.0.5 (2014-10-15)			
- Sharing-Leiste (FB, Twitter, G+) mit HTML-Include eingebaut. Diese Leiste ist im BE an/abschaltbar
- Automatischer Screenshotter für die Sharing-Funktion eingebaut. Liefert aktuelle Screenshots für 
  Twitter-Cards und Facebook-Shares
- FlypSites mit og: und twitter: Tags ausgestattet

#### 2.0.4 (2014-09-25)			
- Instagram Video
- Neuer Editor zum Anlegen einer Nachricht. ("new message")
- Option für mehrzeilige Chateingabe im Frontend (Clients)
- Möglichkeit zur Ausgabe eines Textprotokolls für eine Liste 
- Lazy Loading. Es werden initial nur die Bilder im sichtbaren Bereich geladen.
- Verbesserung des postcard_text layouts (Kleinerer text, jetzt ist mehr vom Bild zu sehen)
- Die Usernamen die im Frontend angezeigt werden sind jetzt editierbar
- Nachrichten aus dem Backend (new message) haben jetzt einen (editierbaren) Absender
- Bugfixes

#### 2.0.3 (2014-09-11)
- System-Stabilisierung, -Optimierung und -Beschleunigung
- Allgemeine Bugfixes.
			
#### 2.0.2 (2014-08-14)
- Neue Slideshows können direkt über die Medienklammer angelegt werden. ('#slideshow' und eine sinnvolle 
  Beschreibung der Slideshow eingeben)
- Streams-Editor für Experten verfügbar gemacht. Neuen Stream anlegen, vorhandene leeren und umbenennen.
- Password reset. Falls man sein Passwort vergessen hat, kann man sich ein neues Token zuschicken lassen
  und ein neues Passwort eintragen.	
- RSS-Sammler sammelt nun auch initial die letzten 20 Einträge und die Links zu einzelnen Einträgen im 
  RSS-Feed ein.
- Kleine BugFixes
  			
#### 2.0.1 (2014-08-07)
- Slideshow hat nun ein Lazy-Loading, das erste Bild wird angezeigt, die weiteren Bilder werden erst auf 
  Klick geladen.
- Beschreibungstext eines Events verlängert, kann nun 1000 Zeichen enthalten.
- Shortener bei der Anzeige des Beschreibungstextes in der Event-Liste korrigiert.
- Eingabefelder mit sinnvollen Platzhaltern versehen.
- Diese Versionsbeschreibung eingeführt.

#### 2.0.0 (2014-07-31)
- Ändern der Client-Einstellungen
  Passen Sie Ihre Client-Ausspielungen mit zahlreichen Einstellungsmöglichkeiten an. (S. 22)
- Instagram
  Jetzt können auch Bilder von Instagram gesammelt werden – basierend auf #Hashtag- oder @User-Suche. (S. 14)
- Benutzerverwaltung
  Die Benutzerverwaltung wurde auf persönliche Accounts umgestellt, jeder Nutzer hat seinen eigenen Zugang.
  Neue Autoren können von Nutzern mit Manager-Rechten eingeladen, bestehende Autoren verwaltet werden. 
  Nutzer können – wenn sie die erforderlichen Rechte haben – zu anderen Marken / Ownern wechseln. (S. 5/6)
- Vereinfachtes Anlegen von Events
  In wenigen Clicks zum neuen Event. Außerdem die Beschreibung der Eventtypen verbessert. 
- Neues Handbuch
  Das Handbuch ist nun in der aktuellen Version auf allen Seiten unter dem Menupunkt 'Handbuch' verfügbar und 
  hat jetzt auch ein verlinktes Inhaltsverzeichnis.
- Kleine Anpassungen in den Sammlern und der Extension, Anpassung der GUI, minor BugFixes