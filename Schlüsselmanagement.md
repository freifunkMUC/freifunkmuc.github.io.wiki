# Schlüsselmanagement des Münchener freifunks

Normalerweise handelt es sich beim freifunk um ein vermaschtes WLAN-Netzwerk. Bedauerlicherweise und gerade am Anfang während der Aufbauphase gibt es einzelne Knoten oder Gruppen, die als Inseln keinen Zugang zum freifunk-Netz haben, da sie nicht in Funkreichweite zu anderen Knoten liegen. Um dieses Problem zu umgehen, verbinden sich die Knoten zu einem oder mehrerer zentraler VPN-Server. Die hierbei verwendete Tunnel-Software heißt fastd. Fastd ist ein sehr kleiner aber hocheffizienter und leistungsfähiger Tunnel-Deamon, der auf den Knoten zum Einsatz kommt. Um eine Verbindung zwischen Knoten und Server aufbauen zu können, bedarf es zweier Schlüsselpaare, die vor der Verbindung ausgetauscht werden müssen.

## Schlüssel fastd-Server -> Knoten
Der fastd-Server verfügt über einen öffentlichen und einen privaten Schlüssel. Der öffentliche Schlüssel ist selbstverständlich bei allen Verbindungen der selbe und ist fest in der Gluon-Site.conf hinterlegt. Es gibt für jeden im Münchener-freifunk-Netz vorhandenen fastd-Server einen separaten Eintrag. Die Schlüssel sind derzeit folgende:

    VPN-Gateway01:
    Betreiber: frnk
    Kontakt: frnk@bk.ru
    öffentliche IP: 46.149.17.144
    Port: 10000
    fastd-Schlüssel: fd0b9a4a2f5117b2cc187e80e3656b1da854dd1bcbc17680833cc6824b3c4101 

    VPN-Gateway02:
    Betreiber: Ole
    Kontakt: mail@dreessen.de
    öffentliche IP: 37.120.168.150
    Port: 10000
    fastd-Schlüssel: 0ac59c349980993c99e74e1c5242c39cdd7282fbab0b9575b35762993df510f3 

Sollten zukünftig weitere VPN-Gateways hinzukommen, so wird auch ein Update der site.conf und somit eines jeden Knotens notwendig, da die Firmware neu gebaut werden muss.

## Schlüssel fastd-Server -> Knoten
So wie für die Verbindung zum fastd-Server ein Schlüssel-Paar benötigt wird, gilt dies auch in der entgegengesetzten Richtung. Hier ist es leider ein wenig komplizierter: Die Knoten (Router) erzeugen während der Erst-Konfiguration ein Schlüsselpaar, legen den geheimen, privaten Schlüssel in der fastd-Config ab und zeigen den öffentlichen Schlüssel in einem Fenster an. So weit, so gut. Nun muss der öffentliche Schlüssel des Routers allerdings noch dem fastd-Server bekanntgegeben werden. Diesen Vorgang nennen wir in München Schlüsselverteilung/-Management. Grundsätzlich erwartet der fastd-Server von jedem Knoten im Schlüsselverzeichnis eine separate Datei mit dem öffentlichen Schlüssel des jeweiligen Knoten. Damit wir die Arbeit der Pflege so gering wie möglich halten, wurde ein GIT-Repository angelegt, indem alle Schlüssel liegen. Diese Repo wird dann regelmäßig auf die einzelnen fastd-Server gepulled und der Server neu gestartet. 

Um einen Knoten ins Münchener freifunk-Netz zu integrieren sind also zusätzlich zur Münchener-Gluon-Software noch folgende Schritte notwendig:
1. Es muss eine Datei mit dem Inhalt des Schlüssels erzeugt werden:

    # Name des Routers <Deine Mail-Adresse>
    key "<öffentlicher Schlüssel des Routers>";

Das sieht dann ungefähr so aus:

    # Xaver_Mustermann_#1 <xaver@gmx.de>
    key "9cc9f411b70473948de123456b4ec4994ca85ec8844a0d485f7b243c3a30087c";

2. Anschließend muss die erzeugte Datei ins GIT-Repro hochgeladen werden.
Hier sind die Daten für das Schlüssel-Repro:

    Server: 46.149.18.17
    Repositorium: ~/fastd-keys.git
    User: git
    Password: xohk9ahrahkeesae4ZaeT7ingeechien

Bevor man eincheckt sollte man erstmal auschecken: git clone git@46.149.18.17:~/fastd-keys.git Bei der resultierenden Passwortabfrage ist o.g. Passwort anzugeben. Man findet dann das Verzeichnis fastd-keys vor, in das man sodann wechselt. Die Datei wird dann mit den folgenden Befehlen gepushed:

    git add $filename
    git commit 
    git push

Der Server wird in Zukunft ca. alle 5 Minuten neu gestartet (wird momentan noch manuell ausgeführt). Ihr solltet euch also spätestens nach dieser Zeit zum Server automatisch verbinden können.

Solltet ihr keine Möglichkeit haben die Datei per GIT hochzuladen, dann schreibt einfach eine Mail mit Schlüssel, Routername und Kontakt-Mail-Adresse an einen der fastd-Server-Betreiber. Wir pflegen den Schlüssel dann manuell ein.