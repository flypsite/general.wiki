## Die Collectors-Seite ##

Die Collectors-Seite ist der Maschinenraum von FlypSite. Hier stellen wir Ihnen alle Mittel bereit, um aus den sozialen Medien (und einigen mehr...) die Inhalte zu sammeln, die Sie für Ihre Berichterstattung brauchen.

***Gibt es noch andere Wege, Inhalte in FlypSite zu bringen?*** *Ja, Sie können auch beim Browsen von Webseiten Inhalte mit dem [Browser-Plugin](Browser-Plugin) einsammeln. Oder Sie können Nachrichten direkt im [Publisher](Publisher) verfassen. Oder sie per [Mail](Kollektoren#mail-als-anlieferungsweg) an FlypSite senden.*

#### Unterstützte Services ####
Für Ihre Berichterstattung stehen Twitter, Facebook, Instagram, Google+, RSS, Mail sowie FlypSites eigene Chat- und Kommentarfunktionen bereit, inklusive der Medien aus allen wichtigen Bild- und Video-Diensten. Die Services und ihre Einstellmöglichkeiten sind auf der Collectors-Seite im FlypSite-Backend ausführlich dokumentiert.

#### Funktionsweise der Kollektoren ####

Wichtig ist eine **Grundregel**: FlypSite-Kollektoren sind keine Suchen, die zurückliegende Ergebnisse liefern; vielmehr sammeln Sie neu einlaufende Nachrichten, sobald sie einen Kollektor einschalten. Diese Nachrichten stehen dann im Publisher dauerhaft zur Verfügung (es sei denn, sie werden im jeweiligen Service gelöscht).

Der Sprachfilter (Spalte `lang` in der Liste der Quellen) steht für alle Kollektoren unabhängig von den Services zur Verfügung. Er erwartet einen einzelnen Wert, z.B. `de` für Deutsch, `en` für Englisch, um nur Nachrichten dieser Sprache einzusammeln.

Einen Funktionstest können Sie für die einzelnen Services so machen:

* Twitter: Twittern Sie mit einem der konfigurierten Hashtags, oder als einer der User, die Sie als Quelle eingetragen haben.
* Instagram: vgl. Twitter.
* Facebook/Google+: Es werden die letzten 12 Posts eingesammelt. Kommentare werden nicht rückwirkend eingesammelt, zum Test also einen aktuellen Post in Facebook kommentieren.
* RSS: Es wird der aktuelle Bestand des eingetragenen RSS-Feeds initial eingesammelt.
* Mail: senden Sie eine Mail an die im Dashboard angezeigte Mailadresse (oder eine der zusätzlich konfigurierten)

#### Autorisierung ####

Twitter-, Facebook- und Instagram-Kollektoren müssen autorisiert sein (eine User-Anmeldung muss erfolgen). Bei Twitter wird dies von FlypSite automatisch gemacht; wollen Sie allerdings einen Account-Stream (die Timeline eines bestimmten Users) einsammeln, so müssen Sie auch als dieser User angemeldet sein. Bei Facebook und Instagram melden Sie sich mit Ihrem Account an.

*Tipp:* Falls die Anmeldung in Google Chrome fehlschlägt, versuchen Sie es in einem Inkognito-Fenster!

#### Arbeiten mit Kollektoren und Listen ####

Alle eigehenden Nachrichten landen zunächst in der Liste "Eingang". Darüber hinaus sind bereits folgende Auto-Weiterleitungen eingerichtet: Importe (via Browserextension), Polls und Mails landen in der Liste "Importe, Polls und Mails", Kommentare und Chat (beides direkt im FlypSite-Client eingegeben) in der entsprechenden Liste "Kommentare und Chat".

Benötigen Sie weitere Listen zur Strukturierung Ihrer Arbeit (z.B. eine Twitter-Liste), so können Sie als "Experte" (Userrecht) diese unter "Streams" anlegen. Diese Listen sollten im Normalfall "private" sein.

In den Kollektoren können Sie dann - um im Beispiel Twitter zu bleiben - einige oder alle Twitter-Quellen in die angelegte Twitter-Liste weiterleiten. Bei jeder Source gibt es ein kleines Aufklappmenü; wählen Sie dort `show options`; im Auto-Forward-Menü können Sie auf private oder öffentliche Listen weiterleiten. 

#### Weiterleitung (Autoforward) ####


## Mail als Anlieferungsweg ##