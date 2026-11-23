# Tehtävä on keskeneräinen en saanut mininet konetta toimimaan.

## a) ARP-myrkytys 

### Miten hyökkäys toimii teoriassa?



ARP (Address Resolution Protocol) on protokolla, jonka avulla laitteet selvittävät lähiverkossa tunnetun IP-osoitteen (esim. 10.0.0.2) vastaavan fyysisen laiteosoitteen eli MAC-osoitteen (esim. 00:00:00:00:00:02). Laitteet tallentavat nämä parit paikalliseen välimuistiin (ARP cache).

* Haavoittuvuus: ARP on tilaton (stateless) protokolla, eikä siinä ole tunnistautumista (autentikointia). Laitteet luottavat sokeasti saamiinsa ARP-vastauksiin (ARP Reply), vaikka ne eivät olisi edes lähettäneet kyselyä (Gratuitous ARP).
* Hyökkäyksen kulku: Hyökkääjä (h3) lähettää jatkuvasti väärennettyjä ARP-vastauksia sekä uhrille 1 (h1) että uhrille 2 (h2). Hyökkääjä väittää h1:lle olevansa h2:n MAC-osoite ja h2:lle olevansa h1:n MAC-osoite. Tämän seurauksena molempien uhrien ARP-taulut "myrkyttyvät", ja kaikki niiden välinen liikenne reitittyy hyökkääjän (h3) kautta. Tätä kutsutaan Man-in-the-Middle (MITM) -hyökkäykseksi.


 ### Hyökkäys Mininetissä 

 #### Verkko-ohjaimen ja Mininet-topologian käynnistys

Ensimmäisessä terminaalissa käynnistettiin Ryu SDN -ohjain (ryu-manager ryu.app.simple_switch_13) ja toisessa Mininet-verkko (sudo mn --topo single,3 --mac --switch ovsk --controller remote). Yhteydet ja alkutilanteen ARP-taulu tarkistettiin:

 ```bash
# Terminaali 1: Käynnistetään Ryu-ohjain
ryu-manager ryu.app.simple_switch_13

# Terminaali 2: Luon Mininet-verkon kiinteillä MAC-osoitteilla
sudo mn --topo single,3 --mac --switch ovsk --controller remote

# Terminaali 2: Ajan pingall komennon

minenet> pingall

# Terminaali 2: Ajan komennon arp-n niin saan tietää mac osoitteet

minenenet> h1 arp -n

```

### Liikenteen edelleenohjaus, kaappaus ja ARP-myrkytys

Hyökkääjäkoneella (h3) otin IP-reitityksen käyttöön, ohjasin liikenteen porttiin 22 (SSH) paikalliselle sshesame valepalvelimelle ja käynnistin Python pohjaisen ARP-myrkytyksen.


```bash
# Ottaa IPv4-pakettien edelleenlähetyksen (IP forwarding) käyttöön h3:lla, jotta se voi välittää liikennettä eteenpäin
mininet> h3 sysctl -w net.ipv4.ip_forward=1 net.ipv4.ip_forward = 1

# Ohjaa saapuvan TCP-portin 22 (SSH) liikenteen NAT PREROUTING -ketjussa paikallisesti h3:n porttiin 22
mininet> h3 iptables -t nat -A PREROUTING -p tcp --dport 22 \ -j REDIRECT --to-port 22

# Käynnistää sshesame-palvelimen kuuntelemaan SSH-yhteyksiä (portti 22) kaikista osoitteista ja tallentaa lokin tiedostoon /tmp/ssh.log
mininet> h3 sshesame -port 22 -listen_address 0.0.0.0 > /tmp/ssh.log &

# Käynnistää ARP-myrkytyskriptin taustalle h3:lla ja ohjaa sekä vakiotulosteen että virheet lokiin /tmp/arp.log
h3 python3 /tmp/arp_poison.py > /tmp/arp.log 2>&1 &

# Näyttää h1:n ARP-välimuistin (IP- ja MAC-osoitteet), jolla tarkistetaan, onko 10.0.0.2:n MAC vaihtunut h3:n MAC-osoitteeksi
mininet> h1 arp -n

```

### SSH-yhteyden kaappaus ja salasanan sieppaus

Kun h1 yritti yhdistää SSH:lla koneeseen h2 (h1 ssh h2), SSH-asiakasohjelma havaitsi muuttuneen palvelinavaimen ja antoi MITM-varoituksen. Vanhan avaimen poiston (ssh-keygen -R h2) ja kirjautumisen jälkeen hyökkääjän sshesame-lokiin tallentui käyttäjätunnus ja salasana selväkielisenä:


```bash
# Yrittää muodostaa SSH-yhteyden h1:ltä h2:een; ARP-myrkytyksen ja uudelleenohjauksen vuoksi SSH varoittaa muuttuneesta host-avaimesta tai estää yhteyden
mininet> h1 ssh h2

# Poistaa known_hosts-tiedostosta vanhan/ristiriitaisen host-avaimen isännälle h2, jotta uutta yhteyttä voidaan kokeilla
mininet> h1 ssh-keygen -R h2

# Yhdistää h1:ltä uudelleen kohteeseen h2; liikenne ohjautuu h3:n sshesame-palvelimeen (hyväksy avain ja syötä salasana testissä)
mininet> h1 ssh h2 

# Tulostaa h3:lla sijaitsevan /tmp/ssh.log-tiedoston sisällön, josta näkyvät sshesameen tulleet yhteydet ja kirjautumistiedot
mininet> h3 cat /tmp/ssh.log

```

## b) ICMP Spoofing ja TCP Session Hijacking

Harjoitukset suoritettiin hakemistossa 01-Network-Security-Lab, jossa käytetään valmista keskitin- eli hub-topologiaa (sudo python3 hub_topo.py). Hub lähettää kaiken verkkoliikenteen kaikkiin portteihin, mikä mahdollistaa liikenteen haistelun (sniffing) Pythonin Scapy-kirjastolla.

### ICMP Spoofing Attack

Miten tekniikka toimii?

* ICMP (Internet Control Message Protocol) on verkkokerroksen apuprotokolla, jota käytetään virheilmoituksiin ja yhteyksien testaamiseen (esim. ping-komento lähettää ICMP Echo Request -paketin ja odottaa ICMP Echo Reply -vastausta).
> Haavoittuvuus: ICMP-paketeissa ei ole lähdeosoitteen varmennusta (Source IP authentication). Kuka tahansa samassa verkossa liikennettä näkevä voi lukea saapuvan ping-pyynnön tunnistenumerot (ID ja Sequence number) ja lähettää takaisin väärennetyn vastauksen nopeammin kuin oikea kohdekone ehtii vastata.


### Hyökkäyksen vaiheet

Hyökkääjä (h1 tai h3) käynnisti sniff_icmp.py-skriptin, joka kuuntelee verkon ICMP-pyyntöjä ja generoi niihin väärennettyjä vastauksia. Uhri (h2) lähetti ping-pyynnön olemattomaan IP-osoitteeseen (esim. 10.0.0.x), johon ei normaalisti tulisi vastausta:

```bash
# Käynnistetään hub-topologia
root@mininet-vm:~/01-Network-Security-Lab# sudo python3 hub_topo.py

# Hyökkääjä käynnistää kuuntelu- ja väärennysskriptin
mininet> h1 python3 sniff_icmp.py > /tmp/icmp.log 2>&1 &

# Uhri (h2) pingaa olematonta osoitetta 10.0.0.x
mininet> h2 ping -c 3 10.0.0.x

# Tarkistetaan hyökkääjän loki
mininet> h1 cat /tmp/icmp.log

```

###  TCP Session Hijacking Attack

Miten tekniikka toimii?

* TCP (Transmission Control Protocol) on yhteydellinen kuljetuskerroksen protokolla, joka pitää datan järjestyksessä kahden laskurin avulla: Sequence Number (SEQ) (lähetetyn datan tavulaskuri) ja Acknowledgment Number (ACK) (seuraavaksi odotetun tavun numero).
> Haavoittuvuus: Jos hyökkääjä näkee verkkoliikenteen (hub-verkossa tai ARP-myrkytyksen jälkeen), hän voi lukea suoraan salaamattomien TCP-pakettien otsikoista aktiivisen yhteyden porttinumerot sekä senhetkiset SEQ- ja ACK-arvot.

* Hyökkäyksen kulku: Hyökkääjä (h3) rakentaa väärennetyn TCP-paketin, jossa on uhrin (h2) lähde-IP ja -portti sekä seuraava odotettu SEQ-numero, ja lähettää sen palvelimelle (h1). Palvelin luulee paketin tulevan aidolta asiakkaalta ja tulostaa tai suorittaa sen sisällön. Tämän jälkeen aidon asiakkaan (h2) seuraavat paketit hylätään, koska niiden sekvenssinumero on jäänyt jälkeen (out of window).

### Hyökkäyksen vaiheet

```bash
mininet> h1 python3 tcp_server.py > /tmp/tcp_srv.log 2>&1 &

# Hyökkääjä (h3) kaappaa aktiivisen istunnon tiedot ja injektoi datan
mininet> h3 python3 sniff_tcp_session.py

# Ajetaan python tiedosto
mininet> h3 python3 tcp_hijack.py

# Tarkistetaan palvelimen (h1) vastaanottama data
mininet> h1 cat /tmp/tcp_srv.log
 
```


## c) TCP SYN-Flood -hyökkäys (SDN DDoS Simulation)

Harjoitus suoritettiin hakemistossa 02-SDN-DDos_Simulation. Ympäristö simuloi ohjelmallisesti ohjattua verkkoa (SDN - Software-Defined Networking), jossa Ryu-ohjain ja koneoppimismalli tarkkailevat OpenFlow-kytkinten liikennetilastoja ja pyrkivät rajoittamaan palvelunestohyökkäystä.

### Miten TCP SYN-Flood -hyökkäys toimii?

Normaali TCP-yhteys avataan aina kolmivaiheisella kättelyllä (3-way handshake):

1. Asiakas lähettää palvelimelle SYN-paketin (Synchronize).
2. Palvelin varaa muistista tilaa yhteydelle, tallentaa yhteyden tilan (SYN_RECEIVED) ja vastaa SYN-ACK-paketilla.
3. Asiakas vahvistaa yhteyden ACK-paketilla, minkä jälkeen tiedonsiirto alkaa.

Hyökkäyksen mekanismi:

* TCP SYN-Flood on palvelunestohyökkäys (DoS / DDoS), jossa hyökkääjä lähettää palvelimelle valtavan määrän SYN-paketteja täydellä nopeudella (--flood), mutta ei koskaan lähetä viimeistä ACK-pakettia.
* Lisäksi hyökkääjä väärentää pakettien lähde-IP-osoitteen (IP Spoofing, esim. 10.1.1.1), jolloin palvelin lähettää SYN-ACK-vastaukset olemattomaan osoitteeseen eikä saa niihin koskaan kuittausta.
* Palvelimen puoliksi avointen yhteyksien jono (SYN backlog queue) täyttyy nopeasti, eikä palvelin pysty enää palvelemaan laillisia käyttäjiä.

### Hyökkäyksen vaiheet

```bash
# Terminaali 2: Mininet-topologia ja hping3 SYN-Flood -ajo
root@mininet-vm:~/02-SDN-DDos_Simulation# sudo python3 tree_topology.py

# Terminaali 1: Ryu SDN -ohjaimen liikennevalvonta (main.py)
root@mininet-vm:~/02-SDN-DDos_Simulation# PYTHONPATH=. ryu-manager main.py

```


## Lähteet:

Network Protocols and Vulnerabilities (03-mininet.pdf): luentokalvot verkkoprotokollista, TCP/IP- ja ARP-haavoittuvuuksista sekä Mininet-harjoitusohjeista.

Kurssin tehtävänanto - h5 Labratakki.

Mininet Labs harjoitukset erityisesti readme tiedostot





