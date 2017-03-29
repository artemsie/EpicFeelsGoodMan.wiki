# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus


### Palvelukuvaus

Vaatimusmäärittely käsittää opinnäytetyön arviointiin käytettävän sähköisen työkalun vaatimukset. Työkalua käytetään JAMKin opinnäytetöiden arviontiin.


### Vaatimusmäärittelytyön tilaaja

Työn tilaajana toimi Karo Saharinen Lehtori, Senior Lecturer IT, Institute of Information Technology Teknologia, School of Technology


### Vaatimusmäärittelyn toimittaja

Toimittajana toimi Arttu Siekkinen, Opiskelija, JAMK, kyberturvallisuus


## Asiakastarina

Opiskelijan palautettua opinnäytetyö ja koulutusvastaavan hyväksyttyä tämä sivuston kautta, lähetetään kaikille arviointii osallistuville henkilökohtainen koodi, jolla pääsee arvioimaan työn.

Arvioija syöttää koodin koodikenttään ja pääsee käsiksi opinnäytetyöhön, sekä arviointiin. Arvioinnin voi halutessaan jättää kesken, koska tahansa ja palata uudelleen samaan pisteeseen.

Kun kaikki arvioinnit ovat valmistuneet saa koulutusvastaava tästä ilmoituksen ja valmistuneiden töiden numeroiden keskiarvot ja voi jatkaa tästä eteenpäin opiskelijan kanssa.


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Profiilikuvaukset)

## Sidosryhmäkuva (Stakeholder map)

![Sidosryhmät](https://i.imgur.com/60CTQWj.png "sidosryhmät kuva")

## Asiakaspolku (Customer Journey)




## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)


![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Työtä ei voi palauttaa tunnistautumatta | 
| REQ002 | Koulutusvastaavan tulee olla tunnistautunut | 
| REQ003 | Kielen vaihtaminen mahdollista | 
| REQ004 | Arviointi pitää pystyä tekemään pelkän puheen ja kuulon avulla | 
| REQ006 | Arvioijan täytyy saada ilmoitus, kun arviointi on valmis | 
| REQ007 | Mahdollisen käyttäjätunnuksen salasana täytyy pystyä palauttamaan sähköpostitse |
| REQ008 | Arvioijan ei ole välttämätöntä kirjautua sisään arvioidakseen työn |
| REQ009 | Puhetunniste ja ääneen luku |
| REQ009 | Arviointi pitää pystyä suorittamaan kirjautumatta palveluun |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQS001 | Täytyy toimia alle 200ms pingillä | 
| REQS002 | Täytyy toimi myös vanhemmilla tietokoneilla |

### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQL001 | Opiskelijan ja KV:n täytyy tunnistaututa JAMK:n tunnuksen kautta palveluun | 
| REQL002 | Muu tunnistautuminen varmennettava sähköpostin kautta | 
| REQL003 | Jos arviointi tehdään ilman kirjautumista, täytyy käyttää KV:lta saatua koodia ja palauttaa KV:lle koodi valmiista arvioinnista | 
| REQL004 | Arviointia ei voi suorittaa tunnin sisään arvioinnin aloituksesta |


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQTT001 | Kaikki data täytyy olla kahdella erillisellä fyysisellä serverillä | 
| REQTT002 | Lopullinen tallennus arvioinnin jälkeen tehtävä JAMK:n verkosta | 
| REQTT003 | Täytyy käyttää salattua yhteyttä | 
| REQTT004 | Backuppeja X-aikavälillä | 


### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQK001 | Selkeä, yksinkertainen toteutus | 
| REQK002 | No ads! | 



## Palvelu MockUp-prototyyppi



![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

