## Styles und Templates anwenden ##

Beim Editieren von Nachrichten im Publisher sowie bei automatischen Weiterleitungen können Sie Styles und Templates der Nachrichten festlegen.

### Publisher ###

* Klicken Sie auf das Stift-Icon an einer Nachricht.
* Doppelklicken Sie in der Zeile unten auf den Style-Namen oder den Layout-Namen, um ihn vollständig auszuwählen: 
* ![Set Styles](handbuch/setstyles.jpg)
* Tragen Sie das neue Layout ein.
* Speichern Sie mit erneutem Klick auf das Stift-Icon.

#### Styles und Templates für User, bei Auto-Forward und im Plumber setzen ####

* Setzen Sie einen userspezifischen Style, in dem Sie im Publisher auf das Usericon klicken und auf der User-editieren-Seite einen Style zuweisen. Wenn auch Nachrichten, die bereits ausgespielt wurden, geändert werden sollen, klicken Sie auf `Update messages`.
* Setzen Sie für eine Quelle (Collectors-Seite) oder Liste (Streams-Seite) einen Style und ein Template, indem Sie eine Weiterleitung zuweisen und dann auf `Filter zuweisen` klicken. Im sich öffnenden Dialog können Sie "Modifier" aktivieren und dann Style-, Template- und Size-Einstellungen vornehmen.
* Nutzen Sie den [Plumber](Plumber), um für Quellen und Listen Style- und Template-Zuweisungen vorzunehmen (Klick auf den "IN"- oder "OUT"-Knopf, im sich öffnenden Dialog können Sie "Modifier" aktivieren und dann Style-, Template- und Size-Einstellungen vornehmen.)

### Welche Werte stehen zur Verfügung? ###

Folgende **Styles** stehen zur Verfügung:

* `s1` bis `s8`
* `e1` bis `e4`

Die `s`-Styles sind vordefinierte CSS-Klassen im Standard-Umfang von FlypSite. U.U. sind zusätzlich die eventspezifischen Styles `e1` bis `e4` definiert.

![Standard-Styles](handbuch/styles.jpg)

Folgende Nachrichten-**Templates** stehen zur Verfügung (2. Spalte):

![Layouts](handbuch/layouts.jpg)

Die verfügbaren Features für die einzelnen Layouts sehen Sie in den Spalten 3-8, und hier noch einmal aufgeschlüsselt:

* `message`: Headline, Text und User-Info, kein Bild
* `message_big`: Headline, Text (große Schrift), User-Info, kein Bild
* `postcard`: Bild und User-Info, kein Nachrichtentext
* `postcard_text`: Bild, Headline, Text und User-Info
* `text`: Headline, Text, kein Bild, kein Userinfo
* `text_big`: große Headline und Text, kein Bild, kein Userinfo
* `text_small`: Headline und kleiner Text, kein Bild, kein Userinfo
* `text_link`: Headline, Text, kein Bild, kein Userinfo, mit vollflächiger Verlinkung, mit Link-Info
* `image`: Nur Bild, kein Text, keine User-Info
* `image_text`: Bild, Headline, Text, keine User-Info
* `image_link`: Nur Bild, vollflächig verlinkt, mit Link-Info
* `image_text_link`/`teaser`: Bild, Headline, Text, keine User-Info, mit vollflächiger Verlinkung, mit Link-Info
* `time`: sehr große Schrift zur Anzeige einer Uhrzeit (22:22h)
* `slideshow`: Anzeige einer Slideshow
* `iframe`: Anzeige eines iFrames (nutzt Link für die Source des iFrames)
* `video`: Anzeige eines Videos (bei vorhandenem Video-Media)

Um eine Nachricht mit angehängtem Bild ***ohne*** dieses Bild darzustellen, wählen Sie `message` oder `text`.

Um eine vollflächige Verlinkung auf einer Nachricht zu erreichen, wählen Sie `text_link`, `image_link` oder `image_text_link`. Das alte `teaser`-Layout heißt jetzt `image_text_link`.

Die `message`- und `postcard`-Layouts sind für SocialMedia-Nachrichten voreingestellt (inkl. User-Info, wie von den Services gefordert).

#### size-Einstellung ####

Momentan ist der "Responsive Tiles"-Client der einzige, bei dem Sie direkt die Größe der Tiles beeinflussen können. 

Einstellmöglichkeiten für `size`:

* `base`: normal große (quadratische) Kachel (eine Einheit)
* `double`: zwei Einheiten waagrecht
* `grande`: vier Einheiten quadratisch

Der Drag-and-Drop-Editor (DnD) setzt die `size`-Angaben für den Classic-Client automatisch. Im Listen-Client haben die `size`-Angaben keine Auswirkung.