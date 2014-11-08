# Firmware für den Münchener-freifunk-Router

## Status quo

Im Moment gibt es noch keine finalen fertigen Images der Münchner Freifunk-Firmware. Zum einen gibt es den bisherigen Ansatz der über ein selbst konfiguriertes Standard-OpenWRT geht, zum anderen werden zur Zeit Build-Kits getestet die angepasste OpenWRT-Images erzeugen (MeshKit, Gluon). Die Build-Kits haben den Vorteil, dass sie Firmwares erzeugen die auch von Laien einfach eingesetzt werden können und gegebenenfalls ein automatisches Update ermöglichen. Sie werden auch bereits von einigen anderen Freifunk-Communities eingesetzt. Im Folgenden konzentrieren wir uns auf die Firmware **Gluon** welche aktuell der vielversprechendste Ansatz zu sein scheint und bereits von anderen freifunk-Communities erfolgreich eingesetzt wird.

## Gluon

### Router-Versionen

Derzeit werden als freifunk-Router die folgenden Modelle unterstützt, für die wir auch Images zur Verfügung stellen:

* buffalo-wzr-hp-ag300h-sysupgrade
* buffalo-wzr-hp-g450h
* d-link-dir-825-rev-b1
* linksys-wrt160nl
* tp-link-tl-mr3020-v1
* tp-link-tl-mr3040-v1
* tp-link-tl-mr3040-v2
* tp-link-tl-mr3220-v1
* tp-link-tl-mr3420-v1
* tp-link-tl-mr3420-v2
* tp-link-tl-wa801n-nd-v2
* tp-link-tl-wa901n-nd-v2
* tp-link-tl-wdr3500-v1
* tp-link-tl-wdr3600-v1
* tp-link-tl-wdr4300-v1
* tp-link-tl-wr703n-v1
* tp-link-tl-wr710n-v1
* tp-link-tl-wr740n-nd-v1
* tp-link-tl-wr740n-nd-v3
* tp-link-tl-wr740n-nd-v4
* tp-link-tl-wr741n-nd-v1
* tp-link-tl-wr741n-nd-v2
* tp-link-tl-wr741n-nd-v4
* tp-link-tl-wr841n-nd-v3
* tp-link-tl-wr841n-nd-v5
* tp-link-tl-wr841n-nd-v7
* tp-link-tl-wr841n-nd-v8
* tp-link-tl-wr841n-nd-v9
* tp-link-tl-wr842n-nd-v1
* tp-link-tl-wr842n-nd-v2
* tp-link-tl-wr941n-nd-v2
* tp-link-tl-wr941n-nd-v3
* tp-link-tl-wr941n-nd-v4
* tp-link-tl-wr1043n-nd-v1
* tp-link-tl-wr1043n-nd-v2
* ubiquiti-bullet-m
* ubiquiti-nanostation-m
* ubiquiti-unifi
* ubiquiti-unifiap-outdoor

### Binary-Images von Ole

Ole hat auf seinem gw01 fertig kompilierte Binary-Images liegen. Für alle die mit dem aktuellen Stand rumspielen wollen, jedoch nicht selbst kompilieren wollen/können. Noch liegt allerdings keine finale Version für die weitere Verbreitung vor.

[Firmware](http://37.120.168.150/firmware/)

Die aktuellen Images um einen Kauf-Router in einen Gluon-freifunk-Router zu verwandeln findet ihr hier im **factory**-Ordner

Achtung, nicht nur die jeweilige **Modell-Nummer**, sondern auch die **Versions-Nummer** ist ausschlaggebend. Diese findet ihr meist auf der Hinterseite des Routers neben der Modellnummer.

![Versions-Nummer](https://github.com/spoonicorn/freifunkmuc.github.io/blob/wiki-images/assets/versionsnummer.jpg)

Bisherige Versionen der von Ole gebauten Images:

Datum	        | Version	       |Branch        | bebaut von	| unterschrieben von 	| autom. FW update	| Bemerkung
 ------------- | -------------------- | ------------ | ------- | ------- | -------- | -------
29.07.2014	| 0.4+0-exp20140729     | experimental  | Ole	| N/A	| nein	| Initialversion; 
07.09.2014	| 0.6~exp20140907       | experimental  | 	| N/A	| nein	| Update auf Gluon v0.6
21.09.2014	| 0.6~exp20140921       | experimental  | 	| N/A	| nein	| 
26.09.2014	| 0.6~exp20140926       | experimental  | Ole	| N/A	| nein	| gw02 hinzugefügt; Bugfixes
04.10.2014	| 0.6~exp20141004       | experimental  | Ole	| Ole	| ja	| auto-update der firmware hinzugefügt
11.10.2014	| 0.6~stable20141011    | stable  | Ole	| Ole	| ja	| gw3 hinzugefügt; Änderungen im Text; auto-update mirrors; Auto-Updater auf "stable" gesetzt
18.10.2014      | 0.6~stable20141018    | stable  | Ole	| Ole	| ja	| ipv4-Adresse von VPN-GW02 geändert

