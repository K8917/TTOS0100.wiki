### Testitapaus ID  : ID0001

  * Testitapauksen suunnittelija: Sami Kauhala
  * Testitapauksen hyväksyjä: Mikko Mallikas
  * Luontipvm : 23.03.2017

### Päivityshistoria

* Versio 1.0 - 21.3.2017 - Mikko - Testitapaus hyväksytty
* Versio 0.9 - 20.3.2017 - Sami - Testitapaus tehty

### Testin kuvaus

1: Tarkista, että rekisteröinnin yhteydessä ei voi antaa huonoja merkkejä tai puutteellisia kenttiä.
2: Tarkista, että rekisteröinnin vahvistusviesti lähetetään.
3: Testaa, että viestin linkki lähetetään 5 minuutin sisällä tunnusten luonnista.

### Testin tavoite

1: Tarkistaa, että järjestelmään voi rekisteröityä vain oikealla sähköpostilla.
2: Tarkistaa, että järjestelmä on tarpeeksi nopea ja varmistusviesti lähetetään oikein.

### Linkit

  * Vaatimus: [GENREQ001](https://github.com/K8917/TTOS0100/wiki/Yleiset-vaatimukset)    
  * Ominaisuus: [Ominaisuus 2](https://github.com/K8917/TTOS0100/wiki/Ominaisuus-2)

### Alkutilanne (Pre-state): 

1: Palvelu saavutettavissa, järjestelmä ja palvelin on päällä

### Testiaskeleet (Test Steps)

1: Toista askeleet useilla eri sähköposteilla ja nimillä.

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Saavu etusivulle | Järjestelmä vastaa ja sivu aukeaa |
| 2. Paina rekisteröidy | Järjestelmä ohjaa käyttäjän rekisteröinti sivulle |
| 3. Anna sähköposti ja salasana | Järjestelmä kirjaa tiedot tietokantaan ja lähettää varmistusviestin |

### Huomioitava testin aikana

 * Huomioi: Käyttäjä ei vastaa varmistusviestiin
 * Huomioi: Käyttäjä lähettää kelvottoman sähköpostin

### Testin lopputilanne (End-State)

1: Kirjautumiset onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Järjestelmä lähetti varmistusviestin alle 5 minuutissa.

FAIL Järjestelmä ei lähettänyt viestiä ollenkaan

-----
[Seuraava Sivu](https://github.com/K8917/TTOS0100/wiki/Testitapaus-2)