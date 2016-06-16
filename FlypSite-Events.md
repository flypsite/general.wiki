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
Der Two-List Event beruht im wesentlichen auf zwei öffentlichen Listen (´out1´ und ´out2´, bzw. "Redaktionelle Ausgangsliste" und "Soziale Ausgangsliste", benannt), die in den zugehörigen Clients beide dargestellt werden können – oder es wird nur eine der Liste präsentiert.
Die Clients und ihre Besonderheiten sind:

* **TwolistWithVideo**: zwei Listen (links Red. Ausgangsliste, rechts Soz. Ausgangsliste) sowie zusätzlich Banner und Video – ideal zur Stand-alone-Präsentation. Voll responsiv.
* **Responsive Tiles**: nur die red. Ausgangsliste, präsentiert als voll-responsive Liste von quadratischen Kacheln. Mit Banner und optionalem Video auch für Stand-alone-Präsentation geeignet.
* **The FlypSite Teaser**: die red. Ausgangsliste, wobei die Nachrichten im Vollbild präsentiert werden. Geeignet als Teaser-Element oder auch für die Display-Bespielung (z.B. LED-Wand). Voll responsiv.
* **Twolist, Onelist1, Onelist2**: embedbare, responsive Clients ohne Banner und Videobereich. Stellen beide Listen bzw. nur die red. Ausgangsliste (Onelist 1) oder nur die soz. Ausgangsliste (Onelist 2) dar.

#### Classic-Event ####
Der Classic Event zeichnet sich durch ein Grid aus, das sieben Kacheln präsentiert. Visuell ansprechende Inhalte lassen sich mit diesem Eventtyp gut in Szene setzen. In diesem Eventtyp gibt es zahlreiche öffentliche Listen, so dass die Bestückung im Publisher mühsam ist. Nutzen Sie stattdessen den Drag-and-Drop-Editor (D&D im Menü), mit dem Sie direkt die einzelnen Positionen des Grids bespielen können.

Ein Classic Event bietet folgende Web-Clients an: 
* **The Classic FlypSite Client**: Standard Kachel-Client mit Video- und Bannerbereich sowie Social-Stream-Kachel und Chateingabe. Werden Nachrichten aus dem Kachelbereich durch neue ersetzt "fallen" Sie in den Content Stream im unteren Seitenbereich.
* **The Classic FlypSite with a little space**: etwas "Luft" zwischen den Kacheln, sonst entsprechend The Classic FlypSite Client
* **The Classic FlypSite Wall**: Nur Banner und Kachelbereich zur Präsentation auf Displays.
* **FlypSite Teaser**: Vollbild-Präsentation der Nachrichten im Content-Stream.
* **The Mobile FlypSite Client**: Adaption des Classic FlypSite Clients für Mobilausspielungen.

Die automatische Umschaltung zwischen 'Mobile' und 'Classic' bzw. zwischen 'Mobile' und 'Classic with a little Space' erfolgt durch die beiden Weichen, die Sie ebenfalls auf der Clientseite vorfinden.

#### Broadcast-Event ####
Dieser Eventtyp enthält einen Minimalbestand an Listen; nutzen Sie ihn für die Sendegrafik-Ausspielung mit FlypCaster, wenn keine Webausspielung geplant ist.