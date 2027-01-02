# How we tested: The area looks right, but it is almost double

This page shows some of the tests behind the [play](../plays/the-area-looks-right-but-it-is-almost-double.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

The failures of points 2 and 3 were found before the publication, on 2026-12-25. For this page we ran the first draft again on 2026-12-27, next to the published version. That draft is not online.

## 1. The error depends on where you are

We took three countries in Web Mercator and wrote their flat area in a field. The first is Norway, the second Italy, the third Kenya:

```text
A flat area in this CRS is from 1.008 to 8.982 times the area on the Earth.
     2  WRONG: flat area in Web Mercator: P1, P2
Field / area on the Earth: from 1.008 to 8.982, in the middle 1.865
```

Norway is 9 times too large and Italy almost 2 times. Kenya is near the equator, so its error is less than 1% and the snippet does not report it.
A check on one record near the equator tells you nothing about the others.

## 2. "Every area agrees", and nothing was compared

A layer had a filter that left no record. The first draft said:

```text
filtered: EPSG:32632, 0 records, 0 compared
Every area agrees with the area on the Earth, within the tolerance.
```

The sentence is true, and it is the worst answer for a check. A separate reader, an agent that did not know the play, found it. The published version says:

```text
filtered: EPSG:32632, 0 records compared
Nothing was compared. Look at the filter of the layer and at the lines above.
```

## 3. A parcel counted two times passed as right

The same reader drew a parcel of one hectare two times in the same record. The field had 20,000 square metres, and the first draft agreed:

```text
Field / area on the Earth: from 0.9992 to 0.9992
Every area agrees with the area on the Earth, within the tolerance.
```

QGIS counts the land two times, and our snippet did the same. So the two numbers were equal, and both were wrong. Now there is a line before the result:

```text
1  CHECK: the shape is not valid, so no method gives its real area: P1
```

The last line still says "Every compared area agrees", because the two numbers are the same. Read the lines with CHECK before it.

## 4. A command that worked only with a GeoPackage

Version 1 of the play said to write a name with a hyphen between square brackets, in the command of "How to check". We found the error after the publication, on 2026-12-26, while we tested another play:

| How the name is written | GeoPackage | Shapefile |
|---|---|---|
| `FROM my-parcels` | `near "-": syntax error` | `near "-": syntax error` |
| `FROM [my-parcels]` | works | `no such table: my-parcels` |
| `FROM 'my-parcels'` | works | works |

We had tried the command on a GeoPackage only. Version 2 has the single quotes. The correction is in [issue 9](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/9).

The reader found 20 points in all. We corrected them in the text or in the snippet, except one on the maps of other planets.

## What these tests do not show

- The snippet and the expressions ran in the Python of QGIS, not in its windows.
- We did not test layers on a database server, Linux or macOS.
- We did not check if a boundary is right. A right method on a wrong shape gives a wrong area.

Tools: QGIS 3.44.10 and 4.2.3, with the `ogrinfo` that comes with each one, on Windows 11. Both gave the same results.
Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain. The parcels are invented.

## Make the data again

This repo has no data files. There are simplified borders of 237 countries and territories ready to download in the [exercise](https://www.kaggle.com/code/pjhooker/the-web-map-makes-countries-larger-by-how-much), on Kaggle. The code here makes the files of the example.

The world map comes with QGIS. It is the file `resources/data/world_map.gpkg`, in the folder that `QgsApplication.pkgDataPath()` gives in the Python Console.

This code writes the countries with a right area and with a wrong one, two times, and the parcel of point 3. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd
from pyproj import Geod
from shapely.geometry import MultiPolygon, box

FOLDER = Path("path/to/empty-folder")  # change this
WORLD = "path/to/world_map.gpkg"  # change this
earth = Geod(ellps="WGS84")
countries = gpd.read_file(WORLD, layer="countries")[["iso_a2", "NAME", "geometry"]]
countries = countries[countries.iso_a2 != "AQ"].rename(columns={"iso_a2": "id"})  # without Antarctica
countries["right_km2"] = [abs(earth.geometry_area_perimeter(shape)[0]) / 1e6 for shape in countries.geometry]
countries["wrong"] = countries.to_crs(3857).area / 1e6  # flat area in Web Mercator
countries.to_crs(3857).to_file(FOLDER / "countries_web.gpkg", layer="countries_web")
countries["wrong"] = countries.area  # square degrees
countries.to_file(FOLDER / "countries_degrees.gpkg", layer="countries_degrees")
square = box(500000, 5000000, 500100, 5000100)
twice = gpd.GeoDataFrame({"id": ["P1"], "area": [20000.0]}, geometry=[MultiPolygon([square, square])], crs=32632)
twice.to_file(FOLDER / "two_times.gpkg", layer="two times")
```

GeoPandas can warn you about the area in degrees. It is right: this is one of the mistakes of the test.

- **Point 1.** Use `countries_web`, with the filter `"id" IN ('NO', 'IT', 'KE')` and the field `wrong`. The keys are then the codes of the countries, not `P1`.
- **Point 2.** Set a filter that no record passes, for example `"id" = 'nobody'`.
- **Point 3.** Use `two times`, and write `UNIT = 1` in the snippet, because the field is in square metres.
- **Point 4.** Save a layer as `my-parcels`, once as a GeoPackage and once as a Shapefile.
