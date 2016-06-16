## FlypSite-Events ##

### Was ist ein "Event"? ###
Ein "Event" ist die Ordnungseinheit in FlypSite. Für jede Ihrer Veranstaltungen legen Sie ein neues FlypSite-Event an. Drei verschiedene Eventtypen stehen Ihnen zur Verfügung: für Webausspielungen den TwoList-Event (enthält auch den Client TwoListWithVideo) und den Classic-Event und für Ihre Sendegrafik den Broadcast-Event. 

Die beiden Eventtypen für Webausspielungen, Twolist und Classic, enthalten mehrere Web-Clients, die verschiedene Darstellungsoptionen anbieten, s.u. Weitergehende Einstellungen für Ihre Web-Clients nehmen Sie unter [FlypSite-Clients](FlypSite-Clients) vor.

Sie können eventspezifische Designänderungen für die Web-Clients vornehmen (unter Specials/CSS-Editor/event.css).

Sie können Autoren für genau einen Event einladen [Author-Verwaltung](Author-Verwaltung) und Sie bearbeiten alleine oder gemeinsam mit anderen die Nachrichten eines Events.

Die Dauer eines Events kann dabei sehr unterschiedlich sein: Bei der Berichterstattung über ein Konzert ist das Event vielleicht nur 4 Stunden lang; beim Liveblog einer <a href="https://live.flyp.tv/ndr/europa-grenzenlos/index.html" target="_blank">Wanderung durch die Alpen</a> kann es auch einmal drei Monate lang sein. Auch Dauerevents, die ein Jahr oder länger laufen, sind denkbar.


### Eventzeiten sind wichtig! ###
Bitte machen Sie sich beim Anlegen eines Events die Mühe, Event-Startdatum und Eventdauer anzugeben (in der Checkliste beim Neuanlegen eines Events, später erreichbar vom Dashboard). Wenn ein Event keine(n) Startzeitpunkt/Dauer hat, werden laufende Kollektoren 24 Stunden nach Start automatisch ausgeschaltet. 

Übrigens müssen Sie Kollektoren **immer** manuell starten - sie laufen bei Eventstart nicht alleine los! (Checkliste, Dashboard oder Collectors-Seite).
	
### Neuen Event anlegen ###

Um einen neuen Event anzulegen, klicken Sie im Dashboard auf “Neuen Event anlegen”. Darauf erscheint ein Dialogfenster, in dem Sie wie folgt vorgehen:

![Neuer Event](handbuch/5neuerevent.png)

1. Geben Sie hier den Namen des Events ein
2. Wählen Sie den Event-Typ aus dem Drop-Down Menu aus
3. Bestätigen Sie mit einem Klick auf “Event anlegen” 

Nach dem  Anlegen des Events gelangt man zur Checkliste. In der Checkliste können Sie dem Event einen Titel und eine ausführliche Beschreibung geben und die Eventdauer festlegen. Eine einfache Konfiguration der Kollektoren können Sie direkt in der Checkliste vornehmen. Reichen die Mittel dort nicht aus, wechseln Sie nach dem Abschicken der Checkliste auf die Collectors-Seite. 

## Eventtypen ##

#### TwoList-Event ####
Der Two-List Event beruht im wesentlichen auf zwei öffentlichen Listen (´out1´ und ´out2´ bzw. "Redaktionelle Ausgangsliste" und "Soziale Ausgangsliste" benannt), die in den zugehörigen Clients beide dargestellt werden können – oder es wird nur eine der Liste präsentiert.
Die Clients und ihre Besonderheiten sind:

* **TwolistWithVideo**: zwei Listen (links Red. Ausgangsliste, rechts Soz. Ausgangsliste) sowie zusätzlich Banner und Video – ideal zur Stand-alone-Präsentation. Voll responsiv.
* **Responsive Tiles**: nur die red. Ausgangsliste, präsentiert als voll-responsive Liste von quadratischen Kacheln. Mit Banner und optionalem Video auch für Stand-alone-Präsentation geeignet.
* **The FlypSite Teaser**: die red. Ausgangsliste, wobei die Nachrichten im Vollbild präsentiert werden. Geeignet als Teaser-Element oder auch für die Display-Bespielung (z.B. LED-Wand). Voll responsiv.
* **Twolist, Onelist1, Onelist2**: embedbare, responsive Clients ohne Banner und Videobereich. Stellen beide Listen bzw. nur die red. Ausgangsliste (Onelist 1) oder nur die soz. Ausgangsliste (Onelist 2) dar.

#### Classic-Event ####
Der Classic Event zeichnet sich durch das Kachel-Grid aus. Das Kachel-Grid besteht aus sieben Kacheln, wobei fünf Kacheln im 16:9 Format und zwei Kacheln im 16:18 Format dargestellt werden. Visuell ansprechende Inhalte lassen sich mit diesem Event gut in Szene setzen. Neben dem Kachel-Grid ist der Classic Event mit einer direkten Kommentar-Eingabe und einem Livestream/Video-Element ausgestattet.
Mit dem Drag & Drop Editor lassen sich die einzelnen Kacheln bestücken und so Sinnzusammenhänge und Korrespondenzen zwischen Beiträgen aubauen.
Beispiel: Die Europawahl 2014 auf tagesschau.de
Ein Classic Event bietet folgende Web-clients an: “The Classic FlypSite Client" (Standard Kachel-Client), “The Classic FlypSite Wall" (das ist eine Signage-Lösung für große Screens), “The Classic FlypSite with a little space" (Kacheln mit Abstand), "FlypSite Teaser" und dem "The Mobile FlypSite Client". Sie können auch einen Client wählen, der die Mobilausspielung integriert. 

z.B. <a href"https://live.flyp.tv/messefrankfurt/tendence/classic1080.html">Tendence - Messe Frankfurt</a>

#### Broadcast-Event ####
Dieser Eventtyp enthält einen Minimalbestand an Listen; nutzen Sie ihn für die Sendegrafik-Ausspielung mit FlypCaster, wenn keine Webausspielung geplant ist.
