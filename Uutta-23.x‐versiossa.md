[Yhteisön version 23.05 Release notes](https://koha-community.org/koha-23-05-released/)

[Yhteisön version 23.05.02 Release notes](https://koha-community.org/koha-23-05-02-released/)

Poimintoja release noteseista

## Versio 23.05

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

### Kuvailu

#### Sisältövaroitus

ContentWarningField-järjestelmäasetuksella voidaan määrittää tietty marc-kenttä sisältämään "Sisältövaroituksen". Suositeltava kenttä on 59X. Kun kenttään kirjoittaa tietoja, näytetään se sekä tietueen perustiedot-näytöllä että hakutulosnäytöllä otsikolla "Sisältövaroitus".

Tässä on kirjoitettu varoitus 590a-kenttään.

![kuva](https://github.com/KohaSuomi/Koha-23x/assets/33121325/5ce5cf83-5035-4a1c-badd-cb0cb255e425)

#### Hakukenttä tietueen kuvailusivulle

This adds the search header to the cataloging editor page. With the recent staff interface redesign, this takes up very little space.

#### Välilyöntien, rivinvaihtojen ja sarkaimien automaattinen poisto

This adds a new system preference StripWhitespaceChars which, when enabled, will strip leading and trailing whitespace characters from all fields when cataloguing both bibliographic records and authority records. Whitespace characters that will be stripped are:

        spaces
        newlines
        carriage returns
        tabs

#### datelastseen-arvoon mukaan kellonaika

This moves the last seen date in items.datelastseen from a date to a datetime, meaning that now not only the date, but also the time will be recorded.

### Lainaus ja palautus

#### Uusinnan tyyppi talteen (automaattinen/manuaalinen)

This ensures that the type of a renewal, automatic or manual, is stored in the new column renewal_type of the checkout_renewals table.

#### Rajoitteisiin näkymään lisäämispäivä

This enhancement adds the date a restriction was added to patron restriction messages, for example: “Restricted since 31/12/2022: Patron’s account is restricted until 31/12/2022 with the explanation:…”.

#### Sähköpostikuitin uudelleenlähetys

[31448](http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31448) Add option to re-send email receipt when UseEmailReceipts is enabled

#### Maksutyyppien määrittelyyn valinta, lasketaanko se mukaan noissuecharge-rajaan

This enhancement allows a user to select which debit types should be included in deciding whether a patron should be restricted from checkouts (noissuescharge system preference). Three existing system preferences have been deleted (ManInvInNoissuesCharge, RentalsInNoissuesCharge, HoldsInNoissuesCharge) and the management of the debit types now sits in the Debit Types area of system preferences. The user can edit each debit type and select whether it should be included in the noissuescharge calculation, giving users much more flexibility over restrictions.

#### Maksuissa Tapahtumat-välilehdelle näkyviin signum (luokka)

This enhancement adds the item call number to the ‘transactions’ and ‘make a payment’ tabs in the patron’s account, if the charge is linked to a particular item.

If needed, it is possible to hide this column by going to Administration > Table settings > Patrons > Page: fines >
Table id: account-fines or Administration > Table settings > Patrons > Page: pay > Table id: pay-fines-table.


### Varaukset

#### Kokoelmakoodi holds to pull -raportille

This enhancement removes an inconsistency in the holds to pull display by adding collection code to the displayed columns.

### Viestit

#### Korin ja listan sähköpostiviesti muokattavaksi

This patch creates notices using Template Toolkit syntax for sending emails containing cart (named CART) and list (named LIST) contents. This provides libraries more flexibility around what the emails contain and means they can be more translatable.

#### MEMBERSHIP_EXPIRY-viesti myös tekstiviestinä

Send MEMBERSHIP_EXPIRY notice by SMS

### Asiakkaat

#### Lisää viesti -viestit muokattavaksi jälkikäteen

Lisää viesti -viestit muokattavaksi jälkikäteen.

#### Asiakkaiden hakusivulle mahdollisuus erämuokkaukseen

Asiakkaiden hakusivulle lisätty mahdollisuus viedä asiakkaita erämuokkaukseen.

#### Asiakkaan infoboksiin lisätty categorycodelle oma tunniste

Asiakkaan infoboksiin lisätty categorycodelle oma tunniste/luokka, jolloin sen saa halutessaan helpommin piilotettua esim. css:llä.

### Raportit

#### Tallennettujen raporttien muokkaussivulle "Tallenna ja aja" -nappula

Tallennettujen raporttien muokkaussivulle on lisätty Tallenna-napin viereen _Tallenna ja aja_ -nappula.

#### statistics-tauluun uusi sarake "interface"

statistics-tauluun on lisätty uusi sarake nimeltään _interface_, johon tallennetaan, missä liittymässä (virkailija, opac..) tapahtuma on tehty.

#### action_logs-tauluun lisätty trace-sarake

action_logs-tauluun on lisätty uusi sarake _trace_, johon voidaan tallentaa tarkemmin, missäpäin Kohaa kyseinen tapahtuma on tarkemmin ottaen tapahtunut. ActionLogsTraceDepth-järjestelmäasetukseen pitää määrittää lokituksen "syvyys" numerolla, eli esim. 3.


#### Tallennettujen raporttien muokkaukseen/lisäkseen lisätty täydennys

Tallennettujen raporttien muokkaukseen/lisäykseen on lisätty toiminto, joka täydentää/ehdottaa taulujen ja sarakkeiden nimiä sekä SQL-käskyjä (WHERE, FROM).

### SIP2

#### Maksut voidaan näyttää SIP-lainauksessa/palautuksessa

#### Näytetään vanhentuneen asiakkaan tietojen vanhentumispäivä

#### Tuki asiakkaan statukselle "liian monta kadonnutta nidettä"

### Tiedonhaku

#### Tietueen tiedot indeksissä näkyville

Elasticsearchiin lisätty ominaisuus, että käyttäjä voi katsoa tietueen indeksiin tallennetut tiedot.

#### Järjestäminen nimekkeen mukaan vain kentän 245 mukaan

This changes the behavour of title search and sorting (Title (A-Z)) in the OPAC and staff interface when using Elasticsearch or Open Search. The title search now only uses 245 (for MARC 21) and 200 (for UNIMARC). Previously other title fields may have affected the search order, for example 240$a in MARC21.

To make this change for existing installations, reset the search engine mappings (Administration > Catalog > Search engine configuration (Elasticsearch) > Reset mappings (scroll down to the bottom of the page)) and rebuild the search index (koha-elasticsearch –rebuild -d -b -a ). If you have customized the search engine configuration, remember to record or back these up BEFORE resetting the mappings.

### Kausijulkaisut

#### Uudet kausijulkaisutilat "sidottavana", "sidottu" ja "lainattavana"


### Virkailijaliittymä

#### Uusi käyttäjäoikeus kirjautumiskirjaston vaihtamiseen

This enhancement adds a new loggedinlibrary permission to allow or prevent staff members to set the library where they log in.

#### Taustatöihin indeksointeihin näkyviin tietuenumerot

#### Kuvailupohjan nimi näkyviin Perustiedot-näytölle

With this patch the MARC framework shows at the end of the bibliographic description on the catalog detail page in the staff interface.

### Työkalut

#### Näkyvämpi korostus tietueisiin, joita ei voi erämuokata/poistaa

This enhancement more clearly emphasises records that cannot be modified or deleted in the ‘Batch record deletion’, ‘Batch item modification’, and ‘Batch item deletion’ tools. Rows are now highlighted in yellow, with a red ‘X’ in the first column (hovering over the red ‘X’ shows the reason it cannot be modified or deleted).

#### Niteiden muokkaukseen eräajona mahdollisuus merkitä niteet palautetuksi

#### Sivut-toiminnosta pois "Näyttöjärjestys"-vaihtoehto turhana

#### Tietueiden erämuokkaukseen linkki MARC-muokkauspohjiin

#### Niteiden erämuokkauksen tulostaulukko vietäväksi

https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32970




### Bugikorjauksia

#### Poistetun tietueen tiedot säilytetään tilauksen tiedoissa

Tilaus-tauluun on lisätty uusi sarake deleted_biblionumber, johon säilötään tietueen biblionumber, jos tilaukseen liittyvä tietue poistetaan. Tämä yksinään ei vielä auta siihen, että poistetun tietueen nimekettä ei näy tilauskorissa. Siitä on erillinen bugiraportti.

#### Tilauksia tilin mukaan -raportin päivämäärät

Tilauksia tilin mukaan -raportin päivämäärät näkyvät tällä hetkellä iso-muodossa (vvvv-kk-pp), se on korjattu näkymään päivämäärämuotovalinnan mukaiseksi.

#### Asiakastyyppien ylläpidosta puuttuu Sarakkeet-valikosta sarakkeita

Asiakastyyppien ylläpidosta puuttuu Sarakkeet-valikosta sarakkeita. 