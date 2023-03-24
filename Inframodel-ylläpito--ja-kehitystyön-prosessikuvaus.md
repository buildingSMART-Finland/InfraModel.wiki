**Versiohistoria**

2023-03-24 Jari Kainuvaara - Lisätty proessikuvaus Github wikiin

## Johdanto

Dokumentti kuvaa Inframodel tiedonsiirtoformaatin ylläpito- ja kehitystyön prosessin. Ylläpito- ja kehitystyön prosessi vakioi tapaa ylläpitää, kehittää ja tukea loppukäyttäjiä Inframodel tiedonsiirtoon liittyen.

## Soveltamisala

Prosessia noudatetaan buildingSMART Finland Infratoimialan tiedonsiirroformaatin ylläpito-, tuki- ja kehitystyössä. 

Prosessi käsittää Inframodeliin liittyvän palautteen keräämisen ja käsittelyn, ylläpitotyön sekä kehittämisen, Q&A tuen, tiedottamisen ja yhteistyön yhdessä bSF ja RYTV organisaatioiden kanssa. 

Prosessia voidaan hyödyntää ja soveltaa muussakin, kuin inframodelia käsittävässä vakiointityössä.

## Referenssit

Inframodel tiedonsiirtoformaatin ylläpito- ja kehitystyön prosessi liittyy RYTV-hankeohjelman projektin kulku aloituksesta julkaisuksi julkaisuun. 

Linkki julkaisuun: [https://buildingsmart.fi/en_GB/blog/rytv-project-program-9/rytv-hankeohjelman-projektin-kulku-aloituksesta-julkaisuksi-418](https://buildingsmart.fi/en_GB/blog/rytv-project-program-9/rytv-hankeohjelman-projektin-kulku-aloituksesta-julkaisuksi-418)

![projektin kulku](https://user-images.githubusercontent.com/122269349/227489208-76506c3d-fa70-460f-a359-ea3c7e26597f.png)

*Kuva. Projektin kulku aloitteesta julkaisuksi*

<img width="860" alt="laadunvarmistus" src="https://user-images.githubusercontent.com/122269349/227489242-6055fb81-50d4-4d6a-9952-b340d9801f9b.png">

*Kuva. Laadunvarmistus RYTV-hankeohjelman projekteissa*

## Prosessin tarkoitus
	
### Toimijat

- Loppukäyttäjä - Käyttäjä = Helppo ja selkeä elämä
- Tekninen ylläpitoryhmä - Ylläpito = Jatkuva tekninen ylläpitotyö, tuki ja oikaisut
- RYTV projekti - Projektitiimi = Suunnitelmallinen vakiointityö
- RYTV päätoimikunta - Hyväksyjä = Ohjaus ja alan hyväksyntä julkaisuille
- RYTV tekninen toimikunta - Hyväksyjä = Tekninen validointi ja hyväksyntä
- Projektitoimisti - Tuki ja koordinointi = Projektin tuki, viestintä, koordinointi
- bSF toimialat - Koordinointi ja palaute = Q&A ja alan tarpeiden kerääminen

![RYTVorganisaatio](https://user-images.githubusercontent.com/122269349/227488530-8d30264c-1d62-4f6e-8fd5-5a634797f40c.png)

*Kuva. RYTV organisaatiokaavio*

### Toimintatavat

Prosessissa noudatetaan tätä prosessikuvausta, RYTV toimintaohjeita sekä näin toimimme julkaisua.
Jatkuvasta teknisestä ylläpitotyöstä vastaa ryhmä, joka vastaa alustan ylläpidosta, palautteiden ja kysymysten käsittelystä sekä Q&A palvelusta. Tekninen ylläpitoryhmä ylläpitää Githubia ja kehityslistaa, johon kootaan ilmenneitä lisäyksiä tai uudistuksia. Kun listalla on riittävästi selkeitä kehitystehtäviä, laatii Tekninen ryhmä RYTV projektialoitteen, joka etenee oman prosessikuvauksen mukaisesti projektiksi. 

Tekninen ylläpitoryhmä toimii kehitysprojektissa projektin tukena Github alustaan liittyvissä asioissa. Tarvittaessa tekninen ylläpitoryhmä osallistuu erillisestä tilauksesta projektiin tekijän tai kommentoijan roolissa.
Tekninen ylläpitoryhmä voi tehdä Inframodel versiopäivityksiä vain oikaisutapauksissa (esim. IM 4.1.0 → IM 4.1.1), muu päivitystyö vaatii RYTV projektimallin ja hyväksyntäketjun noudattamista.

#### Inframodel versionumerointi

Inframodelin versionumerointi noudattaa kaavaa, jossa on kolme numeroa pisteillä erotettuna. Esim. 

*Inframodel 4.1.0 → 4.1.1, Inframodel 4.1.1 → 4.2.0 tai Inframodel 4.2.0 → 5.0.0*

Alla kuvattu numerointilogiikka:

- IM 4.1.1 (corrigendum = oikaisu) - ei skeemamuutoksia, päivityksiä vain dokumentaatioon 
- IM 4.2.0 (addition = lisäys) - skeemamuutokset taaksepäin yhteeensopivia
- IM 5.0.0 (edition = uudistus) - ei-yhteensopivat skeemamuutokset mahdollisia

### Teknologia
	
Q&A-, ylläpito ja kehitysalustana toimii Github, josta ohjeet, standardit ja muut sovitut asiat julkaistaan alan vapaaasti käytettäväksi buildingSMART Finland ja RYTV verkkosivustoille.

Github on alusta, johon on avoin pääsy katsomaan ja seuraamaan työtä. Editointi ja ylläpito oikeudet rajataan jatkuvan teknisen ylläpitotyön tekijöille jonka avulla varmistetaan ja estetään väärinkäyttö.

Github mahdollistaa standardin kehitys- ja ylläpitotoimet sekä varmistaa reaaliaikaisesti muutosten ja korjausten seurannan, historiatiedon, releasenotet jne.

Kehitys ja ylläpitoalustaan sisältyy Q&A osio, joka muodostaa käyttöohjeen. Ohjeistus täydentyy jatkuvasti ja jatkuva tekninen ylläpitoryhmä luokittelee mm. palauteportaalin, työpajojen tai kyselyiden perusteella kerättävän palautteen, kysymykset ja kehitysideat, jotka syötetään Githubiin.

Q&A osio tulee täydentymään annettavan palautteen ja kysymysten vastausten myötä. Näin ollen Q&A ja ohjeistusasiat irroitetaan standardin kehitysprojekteista omaksi jatkuvaksi työksi, joka varmistaa ajantasaisen ja alaa palvelevan tuki- ja ohjesivuston.

Github alustalta julkaistaan Q&A artikkeleita, standardin oikasuversioita sekä lisäyksiä ja uudistuksia.

## Prosessin kulku

Prosessi lähtee liikkeelle loppukäyttäjistä, alan tarpeista ja näihin liittyvistä julkaisuista sekä viestinnästä. Prosessin osana otetaan käyttöön koordinoitu palauteportaali, jonka kautta alan toimijat ns. loppukäyttäjät voivat esittää kysymyksiä, antaa kehitysideoita tai laatia virheraportin. Edellämainittuja asioita kerätään myös mahdollisilla kyselyillä sekä buildingSMART Finland kehitys- ja standardointiryhmien työpajoista. Yhtenä tietolähteenä toimii myös buildingSMART International ja prosessissa seurataan tarkasti kansainvälistä standardien kehittymistä sekä standardointitarpeita.

Annettu palaute käsitellään ja luokitellaan kysymyksiin, kehitysideoihin ja virheraportteihin jonka jälkeen palautteet määritellään tarkemmin ja viedään Github alustalle. Q&A- ylläpito- ja kehitysalusta (Github) toimii ylläpidettävän ja julkaistavan tiedon ytimenä.

Palautteen käsittelystä sekä Inframodel ylläpidosta vastaa jatkuva tekninen ylläpitotyöryhmä.

Riippuen luokittelusta, prosessi jakautuu kolmeen osaan:

### 1. Q&A – kysymys tai kehitysidea

**Julkaisutiheys:** Julkaisu tehdään aina kun uusi ohjeistus tai Q&A artikkeli on laadittu.

Kysymyksiä ovat esimerkiksi tarkentavat ohjeistukset tai esimerkit standardin käytöstä erilaisissa käyttötapauksissa. Kysymyksiin vastataan Q&A artikkelilla ja/tai viestinnällä bSF verkostossa. Q&A artikkelit kulkevat irrallaan kehitysprojekteista ja tällä pyritään varmistamaan näiden jatkuva päivittyvyys ja ajantasaisuus. Q&A artikkeleiden laatimisesta vastaa jatkuva tekninen ylläpitotyöryhmä.

Kehitysideat käsitellään tapauskohtaisesti ja viedään Github alustalle. Mikäli kehitysidea vaatii standardiin lisäyksiä tai uudistuksia, noudatetaan prosessia joka on kuvattu kohdassa Lisäys tai uudistus.

### 2. Dokumentaation oikaisu tai korjaus

**Julkaisutiheys:** Julkaisu tehdään enintään neljä kertaa vuodessa, kerran vuosineljänneksen aikana (Q1-Q4). Julkaistava oikaisu tai korjaus esitellään bSF infra toimialan standardointiryhmälle ennen julkaisua.

Dokumentaation oikaisuja tai korjauksia ovat dokumentaation kirjoitusvirheet, virheet kuvissa tai esimerkeissä. Dokumentaation oikaisu tai korjaus kuvataan inframodelin versioinnissa viimeisellä numerolla. (4.1.1 (corrigendum = oikaisu) - ei skeemamuutoksia, päivityksiä vain dokumentaatioon ). 

Dokumentaation korjaukset voidaan tehdä ilman varsinaista projektia ns. tukityönä. Tällä tavoin varmistetaan mahdollisimman virheetön ja ajantasainen dokumentaatio. Dokumentaation oikaisua voi olla myös tukisivuston korjaukset.

### 3. Lisäys tai uudistus

**Julkaisutiheys:** Julkaisu tehdään enintään kerran vuodessa RYTV-Projektien tuotoksena. Lisäyksen tai uudistuksen projekti noudattaa aina RYTV-projektimallia ja hyväksyntä tapahtuu RYTV toimintatapojen mukaan.

Lisäys tai uudistus on korjausta laajempi toimenpide, jossa standardiin joko lisätään uusioa toimintoja tai tehdään laajempi uudistus. Lisäykset tai uudistukset kuvataan inframodelin versioinnissa kahdella ensimmäisellä numerolla. (4.2.0 (addition = lisäys) - skeemamuutokset taaksepäin yhteeensopivia tai 5.0.0 (edition = uudistus) - ei-yhteensopivat skeemamuutokset mahdollisia).

Lisäykset tai uudistukset tehdään RYTV projektina, jonka käynnistämisessä noudatetaan RYTV projektin ohjeistuksia ja säännöksiä. Käynnistyvän projektin osana toimii ohjaavana ja tukevana ryhmänä myös jatkuvan teknisen ylläpitotyön ryhmä. Projekti laatii kandidaattistandardin joka hyväksynnän jälkeen julkaistaan alan käyttöön.

## Liitteet
![IM standardization process REV2](https://user-images.githubusercontent.com/122269349/227475597-77b087ab-93fd-452c-b816-3f439448ab56.png)

*Kuva. Prosessikartta*