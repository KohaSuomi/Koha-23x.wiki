Pääkäyttäjien muistilista asioista, mitä pitää muistaa tehdä

## Ennen versionvaihtoa

* Muista vaihtaa nexteissä staffClientBaseURL-asetukseen oikea virkailijaliittymän polku. Muuten kielen vaihtaminen heittää etusivulle tuotannossa versionvaihdon jälkeen.
* tarkista vielä kerran ennen h-hetkeä, että IntranetUserJS ja IntranetUserCSS -wikeihin ei ole tullut muutoksia viimeisimmän tarkistuksen jälkeen

## Versionvaihdon jälkeen

Asiakastiedot
Asiakastiedon muokkauksessa voi laittaa asiakastiedon poistamisen esto -täpän käyttöön esim.
- Automaattitunnukset
- API-tunnukset
- lainojen, varausten anonymisointiin liittyvä asiakastieto 
- muita?

Asiakastiedot
- testaa hetuarvon lisäys ja syntymäajan muodostuminen hetusta

Ylläpito/Nidehakukentät
Nidehaku-toiminnossa on uutena ominaisuutena mahdollisuus rajata hakua saatavuuden mukaan, joten tarpeettomina
- mahdollinen käytössä oleva Damaged-kenttä pois
- mahdollinen käytössä oleva Lost-kenttä pois
- mahdollinen käytössä oleva Withdrawn-kenttä pois

Ylläpito/Maksutyypit
- Arvoissa on uusi valittava arvo: Estää lainauksen? Liittyen tähän: Lasketaan mukaan noissuecharge-asetukseen?


