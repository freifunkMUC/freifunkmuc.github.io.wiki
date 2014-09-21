# freifunk-Treffen vom 27.08.2014

Agenda für das freifunk-Treffen am 27. August 2014 im muCCC in München um 20 Uhr

Ort:
muCCC, Schleißheimer Straße "41", München

## Agenda
* Organisatorisches
* Situation ML/Wiki
* nächste Treffen / separate Technik-Workshops (?)
* "Marketing"-Material / Flyer, Sticker, Website & Co.
* Technik
* aktueller Stand der Technik / Erfahrungsberichte / Fortschritte
* fastd-Schlüsselserver
* router-seitig (Gluon-Images)
* Konzentrators / Gateways
* VPN-Tunnel z.B. ins Ausland
* Services: Tahoe-LAFS; netmon; 
* konkrete Projekte 
* Maßmann-Park
* erste Link-Strecken Tests
* To-Do-Liste
* ML
* Wiki
* IP Adressen
* 2. VPN Server
* debuggen / Fehlersuche
* Dokumentation
* InterCityVPN
* reale Testumgebung aufbauen (XY(?) Knoten)
* Firmware Auto-Updater



## Teilnehmer
Ole, Felix (neu), Ron, Andi, W, André
später: Julius, Lukas, Jonas, Christoph (neu)
noch später: Frnk


## Protokoll

http://pad.freifunk.net/p/muc-2014-08

### Organisatorisches
**Situation ML/Wiki**
Es gab inzwischen zahlreiche Versuche X zu kontaktieren, an der Front wird sich vermutlich nichts mehr ergeben.
Es wird eine neue Mailingliste muenchen@lists.freifunk.net angelegt (andi); eventuell auch eine zweite Technik-Liste (muenchen-dev@lists.freifunk.net) anlegen.

Weiteres Vorgehen dann mit Andi aus Weimar (Förderverein Freie Netze) absprechen.


**separate Technik-Workshops?**
wurde in Vergangenheit schon gemacht
einfach per IRC Termin ausmachen (ole) und dann auf dev-mailing-liste posten.


**"Marketing"-Material / Flyer, Sticker & Co.**
Website so schnell wie möglich; alles andere, wenn wir mit der Infrastruktur soweit fertig sind.

**sonstiges**
Details über Vortrag bzgl. dem Verteilen von Firmware-Images: Franken und Oldenburg. (Quelle vorhanden)

## Technik

**aktueller Stand der Technik / Erfahrungsberichte / Fortschritt**
3 Leute können derzeit Images mit unserer site.conf bauen. Die site.conf am git ist allerdings derzeit noch fehlerhaft (compiliert nicht!). 

Auf der  Serverseite gibt es aktuell zwei Gateways, Fastd Port ist inzwischen immer die 10000:
das von Ole (37.120.168.150 )
ist schon ziemlich vollständig, funktioniert aber noch nicht komplett (ist inzwischen am Netz im Testbetrieb)
Link local Addresse zum Pingen bei aktiver VPN Verbindung: ping6 fe80::fce1:17ff:feec:265a%mesh-vpn
das von Frnk (46.149.17.144) ist inzwischen auch schon etwas weiter, geht aber auch noch nicht 

Auf einer weiteren VM von Frnk (46.149.18.17) ist ein git server eingerichtet, der momentan Schlüsselserver für Fastd spielt.
Leute die nicht mit Git umgehen können an Frnk@bk.ru oder mail@dreessen.de eine Mail schreiben (Inhalt: Name, Mailadresse und Key).


Anleitung für Leute die am Testbetrieb teilnehmen wollen:

Image von http://bit.ly/1CetH3q ( ftp://freifunk:ffmuenchen@www.dreessen.de ) herunterladen
login: freifunk
Passwort: ffmuenchen

* Router an gelber Netzwerkbuchse mit Rechner verbinden und Image über Firmware-Update Funktion einspielen (bei neuen Router mit Original-FW factory; bei Routern mit schon laufender OpenWRT-Version sysupgrade). Unbedingt auf die richtige Hardware-Version achten!!!
* Rooter bootet neu und startet neu im Gluon Konfigurationsmodus
* Im Webbrowser http://192.168.1.1 öffnen.
* Zunächst im Expert-Tab ein Passwort setzen oder einen SSH Public Key eintragen 
und ggf. noch ein bisschen dort umsehen
* Auf der Startseite Name, Mailadresse, und ggf. Standort via Koordinaten eintragen
* Nach Klick auf den "Fertig" Button startet der Router neu und ist nun nur noch 
eine einfache Status-Seite per IPv6 unter http://[fdef:ffc0:4fff::1]/ erreichbar.
Neben IPs zeigt diese auch die die Knoten in direkter Empfangreichweite.



Quelle für gute Anleitung Gateway / Gluon-Images:
http://freifunk.net/weil-am-rhein/


### To Do s 

* ML -> Andi
* Wiki 
* IP Adressen
* 2. VPN Server
* debuggen / Fehlersuche
* Dokumentation
* InterCityVPN
* reale Testumgebung aufbauen (XY(?) Knoten)
* Firmware Auto-Updater -> brauchen wir erst wenn wir dann live gehen. (nordlicht hat Ahnung)
* Site.conf überarbeiten und Fehler beseitigen


### Sonstiges

Links 
http://airlink.ubnt.com/