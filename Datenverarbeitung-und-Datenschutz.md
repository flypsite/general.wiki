## FlypSite: Technische und organisatorische Maßnahmen nach BDSG ##

Stand: 13.06.2016

### Funktionsweise von FlypSite

FlypSite ist ein Live-CMS zur Berichterstattung aus den sozialen Medien. Es umfasst

  * Serverprozesse zum Sammeln von Nachrichten aus den sozialen Medien
  * ein redaktionelles Backend zum Erstellen, Auswählen und Veröffentlichen von Nachrichten
  * verschiedene Web-Clients, die die veröffentlichten Nachrichten für Website-Besucher bereitstellen
  * ein Application Programming Interface (API), mit der Drittsysteme auf FlypSite zugreifen können

Kunden können das System auf Eventbasis oder dauerhaft als Software-as-a-Service nutzen.


### Hosting / Rootserver ###

Die Server für den Betrieb von FlypSite befinden sich in gesicherten Rechenzentren in Deutschland; es handelt sich um sog. "Dedicated Server" (Rootserver) der Firma 1&1 Internet AG in Montabaur.

  * <a href="https://hosting.1und1.de/Gtc?linkId=ct.nav.gtc" target="_blank">1&1: AGB</a>
  * <a href="https://hosting.1und1.de/TcRootserver?linkId=ct.lnk.agbserver" target="_blank">1&1: Besondere Geschäftsbedingungen Server</a>
  * <a href="../TOMs_nach_BDSG.PDF" target="_blank">1&1: Technische und organisatorische Maßnahmen nach Anlage zu §9 BDSG, PDF</a>


### Nachrichten einsammeln ###

4=1 betreibt für folgende Services "Sammler" (= durch den Kunden konfigurierbare Serverprozesse, die Daten aus den sozialen Medien über die APIs der jeweiligen Services abrufen). Die eingesammelten Daten werden serverseitig in Datenbanken gespeichert.

Die hier eingesammelten Daten werden von Usern in den Angeboten von Drittanbietern mit eigenen Datenschutz-Policies veröffentlicht. Der Abruf der Daten geschieht im Rahmen von Nutzungsbedingungen der jeweiligen Services, an die 4=1 gebunden ist.

##### Liste der Drittanbieter-Services: #####

  * Twitter: 
    * <a href="https://twitter.com/privacy" target="_blank">Datenschutz</a>
    * <a href="https://about.twitter.com/de/press/brand-assets" target="_blank">Anzeigen von Tweets und anderen Twitter Inhalten</a>
    * <a xhref="https://support.twitter.com/articles/318867-richtlinien-fur-die-verwendung-von-tweets-in-broadcasts" target="_blank">Richtlinien für die Verwendung von Tweets in TV-Broadcasts (leider nicht mehr verfügbar)</a>
  * Facebook: 
    * <a href="https://de-de.facebook.com/about/privacy/" target="_blank">Datenschutz</a>
    * <a href="http://de-de.facebook.com/terms.php?locale=DE" target="_blank">Teilen deiner Inhalte und Informationen</a>
  * Instagram: 
    * <a href="https://help.instagram.com/155833707900388/" target="_blank">Datenschutz</a>
    * <a href="http://instagram.com/about/legal/terms/api/" target="_blank">API Terms of Use</a>
  * Google+ / Youtube: 
    * <a href="http://www.google.com/intl/de/policies/privacy/" target="_blank">Datenschutz</a>
    * <a href="http://www.google.com/intl/en/policies/terms/" target="_blank">Your Content in our Services</a>
  * Vine: 
    * <a href="https://vine.co/privacy" target="_blank">Datenschutz</a>
    * <a href="https://vine.co/logo" target="_blank">Displaying Vine videos</a>
  * Slack
    * <a href="https://slack.com/privacy-policy">Datenschutz</a>
    * <a href="https://slack.com/terms-of-service/api">API Terms of Service</a>
  * Scribble Live
    * <a href="http://www.scribblelive.com/legal/">Acceptable Use / Privacy / Terms of Service</a>


##### Mail: #####

Pro FlypSite-Event wird eine Mailadresse eingerichtet, an die die Redaktion (z.B. auch Fotografen) Nachrichten senden kann. Der Inhalt der Mails sowie die angehängten Bilder inkl. aller Metadaten im EXIF-Format, die jeweilige Mailadresse und der Name des Users werden im System gespeichert. Die Mailadressen werden nicht veröffentlicht.

Die FlypSite-Mailadresse kann von der Redaktion auch veröffentlicht werden, um User aufzufordern, per Mail Nachrichten an FlypSite zu senden. Der Inhalt der Mails sowie die angehängten Bilder inkl. aller Metadaten im EXIF-Format, die jeweilige Mailadresse und der Name des Users werden im System gespeichert. Die Usernamen und Mailadressen werden nicht veröffentlicht, sind aber für die Redaktion einsehbar (z.B. zur Verifizierung oder Rechteklärung).

##### Direkteingabe (Chat/Kommentar): #####

Das FlypSite-Frontend kann eine Direkteingabemöglichkeit für Besucher enthalten, mit der diese Textnachrichten eingeben können, ohne bei einem Social Media-Service angemeldet zu sein. Nutzt der User diese Möglichkeit, so wird er zur Angabe eines (frei wählbaren) Usernamens aufgefordert. Die Chatnachrichten und Username/Pseudonym werden im System gespeichert.

### Nutzung des Webangebots ###

##### Logfiles #####

Pro Abruf vom Webserver werden IP-Adresse, Browser-Kennung und Domain, der Name der abgerufenen Datei, Datum und Uhrzeit des Abrufs, die übertragene Datenmenge sowie der erfolgreiche Abruf in Protokolldateien (Logfiles) festgehalten. Diese Daten haben keinen direkten Personenbezug und dienen ausschließlich internen, technischen Zwecken.

##### Medien-Abruf / 3rd-Party-Cookies #####
Bei Nutzung von Medien (Bildern, Videos) der oben genannten Fremdservices innerhalb von FlypSite werden diese von Servern des jeweiligen Services abgerufen; das geht mit Nutzungsspuren (Logeinträgen u.ä.) auf den Fremdservern und in folgenden Fällen mit 3rd-Party-Cookies einher: Twitter (Bildabruf von twimg.com), youtube.com,  vine.co. 

Unter Umständen werden Medien-Abspieler (Videoplayer u.ä.) des Kunden in FlypSite eingebunden, die ebenfalls Nutzungsspuren verursachen und Cookies setzen können.

##### Fonts #####
FlypSite lädt Fonts von google.com per externem Stylesheet. Soweit bekannt, setzt Google einen Cookie und liefert angepasste Fonts-Dateien je nach den User-Agent des Browsers.

##### Verwendung von Zählpixeln #####

FlypSite benutzt standardmässig keine Zählpixel, bietet den Kunden aber die Möglichkeit, ihre spezifischen Zählpixel zu integrieren.

##### Websocket #####
FlypSite benutzt die Websocket-Technologie, um Inhalte zeitnah an den Webbrowser zu liefern. Dabei bedient sich 4=1 des Dienstes Pusher.com. Durch Pusher.com werden 3rd-Party-Cookies für die Domänen pusherapp.com und pusher.com gesetzt.

  * Pusher.com <a href="https://pusher.com/legal/privacy" target="_blank">Datenschutz</a>, <a href="http://pusher.com/legal/terms" target="_blank">AGB</a>

##### Cookies #####

FlypSite setzt im Betrieb folgende Cookies:

  * "FLYPID": beim Aufruf der FlypSite-Website, beinhaltet den FlypSite-Session-Key
  * "FLYPEV": beim Aufruf der FlypSite-Website, beinhaltet die Liste der besuchten Events
  * "FLYPNN": wenn der Benutzer Kommentare absendet, beinhaltet den vom Benutzer selbst angegebenen Namen/Pseudonym
  * "FLYP-POLL-{pollid}: wenn der Benutzer eine Poll-Option wählt, beinhaltet eine ID für die gewählte Option

Die Cookies werden temporär, für ein Jahr, gesetzt.

##### Polls #####

Setzt die Redaktion die Pollfunktion von FlypSite ein, wird bei abgegebener Stimme eines Benutzers die gewählte Option an den Server übertragen und gespeichert. Das Stimmverhalten wird der Benutzersession zugeordnet, um mehrfaches Abstimmen zu verhindern.

### Benutzerbezogene Speicherung von Daten ###

##### Frontend #####
Von jedem Frontend-Benutzer werden folgende Daten im FlypSite-System gespeichert:
    * Sessionkey: eindeutige Kennung eines Benutzers
    * IP-Adresse
    * Browser: Art des Webbrowsers
    * fitime ("First Impression Time", Zeitpunkt erster Aktivität)
    * litime ("Last Impression Time", Zeitpunkt letzter Aktivität)

Diese Daten dienen dem ordnungsgemäßen Betrieb des Services; außerdem werden zusammenfassende Nutzungsstatistiken für den Kunden und zur Kostenabrechnung erstellt.

##### Backend #####

Von jedem Backend-Benutzer (Redakteur, Autor, Manager) werden folgende Daten im FlypSite-System gespeichert:
    * Mailadresse (muss)
    * Name (muss)
    * Passwort (muss)
    * Telefonnummer (kann)
    * Zuordnung zu Owner (Mandant, intern)
    * Rolle (intern)

Diese Daten dienen dem ordnungsgemäßen Betrieb des Services, insbesondere der Mandantenfähigkeit des Systems.

### Weitergabe von Daten an Dritte ###

4=1 gibt Daten nicht an Dritte weiter. 

Der Kunde kann in FlypSite publizierte Nachrichten in eigener Verantwortung weiter verarbeiten.

### Verwendung für andere Zwecke ###

4=1 verwendet die gespeicherten nur zum Betrieb des Live-CMS (Hauptzweck) sowie für zusammenfassende Auswertungen für den Kunden (Anzahl eingesammelter Nachrichten, Anzahl und Verlauf der Visits für FlypSite-Webausspielungen) und für Abrechnungszwecke (Gesamtzahl der Visits). 4=1 speichert Personendaten der Backend-User, um den Zugriff auf die Redaktionsoberfläche zu schützen (Zugriff nur mit Autorisierung).
### Technische und organisatorische Maßnahmen ###

**Bei der Verarbeitung personenbezogener Daten sind nach dem jeweiligen Stand der Technik Maßnahmen zu treffen, die geeignet sind zu gewährleisten, dass**
 
**1.) ... nur Befugte personenbezogene Daten zur Kenntnis nehmen können (Vertraulichkeit).**

4=1 stellt sicher, dass jeder Zugriff auf das FlypSite-Backend, der redaktionellem Personal Einsicht in die Daten und die Möglichkeit zur Publikation von Daten ermöglicht, an ein "Autoren"-Login geknüpft ist, das passwortgeschützt ist und dessen Passwörter nach Stand der Technik sicher gespeichert sind.
Das Recht zur Einladung weiterer Mitarbeiter ist einer spezifischen Rolle ("Manager") zugeordnet. Der Kunde stellt sicher, dass die Manager-Rolle verantwortungsvoll wahrgenommen wird.

4=1 sichert den Zugang zu den Servern des FlypSite-Livesystems für eigene Mitarbeiter mit technischen und organisatorischen Mitteln.  
Technisch: Zugriff nur über den verschlüsselten Zugangsweg SSH mit hinterlegtem Publickey.
Organisatorisch: Zugriff nur für Administratoren und Support-Mitarbeiter.

Havarie-Zugriffe: Die Havarie-Funktionen zum Server-Neustart und zum Zugriff über eine serielle Konsole sind passwortgeschützt und stehen nur Administratoren zur Verfügung.
Weitere Schnittstellen zum Zugriff auf das System stehen nicht zur Verfügung.

4=1 stellt sicher, dass Logdateien und nicht mehr genutzte Ausspielverzeichnisse nach 30 Tagen gelöscht werden. Der Kunde kann eigene FlypSite-Events inkl. der zugehörigen Datenbankinhalte vollständig löschen, wenn sie nicht mehr benötigt werden.

Bzgl. "Technischen und organisatorischen Maßnahmen nach Anlage zu §9 BDSG" der 1&1 Internet AG vgl. Anhang 1.

 
**2.) ... personenbezogene Daten während der Verarbeitung unversehrt, vollständig und aktuell bleiben (Integrität).**

4=1 stellt sicher, dass durch die einzelnen Schritte der Bearbeitung durch FlypSite-Serversoftware (Abruf vom Service - Speicherung in der Datenbank - Veröffentlichung im Backend - Auslieferung für die Clients) die Daten unversehrt, vollständig und aktuell bleiben, soweit der Nachrichteninhalt betroffen ist (FlypSite ignoriert einen Teil der Metadaten). 

4=1 stellt sicher, dass der Schreibzugriff, der redaktionellem Personal eine Veränderung der Daten ermöglicht, an ein Autoren-Login geknüpft ist. 

Es gibt keine technischen Maßnahmen, die einen Redakteur davon abhalten, Nachrichteninhalte zu verändern. Bzgl. Zuordnung zur Originalnachricht vgl. aber 4.)

 
**3.) ... personenbezogene Daten zeitgerecht zur Verfügung stehen und ordnungsgemäß verarbeitet werden können (Verfügbarkeit).**
 
4=1 stellt durch organisatorische und technische Massnahmen sicher, dass

  * die Betriebssicherheit der Server gegeben ist (IT Grundschutz, soweit nicht im Aufgabenbereich der 1und1 Internet AG),
  * Systeme auf aktuellem Softwarestand sind,
  * der Zugriff auf die Server gesichert ist,
  * nur befugte Personen zugreifen und diese bzgl. dem Umgang mit vertraulichen Daten formal (durch die Arbeitsverträge) gebunden und inhaltlich geschult sind,
  * Daten regelmäßig gesichert werden,
  * die Weiterentwicklung des Systems organisatorisch und technisch geregelt ist, um die Risiken bei Systemänderungen zu minimieren.

4=1 stellt durch Monitoring sicher, dass Ausfälle kurzfristig bemerkt werden. 
Notfallhandbücher beschreiben die Vorgehensweisen im Havarie-Fall. Ein Bereitschaftsdienst ist organisiert.

4=1 stellt durch die Nutzung von Content Delivery Networks (Akamai bzw. Amazon S3/Cloudfront) sicher, dass Hochlast-Situationen abgefangen werden, ohne die eigenen Server zu beeinträchtigen. 

4=1 liefert die Initialdaten der öffentlichen Streams für die FlypSite-Clients über die Google AppEngine aus. Damit ist die nötige Flexibilität der Auslieferung (laufend veränderte Initialdaten) bei maximaler Skalierbarkeit sichergestellt. Über die Google AppEngine kann auch die Live-Ausspielung bedient werden (Poll-Kommunikation als Fallback), falls Pusher.com ausfällt.  
 
**4.) ... jederzeit personenbezogene Daten ihrem Ursprung zugeordnet werden können (Authentizität).**

4=1 stellt sicher, dass jede Nachricht im System auf eine Originalnachricht und einen Urheber zurückgeführt werden kann, auch wenn die Nachricht zwischenzeitlich redaktionell bearbeitet wurde.

  * Für Nachrichten aus den SocialMedia-Services wird eine Referenz auf die Originalnachricht (URL) in der Datenbank gespeichert. (Der Urheber der Nachricht ist durch einen SocialMedia-Account ausgewiesen).
  * Nachrichten, die per Mail einlaufen, werden als Originalnachricht in einer Logdatei gespeichert. (Der Urheber der Nachricht ist durch die Mailadresse des Absenders ausgewiesen.)
  * Kommentar- und Direktnachrichten werden in einer Logdatei gespeichert. (Der Urheber der Nachricht ist nur mit Pseudonym bekannt)


**5.) ... festgestellt werden kann, wer wann welche personenbezogene Daten in welcher Weise verarbeitet hat (Revisionsfähigkeit).**

Es werden keine derartigen Maßnahmen getroffen. Änderungen an Nachrichten werden nicht protokolliert. 
 
**6.) ... die Verfahrensweisen bei der Verarbeitung personenbezogener Daten vollständig, aktuell und in einer Weise dokumentiert sind, dass sie in zumutbarer Zeit nachvollzogen werden können (Transparenz).**

Die Redaktion kann im FlypSite-Backend selbst sicherstellen, dass Teilnehmer an einem FlypSite-Event ausdrücklich darauf hingewiesen werden, dass Ihre Nachricht veröffentlicht werden kann (bei Teilnahme via Direktnachricht und Kommentar). Wenn die Redaktion eine Flypsite-Mailadresse an die Öffentlichkeit kommuniziert, hat sie die Aufgabe, entsprechend eindeutig auf die Verwendung der zugesandten Nachrichten hinzuweisen.

### Datenschutzhinweis für Enduser ###
    
    Für unser Liveblog-Angebot wird der Dienst FlypSite der Firma 4=1 GmbH in 
    Hamburg verwendet. Wenn Sie eine Seite mit Live-Blog aufrufen, baut Ihr 
    Browser eine direkte Verbindung mit dem Server des Dienstleisters auf. 
    Ihre IP-Adresse und weitere gerätebezogene Informationen werden 
    übertragen und gespeichert. 
    Diese Daten werden nicht an Dritte weitergegeben. 
    
    Dienstleister und Hoster haben Ihren Firmensitz in Deutschland und 
    sind zur Einhaltung der deutschen Datenschutzgesetze verpflichtet. 
    
    Die Live-Blog-Seite setzt zudem temporäre Cookies auf Ihrer Festplatte. 
    Cookies und Datenübermittlung dienen ausnahmslos dem Zweck, dass Sie 
    die interaktiven Features des Live-Blogs nutzen können. 
    
    Nutzen Sie die Direkteingabe und die Kommentarfunktion nur, wenn Sie 
    damit einverstanden sind, dass Ihre Nachricht gespeichert wird und 
    durch die Redaktion veröffentlicht werden kann. 
    
    Nutzen Sie die Möglichkeit, eine Mail an FlypSite zu senden, nur, 
    wenn Sie damit einverstanden sind, dass der Absendername, der Text 
    der Mail und evtl. mitgesandte Bilder gespeichert und veröffentlicht 
    werden. Ihre Mailadresse wird gespeichert, aber nicht veröffentlicht.

### Datenschutzerklärung für die "Easy FlypSite Extension" (Chrome und Firefox) ###

FlypSite ist ein Live-CMS zur Berichterstattung aus den sozialen Medien. 
Die Easy FlypSite-Extension erlaubt Ihnen, Webinhalte an ein spezifische FlypSite-Event zu senden.

Aus diesem Grund werden folgende Daten in Ihrem Browser gespeichert:

- Ein eventspezifisches FlypSite-Token. Sie erhalten dieses Token, wenn Sie im FlypSite-Backend ein Event auswählen und dann auf das Icon der FlypSite-Extension klicken. Es erlaubt Ihnen in der Folge, Webinhalte an das FlypSite-Backend zu schicken, um dort neue Nachrichten zu erzeugen. Dieses Token wird mit jedem Request der Easy FlypSite-Extension zur Bestimmung des richtigen Events zurückgeschickt.
- Wenn Sie Facebook-Posts einsammeln wollen: Ein Facebook-OAuth-Token, das wir in einem Anmeldedialog von Ihnen abfragen. Dieses Token wird NICHT an das FlypSite-Backend gesendet.

In folgenden Fällen werden Daten an das FlypSite-Backend übertragen:
- Wenn Sie das Icon der Easy FlypSite-Extension auf einer Facebook-Seite anklicken: die Extension nutzt das im Browser gespeicherte OAuth-Token, um die Bestandteile des Facebook-Posts zu erhalten, und überträgt nur den Facebook-Post an das FlypSite-Backend.
- Wenn Sie die Easy FlypSite-Extension per Rechtsklick auf einem Tweet oder per Klick auf das Extension-Icon aktivieren, während Sie auf twitter.com sind: Es wird die Tweet-ID des betreffenden Tweets an das FlypSite-Backend übertragen.
- Wenn Sie das Icon der FlypSite-Extension auf einer beliebigen anderen Webseite anklicken: Es wird die URL an das FlypSite-Backend übertragen.

Wozu finden diese Datenübertragungen statt? Sie können die eingesammelten Posts in FlypSite verwenden, um sie im Rahmen Ihres FlypSite-Events zu veröffentlichen.