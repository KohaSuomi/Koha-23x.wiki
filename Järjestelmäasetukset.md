# Uudet järjestelmäasetukset

Pvm | Muutos
--- | ---
22.2.2024 | Lisätty suositus kaikille uusille järjestelmäasetuksille.

## Versio 23.05

### ActionLogsTraceDepth

Asetuksella saa tallennettua action_logs-tauluun uuteen trace-sarakkeeseen tarkemmin tiedon, missä päin Kohaa toiminto on tehty.

action_id | timestamp | user | module | action | object | info | interface | script | trace
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- 
34 | 2023-08-22 10:01:04 | 51 | CIRCULATION | RETURN | 19 | 193 | intranet |   | [{"line":2476,"package":"C4::Circulation","subroutine":"C4::Log::logaction","filename":"/kohadevbox/koha/C4/Circulation.pm"},{"package":"CGI::Compile::ROOT::kohadevbox_koha_circ_returns_2epl","line":359,"subroutine":"C4::Circulation::AddReturn","filename":"/kohadevbox/koha/circ/returns.pl"},{"filename":"/kohadevbox/koha/circ/returns.pl","subroutine":"(eval)","package":"CGI::Compile::ROOT::kohadevbox_koha_circ_returns_2epl","line":2}]
35 | 2023-08-22 10:01:44 | 51 | CIRCULATION | ISSUE | 19 | 193 | intranet |   | [{"subroutine":"C4::Log::logaction","filename":"/kohadevbox/koha/C4/Circulation.pm","line":1806,"package":"C4::Circulation"},{"subroutine":"C4::Circulation::AddIssue","filename":"/kohadevbox/koha/circ/circulation.pl","package":"CGI::Compile::ROOT::kohadevbox_koha_circ_circulation_2epl","line":402},{"package":"CGI::Compile::ROOT::kohadevbox_koha_circ_circulation_2epl","line":2,"filename":"/kohadevbox/koha/circ/circulation.pl","subroutine":"(eval)"}]

Asetukseen asetetaan numero sen mukaan, kuinka "syvälle" halutaan seurata. Esimerkissä taso on 3.

Suositus: Tuotannossa 0 eli pois päältä. Tarvittaessa ongelmia etsittäessä testikantaan taso 2, mutta sinnekin normaalitilanteessa 0.

### AuthorityXSLTOpacDetailsDisplay

Asetuksella voi määrittää, käytetäänkö OPACissa auktoriteettien näyttämisessä XSLT:tä ja mistä määritykset haetaan.

Suositus: Ei merkitystä, koska OPAC ei ole käytössä

### AutomaticConfirmTransfer

Korvaa AutomaticWrongTransfer-järjestelmäasetuksen.

Suositus: sama kuin aiemminkin

### CatalogConcerns

Asetuksella saa päälle "Kuvailutietueiden virheet" -toiminnon, jolla virkailijat (ja asiakkaat opacissa) voivat ilmoittaa kuvailutietuissa olevista virheistä. Kun asetus on päällä, tulee etusivulle uusi osio, jossa ilmoituksia voi hallita.

Suositus: Kimpan valinnan mukaan

### CatalogerEmails

Asetukseen määritetään, mihin sähköpostiosoitteeseen lähetetään ilmoitus kuvailutietueiden virheilmoituksista ja niiden muutoksista.

Suositus: Kimpan valinnan mukaan

### ContentWarningField

Asetuksessa voi määrittää, mihin MARC-kenttään voi tallentaa sisältövaroituksia (content warning).

Suositus: Ei tarpeellinen Suomen kuvailusääntöjen perusteella

### EmailFieldPrecedence

Asetuksella voi määrittää, mitä kenttiä katsotaan ja missä järjestyksessä, kun [EmailFieldPrimary](https://koha-community.org/manual/23.05/en/html/patronspreferences.html#emailfieldprimary-label)-asetuksessa (tällä hetkellä asetuksen nimi on AutoEmailPrimaryAddress) on valittuna "ensimmäistä kelvollista".

Suositus: email

### EmailFieldPrimary

Korvaa AutoEmailPrimaryAddress-järjestelmäasetuksen.

Suositus: Sama kuin ennenkin eli sähköposti

### HoldsQueuePrioritizeBranch

Asetuksella voi määrittää priorisoidaanko varaus varausjonoraportilla, kun asiakkaan kotikirjasto vastaa joko niteen kotikirjastoa/sijaintikirjastoa.

Suositus: Ei suositusta

### LinkerConsiderThesaurus

Asetuksella määritetään, verrataanko 6xx-kenttien arvoja auktoriteetti-thesaurukseen. Niitä voi olla useampi.

Suositus: Meillä ei ole käytössä auktoriteetti-tesauruksia, joten ei.

### OpacCatalogConcerns

Asetuksella määritetään, voiko OPACin käyttäjät tehdä ilmoituksia kuvailutietueiden virheistä.

Suositus: Opac ei ole käytössä, joten ei merkistystä.

### OPACShowSavings

Asetuksella voidaan laittaa päälle OPACissa toiminto, joka laskee asiakkaan "säästämän" summan, kun hän lainannut teokset ostamisen sijaan. Summa lasketaan käyttäen niteiden korvaushintaa.

Suositus: Opac ei ole käytössä, joten ei merkistystä.

### PrivacyPolicyConsent

Asetuksella voi määrittää, pitääkö asiakkaan hyväksyä yksityisyyskäytäntö OPACiin kirjautuessa. Asetus voi olla "pakottava", "salliva" tai pois päältä. Jos päällä on pakottava, asiakkaan on pakollista hyväksyä yksityisyyskäytäntö, jotta voi käyttää OPACia. Jos se on salliva, pääsee kirjautumaan ilman hyväksyntää.

Suositus: Opac ei ole käytössä, joten ei merkistystä.

### StripWhitespaceChars

Asetuksella voi määrittää poistetaanko kuvailutietueen MARC-kentistä ylimääräiset välilyönnit, sarkaimet ja rivivaihdot. Asetus ei vaikuta kiinteämittaisiin kenttiin.

[StripWhitespaceChars](https://koha-community.org/manual/23.05/en/html/catalogingpreferences.html#stripwhitespacechars)

Suositus: Poista

### UpdateNotForLoanStatusOnCheckout

Meille vanha asetus, jolla voi määrittää, mitä tapahtuu niteiden notforloan-tilalle lainaamisen yhteydessä.

Suositus: Kuten ennestään

## Versio 23.05.02

### DefaultPatronSearchMethod

Asetuksella määritetään, käytetäänkö asiakashaussa Alkaa- vai Sisältää-hakua.

Suositus: Sisältää

## Versio 23.11

### Uudet järjestelmäasetukset

#### AcquisitionsDefaultEMailAddress

Asetukseen voi määrittää sähköpostiosoitteen, jota käytetään lähettäjäosoitteena, kun lähetetään viestejä tilauksista ja niiden reklamaatioista. Jos tämä on tyhjä, käytetään ensimmäistä määritettyä osoitetta näistä: kirjaston osoite, KohaAdminEmailAddress.

Suositus: Kimpan valinnan mukaan tai tyhjä

#### AcquisitionsDefaultReplyTo

Asetukseen voi määrittää sähköpostiosoitteen, jota käytetään vastausoitteena, kun lähetetään viestejä tilauksista ja niiden reklamaatioista. Jos tämä on tyhjä, käytetään ensimmäistä määritettyä osoitetta näistä: kirjaston vastausosoite, kirjaston osoite, ReplytoDefault, KohaAdminEmailAddress.

Suositus: Kimpan valinnan mukaan tai tyhjä

#### AdditionalFieldsInZ3950ResultAuthSearch

Asetuksessa voi määrittää, mitä lisäkenttiä näytetään, kun haetaan auktoriteettejä Z39.50-haulla.

Suositus: Kimpan valinnan mukaan tai tyhjä

#### AuthorLinkSortBy

Asetuksella määritetään, mihin järjestykseen auktoriteettien hakututulokset järjestetään, kun klikataan auktoriteettilinkkiä esim. perustiedot-näytöllä.

Suositus: Ei merkitystä

#### AuthorLinkSortOrder

Liittyy yllä olevaan asetukseen. Määrittää, järjestetäänkö tulokset nousevasti vai laskevasti.

Suositus: Ei merkitystä

#### AutomaticCheckinAutoFill

Asetuksella määritetään, täyttyvätkö varaukset automaattisesti, kun käytetään automaattista palautustoimintoa eli misc/cronjobs/automatic_checkin.pl ajastettua ajoa.

Suositus: Älä salli, koska toimintoa tuskin otetaan missään käyttöön


#### CalculateFundValuesIncludingTax

Asetuksella määritetään, lasketaanko budjetissa Käytetty ja Tilattu -sarakkeiden summiin mukaan verot. Jos tähän laittaa, että lasketaan, ohittaa se toimittajan tietoihin tehdyn määrityksen (oli se mitä vaan).

Suositus: Älä sisällytä, koska budjetit ovat verottomia

#### CancelOrdersInClosedBaskets

Asetuksella määritetään, voiko suljettujen tilauskorien tilauksia perua. Jos tähän laittaa, että voi perua, ei tarvitse ensin avata tilauskoria ensin.

Suositus: Salli

#### ChildNeedsGuarantor

Asetuksella määritetään, pitääkö taattavaksi määritetyllä asiakastyypillä olla pakollisena takaajatieto. Asetus on ollut meillä jo ennestää ja se on nyt saatu myös yhteisöön.

Suositus: Kuten aiemmin

#### CookieConsent

Asetuksella määritetään, vaaditaanko käyttäjää hyväksymään evästesuostumuksen virkailijaliittymässä ja verkkokirjastossa.

Suositus: Älä vaadi

#### CookieConsentedJS

Tähän asetukseen lisätty JavaScript-koodi ajetaan, jos CookieConsent-asetus on määritetty päälle.

Suositus: Jätä tyhjäksi

#### DefaultAuthorityTab


Asetuksella määritetään, mille välilehdelle avataan oletuksena, kun tarkastellaan auktoriteettitietuetta.

Suositus: 00x

#### EmailPatronWhenHoldIsPlaced

Asetuksella valitaan, lähetetäänkö asiakkaalle sähköposti, kun hänelle tehdään varaus.

Suositus: Kimpan päätöksen mukaan

#### ForceLibrarySelection

Asetuksella valitaan, pakotetaanko käyttäjä valitsemaan kirjautumiskirjaston kirjautuessa.

Suositus: Älä pakota

#### ILLModuleDisclaimerByType

Kaukolaina-moduuliin liittyvä asetus, jolla voi määrittää materiaalityyppikohtaisia vastuunrajauslausekkeita.

Suositus: Ei merkitystä, ei käytössä

#### ILLPartnerCode

Asetuksella voi määrittää, minkä asiakastyypin asiakkaat voivat tehdä kaukolainapyyntöjä.

Suositus: Ei merkitystä, ei käytössä

#### LoadCheckoutsTableDelay

Asetuksella voi määrittää viiveen siihen, kuinka nopeasti lainat ladataan näkyville, kun käytössä on "Näytä aina lainat reaaliaikaisesti" -täppä.

Suositus: Testattava kimpoissa, joissa toimintoa halutaan käyttää

#### OpacTrustedCheckout

Asetuksella pystyy määrittämään Kohan verkkokirjastoon päälle asiakkaille lainausmahdollisuuden. Eli he pystyvät lainaamaan verkkokirjastoon kirjauduttuaan itse ilman automaatteja tai virkailijaa.

Suositus: Ei merkitystä, opac ei ole käytössä

#### PreservationModule

Asetuksella laitetaan päälle Käsittelyerät-toiminto. Sillä pystyy luomaan eriä esim. sitomoon tai muovitettavaksi lähetettäville nide-erille ja muuttamaan niiden ei lainata -tilan eränä toiseksi.

Suositus: Kimpan päätöksen mukaan

#### PreservationNotForLoanDefaultTrainIn

Asetuksella määritetään oletusarvo, joka niteille annetaan, kun ne lisätään käsittelyerään.

Suositus: Kimpan päätöksen mukaan

#### PreservationNotForLoanWaitingListIn

Asetuksella määritetään oletusarvo, joka niteille annetaan, kun ne lisätään käsittelyerän odotuslistalle.

Suositus: Kimpan päätöksen mukaan

#### RedirectGuaranteeEmail

Asetuksella voi määrittää, lähetetäänkö taattavan viestit myös takaajalle. Ei ota huomioon taattavan ikää.

Suositus: Älä ota käyttöön

#### SCOLoadCheckoutsByDefault

Asetuksella määritetään, näytetäänkö Kohan itsepalvelulainauksessa automaattisesti kirjautuneen asiakkaan lainat.

Suositus: Kimpan päätöksen mukaan

#### SIP2AddOpacMessagesToScreenMessage

Asetuksella määritetään, lähetetäänkö SIP2-sanomassa asiakkaan huomautus verkkokirjasto näyttöviesti-kentässä (screen message field).

Suositus: Testattava

#### SerialsDefaultEMailAddress

Asetukseen voi määrittää sähköpostiosoitteen, jota käytetään lähettäjäosoitteena, kun lähetetään viestejä lehtitilauksista ja niiden reklamaatioista. Jos tämä on tyhjä, käytetään ensimmäistä määritettyä osoitetta näistä: kirjaston osoite, KohaAdminEmailAddress.

Suositus: Kimpan päätöksen mukaan

#### SerialsDefaultReplyTo

Asetukseen voi määrittää sähköpostiosoitteen, jota käytetään vastausoitteena, kun lähetetään viestejä lehtitilauksista ja niiden reklamaatioista. Jos tämä on tyhjä, käytetään ensimmäistä määritettyä osoitetta näistä: kirjaston vastausosoite, kirjaston osoite, ReplytoDefault, KohaAdminEmailAddress.

Suositus: Kimpan päätöksen mukaan

#### SerialsSearchResultsLimit

Asetuksella määritetään, kuinka monta hakutulosta näytetään lehtitilaushaussa Kausijulkaisut-moduulissa.

Suositus: Ei rajoitusta eli jätä tyhjäksi

#### TrackLastPatronActivityTriggers

Asetuksella valitaan, mitkä tapahtumat päivittävät asiakkaan lastseen-arvon. Aina kun valitut tapahtuu, päivitetään asiakkaan lastseen-arvo sen hetkisellä päivämäärällä ja kellonajalla.

Suositus: Kaikki muut paitsi Artikkelipyyntöä tehdessä

#### UpdateItemLocationOnCheckout

Asetuksella voi määrittää niteen hyllypaikan vaihtumaan toiseksi, kun nide lainataan. Asetukseen määritetään arvopareja, joista jos vasemmanpuoleinen vastaa lainattavaa nidettä, muutetaan hyllypaikka oikeanpuoleiseksi arvoksi.

Suositus: Kimpan päätöksen mukaan

* showLastPatronCount

Liittyy asetukseen showLastPatron. Asetuksella voi määrittää, kuinka monen edelliseen asiakkaan tiedot näytetään Viimeisin asiakas -valikossa. 

Suositus: Kimpan päätöksen mukaan

## Poistuneet järjestelmäasetukset

Seuraavat järjestelmäasetukset ovat poistuneet:

### Versio 23.05

* AutoEmailPrimaryAddress (replaced by EmailFieldPrimary)
* AutomaticWrongTransfer (replaced by AutomaticConfirmTransfer)
* GDPR_Policy (replaced by PrivacyPolicyConsent)
* ManInvInNoissuesCharge
  * Korvattu Maksutyypeissä Included in NoissueCharge-valinnalla
* RentalsInNoissuesCharge

### Versio 23.05.02

* AllowOfflineCirculation

### Versio 23.11

* AllowOfflineCirculation
* OPACResultsSidebar
* OpacMaintenanceNotice
* OpacSuppressionMessage
* PatronSelfRegistrationAdditionalInstructions
* RecordedBooksClientSecret
* RecordedBooksDomain
* RecordedBooksLibraryID
* SCOMainUserBlock
* SelfCheckHelpMessage
* SelfCheckInMainUserBlock
* TrackLastPatronActivity

