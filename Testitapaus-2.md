## Sisäänkirjautuminen

### Testitapaus ID: TTID002

* Testitapauksen suunnittelija: Arttu Siekkinen
* Testitapauksen hyväksyjä: Arttu Siekkinen
* Luonti päivämäärä: 27.03.2017

### Päivityshistoria

* Versio 0.1 - 28.03.2017 - Arttu Siekkinen - Testitapaus luotu

### Testitapauksen kuvaus

Suoritetaan sisäänkirjautuminen työkaluun ja tarkistetaan että työkalu näyttää oikeat tiedot kirjautujasta riippuen

### Testin tavoite

Testataan että käyttäjän kirjautuessa sisään arviointityökaluun työkalu näyttää oikeat tiedot oikean käyttäjän kirjautuessa sisään. Varmistetaan ettei eri käyttäjien tiedot mene sekaisin.

### Alkutilanne

Arviointityökalu on toiminnassa ja kirjautumissivu auki
### Testiaskeleet

1. Syötetään kirjautumistiedot niille kuuluviin kenttiin
2. Kirjaudutaan sisään työkaluun
3. Kirjaudutaan ulos työkalusta
4. Kohdat 1-3 toistetaan 5-10 kertaa jotta varmistutaan työkalun toimivuudesta

### Huomioitavaa testin aikana

* Huomioitavaa että käyttäjän tunnus ja salasana vastaavat toisiaan
* Kirjautumisen jälkeen käyttäjän tiedot ovat oikeat

### Testin lopputilanne

Arviointityökaluun kirjautuneen käyttäjän tiedot näkyvät oikein työkalussa.

### Testin tulos: Pass

* Kaikkien käyttäjien tiedot näkyivät oikein