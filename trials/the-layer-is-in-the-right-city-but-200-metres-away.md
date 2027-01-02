# How we tested: The layer is in the right city, but 200 metres away

This page shows some of the tests behind the [play](../plays/the-layer-is-in-the-right-city-but-200-metres-away.md), with the ones that failed.
Each number and each figure comes from a real run. You do not need this page to use the play.

We wrote each failure in a log when it happened, on 2026-12-26. There are more than 35 lines in it. These are the ones that changed the play most.

## 1. The shapes are right, the label is wrong

We took 2,709 buildings in the centre of Milan and gave them the coordinates of ED50, an old European CRS. Their label still said WGS 84.
So we knew the right answer before the test.

![Two maps of the centre of Milan. With the wrong label the buildings are 215 metres to the north-east. With the right label they are on the map.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-layer-is-in-the-right-city-but-200-metres-away/v1/01-wrong-label.svg)

Some buildings of the map are missing in the figure, for example the cathedral. We downloaded only the buildings with a simple shape.

Then we tried the two tools that people use to correct this:

![Set layer CRS changes only the label, and the buildings go back to their place. Reproject layer changes the numbers too, and the buildings stay 215.9 metres away.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-layer-is-in-the-right-city-but-200-metres-away/v1/04-two-tools.svg)

This is why the play says to use the first tool, and not the second.

## 2. Test every CRS, not only the ones that you know

You can try some names until the map looks good. We wanted a measure.
The snippet reads three corners of buildings with every CRS that is used in that place:

![A scale of distances. Of 111 CRS, only ED50 / UTM zone 32N leaves the layer within 25 metres of the map, at 0.8 metres. The label leaves it at 215 metres.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-layer-is-in-the-right-city-but-200-metres-away/v1/02-every-crs.svg)

In Milan it tests 111 of them in some seconds, and one is left.

## 3. Our first draft corrected a layer that nobody can correct

We turned the same buildings by 0.6 degrees and moved them by about 200 metres, as it happens with a drawing. No CRS is right for this layer.
The first draft gave an answer, and no warning:

```text
With its label, EPSG:32632, the layer is 202, 215, 203 metres from the map.
Tested 111 CRS that are used in this place. Within 25 metres: 1
  15.6 m  EPSG:23032  ED50 / UTM zone 32N
```

The distance alone was not enough. We had to compare the points with each other:

![Two layers read as ED50. In the old ED50 layer the three points are left by 8.9 metres in the same direction. In the turned layer they are left by 15.4, 1.7 and 15.5 metres in different directions.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-layer-is-in-the-right-city-but-200-metres-away/v1/03-turned-layer.svg)

The figure rounds the last distance to 15.5, and the snippet to 15.6. The published version says:

```text
15.6 m, points disagree by 18.4 m: EPSG:23032 ED50 / UTM zone 32N
The nearest is EPSG:23032 ED50 / UTM zone 32N. Pair by pair it leaves 15.4, 1.7, 15.6 metres.
STOP: the points disagree. One pair is wrong, or the layer is turned, stretched or wrong only in a part. A new label does not correct that.
```

Our second version stopped too often: 72 false alarms in 419 cases, because a click is never perfect. So now there are two lines, CAREFUL and STOP.

## 4. The reader broke it again

A separate reader, an agent that did not know the play, took points about 600 metres apart on the turned layer. Our text allowed it. The answer was wrong again, without a warning.
So the play now asks for points at the edges of the layer.

The reader also tried a right layer in Beijing, in degrees. The list had 48 CRS. Some were WGS 84 with another name, and some were false:

```text
0.0 m, points disagree by 0.0 m: EPSG:4214 Beijing 1954
0.0 m, points disagree by 0.0 m: EPSG:4326 WGS 84 <- the label
0.0 m, points disagree by 0.0 m: EPSG:4610 Xian 1980
```

The computer had no formula for Xian 1980, so it treated it as WGS 84 and said nothing. Now the snippet does not accept a guess. It says which CRS it could not test, and the same list has 22.

This has a price. In our 419 cases the right CRS was in the list 407 times before this change, and 368 after it. For 37 of the lost ones the earlier match was a guess.

## 5. One case that no measure can see

We took the right layer and moved it by hand, 83 metres to the east and 198 to the north. It is the same move as a wrong ED50 label. The answer was this:

```text
0.3 m, points disagree by 0.0 m: EPSG:23032 ED50 / UTM zone 32N
```

It is false, and the snippet cannot know it. This is why the play sends you to the documents of the data, and to the person who made the layer.

## What these tests do not say

- We made the error ourselves. We did not have a real old layer with its documents.
- They ran in the Python of QGIS, not in its windows. So there is no picture of the program here.
- A real old layer can leave some metres more. In Milan the formulas for ED50 differ by up to 10 metres, and the first layer of figure 3 shows it.
- Most of these buildings of Overture come from OpenStreetMap. The two are not independent.
- We did not test Linux, macOS or older versions of QGIS 3.

Tools: QGIS 3.44.10 and 4.2.3, GDAL 3.12.4 and 3.13.3, pyproj 3.7.2, on Windows 11.
Data: Overture Maps buildings, release 2026-12-16.0, and OpenStreetMap, 2026-12-26. License ODbL: © OpenStreetMap contributors, Overture Maps Foundation.

## Make the data again

This repo has no data files. There are five layers ready to download in the [exercise](https://huggingface.co/datasets/pjhooker/the-layer-is-in-the-right-city-but-200-metres-away), on Hugging Face. They are of Madrid, and the example of the play is in Milan.

The two sources give the data of the area from 9.178 to 9.203 east and from 45.456 to 45.474 north.

**Overture Maps**, release `2026-12-16.0`. This code reads the part of one file on the server, and writes the 2,709 buildings that are completely inside the area. It uses the network, for some MB.
It needs Python with GeoPandas and PyArrow. The PyArrow that comes with QGIS for Windows cannot read from that server, so use another Python. Old releases do not stay online for ever: on 2 January 2027 this one was not there any more.

```python
import geopandas as gpd
import pyarrow.compute as pc
import pyarrow.parquet as pq
from pyarrow import fs

OUT = "path/to/buildings.geojson"  # change this
PART = "overturemaps-us-west-2/release/2026-12-16.0/theme=buildings/type=building/part-00204-41b2bea4-db76-59f0-91ff-07b2d0830750-c000.zstd.parquet"
west, south, east, north = 9.178, 45.456, 9.203, 45.474
inside = (pc.field("bbox", "xmin") >= west) & (pc.field("bbox", "xmax") <= east) & (pc.field("bbox", "ymin") >= south) & (pc.field("bbox", "ymax") <= north)
server = fs.S3FileSystem(anonymous=True, region="us-west-2")
table = pq.read_table(PART, columns=["id", "geometry"], filters=inside, filesystem=server)
shapes = gpd.GeoSeries.from_wkb(table["geometry"].to_pylist(), crs=4326)
gpd.GeoDataFrame({"id": table["id"].to_pylist()}, geometry=shapes).to_file(OUT)
print(len(shapes))
```

**OpenStreetMap**, as it was that morning: 2,281 buildings and 5,939 roads. Save this query as `query.txt`, and send it with the command of our [card](../geodata/world/openstreetmap-buildings.md).

```text
[out:xml][timeout:120][date:"2026-12-26T08:20:51Z"][bbox:45.456,9.178,45.474,9.203];
(way["building"];way["highway"];);
(._;>;);
out;
```

The file `buildings.osm` opens in QGIS. The buildings are in the layer `multipolygons`, where `building` has a value. The roads are in `lines`, where `highway` has a value, except 70 closed ones in `multipolygons`.

This code makes the layers with an error from a file with the right buildings. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd
from pyproj import Transformer

FOLDER = Path("path/to/empty-folder")  # change this
RIGHT = "path/to/buildings.geojson"  # change this: the buildings of Overture Maps, in EPSG:4326
right = gpd.read_file(RIGHT)[["geometry"]].set_crs(4326, allow_override=True).to_crs(32632)
middle = Transformer.from_crs(4326, 32632, always_xy=True).transform(9.19, 45.464)
layers = {
    "ed50": right.to_crs(23032).geometry,  # the numbers of ED50, point 1
    "turned": right.rotate(0.6, origin=middle).translate(80, 190),  # point 3
    "moved_by_hand": right.translate(83, 198),  # point 5
}
for name, shapes in layers.items():
    gpd.GeoDataFrame(geometry=shapes.set_crs(32632, allow_override=True)).to_file(FOLDER / f"{name}.gpkg", layer=name)  # the label is always EPSG:32632
```

For ED50 pyproj chooses between formulas that differ by some metres. The choice can change with the files that are on your computer.
