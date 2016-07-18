# media #

Die folgenden Ausführungen legen fest, wie bestimmte Properties des Media-Objekts in FlypSite genutzt werden sollen. 

### URLs im Media-Objekt ###

* `media.av.url` : enthält das direkt im `<video>`/`<audio>`-Tag oder im Nicht-Web-Kontext abspielbare Medium (z.B. eine mp4-URL)
* `media.av.playerurl` : enthält den vom Service bereitgestellten embeddable Player
* media.image.url: enthält das direkt im `<img>`-Tag oder im Nicht-Web-Kontext anzeigbare Bild (z.B. eine JPEG-URL)
* `media.source` : URL zur Quelle des Media-Objekts (z.B. youtube-Seite)
* `media.key` : servicespezifischer Key des Mediums (z.B. youtube-Key), kann z.B. clientseitig als Fallback für die Generierung von Abspiel-URLs genutzt werden
* `media.url`, `media.poster`: ***obsolete***, aber in API V1 noch verfügbar

Clients SOLLEN einen Fallback-Mechanismus implementieren. Für einen HTML-Client könnte dies z.B. so aussehen:

    media.av.playerurl > 
        media.key, um Player-URL im Client zu generieren > 
            media.av.url für video-Tag nutzen >
                media.source für Link auf Originalseite nutzen

### Als nicht definiert gelten: ###

Die FlypSite-API und -JSON-Auslieferung SOLLEN für alle folgenden Felder nutzbare Werte ausliefern. Clients SOLLEN aber dennoch folgende Werte als "nicht definiert" interpretieren, falls sie in der Auslieferung vorkommen:

* media.av.width: 0
* media.av.height: 0
* media.av.duration : 0
* media.image.width: 0
* media.image.height: 0
* media.image.center: {x:0, y:0}
* media.image.detail: {x:0, y:0, width:0, height:0}

Sowohl `media` als auch `media.av`, `media.image` und `media.page` können undefiniert sein. Clients SOLLEN damit angemessen umgehen können.

### Über API V2 sind abrufbar: ###
https://flyphq.com/v2/ – genutzt vom FlypCaster. Zukünftige Kundenanbindungen.

	message.media
		id
		type        image, video, poll, binary
		service     download, facebook, flickr, flyp, flyphq, http, 
                            instagram, opengraph, owly, sophorandr, sophorats, 
                            tsvideo, twitpic, twitter, vimeo, vine, youtube
		key
		source
		image
			url
			width
			height
			center
				x
				y
			detail
				x
				y
				width
				height
			zoom
		page
			url
			meta
		av
			url
			playerurl
			width
			height
			duration

### Über API V1 sind abrufbar: ###
https://flyphq.com/v1/ – Kundenanbindungen 2014ff.

	message.media
	   id
	   type
	   service
	   key
	   width
	   height
	   url
	   source
	   center
	     x
	     y
	     width
	     height
	   poster

### JSON-Playout: ###
https://flypsite.appspot.com/v1/.../initial.json – Webclients

Die Ausspielung erfolgt analog zu API V2; zusätzlich enthält das JSON-Playout:

    media
        data    für Poll

### TODO: nötige Änderungen in Datenbank, Java-Objekten und JSON-Playout ###

**Entfernen (obsolete):**

* media.ext
* media.poster
* media.url
* (API V2) media.title
* (API V2) media.description

**Umbenennen:**

* (API V2) media.av.player > media.av.playerurl

**Achtung**, API V1 spielt media.poster und media.url aus. Diese Felder sind neu zu mappen:

* (API V1) media.poster : (Java) wenn media.type = video: media.image.url, sonst nicht definiert
* (API V1) media.url    : (Java) media.image.url oder media.av.url, je nach media.type

**Datentyp ändern:**

* av_duration ==> double

**JSON-Playout, Datenfelder nicht ausspielen.**

Diese Datenfelder werden noch nicht sinnvoll gefüllt. Mit diesen Änderungen entspricht das Media in der JSON-Ausspielung dann dem aktuellen Stand der API V2:

* media.av.controls
* media.av.volume
* media.av.loop
* media.av.in
* media.av.out
* media.av.autoplay
* media.image.notfound