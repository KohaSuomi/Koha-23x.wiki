## Asiakastiedot

### Suositeltavat


```
/* Säädä Viesti asiakkaalle -viestin väriä */
#messages.circmessage span { color:#009900; font-weight: bold;}
#messages.circmessage span.circ-hlt { color:#cc0000; }
```

```
/* Piilota Tiedot-sivulla Alternative contact / Vaihtoehtoinen yhteys -osio */ 
#patron-alternative-contact,
#patron-alternative-contact + div { display:none; }
```


```
/* Piilota asiakkaan tiedot -sivulta Alternate address/ Vaihtoehtoinen osoite -osio */
#patron-alternate-address,
#patron-alternate-address + div { display:none; }
```


```
/* Piilota asiakkaan muokkauksessa Yhteystiedot-boksista vihjeet näkyvistä */ 
fieldset#memberentry_contact.rows div.hint { display: none; }
```


```
/* Asiakkaan tiedot -sivulla lainat-taulu */
/* Piilota Poista myöhästymismaksut palautettaessa -täppä */
#pat_moremember #issues-table label[for="exemptfine"] { display:none; }
#pat_moremember #issues-table input#exemptfine { display:none; }
```


```
/* Lainaus-sivulla Asiakkaan lainat-taulu */
/* Piilota Poista myöhästymismaksut palautettaessa -täppä */
#circ_circulation #issues-table label[for="exemptfine"] { display:none; }
#circ_circulation #issues-table input#exemptfine { display:none; }
```


```
/* Piilota asiakkaan tiedot -näytöltä osioiden muokkaa-napit. Jatkossa muokkaus onnistuu vain yläreunan Muokkaa-napista */
body#pat_moremember a[href*="&step="] { display: none; }
```


```
/* Kirjoitussuojaa sotu-avain kenttä asiakkaan muokkauksessa. Vaihda patron_attr-kohtaan sopiva numero kimpan mukaan. */
body#pat_memberentrygen.pat textarea#patron_attr_3 { pointer-events: none; }
```


```
/* Piilota Ei asiakas -takaaja -kohta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat fieldset#non_patron_guarantor.rows { display:none; }
```


```
/* Säädä Lisää viesti -popupissa valikon leveys kapeammaksi lainaus- ja tiedot-näytöillä */
body#pat_moremember.pat.modal-open select#select_patron_messages { width: 556px; }
body#circ_circulation.circ.modal-open select#select_patron_messages { width: 556px; }
```


```
/* Piilota ennakkoilmoituksen valinnasta 0 päivän keston. Käy lisäksi valitsemassa asiakastyyppien ylläpidossa asiakastyyppien viestiasetuksiin jotain muuta kuin 0 oletukseksi. Valinta tehtävä kaikille asiakastyypeille erikseen. */
body#pat_memberentrygen.pat fieldset#memberentry_messaging_prefs.rows option[value='0'] { display:none; }
```


```
/*Käyttäjänimi-kentän piilotus salasananvaihto-sivulla*/
/* /cgi-bin/koha/members/member-password.pl?member=?????? */
form[action="/cgi-bin/koha/members/member-password.pl"] ol li:nth-child(1) {
  display: none;
}
```

Suositeltava, koska näistä ei saa tulla lainakieltoa:
```
/* Piilota Käyttäjätilin huomautukset asiakaslomakkeelta (Tarkista osoite ja Kadonnut kortti) */ 
#pat_memberentrygen #memberentry_account_flags { display:none; }
```

### Vapaaehtoiset


```
/* Piilota Näytä takaajalle lainat ja Näytä takaajalle maksut -tiedot asiakkaan Tiedot-sivulta */
#patron-privacyguarantor + li { display: none; }
#patron-privacyguarantor { display: none; }
```

Muuttunut versioon 23.11:
```
/* Piilota asiakastietojen tulosta-valikosta Asiakastietojen yhteenveto */ 
body#pat_moremember.pat ul.dropdown-menu li:nth-child(1) a.printslip {display: none}
body#circ_circulation.circ ul.dropdown-menu li:nth-child(1) a.printslip { display: none; }
```

Muuttunut versioon 23.11:
```
/* Piilota asiakastietojen tulosta-valikosta Tulosta erääntyneet */ 
body#pat_moremember.pat ul.dropdown-menu li:nth-child(4) a#print_overdues { display: none; }
body#circ_circulation.circ ul.dropdown-menu li:nth-child(4) a#print_overdues { display: none; }
```


```
/* Piilota Tarkasta edelliset lainat -kohta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat label[for="checkprevcheckout"] { display:none; }
body#pat_memberentrygen.pat select#checkprevcheckout { display:none; }
```


```
/* Piilota asiakkaan tiedot -sivulta "Tarkasta edelliset lainat" -kohta */
body#pat_moremember.pat li#patron-checkprev { display: none; }
```

Tutkittava, voisiko Salasana vanhenee -kenttää hyödyntää.
```
/* Piilota kirjautumistunnusosio asiakaslomakkeelta */ /* Toimii 16.5.2022 MLI */ /* BorrowerUnwantedFields-asetuksella saa userid:n ja passwordin piiloon, mutta ei Salasana vanhenee -kenttää. */
body#pat_memberentrygen.pat fieldset#memberentry_userid.rows { display: none; }
```


```
/* Piilota Ensisijainen yhteydenottotapa -valinta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat select#primary_contact_method.noEnterSubmit { display: none; }
body#pat_memberentrygen.pat label[for="primary_contact_method"] { display: none; }
```


```
/* Noutomuistutuksen piilotus asiakkaan muokkauksesta */
body#pat_memberentrygen #memberentry_messaging_prefs table tbody tr:last-child { display:none; }
```


```
/* Noutomuistutuksen piilotus tiedot-sivulta */
body#pat_moremember #patron-messaging-prefs table tbody tr:last-child { display:none; }
```


```
/* Piilota asiakkaan ikä tiedot-näytöllä */
body#pat_moremember.pat span.age_years { display: none; }
```


```
/* Asiakkaan viestiasetukset, ennakkoilmoituksen viive-vaihtoehdoista arvot 0 ja 8-30 piiloon */
body#pat_memberentrygen.pat [name="2-DAYS"] :is([value='0'], [value='8'], [value='9'], [value='10'],
 [value='11'], [value='12'], [value='13'], [value='14'], [value='15'], [value='16'], [value='17'], [value='18'], [value='19'], [value='20'],
 [value='21'], [value='22'], [value='23'], [value='24'], [value='25'], [value='26'], [value='27'], [value='28'], [value='29'], [value='30']) { display:none; }
```

## Maksut

### Suositeltavat

```
/* Piilota Luo hyvitys -välilehti asiakkaan maksuista */
li.manualcredit { display: none; }
body#pat_paycollect.pat a[href*="/cgi-bin/koha/members/mancredit.pl"] {
  display: none;}
```


```
/* Piilota alennus, peruuta veloitus, luo hyvitys ja mitätöi maksutapahtuma -napit asiakkaan tilitapahtumat sivulta */
body#pat_borraccount button.discount-action { display: none; }
body#pat_borraccount button.cancel-action { display: none; }
body#pat_borraccount button.refund-action { display: none; }
body#pat_borraccount a.void-action { display: none; }
```

### Vapaaehtoiset

```
/* Piilota maksutyyppejä asiakkaan lisää maksu -toiminnosta */
body#pat_maninvoice.pat option[value='NEW_CARD'] { display:none; }
body#pat_maninvoice.pat option[value='LOST'] { display:none; }
```


## Lainaus ja palautus

### Suositeltavat

Suositeltava, parantaa suorituskykyä:
```
/* Piilota Näytä aina lainat reaaliaikaisesti / Always show checkouts immediately -täppä. Piilottaa sekä lainaus- että tiedot-näytöltä. */
body#circ_circulation.circ input#issues-table-load-immediately { display: none; }
body#circ_circulation.circ label[for="issues-table-load-immediately"] { display: none; }
body#pat_moremember.pat input#issues-table-load-immediately { display: none; }
body#pat_moremember.pat label[for="issues-table-load-immediately"] { display: none; }
```


```
/* Piilota uusinta-nappi lainaus- ja palautus -näkymässä */
body#circ_circulation-home a[href="/cgi-bin/koha/circ/renew.pl"] {
display: none;
}
```

Muuttunut versioon 23.11:
```
/* Piilota Palautukset-sivulla palautusasetukset - varmista, ettei piilota muita vastaavia asetussäätöjä. */
body#circ_returns.circ i.fa-solid.fa-sliders { display: none; }
body#circ_returns.circ div#forgive-overdue-fines.circ-setting { display: none; }
body#circ_returns.circ div#book-drop-mode.circ-setting { display: none; }
body#circ_returns.circ div.forgive-manual-hold-fees.circ-setting { display: none; }
```

```
/* Piilota varausruudusta asiakkaan yhteystiedot, kun käytössä automaattinen varauksen kiinni jääminen */ 
body#circ_returns.circ div.dialog.message.hold-auto-filled ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ li.patronaddress1 { display: none; } 
body#circ_returns.circ li.patroncity { display: none; } 
body#circ_returns.circ a#boremail { display: none; }
```

```
/* Piilota varauksen popparista asiakkaan yhteystiedot, kun varausten automaattinen kiinni jääminen ei ole päällä. */
body#circ_returns.circ.modal-open ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ.modal-open ul li:nth-child(5) { display: none; }  /* Kuljetettava muualle, sähköpostiosoite piiloon */
body#circ_returns.circ.modal-open li.patronaddress1 { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open li.patroncity { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open a#boremail { display: none; } /* Varaus palautuskirjastossa, sähköpostiosoite piiloon */
```

```
/* Piilota varauksen palauttamisen yhteydessä popparista Älä huomioi -nappi, noudettavana olevan varauksen palautuksen yhteydessä popparista Poista varaus -nappi ja Peru kuljetus -nappi. Käytössä on varausten automaattinen kiinni jääminen. */
body#circ_returns.circ.modal-open button.btn.btn-default { display: none; } 
body#circ_returns.circ.modal-open button.btn.btn-default.deny.cancel-hold { display: none; } 
body#circ_returns.circ.modal-open button.btn.btn-default.approve { display: initial; }
body#circ_returns.circ.modal-open button.btn.btn-default.print { display: initial; }
body#circ_returns.circ.modal-open button.btn.btn-default.deny { display: initial; }
body#circ_returns.circ.modal-open button.btn.btn-default.submit.openWin { display: initial; }
```

### Vapaaehtoiset

```
/* Säädä Laskutettu-merkintä palautuksessa isommaksi */
p.problem.ret_nflupdate { font-weight: 500; font-size: 22px; }
```

Uusi versioon 23.11. Jos Palauta-sarake on piilossa, kannattaa myös Palauta valitut niteet -nappula piilottaa.
```
/* Piilota Palauta valitut niteet -nappula asiakkaan lainat -taulussa */
body#circ_circulation.circ button#CheckinChecked.btn.btn-default { display: none; }
body#pat_moremember.pat button#CheckinChecked.btn.btn-default { display: none; }
```

### Epäselvät

Piilota "Älä lainaa ja tulosta kuitti" -nappula lainauksessa

Jos lainattavaan teokseen on varaus, antaa Koha ilmoituksen, jossa ilmoitetaan varauksesta ja pitää päättää, mitä tehdään. Yksi vaihtoehto on "Älä lainaa ja tulosta", joka tulostaa varauksen infokuitin (hold_slip). Varaus ei kuitenkaan jää kiinni eikä nide mene kuljetustilaan, joten kuitti on turha ja aiheuttaa ennemminkin hämmennystä, kun siihen tulostuu asiakkaan tiedot ja varauksen viimeinen voimassaolopäivä (yleensä parin vuoden päässä). Alla olevalla rimpsulla saa napin piiloon.

Versio 22.11
Tarpeellisuus: Vapaaehtoinen

/* Piilota Älä lainaa ja tulosta kuitti -nappula */
body#circ_circulation.circ button.print { display: none; }

Versiossa 23.11:

Jos varaus on lainauskirjastossa, 
* tulostuu infokuitti, mutta ilman viimeistä noutopäivää
* niteen sijaintikirjasto ei päivity

Jos varaus ei ole lainauskirjastossa
* tulostuu kuljetuskuitti
* varaus menee kuljetettavaksi noutokirjastoon
* nide ei mene kuljetettavaksi noutokirjastoon

## Asiakashaku

### Suositeltavat

Muuttunut versioon 23.11:
```
/* Säädä Selaa sukunimen mukaan -kohdan kirjaimet isommaksi ja harvemmaksi */
#pcard_members_search div.browse a,
body#pat_member.pat div.browse a {
  padding:0 0.35em;
  font-size:larger;
}
```


```
/* Säädä Selaa sukunimen mukaan -kohdan kirjaimien taustaväri toiseksi, kun hiiri viedään kirjaimen kohdalle */
#pcard_members_search .browse a:hover,
#pat_member .browse a:hover {
  background-color: #f3f4f4;
}
```


```
/* Piilota asiakashaun määrävalikosta "Kaikki"-vaihtoehto*/
#memberresultst_length select option:last-child { display: none; }
```


```
/* Piilota Asiakkaan pikalisäys -nappi */
body#pat_member.pat div#quick-add-new-patron-button.btn-group { display: none; }
```


### Vapaaehtoiset

Muuttunut versioon 23.11:
```
/* Piilota Asiakkaat-sivulla hausta osoite-hakuvaihtoehto */
body#pat_member #searchfieldstype option[value='full_address'] { display:none; }
body#pat_member #searchfieldstype_filter option[value='full_address'] { display:none; }
```


```
/* Piilota asiakashausta valikosta Lajittelu-vaihtoehdot */
body#pat_member.pat select#searchfieldstype_filter option[value='sort1'] { display:none; }
body#pat_member.pat select#searchfieldstype_filter option[value='sort2'] { display:none; }
```

## Tiedonhaku

### Suositeltavat

```
/* Rivien otsikot boldilla perustiedot-näytöllä. Selkeyttää näkymää. */
.results_summary .label { color: #333; font-weight: bold }
body#catalog_detail.catalog h5.author { font-weight: bold }
```

### Vapaaehtoiset

```
/* Piilota perustiedot-näytöltä kentät 336-338 */
body#catalog_detail #content_type.results_summary { display: none; }
```

```
/* Piilota perustiedot-näytöltä Osakohteet ja Näytä osakohteet -kohta kuvailutietojen osiosta. */
body#catalog_detail span.results_summary.analytics.analytic_monograph { display: none; }
body#catalog_detail span.results_summary.analytics.analytic_undefined { display: none; }
```

```
/* Piilota Toimenpide-huomautus 583-kenttä perustiedot-näytöltä */
span.results_summary.actionnote { display: none; }
```

```
/* Tarkan haun Lisärajaukset-laatikon piilotus */ /* Toimii 17.2.2023 MLI */ /* Jos tämän laittaa päälle, menettää valikoihin lisätyt hakuehdot */
#catalog_advsearch #subtype { display:none; }
```

```
/* Piilota inventaarionumero-sarake nidehaun tuloksissa */
body#catalog_itemsearch.catalog td:nth-child(13) { display: none; }
body#catalog_itemsearch.catalog th#item_inventoryno { display: none; }
```

### Epäselvät

En saa kansikuvan kokoa säätymään.

Säädä kansikuvan kokoa

Alla on kolme versiota, joilla voi säätää kansikuvien kokoa. Ensimmäinen versio vaikuttaa sekä hakutuloslista-sivulle että perustiedot-sivulle. Toinen vaikuttaa vain hakutulostilsta-sivulle ja kolmas perustiedot-näytölle.

Tarpeellisuus: Suositeltava
Versio 22.11

Hakutuloslistalle ja perustiedot-näytölle:

/* Säädä hakutuloslistan ja perustiedot-näytön kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */
.bookcoverimg {
  width: 150px;
}

Vain hakutuloslistalle:

/* Säädä hakutuloslistan kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */
body#catalog_results.catalog .bookcoverimg {
  width: 150px;
}

Vain perustiedot-näytölle:

/* Säädä perustiedotnäytön kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */
body#catalog_detail.catalog .bookcoverimg {
  width: 270px;
}


## Varaukset

### Suositeltavat

```
/* Piilota varauksen teko -sivulta asiakkaiden selaaminen sukunimen mukaan */
body#circ_request.catalog div.browse { display: none; }
```

Muuttunut versiossa 23.11:
```
/* Piilota "Näytä aina varaukset" -täppä varauksenteko-sivulla, koska se ei toimi Koha-Suomi-muutosten vuoksi. */
body#circ_request.catalog label[for="always_show_holds"] { display:none; }
body#circ_request.catalog input#always_show_holds { display:none; }
body#circ_request.catalog a#show_holds_now.btn.btn-default { display:none; }
```

```
/* Säädetään sitä, kuinka leveä näytön pitää olla, että taulukoista piilotetaan siirtyminen sivulta toiselle sivunumeroiden perusteella esim. varaustenteko-sivulla. Eli piilotetaan numerolinkit. */
@media only screen and (min-width: 1000px) {
    .dataTables_wrapper
        .dataTables_paginate
            span
                .paginate_button,
    .dataTables_wrapper
        .dataTables_paginate
            span
                .ellipsis {
                    display: inline-block;
                }
}
```


### Vapaaehtoiset

```
/* Lisää varauksenteko-sivulle huomautus valita noutokirjasto niteen kohdalta, jos tehdään nidevaraus. */
body#circ_request.catalog div.top.pager:after {
  content: "Valitse noutokirjasto niteen kohdalta, jos teet nidevarauksen.";
  color:red;
}
```


## Ei enää tarpeen

```
/* Tasaa otsikko ja tieto perustiedot-näytöllä samalle tasolle */
.label { vertical-align: inherit; }
```

```
/* Säädä perustiedot-näytön fonttikokoja isommaksi*/
#catalogue_detail_biblio { font-size:larger; }
```
