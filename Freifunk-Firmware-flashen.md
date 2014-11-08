Man kann sich aus dem gluon/images/factory-Verzeichnis das frisch kompilierte Image für seinen Router holen und per Webgui installieren. Wer sich nicht selbst an das Bauen der Firmware wagen will, der kann original Münchener Freifunk-Firmware nutzen und abholen: [Firmware](http://37.120.168.150/firmware/). Wichtig ist dabei auf das Modell + die Revisionsnummer zu achten. z.B. in meinem Fall ein:

TP-Link TL-WRT841ND v9.0

Der Router rebootet und unter http://192.168.1.1 ist das Webinterface verfügbar. Die Konfig ist selbsterklärend u. geht mit dem Wizard schnell von der Hand. Man sollte darauf achten, dass unter dem Tap "Expert" als erstes ein root-Passwort gesetzt wird, da zu einem späteren Zeitpunkt sonst nicht auf den Router zugegriffen werden kann.
Um den Freifunk-Knoten nicht nur über WLAN mit anderen Freifunk-Knoten zu verbinden, sondern das Freifunk-Netz über VPN zu erweitern (kein anderer Freifunk-Hotspot in der Nähe) muss noch der Fastd-Key im Münchner VPN-Server-Repo eingetragen werden.
Der Key wird am Ende der Einrichtung angezeigt.

## Eintrag der Keys auf den Schlüsselservern

### Eintrag über das Key-Formular

Der einfachste Weg ist der Eintrag über das Key-Formular. Dieses ist allerdings noch im Alpha-Stadium. Falls es Probleme gibt empfielt sich der manuelle Weg. 

http://37.120.168.150/fastd-key-formular/index.php (wird in Kürze umgezogen!)

### Manueller Weg + Details zu den Schlüsselservern
[[Schlüsselmanagement]]