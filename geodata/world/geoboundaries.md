---
title: "geoBoundaries, administrative boundaries"
description: "Boundaries of the countries and of their parts, in one format. In Italy level 1 is not the regions, and there are no codes for a join."
slug: geoboundaries
version: 1
area: world
themes: [boundaries]
checked: 2026-12-26
---

# geoBoundaries, administrative boundaries

Boundaries of countries and of their parts, in one format, with the source and the license of each file.
The same level can mean different things. In Italy level 1 has 5 statistical areas, and the 20 regions are level 2.

## Use it for

- A map of more countries from one source.
- Boundaries of a country when you do not know its national source.

Not for a join with national statistics: in the files of Italy there is no national code.

## At a glance

| | |
|---|---|
| Publisher | [geoBoundaries](https://www.geoboundaries.org/), William & Mary geoLab |
| Origin | copy of national sources. For Italy the source is ISTAT |
| Coverage | world |
| Format and CRS | GeoJSON and other formats, longitude and latitude in WGS 84 |
| License | different for each file. For Italy the metadata say CC BY 3.0, and ISTAT says CC BY 4.0 today |
| What to write | "geoBoundaries", with a link to [its site](https://www.geoboundaries.org/) |
| Commercial use | allowed by the license of Italy. Read the one of each other file |
| Account | not needed |
| Updates | each file says its year and its build date |

## What we found in the file

Sample: Italy, levels 1, 2 and 3, build of 2026-11-02.

| Measure | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Records | 5 | 20 | 107 |
| What they are | statistical areas | regions | provinces |
| Year of the boundaries | 2023 | 2023 | 2023 |
| Invalid shapes | 0 | 0 | 0 |
| Records with a value in `shapeISO` | 0 | 0 | 0 |

## What to watch for

- **A level has no fixed meaning.** For each country, ask for level 1, read the names, and go down until you find what you need. In Italy "ADM1" gives `Nord-Ovest`, not `Piemonte`.
- **The boundaries can be old, and each country has its own year.** Italy has 110 provinces in the ISTAT edition of 2026, and 107 here. In Sardinia they changed.
- **Two countries may not touch well on the border.** Each one can come from a different source. We did not test it.
- **You can join only by name, and names differ.** Here it is `Forli'-Cesena`, in ISTAT `Forlì-Cesena`. Three regions of 20 and five provinces have another name in ISTAT. `Sud Sardegna` does not exist any more.
- **For one country, look for the national source first.** For Italy use the [ISTAT boundaries](../italy/istat-administrative-boundaries.md).

## How to get it

1. Ask the service for the data of one country and one level, for example `https://www.geoboundaries.org/api/current/gbOpen/ITA/ADM2/`. `gbOpen` is the group of files with an open license.
2. Read `boundarySource`, `boundaryLicense` and `boundaryYearRepresented` in the answer.
3. Download the address in `gjDownloadURL`. The three files of Italy are 20, 25 and 41 MB.
4. Open the table and count the records before you draw the map.

## Checked with

- Sample: Italy, levels 1 to 3, compared with the ISTAT edition of 1 January 2026
- Tools: pyogrio, shapely and pyproj, then the same counts in QGIS 3.44.10 and 4.2.3
- Not checked: other countries, and the levels below the provinces

Data: geoBoundaries, from ISTAT
