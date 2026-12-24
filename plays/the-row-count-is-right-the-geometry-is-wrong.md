---
title: "The row count is right, the geometry is wrong"
description: "Compare a layer with its copy, record by record, and find geometries that are empty, moved, cut or on the wrong record."
slug: the-row-count-is-right-the-geometry-is-wrong
version: 1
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

1. Keep the source as it is. Work only on the copy.
2. Choose the key: a field that identifies each record in both layers. It has no empty values and no duplicates.
3. Do not use the row number or `fid` as the key. A conversion can number the records again.
4. If there is no key, add one to the source and repeat the conversion.
5. Open the two layers in the same QGIS project, without filters.
6. Run the snippet. Without Python, use "How to check" on a larger group of records.
7. Read the result in this order: keys first, then empty geometries, then the rest. A wrong key makes every other line useless.
8. Find the cause in "What can go wrong" and correct the conversion. Do not correct single shapes in the copy.
9. Convert again and repeat the comparison, until you can explain every line that is left.
10. Save the last result with the delivery, with the date and the names of the two layers.

This play does not repair geometries, and it does not tell you if the source was right.
Without a common key it cannot compare single records.

## Snippet

It reads two layers that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
from collections import Counter, defaultdict
from qgis.core import QgsCoordinateTransform, QgsCsException, QgsProject

SOURCE, COPY = "source layer", "copy layer"  # change these: the names in the Layers panel
KEY_SOURCE, KEY_COPY = "id", "id"  # change these: the key field in each layer
TOLERANCE = 0.00001  # the largest shift you accept, in the units of the source layer

def find(name, key):
    layers = QgsProject.instance().mapLayersByName(name)
    if len(layers) != 1:
        raise ValueError(f"{len(layers)} layers with the name '{name}'. There must be one.")
    if layers[0].fields().lookupField(key) < 0:
        raise ValueError(f"The layer '{name}' has no field '{key}'.")
    return layers[0]

def measure(geometry):
    if geometry.isNull() or geometry.isEmpty():
        return None
    box, shape = geometry.boundingBox(), geometry.constGet()
    return {
        "box": (box.xMinimum(), box.yMinimum(), box.xMaximum(), box.yMaximum()),
        "size": geometry.area() or geometry.length(),
        "parts": shape.partCount(),
        "vertices": shape.nCoordinates(),
        "valid": geometry.isGeosValid(),
    }

def read(layer, key, to_crs):
    transform = QgsCoordinateTransform(layer.crs(), to_crs, QgsProject.instance())
    records, keys = {}, Counter()
    for feature in layer.getFeatures():
        name, geometry = str(feature[key]).strip(), feature.geometry()
        keys[name] += 1
        try:
            geometry.transform(transform)
            records[name] = measure(geometry)
        except QgsCsException:
            records[name] = "error"
    return records, keys

source, copy = find(SOURCE, KEY_SOURCE), find(COPY, KEY_COPY)
before, keys_before = read(source, KEY_SOURCE, source.crs())
after, keys_after = read(copy, KEY_COPY, source.crs())
found = defaultdict(list)
for name in keys_before | keys_after:
    if name in ("", "NULL", "None"):
        found["1 empty key"].append(f"{keys_before[name]} records before, {keys_after[name]} after")
    elif name not in after:
        found["1 missing in the copy"].append(name)
    elif name not in before:
        found["1 only in the copy"].append(name)
    elif keys_before[name] > 1 or keys_after[name] > 1:
        found["1 duplicate key"].append(name)
    elif before[name] is None or after[name] is None:
        if before[name] != after[name]:
            found["2 empty on one side only"].append(name)
    elif "error" in (before[name], after[name]):
        found["2 coordinates outside the CRS"].append(name)
    else:
        a, b = before[name], after[name]
        if max(abs(x - y) for x, y in zip(a["box"], b["box"])) > TOLERANCE:
            found["3 moved or resized"].append(name)
        if abs(a["size"] - b["size"]) > 0.001 * a["size"]:
            found["3 area or length changed by more than 0.1%"].append(name)
        if a["parts"] != b["parts"]:
            found["3 different number of parts"].append(name)
        if a["vertices"] != b["vertices"]:
            found["3 different number of vertices"].append(name)
        if a["valid"] and not b["valid"]:
            found["3 valid before, not valid now"].append(name)

print(f"Records: {sum(keys_before.values())} in the source, {sum(keys_after.values())} in the copy")
for kind, names in sorted(found.items()):
    print(f"{len(names):6}  {kind}: {', '.join(sorted(names)[:5])}")
print("Every key has the same geometry, within the tolerance." if not found else "The numbers at the start of a line count the keys. Five keys are shown.")
```

The two layers can have a different CRS: the snippet moves the copy to the CRS of the source before it compares.

## What can go wrong

- **"moved or resized" for every record.** The copy has the wrong CRS label, or X and Y are exchanged. Compare the extents of the two layers: exchanged numbers mean exchanged axes, very large numbers mean metres read as degrees.
- **Several lines of group 3, for almost every record.** The shapes are probably on the wrong records. A join by row number or a different sort order can do this. Repeat it with the key.
- **"different number of parts" for some records.** The conversion kept only one part of each shape, for example the largest island. Use a multipart type for the output.
- **"different number of vertices", with a small change of area.** The geometry was simplified or rounded. Look for a simplify option or a low coordinate precision.
- **"empty on one side only".** The conversion could not read or write those shapes. Look at its log for the same keys.
- **"duplicate key" and "missing in the copy" together.** One record was written twice and another was lost, so the count is still right.
- **"valid before, not valid now".** Rounding or a repair tool changed the shape. Look at those records on the map.
- **Every key is missing, but the values look the same.** The type changed, for example from `1` to `1.0`, or the text was cut. Use a text key, and keep it short.
- **Small moves for every record after a change of CRS.** The two transformations are not equal. Raise `TOLERANCE` only to a value that you can accept, and write it in the delivery.

The snippet compares the box, the size, the parts and the vertices, not each coordinate.
Two different shapes can have the same values, but it is rare.

## How to check

Do this without the snippet, with `ogrinfo`. It comes with QGIS: on Windows, open the OSGeo4W Shell.

1. Choose at least five keys: a very large shape, a very small one, and others far from each other.
2. Run this on the source, with your file, layer, key field and keys:
   `ogrinfo -q -dialect SQLite -sql "SELECT id, ST_MinX(geom) AS min_x, ST_MinY(geom) AS min_y, ST_MaxX(geom) AS max_x, ST_MaxY(geom) AS max_y, ST_NPoints(geom) AS vertices FROM roads WHERE id IN ('A1', 'A2')" source.gpkg`
3. Run the same command on the copy. In a Shapefile the geometry field is `geometry`, not `geom`.
4. If the CRS is different, write `ST_Transform(geom, 4326)` in place of `geom` in both commands.
5. Compare the two answers, key by key.

**Expected result:** for each key the numbers are the same, or differ less than your tolerance.
**Failed check:** a key has other numbers or no numbers. Then the copy is wrong, even if the count is right. Go back to step 8 of the play.

Five keys do not prove that the whole layer is right. They tell you if you can trust the result of the snippet.

## Tested with

The source had 240 countries. Three good copies gave no differences: GeoPackage, Shapefile and a copy in another CRS.
Eight copies were damaged on purpose, and all of them still had 240 records. The snippet reported each one.
One of them had every shape on the wrong record: its extent and its total area were the same as the source.
The snippet also found two exchanged records in a point layer and in a line layer.
`ogrinfo` gave the same answer on two good copies and on the copy with the shapes on the wrong records.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, GDAL 3.12.4, on Windows 11
- Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain
- Date: 2026-12-24
- Not tested: Linux and macOS, layers on a database server, layers with millions of records. The snippet ran in the Python of QGIS, not in its console window.
