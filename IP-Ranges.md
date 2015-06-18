**gesamtes Netz:**
 * IPv4: `10.80.0.0/16`
 * IPv6: `fdef:ffc0:4fff::/48`

# IPv6

Derzeit wird `fdef:ffc0:4fff:0:/64` announciert.

## Services

 * `fdef:ffc0:4fff::130` / firmware.ffmuc.net (fpletz)
   * HTTP: Firmware Autoupdate
 * `fdef:ffc0:4fff::131` / 0.ntp.ffmuc.net (fpletz)
   * NTP Server
 * `fdef:ffc0:4fff::b455` / stream.ffmuc.fnordicwalking.de (fpletz)
   * [HTTP](http://[fdef:ffc0:4fff::b455]/): Icecast Streaming Server
 * `fdef:ffc0:4fff:0:6814:f88e:1200:f2e1` / mumble.ffmuc.net (ole)
   * Mumble-Server
 * `http://[fdef:ffc0:4fff:0:6814:f88e:1200:f2e1]:9001` / pad.ffmuc.net (ole)
   * etherpad-lite
 * `fdef:ffc0:4fff::1234` Test für OwnCloud und Voip (rtausend: mail@robert-tausend.de)


# IPv4

## Partitionen im FFMUC-Netz
Bei einem /19er Subnetting ergeben sich folgende Netze aus unserem 10.80.0.0/16:    
* L2 Partition 1:    10.80.0.0/19 (reserviert für legacy network bat14)
* L2 Partition 2:    10.80.32.0/19 (bat15-1)
* L2 Partition 3:    10.80.64.0/19 (frei)
* L2 Partition 4:    10.80.96.0/19 (frei)
* L2 Partition 5:    10.80.128.0/19 (frei)
* L2 Partition 6:    10.80.160.0/19 (frei)
* L2 Partition 7:    10.80.192.0/19 (frei)
* L2 Partition 8:    10.80.224.0/19 (frei)

## L2 Partition 1:    10.80.0.0/19 (reserviert für legacy network bat14)
Diese Partition ist legacy, wird nicht mehr gewartet und demnächst abgeschaltet!!! Infos hierüber am Ende der Seite.

## L2 Partition 2:    10.80.32.0/19 (bat15-1)
* L2 Partition Prefix: 10.80.32.0/19
* L2 Partition Netmask: 255.255.224.0

### IP-Adressen Übersicht
* 10.80.32.1 .. 10.80.32.9  Reserviert/Transfernetz/stuff
* 10.80.32.10 .. 10.80.32.25  Gateways 
* 10.80.32.26 .. 10.80.33.127  Services
* 10.80.33.128 .. 10.80.33.254 Linkstrecken
* 10.80.34.1 .. 10.80.63.255  DHCP-Ranges

### IP-Adressen der Gateways
**Gateways**
* GW01: 10.80.32.11 extern: 37.120.168.150 / 2a03:4000:6:501b::1 (Ole) ** derzeit noch im BAT14-Netz ** 
* GW02: 10.80.32.12 extern: 213.166.225.5 / 2a02:958:0:1::1:5 (mephisto)
* GW03: 10.80.32.13 extern: (fpletz)
* GW04: 10.80.32.14
* GW05: 10.80.32.15 extern: 5.45.111.192 / 2a03:4000:6:215b::1 (ole)
* GW06: 10.80.32.16 
* GW07: 10.80.32.17 extern: 46.38.234.101 / 2a03:4000:2:2d::1 (Ole)
* GW08: 10.80.32.18 extern: 46.38.240.165 / 2a03:4000:7:34::1 (Ole)
* GW09: 10.80.32.19 extern: 46.38.240.90 / 2a03:4000:7:35::1 (Ole)
* GW10: 10.80.32.20 extern: 37.120.177.171 / 2a03:4000:6:804b::1 (Ole --- test, nicht produktiv derzeit)
* GW11: 10.80.32.21
* GW12: 10.80.32.22
* GW13: 10.80.32.23 
* GW14: 10.80.32.24 
* GW15: 10.80.32.25 extern: 37.120.170.120 (lhampe)

**DHCP-Ranges**
* 10.80.34.0 bis 10.80.35.255: DHCP-Range für **GW03** (eigentlich GW01)
* 10.80.36.0 bis 10.80.37.255: DHCP-Range für **GW03** (eigentlich GW02)
* 10.80.38.0 bis 10.80.39.255: DHCP-Range für GW03
* 10.80.40.0 bis 10.80.41.255: DHCP-Range für **GW03** (eigentlich GW04)
* 10.80.42.0 bis 10.80.43.255: DHCP-Range für GW05
* 10.80.44.0 bis 10.80.45.255: DHCP-Range für GW06
* 10.80.46.0 bis 10.80.47.255: DHCP-Range für GW07
* 10.80.48.0 bis 10.80.49.255: DHCP-Range für GW08
* 10.80.50.0 bis 10.80.51.255: DHCP-Range für GW09
* 10.80.52.0 bis 10.80.53.255: DHCP-Range für GW10
* 10.80.54.0 bis 10.80.55.255: DHCP-Range für GW11
* 10.80.56.0 bis 10.80.57.255: DHCP-Range für GW12
* 10.80.58.0 bis 10.80.59.255: DHCP-Range für GW13
* 10.80.60.0 bis 10.80.61.255: DHCP-Range für GW14
* 10.80.62.0 bis 10.80.63.255: DHCP-Range für GW15

### Zuteilung/Reservierung von statischen IP-Adressen für Services:
**Range: 10.80.32.26 .. 10.80.33.127**
* 10.80.33.1: 2TB RAID5 NAS, public als exchange und zum Testen (ole)
* 10.80.33.2: ffmuc VOIP service
* 10.80.33.3: openvpn server für Freifunk-Clients
* 10.80.33.4: statische ipv4 (Johann: vs@von-ems.de); Verwendung: VOIP
* 10.80.33.5: Virtualisierer [[lianic-srv]]
* 10.80.33.6: PirateBox (hexadezimalion)
* 10.80.33.10: Test für OwnCloud und Voip (rtausend: mail@robert-tausend.de)


    
### Reservierung für Linkstrecken - 10.80.33.128 .. 10.80.33.254

### öffentliche fastd-Gateway-Schlüssel
* GW01: 0ac59c349980993c99e74e1c5242c39cdd7282fbab0b9575b35762993df510f3
* GW02: 7f7970e0fe5622aa4e308e003812bf2f60f5f1956c58ea20969a1106e6c793c0
* GW03: 4b856fca91077d08ea79f13e139c33b1d1a62e1566e0d447bbfd9cf640c74c41
* GW04: adee58f70829e6a03e568ca8273070b38c1b4cfe0beb69c53eea429646908126
* GW05: 2242fe7fff1def15233a364487545e57c3c69e1b624d97bd5d72359b9851cb6e
* GW06: d6834aa47a14358d804139630812276b3297e767d159c9cfd13fa6fb638000e0
* GW07: 6597ad3726901e9d2890dc69780a1b7a89a1b7fdec8b73ffdea7760a063bbc6d
* GW08: d5fc5b4bae145f153ea8c5d094244f371508552a1f2724f707ef1afbaa502cfa
* GW09: 839e2e2c8c79b6dd14fb06b65d55d6b57ad506fb88abcc6491647bd666efc629
* GW10: c04358d4818ec108fa4715e4517300cb2d0fa848dfa872770c4b8487d525e8bf
* GW11: 
* GW12: 
* GW13: 
* GW14: 
* GW15: 