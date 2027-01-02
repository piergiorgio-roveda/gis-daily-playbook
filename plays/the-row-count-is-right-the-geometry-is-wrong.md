---
title: "The row count is right, the geometry is wrong"
description: "Compare a layer with its copy, record by record, and find geometries that are empty, moved, cut or on the wrong record."
slug: the-row-count-is-right-the-geometry-is-wrong
version: 2
---

# The row count is right, the geometry is wrong

## Problem

You convert, import or reproject a layer, you count the records, and the number is the same.
The count says nothing about the shapes: they can be empty, moved, simplified, or attached to the wrong record.
The person who opens the map finds the error, often after the delivery.

## When you need it

- You moved a layer to another format, another database or another CRS (coordinate reference system).
- A script or an agent changed the layer and tells you that all the records are there.
- You must declare that a delivery is complete.

You do not need it if the geometry had to change, as in a clip or a dissolve: the comparison would report every record.

## Steps

1. Keep the original file as it is, and work on copies. In this play, the source is the layer before the conversion.
2. Choose the key: a field that identifies each record in both layers. It has no empty values and no duplicates: the snippet tells you if it has.
3. Do not use the row number or `fid` as the key. A conversion can number the records again.
4. If there is no key, make a copy of the original and add the key there. Use it as the source, and repeat the conversion from it.
5. Open the two layers in the same QGIS project, without filters.
6. Run the snippet. Without Python, use "How to check" on a larger group of records.
7. Read the result in this order: the CRS and the extent of the two layers, then the lines that start with 1, 2 and 3. A wrong key makes every other line useless.
8. Find the cause in "What can go wrong" and correct the conversion. Do not correct single shapes in the copy.
9. Convert again and repeat the comparison, until you can explain every line that is left.
10. The snippet only prints. Copy its last result into a text file, with the date and the names of the two files, and keep it with the delivery.

This play does not repair geometries, and it does not tell you if the source was right.
Without a common key it cannot compare single records.

Do you want to try it first? There is an [exercise](https://huggingface.co/datasets/pjhooker/the-row-count-is-right-the-geometry-is-wrong) with one layer and eight copies, all with the same number of records. You find the damaged ones, and then you read the answers. You do not need it to use the play.
It is on Hugging Face, a site for data and models. You can download it without an account.

## Snippet

It reads two layers that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
import math
from collections import Counter, defaultdict
from qgis.core import QgsCoordinateTransform, QgsCsException, QgsProject, QgsUnitTypes

SOURCE, COPY = "source layer", "copy layer"  # change these: the names in the Layers panel
KEY_SOURCE, KEY_COPY = "id", "id"  # change these: the key field in each layer
TOLERANCE = 0.01  # the largest shift you accept, in metres
SHOW = 5  # how many keys to show in each line. Use a large number to see all of them

def find(name, key):
    layers = QgsProject.instance().mapLayersByName(name)
    if len(layers) != 1:
        raise ValueError(f"{len(layers)} layers with the name '{name}'. There must be one.")
    layer = layers[0]
    if layer.fields().lookupField(key) < 0:
        raise ValueError(f"The layer '{name}' has no field '{key}'.")
    if not layer.crs().isValid():
        raise ValueError(f"The layer '{name}' has no CRS. Find the right one before you compare.")
    if key.lower() == "fid":
        print("Warning: 'fid' can change in a conversion. Use another key if you can.")
    numbers = ", ".join(f"{x:.2f}" for x in corners(layer.extent()))
    print(f"{name}: {layer.crs().authid()}, extent {numbers}")
    return layer

def corners(box):
    return box.xMinimum(), box.yMinimum(), box.xMaximum(), box.yMaximum()

def read(layer, key, to_crs):
    transform = QgsCoordinateTransform(layer.crs(), to_crs, QgsProject.instance())
    shapes, keys = {}, Counter()
    for feature in layer.getFeatures():
        name, shape = str(feature[key]).strip(), feature.geometry()
        keys[name] += 1
        try:
            shape.transform(transform)
        except QgsCsException:
            shape = None
        shapes[name] = shape
    return shapes, keys

def outside(shape):
    return shape is None or not (shape.isEmpty() or all(map(math.isfinite, corners(shape.boundingBox()))))

def cells(shape):
    return {(math.floor(v.x() / limit), math.floor(v.y() / limit)) for v in shape.vertices()}

def near(some, others):
    around = [(i, j) for i in (0, -1, 1) for j in (0, -1, 1)]
    return all(any((x + i, y + j) in others for i, j in around) for x, y in some)

source, copy = find(SOURCE, KEY_SOURCE), find(COPY, KEY_COPY)
unit = QgsUnitTypes.fromUnitToUnitFactor(QgsUnitTypes.DistanceMeters, source.crs().mapUnits())
limit, largest = TOLERANCE * unit, 0  # in the units of the source: degrees, metres or feet
before, keys_before = read(source, KEY_SOURCE, source.crs())
after, keys_after = read(copy, KEY_COPY, source.crs())
found = defaultdict(list)
for name in keys_before | keys_after:
    a, b = before.get(name), after.get(name)
    if name in ("", "NULL", "None"):
        found["1 empty key"] += ["source"] * keys_before[name] + ["copy"] * keys_after[name]
    elif name not in after:
        found["1 missing in the copy"].append(name)
    elif name not in before:
        found["1 only in the copy"].append(name)
    elif keys_before[name] > 1 or keys_after[name] > 1:
        found["1 duplicate key"].append(name)
    elif outside(a) or outside(b):
        found["2 coordinates outside the CRS"].append(name)
    elif a.isEmpty() or b.isEmpty():
        if a.isEmpty() != b.isEmpty():
            found["2 empty on one side only"].append(name)
    else:
        shift = max(abs(x - y) for x, y in zip(corners(a.boundingBox()), corners(b.boundingBox())))
        size_a, size_b = a.area() or a.length(), b.area() or b.length()
        count_a, count_b = a.constGet().nCoordinates(), b.constGet().nCoordinates()
        if shift > limit:
            found["3 moved or resized"].append(name)
            largest = max(largest, shift)
        if abs(size_a - size_b) > 0.001 * size_a:
            found["3 area or length changed by more than 0.1%"].append(name)
        if a.constGet().partCount() != b.constGet().partCount():
            found["3 different number of parts"].append(name)
        if count_a != count_b:
            found["3 fewer vertices" if count_b < count_a else "3 more vertices"].append(name)
        elif shift <= limit and not (near(cells(a), cells(b)) and near(cells(b), cells(a))):
            found["3 vertices moved inside the shape"].append(name)
        if a.isGeosValid() and not b.isGeosValid():
            found["3 valid before, not valid now"].append(name)

print(f"Records: {sum(keys_before.values())} in the source, {sum(keys_after.values())} in the copy")
for kind, names in sorted(found.items()):
    print(f"{len(names):6}  {kind}: {', '.join(sorted(names)[:SHOW])}")
if largest:
    print(f"The largest shift is about {largest / unit:.3g} metres.")
if not found:
    print("Every key has the same geometry, within the tolerance.")
```

Before each line there is the number of keys, and after it the first keys. For empty keys it is the number of records.
The two layers can have a different CRS: the snippet moves the copy to the CRS of the source before it compares.
One centimetre is a good tolerance for most conversions. Raise it only to a value that you can accept, and write it in the delivery.

## What can go wrong

If almost every record has a problem, look at the two extents first:

- **The numbers are exchanged.** X and Y are exchanged in the copy.
- **The copy is in degrees, but its numbers are very large.** The coordinates are metres with the wrong CRS label. You can also see "coordinates outside the CRS".
- **The copy is in metres, but its numbers are between -180 and 180.** The coordinates are degrees with the wrong CRS label.
- **The extents agree, and there are only "fewer vertices".** The geometry was simplified, or parts were lost. Look for a simplify option.
- **The extents agree, and there are both "fewer" and "more vertices".** The shapes are probably on the wrong records. A join by row number or a different sort order can do this. Repeat it with the key.

Then look at the single lines:

- **"has no CRS".** The conversion lost the CRS. Find it in the source or in the options of the conversion. Do not guess it.
- **A few records have several lines of group 3.** Their shapes can be exchanged between them. Look at those keys on the map, with the source on top.
- **"vertices moved inside the shape".** Someone edited the copy, or a tool snapped or rounded the coordinates.
- **"different number of parts" and "fewer vertices".** The conversion kept only one part of each shape, for example the largest island. Use a multipart type for the output.
- **"empty on one side only".** The conversion could not read or write those shapes. Raise `SHOW` to see all the keys, and look for them in its log.
- **"duplicate key" and "missing in the copy" together.** One record was written twice and another was lost, so the count is still right.
- **"only in the copy", and as many "missing".** The key changed, for example from `1` to `1.0`, or its text was cut. Use a short text key.
- **"empty key".** Those records are not compared. Give them a key, or check them by hand.
- **"valid before, not valid now" for a few records.** Rounding or a repair tool changed the shape. For almost every record, look at the CRS first.

The snippet does not compare the height (Z), the order of the vertices or the other fields.

## How to check

Do this without the snippet, with `ogrinfo`. It comes with QGIS: on Windows, open the OSGeo4W Shell.

1. Look at the map and choose at least five keys: a very large shape, a very small one, and others far from each other.
2. Run this on the source, with your file, layer, key field and keys:
   `ogrinfo -q -dialect SQLite -sql "SELECT id, ST_MinX(geom) AS min_x, ST_MinY(geom) AS min_y, ST_MaxX(geom) AS max_x, ST_MaxY(geom) AS max_y, ST_NPoints(geom) AS vertices FROM roads WHERE id IN ('A1', 'A2')" source.gpkg`
3. Run the same command on the copy, with its own file, layer and key field. In a Shapefile the layer has the name of the file, and the geometry field is `geometry`.
4. If the CRS is different, write `ST_Transform(geom, 4326)` in place of `geom` in both commands.
5. Compare the two answers, key by key.

**Expected result:** for each key the numbers are the same, or differ less than your tolerance. In degrees, one centimetre is about 0.0000001.
**Failed check:** a key has other numbers or no numbers. Then the copy is wrong, even if the count is right. Go back to step 8 of the play.

Five keys do not prove that the whole layer is right. They tell you if you can trust the result of the snippet.
This check does not see a layer without a CRS, or a vertex moved inside a shape.

## Tested with

The source had 240 countries. Three good copies gave no differences: GeoPackage, Shapefile and a copy in another CRS.
Eleven copies were damaged on purpose, and all of them still had 240 records. The snippet reported each one.
One of them had every shape on the wrong record: its extent and its total area were the same as the source.
A smaller test had a source in metres, with one good copy and one with the wrong CRS label.
`ogrinfo` agreed with the snippet on two good copies and on the copy with the shapes on the wrong records.
A separate reader, an agent that did not know the play, followed a first version. This version corrects what the reader found.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, GDAL 3.12.4, on Windows 11
- Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain
- Date: 2026-12-25
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-row-count-is-right-the-geometry-is-wrong.md)
- Not tested: Linux and macOS, layers on a database server, layers with millions of records. The snippet ran in the Python of QGIS, not in its console window.
