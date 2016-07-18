### URLs im Media-Objekt ###

* `media.av.url` : enthält das direkt im `<video>`/`<audio>`-Tag oder im Nicht-Web-Kontext abspielbare Medium (z.B. eine mp4-URL)
* `media.av.playerurl` : enthält den vom Service bereitgestellten embeddable Player
* media.image.url: enthält das direkt im `<img>`-Tag oder im Nicht-Web-Kontext anzeigbare Bild (z.B. eine JPEG-URL)
* `media.source` : URL zur Quelle des Media-Objekts (z.B. youtube-Seite)
* `media.key` : servicespezifischer Key des Mediums (z.B. youtube-Key), kann z.B. clientseitig als Fallback für die Generierung von Abspiel-URLs genutzt werden
* `media.url`, `media.poster`: ***obsolete***

### Als nicht definiert gelten: ###

Die FlypSite-API und -JSON-Auslieferung SOLLEN für alle folgenden Felder nutzbare Werte ausliefern. Clients SOLLEN aber dennoch folgende Werte als "nicht definiert" interpretieren, falls sie in der Auslieferung vorkommen:

* media.av.width: 0
* media.av.height: 0
* media.image.width: 0
* media.image.height: 0
* media.image.center: {x:0, y:0}
* media.image.detail: {x:0, y:0, width:0, height:0}

### Über API V2 sind abrufbar: ###
https://flyphq.com/v2 – genutzt vom FlypCaster. Zukünftige Kundenanbindungen.

	message.media
		id
		type
		service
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
			player (playerurl im Java-Objekt)
			width
			height
			duration

### Über API V1 sind abrufbar: ###
https://flyphq.com/v2 – Kundenanbindungen 2015ff.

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

### nötige Datenbank-Änderungen ###

Entfernen: 

* media.ext
* media.poster
* media.url
* media.data

Datentypen:

* av_duration ==> double

Bedeutung:

* av_duration (in Sekunden)
* av_in (in Sekunden)
* av_out (in Sekunden)
* av_volume (0-100)