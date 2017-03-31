## Kesken jäänyt arviointi ja sen jatkaminen

### Testitapaus ID: TTID001

* Testitapauksen suunnittelija: Arttu Siekkinen

* Testitapauksen hyväksyjä: Arttu Siekkinen

* Luonti päivämäärä: 27.03.2017

### Päivityshistoria

* Versio 0.1 - 28.03.2017 - Arttu Siekkinen - Testitapaus luotu

### Testitapauksen kuvaus

Opinnäytetyön arvionti arviointityökalussa jätetään kesken ja sitä yritetään jatkaa myöhemmin.

### Alkutilanne

Arviontityökalu on toiminnassa ja arvioitava opinnäytetyö on palautettuna järjestelmään. Käyttäjällä on tarvittavat oikeudet opinnäytetyön arviointiin.

### Testiaskeleet

1. Arviointiyökalun avaaminen
2. Arviointiin siirtyminen työkalussa
3. Aloitetaan arviointi
4. Suljetaan työkalu oikein
5. Palataan työkalun käyttöön ja tarkistetaan että arvionti jatkuu kohdasta johon jäätiin
6. Suljetaan työkalu väärin alt+f4
7. Palataan työkalun käyttöön ja tarkistetaan että arvionti jatkuu kohdasta johon jäätiin
8. Sammutetaan pääte virtakytkimestä
9. Palataan työkalun käyttöön ja tarkistetaan että arvionti jatkuu kohdasta johon jäätiin

### Huomioitavaa testin aikana

* Huomoitavaa on että testi jatkuu juuri siitä kohdasta johon edellisellä kerralla jäätiin.
* Huomioitavaa on että testi on sama jonka arviointi aikaisemmin jätettiin kesken

### Lopputilanne

Palattaessa työkalun käyttöön sulkemisen jälkeen arvionti jatkuu kohdasta johon ennen sulkemista jäätiin.

### Testin tulos: #### Pass

* Arviointityökalu jatkaa arviointia siitä kohdasta johon edellisellä kerralla jäätiin