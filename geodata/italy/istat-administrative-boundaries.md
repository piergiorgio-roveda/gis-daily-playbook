---
title: "ISTAT administrative boundaries of Italy"
description: "Official boundaries of regions, provinces and municipalities. Read the codes from the text field, and check the accents in the names."
slug: istat-administrative-boundaries
version: 1
area: italy
themes: [boundaries]
checked: 2026-12-26
---

# ISTAT administrative boundaries of Italy

The boundaries of regions, provinces and municipalities, from the Italian national institute of statistics, one edition for each year.
They have the shapes and the codes, not the population. The traps are in the table: codes without zeros, and accents that some programs read wrong.

## Use it for

- Maps of Italian statistics: the codes are those of ISTAT.
- The boundaries of a precise year.

Not for the border between two properties: these are boundaries for statistics.

## At a glance

| | |
|---|---|
| Publisher | [ISTAT](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/). The address says 2018, but the page has the new editions too |
| Origin | official |
| Coverage | Italy |
| Format and CRS | Shapefile, WGS 84 / UTM zone 32N (EPSG:32632) |
| License | CC BY 4.0, from the [legal notes](https://www.istat.it/note-legali/) |
| What to write | "ISTAT", with a link to the license, and if you changed the data |
| Commercial use | allowed, the legal notes say it |
| Account | not needed |
| Updates | one edition for each year |

## What we found in the file

Sample: the whole edition of 1 January 2026. It comes in two versions with the same records: generalized (10 MB) and detailed (99 MB).

| Measure | Result |
|---|---|
| Municipalities, provinces, regions, statistical areas | 7,896, 110, 20, 5 |
| Points in the municipalities | 767,757 generalized, 6,968,899 detailed |
| Invalid shapes, generalized municipalities | from 2 to 4: it depends on the version of the program |
| Municipality codes that start with zero | 7,256 of 7,896 |
| Municipality names with an accent or a special letter | 167 |
| Names used by two municipalities | 5, for example `Castro` and `Samone` |
| `Shape_Area` against the same shape measured on the ellipsoid | from 0.08% smaller to 1.53% larger |

## What to watch for

- **The codes are numbers, so the zeros are gone.** Only the municipalities have a code as text: use `PRO_COM_T`, `001235`, not `PRO_COM`, `1235`. For provinces and regions, add the zeros yourself. See [The join runs, but some records stay empty](../../plays/the-join-runs-but-some-records-stay-empty.md).
- **Some programs read `Agliè` as `AgliÃ¨`.** The text is UTF-8, but no file says it. QGIS read it right, a Python library did not. Choose UTF-8 yourself.
- **Do not join by name.** Five names belong to two municipalities each, and 116 names have a second language or name after a `/`, for example `Bolzano/Bozen`.
- **15 provinces have two codes.** They are the metropolitan cities: Milan is 15 in `COD_PROV` and 215 in `COD_UTS`. Look at which one your table uses.
- **`DEN_PROV` has only `-` for the same 15.** Use `DEN_UTS`, which has all the 110 names.
- **Areas are a little too large in the far east.** The whole country is in zone 32N, and `Shape_Area`, in square metres, comes from it. In Uggiano la Chiesa it is 1.5% too large. For a density, measure again: see [The area looks right, but it is almost double](../../plays/the-area-looks-right-but-it-is-almost-double.md).
- **A few shapes are invalid.** `Bronte`, `Rutigliano`, `Sannicandro di Bari` and `Santa Ninfa`, in the generalized version. If a tool stops there, use "Fix geometries" of QGIS first.

## How to get it

1. Open the [page of ISTAT](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/) and choose the year of your statistics. The boundaries change every year.
2. Take the generalized version for a map of the country, and the detailed one for a map of a town.
3. Unzip it and open the layer that you need. `Com` is for municipalities, `ProvCM` for provinces, `Reg` for regions, `RipGeo` for statistical areas.
4. Look at the name `Agliè` in the table. If it is wrong, set the encoding of the layer to UTF-8.

## Checked with

- Sample: edition of 1 January 2026, all the layers of the generalized version and the detailed municipalities
- Tools: pyogrio, shapely and pyproj, then the same counts in QGIS 3.44.10 and 4.2.3
- Not checked: other editions, and if a boundary is in the right place

Data: ISTAT, CC BY 4.0
