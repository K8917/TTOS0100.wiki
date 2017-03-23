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

  * Vaatimus: []()    
  * Käyttötapaus: []()
  * Ominaisuus: []()

### Alkutilanne (Pre-state): 

esim 1: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

esim 2: Palvelu saavutettavissa, puhelinumero asetettu kosteushälytykseen

### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 2. Mittaa kirjaantumiseen kuluva aika | |
| 3. Kirjaudu ulos palvelusta | Palvelusta uloskirjautuminen onnistuu |

esim 2:

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta kosteuden hälytysraja 50%:iin | Hälytysraja muuttuu näytöllä |
| 2. Nosta kosteus yli 50%:in | Järjestelmä lähettää hälytyksen käyttäjälle |
| 3. Laske kosteus alle 50%:in | Järjesteläm lähettää hälytyksen peruutuksen |


### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen kirjaantuminen onnistui

esim 2:
 - Järjestelmässä ei ole päällä kosteushälytystä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty

-----
[Seuraava Sivu](https://github.com/K8917/TTOS0100/wiki/Testitapaus-2)