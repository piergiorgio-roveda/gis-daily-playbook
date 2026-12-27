# How we tested: The map is right, but it answers another question

This page shows some of the tests behind the [play](../plays/the-map-is-right-but-it-answers-another-question.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

All the tests are of 27 and 28 December 2026. We wrote each failure in a log when it happened. The outputs of sections 2 and 4 come from a second run of the first draft, on 28 December.

## 1. One request, four right maps

The request was: "Show me the towns that are far from a hospital." We made the map for the 330 towns of Emilia-Romagna, and then we changed one answer at a time:

![Four maps of the towns of Emilia-Romagna that are far from a hospital. With our own choice there are 30 towns. With 10 km there are 112. With only the hospitals of 120 beds or more there are 113. With only the hospitals of the region there are 37.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-map-is-right-but-it-answers-another-question/v1/01-four-maps.svg)

No map is wrong. The snippet says which answers are worth a question:

![The four questions of the example, with the towns on the map for each answer. How far, which part of the town, and which hospitals are to ask. The hospitals of other regions can be chosen without asking.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-map-is-right-but-it-answers-another-question/v1/02-what-to-ask.svg)

We counted again with the tools of QGIS, "Join attributes by nearest" and "Buffer", in another CRS. All the 36 readings had the same towns, one by one.

## 2. A question disappeared, because the beds were a text

Our first snippet accepted any QGIS expression. A separate reader, an agent that did not know the play, used the file of Eurostat as it is. There the number of beds is a text. For our region the first draft writes:

```text
ASK: Which hospitals? It moves up to 90 places
    hospitals of any size: 30 places
    hospitals with 120 beds or more: 31 places
```

The right number is 113. In a text "60" comes after "120", so 1,163 hospitals of 1,272 passed the filter, and not 572. There was no error.
With 30 and 31, anyone would say that the size of the hospital does not matter. It is the answer that matters the most for the place of a new service.

Now the snippet stops:

```text
ValueError: 'cap_beds' is a text, so < and > can be wrong. Write try(to_real("cap_beds")), or try(to_date("cap_beds")) for a date.
```

## 3. A wrong name gave a map, and not an error

In the first draft we wrote the name of a field wrong, inside the function that collects the points. We asked for the squares nearer than 3 km to the points of kind "a":

```text
ASK: Which? It moves up to 7 places
    all: 9 places
    a: 11 places
```

There cannot be more squares near a part of the points than near all of them. QGIS had found no point, and it gives -1 as the distance from nothing. And -1 is less than 3 km.

We added a control, and the reader found five other ways to have a wrong count without an error. For example, a second layer in degrees gave 273 towns of 273 without a hospital, and the right number was 227.
So we did not add more controls. We made the snippet smaller. It answers only to near and far, with four questions, and it moves the layers to the same metres by itself. For the other words the play says to count by hand.

## 4. Three choices were safe alone, and not together

The same reader made a request with three choices. Each one moves 15 records, and the limit was 20. The first draft said that we could choose all of them:

```text
YOU CAN CHOOSE: Choice c? It moves up to 15 places
YOU CAN CHOOSE: Choice b? It moves up to 15 places
YOU CAN CHOOSE: Choice a? It moves up to 15 places
```

But if the person wanted "yes" for all three, 45 records change. Now the snippet moves questions to the group ASK until the other ones, all together, stay under the limit.

## 5. On an island at 180 degrees, the distances were wrong

A second reader tried the smaller snippet with other places. In Italy it was right. In Fiji, where the longitude goes from 180 to -180, it was wrong without a warning.
We made 60 villages and 8 clinics around Fiji, and we counted the villages that are far from a clinic:

| Longer than | On the globe | Before | Now |
|---|---|---|---|
| 30 km | 53 | 55 | 53 |
| 60 km | 40 | 42 | 40 |

The snippet took the middle between 180 and -180, which is 0, so it measured from the other side of the Earth. Now it calculates the middle of the places on the globe.

The same reader found that ordinary filters were refused, for example `"type" = 'Public' AND "beds" > 100`. Our control asked for a number in every field, and not only in the one next to `>`.

## What these tests do not show

- Nobody sent the message to a real person who asks for a map. The questions are our proposal.
- We used the Python of QGIS, not its windows.
- Straight lines only. On the road, a town in the mountains can be much farther.
- The positions and the beds of the hospitals are the ones of the file. We did not check them.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3 on Windows 11. The last version answers right in 80 cases, in both versions of QGIS.
Data: the towns of [ISTAT](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/), 1 January 2026, generalized, CC BY 4.0. The hospitals of Italy from [Eurostat, GISCO](https://ec.europa.eu/eurostat/web/gisco/geodata/basic-services), file of 2 December 2026, source Ministero della Salute, IODL 2.0, modified. The squares are invented.

## Make the data again

This repo has no data files. The example needs two downloads:

- The boundaries of ISTAT, [10 MB](https://www.istat.it/storage/cartografia/confini_amministrativi/generalizzati/2026/Limiti01012026_g.zip). Do not extract the file.
- The hospitals of Europe, [5 MB](https://gisco-services.ec.europa.eu/pub/healthcare/last_available/gpkg/EU.gpkg). A new edition can replace this file, and then the counts can change.

This code makes the two layers of the example, and the squares of section 3. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd
import pandas as pd
from shapely.geometry import Point, box

FOLDER = Path("path/to/empty-folder")  # change this
ISTAT = "path/to/Limiti01012026_g.zip"  # change this
EUROSTAT = "path/to/EU.gpkg"  # change this

towns = gpd.read_file(f"zip://{ISTAT}!Com01012026_g/Com01012026_g_WGS84.shp", encoding="utf-8")
towns = towns[towns.COD_REG == 8].assign(town_code=towns.PRO_COM_T, town_name=towns.COMUNE)  # Emilia-Romagna
towns[["town_code", "town_name", "geometry"]].sort_values("town_code").to_file(FOLDER / "towns.gpkg", layer="towns")

places = gpd.read_file(EUROSTAT)
places = places[(places.cntr_id == "IT") & places.geometry.notna()].to_crs(32632)
places = places.assign(beds=pd.to_numeric(places.cap_beds))
places[["id", "hospital_name", "facility_type", "public_private", "beds", "geometry"]].sort_values("id").to_file(FOLDER / "hospitals.gpkg", layer="hospitals")

squares = [box(500000 + n * 2000, 4900000, 501000 + n * 2000, 4901000) for n in range(12)]
gpd.GeoDataFrame({"name": [f"square {n:02d}" for n in range(12)]}, geometry=squares, crs=32632).to_file(FOLDER / "squares.gpkg", layer="squares")
points = [Point(x, 4900500) for x in (500500, 510500, 504500, 522500)]
gpd.GeoDataFrame({"kind": ["a", "a", "b", "b"]}, geometry=points, crs=32632).to_file(FOLDER / "points.gpkg", layer="points")
```

- **The file with the beds as text.** Open `EU.gpkg` as it is, and use `"cntr_id" = 'IT' and "cap_beds" >= 120` as the filter.
- **The squares near the points.** In the snippet of the play, use 3 km, `FAR = False` and the centre. The answer is 9 squares for all the points, and 5 for the kind "a".
- **The three choices.** 60 records with the numbers from 0 to 59. Each choice adds 15 of them.
- **The islands.** 60 points and 8 points by chance, with a longitude from 177 to 182 and a latitude from -19.5 to -16. Above 180, take away 360. Your counts will be different, so compare them with distances on the globe.
