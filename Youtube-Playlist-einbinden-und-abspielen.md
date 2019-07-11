Nachrichten können als Youtube-Playlisten erstellt werden. Was dazu führt das Sie mehrere Youtube-Videos nacheinander automatisch abspielen lassen können.
Sie benötigen hierfür die Youtube-Playlist-ID, dafür surfen Sie auf youtube.com, starten die gewünschte Playlist und in der URL-Leiste des Browsers nach dem Parameter `&list=` finden Sie die Playlist-ID. Die Playlist-ID **muss mit PL** starten um in diesem Konzept zu funktionieren.

## Im FlypSite-Publisher haben Sie zwei verschiedene Möglichkeiten:

### 1. Eine vorhandene Youtube-Nachricht im Publisher modifizieren:

> Sie haben im Publisher eine vorhandene Youtube-Nachricht, diese Nachricht bearbeiten mit `Klick auf den Stift` und in das `Feld Info` folgende Zeile eintragen:
> `mute=1&controls=1&fs=1&autoplay=1&loop=1&list=IHRE_PLAYLIST_ID&listType=playlist&cc_load_policy=1&playsinline=1&showinfo=0`
> **IHRE_PLAYLIST_ID** mit der gewünschten Youtube-Playlist-ID ersetzen und den Bearbeitungsmodus schließen.
> Die Erklärung der weiteren Parameter finden Sie weiter unten.

### 2. Eine neue Nachricht im Publisher erstellen und per Iframe einbinden:

> Im Publisher eine neue Nachricht `New message` erstellen, mit `Klick auf Show more` erscheinen 2 weitere Felder, in das `Feld Link` folgende Zeile eintragen:
> `https://www.youtube.com/embed?mute=1&controls=1&fs=1&autoplay=1&loop=1&list=IHRE_PLAYLIST_ID&listType=playlist&cc_load_policy=1&playsinline=1&showinfo=0`
> **IHRE_PLAYLIST_ID** mit der gewünschten Youtube-Playlist-ID ersetzen, das `Layout auf iframe` setzen und die Nachricht erstellen lassen mit Klick auf den Pfeil nach unten.

## Youtube-Playlist mit Video-IDs erstellen
Eine Playlist lässt sich auch mit einzelnen Youtube-Video-IDs erstellen. Die Youtube-Nachricht im Publisher bearbeiten mit `Klick auf den Stift` und in das `Feld Info` folgende Zeile eintragen:
`mute=1&controls=1&fs=1&autoplay=1&loop=1&playlist=VIDEO_ID,VIDEO_ID&listType=playlist&cc_load_policy=1&playsinline=1&showinfo=0` Dem Parameter `playlist=` werden die Youtube-Video-IDs übergeben, einfach die IDs Komma getrennt auflisten.
Funktioniert mit Möglichkeit 1 und 2.

## Youtube-Playlist mit Suchbegriff erstellen
**Bitte beachten**\
Bei dieser Methode bekommen Sie Ergebnisse die personalisiert sind von Google. Auch die Besucher Ihrer FlypSite würden somit personalisierte Ergebnisse bekommen.

Eine Playlist lässt sich auch anhand einer Suche auf Youtube erstellen. Die Youtube-Nachricht im Publisher bearbeiten mit `Klick auf den Stift` und in das `Feld Info` folgende Zeile eintragen:
`mute=1&cc_load_policy=1&controls=1&fs=1&autoplay=1&loop=1&playsinline=1&showinfo=0&listType=search&list=SUCHE` Dem Parameter `list=` wird der Suchbegriff übergeben, bei einer Hashtag-Suche den Hashtag encodieren (%23).\
Beispiel:\
`&listType=search&list=tetris` (Playlist anhand einer Suche auf Youtube mit **tetris**)\
`&listType=search&list=%23tetris` (Playlist anhand einer Suche auf Youtube mit **#tetris**)\
Funktioniert mit Möglichkeit 1 und 2.

Weitere Informationen zur Bearbeitung einer Nachricht finden Sie hier: https://github.com/flypsite/general/wiki/Nachrichten-bearbeiten

## Youtube-Iframe-Api-Parameter:

Die komplette Auflistung finden Sie unter: https://developers.google.com/youtube/player_parameters
* `mute` Muss auf 1 gesetzt sein damit Youtube Videos automatisch wiedergeben kann ohne User-Interaktion.
* `controls` Werte: 0, 1 oder 2. Die Standardeinstellung ist 1, damit kann der User die Lautstärke selber regeln. Bei 0 wird die untere Kontrollleiste komplett ausgeblendet.
* `fs` Werte: 0 oder 1. Der Standardwert ist 1. Diese Einstellung bewirkt, dass die Schaltfläche für den Vollbildmodus angezeigt wird. Wird dieser Parameter hingegen auf 0 gesetzt, wird die Schaltfläche für den Vollbildmodus nicht angezeigt.
* `autoplay` Werte: 0 oder 1. Die Standardeinstellung ist 0. Legt fest, ob das erste Video automatisch wiedergegeben wird, nachdem der Player geladen wurde. 
* `loop` Werte: 0 oder 1. Die Standardeinstellung ist 0. Falls der Player zur Wiedergabe eines einzelnen Videos konfiguriert ist, wird dieses Video fortwährend wiederholt, wenn dieser Parameter auf 1 gesetzt wird. Falls es sich um einen Playlist-Player oder einen benutzerdefinierten Player handelt, wird die gesamte Playlist abgespielt und anschließend vollständig wiederholt.
* `list` Durch den list-Parameter wird – in Verbindung mit dem listType-Parameter – der Inhalt identifiziert, der vom Player geladen wird. Wenn der `listType`-Parameterwert auf `playlist` gesetzt wird, gibt der list-Parameterwert eine YouTube-Play-ID an.
* `listType` Durch den listType-Parameter wird – in Verbindung mit dem list-Parameter – der Inhalt identifiziert, der vom Player geladen wird. Gültige Parameterwerte sind playlist, search und user_uploads.
* `cc_load_policy` Werte: 1. Die Standardeinstellung richtet sich nach den Festlegungen des Nutzers. Wird die Einstellung 1 gewählt, werden Untertitel selbst dann standardmäßig angezeigt, wenn sie nicht vom Nutzer aktiviert wurden.
* `playsinline` Dieser Parameter legt fest, ob Videos in einem HTML5-Player auf einem iOS-Gerät inline oder im Vollbildmodus wiedergegeben werden.
* `showinfo` Werte: 0 oder 1. Der Standardwert des Parameters ist 1. Wenn du den Parameterwert auf 0 setzt, werden Informationen wie z. B. der Videotitel oder der Name des Uploaders nicht im Player angezeigt, bevor die Videowiedergabe beginnt.