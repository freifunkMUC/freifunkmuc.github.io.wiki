# Testbetrieb des Münchener freifunk-Netzwerks 

## Anleitung für Leute die am Testbetrieb teilnehmen wollen

- Image von http://bit.ly/1CetH3q (oder mit login-daten unten: ftp://www.dreessen.de/testversion_20140729/  ) herunterladen. 
   - login: freifunk Passwort: ffmuenchen
- Router an gelber Netzwerkbuchse mit Rechner verbinden und Image über Firmware-Update Funktion einspielen (bei neuen Router mit Original-FW factory; bei Routern mit schon laufender OpenWRT-Version sysupgrade). 
**Unbedingt auf die richtige Hardware-Version achten!!!**
- Rooter bootet neu und startet neu im Gluon Konfigurationsmodus
- Im Webbrowser http://192.168.1.1 (bzw. 192.168.0.1 für TL-WR841) öffnen.
- Zunächst im Expert-Tab ein Passwort setzen oder einen SSH Public Key eintragen 
und ggf. noch ein bisschen dort umsehen
- Auf der Startseite Name, Mailadresse, und ggf. Standort via Koordinaten eintragen
- Nach Klick auf den "Fertig" Button wird der Fastd VPN Key angezeigt. Diesen per Mail an Frnk@bk.ru oder mail@dreessen.de schicken, oder selbst im Git-Schlüsselserver eintragen.
- Router startet neu und ist nun nur noch per IPv6 unter http://[fdef:ffc0:4fff::1]/ (über das WLAN muenchen.freifunk.net) erreichbar. Neben neben den eigenen IPs zeigt diese einfache Statusseite auch die die Knoten in direkter Empfangreichweite.

Bei Fragen und Problemen einfach via [IRC](irc://space.blafasel.de/#freifunk) oder Mailing-Liste!

## Knoten die am Testbetrieb teilnehmen

| Name        | Modell           | FW Version  | Betreiber | Standort |
|:-------------|:-------------:|:-----:|:-----:|:-----:|
| freifunk-e894f6a1f4e0      | TP-WR841ND | gluon-ffm-0.4+0-exp20140729-tp-link-tl-wr841n-nd-v8.bin | chris007 | Sendling |
| midzer-test      | TP-WDR3600 | gluon-ffm-0.4+0-exp20140729-tp-link-tl-wdr3600-v1.bin | midzer | Dachau |
