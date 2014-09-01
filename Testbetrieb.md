# Testbetrieb des Münchener freifunk-Netzwerks1. 

Anleitung für Leute die am Testbetrieb teilnehmen wollen.

Image von ftp://www.dreessen.de/testversion_20140729/ (old: ftp://freifunk:ffmuenchen@www.dreessen.de ) herunterladen. 

login: freifunk Passwort: ffmuenchen

1. Router an gelber Netzwerkbuchse mit Rechner verbinden und Image über Firmware-Update Funktion einspielen (bei neuen Router mit Original-FW factory; bei Routern mit schon laufender OpenWRT-Version sysupgrade). 
**Unbedingt auf die richtige Hardware-Version achten!!!**
2. Rooter bootet neu und startet neu im Gluon Konfigurationsmodus
3. Im Webbrowser http://192.168.1.1 öffnen.
4. Zunächst im Expert-Tab ein Passwort setzen oder einen SSH Public Key eintragen 
und ggf. noch ein bisschen dort umsehen
5. Auf der Startseite Name, Mailadresse, und ggf. Standort via Koordinaten eintragen
6. Nach Klick auf den "Fertig" Button startet der Router neu und ist nun nur noch 
eine einfache Status-Seite per IPv6 unter http://[fdef:ffc0:4fff::1]/ erreichbar.
Neben IPs zeigt diese auch die die Knoten in direkter Empfangreichweite.

Bei Fragen und Problemen einfach via IRC oder Mailing-Liste!