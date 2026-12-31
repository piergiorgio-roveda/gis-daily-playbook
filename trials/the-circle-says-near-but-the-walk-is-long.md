# How we tested: The circle says near, but the walk is long

This page shows some of the tests behind the [play](../plays/the-circle-says-near-but-the-walk-is-long.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

The tests are of 31 December 2026. We wrote each failure in a log when it happened.

## 1. The circle was right, and almost two buildings of three were too far

We took a bus stop near the station of Bologna, and counted the buildings in a circle of 500 metres. Then we measured the walk to each of them, along the roads:

![Map of the stop Porta Galliera in Bologna. Of the 714 buildings in the circle of 500 metres, 254 are within 500 metres on foot. The other 460 are farther, and many of them are over the rails. A line shows the longest way round: 1281 metres, for a building that is 299 metres away.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-circle-says-near-but-the-walk-is-long/v1/01-circle-and-walk.svg)

We tried first the 40 stops of the area that have the whole circle in our data, without the platforms of the bus station. On foot, they lose from 32% to 65% of the buildings in the circle.

## 2. A third is lost also in a town with no obstacle

In a real town nobody gives us the right distance. So we invented a town with a street each 100 metres, a river and one bridge. There we know each walk by hand:

![An invented town with a street each 100 metres, a river and one bridge. The circle of 500 metres has 78 homes. 44 are within 500 metres on foot and have a tick. The other 34 have a cross: 14 are over the river, and the others are far from the stop along the streets.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-circle-says-near-but-the-walk-is-long/v1/02-known-town.svg)

The snippet gives the right distance for each home. Without the river, 50 homes of 78 would be near enough. So the river is only a part of the problem: streets with corners are longer than a straight line.

## 3. QGIS found no way for 927 buildings, and said nothing

In our first count, 12 stops had no building at all within 500 metres on foot. Their nearest road was a piece that is not joined to the other roads.
We did the same with the tools of QGIS, for the stop "Piazza dell'Unità":

```text
Shortest path (layer to point): buildings in the circle 927, with an empty cost 927
Service area (from layer): 0.046 km of roads
```

There was no error and no warning, in 3.44 and in 4.2. This is why the snippet looks for the roads that are not joined, and prints CAREFUL.

Our first version did not see all of them. A second separate reader drew the streets of a town as long lines that cross, joined only at the outer ring:

```text
in the circle: 80   on foot: 10
```

The right number was 50, and there was no warning. Now the snippet counts the crossings with no common point, and puts them on the map in a new layer.

## 4. 500 metres became 500 degrees

We ran "Service area" two times with the same stop, the same roads and the travel cost 500. Only the CRS of the layers was different:

```text
station: service area in EPSG:32632, km 54.727
station: service area in EPSG:4326, km 392.333
```

EPSG:4326 is in degrees, and data from OpenStreetMap usually have it. The tool reads 500 degrees, so it gives all the roads that it can reach. The snippet calculates in metres with any CRS.

## 5. Two programs did not agree, and both were right

We measured the same walks with a second program that has nothing in common with the snippet. For many buildings the results were different, by up to about 60 metres.
A walk must end at one point inside the building. The programs choose this point, and the choice changes with the CRS of the layer. Our snippet chose it after the change of CRS, and the second program did it in another CRS.
Now the snippet chooses the point first, and "How to check" says to keep this order. The largest difference is less than half a metre, except where two roads are at the same distance from a building.

## 6. A reader repaired the roads, and nothing changed

A separate reader, an agent that did not know the play, drew a new road of 28 metres at the bus station, as our step 5 said. The number did not move:

```text
on foot: 88
```

The new line had an empty field `highway`, and our rule left it out with no warning. With `footway` in the field, the number was 202.
The same reader found that our "How to check" stopped at one of its first steps, on our own data: a building had a damaged shape. In our test we had turned off that control.
The play now says to fill the field and to run "Fix geometries". The snippet counts the roads with an empty field.

## What these tests do not show

- If a passage of the real town is missing in the map. Nobody went there to walk.
- We used the Python of QGIS, not its windows. The names of the menus come from the program.
- One town with many footpaths in the data. In other places the roads can be less complete.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3, GeoPandas and NetworkX, on Windows 11. The last version answers right in 42 cases, in both versions of QGIS.
Data: roads, rails and buildings of Bologna, as they were on 30 December 2026, © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright). The town with the river is invented.

## Make the data again

This repo has no data files. A [notebook](https://www.kaggle.com/code/pjhooker/within-500-metres-the-circle-and-the-walk) on Kaggle uses the same data of Bologna for another question: can a smaller circle take the place of the walk?

The data of Bologna come from one address, about 8 MB. Paste it in a browser, on one line, and save the answer as `area.osm`:

```text
https://overpass-api.de/api/interpreter?data=[out:xml][timeout:120][date:"2026-12-30T00:00:00Z"][bbox:44.4970,11.3306,44.5148,11.3554];(way["highway"];way["railway"];way["waterway"];way["barrier"];way["building"];relation["building"];node["highway"="bus_stop"];);(._;>;);out;
```

The play says how to make the layers from it. Keep `(._;>;);out;` at the end: with another order of the records, GDAL stops. GDAL is the library that QGIS uses to read the file.

This code makes the invented town. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd
from shapely.geometry import LineString, Point

FOLDER = Path("path/to/empty-folder")  # change this

def at(x, y):  # metres from the stop
    return 680000 + x, 4930000 + y

n = 10
across = [LineString([at(x * 100, y * 100) for x in range(-n, n + 1)]) for y in range(-n, n + 1)]
along = [LineString([at(x * 100, y * 100) for y in part]) for x in range(-n, n + 1) for part in (range(-n, 3), range(3, n + 1))]
bridge, path = LineString([at(400, 200), at(400, 300)]), LineString([at(20, 40), at(80, 40)])
streets = across + along + [bridge]
homes = [(x * 100 + 50, y * 100) for x in range(-n, n) for y in range(-n, n + 1)]
right = [abs(x) + abs(y) if y <= 200 else 400 + abs(x - 400) + abs(y) for x, y in homes]
for file, table, shapes in (("streets", {"kind": ["street"] * len(streets)}, streets),
                            ("streets_and_path", {"kind": ["street"] * len(streets) + ["path"]}, streets + [path]),
                            ("homes", {"home": range(len(homes)), "right": right}, [Point(at(*home)) for home in homes]),
                            ("stops", {"name": ["stop"]}, [Point(at(0, 0))]),
                            ("stop_on_path", {"name": ["on the path"]}, [Point(at(50, 41))])):
    gpd.GeoDataFrame(table, geometry=shapes, crs=32632).to_file(FOLDER / f"{file}.gpkg", layer=file)
```

- **The river** is between 200 and 300 metres north of the stop. The bridge is 400 metres east. The field `right` of the homes is the right distance.
- **The snippet with these files.** Write `WALK = ""`, and the names `streets`, `homes` and `stops`.
- **A stop that is not joined.** Use `streets_and_path` with `stop_on_path`.
