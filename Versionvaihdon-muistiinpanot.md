# Ratkaistavat ongelmat

* .po-filut pois Koha-hakemiston alta
* kuinka saadaan sassista konvertoidut css-filut mukaan?

# Elasticsearch

* version 6 tuki päättyy, meillä käytössä tällä hetkellä 6.8.9
* versio päivitettävä verioon 7 tai 8

# Tietokantamuutokset

Tehdään seuraavat muutokset:

## Tehdään seuraavat ajot tietokantojen päivityksen yhteydessä:

Tietokantaan ei enää hyväksytä laina- ja maksusääntöjä, joissa korvaussumma on ilmaistu muodossa "0,00". Pilkku on korvattava pisteellä.

`Upgrade to 23.06.00.010 [15:09:16]: Bug 33028 - Fix wrongly formatted values for monetary values in circulation rules`
`ERROR - {UNKNOWN}: Circulation rules contain invalid monetary value`s

## Huomioitavaa tietokannoissa (korjattava ennen versionvaihtoa)

## Muuta huomioitavaa

* Varmistetaan etteivät timestampit päivity tauluissa
  * deleteditems
  * old_issues