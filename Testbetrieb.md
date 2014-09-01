# Testbetrieb des Münchener freifunk-Netzwerks 

Anleitung für Leute die am Testbetrieb teilnehmen wollen.

- Image von http://bit.ly/1CetH3q (oder mit login-daten unten: ftp://www.dreessen.de/testversion_20140729/  ) herunterladen. 
   - login: freifunk Passwort: ffmuenchen
- Router an gelber Netzwerkbuchse mit Rechner verbinden und Image über Firmware-Update Funktion einspielen (bei neuen Router mit Original-FW factory; bei Routern mit schon laufender OpenWRT-Version sysupgrade). 
**Unbedingt auf die richtige Hardware-Version achten!!!**
- Rooter bootet neu und startet neu im Gluon Konfigurationsmodus
- Im Webbrowser http://192.168.1.1 öffnen.
- Zunächst im Expert-Tab ein Passwort setzen oder einen SSH Public Key eintragen 
und ggf. noch ein bisschen dort umsehen
- Auf der Startseite Name, Mailadresse, und ggf. Standort via Koordinaten eintragen
- Nach Klick auf den "Fertig" Button wird der Fastd VPN Key angezeigt. Diesen per Mail Frnk@bk.ru oder mail@dreessen.de per Mail schicken, oder selbst im Git-Schlüsselserver eintragen.
- Router startet neu und ist nun nur noch per IPv6 unter http://[fdef:ffc0:4fff::1]/ erreichbar. Neben neben den eigenen IPs zeigt diese einfache Statusseite auch die die Knoten in direkter Empfangreichweite.

Bei Fragen und Problemen einfach via [IRC](irc://space.blafasel.de/#freifunk) oder Mailing-Liste!