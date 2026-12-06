## x) Luntti: Verkkoliikenteen ja signaalien analyysi, manipulointi ja purku

Tämä luntti kokoaa keskeiset työnkulut, komennot, suodattimet ja vianmääritysvinkit kurssin aihealueilta (verkko, liikenteen kaappaus/purku/manipulointi sekä SDR ja radiosignaalit).


### 1. Yleinen etenemismalli ("Is it actionable?")

1. Kohteen ja ympäristön kartoitus: On selvitettävä verkkorajapinnat, IP- ja MAC-osoitteet, portit tai radiotaajuus, kaistanleveys ja näytteenottotaajuus.
2. Raakadata on tallennettava ennen suodatusta: Alkuperäinen `.pcap` tai raaka IQ-näyte, jotta näkee kokonaisuuden, jos suodatin tai demodulointi rajasi jotain pois.
3. Kerrokset ja kentät on hyvä erotella: Pilkkoa paketit TCP/IP-kerroksiin tai signaali aikatasoon, modulaatioon, kehyksiin ja bitteihin.
4. Muuttuvan ja vakio datan vertailu: Analsoi dataa mikä pysyy samana ja mikä muuttuu eri pyyntöjen, painallusten tai tilojen välillä (ID, tila/komento, laskuri, aikaleima, tarkiste).
5. Toimintakelpoisuuden arviointi: Voiko dataa purkaa/lukea, muokata tai toistaa, ja estääkö jokin (esim. salaus/TLS, tarkistussumma, osoitteet tai istuntotila) sen suoraa hyödyntämistä?


### 2. Verkko, tiedustelu ja yhteyksien tarkistus

```bash
# Rajapinnat, osoitteet ja reititys
ip -br a
ip r
hostname -I

# ARP-välimuisti ja kuuntelevat / aktiiviset portit
ip neigh
ss -tulpn
ss -tupn

# Yhteys, nimipalvelut ja porttitesti
ping -c 4 1.1.1.1
host example.com
dig +short example.com
nc -vz <target_ip> <port>

```

### 3. Verkkoliikenteen kaappaus, suodatus ja purku

#### `tcpdump` ja `tshark`
```bash
# Kaappaus rajapinnalta tiedostoon (-s0 = koko kehys, -nn = ei nimenselvitystä)
sudo tcpdump -i <interface> -nn -s0 -w capture.pcap

# Suodatettu kaappaus tai luku tiedostosta
sudo tcpdump -i <interface> -nn host <ip> and port <port>
tcpdump -nne -r capture.pcap | head -n 30

# Suodatus ja kenttien poiminta tsharkilla
tshark -r capture.pcap -Y "http || dns"
tshark -r capture.pcap -Y "tcp.flags.syn==1 && tcp.flags.ack==0"
tshark -r capture.pcap -Y "http.request" -T fields -e ip.src -e ip.dst -e http.request.method -e http.host -e http.request.uri

```

#### Wireshark-suodattimet

* `ip.addr == <ip>` — liikenne tiettyyn IP-osoitteeseen.
* `eth.addr == <mac>` — liikenne tietyn MAC-osoitteen kautta (hyödyllinen laitteen/verkkokortin tunnistuksessa).
* `dns` — nimikyselyt ja vastaukset.
* `http.request` — salaamattomat HTTP-pyynnöt.
* `tls.handshake.type == 1` — TLS Client Hello (esim. SNI-nimen tarkasteluun, jos ei piilotettu).
* `tcp.stream eq <nro>` — yhden TCP-yhteyden pakettivirran seuraaminen.
* `frame contains "<teksti>"` — merkkijonohaku kehyksistä.


#### TCP/IP-pinon neljä kerrosta pakettia purkaessa

1. Linkki / verkkoyhteys: Kehys (`Ethernet II`), lähde- ja kohde-MAC-osoitteet, EtherType.
2. Verkko / Internet: Paketti (`IPv4` / `IPv6` / `ICMP`), lähde- ja kohde-IP, protokolla, TTL.
3. Kuljetus: Segmentti/datagrammi (`TCP` / `UDP`), lähde- ja kohdeportti, TCP-liput (`SYN`, `ACK`, `FIN`, `RST`), sekvenssi- ja ACK-numerot.
4. Sovellus: Protokollan sisältö (`HTTP`, `DNS`, `SSH`, `TLS`-viestit jne.).

### 4. Liikenteen manipulointi ja toisto

```bash
# pcap-tiedoston toisto verkkorajapintaan
sudo tcpreplay -i <interface> capture.pcap
sudo tcpreplay -i <interface> --pps=50 capture.pcap

# Verkkoliitännän alas- ja ylösajo yhteyden katkasu-/palautustestissä
sudo ip link set <interface> down
sudo ip link set <interface> up

```

#### Kun manipulointi tai toisto ei toimi

* Salaus (TLS/HTTPS): Sisältöä ei näe eikä voi muuttaa lennosta suoraan kaapatusta paketista ilman avaimia tai välityspalvelinta/päätepistettä.
* Osoitteet ja reititys: Vanhat MAC- tai IP-osoitteet voivat estää reitityksen tai tulla hylätyksi kohteessa.
* Tarkistussummat ja ehjyys: Muokattu paketti vaatii korjatut tarkistussummat (esim. IP/TCP checksum tai sovellus-/protokollatason CRC/allekirjoitus).
* Tila, aikaleimat ja laskurit: Uudelleentoisto tai vanha paketti voi tulla hylätyksi istuntotilan, aikaleiman tai sekvenssin/laskurin vuoksi.


### 5. SDR, radiosignaalien kaappaus ja purku

#### `rtl_sdr` ja `rtl_433`

```bash
# Raaka-IQ-näytteen tallennus (esim. 433.92 MHz, 250 kSps)
rtl_sdr -f 433920000 -s 250000 -g 30 -n 1000000 sample.cu8

# Automaattinen purku ja metadatatunnisteet
rtl_433 -r sample.cu8 -M level -M protocol -M bits
rtl_433 -r <tiedosto> -M level

```

#### Näyteformaatit ja muunnokset

* Yleisiä raaka-IQ-muotoja: `.cu8` (unsigned 8-bit), `.cs8` (signed 8-bit), `.complex16s` / `.cs16` (signed 16-bit).
* Kirjaa aina ylös **keskitaajuus (Hz)**, **näytteenottotaajuus (Sps)** ja **IQ-datatyyppi** – väärä sample rate tai datatyyppi vääristää ajat ja modulaation.

```bash
# Esimerkki: complex16s (signed 16-bit IQ) -> cs8 (signed 8-bit IQ)
sox -t raw -e signed-integer -b 16 -c 2 -r 2000000 input.complex16s -t raw -e signed-integer -b 8 -c 2 output.cs8 gain -n

```

#### Signaali- ja bittianalyysi (URH / aaltomuoto)

* **Modulaatio:**
  * ASK / OOK: Amplitudi vaihtelee (signaali päällä/pois), yleinen mm. 433 MHz kaukosäätimissä ja antureissa.
  * FSK: Taajuus vaihtelee kahden tai useamman taajuuden välillä.
* Raakabiteistä lopullisiin bitteihin: Demoduloinnin ja kynnysarvon asettamisen jälkeen syntyy raakabittejä. Tarkista bitin kesto ajassa ja mahdollinen linjakoodaus (esim. Manchester, PPM, PWM tai suora NRZ) ennen kenttien tulkintaa.
* Tyypilliset bittikentät:
  * Preamble / Sync: Tahdistuskuvio (esim. `101010...` tai kiinteä alkutunniste).
  * Laite-ID: Pysyy samana saman lähettimen viesteissä.
  * Komento / tila / kanava: Muuttuu painikkeen, kanavan tai tilan vaihtuessa.
  * Tarkiste / CRC / laskuri: Muuttuu viestien välillä tai suojaa kehyksen eheyden.
 

  ### 6. Pikadiagnostiikka jumitilanteisiin
* Ei paketteja: Tarkista rajapinta (`ip -br a`), poista liian tiukka suodatin ja varmista, että liikenne kulkee kaapattavan liitännän kautta.
* Pelkkää kohinaa SDR:ssä: Tarkista taajuus, antenni/kaapeli ja gain-asetus.
* `rtl_433` ei pura: Protokolla voi olla tuntematon, formaatti/sample rate väärä tai signaali vaatii manuaalista tarkastelua esim. URH:ssa.
* Epäselvät bitit URH:ssa: Muuta kynnysarvoa (noise/center), tarkista sample rate ja linjakoodaus sekä vertaa useampaa peräkkäistä lähetystä.



## a) Signaalin analyysi (`rtl_433`)

* Valittu signaali: `keychain-1M38R-panic.cu8` (`merbanan/rtl_433_tests`-repositoriosta, koko `128 K`).  [keychain-1M38R-panic.cu8](https://github.com/merbanan/rtl_433_tests/blob/master/tests/simplisafe/keychain-1M38R-panic.cu8)
* Käytetty työkalu: `rtl_433` (versio `25.12 (2025-12-12)`)

### käyetetyt komennot

```bash
mkdir -p ~/h7_testi && cd ~/h7_testi
ls
ls -lh keychain-1M38R-panic.cu8
rtl_433 -r keychain-1M38R-panic.cu8 -M level -M protocol -M bits

```

<details>
<summary>Tiedoston valmistelu</summary>

<img width="565" height="171" alt="image" src="https://github.com/user-attachments/assets/de1033fd-6eb9-465d-a10d-7a56d0ebf4bd" />

</details>

* Loin kansion `h7_testi`.
* Siirsin `keychain-1M38R-panic.cu8` tiedoston `h7_testi` kansioon.
* Tarkistin tiedoston koon.


<details>
<summary>rlt_433</summary>

<img width="634" height="171" alt="image" src="https://github.com/user-attachments/assets/07dff2a6-fb74-4b61-aab3-f7a3cdc1e776" />


</details>

* Ajoin rtl_433 analyysin metadatatiedoilla: Käytin `-M level`, `-M protocol` ja `-M bits` lippuja, jotta näen purkutuloksen, signaalin tason/modulaation/bittien tiedot.

* Signaali- ja modulaatiotiedot: Havaitsin modulaatioksi `ASK` ja taajuusmerkinnäksi `1.0 MHz`, signaalitasoiksi `RSSI: 1.4 dB`, kohinaksi `Noise: -20.6 dB` ja signaali-kohinasuhteeksi `SNR: 20.6 dB`.



## b) Signaalin analyysi (`URH`)

* Signaali: Valitsin saman signaalin kuin a) kohdassa, koska halusin verrata työkaluja tutulla signaalilla`keychain-1M38R-panic.cu8`.
* Käytetty työkalu: Universal Radio Hacker (`urh`)

### Työvaiheet

* Näytteenottotaajuus ja demodulointi: Käytin taajuutena `1.0M`, tiedostonimeen perusteella valitsin taajuuden.
* Bittivirran ja kenttien tarkastelu: Siirryin *Analysis*-näkymään tarkastelemaan demoduloituja bittejä ja vertaamaan bittijaksoja `a)`-kohdan purkutulokseen.

<details>
<summary>URH</summary>

<img width="2339" height="727" alt="image" src="https://github.com/user-attachments/assets/9a59570e-75aa-40c7-a981-75e71eb7108d" />



<img width="2537" height="802" alt="image" src="https://github.com/user-attachments/assets/b8c5c2ee-6778-4668-9698-2bb64feb0d4d" />

</details>


### Bittien ja kenttien tulkinta

* Preamble / Sync: Lähetyksen alussa erottuu selkeä `101010...`-vuorottelu, jolla vastaanotin tahdistuu ennen varsinaista dataa.
* Laitteen ID: Tahdistuksen jälkeen seuraavissa bittijaksoissa kulkee laitetunnisteeseen liittyvä data (`a)`-kohdassa `Device ID: 1M38R`); pelkän yhden näytteen perusteella tarkkaa bittirajausta ei voi vahvistaa ilman vertailunäytettä.
* Tila / Komento: Kehyksessä näkyy tila-/tapahtumatieto (`a)`-kohdassa `State: 1` ja `Contact Open` huolimatta tiedostonimen `panic`-merkinnästä).
* Muut kentät / tarkisteet: Myöhemmissä biteissä ja tauon (`[Pause: 10406 samples]`) yhteydessä näkyy lisäbittejä, joihin voi liittyä esimerkiksi laskuri (`Sequence: 98`) tai tarkistebittejä.


### Mitä analyysilla saatiin aikaan

URH:lla näin signaalin aikarakenteen, `ASK`-demoduloinnin, alun `1010...` tahdistuksen ja virheettömän `NRZ`-bittipurun (`0.00%` virheitä). Yksittäisellä näytteellä kenttien tarkat rajat jäävät osittain arvioiksi, mutta analyysi täydentää hyvin `a)`-kohdan `rtl_433`-tulosta ja osoittaa, miten bittialueita voidaan tarkastella eri muodoissa (`Bit`, `Hex`, `Decimal`).


## Lähteet
* Kurssimateriaali:** *Verkkoon tunkeutuminen ja tiedustelu*  kurssisivu ja tehtävänanto (`h7 Analyysi`).
* Universal Radio Hacker (URH) -ohjeet/dokumentaatio. Luettavissa: https://github.com/jopohl/urh
* Esimerkkisignaali: `merbanan/rtl_433_tests` – `tests/simplisafe/keychain-1M38R-panic.cu8` (`https://github.com/merbanan/rtl_433_tests/blob/master/tests/simplisafe/keychain-1M38R-panic.cu8`).
* Käyttöjärjestelmän ja työkalujen man-sivut ja dokumentaatio:
   * Verkkoliikenne ja järjestelmä: `man ip`, `man ss`, `man nc`, `man tcpdump`, `man tshark`, `man tcpreplay` sekä Wireshark-dokumentaatio.
   * SDR ja signaalianalyysi: `rtl_433` (`rtl_433 -h` ja dokumentaatio) sekä Universal Radio Hacker (`https://github.com/jopohl/urh`).
     



