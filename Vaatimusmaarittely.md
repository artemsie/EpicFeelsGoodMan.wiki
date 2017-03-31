# Vaatimusmäärittely


### Johdatus

Tilaaja (Karo Saharinen) pyysi että hänelle suunniteltaisiin työkalu, jota käytettäisiin opinnäytetöiden arviointiin. Työkalun idea oli että se helpottaisi prosessia jolla töitä arvioidaan.

### Palvelukuvaus

Arviointityökalun ideana on että opinnäytetyön arviointi olisi mahdollisimman automatisoitua. Opiskelija liittää tyonsä ehdotuksen arviointityökaluun ja koulutusvastaava saa tiedon ehdotuksesta, jonka jälkeen hän voi hyväksyä työn. Koulutusvastaavan hyväksynnän jälkeen työ ohjataan ohjaajille, joista opiskelijalle määrätty pääsääntöinen ohjaaja työnskentelee opiskelijan kanssa työn lähes valmiiseen tilaan. Toinen määrätty ohjaaja saa tämän jälkeen työn luettavaksi ja antaa toisen näkökulman työhön. Viimeistelty työ liitetään arviointityökaluun ja kaikki arviointiin liittyvät henkilöt saavat viimeistellyn työn arvioitavaksi.


### Vaatimusmäärittelytyön tilaaja

Työn tilaajana toimi Karo Saharinen Lehtori, Senior Lecturer IT, Institute of Information Technology Teknologia, School of Technology


### Vaatimusmäärittelyn toimittaja

Toimittaja Arttu Siekkinen, Opiskelija, JAMK, kyberturvallisuus


## Asiakastarina

Opiskelija

Opiskelijalla on idea opinnäytetyön aiheeksi ja hän lähettää ehdotuksen koulutusvastaavalleen. Koulutusvastaava vastaa opiskelijalle että hänen työnsä aihe on tarpeeksi hyvä, jotta sitä voi lähteä jalostamaan eteenpäin. Opiskelijalle määrätään tämän jälkeen kaksi (2) ohjaajaa joiden kanssa hän työskentelee opinnäytetyön parissa. Ensimmäinen ohjaajista on niin sanottu pääsääntöinen ohjaaja, jonka kanssa opiskelija on huomattavasti enemmän tekemisissä. Toinen ohjaajista on toissijainen ohjaaja, jota oppilas tapaa vain muutaman kerran, mutta hän osallistuu ensisijaisen ohjaajan kanssa työn arviointiin. Opiskelija ryhtyy työstämään opinnäytetyötään pääsääntöisen ohjaajan kanssa. Opiskelija raataa niska limassa yöt ja päivät työnsä parissa ja kun hän viimein saa työnsä lähes valmiiseen tilaan, hän antaa sen toissijaisen ohjaajan luettavaksi. Ohjaaja hyväksyy työn ja se on valmis liitettäväksi arviointityökaluun. Opiskelija odottaa että koulutusvastaava ja vertaisarvioijat ovat saaneet työn luettua ja arvioitua jonka jälkeen hän saa arvosanan työstään.


## Profiilikuvaukset
[Profiilikuvaukset](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Profiilikuvaukset)

## Sidosryhmät

![Sidosryhmät](https://i.imgur.com/60CTQWj.png "sidosryhmät kuva")


## Asiakaspolku (Customer Journey)

![Asiakaspolku](http://i.imgur.com/1GsqyZl.png "asiakaspolku kuva")


## Touchpoint

![Touchpoint](http://i.imgur.com/l8DpsLW.png "touchpoint kuva")


## Use case

![Usecase](http://i.imgur.com/MGMX9PD.png "usecase kuva")


## Yleiset käyttötapaukset (General Use Cases)

[Palveluun kirjautuminen ja tunnistatuminen](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Kayttotapauskuvaus)

[Opinnäytetyön arviointi](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Kayttotapauskuvaus-2)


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
| [Ominaisuuskuvaus 1](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Ominaisuuskuvaus-1) | | |
| [Ominaisuuskuvaus 2](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Ominaisuuskuvaus-1) | | |
| [Ominaisuuskuvaus 3](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Ominaisuuskuvaus-1) | | |


## Testitapaukset

[Testitapauskuvaus 1](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Testitapaus-1)

[Testitapauskuvaus 2](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Testitapaus-2)

[Testitapauskuvaus 3](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Testitapaus-3)

[Testitapauskuvaus 4](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Testitapaus-4)

[Testitapauskuvaus 5](https://github.com/artemsie/EpicFeelsGoodMan/wiki/Testitapaus-5)