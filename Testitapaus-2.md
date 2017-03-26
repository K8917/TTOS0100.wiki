### Testitapaus ID  : ID0002

  * Testitapauksen suunnittelija: Sami
  * Testitapauksen hyväksyjä: Matti
  * Luontipvm : 26.3.2017

### Päivityshistoria

* versio 1.0 - 26.3.2017 - Matti - Testitapaus hyväksytty
* versio 0.9 - 24.3.2017 - Sami - Testitapaus luotu

### Testin kuvaus

* Tiedoston palautuksen toimivuus ja käytetttävyys.

### Testin tavoite

* Tarkistaa, että järjestelmä voi vastaanottaa tiedostoja oikeassa muodossa ja tehdä tarvittavat toimenpiteet jatkoksi.

### Linkit

  * Vaatimus: [GENREQ003](https://github.com/K8917/TTOS0100/wiki/Yleiset-vaatimukset)
  * Ominaisuus: [Ominaisuus 3](https://github.com/K8917/TTOS0100/wiki/Ominaisuus-3)

### Alkutilanne (Pre-state): 

* Järjestelmä on päällä, asiakas/opiskelija on kirjautunut järjestelmään ja haluaa palauttaa tiedoston.

### Testiaskeleet (Test Steps)

* Toista seuraavat askeleet useilla eri kokoisilla tiedostoilla.

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Palauta tiedosto | Järjestelmä kuittaa palautuksen |
| 2. Pyydä raportti | Järjestelmä lähettää raportin palautuksesta ohjaajalle ja arvostelijalle |

### Huomioitava testin aikana

 * Huomioi: Tiedosto on korruptoitunut
 * Huomioi: Tiedosto on väärässä muodossa

### Testin lopputilanne (End-State)

 - Palautus onnistui ja järjestelmä lähetti raportin eteenpäin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Järjestelmä tunnisti tiedoston oikeaksi ja lähetti tiedon palautuksesta oikealle vastaanottajalle.

FAIL Järjestelmä hyväksyi väärän- tai korruptoituneen tiedoston tai ei lähettänyt mitään viestiä.

-----
[Seuraava Sivu](https://github.com/K8917/TTOS0100/wiki/Testitapaus-3)