# IP-Adress-Ranges im Münchener Freifunk-Netz

gesamtes Netz:
IPv4: 10.80.0.0/16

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

## IPv4-Ranges und -Adressen
### 10.80.0.1 bis 10.80.0.126 (10.80.0.0/25): Gateways
* 10.80.0.11: [[GW01]]
* 10.80.0.12: [[GW02]]
* 10.80.0.13: [[GW03]]
* 10.80.0.14: [[GW04]]

### 10.80.0.129 bis 10.80.0.253 (10.80.0.128/25): Server
* 10.80.0.129: [[SRV01]]
* 10.80.0.130: [[fpletz-srv]]

### 10.80.23.0/24: Linkstrecken

## DHCP-Adress-Ranges
* 10.80.50.1 bis 10.80.50.254: DHCP-Range für GW01
* 10.80.51.1 bis 10.80.51.254: DHCP-Range für GW02
* 10.80.52.1 bis 10.80.52.254: DHCP-Range für GW03
* 10.80.53.1 bis 10.80.53.254: DHCP-Range für GW04
