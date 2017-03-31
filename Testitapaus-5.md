## Unohtunut salasana

### Testitapaus ID: TTID005

* Testitapauksen suunnittelija: Arttu Siekkinen

* Testitapauksen hyväksyjä: Arttu Siekkinen

* Luonti päivämäärä: 27.03.2017

### Päivityshistoria

* Versio 0.1 - 28.03.2017 - Arttu Siekkinen - Testitapaus luotu

### Testitapauksen kuvaus

Käyttäjä on hukannut/unohtanut salasanansa ja ei pääse kirjautumaan työkaluun.

### Lähde testille

* ETVAAT003K

### Alkuilanne

Käyttäjällä tulee olla luotuna käyttäjätunnus työkaluun ja toimiva sähköpostiosoite johon hänellä on pääsy.

### Testiaskeleet

1. Avataan työkalu
2. Painetaan salasanan palautus painiketta käyttöliittymästä
3. Syötetään sähköpostiosoite johon salasana palautetaan
4. Painetaan linkkiä sähköpostista joka palauttaa salasanan
5. Valitaan uusi salasana
6. Kirjaudutaan uudella salasanalla työkaluun

### Testin lopputilanne

Salasanan palautus onnistui ja käyttäjä pääsi kirjautumaan sisään työkaluun vaikka hänellä ei aloittaessa ollut salasanaa.

### Huomioitavaa testin aikana

* Huomioitavaa on että salasana syötetään oikein
* Huomioitavaa on uusi salasana on helpommin muistettavissa

### Testin tulos: Pass

* Käyttäjä sai salanansa palautettua ja pääsee kirjautumaan työkaluun