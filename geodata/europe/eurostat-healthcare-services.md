---
title: "Healthcare services in Europe, from Eurostat"
description: "Hospitals of 31 countries in one point layer. Germany and most hospitals of Sweden are missing, and a record is not always a hospital."
slug: eurostat-healthcare-services
version: 1
area: europe
themes: [services]
checked: 2026-12-26
---

# Healthcare services in Europe, from Eurostat

The hospitals of 31 countries as points, collected by Eurostat from national registers.
It is good for a first map of one country, and not for comparing countries. Germany is not in the file, and in Sweden large hospitals are missing, for example Karolinska in Stockholm.

## Use it for

- A first map of the hospitals of one country or of a border area.
- A list of names to check with the national source. City and phone are there for some countries only, and some are damaged.

Not for the number of hospitals or beds in each country: use the health statistics of Eurostat or of the country. The file has no population.
Do not use it in an emergency: a position can be wrong.

## At a glance

| | |
|---|---|
| Publisher | [Eurostat, GISCO](https://ec.europa.eu/eurostat/web/gisco/geodata/basic-services) |
| Origin | copy of national registers, named in the [metadata](https://gisco-services.ec.europa.eu/pub/healthcare/metadata.pdf) |
| Coverage | 26 countries of the European Union, without Germany, then Albania, Montenegro, Norway, Serbia and Switzerland |
| Format and CRS | GeoPackage, GeoJSON or CSV, longitude and latitude in WGS 84 (EPSG:4326) |
| License | **not clear for most countries.** The [notice of Eurostat](https://ec.europa.eu/eurostat/help/copyright-notice) allows the reuse, and the page has no special rule. But the metadata of this dataset send you to the license of each country, on the site of its source |
| What to write | Eurostat, the national source named in the metadata, and what you changed. For example: "Data: Eurostat, GISCO, from Ministero della Salute (IODL 2.0), modified". For France the source is Ministère des Solidarités et de la santé |
| Commercial use | **not clear for most countries.** The metadata name an open license for France (Open Licence) and Italy (Italian Open Data Licence 2.0). The Netherlands has "Open Data", Ireland "Terms of Use", and the others "TBD" or nothing. For those, ask the national source first |
| Account | not needed |
| Updates | Eurostat plans one every three years, with corrections between them |

## What we found in the file

Sample: the whole file for Europe, edition "last available", published on 2 December 2026.

| Measure | Result |
|---|---|
| Records | 14,027 in 31 countries |
| Records without a point | 2 |
| Points with metres in place of degrees | 2, in the French islands of Wallis and Futuna |
| Records on the same point as another one | 2,560 (18%) |
| With the number of beds | 3,302 (24%). All the records of Bulgaria, Italy, Lithuania, Romania, Serbia and Spain, a part of Austria, Latvia, Luxembourg and Switzerland |
| With "emergency" yes or no | 268 (2%), only in Greece |
| With a city | 11,457 (82%). None at all in ten countries, for example Sweden and Austria |
| Public or private | 9,614 (69%), written in 9 ways |
| With a position marked as good (`geo_qual` 1) | 649 (5%). Other 112 have "from source" (4), and the rest is unknown or empty |
| Year of the data | from 2021 to 2026. In the file, Cyprus, Poland and two records of Romania have no date |

| Country | Records | With beds |
|---|---|---|
| France | 3,898 | 0 |
| Sweden | 1,506 | 0 |
| Poland | 1,476 | 0 |
| Italy | 1,272 | all |
| Spain | 848 | all |
| Germany | 0 | |

## What to watch for

- **Germany is missing, and nothing in the layer says it.** The metadata name it among the new data of 2026, but on the day of the check there was no file. Say it on your map.
- **Most hospitals of Sweden are missing.** Only 200 records have `Sjukhus`, hospital, in `comments`. They are departments more than hospitals, and all their names start with A, B, C or D, so the list seems cut.
  The edition 2023 has 1,193, from A to Ö, in 137 places. In 87 of these places the new file has no hospital.
- **A record is not always a hospital.** The metadata say that "facilities without in-patient services may be included". Look at `comments` and `facility_type` before you count. Use each filter only for its country:

| Country | Records | What is in them |
|---|---|---|
| Sweden | 1,506 | 1,306 are local health centres, `Vardcentral` in `comments` |
| Finland | 620 | 183 are only health centres. `"cntr_id" = 'FI' AND "facility_type" LIKE '%SAIRAALA%'` keeps the 344 with the word hospital |
| Norway | 599 | 216 are only for mental health and 111 only for addiction. No field says which ones are hospitals |
| Netherlands | 250 | 137 are outpatient clinics. `"cntr_id" = 'NL' AND "facility_type" <> 'BUITENPOLIKLINIEK'` keeps the other 113 |
| Ireland | 132 | 54 have `Community` in `comments` |
| Montenegro | 32 | 18 have "primary health care centre" in the name |

- **One hospital can have more records.** One place in Uppsala has 14, one for each department. In Switzerland three sites in Geneva have the same 2,150.45 beds, the total of the group.
- **The beds are text, not numbers.** In QGIS `"cap_beds" >= 500` selects 942 records, because "60" comes after "500" in a text. The right number is 272: write `to_real("cap_beds") >= 500`.
- **The field `emergency` has values only for Greece.** Portugal writes its emergency services in `comments`, for all its 94 records, and Latvia for 6. The edition 2023 has 606 French records with `yes`, and you can join them by `id`. An empty value does not mean "no".
- **"Zoom to layer" shows an almost empty map.** Two points have metres in place of degrees. Leave out the records where `lon` is larger than 180. France has 130 records overseas too.
- **The same word is written in many ways.** `Public`, `public`, `PUBLIC` and `Public ` with a space are four values. In `emergency`, eight records have `ΝΟ` in Greek letters: it looks like `NO`, but a filter does not find it.
- **Some texts are damaged.** In the Czech Republic 158 records of 281 have a wrong letter, for example `ÈESKÝ BROD` for `ČESKÝ BROD`. All the French phone numbers have lost the first zero and end with `.0`.
- **`EL` is Greece.** Many other tables use `GR`. See [The join runs, but some records stay empty](../../plays/the-join-runs-but-some-records-stay-empty.md).
- **Some positions are wrong.** Eurostat checked 397 hospitals: 6% were more than 500 metres away, and 3.5% more than 1,500. Only 5% of the records are marked as good.

## How to get it

1. Download `https://gisco-services.ec.europa.eu/pub/healthcare/last_available/gpkg/EU.gpkg`. It is 5 MB. For one country, write its code in place of `EU`, for example `IT`.
2. Open it in QGIS. The layer has the name `EU`.
3. Count the records by `cntr_id`, and look at `ref_date`, before you draw the map.
4. The folder `2026` has only 17 countries. `last_available` has all 31, each with its latest edition. A new edition can have old data: the 23 records of Luxembourg are the same as in 2023.

The [metadata](https://gisco-services.ec.europa.eu/pub/healthcare/metadata.pdf) give the address with `last`. It gave an error, and `last_available` worked.

## Checked with

- Sample: all the records of the file for Europe. We counted the editions 2023 and 2026 too.
- Tools: pyogrio, shapely and pandas, then the same counts in QGIS 3.44.10 and 4.2.3
- Not checked: if a position or a number of beds is right, why records of Sweden are missing, and the license of each country at its source

Data: Eurostat, GISCO, from national registers
