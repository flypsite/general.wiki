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
Der Two-List Event ist der klassische Listen-Event von FlypSite. Der Event besteht aus zwei Listen, die im Frontend nebeneinander dargestellt werden. Die erste Liste bildet den “Redaktionellen Stream” und die zweite den “Social Stream”. Beide Listen können auch einzeln dargestellt werden.
Im Twolist-Event stehen Ihnen folgende Web-Clients zur Verfügung: "One-List", "TwoList", "TwoListWithVideo" (enthält ein Banner und optional Video), "ResponsiveTiles" (enthält ein Banner, optional Video und rendert die Nachrichtenliste als Kacheln) und der "FlypSite Teaser". 

z.B. <a href="https://live.flyp.tv/eurovision/esc-finale2016/index.html">Der Eurovision Song Contest 2016</a>

#### Classic-Event ####
Der Classic Event zeichnet sich durch das Kachel-Grid aus. Das Kachel-Grid besteht aus sieben Kacheln, wobei fünf Kacheln im 16:9 Format und zwei Kacheln im 16:18 Format dargestellt werden. Visuell ansprechende Inhalte lassen sich mit diesem Event gut in Szene setzen. Neben dem Kachel-Grid ist der Classic Event mit einer direkten Kommentar-Eingabe und einem Livestream/Video-Element ausgestattet.
Mit dem Drag & Drop Editor lassen sich die einzelnen Kacheln bestücken und so Sinnzusammenhänge und Korrespondenzen zwischen Beiträgen aubauen.
Beispiel: Die Europawahl 2014 auf tagesschau.de
Ein Classic Event bietet folgende Web-clients an: “The Classic FlypSite Client" (Standard Kachel-Client), “The Classic FlypSite Wall" (das ist eine Signage-Lösung für große Screens), “The Classic FlypSite with a little space" (Kacheln mit Abstand), "FlypSite Teaser" und dem "The Mobile FlypSite Client". Sie können auch einen Client wählen, der die Mobilausspielung integriert. 

z.B. <a href"https://live.flyp.tv/messefrankfurt/tendence/classic1080.html">Tendence - Messe Frankfurt</a>

#### Broadcast-Event ####
Dieser Eventtyp enthält einen Minimalbestand an Listen; nutzen Sie ihn für die Sendegrafik-Ausspielung mit FlypCaster, wenn keine Webausspielung geplant ist.
