Nachrichten können Sublisten enthalten; offensichtlich ist das bei Slideshows, die – beispielsweise wenn Sie automatisch per Mail erzeugt werden – einen Link auf die Subliste enthalten.

![Medienklammer-Dialog](handbuch/qa_back0.png)

Um die Subliste zu sehen, muss die Nachricht im Publisher in der linken Spalte angezeigt werden; Klick auf den Link "show >" öffnet dann die Subliste in der rechten Publisher-Spalte.

### Sublisten erzeugen ###
Sublisten können an beliebigen Nachrichten mit der Medienklammer erzeugt werden.

* Geben Sie im Medienklammer-Dialog `#slideshow Ein Name` an, um eine mit *Ein Name* benannte Slideshow zu erzeugen.
* Geben Sie im Medienklammer-Dialog `#qa` an, um eine Question-and-Answer-Subliste zu erzeugen.

![Medienklammer-Dialog](handbuch/qa_back1.png)

### Sublisten manuell befüllen ###
In beiden Fällen wird eine Subliste angelegt, die Sie mit Nachrichten befüllen können, nachdem Sie sie auf der rechten Publisher-Seite aktiviert haben.
Für Slideshows sind beliebige Nachrichten in allen zur Verfügung stehenden Layouts (ausgenommen video, iframe, slideshow) möglich. Die QA-Sublisten interpretieren die untergeordneten Nachrichten (also die Nachrichten in der Subliste) immer als Layout `message`.

### QA-Workflow ###
Angenommen, Sie wollen einlaufende Fragen direkt unterhalb der Frage beantworten.

* Im Publisher auf der linken Seite die Liste mit der eingelaufenen Frage auswählen (z.B. `Eingang`)
* Bei der betreffenden Nachricht auf die Medienklammer klicken, `#qa` eingeben
* Nach einem kleinen Moment wird in der Nachricht der Hinweis auf die Subliste ("Dieser Container enthält 0 Nachrichten") und der Link `show >` angezeigt. Es wird automatisch das Layout `text_qa` gesetzt.
* `show >` klicken, die Subliste wird im rechten Bereich des Publishers angezeigt
* Dort auf `new message` klicken und eine Antwort verfassen, die Antwort absenden.

![Medienklammer-Dialog](handbuch/qa_back2.png)

Das Ergebnis sieht dann so aus: 

![Frontend](handbuch/qa_front.png)


### Slideshow-Workflow ###
Slideshows werden automatisch aus Mails erzeugt, die mehrere Bildanhänge enthalten; auch manche Social-Media-Posts mit mehreren Bildern können als Slideshow einlaufen.

* Sie können diese automatisch erzeugten Sublisten bearbeiten, indem Sie sie mit Klick auf `show >` in die rechte Publisher-Spalte holen: Löschen Sie Nachrichten, fügen Sie welche hinzu, ändern Sie Textinhalte, etc.
* Eine leere Slideshow erzeugen Sie mit der Medienklammer (Eingabe: `#slideshow EinName`). 
   * Danach befüllen Sie die Subliste mit Nachrichten.
   * Fügen Sie ebenfalls mit der Medienklammer der ursprünglichen Nachricht noch ein Preview-Bild hinzu!
