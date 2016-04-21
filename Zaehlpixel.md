## Zählpixel ##
Über die HTML-Injection auf der Seite [Clients](FlypSite-Clients) kann eine auf Clientbasis definierte Funktion genutzt werden, die bei verschiedene User-Interaktionen vom System automatisch aufgerufen wird. Hiermit können z.B. Zählpixel abgerufen werden. Im Übergabeparameter 'id' können folgende Werte (String) vorkommen:
* 'more-messages', getriggert beim automatischen Nachladen der Seite durch Scrollen
* 'video', getriggert beim Auf- / Zuklappen des Videobereiches
* 'slideshow', getriggert beim Klick auf einen Slideshow-Button


**Beispiel-Code**

	<script>
	function getPixel(id, param) {
	  switch(id) {
		case 'more-messages':
			// do something
			break;
		case 'video':
			// do something
			break;
		case 'slideshow':
			// do something
			break;
		default:
			// do something
	  }
	}
	</script>