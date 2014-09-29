# Setup

Bei Fragen und Problemen einfach via [IRC](irc://space.blafasel.de/#freifunk) oder Mailing-Liste!

## Erstinstallation
- Image von http://bit.ly/1CetH3q oder [FTP](ftp://www.dreessen.de/testversion_20140729/) (Benutzer: freifunk Passwort: ffmuenchen) herunterladen. Bei neuem Router mit Original-FW "factory"; bei Routern mit schon laufender OpenWRT-Version "sysupgrade". **Unbedingt auf die richtige Hardware-Version achten!!!**
- Router an gelber Netzwerkbuchse mit Rechner verbinden und Image über Firmware-Update Funktion einspielen 
- Rooter bootet neu und startet neu im Gluon Konfigurationsmodus
- Im Webbrowser http://192.168.1.1 (bzw. 192.168.0.1 für TL-WR841) öffnen.
- Zunächst im Expert-Tab ein Passwort setzen oder einen SSH Public Key eintragen 
und ggf. noch ein bisschen dort umsehen
- Auf der Startseite Name, Mailadresse, und ggf. Standort via Koordinaten eintragen
- Nach Klick auf den "Fertig" Button wird der Fastd VPN Key angezeigt. Diesen per Mail an Frnk@bk.ru oder mail@dreessen.de schicken, oder selbst im [Git-Schlüsselserver](#Git-Schlüsselserver) eintragen.
- Router startet neu und ist nun nur noch per IPv6 unter http://[fdef:ffc0:4fff::1]/ (über das WLAN muenchen.freifunk.net) erreichbar. Neben neben den eigenen IPs zeigt diese einfache Statusseite auch die die Knoten in direkter Empfangreichweite.

## Aktualisierung
siehe [Freifunk Hamburg Wiki](http://wiki.freifunk.net/Freifunk_Hamburg/Firmware#Aktualisieren)

## Übersicht aller aktiven Knoten
* als [Graph](http://37.120.168.150/ffmap-d3/graph.html) 
* als [Liste](http://37.120.168.150/ffmap-d3/list.html)

## Git-Schlüsselserver

Wir haben mal einen Test-Schlüsselserver eingerichtet:

    Server: 46.149.18.17
    Repositorium: ~/fastd-keys.git
    User: git
    Password: xohk9ahrahkeesae4ZaeT7ingeechien 

Der öffentliche fastd Schlüssel des Test-Gateways ist:

    003699f4aa4de1f935b69e91901eb0164d7455b6d86f33d04af6329b00eeae7c 

dieser muss zwingend in der eigenen site.conf eingetragen werden, da sonst die Verbindung nicht funktioniert 


Bevor man eincheckt sollte man erstmal auschecken: 

    git clone git@46.149.18.17:~/fastd-keys.git

Bei der resultierenden Passwortabfrage ist o.g. Passwort anzugeben. Man findet dann das Verzeichnis fastd-keys vor, in das man sodann wechselt. Dort ist für jeden öffentlichen Schlüssel eine Datei vorhanden. Man kann für den eigenen Schlüssel eine solche Datei anlegen. Wie es die Lübecker Freifunker empfehlen, sollte das Dateiformat folgendermaßen aussehen:

    $name <$email>
    key "$key";

Das soll helfen, den "Verantwortlichen" für den jeweiligen commit/key zu kontaktieren. Strickpunkt und Anführungszeichen nicht vergessen! Der Name der Datei $filename ist beliebig, man sollte sie vielleicht genau so nennen, wie den Router der damit verbunden werden soll. Hat man diese Datei angelegt, kann man sie committen und pushen:

    git add $filename
    git commit 
    git push

(Für diese Befehle sollte man sich im Verzeichnis fastd-keys befinden.) Jetzt keine Hektik, der Gateway hat (zumindest dieser Test-Gateway) einen auf 5 Minuten getakteten Cronjob für das Update der Keys. 