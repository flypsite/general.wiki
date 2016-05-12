Eine FlypSite wächst dynamisch, ein iFrame normalerweise nicht. Die folgende Lösung erlaubt, aus der FlypSite die benötigte Größe an die aufnehmende Seite zu kommunizieren. Dank an Robert Lenz von Mandarin Medien für den Hinweis auf `postMessage`.

Das folgende Script ist in jedem Event unter der URL `https://live.flyp.tv/{owner}/{event}/growing.js` erreichbar und soll in der aufnehmenden Seite an der Stelle eingebunden werden, wo die FlypSite erscheinen soll:

	<script src="https://live.flyp.tv/{owner}/{event}/growing.js"></script>

Ersetzen Sie {owner} und {event} durch die für Sie passenden Angaben (, die auch in den Client-URLs auftauchen)!

Funktionen:
* erstellt einen eindeutig benannten iFrame und übergibt den Parameter allowmessaging, der die Resize-Funktionen im FlypSite-Client aktiviert
* erstellt einen Event-Listener, der das `postMessage` aus dem FlypSite-iframe verarbeitet
* sendet die aktuelle Scroll-Position an den FlypSite-iFrame
* sendet ein `postMessage` in den FlypSite-iFrame, um dort das Nachladen von weiteren Nachrichten anzustoßen

Der Code im Einzelnen:

	(function () {
		var scripts = document.getElementsByTagName('script');
		var current = scripts[scripts.length-1].src;
		var f_eventurl = current.match(/^(.*)growing.js/)[1];
		var client = current.match(/client=([^&]+)/);
		if (client) client = client[1] + ".html";
		else client = "index.html";
		f_eventurl = f_eventurl + client;
		var f_body     = document.body, f_html = document.documentElement, f_allowed = false;
		var f_frameid  = "flypsiteFrame" + Math.round(Math.random()*10e15);
		var f_orientat = 0;
		document.write('<iframe id="'+ f_frameid +'" class="flypsiteFrame" frameborder="0" src="'+ f_eventurl +'?'+ f_frameid +'&allowmessaging" height="800px" width="100%" scrolling="no" seamless="seamless"></iframe>');

		window.addEventListener('message', function(e) {
			var message = e.data;
			var marr = message.split(':');
			var el = document.getElementById(f_frameid);
			el.style.height = (marr[1]) + "px";
			f_allowed = true;
		});
	
		window.addEventListener("orientationchange", function() {
			// reload iframe
			var el = document.getElementById(f_frameid);
			f_orientat = (f_orientat + 1) % 2;
			el.setAttribute('src', f_eventurl +'?'+ f_frameid +'&allowmessaging&' + f_orientat);
			window.location.hash = '#top';
			window.scroll(0,0);
		}, false);
	
		window.addEventListener('scroll', function(e){
			var f_height = Math.max( f_body.scrollHeight, f_body.offsetHeight, f_html.clientHeight, f_html.scrollHeight, f_html.offsetHeight );
			document.getElementById(f_frameid).contentWindow.postMessage('frame-top:' + document.getElementById(f_frameid).getBoundingClientRect().top, '*');
			if (window.pageYOffset > f_height - window.innerHeight - 130 && f_allowed) {
				document.getElementById(f_frameid).contentWindow.postMessage('load-more', '*');
				f_allowed = false;
			}
		});
	}());

Getestet auf allen aktuellen Desktop-Browsern (OSX und Win: FF, Chrome, Safari) und MSIE ab Version 9, auf iOS 7 und 8, Android 4.3, ChromeOS.

Testseiten: http://developer.flyp.tv/if.html, http://developer.flyp.tv/iflist.html.