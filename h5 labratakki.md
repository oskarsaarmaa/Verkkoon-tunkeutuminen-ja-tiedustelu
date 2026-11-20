## a) ARP-myrkytys 

### Miten hyökkäys toimii teoriassa?



ARP (Address Resolution Protocol) on protokolla, jonka avulla laitteet selvittävät lähiverkossa tunnetun IP-osoitteen (esim. 10.0.0.2) vastaavan fyysisen laiteosoitteen eli MAC-osoitteen (esim. 00:00:00:00:00:02). Laitteet tallentavat nämä parit paikalliseen välimuistiin (ARP cache).

* Haavoittuvuus: ARP on tilaton (stateless) protokolla, eikä siinä ole tunnistautumista (autentikointia). Laitteet luottavat sokeasti saamiinsa ARP-vastauksiin (ARP Reply), vaikka ne eivät olisi edes lähettäneet kyselyä (Gratuitous ARP).
* Hyökkäyksen kulku: Hyökkääjä (h3) lähettää jatkuvasti väärennettyjä ARP-vastauksia sekä uhrille 1 (h1) että uhrille 2 (h2). Hyökkääjä väittää h1:lle olevansa h2:n MAC-osoite ja h2:lle olevansa h1:n MAC-osoite. Tämän seurauksena molempien uhrien ARP-taulut "myrkyttyvät", ja kaikki niiden välinen liikenne reitittyy hyökkääjän (h3) kautta. Tätä kutsutaan Man-in-the-Middle (MITM) -hyökkäykseksi.


 ### Hyökkäys Mininetissä 

 #### Verkko-ohjaimen ja Mininet-topologian käynnistys

 Avaan kaksi terminaalia. Ensimmäisessä käynnistän Ryu SDN -verkko-ohjaimen, joka ohjaa virtuaalikytkimen liikennettä, ja toisessa luodaan kolmen koneen (h1, h2, h3) tähtiverkko:

 ```bash
# Terminaali 1: Käynnistetään Ryu-ohjain
ryu-manager ryu.app.simple_switch_13

# Terminaali 2: Luon Mininet-verkon kiinteillä MAC-osoitteilla
sudo mn --topo single,3 --mac --switch ovsk --controller remote

```

<details>
<summary>Verkko-ohjaimen ja Mininetin käynnistys</summary>



</details>
