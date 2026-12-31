# WristFishing-sovelluksen tietosuojakäytäntö

**Voimaantulopäivä:** 31. joulukuuta 2026

**Päivitetty viimeksi:** 31. joulukuuta 2026

## Lyhyesti

WristFishing ei kerää eikä lähetä tietojasi. Se on Apple Watch -peli, jossa ei ole omaa
verkkoyhteyskoodia: ei palvelinta, ei tiliä, ei analytiikkaa, ei mainontaa, ei seurantaa
eikä kolmansien osapuolten SDK:ta. Saaliisi ja asetuksesi tallennetaan kelloosi, ja ne
pysyvät siellä. Sovellus voi lukea kellosi liiketunnistimia, jotta ranteen heilautus
heittää siiman; tämä lukeminen tapahtuu kellossa, eikä tietoja lähetetä koskaan
minnekään. Sovellus on Applen myymä maksullinen lataus, eikä sen sisällä ole mitään
ostettavaa. Verkkosivut, joille se linkittää, ovat tämä tietosuojakäytäntö ja tukisivu,
ja ne avautuvat vain, jos napautat niitä.

## Keitä olemme

WristFishing-sovelluksen (”sovellus”) kehittäjä on **IVAN CAYABYAB** (”me”, ”meitä”).

Jos sinulla on kysyttävää tästä käytännöstä tai yksityisyydestäsi, ota yhteyttä
osoitteeseen **ivnsjdev@gmail.com**.

## Mitä WristFishing tallentaa ja minne

Edistymisesi säilyttämiseksi WristFishing tallentaa seuraavat tiedot sovelluksen omaan
tallennustilaan kellossasi. Emme koskaan saa mitään niistä.

| Mitä WristFishing tallentaa | Ensisijainen tallennuspaikka | Lähetetäänkö meille automaattisesti? |
| --- | --- | --- |
| Akvaariosi — jokaisesta pyydetystä kalalajista: lukumäärä, suurin koko sekä ensimmäisen saaliin päivämäärä ja kellonaika | Kellossasi | Ei |
| Yhteissummasi — saaliiden määrä, kalastuskertojen määrä ja paras Timed-pistemääräsi | Kellossasi | Ei |
| Asetuksesi — Sound, Haptics, Controls, Sensitivity, Twist to reel ja se, oletko nähnyt opastuksen | Kellossasi | Ei |
| Kalibrointi — yksi luku: kuinka paljon ranteesi liikkui, kun pidit sitä paikallaan | Kellossasi | Ei |

Luettelo on täydellinen. Jos sovellus joskus toteaa, että tallennettua edistymistäsi ei
voi lukea, se siirtää kyseisen tiedoston sivuun kellossasi eikä kirjoita sen päälle.
Sinusta ei ole profiilia, tunnistetta eikä käyttölokia. Emme kerää, myy, vuokraa emmekä
jaa mitään näistä. Laitteen varmuuskopioita hallitsee käyttöjärjestelmä, eikä
WristFishing käynnistä niitä.

## Liiketunnistimet

Kun **Controls**-asetuksena on **Wrist + Crown**, WristFishing lukee kellosi
liiketunnistimia (kierto, kallistus ja liike) vain näihin tarkoituksiin:

- ranteen heilautuksen havaitseminen, kun olet valmis heittämään
- ranteen noston havaitseminen, kun kala nappaa
- ranteen kierron mittaaminen kelauksen aikana, jos **Twist to reel** on päällä
- kalibrointi, kun pidät rannettasi paikallaan

Lukemat käytetään heti ja hylätään. Niitä ei kirjata, tallenneta eikä lähetetä. Ainoa
säilytettävä asia on yllä olevan taulukon kalibrointiluku. Tunnistimet pysäytetään, kun
peli on tauolla ja kun mitään elettä ei odoteta.

Kun **Controls**-asetuksena on **Crown + touch**, peli ei lue liiketunnistimia.

WristFishing ei lue terveys-, kunto- eikä treenitietoja, eikä se laske askelia tai
seuraa aktiivisuuttasi.

## Practice-tila

**Practice**-tilassa pyydettyjä kaloja ei tallenneta. Ne eivät näy akvaariossasi eivätkä
kerry yhteissummiisi.

## Ei tiliä, ei sisäänkirjautumista, ei pilveä

WristFishingissä ei ole käyttäjätilejä, eikä siinä ole mitään, mihin rekisteröityä. Se
ei pyydä sähköpostiosoitetta, puhelinnumeroa, syntymäaikaa eikä muita tilin
tunnistetietoja. Se ei käytä iCloudia, CloudKitiä eikä mitään muuta omaa
synkronointipalvelua, joten akvaariosi ei siirry laitteiden välillä. Se on itsenäinen
kellosovellus ilman iPhone-kumppanisovellusta. Käyttöjärjestelmän tekemä laitteen
varmuuskopio voi sisältää WristFishingin tietoja, jos olet päättänyt varmuuskopioida
laitteen.

## Käyttöoikeudet

WristFishing ei näytä **yhtään käyttöoikeuspyyntöä**. Se ei käytä kameraa,
kuvakirjastoa, mikrofonia, sijaintia, yhteystietoja, kalenteria, terveys- tai
treenitietoja, ilmoituksia eikä Siriä. Edellä kuvatut liikelukemat ovat ainoat
tunnistintiedot, joita se käyttää.

## Ostokset

WristFishing on **maksullinen lataus**: maksat App Storessa näkyvän hinnan kerran, ennen
kuin sovellus asennetaan. Sovelluksen sisäisiä ostoja, tilausta, kokeilujaksoa tai
mainontaa ei ole, eikä mikään uusiudu tai veloitu myöhemmin.

Apple käsittelee ostoksen kokonaan App Storen kautta. Sovelluksessa itsessään ei ole
ostokoodia. Emme koskaan saa Apple-tilisi tunnuksia, maksutietoja, kortin numeroa tai
laskutusosoitetta, emmekä ylläpidä ostopalvelinta. Applen suorittamaa käsittelyä koskee
sen ilmoitus
[App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/).
Sovelluksen käyttöä säätelee Applen
[Standard End User License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)
ja App Store -ostosta
[Apple Media Services Terms and Conditions](https://www.apple.com/legal/internet-services/itunes/).

## Satunnaiset saaliit eivät ole uhkapelaamista

Se, mikä kala nappaa, ja sen koko arvotaan satunnaisesti kellossasi. Rahaa, valuuttaa
tai esineitä ei koskaan panosteta, mitään ei voi ostaa, eikä millään ole rahallista
arvoa.

## Tukiviestintä

Jos lähetät meille sähköpostia tukea varten, saamme sähköpostiosoitteesi, viestisi sekä
mahdolliset laite- ja sovellusversiotiedot, näyttökuvat tai muut tiedot, jotka päätät
liittää mukaan. Käytämme niitä vain vastaamiseen, ongelman selvittämiseen ja
WristFishingin parantamiseen. Älä lähetä tietoja, joita pyyntösi ei edellytä.

Kun GDPR tai Yhdistyneen kuningaskunnan GDPR soveltuu, käsittelemme tukipostia sillä
perusteella, että meillä on oikeutettu etu vastata meille kirjoittaville ihmisille ja
korjata heidän ilmoittamansa ongelmat.

Tukisähköposti on vapaaehtoinen ja tapahtuu WristFishingin ulkopuolella. Sitä
käsittelevät sähköpostipalveluntarjoajasi ja Google, joka ylläpitää
tukipostilaatikkoamme,
[Googlen tietosuojakäytännön](https://policies.google.com/privacy) mukaisesti. Googlen
sähköpostipalvelimet sijaitsevat Yhdysvalloissa, joten meille lähettämäsi tukiviesti
käsitellään siellä. Säilytämme tukiviestejä enintään 24 kuukautta ja pidempään vain, jos
lakisääteinen, turvallisuuteen liittyvä tai kirjanpitoa koskeva velvoite sitä
edellyttää. Voit pyytää meitä poistamaan tukikirjeenvaihtosi lähettämällä sähköpostia
alla olevaan osoitteeseen.

## Ulkoiset linkit

WristFishing linkittää tähän tietosuojakäytäntöön ja tukisivulleen kohdasta **Settings →
About**. Kumpikin osoite näkyy siellä myös tekstinä, joten voit kirjoittaa sen toisella
laitteella. Sivut tarjoaa GitHub Pages, joka käsittelee käynnin
[GitHubin tietosuojalausunnon](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
mukaisesti. WristFishing ei lisää näihin linkkeihin mitään sinun tai sovelluskopiosi
tunnistetta.

## Mitä EMME tee

Selvyyden vuoksi: WristFishing **ei**:

- lähetä saaliitasi, pisteitäsi, asetuksiasi, liikelukemia tai mitään muuta minnekään —
  siinä ei ole omaa verkkoyhteyskoodia
- käytä analytiikka-, kaatumisraportointi- tai telemetriapalveluita
- sisällä mainontaa tai mainostunnisteita
- seuraa sinua sovellusten tai verkkosivustojen välillä eikä jaa tietoja
  datanvälittäjille
- luo käyttäjätilejä eikä vaadi sähköpostiosoitetta, puhelinnumeroa tai kirjautumista
- synkronoi iCloudin tai minkään muun oman pilvipalvelun kautta
- lue kameraasi, kuviasi, mikrofoniasi, yhteystietojasi, sijaintiasi, kalenteriasi tai
  terveystietojasi
- käytä tietojasi koneoppimismallien kouluttamiseen
- sisällä kolmansien osapuolten SDK:ta

WristFishingin App Store -tietosuojamerkintä vastaa tätä: **Data Not Collected (tietoja
ei kerätä)**.

## Tietojen säilyttäminen ja poistaminen

WristFishing säilyttää tietosi, kunnes poistat ne.

- **Akvaariosi ja ennätyksesi:** valitse **Settings → Reset progress** ja sitten
  **Erase**. Tämä poistaa kalat, yhteissummat ja parhaan pistemäärän. Asetuksesi
  säilyvät.
- **Kaikki:** poista sovellus kellostasi. Tämä poistaa sovelluksen tiedot, mukaan lukien
  asetuksesi ja mahdollisen lukukelvottomana sivuun siirretyn tiedoston.

Palvelimella ei ole kopiota missään. Laitteen varmuuskopioita hallitsette erikseen sinä
ja Apple, ja ne voivat edelleen sisältää sovelluksen tietoja; Apple kertoo, miten voit
[hallita iCloud-varmuuskopioita](https://support.apple.com/en-us/108922).

Tukisähköpostit ovat erillään sovelluksen tiedoista. Voit pyytää tukikirjeenvaihdon
poistamista edellä kuvatulla tavalla, lukuun ottamatta tietoja, jotka meidän on
säilytettävä lakisääteisistä, turvallisuuteen tai kirjanpitoon liittyvistä syistä.

## Oikeutesi

Asuinpaikastasi riippuen sinulla voi olla GDPR:n, Yhdistyneen kuningaskunnan GDPR:n,
CCPA/CPRA:n tai vastaavien lakien mukaisia oikeuksia — mukaan lukien oikeus tarkastaa,
oikaista, viedä tai poistaa henkilötietosi sekä oikeus olla joutumatta syrjinnän
kohteeksi niiden käyttämisen vuoksi.

WristFishingin sisäisten tietojen osalta käytät näitä oikeuksia suoraan: tietosi ovat
sovelluksen tallennustilassa kellossasi, näet akvaariosi sovelluksessa ja voit tyhjentää
sen, ja sovelluksen poistaminen poistaa sen. Meillä ei ole kopiota, jonka voisimme
puolestasi toimittaa, muuttaa tai poistaa. Meille lähettämäsi tukikirjeenvaihdon osalta
voit ottaa meihin yhteyttä ja pyytää pääsyä tietoihin, niiden oikaisua tai poistamista.
Emme myy emmekä jaa henkilötietoja mainontaa varten, emmekä ole koskaan tehneet niin.

Jos katsot, ettemme ole täyttäneet velvollisuuksiamme, voit ottaa meihin yhteyttä yllä
olevaan osoitteeseen, ja sinulla on oikeus tehdä valitus paikalliselle
tietosuojaviranomaiselle.

## Lapset

WristFishing on suurelle yleisölle suunnattu peli, ei lapsille suunnattu peli. Sovellus
ei tietoisesti kerää henkilötietoja keneltäkään, mukaan lukien alle 13-vuotiaat lapset
(tai heidän maansa vastaavaa vähimmäisikää nuoremmat) — se ei kerää niitä keneltäkään.
Siinä ei ole chatia, jakamista, sosiaalisia ominaisuuksia, sovelluksen sisäisiä ostoja
eikä mainontaa, joiden kautta lapsen voisi tavoittaa. Vanhemman tai huoltajan tulee
lähettää mahdollinen tukisähköposti lapsen puolesta.

## Muutokset tähän käytäntöön

Jos tämä käytäntö muuttuu, päivitämme tämän sivun ja muutamme yllä olevaa ”Päivitetty
viimeksi” -päivämäärää. Olennaiset muutokset mainitaan myös sovelluksen
julkaisutiedoissa.

## Yhteystiedot

Kysymykset, huolenaiheet tai pyynnöt:

**ivnsjdev@gmail.com**
