# FlypSite-Teaser-Client über URL-Parameter anpassen

Öffnen Sie den FlypSite-Teaser-Client mit Klick auf den Link im Dashboard oder auf der Clients-Seite im FlypSite-Backend.
Die URL lautet:

    https://live.flyp.tv/{{IhrOwner}}/{{IhrEvent}}/teaser.html

zum Beispiel: https://live.flyp.tv/meisenbach-verlag/dasspielzeug/teaser.html

Grundlegende Einstellungen können Sie nun über das Anhängen von URL-Parametern vornehmen:

    pollinterval: Neuladen der Ausspielung alle x Millisekunden (default: 120000)
    interval:     Slide-Umschaltung alle x Millisekunden (default: 3000)
    displayitems: x Nachrichten werden dargestellt (default: 20)
    stream:       interner Name des abzurufenden öffentlichen Streams 
                  (default: out1 beim Listenclient, content beim Classicclient)

Beispiele:

* https://live.flyp.tv/meisenbach-verlag/dasspielzeug/teaser.html?interval=1000&displayitems=10
* https://live.flyp.tv/meisenbach-verlag/dasspielzeug/teaser.html?interval=5000&stream=out2

# FlypSite-Teaser-Client über HTML-Injection anpassen

to be done...
