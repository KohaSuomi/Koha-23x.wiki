# Työjärjestys

* Disabloidaan tuotannon cronit ettei ne yritä pinkoa pystyyn liian aikaisin kontin noston jälkeen
* Otetaan checksum pois päältä
* Pysäytetään prod-roolissa olevat kontit
* Kopioidaan koha-next rootfs uudeksi koha-prod:iksi (koha-prod-next)
* Nimetään vanha koha-prod rootfs uudelleen esimerkiksi koha-prod.22x
* Nimetään koha-prod-next koha-prod:iksi
* Nostetaan prod-kontit
* Varmistetaan, että konfissa on asetus <bcrypt_setting> sekä <encryption_key>
  * jos ei, luodaan avain htpasswd -bnBC 10 "" password | tr -d ':\n' | sed 's/y/a/' ja lisätään konfiin <bcrypt_setting>/<encryption_key>
* Päivitetään tietokanta ajamalla `koha-suomi-utility/migration/updatedatabase22x_23x.pl`
* Varmistetaan, että käännökset tulevat oikeasta haarasta
* Varmistetaan, että konfissa on päivitetyt Elasticsearch-konfiguraatiotiedostolinkitykset ennen indeksointia.
* Resetoidaan mäppäykset ja ajetaan uudelleenindeksoinnit.
* Kopioidaan järjestelmäasetukset nexteiltä tuotantoon.
* Päivitetään KOHA_MASTER asetus enviin.
* Tarkistetaan tuotantojen `staffClientBaseURL` asetus ja vaihdetaan niihin oikeat osoitteet jos tarve.

# Pluginit
* Vaihdetaan tuotantoon pluginien haaraksi 23.xx (jos sellainen löytyy).
  * Finna-plugin 
  * Sotuteekki
  * OKM
  * Raportteri
* Päivitetään pluginit.

# Cronit

* pysäytetään viestiliikenne su-iltana
* ajetaan ODUE:t, PREDUEDGST ja DUEDGST viestijonoon valmiiksi maanantaina -> lähetys sitten kun viestiliikenne taas käynnistetään
* Kimppojen [asiakasviestien käynnistäminen](https://github.com/KohaSuomi/Koha-23x/issues?q=is%3Aissue+is%3Aopen+asiakasviestinn%C3%A4n+k%C3%A4ynnist%C3%A4minen+) -tiketit
* ajetaan maksut
* muistetaan tarkistaa että pluginien ym. cronjobit on linkitettu oikein cronjobs-hakemistoon

# Ratkaistavat ongelmat

* .po-filut pois Koha-hakemiston alta
* kuinka saadaan sassista konvertoidut css-filut mukaan?

# Elasticsearch

* version 6 tuki päättyy, meillä käytössä tällä hetkellä 6.8.9
* versio päivitettävä verioon 7 tai 8
* Hakutulosten järjestäminen 245-kentän mukaisesti -muutos vaatii mäppäysten resetoinnin ja uudelleenindeksoinnin ((koha-elasticsearch –rebuild -d -b -a )) Ennen kuin mäppäykset resetoidaan, pitää varmistaa, että omat muutokset mäppäyksiin on tallessa.

# Tietokantamuutokset

**23.1.2024:** Tietokannan päivitystä testattiin OUTI-nextillä. Ajoon meni noin 20 minuuttia.

Tehdään seuraavat muutokset:

## Tehdään seuraavat ajot tietokantojen päivityksen yhteydessä:

Tietokantaan ei enää hyväksytä laina- ja maksusääntöjä, joissa korvaussumma on ilmaistu muodossa "0,00". Pilkku on korvattava pisteellä.

**LISÄTTY updatedatabase22x_23x.pl-ajoon**

`Upgrade to 23.06.00.010 [15:09:16]: Bug 33028 - Fix wrongly formatted values for monetary values in circulation rules`
`ERROR - {UNKNOWN}: Circulation rules contain invalid monetary value`s

***

Muutokseen liittyvien asetusten poistaminen epäonnistuu. Yritetään joko korjata päivitys tai sitten poistetaan asetukset ennen varsinaista päivitystä.

**16.1.2024:** Tämä voidaan korjata tekemällä ajo, jossa account_debit_types-taulussa lisätään code-arvo sellaisille riveille joissa arvo on tyhjä.

**LISÄTTY updatedatabase22x_23x.pl-ajoon**

`Upgrade to 22.12.00.047  [12:16:59]: Bug 32450 - Create a database flag for whether a debit type should be included in the noissuescharge block on circulation and remove redundant sysprefs.`
`ERROR - {UNKNOWN}: DBI Exception: DBD::mysql::st execute failed: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near ')' at line 1 at /home/koha/Koha/C4/Installer.pm line 781`

## Huomioitavaa tietokannoissa (korjattava ennen versionvaihtoa)

Taulujen biblioitems ja deletedbiblioitems indeksin _publishercode_ (korjataan joko lisäämällä nolla-branch tai sitten lisätään oma korjaus).

**18.1.2024** Koskee vain Tätiä. Tietokantojen siivouksen yhteydessä on unohtunut tehdä vastaavat siivoukset myös Tätiin. Korjataan käsin ennen versionvaihtoa.

`ERROR - {UNKNOWN}: DBI Exception: DBD::mysql::db do failed: BLOB/TEXT column 'publishercode' used in key specification without a key length at /home/koha/Koha/C4/Installer.pm line 781`

## Muuta huomioitavaa

* Elasticsearch-konfiguraatiomuutokset koha-conf.xml:issä.

* Varmistetaan etteivät timestampit päivity tauluissa
  * deleteditems
  * old_issues