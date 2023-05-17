## Inframodel päivittyy versioon 4.1

Inframodel (IM) versio 4.1 tulee korvaamaan edeltävän version (IM 4.0.4), joka on julkaistu vuonna 2020.

IM4.1 versiopäivityksellä korjataan virheitä ja rikastetaan tiedonsiirron käyttötapauksia. Lisäksi päivityksessä uudistetaan Inframodel kehityksen ja ylläpidon alusta (Github) sekä laadittiin prosessi ja ohjeistus ylläpitoon.

Päivitys ja kehitystyö on tehty RYTV kehitysprojektissa vuosien 2022 - 2023 aikana ja työssä ovat olleet mukana Sitowise, Arkance systems Finland, JHY Consulting sekä Novatron.

**Projektiryhmä:**

- Juuso Virtanen, Sitowise (PP)
- Juha Liukas, Sitowise (kommentoija)
- Juha Hyvärinen, JHY Consulting
- Jani Laukkanen, Arkance Systems Finland
- Mikko Vesanen, Novatron
- Jari Kainuvaara, Novatron

Projektin lähtötietoina toimi buildingSMART Finlandin vuosien 2018 - 2022 työpajojen muistiot, sähköpostiviestit, inframallintamisen ideaseinä sekä Inframallintamisen kehittäämisen projektien (2019, 2020, 2022) muistiot, työpajat sekä selvitykset. Lisäksi lähtötietojen keräämisen yhteydessä pidettiin alalle yksi avoin työpaja, jossa kehitystarpeiden luokittelua sekä uusia kehitysideoita kerättiin alalta.

Inframodel 4.1 julkaisu tapahtuu vuoden 2023 aikana. 

Julkaisuprosessi käynnistyy julkaisemalla aineisto alalle kommentoitavaksi ja tutustuttavaksi, jonka jälkeen Inframodel4.1 aineistot hyväksytään RYTV toimikunnassa. Hyväksynnän jälkeen IM4.1 julkaistaan RYTV toimikunnan ja/tai Rakennustietomallin osoittamalle verkkosivulle. 

## Inframodel 4.1 pähkinänkuoressa:

**Teknologia, prosessi ja ohjeistukset**

- Siirtyminen dokumenttipohjaisen skeeman, dokumentaation ja ohjeen hallinnasta ja ylläpidosta ohjelmalliseen sekä osin automatisoituun hallinta- ja ylläpitoalustaan (Github)
- ylläpitoalustaan sidottu työnkulku palautteiden, kehitysideoiden ja ylläpitoprosessin hallitsemiseen ja seurantaan.
- Inframodel versionumeroinnin vakiointi ja ohjeistaminen
- Ylläpito- ja kehitysprosessin määrittäminen
- Ohjeen uudelleenjäsentely ja sisällyttäminen ylläpito- ja kehitysprosessiin

**Tärkeimmät muutokset ja laajennokset Inframodel 4.1 versiossa**

- Vapaamuotoiset ominaisuustiedot – Mahdollistavat entistä laajemman kohdekohtaisen ominaisuustiedon siirtämisen standardin avulla
- Metadatan laajempi hyödyntäminen – esim. Tiedostokohtaisesti voidaan osoittaa kuka on tiedon omistaja
- Määrätiedot - Pintojen ja aluerajojen mukana voidaan kuljettaa tietoa pinta-alasta ja tilavuustiedosta
- Kaapelitiedon välittäminen selkeämpää – Kaapelitiedot siirtyvät skeemassa pipenetwork elementin alle 
- Putkille ja kaivoille lisätty ominaisuustietoja – Kaivon pohjanpaksuus - Putken lujuusluokka
- Liikennemerkkitietojen siirtäminen – Mahdollista siirtää liikennemerkkien, pylväiden ja jalustan tietoja
- Kaiteet ja aidat – Pylväsväli lisätty ominaisuustietoihin
- Name attribuutit uniikeiksi – Määritellään name-attribuutit tiedostokohtaisesti uniikeiksi
- Turvarajat ja varoalueet - Muutos mahdollistaa tilavaraus- ja turvaetäisyystiedon siirtämisen
- Aluemaiselle tiedolle ominaisuudeksi pinta-ala – Mahdollistaa pinta-ala tiedon myös aluerajauksille

## Luovutusmateriaali ja projektin luovutus

Ehdotamme seuraavaa: 

- Alalle julkaistaan käyttöön uusi versio Inframodel tiedonsiirtostandardista (skeema ja dokumentaatio - versio 4.1).
- Kyseisen standardin ylläpito- ja kehitystyö tehdään jatkossa Github alustalla, jonne skeema, dokumentaatio, ohjeistus sekä prosessi on toteutettu. (Github alustalla toimiva dokumenttiautomaatio mahdollistaa tulevaisuudessa esim. IFC standardin kehityksen ja ylläpidon, käyttöohjeen ylläpidon, nimikkeistöjen tai käyttöohjeiden kehityksen ja ylläpidon.
- Luovutamme buildingSMART Finlandin Github tilille admin oikeudet Rakennustietomalli Oy.lle.
- Ylläpito- ja kehitysprosessi otetaan käyttöön Inframodel ylläpito- ja kehitystyössä. Kehitysprosessia voidaan soveltaa jatkossa myös muuhun vakiointityöhön.
- Ylläpito- ja kehitysprosessissa kuvattu jatkuva ylläpitotyö käynnistetään RYTV rahoitteisena, osana jatkuvaa vakiointityötä. Jatkuvaa kehitys- ja ylläpitotyötä on mm. käyttöohjeen ylläpito ja kehitys, Skeemadokumentaation pienet korjaukset, kehitysideoiden ja palautteiden kerääminen ja käsittely sekä mahdollisten laajempien kehitysprojektien projektiehdotusten ja suunnitelmien laatiminen erikseen sovittaessa.
- Palautekanavan perustaminen osaksi ohjeiden, vaatimusten ja standardien kehitystä ja ylläpitoa. (Inframodel standardiin liittyvä palaute ja kehitysideat voidaan kerätä suoraan Githubiin ns. "tiketteinä", jotka voidaan sitoa toimenpiteisiin, muutoksiin ja joita palautteen antaja voi itse seurata työn edetessä. Palautetikettien seuraaminen ja koordinointi tapahtuu Githubin omalla Kanban taululla. 
- RYTV yhteinen palautekanava, eli keskitetty mekanismi palautteiden, ideoiden ja kysymysten esittämiseen tulisi perustaa mahdollisimman pian ja palautekäsittelyn tulee olla jatkuvaa ja katkeamatonta.

**Luovutettava materiaali**

- Saate
- IM 4.1 Skeema ja Dokumentaatio
- Uudistettu käyttöohje
- Ylläpito- ja kehitysprosessin kuvaus
- Palautteen, kehitysideoiden ja tukikysymysten esimerkkilomakkeet


17.5.2023 
Projektiryhmän puolesta 
Jari Kainuvaara, Novatron

