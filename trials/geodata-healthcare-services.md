# How we checked the card on healthcare services in Europe

This page shows some of the checks behind the [card](../geodata/europe/eurostat-healthcare-services.md), with our mistakes.
Each number and each figure comes from a real run on the whole file. You do not need this page to use the card.

We opened the file on 2026-12-26. Two readers, agents that did not know the card, tried it one after the other with real jobs. Each of them found 11 defects.

## 1. The country that is not there

A layer shows what it has, and not what is missing. We counted the records by country, and looked for the names that we expected:

![Bars with the records of 31 countries. France has 3,898, Sweden 1,506, Poland 1,476 and Italy 1,272. Germany has 0, because it is not in the file.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/geodata-healthcare-services/v1/01-countries.svg)

The metadata name Germany among the new data of 2026. We looked for its file in the folders of that edition, and it was not there.

## 2. We wrote "200 hospitals in Sweden", and it was wrong

In Sweden 1,306 of 1,506 records are local health centres. The other 200 have `Sjukhus`, hospital. So our card said: 200 hospitals.

The second reader looked at the names. Most are departments, and every name starts with A, B, C or D. We counted the letters, and compared them with the edition 2023:

![Two rows of bars for Sweden. In 2023 there are 1,193 records marked as hospital, with names from A to Ö. In the last edition there are 200, and all the names start with A, B, C or D.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/geodata-healthcare-services/v1/02-sweden.svg)

The university hospitals Karolinska, in Stockholm, and Sahlgrenska, in Gothenburg, are in the edition 2023 and not in the last one.
The list seems cut. This is our reading of the counts: we did not find a note about it in the metadata.

A total of 200 looked possible, so we did not look further. Now the card says that most hospitals of Sweden are missing.

## 3. A record is not always a hospital

The first text of the card gave this warning for Sweden only, then for the Netherlands too. There are more countries:

![Bars for three countries. Sweden: 200 records marked as hospital and 1,306 health centres. Netherlands: 113 hospitals and 137 outpatient clinics. Finland: 344 with the word hospital, 183 only health centres and 93 others.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/geodata-healthcare-services/v1/03-what-a-record-is.svg)

Each country writes it in its own language and in a different field. The card has the filters that work, and says where there is none.

## 4. A selection with 942 records, and the right number is 272

The second reader looked for the hospitals with at least 500 beds. We ran the same selection in QGIS 3.44.10 and 4.2.3:

```text
"cap_beds" >= 500             942 records
to_real("cap_beds") >= 500    272 records
```

The metadata say that the beds are whole numbers. In the file they are text, and in a text "60" comes after "500". QGIS gives no error.

## 5. Two more false sentences

- **"Only 14% of the records say how good their position is."** We had counted the records with a value, and most of those values mean "unknown". The records marked as good are 649, 5%.
- **"Emergency services are only in Greece."** It is true for the field `emergency`. But Portugal writes them in another field, for all its 94 records. The sentence is in our [issue 17](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/17) too.

## 6. Why there is no map on this page

We read the general notice of Eurostat first, and wrote that the use is free. Then we read the metadata of this dataset.
They send you to the license of each country, and for most countries they say "TBD". So here we show our counts, and not the points.

## What these checks do not say

- We did not check if a position or a number of beds is right.
- We did not read the license of each country at its source.
- We do not know why the records of Sweden are missing.
- We used the Python of QGIS, not its windows.

Tools: QGIS 3.44.10 and 4.2.3, pyogrio, shapely, pyproj and pandas, on Windows 11.
Data: Eurostat, GISCO, from national registers. Edition "last available" of 2 December 2026, and edition 2023.

## Make the data again

This repo has no data files. The open files are here:

| Open file | Address and size | What we used |
|---|---|---|
| Healthcare services, Eurostat, GISCO, file of 2 December 2026 | [GeoPackage, 5 MB](https://gisco-services.ec.europa.eu/pub/healthcare/last_available/gpkg/EU.gpkg) | All the 14,027 records |
| The same, edition 2023 | [GeoPackage, 6 MB](https://gisco-services.ec.europa.eu/pub/healthcare/2023/gpkg/EU.gpkg) | The 1,193 hospitals of Sweden in point 2: `cntr_id` = `SE` and `comments` = `Sjukhus` |

Eurostat can put a new edition at the first address. If the file does not have 14,027 records, the numbers of this page are not the ones of your file.
No file of this page is invented.
