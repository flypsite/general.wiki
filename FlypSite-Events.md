## FlypSite-Events ##

### Was ist ein "Event"? ###
Ein "Event" ist die Ordnungseinheit in FlypSite. Für jede Ihrer Veranstaltungen legen Sie ein neues FlypSite-Event an. Drei verschiedene Eventtypen stehen Ihnen zur Verfügung: für Webausspielungen den TwoList-Event (enthält auch den Client TwoListWithVideo) und den Classic-Event und für Ihre Sendegrafik den Broadcast-Event. 

Die beiden Eventtypen für Webausspielungen enthalten mehrere Web-Clients, die verschiedene Darstellungsoptionen anbieten. Im Twolist-Event können Sie zwischen "One-List", "TwoList", "TwoListWithVideo", "ResponsiveTiles" und dem "FlypSite Teaser" wählen.  Im Classic-Event haben sie die Wahl zwischen “The Classic FlypSite Client" (Standard Kachel-Client), “The Classic FlypSite Wall" (das ist eine Signage-Lösung für große Screens), “The Classic FlypSite with a little space" (Kacheln mit Abstand), "FlypSite Teaser" und dem "The Mobile FlypSite Client". Sie können auch einen Client wählen, der die Mobilausspielung integriert. Weitergehende Einstellungen für Ihre Webclients nehmen Sie unter <a href="https://github.com/flypsite/general/wiki/FlypSite-Clients">FlypSite-Clients</a> vor.
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
| "One-List" | 1 Liste  |
| "TwoList" | zwei Listen  |
| "TwoListWithVideo" | zwei Listen mit Banner und optional Video |


Sie können eventspezifische Designänderungen für die Web-Clients vornehmen (unter Specials/CSS-Editor/event.css).

Sie können Autoren für genau einen Event einladen und Sie bearbeiten alleine oder gemeinsam mit anderen die Nachrichten eines Events.

Die Dauer eines Events kann dabei sehr unterschiedlich sein: Bei der Berichterstattung über ein Konzert ist das Event vielleicht nur 4 Stunden lang; beim Liveblog einer <a href="https://live.flyp.tv/ndr/europa-grenzenlos/index.html" target="_blank">Wanderung durch die Alpen</a> kann es auch einmal drei Monate lang sein. Auch Dauerevents, die ein Jahr oder länger laufen, sind denkbar.


### Eventzeiten sind wichtig! ###
Bitte machen Sie sich beim Anlegen eines Events die Mühe, Event-Startdatum und Eventdauer anzugeben (in der Checkliste beim Neuanlegen eines Events, später erreichbar vom Dashboard). Wenn ein Event keine(n) Startzeitpunkt/Dauer hat, werden laufende Kollektoren 24 Stunden nach Start automatisch ausgeschaltet. 

Übrigens müssen Sie Kollektoren **immer** manuell starten - sie laufen bei Eventstart nicht alleine los! (Checkliste oder Collectors-Seite).
	
### Neuen Event anlegen ###

Um einen neuen Event anzulegen, klicken Sie im Dashboard auf “Neuen Event anlegen”. Darauf erscheint ein Dialogfenster, in dem Sie wie folgt vorgehen:

![Neuer Event](handbuch/5neuerevent.png)

1. Geben Sie hier den Namen des Events ein
2. Wählen Sie den Event-Typ aus dem Drop-Down Menu aus
3. Bestätigen Sie mit einem Klick auf “Event anlegen” 

Nach dem  Anlegen des Events gelangt man zur Checkliste. In der Checkliste können Sie dem Event einen Titel und eine ausführliche Beschreibung geben und die Eventdauer festlegen. Eine einfache Konfiguration der Kollektoren können Sie direkt in der Checkliste vornehmen. Reichen die Mittel dort nicht aus, wechseln Sie nach dem Abschicken der Checkliste auf die Collectors-Seite. 

## Eventtypen ##

#### Broadcast-Event ####
Dieser Eventtyp enthält einen Minimalbestand an Listen; nutzen Sie ihn für die Sendegrafik-Ausspielung mit FlypCaster, wenn keine Webausspielung geplant ist.

#### TwoList-Event, TwoListWithVideo-Event ####
Nutzen Sie die Twolist-Eventtypen, um einen Event mit FlypSite-Listen einzurichten. 

#### Classic-Event ####
Nutzen Sie den Classic-Eventtyp, um einen Event mit dem FlypSite-Grid-Client einzurichten. Classic Events können über den Publisher und den Drag-n-Drop-Publisher bestückt werden.