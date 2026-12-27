# How we tested: The file opens, but it is wrong for the next job

This page shows some of the tests behind the [play](../plays/the-file-opens-but-it-is-wrong-for-the-next-job.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

All the tests are of 2026-12-27. We wrote each failure in a log when it happened.

## 1. The same towns, without their colors

We took the 330 towns of Emilia-Romagna, with a color for each of the 9 provinces. We exported them to a GeoPackage and opened the file again:

![Two maps of the same 330 towns. On the left each of the 9 provinces has its color. On the right all the towns have the same color.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-file-opens-but-it-is-wrong-for-the-next-job/v1/01-colors.svg)

The file is right. For a colleague who wants your map, it is not. "Package layers" writes a GeoPackage too, and there the colors arrive.

We did the same with the other formats of the play:

![A table with seven files and four columns: shapes, names, whole table, colors and labels. Only the GeoPackage from "Package layers" has a tick in all of them.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-file-opens-but-it-is-wrong-for-the-next-job/v1/02-what-arrives.svg)

The CSV has a cross on the names because one of them breaks. The tool wrote `Forlì` in the letters of Windows, and QGIS read it as UTF-8.
LibreOffice also turned the code `033001` into the number 33001. This is why the play asks for an XLSX.

## 2. Our first check said READY for an empty web page

Web maps read the numbers of a GeoJSON as degrees. A separate reader, an agent that did not know the play, took a file with numbers in metres and changed only its label to EPSG:4326.
The first number was 620808.613, and a longitude stops at 180. Our first draft answered:

```text
  degrees  yes
READY for this job
```

It looked at the label and not at the place. Now it compares where the layer is, for every file that has shapes:

```text
  records  60 of 60
  shapes   60 of 60
  values   the same
  place    NOT the same
  degrees  yes
  format   .geojson
NOT READY. This job needs: place
```

## 3. For a drawing, the answer was the contrary of the truth

The same reader made two DXF files of 60 points. One had all the names, the other had none. The first draft refused the good one and accepted the other:

| DXF | Names that arrive | First draft | Now |
|---|---|---|---|
| "Feature symbology", labels on | 60 | NOT READY: place | READY |
| "No symbology", labels on | 0 | READY | READY only if you accept the lines with CAREFUL |

In a DXF with symbols each point is a small block, and QGIS cannot say how large that layer is. Now the snippet measures the records one by one, and it has a line for the names.

Then we lost 9 names out of 60 with the right options. We thought of labels that overlap. It was the style: we had colors by value, and 9 records had no value.
A DXF has only what the map draws, so those records were not in the drawing at all.

## 4. A right file was refused, and there was nothing to correct

After those corrections a second reader made only ordinary deliveries, about 280 in each version of QGIS. Every layer with colors by classes of numbers was refused, also when all its colors arrived:

```text
  style    NOT the same
NOT READY. This job needs: style
```

We compare the style as QGIS writes it. QGIS writes `trimtrailingzeroes="1"` in the file, and `"0"` after it has read it once. The colors are the same.
Now the snippet lets QGIS read both styles once, and then compares them. A color that is really different is still found.

The second reader also found a project with a joined table, a text that looks like a date, and the drawing of a small building. All three were right, and all three were refused. We corrected them.

## 5. A small question to a large file on a web page

We put 1,000,000 buildings on a local server that counts what it sends, and asked for a square of 2 km:

| File | Size | Data sent | Requests |
|---|---|---|---|
| GeoJSON | 397 MB | 795 MB | 328 |
| FlatGeobuf | 239 MB | 0.5 MB | 13 |

The GeoJSON was sent two times, because the reader first looks at the file and then takes the records. The reader was GDAL and not a browser.

## What these tests do not show

- We used the tools of QGIS from its Python, not its windows. The names of the menus come from the program, but nobody followed them by hand for this page.
- No commercial CAD program, no Microsoft Excel, no ArcGIS and no web page in a browser.
- Style files, fonts and pictures outside the folder. The snippet cannot see them.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3, LibreOffice 26.8.3, GDAL 3.12.4, on Windows 11. The last version answers right on 76 deliveries, in both versions of QGIS.
Data: the towns and the provinces of [ISTAT](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/), 1 January 2026, generalized, CC BY 4.0. The points and the buildings are invented.

## Make the data again

This repo has no data files. The boundaries are one file of ISTAT, [10 MB](https://www.istat.it/storage/cartografia/confini_amministrativi/generalizzati/2026/Limiti01012026_g.zip). Do not extract it.

This code makes the towns and the 60 points. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
import random
from pathlib import Path
import geopandas as gpd
import pandas as pd
from shapely.geometry import Point

FOLDER = Path("path/to/empty-folder")  # change this
ISTAT = "path/to/Limiti01012026_g.zip"  # change this

def read(name):  # the texts are UTF-8, and the file does not say it
    layer = gpd.read_file(f"zip://{ISTAT}!{name}01012026_g/{name}01012026_g_WGS84.shp", encoding="utf-8")
    return layer[layer.COD_REG == 8]  # Emilia-Romagna

provinces = read("ProvCM")[["COD_UTS", "DEN_UTS"]].rename(columns={"DEN_UTS": "province"})
towns = read("Com").merge(provinces, on="COD_UTS")
towns = towns.assign(town_code=towns.PRO_COM_T, town_name=towns.COMUNE, area_km2=(towns.area / 1e6).round(3), chief_town=towns.CC_UTS == 1)
towns[["town_code", "town_name", "province", "area_km2", "chief_town", "geometry"]].to_file(FOLDER / "towns.gpkg", layer="towns")

dice, n = random.Random(3), range(60)
sensors = pd.DataFrame({
    "code": [f"{i:05d}" for i in n],
    "name": [f"{('Forlì', 'Cantù', 'Lodi')[i % 3]} {i}" for i in n],
    "kind": [("main", "side", "test")[i % 3] for i in n],
    "placed_on": pd.to_datetime([None if i % 9 == 4 else f"2026-{i % 12 + 1:02d}-15" for i in n]),
    "active": [i % 2 == 0 for i in n],
    "reading": [None if i % 7 == 3 else round(dice.uniform(-5, 99), 3) for i in n],
    "price": [1234567.5 + i for i in n],
})
places = [Point(620000 + dice.uniform(0, 40000), 4910000 + dice.uniform(0, 30000), round(dice.uniform(1, 90), 1)) for i in n]
gpd.GeoDataFrame(sensors, geometry=places, crs=32632).to_file(FOLDER / "sensors.gpkg", layer="sensors")
```

The other files come from these two layers:

- **The colors.** Give the towns a style "Categorized" on `province`, and labels with `town_name`. Give the points a style "Graduated" on `reading`.
- **The good and the wrong files.** Export the layers as step 3 of the play says, then leave out one thing each time.
- **The web page that stays empty.** Run "Assign projection" with EPSG:4326 on the points, and save them as a GeoJSON. "Reproject layer" is the right tool.
- **The 1,000,000 buildings.** The code is on the page of [another play](one-small-area-and-qgis-reads-the-whole-file.md#make-the-data-again). Save them in EPSG:4326.
