Pääkäyttäjien muistilista asioista, mitä pitää muistaa tehdä

## Ennen versionvaihtoa

* Muista vaihtaa nexteissä staffClientBaseURL-asetukseen oikea virkailijaliittymän polku. Muuten kielen vaihtaminen heittää etusivulle tuotannossa versionvaihdon jälkeen.
* tarkista vielä kerran ennen h-hetkeä, että IntranetUserJS ja IntranetUserCSS -wikeihin ei ole tullut muutoksia viimeisimmän tarkistuksen jälkeen
* Ota kirjautuminen pois käytöstä Finnasta. Onnistuu hallintaliittymässä tunnistautuminen kirjastokortilla -kohdasta. Rasti pois oman kimpan kohdalta.

## Versionvaihdon jälkeen

### Asiakastiedot

* Asiakastiedon muokkauksessa voi laittaa asiakastiedon poistamisen esto -täpän käyttöön (asiakastiedon suojaus) esim.
  - Automaattitunnukset
  - API-tunnukset
  - lainojen, varausten anonymisointiin liittyvä asiakastieto 
  - muita?

* Hetun lisäyksen testaus
  - testaa hetuarvon lisäys ja syntymäajan muodostuminen hetusta

### Ylläpito/Nidehakukentät

* Nidehaku-toiminnossa on uutena ominaisuutena mahdollisuus rajata hakua saatavuuden mukaan, joten tarpeettomina
  - mahdollinen käytössä oleva Damaged-kenttä pois
  - mahdollinen käytössä oleva Lost-kenttä pois
  - mahdollinen käytössä oleva Withdrawn-kenttä pois

### Ylläpito/Maksutyypit
* Arvoissa on uusi valittava arvo: Estää lainauksen? Liittyen tähän: Lasketaan mukaan noissuescharge-asetukseen?

### Ylläpito/Lisäkentät
* Lisäkentät esim. hankinnan uudesta tyhjästä tietueesta -tilaukseen.

### Asiakasmääreet
* Tarkista asiakasmääreiden haettavuus ja laita tarvittaessa täppä kohtaan _Hae oletuksena_, jolloin kyseistä asiakasmäärettä voidaan hakea asiakashaun perushaussa. Jos täppää ei laita, pitää asiakasmäärettä hakea valitsemalla alasvetovalikosta kyseinen asiakasmääre.

### Aineistotyyppi-fasetin sijainti
* Muuta tarvittaessa uuden aineistotyyppi-fasetin sijainti Ylläpito -> Hakukoneen asetukset -> Nimeketietueet -välilehti -> Fasettien järjestys ihan alareunassa. Järjestystä voi muuttaa vetämällä hiirellä fasetin haluttuun kohtaan listalla ja tallentamalla asetukset.

### Työkalut
Ilmoitukset ja kuitit
* Palautuskuitille tieto, jos asiakkaan lainahistoria anonymisoidaan.
* Ilmoitusten ja kuittien sisältöjä ei tuoda nexteiltä tuotantoon, joten mahdolliset muutokset on tehtävä suoraan tuotantoon.