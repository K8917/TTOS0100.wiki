### Testitapaus ID  : ID003

  * Testitapauksen suunnittelija: Sami
  * Testitapauksen hyväksyjä: Miika
  * Luontipvm : 26.3.2017

### Päivityshistoria

* versio 1.0 - 26.3.2017 - Miika - Testitapaus hyväksytty
* versio 0.8 - 24.3.2017 - Sami - Testitapaus luotu

### Testin kuvaus

* Salasanan vaihtaminen

### Testin tavoite

* Tarkistaa, että käyttäjä voi vaihtaa salasanan.

### Linkit
   
  * Käyttötapaus: [Käyttötapaus 1](https://github.com/K8917/TTOS0100/wiki/Yleinen-kayttotapaus1)
  * Ominaisuus: [Ominaisuus 1](https://github.com/K8917/TTOS0100/wiki/Ominaisuus-1)

### Alkutilanne (Pre-state): 

* 1. Käyttäjä on unohtanut salasanansa ja haluaa vaihtaa sen.
* 2. Käyttäjä on kirjautunut, mutta haluaa vaihtaa salasanan.

### Testiaskeleet (Test Steps)

* Toista askeleet erilaisilla merkki yhdistelmillä.

1:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Paina unohtuiko salasana | Käyttäjä ohjataan salasanan vaihto sivulle |
| 2. Anna sähköpostiosoite | Järjestelmä tarkistaa onko käyttäjää, jos on, lähetetään hänelle viesti |
| 3. Paina linkkiä sähköpostissa, josta ohjataan salasanan vaihto sivulle | Salasana vaihdetaan |

2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Paina vaihda salasana omat tiedot sivulla | Järjestelmä ohjaa käyttäjän salasanan vaihto sivulle |
| 2. Kirjoita vanha salasana | Järjestelmä vahvistaa, että vanha salasana on oikein |
| 3. Kirjoita uusi salasana 2 kertaa | Järjestelmä vaihtaa salasanan |

### Huomioitava testin aikana

 * Huomioi: Salasanassa ei saa olla kummallisia merkkejä

### Testin lopputilanne (End-State)

* Salasanoje vaihto onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

1:

PASS Käyttäjän salasana vaihdettiin

FAIL Käyttäjä ei saa viestiä salasanan vaihdolle

2:

PASS: Käyttäjän salasana vaihdettiin 
 
FAIL: Käyttäjän salasanaa ei vaihdettu

-----
[Seuraava Sivu](https://github.com/K8917/TTOS0100/wiki/Testitapaus-4)