## a) Wifi Challange Lab

Tutustuin WiFiChallenge Lab -harjoitusympäristöön lukemalla readme tiedoston ja käynnistämällä virtuaalikoneen. Lähin tekemään tehtäviä tarvittaeessa vinkkien avulla [WifiChallange LAB:ssa](https://lab.wifichallenge.com/challenges).

## b) Wifi Lab harjoitukset

<details>
<summary>Tehtävä 00: /root/flag.txt</summary>

<img width="1643" height="930" alt="image" src="https://github.com/user-attachments/assets/4e99566a-3f64-400c-b31b-dc23126a203b" />

</details>

* Ensimmäisen harjoituksen lipun sain ajamalla terminaalissa `sudo cat /root/flag.txt`. Lippu: `flag{2162ae75cdefc5f731dfed4efa8b92743d1fb556}`.



<details>
<summary>Tehtävä 01: wifi-global</summary>

<img width="1138" height="1024" alt="image" src="https://github.com/user-attachments/assets/43336e03-3617-4177-a785-23c44a710995" />

<img width="480" height="656" alt="image" src="https://github.com/user-attachments/assets/91ff2db6-a9d8-4470-9e4d-1cb4b210b534" />


</details>

* Sain lipun selville käynnistämällä langattoman verkon skannauksen `monitor`-tilassa olvelalla `wlan70`-liittymällä komennolla `sudo airodump-ng wlan70`. Terminaaliin avautuvasta listauksesta paikallistin `wifi-global` (`F0:9F:C2:71:22:17`).

<details>
<summary>Tehtävä 02: Wifi-IT</summary>

<img width="1114" height="922" alt="image" src="https://github.com/user-attachments/assets/b79c183e-5562-40c3-a9cf-81605497a953" />


<img width="487" height="618" alt="image" src="https://github.com/user-attachments/assets/1ee3dcf3-2293-4963-9f8f-862f88d1c645" />


</details>

* Jatkasin langattoman verkon tuloksien tarkkailua, listauksesta löyty `wifi-IT` ja siihen yhdistetty asiakaslaite (`10:F9:6F:AC:53:52`).


<details>
<summary>Tehtävä 03: Asiakaslaitteen `78:C1:A7:BF:72:46` probe-pyyntö</summary>

<img width="1101" height="995" alt="image" src="https://github.com/user-attachments/assets/f40b2123-3a16-4cbb-bb32-37d9502f5357" />

<img width="479" height="660" alt="image" src="https://github.com/user-attachments/assets/860c8b03-5b90-4756-aa0e-8aeba24b4f73" />

</details>

* Listauksesta `STATION`-kohdasta löyty MAC osoite: `78:C1:A7:BF:72:4`, jonka nimi on `wifi-offices, Jason`.


## c) Suhtautuminen WLAN turvallisuuteen 

### Lähtötaso

* Aiempien opintojen pohjalta langaton lähiverkko (WLAN) hahmottui ensisijaisesti verkon rakenteen, topologian ja tiedonsiirron kautta, kun taas tietoturvariskit jäivät teoreettisemmalle tasolle.

### Havainnot tehtävästä

* Passiivinen kuuntelu ja tiedustelu (Recon): Koska radioliikenne etenee vapaasti ilmatilassa, monitor-tilassa toimivalla verkkokortilla (airodump-ng) voidaan täysin huomaamattomasti kartoittaa tukiasemien BSSID-osoitteet, kanavat, salausmenetelmät sekä yhdistettyjen asiakaslaitteiden MAC-osoitteet.
* Asiakaslaitteiden vuotama tieto (Probe-kehykset): Päätelaitteet lähettävät aktiivisesti probe-pyyntöjä etsiessään aiemmin tallennettuja verkkoja (Probes), mikä paljastaa ulkopuoliselle tarkkailijalle laitteiden käyttämiä verkkoja ilman yhteyden muodostamista.


### Johtopäätökset ja vaikutus omaan suhtautumiseen

* Langattomaan verkkoon ei voida luottaa pelkän fyysisen sijainnin tai piilotettujen asetusten perusteella, vaan ilmatie tulee olettaa aina avoimeksi kuuntelulle.
* Tietoturvan kannalta välttämättömiä perusvaatimuksia ovat vahva siirtotien salaus (WPA2/WPA3), salaamattomien hallintaprotokollien (HTTP) korvaaminen salatuilla (HTTPS/TLS) sekä vieras- ja sisäverkkojen selkeä erottelu toisistaan.


## Lähteet

Larin luento materjaali: Kurssin moodle sivu / https://terokarvinen.com/

WifiChallangeLab vinkit, ohjeet ja tehtävät itsessään: https://lab.wifichallenge.com/challenges

Virtuaalikoneen readme tiedosto



