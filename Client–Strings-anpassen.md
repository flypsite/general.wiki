In den FlypSite-Standard-Clients gibt es eine Reihe von Strings, die sprachspezifisch sind. Wenn Sie also eine englischsprachige FlypSite machen wollen, oder auch nur von der Standard-"Sie"-Ansprache auf "Du" umschalten wollen, können Sie den Client umkonfigurieren.

Öffnen Sie auf der Clients-Seite die HTML-Injection für den gewünschten Client und fügen Sie einen Script-Tag ein:
    &lt;script>
      // hierher das Script
    &lt;/script>

### Englisch ###

Folgende Zeilen einfügen:

	ThirdScreenConfig.DEFAULT_CHAT_TEXT        = "Your Comment";
	ThirdScreenConfig.CHAT_USERNAME_TEXT       = "Your name:";
	ThirdScreenConfig.MESSAGE_SENT_COMPLETE    = "Thank you";
	ThirdScreenConfig.DEFAULT_CHAT_HEADLINE    = "Join the discussion";
	ThirdScreenConfig.DEFAULT_CHAT_SUBMIT_TEXT = "send";
	ThirdScreenConfig.NO_COMMENTS_MESSAGE      = "<div><p>No comments yet.<br />Be the first to comment this message.</p></div>";

### Deutsch, Du ###

Folgende Zeilen einfügen:

	ThirdScreenConfig.DEFAULT_CHAT_TEXT        = "Dein Kommentar";
	ThirdScreenConfig.CHAT_USERNAME_TEXT       = "Bitte gib Deinen Chatnamen an:";
	ThirdScreenConfig.MESSAGE_SENT_COMPLETE    = "Danke, Dein Beitrag wird gleich freigeschaltet";
	ThirdScreenConfig.DEFAULT_CHAT_HEADLINE    = "Diskutiere mit";
	ThirdScreenConfig.DEFAULT_CHAT_SUBMIT_TEXT = "senden";
	ThirdScreenConfig.NO_COMMENTS_MESSAGE      = "<div><p>Es liegen noch keine Kommentare vor.<br />Sei der Erste, der diese Nachricht kommentiert...</p></div>";

### Defaults ###

	ThirdScreenConfig.DEFAULT_CHAT_TEXT        = "Ihr Kommentar";
	ThirdScreenConfig.CHAT_USERNAME_TEXT       = "Bitte geben Sie Ihren Chatnamen an:";
	ThirdScreenConfig.MESSAGE_SENT_COMPLETE    = "Danke, Ihr Beitrag wird gleich freigeschaltet";
	ThirdScreenConfig.DEFAULT_CHAT_HEADLINE    = "Diskutieren Sie mit";
	ThirdScreenConfig.DEFAULT_CHAT_SUBMIT_TEXT = "senden";
	ThirdScreenConfig.NO_COMMENTS_MESSAGE      = "<div><p>Es liegen noch keine Kommentare vor.<br />Seien Sie der Erste, der diese Nachricht kommentiert...</p></div>";

### Servicenamen ###

Servicenamen werden in FlypSite gemeinhin klein geschrieben (twitter, facebook, etc.). Wenn Sie das ändern wollen, können Sie die Einträge in der Service-map überschreiben:

	SVCMAP = {
		twitter:   "Twitter",
		facebook:  "Facebook",
		chat:      "Kommentar",
		comment:   "Kommentar",
		google:    "Google",
		instagram: "Instagram"
	};