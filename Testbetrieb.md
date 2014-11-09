# Setup

Bei Fragen und Problemen einfach via [IRC](irc://space.blafasel.de/#freifunk) oder Mailing-Liste!

## Erstinstallation
- Image von http://37.120.168.150/firmware/stable/ herunterladen. Bei neuem Router mit Original-FW "factory"; bei Routern mit schon laufender OpenWRT-Version "sysupgrade". **Unbedingt auf die richtige Hardware-Version achten!!!**
- Router an gelber Netzwerkbuchse mit Rechner verbinden 
- Auf das Werkseitig installierte Webinterface zugreifen. Zugangsdaten stehen in der Regel auf einem Aufkleber am Router, für den TP-Link TL-WR841 z.B. http://192.168.0.1 Nutzername admin, Passwort admin.
- Freifunk-Image über Firmware-Update Funktion einspielen 
- Rooter bootet neu und startet neu im Gluon Konfigurationsmodus
- Freifunk Konfigurationsoberfläche im Webbrowser http://192.168.1.1 öffnen.
- Zunächst im Expert-Tab ein Passwort setzen oder einen SSH Public Key eintragen 
und ggf. noch ein bisschen dort umsehen
- Auf der Startseite Name, Mailadresse, und ggf. Standort via Koordinaten eintragen
- Nach Klick auf den "Fertig" Button wird der Fastd VPN Key angezeigt. Diesen in dem [[Schlüsselformular|http://37.120.168.150/fastd-key-formular/]] eintragen (Falls das Formular nicht funktionieren sollten, bitte per Mail an Frnk@bk.ru oder mail@dreessen.de schicken). Die MAC-Adresse steht auf der Rückseite des Routers.
- Dein Hausnetz (der Internet-Uplink) muss jetzt in die blaue Buchse gesteckt werden.
- Router startet neu und is über das WLAN muenchen.freifunk.net und die gelben Buchsen nun nur noch per IPv6 erreichbar. So lange er noch keine Internetverbindung hat er z.B. die Adresse http://[fdef:ffc0:4fff::1]/ . Alternativ kann man sich aus der MAC Adresse und dem Prefix auch die Router IPv6-Adresse [[berechnen|http://ben.akrin.com/?p=1347|]]. Neben neben den eigenen IPs zeigt die Statusseite auch die die Knoten in direkter Empfangreichweite.



## Aktualisierung
siehe [Freifunk Hamburg Wiki](http://wiki.freifunk.net/Freifunk_Hamburg/Firmware#Aktualisieren)

## Übersicht aller aktiven Knoten
* als [Graph](http://37.120.168.150/ffmap-d3/graph.html) 
* als [Liste](http://37.120.168.150/ffmap-d3/list.html)