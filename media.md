### Player-URLs ###

* media.av.url : enthält das direkt im `<video>`/`<audio>`-Tag oder im Nicht-Web-Kontext abspielbare Medium (z.B. eine mp4-URL)
* media.av.playerurl : enthält den vom Service bereitgestellten embeddable Player
* media.source : URL zur Quelle des Media-Objekts (z.B. youtube-Seite)
* media.key : servicespezifischer Key des Mediums (z.B. youtube-Key), kann z.B. clientseitig als Fallback für die Generierung von Abspiel-URLs genutzt werden

### Als nicht definiert gelten: ###

* media.av.width: 0
* media.av.height: 0
* media.image.width: 0
* media.image.height: 0
* media.image.center: {x:0, y:0}
* media.image.detail: {x:0, y:0, width:0, height:0}

### über API V2 sind abrufbar: ###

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

### über API V1 sind abrufbar: ###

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