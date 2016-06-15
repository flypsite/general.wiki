#### Die Nachricht - Grundaufbau ####

![Nachricht](handbuch/nachricht.png)

1. User-Icon
2. User-Name
3. User-Handle sowie die Quelle, und ggf. der Modus, mit dem die Nachricht gefunden wurde
4. Bei Mouseover sichtbar: klick auf edit führt zu den Usereinstellungen. s.u.
5. Bei Mouseover sichtbar: mit dem Klick auf den Stift wird die Nachricht bearbeitbar. s.u.
6. Headline
7. Nachrichtentext
8. ggf. ein Link (nur sinnvoll bei "..._link"-, "iframe" und "video"-Layouts)
9. Angabe des Medientyp, wenn ein Bild/Video vorhanden ist
10. "Quickpublish"-Button: Shortcut, um in die Soziale Ausgangsliste zu publizieren (das Ziel ist im Plumber änderbar)
11. "Medienklammer"-Button: Bilder und Videos zu einer Nachricht hinzufügen oder Slideshow-Nachricht erzeugen. s.u.
12. "Papierkorb"-Button: Nachricht aus dieser Liste löschen
13. "Rechtspfeil"-Button: die Nachricht wird in rechts ausgewählte Zielliste geschoben.
14. Miniatur des Bildes bzw. Vorschaubildes des angehängten Videos (bei Klick: Bild-Editor)
15. "Stern"-Button: Diese Nachricht markieren
14. Style der Nachricht
15. zugewiesenes Layout
16. zugewiesene Größe
17. Nachrichten-Zeitpunkt (Zeitpunkt des Postens)
18. Das grüne Rechteck zeigt an, dass diese Nachricht in mindestens einer öffentlichen Liste publiziert wurde

#### Nachrichten im Publisher editieren (s.o. Nr 5) ####

Mit Klick auf das Stift-Icon können Sie Nachrichten im Publisher und D&D zum Editieren "öffnen". Klicken Sie auf den Haken, um Ihre Änderung zu sichern oder auf das kleine x links unten, um die Nachricht ohne Änderungen wieder zu schließen. 

![Nachricht editieren](handbuch/nachrichtEditText.png)

*Tipp: Sie können Style, Layout und Size ebenfalls verändern. "Öffnen" Sie die Nachricht mit Klick auf das Stift-Icon und klicken Sie beispielsweise auf die Style-Angabe `plain`. Es öffnet sich eine Liste der vorhandenen Styles. Wählen sie einen anderen Style aus. [Styles und Templates](Styles-und-Templates) sind im entsprechenden Abschnitt erläutert. Die Size-Angabe (z.B. `base`) sollten Sie nicht ändern (wird im D&D automatisch geändert).*

***Wichtig: Eine Nachricht gibt es in FlypSite normalerweise genau einmal - im ganzen Event. Selbst wenn die Nachricht in mehreren Listen existiert, ist es immer dieselbe Nachricht und eine Änderung wirkt sich in allen diesen Instanzen der Nachricht gleichermaßen aus. Editieren Sie also eine Nachricht im Eingang, die bereits veröffentlicht ist, so wird auch die veröffentlichte Nachricht geändert!*** Benötigen Sie eine Kopie der Nachricht (einen "Clone"), so haben Sie im [Plumber](Plumber) die Möglichkeit, diese herzustellen; die Funktion ist im Filter-Dialog angesiedelt.

#### Die "Medienklammer" (s.o. Nr 11)  ####

Das kleine Büroklammer-Icon an jeder Nachricht öffnet einen Dialog mit einem Eingabefeld. Fügen Sie hier

* eine Bild-URL
* eine Video-URL (YouTube-Seite, direkte URL auf eine MP4-Datei, ...)
* eine URL einer Webseite, die ein Bild/Video enthält

ein, um der Nachricht das Medium zuzuweisen. Nicht in jedem Fall wird FlypSite ein Medium finden; dann ändert sich die Nachricht nicht. Im Normalfall sollte das gewünschte Medium importiert werden, und die Nachricht sich automatisch aktualisieren.

*Tipp: Hinter der Medienklammer verstecken sich noch einige Spezialfunktionen. Geben Sie im Dialog `#slideshow Ein Name` ein, um eine benannte, leere Slideshow zu erzeugen. Es erscheint eine Anzeige `Dieser Container enthält 0 Nachrichten (xxxxx)  show >`. Klicken Sie auf `show`, um die Inhaltsliste für die Slideshow (die noch leer ist) im rechten Publisher-Bereich zu öffnen. Hierher können Sie nun gesammelte/eigene Nachrichten (Texte und Bilder) in die Slideshow verschieben. 

#### Der Bildausschnitt-Editor (s.o. Nr 14)  ####

Öffnen Sie den Bildausschnitt-Editor im Publisher/D&D mit einem Klick auf das Bild.

![Bildausschnitt-Editor](handbuch/Bildeditor.png)

1. Legen Sie anhand der gelb-gestrichelten Linie den Bildausschnitt fest.
2. Mit einem Klick ins Bild können Sie zudem die Bildmitte festlegen.
3. Aktivieren Sie "Zoom", um den Bildausschnitt zu erzwingen.
4. In der Preview sehen Sie die getätigten Veränderung des Bildausschnitts in verschiedenen Seitenverhältnissen.
5. Verlassen Sie den Bildausschnitt-Editor mit einem Klick auf den Haken.

Im Classic-Client, im FlypSite Teaser und in anderen Verwendungen (Sendegrafik) werden Sie u.U. nicht genau den festgelegten Bildausschnitt sehen. Diese Clients nutzen die Informationen, um den optimalen Bildausschnitt zu ermitteln, *der dann im vom Client festgelegten Seitenverhältnis dargestellt wird.* Der festgelegte Bildmittelpunkt wird dabei immer sichtbar sein.

#### User blockieren ####

![User editieren](handbuch/useredit.jpg)

User, deren Nachrichten Sie für Ihre redaktionelle Berichterstattung nicht benötigen, können Sie mit zwei Klicks blockieren: Klicken Sie auf das User-Icon (s.o. Nr 1) im Publisher oder auf Edit neben dem User-Namen (s.o. Nr 4), um auf die User-editieren-Seite zu kommen. Dort klicken Sie auf `User blockieren`.

Insbesondere bei automatisch veröffentlichten Streams ist diese Funktion nützlich. Blockieren Sie User, die nichts zu Thema beitragen (z.B. auch "Trending"-Autotweets). Bereits veröffentlichte Nachrichten müssen Sie leider manuell im Publisher löschen.