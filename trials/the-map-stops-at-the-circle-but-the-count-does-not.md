# How we tested: The map stops at the circle, but the count does not

This page shows some of the tests behind the [play](../plays/the-map-stops-at-the-circle-but-the-count-does-not.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

The tests are of 28 and 29 December 2026. We wrote each failure in a log when it happened. The outputs of section 3 come from a second run of the first draft, on 29 December.

## 1. The map was right, and the count was 3,700 people above the estimate

We made a circle of 500 metres around the station of Bologna, ran "Clip" on the census areas, and added up the people. "Clip" cuts the shapes and does not change the table:

![Two maps of the same circle around the station of Bologna. On the left the census areas after Clip, cut at the circle. On the right the 57 whole areas that give their people to the sum: 10,252 people. In proportion to the land inside, the estimate is 6,520.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-map-stops-at-the-circle-but-the-count-does-not/v1/01-clip-and-count.svg)

We did the same count by hand for eight circles, with the tools of QGIS and without the snippet. The estimate, the lowest and the highest number are the same.

## 2. The estimate is not the truth, so we made a town where we know it

In a real town nobody gives us the home of each person. So we invented a town with 5,000 people in groups of homes, cut it in 225 census areas, and counted the people in 30 circles:

![Thirty circles in an invented town. For each circle a line goes from the lowest to the highest number, with a mark for the estimate and one for the real number. The real number is always on the line. The estimate is wrong by 27 people on average, for circles with 123 people.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-map-stops-at-the-circle-but-the-count-does-not/v1/02-known-people.svg)

The sum after "Clip" is 2.6 times the real number for these circles. This is why the play asks you to write three numbers, and not only one.

## 3. Our snippet lost the people where two circles overlap

A separate reader, an agent that did not know the play, put two circles in one shape with "Collect geometries". Here is the same case on invented squares, with 100 people in each square:

```text
both
    estimate 310   lowest 0   highest 800   areas: 8, cut by the edge: 8
```

The right estimate is 409. A shape with parts that overlap is not valid, and our snippet repaired it with the usual method of QGIS. That method makes a hole where the parts overlap, and the people of the hole were gone. There was no warning.
Now the snippet uses the method that keeps the land.

## 4. Zero people, in an area with 100,000

The same reader asked for a plot of 60 metres inside a very large area. The first draft answered:

```text
plot
    estimate 0   lowest 0   highest 0   areas: 0, cut by the edge: 0
```

The snippet ignores an area when only its edge touches the zone. We had measured this as a part of the area, and a plot is a very small part of a large area. But all the 100,000 people of that area could live in the plot.
Now the limit is 0.01 square metres, and the highest number is 100,000.

## 5. The list of the areas to look at was useless

The first list had the areas that could change the number the most:

```text
360470000032: 639 people, 97% of the land is inside. +19 or -620
370060000283: 481 people, 100% of the land is inside. +2 or -479
370060000281: 402 people, 0% of the land is inside. +401 or -1
```

It is almost certain where these people are. Now the list starts from the areas with many people and land on both sides of the line.
We did step 6 in Zocca, a mountain town, with the buildings of OpenStreetMap. In the first area of the list, 53% of the land is inside, and 58% of the buildings.
After the three areas the estimate goes from 1,130 to 1,145 people by the number of the buildings, and to 1,222 by the ground that they cover.

## 6. Step 6 was a lot of work, and the decision stayed open

A second reader took 142 decisions, with invented homes on real census areas. After step 6 for three areas, 136 were still open. In the first draft, homes on both sides of the line changed only the estimate, and never the lowest and the highest number.
Now the three numbers change. We tried it on the 30 circles of section 2, with a limit 10% above each estimate:

| Areas that we looked at, for each circle | Mean error of the estimate | Decisions still open |
|---|---|---|
| 0 | 27 people | 30 of 30 |
| 3 | 5 people | 13 of 30 |
| 10 | less than 1 person | 3 of 30 |

The real number was between the lowest and the highest in all of them. In this town we know each home. With an image you know less, so the numbers will be less exact.

## What these tests do not show

- The real number of people in a real circle. We know it only in the invented town.
- We used the Python of QGIS, not its windows. The names of the menus come from the program.
- No satellite image. For step 6 we used a layer of buildings.
- Census areas of one region of Italy. In other countries the areas can be larger, and the lowest and the highest number farther apart.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3 on Windows 11. The last version answers right in 60 cases, in both versions of QGIS.
Data: the census areas of 2021 from [ISTAT](https://www.istat.it/notizia/basi-territoriali-e-variabili-censuarie/), CC BY 4.0. Buildings of Zocca © OpenStreetMap contributors, ODbL. The town, the squares and the plot are invented.

## Make the data again

This repo has no data files. The census areas near three places are ready to download in the [exercise](https://www.kaggle.com/code/pjhooker/how-many-people-live-near-the-station), on Kaggle. The code here makes the files of the example again.

The example needs one download: the census areas of Emilia-Romagna, [41 MB](https://www.istat.it/storage/cartografia/basi_territoriali/2021/R08_21.zip), file of 15 April 2025. Extract it, and open `SHP/R08_21_WGS84.shp` in QGIS.

This code makes the circles of the example, the invented town and the two circles of section 3. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
import random
from pathlib import Path
import geopandas as gpd
from shapely.geometry import MultiPolygon, Point, box

FOLDER = Path("path/to/empty-folder")  # change this

places = {"Bologna, station": (11.3430, 44.5059), "Modena, station": (10.9305, 44.6536), "Zocca": (10.9929, 44.3455)}
points = gpd.GeoSeries([Point(p) for p in places.values()], crs=4326).to_crs(32632)
gpd.GeoDataFrame({"name": list(places)}, geometry=[p.buffer(500, quad_segs=100) for p in points], crs=32632).to_file(FOLDER / "circles.gpkg", layer="circles")

dice, x0, y0, side = random.Random(31), 680000, 4930000, 6000
groups, people = [(x0 + side * dice.random(), y0 + side * dice.random(), dice.choice((60, 120, 250))) for _ in range(40)], []
while len(people) < 5000:
    x, y, wide = dice.choice(groups)
    x, y = dice.gauss(x, wide), dice.gauss(y, wide)
    if x0 < x < x0 + side and y0 < y < y0 + side:
        people.append(Point(x, y))
cells = []
for n, size in enumerate((250, 500, 500, 1000)):
    left, low = x0 + n % 2 * 3000, y0 + n // 2 * 3000
    cells += [box(left + i * size, low + j * size, left + (i + 1) * size, low + (j + 1) * size) for i in range(3000 // size) for j in range(3000 // size)]
zones = [Point(x0 + 800 + (side - 1600) * dice.random(), y0 + 800 + (side - 1600) * dice.random()).buffer(dice.choice((300, 500, 800)), quad_segs=100) for _ in range(30)]
people = gpd.GeoDataFrame(geometry=people, crs=32632)
for file, field, names, shapes in (("areas", "people", [f"A{n:03d}" for n in range(len(cells))], cells), ("zones", "right", [f"zone {n:02d}" for n in range(30)], zones)):
    table = gpd.GeoDataFrame({"name": names}, geometry=shapes, crs=32632)
    table[field] = gpd.sjoin(people, table, predicate="within").groupby("index_right").size().reindex(table.index, fill_value=0)
    table.to_file(FOLDER / f"{file}.gpkg", layer=file)

squares = [box(500000 + i * 1000, 4900000 + j * 1000, 501000 + i * 1000, 4901000 + j * 1000) for j in range(4) for i in range(4)]
gpd.GeoDataFrame({"code": [f"S{n:02d}" for n in range(16)], "people": 100}, geometry=squares, crs=32632).to_file(FOLDER / "squares.gpkg", layer="squares")
pair = MultiPolygon([Point(501550, 4902000).buffer(900, quad_segs=100), Point(502450, 4902000).buffer(900, quad_segs=100)])
gpd.GeoDataFrame({"name": ["both"]}, geometry=[pair], crs=32632).to_file(FOLDER / "pair.gpkg", layer="pair")
```

- **The town.** In the snippet of the play, the areas are `areas` with `people` and `name`, and the zones are `zones`. The field `right` of the zones is the real number.
- **The plot of section 4.** One square of 30 km with 100,000 people, and a square of 60 metres inside it.
- **The buildings of Zocca.** [Overpass](https://overpass-api.de/), ways with `building`, from 44.3374, 10.9816 to 44.3536, 11.0042, as they were on 28 December 2026. We left out garages, churches, schools and other buildings that are not homes.
