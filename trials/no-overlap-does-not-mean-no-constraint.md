# How we tested: No overlap does not mean no constraint

This page shows some of the tests behind the [play](../plays/no-overlap-does-not-mean-no-constraint.md), with the ones that failed.
Each number and each figure comes from a real run. You do not need this page to use the play.

We wrote each failure in a log on the day of the test, 2026-12-27.

## 1. A real layer with 195 towns of zeros

ISPRA publishes the flood zones of Italy. For frequent floods, its license file says that the data of the old river basin authority of the Marche were not available.
The layer does not say it. A table of the same office does, with `-1`:

![Map of the 225 towns of the Marche region. 195 towns in the middle have no data. 20 towns next to them have data, but perhaps only for a part. 10 towns in the south and in the north are away from the gap. Five sites are marked with letters.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/no-overlap-does-not-mean-no-constraint/v1/01-towns.svg)

In each of the 195 towns the layer has 0 square metres of flood zones, as in a town without floods.

## 2. The same zero, different answers

We put five sites of about 20 hectares on that map. In four of them the overlap is zero:

![Bars for five sites. Colli del Tronto: touched 8.92 hectares, not touched 11.02. Folignano: not touched 19.95. Senigallia: not verified 19.96. Castel di Lama and Ascoli: not verified 10.47, not touched 9.48. Pesaro and Fano: not verified 19.97.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/no-overlap-does-not-mean-no-constraint/v1/02-three-answers.svg)

The snippet, the tools of QGIS and GeoPandas agree on these numbers.

## 3. Our first example was wrong

The first draft took each town with data as studied. For a site between Pesaro and Fano it said:

```text
flood: NOT VERIFIED 11.50 ha, not touched 8.46 ha
```

A separate reader, an agent that did not know the play, looked at the zones of Pesaro. They are all in the north-west corner of the town: 0.27 square kilometres for frequent floods, and 10.98 for less frequent ones.
So the study probably covers only that corner, and "not touched" was not sure. Now the play leaves out the towns that touch a town without data. In the Marche 10 of 30 stay.
This is prudent and not exact: we did not find the border of the study.

## 4. A damaged zone became a hole

The same reader made a zone with two parts that overlap, over the whole site. The first draft said:

```text
not touched 16.00 ha
```

The right answer is "touched", for all the 16 hectares. To repair a damaged shape QGIS has two methods. The usual one makes a hole where the shape covers the land two times. Now the snippet uses the other one.

## 5. One point outside the site stopped everything

A well 50 metres outside a site stopped the report of all the layers:

```text
QGIS could not calculate a shape: no reason given. Use 'Fix geometries' on the layers.
```

We had written this stop on purpose, because a calculation that fails looks like "no constraint". But for a point outside a polygon QGIS also gives a shape without a value, and that is not a failure.
Our tests had only a point far away. Now the snippet looks if the two shapes meet before it stops.

## 6. A warning that nobody could solve

In the second draft each layer with a filter had a "CAREFUL", and the play said to solve it. But the play itself asks for a filter, so a second reader could not go on.
Now a filter is a "NOTE", with its text. "CAREFUL" is for what can hide a constraint: an empty layer, records without a shape, closed lines, a site outside the extent of the layer.

The two readers found 22 defects in all. We corrected them in the text or in the snippet, and no reader has tried the last version.

## What these tests do not show

- We did not check if a flood zone is in the right place.
- We do not know where the study of the Marche ends. We know only which towns have no data.
- We used the Python of QGIS, not its windows, and no layer on a server.
- The five sites are not real projects.

Tools: QGIS 3.44.10 and 4.2.3, GeoPandas and Shapely, on Windows 11.
Data: ISPRA, [Mosaicatura delle aree a pericolosità idraulica](https://idrogeo.isprambiente.it/app/page/open-data), v. 5.0, 2020, CC BY-SA 4.0, and its indicators by town, CC BY 4.0. ISTAT, boundaries of 1 January 2026, CC BY 4.0. The other layers are invented.

## Make the data again

This repo has no data files. The open files are here:

| Open file | Address and size | What we used |
|---|---|---|
| Flood zones, ISPRA, v. 5.0, 2020 | [ZIP, 754 MB](https://idrogeo.isprambiente.it/opendata/wms/Mosaicatura_ISPRA_2020_aree_pericolosita_idraulica.zip) | The four files `HPH_Mosaicatura_ISPRA_2020_pericolosita_idraulica_elevata`: frequent floods, 351 MB |
| Towns, ISTAT, 1 January 2026, detailed | [ZIP, 99 MB](https://www.istat.it/storage/cartografia/confini_amministrativi/non_generalizzati/2026/Limiti01012026.zip) | The folder `Com01012026`. The Marche have `COD_REG` = 11 |
| Indicators by town, ISPRA, read on 2026-12-27 | [CSV, 4 MB](https://idrogeo.isprambiente.it/api/pir/comuni/export?outputFormat=csv) | The field `ar_id_p3`. It is `-1` where there are no data |

Join the table to the towns with `pro_com` = `PRO_COM`. Each site is a rectangle, 500 metres wide and 400 high. These are the coordinates of its south-west corner, in EPSG:32632:

| Site | East | North |
|---|---|---|
| Colli del Tronto, on a flood zone | 887906.79 | 4755973.43 |
| Folignano | 879827.55 | 4751291.94 |
| Senigallia | 839539.98 | 4844342.66 |
| Border of Castel di Lama and Ascoli Piceno | 885514.51 | 4756313.99 |
| Border of Pesaro and Fano | 816451.07 | 4862913.91 |

This code makes the damaged zone of point 4 and the well of point 5, with their site. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd
from shapely.geometry import MultiPolygon, Point, box

FOLDER = Path("path/to/empty-folder")  # change this
x, y = 500000, 5000000
layers = {
    "site": box(x, y, x + 400, y + 400),  # 16 hectares
    "studied": box(x - 5000, y - 5000, x + 5000, y + 5000),
    "damaged_zone": MultiPolygon([box(x - 100, y - 100, x + 500, y + 500), box(x - 50, y - 50, x + 900, y + 600)]),  # two parts that overlap
    "well": Point(x + 450, y + 200),  # 50 metres outside the site
}
for name, shape in layers.items():
    gpd.GeoDataFrame({"name": [name]}, geometry=[shape], crs=32632).to_file(FOLDER / f"{name}.gpkg", layer=name)
```
