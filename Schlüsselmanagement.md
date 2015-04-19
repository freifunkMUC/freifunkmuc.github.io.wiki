Die Mitglieder des Münchener Freifunk Projekts haben vor einiger Zeit darüber diskutiert, inwieweit es sinnvoll ist am fastd-Server an den Gateways ein "whitelisting" zu betreiben. Wir haben daher in einer Abstimmung dafür entschieden zukünftig - falls es notwendig sein sollte - einzelne Knoten via "blacklisting" zu verbannen. Es ist daher nicht mehr notwendig einen Schlüssel in ein Formular einzutragen oder ihn sonstwie zu kommunizieren.




# LEGACY - gilt nur für das alte BAT14-Netz!!!
# Schlüsselmanagement des Münchener freifunks

Normalerweise handelt es sich beim freifunk um ein vermaschtes WLAN-Netzwerk. Bedauerlicherweise und gerade am Anfang während der Aufbauphase gibt es einzelne Knoten oder Gruppen, die als Inseln keinen Zugang zum freifunk-Netz haben, da sie nicht in Funkreichweite zu anderen Knoten liegen. Um dieses Problem zu umgehen, verbinden sich die Knoten zu einem oder mehrerer zentraler VPN-Server. Die hierbei verwendete Tunnel-Software heißt fastd. Fastd ist ein sehr kleiner aber hocheffizienter und leistungsfähiger Tunnel-Deamon, der auf den Knoten zum Einsatz kommt. Um eine Verbindung zwischen Knoten und Server aufbauen zu können, bedarf es zweier Schlüsselpaare, die vor der Verbindung ausgetauscht werden müssen.

## Schlüssel fastd-Server -> Knoten
Der fastd-Server verfügt über einen öffentlichen und einen privaten Schlüssel. Der öffentliche Schlüssel ist selbstverständlich bei allen Verbindungen der selbe und ist fest in der Gluon-Site.conf hinterlegt. Es gibt für jeden im Münchener-freifunk-Netz vorhandenen fastd-Server einen separaten Eintrag. Die Schlüssel sind derzeit folgende:

    VPN-Gateway01:
    Betreiber: frnk
    Kontakt: frnk (at) bk.ru
    öffentliche IP: 46.149.17.144
    Port: 10000
    fastd-Schlüssel: fd0b9a4a2f5117b2cc187e80e3656b1da854dd1bcbc17680833cc6824b3c4101 

    VPN-Gateway02:
    Betreiber: Ole
    Kontakt: mail (at) dreessen.de
    öffentliche IP: 37.120.168.150
    Port: 10000
    fastd-Schlüssel: 0ac59c349980993c99e74e1c5242c39cdd7282fbab0b9575b35762993df510f3 

Sollten zukünftig weitere VPN-Gateways hinzukommen, so wird auch ein Update der site.conf und somit eines jeden Knotens notwendig, da die Firmware neu gebaut werden muss.

## Schlüssel fastd-Server -> Knoten
So wie für die Verbindung zum fastd-Server ein Schlüssel-Paar benötigt wird, gilt dies auch in der entgegengesetzten Richtung. Hier ist es leider ein wenig komplizierter: Die Knoten (Router) erzeugen während der Erst-Konfiguration ein Schlüsselpaar, legen den geheimen, privaten Schlüssel in der fastd-Config ab und zeigen den öffentlichen Schlüssel in einem Fenster an. So weit, so gut. Nun muss der öffentliche Schlüssel des Routers allerdings noch dem fastd-Server bekanntgegeben werden. Diesen Vorgang nennen wir in München Schlüsselverteilung/-Management. Grundsätzlich erwartet der fastd-Server von jedem Knoten im Schlüsselverzeichnis eine separate Datei mit dem öffentlichen Schlüssel des jeweiligen Knoten. Damit wir die Arbeit der Pflege so gering wie möglich halten, wurde ein GIT-Repository angelegt, indem alle Schlüssel liegen. Diese Repo wird dann regelmäßig auf die einzelnen fastd-Server gepulled und der Server neu gestartet. 

Um einen Knoten ins Münchener freifunk-Netz zu integrieren sind also zusätzlich zur Münchener-Gluon-Software noch folgende Schritte notwendig.

### Eintrag über das Key-Formular

Der einfachste Weg ist der Eintrag über das Key-Formular. Dieses ist allerdings noch im Alphpa-Stadium und falls es Probleme gibt empfielt sich der manuelle Weg.

http://37.120.168.150/fastd-key-formular/index.php

### Manuell (Folgenden Abschnitt kann man getrost ignorieren, er dient der Information für den Schlüsselformularadmin, und eignet sich _nicht_ zur Benutzung. 

Das Formular macht nichts anderes als einen GIT-Push nach folgendem Verfahren.
Selbst kann man das allerdings nicht machen, da das GIT-Passwort nicht mehr öffentlich ist.
Nur das Formular kennt noch das Passwort :)

1. Es muss eine Datei mit dem Inhalt des Schlüssels erzeugt werden, hier ein Beispiel:

        #vim <knotenname>@<mac-Adresse>@fastd-key
        vim Musterstr_123@ee:aa:12:34:ff:cc@60aac9922fff4cf2dc1affee1feddb77b90c5a48388858ab79b44c9e4964296f
    
        # Knotenname: Musterstr_123
        # Ansprechpartner: Max
        # Kontakt: mail@example.com
        # Koordinaten: 48.1411 11.51789
        # MAC: ee:aa:12:34:ff:cc
        # Token: 7123fhfase (derzeit ungenuzter Random-Wert)
        key "60aac9922fff4cf2dc1affee1feddb77b90c5a48388858ab79b44c9e4964296f";

2. Anschließend muss die erzeugte Datei ins GIT-Repro hochgeladen werden.
Hier sind die Daten für das Schlüssel-Repro:

        Server: 46.149.18.17
        Repositorium: ~/fastd-keys.git
        User: git
        Password: ---secure---

Bevor man eincheckt sollte man erstmal auschecken:

    git clone git@46.149.18.17:~/fastd-keys.git
 
Bei der resultierenden Passwortabfrage ist o.g. Passwort anzugeben. Man findet dann das Verzeichnis fastd-keys vor, in das man sodann wechselt. Die Datei wird dann mit den folgenden Befehlen gepushed:

    git add $filename
    git commit 
    git push

Der Server alle 5 Minuten neu gestartet. Ihr solltet euch also spätestens nach dieser Zeit zum Server automatisch verbinden können.

Solltet ihr keine Möglichkeit haben die Datei per GIT hochzuladen, dann schreibt einfach eine Mail mit Schlüssel, Routername und Kontakt-Mail-Adresse an einen der fastd-Server-Betreiber. Wir pflegen den Schlüssel dann manuell ein.