---
title: "One small area, and QGIS reads the whole file"
description: "Find out before you start if a step needs seconds or an hour, and take only the part that you need out of a large file."
slug: one-small-area-and-qgis-reads-the-whole-file
version: 2
---

# One small area, and QGIS reads the whole file

## Problem

You have a few places and a file of a whole country. You ask which zones touch your places, and QGIS works for an hour.
Your question is small, but QGIS can read the whole file again for each place.
You do not know if you must wait or stop, and the next question costs another hour.

## When you need it

- You compare some places with a large file: towns with flood zones, sites with buildings, stops with roads.
- The file is a download, often a Shapefile or a GeoJSON, or it comes from a program that is not QGIS.
- A tool of QGIS writes "No spatial index exists for input layer, performance will be severely degraded".
- You will ask more than one question about the same area.

You do not need it for one place, or for "Join attributes by nearest", which reads the file only one time. It is about files on your computer, not about layers on a server.

## Steps

A spatial index is a list of where each shape is. With it, QGIS goes directly to the right records. Not every file has one.

1. If the large file is in a .zip, extract it first. Open your places and the large file in one project. Look at the map: the places must be on top of the right area.
2. Is your question about a distance, for example "within 300 metres"? Then make circles around your places. From here on, "your places" means the circles.
   - The places must be in a CRS (coordinate reference system) in metres that is right for your area, for example UTM. If they are not, run "Reproject layer" first. EPSG:4326 is in degrees, and in EPSG:3857 a metre is not a real metre.
   - Run "Buffer" with your distance. Set "Segments" to 100: with the usual 5 the circle is too small, and you lose records near the edge. Leave "Dissolve result" off.
3. Is the large file a Shapefile with a file `.qix` next to it? That is its index, and it can be older than the data. Then QGIS misses records and gives no warning. Create it again: properties of the layer, "Source", "Create Spatial Index". It takes some seconds and writes in the folder of the data.
4. Write the names of your places and of the large file in the snippet, and run it. It can take some minutes.
5. Read the answer, and follow the first of these lines that is true:
   - There is a NOTE, and you did not do that step: do it, and run the snippet again.
   - It says "nothing is near your places": solve it, and run the snippet again.
   - You can wait for that time: go to step 8 with the large file.
   - The part is more than half of the file: go to step 7.
   - In all the other cases: go to step 6.
6. Take the part out, once. Open the Processing Toolbox and run "Extract/clip by extent". The extent is the rectangle around all your places.
   - Input layer: the large file.
   - Extent: open the menu next to the box, then "Calculate from Layer", and choose your places. The box must end with the CRS of your places, for example `[EPSG:32632]`.
   - Clip features to extent: turn it on only if there is a CAREFUL about a shape with many points. Then the shapes are cut at the edge of the rectangle, so do not measure a whole shape in the part. If not, leave it off, and the shapes stay whole.
   - Extracted: a new GeoPackage. QGIS gives it an index by itself. Write the name and the date of the source in the file name. Then go to step 8.
7. The part is not much smaller than the file, so give an index to the whole file. For a Shapefile or a GeoPackage, press "Create Spatial Index" as in step 3. For another format, save the file once as a GeoPackage, with "Export" and "Save Features As". If there is a CAREFUL about a shape with many points, this is not enough: do step 6 for each group of places.
8. Ask your question. Below, "the data" is the part, or the large file if you did not take a part.
   - To know which records touch each place, run "Join attributes by location". "Join to features in" is your places, "By comparing to" is the data. Choose the join type "one-to-many", which writes a row for each match. A place without a match has one row with empty fields. To count only the matches, tick "Discard records which could not be joined".
   - In "Intersection", the data are the input layer and your places are the overlay layer. In the other order, points and lines disappear from the result, with no error.
9. Follow "How to check".

## Snippet

It reads two layers that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the two names at the top and run it.
Do not paste it line by line in the console. QGIS does not answer while it runs.

```python
import time
from qgis.core import QgsFeatureRequest, QgsProject, QgsRectangle, QgsVectorDataProvider, QgsVectorLayer

PLACES = "my places"  # change this: the layer with your places, as it is written in the Layers panel
LARGE = "my large file"  # change this: the large layer
MANY_POINTS = 1000000  # a shape with more points than this makes each step slow

def get_layer(name):
    found = QgsProject.instance().mapLayersByName(name)
    if len(found) != 1 or not isinstance(found[0], QgsVectorLayer) or not found[0].isValid():
        raise ValueError(f"There must be one vector layer with the name '{name}', and QGIS must be able to open it. Layers with this name: {len(found)}.")
    if not found[0].crs().isValid():
        raise ValueError(f"'{name}' has no CRS. Set the right one first.")
    return found[0]

def words(seconds):
    if seconds < 100:
        return "less than two seconds" if seconds < 2 else f"about {seconds:.0f} seconds"
    return f"about {max(seconds / 60, 2):.0f} minutes" if seconds < 5400 else f"about {seconds / 3600:.1f} hours"

def ask(box, check=True):  # what a tool does for one place: records found, most points in a shape, where the very large shapes are, seconds
    request = QgsFeatureRequest().setDestinationCrs(places.crs(), QgsProject.instance().transformContext()).setFilterRect(box)
    count, points, where, start = 0, 0, [], time.perf_counter()
    for feature in large.getFeatures(request):
        shape = feature.geometry()
        count += 1
        if check:
            shape.isGeosValid()  # the tools also check if each shape is valid, and for a very large one this takes time
        size = 0 if shape.isNull() else shape.constGet().nCoordinates()
        points = max(points, size)
        if size > MANY_POINTS:
            where.append(shape.boundingBox())
    return count, points, where, time.perf_counter() - start

def estimate(group):  # tries the widest place and some others, and calculates the time of all
    if not group:
        return 0
    group = sorted(group, key=lambda box: box.width() * box.height())
    first, rest, times = ask(group.pop())[3], group, []
    for box in rest[::max(1, len(rest) // 4)][:4]:
        if first + sum(times) < 10 or first < 60 and not times:  # do not try more places than necessary
            times.append(ask(box)[3])
    return first + len(rest) * (sum(times) / len(times) if times else first)

places, large = get_layer(PLACES), get_layer(LARGE)
boxes = [feature.geometry().boundingBox() for feature in places.getFeatures() if not feature.geometry().isEmpty()]
if not boxes:
    raise ValueError(f"'{PLACES}' has no shapes.")
index = int(large.hasSpatialIndex()) == 2
possible = bool(large.dataProvider().capabilities() & QgsVectorDataProvider.CreateSpatialIndex)
total = large.featureCount()
state = "it has a spatial index" if index else "no spatial index" if possible else "no spatial index, and this format cannot get one in QGIS"
print(f"{LARGE}: {total:,} records, {large.storageType()}, {state}")
if "/vsizip/" in large.source():
    print("CAREFUL: the file is inside a .zip. Extract it first: see step 1")
elif index and large.storageType() == "ESRI Shapefile":
    print("NOTE: this index is a separate file, .qix. If you did not create it today, create it again: see step 3")
if places.crs().isGeographic() or places.crs().authid() == "EPSG:3857":
    print(f"NOTE: the CRS of your places is {places.crs().authid()}. If you made circles in it, they are wrong: see step 2")

around = QgsRectangle(boxes[0])
for box in boxes:
    around.combineExtentWith(box)
inside, points, where, _ = ask(around, False)
near = [box for box in boxes if any(box.intersects(shape) for shape in where)]  # these places read a very large shape
far = [box for box in boxes if not any(box.intersects(shape) for shape in where)]
print(f"{len(boxes):,} places, one after the other: {words(estimate(near) + estimate(far))}")
print(f"The part around your places: {inside:,} records, {100 * inside / max(total, 1):.1f} % of the file")
if near:
    print(f"CAREFUL: one shape has {points:,} points, and {len(near):,} places are near it. An index does not help there: clip in step 6")
if not inside:
    print("CAREFUL: nothing is near your places. Look at the map: a CRS can be wrong")
```

The time is for tools that ask one question for each place: "Join attributes by location", "Extract by location", "Clip" and similar ones.
"Intersection", "Overlap analysis" and "Join attributes by nearest" read the whole file one time, also with an index. For them only the smaller file of step 6 helps.

## What can go wrong

- **"one shape has … points".** Some layers join the rivers or the roads of a whole region in one shape. Each place near it makes QGIS read and check all its points again. Turn on "Clip features to extent" in step 6.
- **The tool stops, because a shape is not valid.** QGIS checks each shape in the area. Run "Fix geometries" on the large file, and use the result. If you tell QGIS to skip these shapes, they are missing from the part.
- **"nothing is near your places".** One of the two layers is in the wrong place. Look at the map, and check the CRS of each layer.
- **"has no CRS".** QGIS does not know where the layer is. Set the right CRS in the properties of the layer. Do not choose one only because the message goes away.
- **The part is empty, and it was ready at once.** The rectangle was in the wrong place. Read again the CRS at the end of the box "Extent".
- **Your places cover a region or a country.** In another CRS the edges of the rectangle are curves, and some records near them can stay out. Make a buffer of some kilometres around your places, and take the extent from it.
- **The part has records that touch no place.** This is right. The extent is a rectangle, and your places have another shape.
- **The time is wrong.** It is an estimate from a few places, and other programs use the disk too. It tells you seconds, minutes or hours.
- **The percentage is strange.** If the large layer has a filter, QGIS can count all the records of the file.
- **The source has a new version.** Your part does not know it. This is why its name has the date: take it out again.

## How to check

Do this without the snippet. It asks the same question to the large file and to the part, for one place only.

1. In the result of step 8, look for a place at the edge of the group with several matches. A part that is too small loses something there first. Select this place. If you made circles, select its circle.
2. Run "Join attributes by location" as in step 8, with "Selected features only" for your places and the large file as the data. Tick "Discard records which could not be joined". It takes the time of one place.
3. Run it again with the part in place of the large file.
4. Compare the number of records of the two results.

**Expected result:** the two numbers are the same, and they are not zero.
**Failed check:** the part has fewer records. Look at the extent in step 6 and at the distance in step 2.

This check does not see an old index or a wrong distance, because they are the same on both sides. Steps 2 and 3 are for them.

## Tested with

We compared the 55 towns around Bologna with the flood zones of Italy, published by ISPRA. The Shapefile has 351 MB with its table, no index, and only 28,791 records.
One of them has 2,756,811 points: it joins the zones along the rivers of the north, from the Po valley to the north-east, in one shape.

| Large file | One town | All 55 towns |
|---|---|---|
| The original Shapefile, no index | 127 seconds | about 2 hours, calculated |
| The whole file as a GeoPackage, with an index | 80 seconds | about 73 minutes, calculated |
| The part of step 6, with "Clip features to extent" | 0.3 seconds | 11 seconds, measured |

Taking the part out needed 135 seconds. It has 334 records. For the town at the edge, the three files give the same 2 zones.
To compare all the towns we turned off the check of the shapes in QGIS. The original then needed 58 minutes, measured, and the part 8 seconds. Both give the same 280 pairs.

A second test has 1,000,000 invented buildings and 300 circles in one town. There no shape is large, and the index is enough:

| Large file | Index | 300 circles |
|---|---|---|
| GeoPackage | yes | 0.2 seconds |
| Shapefile, after "Create Spatial Index" | yes | 0.2 seconds |
| Shapefile | no | 72 seconds |
| GeoJSON | not possible | about 55 minutes, calculated |
| The part of the GeoJSON, as a GeoPackage | yes | 0.4 seconds |

With 60 of these circles, "Intersection" needed 19 seconds with the circles as input. With the buildings as input it needed from 33 seconds to 7 minutes: it is slow when the circles are in a file, and faster when they are a temporary layer.
We also tried an old index next to a newer Shapefile: QGIS found 0 of 11 points, with no warning. After step 3 it found all of them.
A separate reader, an agent that did not know the play, tried a first draft on four jobs with other data: 40 schools and 600,000 trees, 18 towns and the flood zones, 12 areas and 200,000 wells, 500 plots everywhere.
The answers were 1,426, 125, 224 and 1,480 pairs, as in GeoPandas, but only because the reader corrected some steps. The reader found 15 defects. For example, circles that were too small, a result without points, an old index that was not seen. A second reader tried the corrected version with new data: 25 stops and 300,000 roads, 21 towns and the flood zones, 9 parks and 250,000 trees. The answers were right: 176, 360 and 141 pairs. This reader found 11 more points, and we corrected them. No reader has tried this last version.
- Tools: QGIS 3.44.10 and QGIS 4.2.3, on one computer with Windows 11 and a local disk. On another computer the times are different
- Data: ISPRA, [Mosaicatura delle aree a pericolosità idraulica](https://idrogeo.isprambiente.it/app/page/open-data), v. 5.0, 2020, CC BY-SA 4.0. [ISTAT boundaries](../geodata/italy/istat-administrative-boundaries.md) of 2026, CC BY 4.0. The buildings are invented
- Date: 2026-12-27
- Extracts of the tests, with the ones that failed: [how we tested](../trials/one-small-area-and-qgis-reads-the-whole-file.md)
- Not tested: Linux and macOS, network disks, layers on a server. The snippet, step 6 and the join ran in the windows of QGIS 4.2.3. The other steps ran in the Python of QGIS, and the names of the windows were not checked in QGIS 3
