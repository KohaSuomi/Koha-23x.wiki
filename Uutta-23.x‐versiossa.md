Versioon 23.11 siirryttäessä 6.-7.5.2024 mukaan tulee myös väliin jätetyn version 23.05 ominaisuudet.

[Yhteisön version 23.05 Release notes](https://koha-community.org/koha-23-05-released/)

[Yhteisön version 23.05.02 Release notes](https://koha-community.org/koha-23-05-02-released/)

[Yhteisön version 23.05.05 Release notes](https://koha-community.org/koha-23-05-05-released/)

[What's new in Koha version 23.11](https://koha-community.org/manual/latest/en/html/whatsnew.html)

[Yhteisön version 23.11 Release notes](https://koha-community.org/koha-23-11-released/)


## Poimintoja 

### Hankinta

#### Usean tilauksen vastaanotto samalla kertaa

Hankinnassa pystyy tilausten vastaanotossa ottamaan käsittelyyn kerralla useamman valitun tilauksen. Valittuja tilauksia voi selailla _Seuraava tilaus_ ja _Edellinen tilaus_ -napeilla. Kun kaikki tilaukset on käsitelty ilman että sivua pitää päivitellä tai tehdä uusia hakuja, voi ne kaikki ottaa kerralla vastaan "Vahvista"-napilla.

Ensin valitaan vastaanotettavat tilaukset ja laitetaan niiden kohdalle raksi. Sitten klikataan "Receive selected"
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/6d9666bb-38b6-4ec0-b0e9-73be3c3e2156)

Aukeaa yhteenvetosivu valituista tilauksista. Edit-napista pääsee vastaanottamaan kyseisen rivin tilausta.
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/f280867b-c4d1-4540-a11e-88f238a4a12d)

Tilaukset avautuu poppariin, jossa voi tehdä vastaanoton kaikille valituille siirtymällä aina seuraavaan tilaukseen Next order -napista. Kun kaikki tilaukset on käyty läpi (valittu kuinka monta otetaan vastaan ja tarkistettu hinnat yms.), voi kaikki muutokset/valinnat tallentaa Save changes -napista.
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/d4177fd5-7655-4c3e-8a77-7148bb9324a9)

Palataan takaisin yhteenvetosivulle, jossa näkyy nyt, mitä ja kuinka monta mitäkin ollaan ottamassa vastaan. Vastaanotto vahvistetaan Confirm-napilla, jonka jälkeen palataan tilauskoriin.
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/0423204e-140e-4e6e-95c8-606b3b6c2928)



#### Lisäkentät tilauksiin

Tämä lisää mahdollisuuden lisätä tilauksiin (esim. uudesta tyhjästä tietueesta) lisäkenttiä. Kentät voivat olla vapaatekstikenttiä tai auktorisoitujen arvojen alasvetovalikoita. Niillä voidaan myös joko tuoda tietoja marc-tietueesta tai niillä voi tallentaa tietoa tiettyyn marc-kenttään.

Esim. tässä lisätään ikärajatieto 049c-kenttään, kun tilaus luodaan uudesta tyhjästä tietueesta.
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/1bd02d37-8b31-4b1f-ab32-536ddec8ede4)


#### Toimittajille aliakset

Toimittajille voi lisätä aliaksia, jotka voivat olla esim. entisiä nimiä tai erilaisia kirjoitusasuja toimittajan nimestä. Aliakset näytetään toimittajan tiedoissa ja niillä voi hakea toimittajaa.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/ad1bd7fd-eb38-4d66-87ee-8cb6e43e212f)


#### Toimittajille "käyttöliittymät"

Toimittajatietoon voi lisätä linkin esim. toimittajan verkkokauppaan. Tietoihin voi lisätä käyttäjätunnuksen, salasanan ja sähköpostiosoitteen. Salasanat kryptataan, mutta ne voi saada näkyville käyttöliittymässä. Käyttöliittymälle voi myös valita alasvetovalikosta "tyypin", joita voi hallinnoida auktorisoiduissa arvossa VENDOR_INTERFACE_TYPE.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/6032359f-5c20-4f3a-abc7-758575d0d96a)

#### Toimittajan tietoihin ongelmien seuranta

Toimittajatiedoissa voi seurata jatkossa toimittajaan liittyviä ongelmia/ongelmatilanteita. Toiminto on ehkä hyödyllisin e-palveluiden toimittajien ongelmien seurantaan.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/e527f6af-1112-431d-b3e7-01525564f024)

#### Myöhässä olevien tilausten järjestäminen korin luontipäivän mukaan

Myöhässä olevat tilaukset -sivun taulukon voi järjestää jatkossa myös korin tekopäivän mukaan.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/4b52aa51-4ae3-4c50-8f67-9df92ddb0430)

#### Hankintahaun Hankinnan tila -valikkoon mukaan "Mikä tahansa tila" -vaihtoehto

Hankintahakuun on lisätty Hankinnan tila -valikkoon uusi "Mikä tahansa tila" -vaihtoehto.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/89ec7b3f-ff1c-4ad9-8c36-e1a5cf314a47)

#### Suljettujen korien tilausten peruminen

CancelOrdersInClosedBaskets-järjestelmäasetuksella voi määrittää, saako suljettujen korien tilauksia perua.

#### Syötettyjen summien desimaalierottimen tarkistus

Hankinnassa summakenttissä tarkistetaan, että desimaalierottimena on käytetty pistettä.

#### Tilausrivien tilausmäärän muokkaaminen

Yksittäisen tilausrivin tilausmäärää eli tilattujen kappaleiden määrää voi jatkossa muokata. Se onnistuu muokkaamalla tilausriviä ja lisäämällä niteen kuten tilausta tehdessä.



### Kuvailu

#### Sisältövaroitus

ContentWarningField-järjestelmäasetuksella voidaan määrittää tietty marc-kenttä sisältämään "Sisältövaroituksen". Suositeltava kenttä on 59X. Kun kenttään kirjoittaa tietoja, näytetään se sekä tietueen perustiedot-näytöllä että hakutulosnäytöllä otsikolla "Sisältövaroitus".

Tässä on kirjoitettu varoitus 590a-kenttään.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/5ce5cf83-5035-4a1c-badd-cb0cb255e425)

#### Hakukenttä tietueen kuvailusivulle

Tietueen muokkaukseen on lisätty sama hakukenttä kuin mitä muillakin sivuilla on.

#### Välilyöntien, rivinvaihtojen ja sarkaimien automaattinen poisto kuvailutietueesta

StripWhitespaceChars-järjestelmäasetuksella voidaan laittaa päälle toiminto, joka automaattisesti poistaa kuvailutietueesta välilyönnit, rivinvaihdot ja sarkaimet kentän lopusta.

#### datelastseen-arvoon mukaan kellonaika

Niteen datelastseen-arvo on muutettu pelkästä päivämäärästä sisältämään myös kellonajan.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/e3222e24-4b5c-4c75-bf82-6ca7eb8c0a42)

#### Nappi, jolla pääsee helposti siirtymään normaalin ja edistyneen editorin välillä kuvailussa

Kuvailuun on lisätty tietueen muokkaukseen nappi, jolla pystyy helposti vaihtamaan normaalin ja edistyneen editorin välillä.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/65c293fe-a093-4f89-b391-4e18e74b1647)

#### Kuvailutietojen virheilmoitukset

Uusi toiminto, jossa virkailijat (ja asiakkaat, jos käytössä olisi Kohan oma verkkokirjasto) pystyvät ilmoittamaan kuvailutietueessa olevasta virheestä. Järjestelmäasetus _CatalogConcerns_

#### Niteiden muokkauksen rajoittaminen kirjastoryhmän  mukaan (ongelmallinen)

Kirjastoryhmiin voi määrittää uuden asetuksen _Rajoita niteen muokkausta ryhmän mukaan_, jolla voidaan estää käyttäjää muokkaamasta ryhmään kuulumattomien kirjastojen niteitä. Ominaisuuteen liittyy myös uusi käyttäjäasetus _edit_any_item_, jolla pystyy sallimaan käyttäjälle myös kirjastoryhmän perusteella rajoitettujen niteiden muokkaaminen.

Ominaisuus olisi hyvä, mutta siihen liittyy ongelma: Jos toiminnon laittaa päälle, katoaa tietueen perustiedot-näytöltä mahdollisuus valita niteet ja viedä ne esim. erätoimintoihin ja tarratulostukseen.

Kirjastoryhmän uusi asetus:

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/d52c2023-950a-400f-940c-b8bcb938b519)

Perustiedot-näytöllä kirjautumiskirjaston niteitä pystyy muokkaamaan, mutta ryhmään kuulumattomien kirjastojen niteitä ei pysty. Huomaa myös raksien puuttuminen.
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/374255ec-3c08-49a1-950b-5a3892ff6dea)

### Lainaus ja palautus

#### Rajoitteisiin näkymään lisäämispäivä

Asiakkaan tiedoissa Huomio-laatikossa näkyy asiakkaan rajoitteen lisäyspäivä:

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/1108e73f-0fb2-4778-b041-21df6d377d5a)

#### Sähköpostimaksukuitin uudelleenlähetys

Jos käytössä on UseEmailReceipts-järjestelmäasetus eli lähetetäänkö asiakkaalle viesti maksetuista ja poistetuista maksuista, voi nyt lähettää sähköpostiviestin uudelleen asiakkaalle Maksut-osiossa Tapahtumat-välilehdeltä maksusuorituksen/poiston riviltä. Siellä on nappi _Receipt_, josta voi valita tulostetaanko se vai lähetetäänkö sähköpostina.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/c1ea397f-1c85-40c8-92fd-90c59e5be070)

#### Maksutyyppien määrittelyyn tyyppikohtainen valinta, lasketaanko se mukaan noissuecharge-rajaan

Maksutyyppeihin pystyy valitsemaan tyyppikohtaisesti, lasketaanko se mukaan noissuecharge-järjestelmäasetukseen määritettyyn rajaan eli käytännössä julkisoikeudellisiin maksuihin.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/df424a84-a7f1-4f30-846a-bceea648e7d5)


Tähän liittyen on poistettu kolme järjestelmäastusta: ManInvInNoissuesCharge, RentalsInNoissuesCharge, HoldsInNoissuesCharge

#### Maksuissa Tapahtumat-välilehdelle näkyviin signum (luokka)

Asiakkaan maksuihin on lisätty luokka/signum-sarake Tapahtumat- ja Maksa maksuja -välilehdille, jos maksuun liittyy jokin tietty nide.

Tapahtumat-välilehti

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/b46ca954-06e5-4ff7-aeec-8485483f6899)

Maksa maksuja -välilehti

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/139beda1-7b3b-4e39-989d-c3c398fde0c1)

Sarakkeen voi piilottaa Ylläpito -> Taulujen asetukset -> Asiakkaat -> Sivu: maksut -> taulun id: account-fines tai Ylläpito -> Taulujen asetukset -> Asiakkaat -> Sivu: maksa -> taulun id: pay-fines-table

#### Kohan sisäinen offline-lainaustoiminto poistuu

Kohassa on ollut sisäinen offline-lainaustoiminto, mutta se poistuu käytöstä. Jatkossa toimii edelleen Firefox-liitännäinen KOCT ja Windows-sovellus KOC.

#### Ennakkovaraukset-ominaisuus

Uusi ominaisuus "bookings", jolla voi käyttäjä tehdä eräänlaisen ennakkovarauksen hyllyssä olevaan teokseen tietylle päivälle ja lainaksi tietylle aikavälille. Ennakkovarattavuus valitaan niteelle Niteet-välilehdellä. Muutosta ei voi tehdä erämuokkauksessa.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/3e947425-6ebc-4a04-917f-0ca269de361b)

Kun tietueessa on ennakkovarattava nide, tulee näkyville Bookings-välilehti, jossa voi tehdä ennakkovarauksen:

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/fd9d64b4-c052-4af8-90aa-9520b9b9e6a0)

#### Niteen hyllypaikan muuttaminen toiseksi lainatessa

UpdateItemLocationOnCheckout-järjestelmäasetuksella pystyy määrittämään tietyt hyllypaikat muuttumaan toiseksi nidettä lainatessa. Vastaava toiminto on ollut jo ennestään palautuksessa.

#### UpdateNotForLoanStatusOnCheckin -järjestelmäasetukseen voi tehdä nidetyyppikohtaisia sääntöjä

UpdateNotForLoanStatusOnCheckin -järjestelmäasetukseen voi tehdä nidetyyppikohtaisia sääntöjä. Esim.

28VRK<br />
-1: 0

#### Myöhästymisilmoituksesta johtuvan rajoitteen poisto

Myöhästymisilmoituksesta johtuvan rajoitteen poistoon on tullut  AutoRemoveOverduesRestrictions-järjestelmäasetukseen uusi vaihtoehto "poista, jos asiakkaalla ei ole enää lainassa niteitä, jotka aiheuttavat rajoituksen". Käytännössä siis tarkistetaan, ovatko myöhässä olevat niteet niin paljon myöhässä, että niistä on jo lähtenyt myöhästymisilmoitus. Jos eivät ole, rajoite poistetaan.


#### Kokoelmakoodi näkyviin hakutuloslistan Sijainti-sarakkeeseen

Hakutuloslistan Sijainti-sarakkeeseessa näkyy jatkossa myös kokoelmakoodi:
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/0301e0fe-8ca3-4329-a6d2-2dff61706f4b)

#### Näytä aina lainat reaaliaikaisesti -valintaan mahdollisuus lisätä viive

Näytä lainat reaaliaikaisesti -valintaan on lisätty LoadCheckoutsTableDelay-järjestelmäasetus, jolla voi lisätä lainojen latautumiseen viiveen. Meillä on pääsääntöisesti kyseinen nappi lainat/tiedot-sivulla piilotettu, koska lainojen reaaliaikainen näyttäminen hidasti lainausta huomattavasti. Lainataulu ladattiin jokaisen lainan jälkeen uudelleen. Jos viivelle löytäisi jonkin sopivan pituuden, joka ei hidasta lainausta, mutta ei myöskään aiheuta kohtuutonta odotusta noin muuten, niin piilotuksesta luopumista voisi harkita. Lainat saa kyllä aina näkyviin Näytä lainat -napista, vaikka viive olisi pitkä.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/6ec72b00-908f-4aa8-82b8-f40453fd02e5)


#### Noudettavien varausten huomautukseen mukaan tieto, mistä lähtien ne ovat olleet noudettavissa

Lainauksessa ja Tiedot-sivulla huomautus noudettavissa olevista varauksista sisältää jatkossa myös tiedon, mistä päivästä lähtien varaukset ovat olleet noudettavissa.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/060bce26-41da-4939-a85b-52958bc53c20)

#### Kuljetuksen syy palautustaulukkoon

Kuljetuksen syy näkyviin palautustaulukkoon.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/7eca2cda-c97a-46a9-82f7-509298a79a36)

#### Uusi tai palauta valitut niteet -nappi jaettu omiksi napeikseen

Tähän mennessä on ollut yksi Uusi tai palauta valitut niteet -nappi asiakkaan lainojen alapuolella, mikä on ollut hieman hämmentävää, jos käytössä ei ole palautustoimintoa lainat-taulussa. Nyt ne on erotettu toisistaan omiksi napeikseen.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/e5ccf65f-dd2b-45d2-894f-8fc7255940bc)

#### Debit- ja credit-maksuihin Tiedot-napin taakse tieto käsitelleestä virkailijasta

Asiakkaan maksut-osiossa Tapahtumat-välilehdellä on lisätty debit- ja credit-maksuihin Tiedot-napin taakse tieto maksua käsitelleestä virkailijasta. Jos kuitenkin on käytössä HidePatronName-järjestelmäasetus, näkyy vain teksti tyyliin "A patron from library Centerville" (samalla tavalla kuin varauksenteossa nyt).

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/b4bc5611-dff1-4e15-b49d-bbb289dde563)

#### Manuaalisesti lisättäviin maksuihin mukaan määrä-kenttä

Uusin debit-tyyppisiin maksuihin tulee maksua lisätessä uusi kenttä _Määrä_, jolloin voi täydentää vain yksikköhinnan ja määrän ja Koha laskee kokonaissumman.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/ddfc16fb-ed14-46d7-bcf6-7dd88d2c903d)

### Viestit

#### Korin ja listan sähköpostiviesti muokattavaksi

Korin ja listan sähköpostiviesti on muutettu muokattavaksi käyttäen Template Toolkit syntaksia. Viestipohjien nimet ovat CART ja LIST. Tämä antaa mahdollisuuden paremmin muokata sähköpostin sisältöä ja tehdä niistä erilaisia käännöksiä.

#### MEMBERSHIP_EXPIRY-viesti myös tekstiviestinä

MEMBERSHIP_EXPIRY-viestit voi lähettää nyt myös tekstiviestinä.

#### Varauksen noutoilmoituksiin koostemahdollisuus

Varauksen noutoilmoituksiin voi valita koosteilmoituksen. Sitä varten on uusi viestipohja HOLDDGST.

#### Asiakkaalle voi tulostaa itse lisätyn kuitin

Ilmoitus- ja kuittipohjiin pystyy lisäämään kuitteja, jotka tulevat näkyviin asiakkaan tiedoissa Tulosta-valikkoon. Kuittipohjissa valitaan kategoria Patrons (custom slip), jonka jälkeen Print-osioon lisätään kuitin sisältö.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/cdd8cbdd-7047-4058-8da8-ce38c214e731)

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/12549b72-f9b0-4d85-a598-420a3e873001)

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/04e58c71-3b9f-4880-aed7-6d21c2259133)

#### Taattavan viestit kopiona myös takaajalle

RedirectGuaranteeEmail-järjestelmäasetuksella voi laittaa päälle toiminnon, joka lähettää taattavalle lähtevät sähköpostiviestit myös takaajalle. Kyseessä on ns. globaali asetus, joten ei pysty valitsemaan, mitkä viestit lähtevät myös takaajalle ja minkä ikäisiä taattavia se koskee.


### Varaukset

#### Varauksen teosta vahvistusviesti

EmailPatronWhenHoldIsPlaced -järjestelmäasetuksessa voi määrittää, lähetetäänkö asiakkaalle vahvistusviesti sen jälkeen, kun hän on tehnyt varauksen. Viestissä käytetään HOLDPLACED_PATRON-viestipohjaa.

#### Tietueen varaukset -sivulla varaustaulu muutettu dataTable-muotoon

Tietueen varaukset-sivulla varaustaulu on muutettu dataTable-muotoon, jolloin sarakkeet ovat järjestettävissä ja sarakkeita pystyy piilottamaan taulujen astuksissa.

Pitää testata, miten hyvin muutos auttaa vanhaan ongelmaan, jossa paljon varauksia sisältävien nimekkeiden varaukset-sivu aukeaa hitaasti tai ei aukea ollenkaan. Jos ei auta, tuodaan nykyinen sivutus dataTables-pohjalle mukaan.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/fa9773a9-8a5f-40eb-824e-02832b2ae74b)


### Asiakkaat

#### Lisää viesti -viestit muokattavaksi jälkikäteen

Lisää viesti -viestit on muutettu jälkikäteen muokattavaksi. Viestin vieressä on Muokkaa-nappi, josta avautuu sama ikkuna kuin viestiä lisätessä.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/47ba8413-9af3-4e08-b984-436ce6468d05)


#### Asiakkaiden hakusivulle mahdollisuus erämuokkaukseen

Asiakkaiden hakusivulle on lisätty mahdollisuus viedä asiakkaita erämuokkaukseen.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/dd623050-4342-495b-a56e-5462d1d8fbd3)


#### Asiakkaan infoboksiin lisätty categorycodelle/asiakastyypille oma tunniste

Asiakkaan infoboksiin lisätty categorycodelle eli asiakastyypille oma tunniste/luokka, jolloin sen saa halutessaan helpommin piilotettua esim. css:llä.

#### TrackLastPatronActivity -järjestelmäasetukseen valinta, mitkä aktiivisuudet huomioidaan

TrackLastPatronActivity -järjestelmäasetukseen on lisätty valinta, mitkä asiakkaan aktiivisuudet huomioidaan, kun päivitetään asiakkaan lastseen-arvoa. Asetuksen nimeksi muuttui TrackLastPatronActivityTriggers.

– Kaikki toiminnot
– Niteen palautus
– Niteen lainaus
– Yhteys Kohaan SIP:n ja ILS-DI:n välityksellä
– Kirjautuminen sisään (sekä virkailijaliittymä että verkkokirjasto (OPAC))
– Varauksen tekeminen
– Artikkelipyynnön tekeminen
– Niteen lainan uusinta

#### Suojatut asiakkaat

Asiakastiedon voi määrittää "suojatuksi", jolloin sitä ei pysty vahingossa poistamaan. Tätä kannattaa käyttää lähinnä erilaisille API-tunnuksille.

Kirjastotiedot-osioon asiakkaan muokkauksessa on tullut uusi vaihtoehto, jolla asiakkaan voi määrittää suojatuksi:
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/3468d6ec-0720-411c-91e9-6c102ca0aa78)

#### Asiakasmääreisiin mahdollisuus määrittää, haetaanko niitä Perushaussa

Asiakasmääreisiin pystyy määrittämään, haetaanko niitä Perushaussa vai ei. Jos asiakasmäärelle laitetaan valinta "Search by default", perushaku kohdistuu tällöin myös kyseiseen asiakasmääreeseen.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/a76e3e50-387d-40f7-857e-cf30ef229b06)

Jos valintaa ei ole, lisätään vain asiakashaussa Hakukenttä-valikkoon kyseinen asiakasmääre ja haun voi kohdistaa juuri siihen määreeseen.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/5fa156b8-b356-4fd4-9a18-3a5a541ed69a)

### Raportit

#### Tallennettujen raporttien muokkaussivulle "Tallenna ja aja" -nappula

Tallennettujen raporttien muokkaussivulle on lisätty Tallenna-napin viereen _Tallenna ja aja_ -nappula. Nappi tulee näkyviin vasta ensimmäisen tallennuksen jälkeen.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/9423036d-1da2-48d6-9d86-3cbb51a6aead)

#### Tallennettujen raporttien muokkaukseen/lisäkseen lisätty täydennys-toiminto

Tallennettujen raporttien muokkaukseen/lisäykseen on lisätty toiminto, joka täydentää/ehdottaa taulujen ja sarakkeiden nimiä sekä SQL-käskyjä (WHERE, FROM). Sarakkeita ehdotetaan, jos ensin kirjoitetaan taulun nimi, esim. borrowers.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/9c52a14e-68ba-49f7-8515-dae9f21fcfba)

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/fa34328c-fc02-4ba5-ac7d-82047edfbca5)

#### statistics-tauluun uusi sarake "interface"

statistics-tauluun on lisätty uusi sarake nimeltään _interface_, johon tallennetaan, missä liittymässä (virkailija, opac..) tapahtuma on tehty.

#### action_logs-tauluun lisätty trace-sarake

action_logs-tauluun on lisätty uusi sarake _trace_, johon voidaan tallentaa tarkemmin, missäpäin Kohaa kyseinen tapahtuma on tarkemmin ottaen tapahtunut. ActionLogsTraceDepth-järjestelmäasetukseen pitää määrittää lokituksen "syvyys" numerolla, eli esim. 3.

#### Raportit voi ajaa käyttäen viestipohjan määrittelyjä

Viestipohjiin voi luoda uudentyyppisiä pohjia, joita voi käyttää raportteja ajaessa. Pohjaan voi käyttää Template Toolkitia ja HTML-mukautuksia, kuten otsikkoja yms., jotka näkyvät raportin tuloksissa, kun se ajetaan käyttäen raporttipohjaa.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/999ae129-d192-4466-bbfd-f9d918d519a2)
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/1670fb71-938d-4f6a-a6b2-a40d47fcbc7d)


### SIP2

#### Maksut voidaan näyttää SIP-lainauksessa/palautuksessa

SIP-rajapintaan on lisätty toiminto, jolla voidaan näyttää asiakkaalle lainatessa hänen voimassa olevat maksut ja palauttaessa, kuinka paljon maksuja asiakkaalla on palautetusta niteestä.

Toiminto määritetään päälle sip-konfiguraatiossa show_outstanding_amount-kohdassa.

#### Näytetään vanhentuneen asiakkaan tietojen vanhentumispäivä

Toiminnolla välitetään SIPin kautta tieto, milloin asiakkaan kirjastokortti/tiedot ovat vanhentuneet.

#### SIP-sanomaan mukaan viesti onnistuneesta palautuksesta

Ominaisuus lisää show_checkin_message-määrityksen SIPconfig.xml -tiedostoon, se on oletuksena pois päältä. Kun määritys on päällä tulee SIP-palautussanomaan (AF-kenttä) seuraava teksti:

"Item checked-in: {homebranch|permanent_location} - {location}"

UseLocationAsAQInSIP-järjestelmäasetuksessa määritetään, käytetäänkö location-arvona kotikirjastoa vai permanent_location-arvoa.

#### Asiakkaan Huomautus verkkokirjastossa SIP2-näyttöviestiin

SIP2AddOpacMessagesToScreenMessage-järjestelmäasetuksella voi määrittää, välitetäänkö SIP2-sanomassa näyttöviestinä asiakkaan Huomautus verkkokirjastossa. Näyttöviesti alkaa “Messages for you: “.

#### Add ability to specify fields allowed in a response

At this time, we can specify fields to hide in SIP response at the login level. From a security perspective, it would be useful to also be able to specify which fields are allowed in a response.

#### Limit items types that can be checked out via SIP2


This bug proposes to add the ability to define a list of item types in the SIP configuration for an account and prevent those items from being issued by that SIP account

#### Enhance SIP2SortBinMapping to support additional match conditions

This patch updates the sort bin selection logic to allow for multiple
item field comparisons in a single config rule line.

SIP2SortBinMapping with e.g.:
       CPL:itype:eq:BK:ccode:eq:TEEN:3

### Tiedonhaku

#### Tietueen tiedot indeksissä näkyville

Elasticsearchiin lisätty ominaisuus, että käyttäjä voi katsoa perustiedot-näytöllä tietueen indeksiin tallennetut tiedot.

#### Kuvailupohjan nimi näkyviin Perustiedot-näytölle

Perustiedot-näytölle tulee jatkossa näkyviin, mitä kuvailupohjaa tietue käyttää:

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/c78f9fd5-f64f-4fe8-a953-271ada245d4f)

#### Järjestäminen nimekkeen mukaan vain kentän 245 mukaan

Nimekkeiden järjestäminen nimekkeen mukaan on muutettu tapahtumaan kentän 245 perusteella. Aiemmin järjestäminen tapahtui usean muun kentän mukaan ennen kenttää 245.

Jotta järjestäminen toimii oikein, pitää Elasticsearchin mäppäykset resetoida ja tehdä uudelleenindeksointi ((koha-elasticsearch –rebuild -d -b -a )). Ennenkuin mäppäykset resetoidaan, pitää varmistaa, että omat muutokset mäppäyksiin on tallessa.

#### Hyllypaikka näkyville Niteet-välilehdelle

Teoksen tiedoissa Niteet-välilehdelle on lisätty näkyville myös hyllypaikka.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/5e2b0e01-5efd-40da-8d90-192135706a43)

#### Nidehakuun mahdollisuus viedä valitut niteet erämuokkaukseen tai -poistoon

Nidehakuun on lisätty mahdollisuus viedä valitut niteet erämuokkaukseen tai -poistoon:

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/12750b61-a76e-4144-a853-988d0541f237)

#### Nidehakuun lisää tietoja nimekkeestä

Nidehakuun on lisätty teoksen nimitietojen yhteyteen alanimeke, osan nimi, osan numero ja aineiston yleismääre.

#### Nidehakuun mahdollisuus rajata saatavuuden mukaan

Nidehaun hakurajauksiin on lisätty Saatavuus-vaihtoehto, jossa voi rajata haun koskemaan lainassa olevia tai ei lainassa olevia.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/9f58d091-550d-475d-92e4-a3ac44fe1606)

#### Kentän 520 huomautus näkyviin

Kenttään 520 lisätty huomautus sisällöstä, tiivistelmästä yms. näkyy nyt perustiedot-näytöllä:

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/67b6978e-81d3-43df-a308-8cc3e1aae844)

#### 264abab näkymään oikeassa järjestyksessä perustiedot-näytölle ja hakutuloksiin

Jos kentän 264ab-kenttiä toistaa järjestyksessä abab, näkyy kenttien sisältö jatkossa samassa järjestyksessä perustiedot-näytöllä ja hakutuloslistalla.

#### Nidehakuun mahdollisuus rajata Vaurioitunut/Damaged-arvon mukaan

Nidehakuun on lisätty mahdollisuus rajata Vaurioitunut/Damaged-arvon mukaan:
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/bc7d21e2-3b41-477f-8146-f6544185045e)

#### Elasticsearch päivitetty versioon 8

Elasticsearch-hakukone on päivitetty versioon 8 aiemman 6.x-version sijaan.

### Itsepalvelulainaus

#### Järjestelmäasetuksia siirretty HMTL-muokkauksiin

SCOMainUserBlock, SelfCheckInMainUserBlock, SelfCheckHelpMessage -järjestelmäasetukset on siirretty muokattavaksi HTML-muokkauksiin työkaluissa.

### Kausijulkaisut

#### Uudet kausijulkaisutilat "sidottavana", "sidottu" ja "lainattavana"

Kausijulkaisujen vastaanottoon on lisätty kolme uutta tilaa "sidottavana", "sidottu" ja "lainattavana", jotka tulevat näkyville vasta, kun numero on otettu vastaan ja sitä mennään muokkaamaan uudelleen. Tilat näkyvät vain kausijulkaisujen hallinnassa.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/de230ad5-9f4d-4b37-b070-70d267d8c237)

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/65fcfe2f-f4ef-47ef-8fa8-1f02b88321b3)

#### SerialsSearchResultsLimit -järjestelmäasetuksella voi rajoittaa kausijulkaisuhaun tulosten määrää

SerialsSearchResultsLimit-järjestelmäasetuksella voi rajoittaa, kuinka paljon tuloksia kausijulkaisujen tarkka haku tuottaa.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/d39ca2b8-aaae-4010-a6b5-b85478976f1e)

#### Kausijulkaisu-osiossa nimekkeeseen mukaan osan nimi ja numero

Kausijulkaisu-osiossa nimekkeen yhteydessä näkyy jatkossa myös osa nimi (245$n) ja numero (245$p):

Hakutuloksissa:
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/cab03ac0-7452-455a-9502-8775ee828a79)

Kausijulkaisutilauksen tiedoissa:

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/0cf23cd0-4d9a-4c7c-af96-2013f3e5ce29)


### Virkailijaliittymä

#### ID ja tagi jokaiselle MARC-huomautuskentälle

Jokaiselle MARC-huomautuskentälle on lisätty ID ja tagi, jolloin niiden ulkoasua voi helpommin muokata IntranetUserCSS:llä.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/1924f8c0-b932-4e4f-93a7-aa11d17f8108)


#### Uusi käyttäjäoikeus kirjautumiskirjaston vaihtamiseen

Käyttäjäoikeuksiin on lisätty uusi oikeus loggedinlibrary, jolla voidaan määrittää, saako virkailija vaihtaa kirjautumiskirjastonsa.

Tarkistettava konversiossa, tuleeko tähän oikeuteen valinta oletuksena vai ei.

#### Taustatöihin indeksointeihin näkyviin tietuenumerot

Taustatöissä Elasticsearchin uudelleenindeksoinnissa raportti-osioon tulee jatkossa tietueen numero, jota indeksointi koskee.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/f53b66ce-8254-4643-ae6e-fc2f04f1d9ae)

#### Uusi Preservation eli Käsittelyerät -toiminto

Kohaan on lisätty uusi Preservation eli Käsittelyerät -toiminti, jolla voi seurata nidejoukkoja erilaisissa käsittelytapahtumissa kuten esim. sitomoon vienneissä, digitoitavana olevista, muovitettavista yms.

Nidejoukko viedään ensin odotuslistalle, josta ne lisätään käsittelyerään, jolloin niille tulee määritetty notforloan-arvo. Kun erä on "valmis", "lähetetään" se kohteeseensa. Kun erän niteet ovat saaneet käsittelynsä, "vastaanotetaan" ne taas. Niteen notforloan-arvo ei poistu, vaan se kannattaa määrittää poistumaan palautuksessa UpdateNotForLoanStatusOnCheckin -järjestelmäasetuksella.

Käsittelyeristä voi tulostaa myös halutessaan kuitteja.

#### Viimeisin asiakas -toimintoon mahdollisuus näyttää useampi edellinen asiakas

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/91171fcb-421c-4636-8b80-b25746e54892)

showLastPatron -järjestelmäasetuksen kaveriksi on tullut lisäksi showLastPatronCount-asetus, jolla voi määrittää, kuinka monen edellisen asiakkaan tiedot valikossa näytetään.

#### Hakupalkkiin näkyviin valitun toiminnon kuvake

Hakupalkkiin on lisätty näkyviin valitun toiminnon nimen lisäksi myös sen kuvake:
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/8d9e4ae8-8c31-418b-8420-bd0cc329be19)

#### Kirjastovalinnan pakotus kirjautumiseen

ForceLibrarySelection-järjestelmäasetukseen valitaan, pitääkö käyttäjän valita kirjautuessa kirjasto.





### Työkalut

#### Näkyvämpi korostus tietueisiin, joita ei voi erämuokata/poistaa

Erämuokkauksiin ja -poistoihin tulee näkyvämmin esille, mikäli tietuetta ei voi poistaa tai muokata. Kyseiset rivit ovat keltaisia ja ensimmäisessä sarakkeessa on punainen X (jos hiiren vie sen päälle, näkee syyn, miksei toimintoa voi tehdä)

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/80d8a18e-625f-4b60-9d77-2b2391fddab3)

#### Niteiden muokkaukseen eräajona mahdollisuus merkitä niteet palautetuksi

Niteiden erämuokkaukseen on lisätty toiminto, jolla niteen voi merkitä palautetuksi eli poistaa asiakkaan lainoista palauttamatta. Tällöin nide ei jää kiinni varauksiin eikä sen sijainti muutu.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/d884dd9c-1d1a-43f7-ab13-a2841386f732)

#### Sivut-toiminnosta pois "Näyttöjärjestys"-vaihtoehto turhana

Sivut-toiminnosta on poistettu _Näyttöjärjestys_-vaihtoehto turhana.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/2484649c-97c0-4768-8f4b-95329351236e)


#### Tietueiden erämuokkaukseen linkki MARC-muokkauspohjiin

Jos yhtään MARC-muokkauspohjaa ei ole lisätty, tulee nyt tietueiden erämuokkaus-sivulle mennessä näkyville nappula/linkki pohjan lisäystoimintoon.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/a28b790d-b366-4608-9a0e-e93f3764bc46)

#### Niteiden erämuokkauksen tulostaulukko vietäväksi

Niteiden erämuokkauksen tulostaulukko taustatöissä on nyt mahdollista viedä samaan tyyliin kuin muutkin taulukot.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/10f33c13-d356-4b31-ad40-21c49eebe44e)

#### Eräpäivien siirtoon eräajona mukaan nidetyyppi

Eräpäivien siirto eräajona -työkaluun on lisätty rajausvaihtoehtoihin mukaan myös nidetyyppi. [Bugi 26978](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26978)

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/3bcc2051-fd9e-4d59-8a21-a74a6b0acba9)

#### HTML-muokkauksiin vaihtoehtoja lisätä tietoja virkailijaliittymän sivuille

Työkaluihin HTML-muokkauksiin on lisätty virkailijaliittymää varten uusia kohteita, joihin voi lisätä omaa tekstiä tai ohjeistusta.

* StaffAcquisitionsHome: adds content at the bottom of the acquisitions module home page
* StaffAuthoritiesHome: adds content at the bottom of the authorities module home page
* StaffCataloguingHome: adds content at the bottom of the cataloguing module home page
* StaffListsHome: adds content at the bottom of the lists module home page
* StaffPatronsHome: adds content at the bottom of the patrons module home page
* StaffPOSHome: adds content at the bottom of the point of sale module home page
* StaffSerialsHome: adds content at the bottom of the serials module home page

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/cabdea82-e0e3-48c8-804e-3db63270c5d2)
![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/5bd4b66e-da5f-4504-809b-3065430f937f)

#### MARC-kentät oikeaan järjestykseen, kun kenttä lisätään Tietueiden muokkaus eräajona -työkalulla

MARC-kentät menevät nyt oikeaan järjestykseen, kun tietueelle lisätään kenttiä tietueiden muokkauksella eräajolla.


### Autentikointi

#### Kaksivaiheisen kirjautumisen tunnisteen vanhenemisaika säädettäväksi

Kaksivaiheisen kirjautumisen tunniste on voimassa 30 sekuntia, jonka jälkeen se vanhenee. Kohaan lisättiin koha-confiin mahdollisuus säätää tunnisteen vanhenemisaikaa tarvittaessa pidemmäksi.

[Bugi 30843](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30843)

### Bugikorjauksia

#### Poistetun tietueen tiedot säilytetään tilauksen tiedoissa

Tilaus-tauluun on lisätty uusi sarake deleted_biblionumber, johon säilötään tietueen biblionumber, jos tilaukseen liittyvä tietue poistetaan. Tämä yksinään ei vielä auta siihen, että poistetun tietueen nimekettä ei näy tilauskorissa. Siitä on erillinen bugiraportti.

#### Tilauksia tilin mukaan -raportin päivämäärät

Tilauksia tilin mukaan -raportin päivämäärät näkyvät tällä hetkellä iso-muodossa (vvvv-kk-pp), se on korjattu näkymään päivämäärämuotovalinnan mukaiseksi.

#### Asiakastyyppien ylläpidosta puuttuu Sarakkeet-valikosta sarakkeita

Asiakastyyppien ylläpidosta puuttuu nykyisessä versiossa Sarakkeet-valikosta sarakkeita. Ne on lisätty näkyville.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/a809e14b-52b7-42c4-b076-705c634822ad)

#### Myöhässä olevien lainojen määrä asiakashaussa

Asiakashaussa näkyy asiakkaan kohdalla hänen lainojensa määrä ja kuinka monta niistä on myöhässä. Jossain päivityksessä näkymä on muuttunut niin, että sarakkeessa näytetään vain myöhässä olevien määrä, jos niitä on. Se on nyt korjattu takaisin näyttämään myös asiakkaan kaikkien lainojen määrä.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/3b984195-0bb8-4333-9562-228fc7120c59)
