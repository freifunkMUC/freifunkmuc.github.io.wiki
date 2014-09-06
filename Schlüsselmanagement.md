# Schlüsselmanagement des Münchener freifunks

Normalerweise handelt es sich beim freifunk um ein vernaschtes WLAN-Netzwerk. Bedauerlicherweise und gerade am Anfang während der Aufbauphase gibt es einzelne Knoten oder Gruppen, die als Inseln keinen Zugang zum freifunk-Netz haben, da sie nicht in Funkreichweite zu anderen Knoten liegen. Um dieses Problem zu umgehen, verbinden sich die Knoten zu einem oder mehrerer zentraler VPN-Server. Die hierbei verwendete Tunnel-Software heißt fastd. Faste ist ein sehr kleiner aber hocheffizienter und leistungsfähiger Tunnel-Deamon, der auf den Knoten zum Einsatz kommt. Um eine Verbindung zwischen Knoten und Server aufbauen zu können, bedarf es zweier Schlüsselpaare, die vor der Verbindung ausgetauscht werden müssen.

## Schlüssel fastd-Server
Der fastd-Server verfügt über einen öffentlichen und einen privaten Schlüssel. Der öffentliche Schlüssel ist selbstverständlich bei allen Verbindungen der selbe und ist fest in der Gluon-Site.conf hinterlegt. Es gibt für jeden im Münchener-freifunk-Netz vorhandenen fastd-Server einen separaten Eintrag. Die Schlüssel sind derzeit folgende:

VPN-Gateway01:
Betreiber: frnk
Kontakt: frnk@bk.ru
öffentliche IP: 46.149.18.17
Port: 1234
fastd-Schlüssel: fd0b9a4a2f5117b2cc187e80e3656b1da854dd1bcbc17680833cc6824b3c4101 

VPN-Gateway02:
Betreiber: Ole
Kontakt: mail@dreessen.de
öffentliche IP: 37.120.168.150
Port: 10000
fastd-Schlüssel: fd0b9a4a2f5117b2cc187e80e3656b1da854dd1bcbc17680833cc6824b3c4101 


