## Styles und Templates anwenden ##

Beim Editieren von Nachrichten im Editor sowie bei automatischen Weiterleitungen können Sie Styles und Templates der Nachrichten festlegen.

Folgende Styles stehen zur Verfügung:

* `s1` bis `s8`

Vordefinierte CSS-Klassen im Standard-Umfang von FlypSite. U.U. sind zusätzlich die eventspezifischen Styles `e1` bis `e4` definiert.

![Standard-Styles](handbuch/styles.jpg)

Folgende Nachrichten-Templates stehen zur Verfügung (Nachrichtentext* steht für Headline und Text, Beispiele s.u.):

* `image_link` Nur Bild, vollflächig verlinkt
* `image` Bild und Nachrichtentext*, keine User-Info
* `message` Nachrichtentext* und User-Info, kein Bild
* `postcard_text` Bild und Nachrichtentext* und User-Info
* `postcard` Bild und User-Info, kein Nachrichtentext*
* `teaser` horizontal oder vertikal geteilte Kachel (Bild und Nachrichtentext*, kein User-Info) mit vollflächiger Verlinkung
* `text_big` großer Nachrichtentext*, kein Bild, kein Userinfo
* `text_link` Nachrichtentext*, kein Bild, kein Userinfo, mit vollflächiger Verlinkung
* `text_small` Überschrift und kleiner Text, kein Bild, kein Userinfo
* `text` Nachrichtentext*, kein Bild, kein Userinfo
* `time` sehr große Schrift zur Anzeige einer Uhrzeit (22:22h)
* `slideshow` Anzeige einer Slideshow
* `iframe` Anzeige eines iFrames (nutzt Link für die Source des iFrames)
* `video` Anzeige eines Videos (bei vorhandenem Video-Media)

#### Styles und Templates im Publisher setzen ####

Beim Editieren einer Nachricht (Stift-Icon klicken) im Publisher/DnD können Sie die Style-Angabe am Fuß der Nachricht (`**plain** | message | base`) editieren. Ebenso lässt sich dort das Template umschalten (`plain | **message** | base`).

#### Styles und Templates bei Weiterleitungen und im Plumber setzen ####

* Setzen Sie einen userspezifischen Style, in dem Sie im Publisher auf das Usericon klicken und auf der User-editieren-Seite dann eine Weiterleitung auf eine Liste sowie einen Style zuweisen.
* Setzen Sie für eine Quelle (Collectors-Seite) oder Liste (Streams-Seite) einen Style und ein Template, indem Sie eine Weiterleitung zuweisen und dann auf `Filter zuweisen` klicken. In den `Modifiers` lassen sich Style und Template einstellen.
* Nutzen Sie den [Plumber](Plumber), um für Quellen und Listen Style- und Template-Zuweisungen vorzunehmen.