## Zählpixel ##
Über die HTML-Injection (Clients) kann eine auf Clientbasis definierte Funktion genutzt werden, die bei verschiedene User-Interaktionen vom System automatisch aufgerufen wird. Hiermit können z.B. Zählpixel abgerufen werden. Im Übergabeparameter 'id' können folgende Werte (String) vorkommen:
1. 'more-messages', getriggert beim automatischen Nachladen der Seite / Scrollen
1. 'video', getriggert beim Auf- / Zuklappen den Videobereiches
1. 'slideshow', getriggert beim Klick auf einen Slideshow-Button


* Beispiel-Code

`<script>
function getPixel(id, param) {
  switch(id) {
    case 'more-messages':
        // do something
        break;
    case 'video':
        // do something
        break;
    default:
        // do something
  }
}
</script>`