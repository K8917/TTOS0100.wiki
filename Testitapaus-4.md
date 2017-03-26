### Testitapaus ID  : ID0004

  * Testitapauksen suunnittelija: Sami
  * Testitapauksen hyväksyjä: Joonas
  * Luontipvm : 23.3.2017

### Päivityshistoria

* versio 1.0 - 23.3.2017 - Joonas - Testitapaus hyväksytty
* versio 0.1 - 20.3.2017 - Sami - Testitapaus luotu

### Testin kuvaus

* Testataan, että järjestelmään voi kirjautua

### Testin tavoite

* Tarkistaa, että rekisteröityneet käyttäjät voivat kirjautua sisään.

### Linkit

  * Vaatimus: [GENREQ002](https://github.com/K8917/TTOS0100/wiki/Yleiset-vaatimukset)   
  * Ominaisuus: [Ominaisuus 2](https://github.com/K8917/TTOS0100/wiki/Ominaisuus-2)

### Alkutilanne (Pre-state): 

* Käyttäjä on tullut sivulle ja hänellä on tunnukset palveluun.

### Testiaskeleet (Test Steps)

* Toista askeleet eri syötteillä, esim. ilman salasanaa tai käyttäjätunnusta

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kirjoita tunnus ja salasana |  |
| 2. Paina kirjaudu sisään | Järjestelmä tarkistaa onko tunnusta olemassa ja kirjaa sisään, jos on |

### Huomioitava testin aikana

 * Huomioi: Oudot merkit
 * Huomioi: Salasanan tai tunnuksen puute

### Testin lopputilanne (End-State)

* Jokainen kirjaantuminen onnistui

### Testin tulos (Pass/Fail Criteria):

PASS Kirjautuminen onnistui

FAIL Kirjautuminen ei onnistunut oikeilla tunnuksilla

-----
[Seuraava Sivu](https://github.com/K8917/TTOS0100/wiki/Testitapaus-5)