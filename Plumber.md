## Filter und Weiterleitungen im "Plumber" ##

Im "Plumber" genannten Tool (erreichbar im Hauptmenü für alle "Experten", für normale Autoren nicht sichtbar) können Sie selbst Klempner spielen: Verbinden Sie Quellen und Listen und routen Sie so automatisch die Nachrichten; filtern Sie nach verschiedenen Kriterien; oder legen Sie eine eigene `Engine` an, in der Sie FlypSite-Nachrichten auf mehrere Ausgänge routen können.

### Pfeile ziehen, Pfeile löschen ###

Wenn Sie den Plumber öffnen, Sehen Sie, dass bereits einige Standard-Weiterleitungen verlegt sind: Beispielsweise weisen die Quellen (`SOURCE`) `mail`, `import` und `poll` auf die Liste (`STREAM`) `Importe, Polls und Mails`, die Sie auch im Publisher sehen. Die Quelle `incoming` zeigt auf die Liste `Eingang`.

Diese Verbindungen sind im Plumber editierbar, und sie können selbst weitere anlegen, auch auf Listen, die Sie unter dem Menüpunkt `Streams` selbst anlegen können.

Sie können die meisten Pfeile im Plumber löschen, in dem Sie auf den Pfeil klicken und den Löschen-Dialog bestätigen. Weiterleitungen, die auf der Collectors- oder Streams-Seite angelegt wurden, müssen auch dort entfernt werden.

### Filter, Modifier, Clone Message ###

An allen Aus- und Eingängen können im Plumber Filter und Modifier konfiguriert werden. Das folgende Beispiel filtert am Ausgang einer Instagram-Quelle mit Hashtag #hamburg so, dass nur Nachrichten durchgelassen werden, die nicht einen oder mehrere der Hashtags #berlin, #frankfurt, #followback und #tagsforlikes enthalten.

![Filter-Konfiguration](handbuch/filter1.jpg)

Ist kein Filter konfiguriert oder der Filter deaktiviert, so werden alle Nachrichten durchgeleitet. 

Um einen Ausgang (einer Quelle, Liste, Engine) temporär auszuschalten, klicken Sie auf das Verbindungselement an `OUT`, für einen Eingang entsprechend an `IN`.

Modifier wirken sich auf alle Instanzen einer Nachricht (in Eingang, in der Instagram-Quelle, ...) aus. Wollen Sie auf einer unabhängigen Kopie Modifikationen vornehmen und diese Kopie weiterleiten, so aktivieren Sie das Häkchen bei `Clone Message`.

Ein Filter kann auch per Skript konfiguriert werden: Liefert das JavaScript bei Evaluierung den Returnwert `true`, so wird die Nachricht an OUT weitergeleitet, bei `false` nicht.

Dem oben abgebildeten Filter entspricht das folgende Skript:

	( message.text.match(/#berlin|#frankfurt|#followback|#tagsforlikes/gi) == null );

### Engines ###

Routing auf bis zu neun Ausgänge und Modifikationen in Abhängigkeit von eigener JavaScript-Logik lassen sich in einer "Nashorn"-Engine realisieren. Vergleichen Sie dazu das untenstehende Beispiel. Auch bei einer Engine können Sie temporär Ausgänge ausschalten wie oben beschrieben.

Um Nachrichten automatisiert auf mehrere Ziele zu verteilen, nutzen Sie eine "Round Robin"-Engine. Sie sorgt ohne weitere Konfiguration dafür, dass die eingehenden Nachrichten der Reihe nach auf die aktiven Ausgänge verteilt werden. Abgeschaltete Ausgänge werden nicht berücksichtigt.

Die InOut-Engine bietet nur je einen Ein- und Ausgang. Sie kann als Routing-Ziel genutzt werden, wenn Sie nicht zusätzliche Listen anlegen wollen. Filtern und Modifizieren können Sie wie bei Listen auch. 

### Objekte und Funktionen im JavaScript-Kontext von Filtern und Engines ###

* `message` Globales Objekt für die aktuelle Nachricht (Filter und Engine)
* `message.clone()` liefert eine Kopie der Nachricht zurück (nur Engine)
* `engine` Globales Objekt für die aktuelle Engine (nur Engine)
* `engine.flushMessage(message, ausgang)` Nachricht weiterleiten an den Ausgang `ausgang` (`'OUT1'`, `'OUT2'`, ...)

Eigenschaften von `message` (r: read, w: write):
- `headline` (r/w) - Überschrift der Nachricht
- `text` (r/w)     - Text der Nachricht
- `info` (r/w)     - Infofeld der Nachricht
- `layout` (r/w)   - der Nachricht zugewiesenes Layout (CSS-Klasse, z.B. postcard_text)
- `style` (r/w)    - der Nachricht zugewiesener Stil (CSS-Klasse, z.B. s1-s8, e1-e4)
- `size` (r/w)     - der Nachricht zugewiesene Basisgröße (CSS-Klasse, z.B. base, double im Classic-Client)
- `user` (r)       - der User der Nachricht mit den Properties `autopublish`, `handle`, `icon`, `key`, `link`, `name`, `service`, `style`, `uuid` und der Funktion `isNull()`.

### Praktische Anwendung: #hamburg ###

Wir nehmen an, dass wir aus Instagram und Twitter Bilder sammeln wollen, die den Hashtag #hamburg tragen. Entsprechende Sammler für #hamburg haben wir für beide Services angelegt.

Ziel ist es, Bilder in einem Zwei-Listen-Client zu veröffentlichen: Touristische Hamburg-Bilder in Soziale Ausgangsliste (out2), alles was mit Essen zu tun hat in Redaktionelle Ausgangsliste (out1).

Bilder, die mit der Alster zu tun haben, möchten wir zusätzlich in einer Liste alster sammeln, solche, die mit Arbeit zu tun haben, in einer Liste work. Auch die Essensbilder sollen nicht nur in out1, sondern in eine eigene Liste food einlaufen.

Ein einfache Filter wie oben soll ebenfalls zentral wirksam sein (kein #berlin, #frankfurt, #followback und #tagsforlikes).

* Benötigte Sammler: Twitter Hashtag #hamburg, Instagram Hashtag #hamburg
* Listen anlegen: Unter dem Menüpunkt Streams legen wir die benötigten Listen alster, work und food an.

![Streams](handbuch/pl_hamburg1.jpg)

* Listen im Plumber anordnen
* Eine nashorn-Engine auf die Spielfläche im Plumber ziehen und benennen (z.B. mit "Verteiler"). Wenn Sie nicht 4, sondern beispielsweise 7 Ausgänge benötigen, benennen Sie die Engine im Dialog mit "Verteiler /7". Maximalzahl der Ausgänge ist 9.
* Pfeile ziehen: Von twitter #hamburg `OUT`zum `IN` der Engine. Von instagram #hamburg `OUT` ebenfalls zum `IN` der Engine. Von Engine `OUT1` zu Soz. Ausgangsliste, von `OUT2` zu Soz. Ausgangsliste und alster, von `OUT3` zu Red. Ausgangsliste und food, von `OUT4` zu work.

![Pfeile ziehen](handbuch/pl_hamburg6.jpg)

* Ausgangsfilter auf der Twitter-Quelle: `Media ist Image`

![Filter](handbuch/pl_hamburg3.jpg)

* Sämtliche weitere Logik wird in der Engine umgesetzt. Hier ein mögliches Skript, das Sie in den Settings-Dialog der Engine eintragen.

![Skripteingabe der Engine](handbuch/pl_hamburg7.jpg)

	
	var excludes = /#berlin|#frankfurt|#followback|#tagsforlikes/gi;  // Ausschluss-RegEx
	var outputs = { 'OUT2': /alster/gi, 'OUT3': /food/gi, 'OUT4': /work/gi };  // Routing-RegExes für die einzelnen Ausgänge
	var defaultoutput = 'OUT1';

	var routed = false;
	if (message.text.match(excludes) == null) {
	  for (var o in outputs) {
		if (message.text.match(outputs[o]) != null) {
		  routed = true;
		  engine.flush(message, o);
		}
	  }
	  if (!routed) engine.flush(message, defaultoutput);
	}

# Beispiel: Email-Filter #

Das folgende Skript für die Nashorn-Engine leitet Emails mit einer Absender-Mailadresse von der Domain viergleicheins.de an den Ausgang OUT1 weiter, alle anderen an den Ausgang OUT2:

	var m = message.user.handle;
	if (m.match(/\@viergleicheins\.de/gi) == null) {
	  engine.flush(message, 'OUT2');
	} else {
	  engine.flush(message, 'OUT1');
	}