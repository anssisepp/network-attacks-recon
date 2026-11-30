Tämä dokumentti on kirjoitettu vastauksena Lari Iso-Anttilan ja Tero Karvisen järjestämän [Verkkoon tunkeutuminen ja tiedustelu -kurssin](https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/) kotitehtävään _h6 Wifi_. 

### a) WiFiChallenge Lab 2.1

Näissä tehtävissä suoritettiin langattoman verkon monitorointiin ja tietoturvatestaukseen liittyviä harjoituksia [WiFiChallenge Lab](https://lab.wifichallenge.com/) -testiympäristössä VMware-virtuaalikoneella. Aihepiiri oli minulle uusi, joten tehtävien ratkaisemisessa ja lippujen etsimisessä hyödynnettiin apuna [r4ulcl:n opasta](https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/). Tehtävien keskeisin työkalu oli `Aircrack-ng`-työkalupaketti, joka on kokoelma avoimen lähdekoodin työkaluja, joita hyödynnetään langattomien WiFi-verkkojen tietoturvatestauksessa ja verkkoliikenteen valvonnassa. Sen avulla voidaan muun muassa kuunnella langatonta liikennettä, testata verkon toimintaa ja arvioida verkkojen suojausten ja salasanojen vahvuutta. Pakettiin kuuluu muun muassa seuraavia työkaluja:

- `airmon-ng` – asettaa verkkokortin monitorointitilaan  
- `airodump-ng` – kerää tietoa ympäristön tukiasemista, kanavista, MAC-osoitteista ja verkon liikenteestä  
- `aireplay-ng` – muokkaa tai lähettää väärennettyjä paketteja verkossa

([Aircrack-ng 2010](https://www.aircrack-ng.org/doku.php?id=simple_wep_crack))

Varsinaiset haasteet olivat rekisteröitymisen takana [WifiChallenge Lab -tehtäväsivulla](https://lab.wifichallenge.com/challenges). 

Aluksi oli yksinkertainen lämmittelytehtävä, jossa haettiin pääkäyttäjän oikeuksin tiedoston sisältö komennolla `cat /root/flag.txt`.  

Ensimmäisessä varsinaisessa tehtävässä haettiin vastausta kysymykseen _What is the channel that the wifi-global Access Point (AP) is currently using?_

Aluksi asetettiin wlan0-verkkokortti monitorointitilaan komennolla `sudo airmon-ng start wlan0`. 

Seuraavaksi annettiin komento `sudo airodump-ng wlan0mon -w scan --manufacturer --wps --band abg`

- `airodump-ng wlan0mon` - asettaa kuunneltavan rajapinnan
- `-w scan` - käytetään tulosten tallentamiseen tiedostoon (tässä scan on tiedostolle annettava nimi) 
- `--manufacturer` ja `--wps` tuovat näkyviin valmistaja- ja WPS-tietoja
- `--band abg` - rajaa kuuntelun 802.11a/b/g-taajuusalueille (a tuo mukanaan 5GHz taajuudet)

Komentoriville ilmestyneessä tulosteessa yläosassa listattiin tukiasemat ja alhaalla asiakaslaitteet. Keskeisiä sarakkeita ovat muun muassa BSSID eli tukiaseman MAC-osoite, ESSID eli verkon nimi, CH (kanava), PWR (signaalin voimakkuus) sekä ENC (salaus). Asiakaslaitteiden osalta otsakkeen STATION alla on laitteen MAC-osoite ja BSSID alla puolestaan tukiasema, johon laite on liittynyt. Oikeanpuolimmaisessa sarakkeessa on listattu laitteiden tekemiä probe-kyselyitä, joilla laitteet etsivät tuttuja WiFi-verkkoja. `wifi-global` käytti kanavaa 44. 

<img width="1588" height="1120" alt="Screenshot 2026-11-30 012918" src="https://github.com/user-attachments/assets/ff524c10-9155-4690-9ee1-5ed4307829bb" />  
&nbsp;  

#### Tehtävä 2: _What is the MAC of the wifi-IT client?_

Aiemman vaiheen perusteella tiedettiin, että verkko `wifi-IT` toimii kanavalla 11. Komennon perään lisättiin parametri `-c11` vain kyseisen kanavan kuuntelua varten:

`sudo airodump-ng wlan0mon -w scan --manufacturer --wps -c11`

Tulosteesta voitiin napata verkkoon liittyneen laitteen MAC-osoite `10:F9:6F:AC:53:52`, kuvassa alimmalla rivillä:

<img width="1754" height="660" alt="Screenshot 2026-11-30 015559" src="https://github.com/user-attachments/assets/826f44ee-e1fa-40ea-93e6-991f7085f8c6" />
&nbsp;  

#### Tehtävä 3: _What is the probe of 78:C1:A7:BF:72:46 that follows the format of the other networks in the range (wifi-)?_

Vastaus tähän tehtävään löytyy edellisen kuvan asiakaslaitteiden luettelon kolmannelta riviltä. Probes-sarakkeessa näkyy laitteen tekemä kysely verkkoon `wifi-offices`.

#### Tehtävä 4: _What is the ESSID of the hidden AP (mac F0:9F:C2:6A:88:26)?_

Haettu piilotettu verkko näkyy aiemmissa kuvissa, mutta se ei lähetä verkon nimeä avoimesti, vaan nimenä näkyy `<length:  9>`. 

Ensimmäiseksi muokattiin sanalistaa `rockyou-top100000.txt` niin, että jokaisen sanan etuliitteeksi asetettiin `wifi-`, jotta noudatettaisiin harjoitusympäristön muiden verkkojen syntaksia. Tämä tapahtui komennolla: 

`cat ~/rockyou-top100000.txt | awk '{print "wifi-" $1}' > ~/wifi-rockyou.txt`. 

Tämän jälkeen wlan0mon-verkkokortti asetettiin kanavalle 11 ja selvitettiin mdk4-työkalun ja sanalistan avulla piilotettu verkko:

`iwconfig wlan0mon channel 11`  
`mdk4 wlan0mon p -t F0:9F:C2:6A:88:26 -f ~/wifi-rockyou.txt`  

- `p` - SSID Probing - lähettää tukiasemille kyselyitä ja tarkistaa vastauksen
- `-t F0:9F:C2:6A:88:26` - kohdetukiaseman BSSID eli MAC-osoite 
- `-f ~/wifi-rockyou.txt` - sanalistatiedoston polku

([Aircrack-ng 2021](https://github.com/aircrack-ng/mdk4/blob/master/README.md))

Löydetyn verkon ESSID oli `wifi-free`.

<img width="1302" height="308" alt="Screenshot 2026-11-30 023038" src="https://github.com/user-attachments/assets/81465150-9a35-4580-9656-50993d08df93" />
&nbsp;  

#### Tehtävä 5: _What is the flag in the hidden AP router behind default credentials?_

Viidennessä tehtävässä oli tarkoitus päästä kirjautumaan piilotetun verkon tukiasemalle.

Ensimmäiseksi luotiin tiedosto `free.conf`, minne laitettiin aiemmin selvitetyn verkon ESSID:

```
network={
	ssid="wifi-free"
	key_mgmt=NONE
	scan_ssid=1
}
```

Rivi `scan_ssid=1` vaaditaan, jotta voitaisiin löytää piilotettu verkko, mikä ei mainosta nimeään avoimesti.

Tämän jälkeen annettiin komento `wpa_supplicant -Dnl80211 -iwlan2 -c free.conf`

Kyseinen työkalu yhdistää wlan2-verkkokortin kautta langattomaan verkkoon, joka on määritetty aiemmin luodussa tiedostossa. Tämän lisäksi toisessa terminaali-ikkunassa tuli ajaa `dhclient wlan2 -v`, jotta laite saisi DHCP:n kautta IP-osoitteen. DHCP-viestien vastauksista pystyttiin näkemään, että yhdyskäytävän osoite oli `192.168.10.1`. Verkkoselaimessa otettiin yhteys kyseiseen osoitteeseen ja kirjautuminen tapahtui oletusarvoisella käyttäjätunnus-salasana yhdistelmällä `admin/admin`.

<img width="940" height="276" alt="Screenshot 2026-11-30 030027" src="https://github.com/user-attachments/assets/68da8f3a-45da-4246-9ae0-63478f75ad70" />
&nbsp;  


#### Tehtävä 6: _What is the flag on the AP router of the wifi-guest network?_

Kuudennessa tehtävässä tuli yhdistää `wifi-guest`-verkkoon ohittamalla niin kutsuttu _captive portal_ -sivu. 

Ensimmäiseksi tutkittiin kanavan 6 liikennettä, sillä aiemman perusteella tiedettiin `wifi-guest`-verkon toimivan kyseisellä kanavalla.

`sudo airodump-ng wlan0mon -w scan --manufacturer --wps -c6`  

<img width="1412" height="484" alt="Screenshot 2026-11-30 044409" src="https://github.com/user-attachments/assets/3969a56d-afc8-497f-a908-4022153541a2" />
&nbsp;  

Luotiin `open.conf`-tiedosto:

```
network={ 
	ssid="wifi-guest" 
	key_mgmt=NONE 
}
```

Samalla tavalla kuin aiemmin suoritettiin eri ikkunoissa komennot `wpa_supplicant -Dnl80211 -iwlan2 -c open.conf` ja `dhclient -v wlan2`. Verkon reitittimen osoitteeksi paljastui `192.168.10.1`, missä vastaan tuli verkon asiakaskirjautumisen portaali. Tavoitteena oli kuitenkin päästä itse tukiaseman kirjautumissivulle. Tämä oli mahdollista antamalla `macchanger`-työkalulla wlan2-rajapinnalle sellaisen laitteen MAC-osoite, jonka nähtiin olleen yhteydessä `wifi-guest`-verkkoon.

```
ip link set wlan2 down
macchanger -m b0:72:bf:44:b0:49 wlan2
ip link set wlan2 up
```
Kuvassa tilanne ennen ja jälkeen MAC-osoitteen vaihtamista:

<img width="1169" height="472" alt="portals" src="https://github.com/user-attachments/assets/c359f1a7-3b9c-479d-9b3a-187302f55b24" />
&nbsp;  

Verkon tiedettiin olevan salaamaton. Kirjautumiskredentiaalit oli mahdollista kaivaa esiin avaamalla aiemman skannauksen/monitoroinnin yhteydessä tallentunut tiedosto Wiresharkin avulla (`wireshark scan-05.cap`) ja tutkimalla verkossa liikkuneita HTTP-viestejä. Viestien joukosta löytyi verkkolaitteen tunnukset selkokielisinä:

<img width="554" height="110" alt="Screenshot 2026-11-30 045924" src="https://github.com/user-attachments/assets/c465e802-42c2-4ec1-890e-23dd4719db7f" />
&nbsp;  

### b) Mitä opin ja mikä yllätti? 

Harjoituksissa opin langattoman liikenteen kuuntelun perusteita, uusien komentorivityökalujen käyttöä sekä sen, miten työkalujen esille tuomien verkkojen ja laitteiden tietoja tulkitaan ja hyödynnetään. Ei ollut hirveän suuri yllätys, kuinka paljon tietoa ympäristön verkoista ja asiakaslaitteista paljastuu jo pelkällä skannaamisella ilman varsinaista verkkoon liittymistä, mutta uutena asiana tuli ainakin se miten helposti piilotetunkin verkon nimeä voidaan yrittää selvittää kohdistetuilla kyselyillä.

### c) Miten suhtautuminen WLANin turvallisuuteen muuttui? 

Näkisin niin, että harjoitusten jälkeen suhtautumiseni langattomien verkkojen turvallisuuteen muuttui entistä tarkkaavaisemmaksi. Ymmärrän nyt paremmin, ettei pelkkä verkon nimen piilottaminen ole välttämättä kovinkaan kummoinen suoja. Olen jo valmiiksi ollut varsin varovainen julkisten avoimien verkkojen käyttämisen suhteen, mutta varmastikin jatkossa kiinnitän vielä enemmän huomiota siihen, millaisiin verkkoihin yhdistän omat laitteeni. Myös laitteiden ja ohjelmistojen säännöllinen päivittäminen tuntuu entistä tärkeämmältä, sillä aiemmin asiaan on saattanut tulla suhtauduttua joskus jokseenkin välinpitämättömästi. 
 
Vielä näissä tehtävissä en ehtinyt tutkia tarkemmin salattuja verkkoja, mutta aion jatkaa Labin haasteiden kanssa kanssa paremmalla ajalla. 

&nbsp;  
Tekstin kirjoitusasua siistitty Gemini-kielimallin avulla, tarkempi malli ei yksilöitävissä (_Auto_). 

### Lähteet

Aircrack-ng: mdk4 2021. GitHub. Luettavissa: https://github.com/aircrack-ng/mdk4

Aircrack-ng 2010. Tutorial: Simple WEP Crack. Luettavissa: https://www.aircrack-ng.org/doku.php?id=simple_wep_crack

Iso-Anttila, Lari & Karvinen, Tero. 2026. Verkkoon tunkeutuminen ja tiedustelu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/

r4ulcl 2023. Walkthrough WiFiChallenge Lab v2.0. Luettavissa: https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/

