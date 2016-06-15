## Streams (Listen) verwalten ##

Die Streams-Seite ist nur für "Expert"-Benutzer sichtbar.

In FlypSite werden alle Nachrichten in Streams verwaltet. Es gibt private (= nur im redaktionellen Backend sichtbare), und öffentliche (= für die Webclients ausgespielte) Streams.

![Streams](handbuch/streams.png)

1. Es gibt Nachrichten, die automatisch eigene Streams erzeugen, weil mehrere Bilder enthalten sind z.B. Twitter. Diese automatisch generierten Streams zeigen wir standardmäßig nicht an. Mit diesem Knopf können Sie alle Streams einblenden. 
2. Legen sie einen neuen privaten oder öffentlichen Stream an. 
3. Mit `Show` legen Sie fest, ob ein Stream im Aufklapper des Publishers oder des D&D angezeigt wird. 
4. Der `Title` wird im Aufklapper angezeigt, zum Sortieren benutzt und kann hier verändert werden. 
5. Der `Name` eines Streams wird einmal beim Anlegen generiert und kann nicht verändert werden.
6. Der `Type` eines Streams bezeichnet die Art: `private` und `subscription` sind nur im FlypSite-Backend sichtbar, `public`, `frame`, `substream` und `comment` sind öffentliche Streams. 
7. Das Feld `Size` zeigt die Anzahl der enthaltenen Messages an. 
8. Mit dem Aufklapper `Autoforward` können Sie eine automatische Weiterleitung von einer Liste in die andere anlegen. 
9. Ebenso können Sie auch `Filter` dazuschalten. Die hier angelegten Weiterleitungen finden Sie dann auch im Plumber wieder. 
10. Bei einem Klick auf `leeren` entfernen Sie alle im Stream enthaltenen Nachrichten. 

***Tipp:*** *Wenn Sie eine Liste auf der Streams-Seite leeren, weiß die Ausspielung für die Web-Clients davon noch nichts. Erst wenn Sie im Publisher eine Nachricht in den geleerten Stream publizieren, wird auch die Ausspielung aktualisisert.* 

