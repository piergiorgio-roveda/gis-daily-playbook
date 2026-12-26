# How we checked the first cards of open geodata

This page shows some of the checks behind the [cards](../geodata/README.md), with the ones that failed.
Each number and each figure comes from a real run. You do not need this page to use a card.

We wrote each failure in a log on the day of the check, 2026-12-26. These are the ones that changed the cards most.

## 1. Our own query left out many of the largest buildings

In the morning we asked OpenStreetMap for the buildings in the centre of Milan, for another play. The query had only `way["building"]`.
It gave 2,281 buildings and no warning. We saw that the cathedral was missing, and we [wrote it](the-layer-is-in-the-right-city-but-200-metres-away.md). We did not know how much was missing.

For these cards we compared the answer with Overture Maps, which takes most of its shapes from OpenStreetMap. It had 522 shapes that we did not have.
They are buildings with a courtyard or with more parts, and OpenStreetMap keeps them as relations:

![Two maps of the centre of Milan. With ways only there are 2,281 buildings and large holes, also where the cathedral is. With relations there are 2,833 buildings and the holes are full.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/geodata-first-cards/v1/01-ways-and-relations.svg)

The relations are 552 of 2,833 buildings, but 41% of the built area. The card has the query that asks for both.

Our first query for the card gave a file that QGIS does not open. A separate reader, an agent that did not know the cards, stopped there.
The query of the card now gives a file that opens, with the same 2,833 buildings in both versions of QGIS.

## 2. The field is there, the value is not

The two sources have a field for the height. We counted the buildings with a value:

![Bars for the centre of Milan. OpenStreetMap: use 57%, levels 50%, name 11%, height 4%. Overture Maps: use 56%, name 11%, height 8%. We did not read the levels of Overture Maps.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/geodata-first-cards/v1/02-empty-fields.svg)

A list of fields does not tell you this. So each card has a table with what we counted, and not only the format.

## 3. Level 1 is not the regions

geoBoundaries has the same levels for every country. We asked for level 1 of Italy and expected the regions:

![Two maps of Italy. Level 1 of geoBoundaries has 5 large areas: Nord-Ovest, Nord-Est, Centro, Sud, Isole. The regions of ISTAT are 20.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/geodata-first-cards/v1/03-level-1.svg)

The regions are level 2, and the provinces level 3. Then we tried to join the provinces with those of ISTAT.
There is no code in the files, and 6 names of 107 are not the same:

```text
names only in geoBoundaries ['Aosta', 'Bolzano', "Forli'-Cesena", 'Massa Carrara', 'Reggio di Calabria', 'Sud Sardegna']
```

## 4. The same file, two readings

We read the municipalities of ISTAT with a Python library, pyogrio, and with QGIS. The first names with an accent were these:

```text
pyogrio:  AgliÃ¨  CiriÃ¨  CuorgnÃ¨
QGIS:     Agliè  Ciriè  Cuorgnè
```

The file is not broken. The text is UTF-8, but the Shapefile has no `.cpg` file that says it, so each program makes a guess.
With `encoding="UTF-8"` the library reads all the 167 names well.

The two versions of QGIS did not agree on another point. In the same layer 3.44.10 finds 4 invalid shapes, and 4.2.3 finds 2. The card says both.

## 5. What the reader could not do

The separate reader had four jobs, for example a map for the site of a company. It found 17 defects in the cards.
No card said if a commercial use is allowed, or what to write on the map. Now each card has a line for both.

It also found that our two samples of Milan had a different rule. One has the buildings that touch the area, the other only those completely inside.
So 2,833 against 2,709 looked like missing buildings. With the same rule, only 2 buildings of OpenStreetMap are not in Overture.

## 6. Two datasets without a card

- **NUTS regions of Eurostat.** We wanted them as the first card for Europe. The license allows only a non-commercial use, so we stopped.
- **Natural Earth.** The address of the file gave an error on that day.

## What these checks do not say

- The two samples of buildings are the centre of one city. In another place the numbers change.
- We counted the values. We did not check if a height, a use or a boundary is right.
- For geoBoundaries we opened only Italy.
- We used the Python of QGIS, not its windows.

Tools: QGIS 3.44.10 and 4.2.3, pyogrio, shapely, pyproj and pyarrow, on Windows 11.
Data: © OpenStreetMap contributors, Overture Maps Foundation (release 2026-12-16.0), ODbL. ISTAT, edition of 1 January 2026, CC BY 4.0. geoBoundaries, build of 2026-11-02, CC BY 3.0 for Italy.
