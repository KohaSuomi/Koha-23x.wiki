[Yhteisön version 23.05 Release notes](https://koha-community.org/koha-23-05-released/)

[Yhteisön version 23.05.02 Release notes](https://koha-community.org/koha-23-05-02-released/)

Poimintoja release noteseista

## Versio 23.05

### Hankinta

#### Usean tilauksen vastaanotto samalla kertaa


This development changes the order receive page so multiple orders can be selected and processed at once.

Selected orders can be browsed using the added ‘Next order’ and ‘Previous order’ buttons.

After editing each order, without reloading the page or having to search for them again, a convenient ‘Confirm’ button allows us to receive all orders at once.

This opens the door for new enhancements like adding default actions on all selected orders, etc.

#### Lisäkentät tilauksiin

This adds the option to add additional user defined fields to the order lines in the acquisition module. The fields can be set up as free text fields or pull down lists driven by authorised values. They can also pull information from the MARC record or allow you to create and edit a field in the MARC record.

#### Toimittajille aliakset

This allows to create aliases for a vendor. The aliases can be former names or different spellings of the name. Once added they will display on the vendor detail page. And they will be included in search when searching by a vendor’s name.

#### Toimittajille "käyttöliittymät"

This adds the ability to create interfaces for vendors.
An interface is a website, software, or portal that you use to manage orders or gather statistics from the vendor or organisation. Interfaces can also include usernames and passwords, that will be encrypted for storage, but can be decrypted and made visible in the staff interface.
The type of an interface can be set using the VENDOR_INTERFACE_TYPE authorised values category.

### Kuvailu

#### Sisältövaroitus


This new feature allows librarians to pick a note field to use to store ‘Content warnings’ about biblio records.

The new ContentWarningField system preference can be set to any MARC field, though for MARC21 an 59X is recommended. One can add said field to the frameworks and it will be displayed appropriately with the label ‘Content warning:’ in OPAC and staff interface on both detail and results pages. We hide subfield x from the OPAC as it is often used as a ‘private note’ in other note fields and we also handle turning the content of a ‘u’ subfield into a clickable link if you wish to use that. Other subfields as just displayed in line when present.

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