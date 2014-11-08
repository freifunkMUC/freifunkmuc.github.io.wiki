## Selbstbau

Die Lübecker haben eine recht gute Anleitung zum bauen von Gluon im Netz die ich hier mal für die Münchner abgekürzt und leicht modifiziert habe. Es ist auf jeden Fall empfehlenswert sich auch das Original anzusehen:

Original Howto: http://luebeck.freifunk.net/wiki/gluon

Hier die offiziellen Docs der Gluon Firmware: http://gluon.readthedocs.org/en/latest/user/getting_started.html

Auf meinem Ubuntu 12.04 LTS fehlten die ncurses-dev libs. Sollte es zu Fehlern beim kompilieren kommen gibt das make-command den Hinweis mit V=s auszuführen (z.B.: make -j5 V=s ). Es werden dann "verbose" debug informationen ausgegeben und man kann das Problem eingrenzen (in meinem Fall recht offensichtlich die fehlende Lib).

    sudo apt-get install libncurses5-dev zlib1g-dev subversion

    mkdir freifunk-muenchen
    cd freifunk-muenchen
    git clone https://github.com/freifunk-gluon/gluon.git
    cd gluon

    # ganz wichtig! stable version auschecken
    git checkout v2014.3

    # Muenchner Freifunk Config
    git clone https://github.com/freifunkMUC/site-ffm.git site


Dann die Images bauen. Der erste run dauert lange, da alle Tools noch gebaut werden müssen. (ca. 1-2 Std.).
make sollte man im Multi-Threaded Modus ausführen mit -j5 oder -j6 (Quad-Core CPU). -j [JOBANZAHL] gibt die Zahl der parallel laufenden Jobs an.

    make update
    make -j5

_Jonas: Bei meinem letzten Versuch auf Fedora zu kompilieren gab es Probleme mit dem ar71xx-images. Am Ende habe ich die Fehler mit der '-i' Option von make ignoriert und die anderen images wurden korrekt gebaut._

_Frank: Bei mir auf Gentoo gings auch nur mit '-i' Option._

Dann kann man sich aus dem gluon/images/factory-Verzeichnis das frisch kompilierte Image für seinen Router holen und per Webgui installieren. Wichtig ist dabei auf das Modell + die Revisionsnummer zu achten. z.B. in meinem Fall ein:

TP-Link TL-WRT841ND v9.0

Der Router rebootet und unter http://192.168.1.1 ist das Webinterface verfügbar. Die Konfig ist selbsterklärend u. geht mit dem Wizard schnell von der Hand. Man sollte darauf achten, dass unter dem Tap "Expert" als erstes ein root-Passwort gesetzt wird, da zu einem späteren Zeitpunkt sonst nicht auf den Router zugegriffen werden kann.
Um den Freifunk-Knoten nicht nur über WLAN mit anderen Freifunk-Knoten zu verbinden, sondern das Freifunk-Netz über VPN zu erweitern (kein anderer Freifunk-Hotspot in der Nähe) muss noch der Fastd-Key im Münchner VPN-Server-Repo eingetragen werden.
Der Key wird am Ende der Einrichtung angezeigt.

## Eintrag der Keys auf den Schlüsselservern

### Eintrag über das Key-Formular

Der einfachste Weg ist der Eintrag über das Key-Formular. Dieses ist allerdings noch im Alpha-Stadium. Falls es Probleme gibt empfielt sich der manuelle Weg.

http://37.120.168.150/fastd-key-formular/index.php

### Manueller Weg + Details zu den Schlüsselservern
[[Schlüsselmanagement]]