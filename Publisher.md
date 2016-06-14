## Arbeiten im Publisher und Drag-and-Drop-Publisher (DnD) ##

#### Der Publisher ####

Im Publisher können Sie Nachrichten von der linken Liste in die rechte Liste verschieben – dabei ist es egal, ob es sich hierbei um eine öffentliche Liste, die in einem Web-Client angezeigt wird, oder eine private (z.B. redaktionelle Vorbereitungs-) Liste handelt.

![Publisher](handbuch/publisherAllgemein.png)

1. a+b: Welche Listen dargestellt werden wählen Sie im jeweiligen Aufklappmenü über den Listen für die Quelle (links) und das Ziel (rechts) aus. 
2. a+b: Aktivieren Sie die "Pause"-Taste, wenn die Nachrichten nicht automatisch einlaufen sollen. FlypSite zeigt dann an, wieviele Nachrichten zwischenzeitlich eingegangen sind; sie werden sichtbar, wenn Sie den automatischen Einlauf wieder erlauben.
3. Benutzen Sie die Suche um Nachrichten in der ausgewählten Liste wiederzufinden. 
4. FlypSite bietet zusätzlich drei Filter an. Alle/Keine Nachrichten, Markierte/Nicht-markierte Nachrichten, gesendete/nicht-gesendete Nachrichten (Broadcast-Events only)
5. a+b: Eigene Nachrichten erstellen: Klick auf `new message` am Kopf der Listen im Publisher öffnet den Nachrichten-Editor. Sie können eine Headline und einen Text eingeben, ein Bild von Ihrer Festplatte hochladen (Klick für Datei-öffnen-Dialog, oder per Drag-and-Drop) und unter `show more`, einen Link und eine Infozeile hinzufügen. Der Nachrichten-Editor bleibt geöffnet, bis Sie wieder auf `close editor` klicken. Sie können den Editor auch auf einer öffentlichen Liste öffnen, dann publizieren Sie mit dem Abschicken der Nachricht automatisch in diese Liste. Als Autor der Nachricht wird Ihr Username, mit dem Sie in FlypSite eingeloggt sind, verwendet. 

#### Der Drag-n-Drop-Publisher (D&D) ####

Der Drag-n-Drop-Publisher (D&D) bietet mehr Komfort zum Befüllen des Classic-Clients. 

![D&D-Publisher](handbuch/DDpublisher.png)

1. Ihre ausgewählte Liste 
2. Sie ziehen Nachrichten aus der Liste auf eine Position des Classic-Grids. 
3. Danach wird eine Vorschau der Nachricht (in allen zur Verfügung stehenden Layouts) sichtbar. Jeder Position im Grid ist ein CSS-Style zugeordnet. 
4. Sie können mit Klick aber auch einen anderen CSS-Style auswählen. 
5. Klicken Sie auf die Nachricht, um sie zu veröffentlichen. *Tipp: Manchmal, z.B. bei Videonachrichten, ist die ganze Nachrichtenfläche mit interaktiven Funktionen belegt. Klicken Sie dann auf den Layout-Namen, um die Nachricht zu veröffentlichen!*

#### Die Nachricht ####

![Nachricht](handbuch/nachricht.jpg)

1. User-Icon
2. User-Name
3. User-Handle sowie die Quelle, und ggf. der Modus, mit dem die Nachricht gefunden wurde
4. Headline
5. Nachrichtentext
6. ggf. ein Link (nur sinnvoll bei "..._link"-, "iframe" und "video"-Layouts)
7. Medientyp, wenn ein Bild/Video vorhanden ist
8. Quickpublish: Shortcut, um in die Soziale Ausgangsliste zu publizieren (das Ziel ist im Plumber änderbar)
9. "Medienklammer": s.u.
10. Nachricht aus dieser Liste löschen
11. Publizieren: Lässt die Nachricht in die rechts ausgewählte Zielliste einlaufen
12. Miniatur des Bildes bzw. Vorschaubildes des angehängten Videos (bei Klick: Bild-Editor)
13. Diese Nachricht markieren
14. Style der Nachricht
15. zugewiesenes Template
16. zugewiesene Größe
17. Nachrichten-Zeitpunkt (Zeitpunkt des Postens)
18. Das grüne Rechteck zeigt an, dass diese Nachricht in mindestens einer öffentlichen Liste publiziert wurde



#### Nachrichten im Publisher editieren ####

Mit Klick auf das Stift-Icon können Sie Nachrichten im Publisher und DnD zum Editieren "öffnen". Klicken Sie auf den Haken, um Ihre Änderung zu sichern.

*Tipp: Sie können Style, Layout und Size ebenfalls verändern. "Öffnen" Sie die Nachricht mit Klick auf das Stift-Icon und klicken Sie beispielsweise auf die Style-Angabe `plain`. Es öffnet sich eine Liste der vorhandenen Styles. Wählen sie einen anderen Style aus. [Styles und Templates](Styles-und-Templates) sind im entsprechenden Abschnitt erläutert. Die Size-Angabe (z.B. `base`) sollten Sie nicht ändern (wird im DnD automatisch geändert).*

***Wichtig: Eine Nachricht gibt es in FlypSite normalerweise genau einmal - im ganzen Event. Selbst wenn die Nachricht in mehreren Listen existiert, ist es immer dieselbe Nachricht und eine Änderung wirkt sich in allen diesen Instanzen der Nachricht gleichermaßen aus. Editieren Sie also eine Nachricht im Eingang, die bereits veröffentlicht ist, so wird auch die veröffentlichte Nachricht geändert!*** Benötigen Sie eine Kopie der Nachricht (einen "Clone"), so haben Sie im [Plumber](Plumber) die Möglichkeit, diese herzustellen; die Funktion ist im Filter-Dialog angesiedelt.

#### Die "Medienklammer" ####

Das kleine Büroklammer-Icon an jeder Nachricht öffnet einen Dialog mit einem Eingabefeld. Fügen Sie hier

* eine Bild-URL
* eine Video-URL (YouTube-Seite, direkte URL auf eine MP4-Datei, ...)
* eine URL einer Webseite, die ein Bild/Video enthält

ein, um der Nachricht das Medium zuzuweisen. Nicht in jedem Fall wird FlypSite ein Medium finden; dann ändert sich die Nachricht nicht. Im Normalfall sollte das gewünschte Medium importiert werden, und die Nachricht sich automatisch aktualisieren.

*Tipp: Hinter der Medienklammer verstecken sich noch einige Spezialfunktionen. Geben Sie im Dialog `#slideshow Ein Name` ein, um eine benannte, leere Slideshow zu erzeugen. Es erscheint eine Anzeige `Dieser Container enthält 0 Nachrichten (xxxxx)  show >`. Klicken Sie auf `show`, um die Inhaltsliste für die Slideshow (die noch leer ist) im rechten Publisher-Bereich zu öffnen. Hierher können Sie nun eigene Nachrichten (Texte und Bilder) in die Slideshow verschieben.

#### Der Bildausschnitt-Editor ####

![Bildausschnitt-Editor](handbuch/bildeditor.jpg)

Öffnen Sie den Bildausschnitt-Editor im Publisher/DnD mit einem Klick auf das Bild.

* Legen Sie anhand der gelb-gestrichelten Linie den Bildausschnitt fest.
* Mit einem Klick ins Bild können Sie zudem die Bildmitte festlegen.
* Aktivieren Sie "Zoom", um in Listenclients den Bildausschnitt zu erzwingen.
* In der Preview sehen Sie die getätigten Veränderung des Bildausschnitts in verschiedenen Seitenverhältnissen.
* Verlassen Sie den Bildausschnitt-Editor mit einem Klick auf den Haken.

Im Classic-Client, im FlypSite Teaser und u.U. in anderen Verwendungen (Sendegrafik) werden Sie u.U. nicht genau den festgelegten Bildausschnitt sehen. Diese Clients nutzen die Informationen, um den optimalen Bildausschnitt zu ermitteln, *der dann im vom Client festgelegten Seitenverhältnis dargestellt wird.* Der festgelegte Bildmittelpunkt wird dabei immer sichtbar sein.

#### User blockieren ####

![User editieren](handbuch/useredit.jpg)

User, deren Nachrichten Sie für Ihre redaktionelle Berichterstattung nicht benötigen, können Sie mit zwei Klicks blockieren: Klicken Sie auf das User-Icon im Publisher, um auf die User-editieren-Seite zu kommen. Dort klicken Sie auf `User blockieren`.

Insbesondere bei automatisch veröffentlichten Streams ist diese Funktion nützlich. Blockieren Sie User, die nichts zu Thema beitragen (z.B. auch "Trending"-Autotweets). Bereits veröffentlichte Nachrichten müssen Sie leider manuell im Publisher löschen.