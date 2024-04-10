Pääkäyttäjien muistilista asioista, mitä pitää muistaa tehdä

## Ennen versionvaihtoa

* Muista vaihtaa nexteissä staffClientBaseURL-asetukseen oikea virkailijaliittymän polku. Muuten kielen vaihtaminen heittää etusivulle tuotannossa versionvaihdon jälkeen.
* tarkista vielä kerran ennen h-hetkeä, että IntranetUserJS ja IntranetUserCSS -wikeihin ei ole tullut muutoksia viimeisimmän tarkistuksen jälkeen

## Versionvaihdon jälkeen

Asiakastiedon muokkauksessa voi laittaa asiakastiedon poistamisen esto -täpän käyttöön esim.
- Automaattitunnukset
- API-tunnukset
- lainojen, varausten anonymisointiin liittyvä asiakastieto 
- muita?


Nidehaku-toiminnossa on uutena ominaisuutena mahdollisuus rajata hakua saatavuuden mukaan, joten tarpeettomina
Ylläpito/Nidehakukentät
- mahdollinen käytössä oleva Damaged-kenttä pois
- mahdollinen käytössä oleva Lost-kenttä pois
- mahdollinen käytössä oleva Withdrawn-kenttä pois

