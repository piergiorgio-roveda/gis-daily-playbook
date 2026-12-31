---
title: "The points are all there, but some are in the ocean"
description: "Find the records with a zero in place of a coordinate, keep them apart, and write how many have no position."
slug: the-points-are-all-there-but-some-are-in-the-ocean
version: 1
---

# The points are all there, but some are in the ocean

## Problem

You open a table with coordinates, and the layer has as many points as the table has rows. It looks complete.
But an empty cell became a zero before the table came to you. Those points are at 0,0, in the ocean near Africa.
With only one zero the point can be on land: a bus stop of Bologna goes to France or to Gabon, and it looks like a real place.

## When you need it

- The table comes from a sheet, a form, a phone or a program of the office.
- The map becomes very small when you zoom to the layer.
- A mean point, a nearest distance or a count in an area looks strange.

You do not need it for a coordinate that is wrong but not zero, such as two columns in the wrong order.
This play does not find the right position. It tells you which records have none.

## Steps

1. Keep the table that you received as it is. Write how many rows it has.
2. Open it in QGIS as points: "Layer", "Add Layer", "Add Delimited Text Layer". The X field is the longitude, and the Y field is the latitude.
   If the numbers are degrees, the CRS is EPSG:4326. If the decimals have a comma, tick "Decimal separator is comma".
   For a layer that is already open, start from step 3.
3. If the layer has a filter, remove it: right-click on the layer, "Filter", "Clear", "OK". Then right-click on the layer, "Show Feature Count", and compare the number with the rows of the table. If some rows are missing, see "What can go wrong".
4. Open the properties of the layer and read the "Extent" in "Information". It has four numbers: west, south, east and north.
   If one of them is 0 and your area is not there, you have found the problem. If no number is 0, go on: a zero can be hidden in a layer in metres.
5. Write the name of the layer in `LAYER`, and in `NAME` a field that you can recognise. Then run the snippet: the section "Snippet" says how. It lists the records with a zero, and selects the ones that are very probably wrong.
   Read the last lines too: if "The other points" go out of your area, see "What can go wrong".
   If NO POINT, WRONG, LOOK and NEAR ZERO are all 0, the snippet found no problem. Stop here. If only NO POINT is not 0, go to step 11.
6. Look at each record in the line LOOK. Zero can be right there: the meridian of Greenwich crosses London, and the equator crosses Kenya.
   Look at WRONG in the same way if your area is near one of these lines, or if the layer has the grid of a building site.
   In a large country a wrong zero can be in LOOK too. Zero is right only if the line really crosses your area.
   To add record 22 to the selection, open "Select Features by Expression", write `$id = 22`, and choose "Add to Current Selection" in the menu of the button. "Remove from Current Selection" does the opposite.
   The number of the record is not the number of the row in the attribute table.
7. Export the selected records to a new GeoPackage: right-click on the layer, "Export", "Save Selected Features As". "Save only selected features" must be on. This is the list for the person who made the table.
8. Click again on your first layer in the panel "Layers", because the new file can now be the active one. Choose "Edit", "Select", "Invert Feature Selection", and export the selected records to another GeoPackage. This is your layer. The records with no point are here too.
9. Ask for the missing positions. Tell the person where a zero can come from: in a sheet, a reference to an empty cell gives 0.
   This formula keeps the cell empty in Excel: `=IF(places!B3="","",places!B3)`. In LibreOffice write `$places.B3` in place of `places!B3`.
   In some languages the commas are semicolons and `IF` has another name, for example `SE` in Italian.
10. Follow "How to check".
11. Next to the map, write how many records have no position. The records on the map are the ones of step 8 without the line NO POINT. For example:

    ```text
    141 of 148 stops are on the map. For 7 stops we do not know the position: 5 had a zero, 2 were empty.
    ```

Do not write an empty value over the zeros in the first table. If you were wrong for one record, nobody can see it any more.

Do you want to try it first? There is a small [exercise](https://huggingface.co/datasets/pjhooker/the-points-are-all-there-but-some-are-in-the-ocean) with an invented table of 60 sensors in London, and the answers. You do not need it to use the play.
It is on Hugging Face, a site for data and models. You can download it without an account.

## Snippet

It reads one layer of points that is open in QGIS. It writes nothing and deletes nothing. It changes only the selection. It uses the network only if the layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.

```python
from qgis.core import QgsCoordinateReferenceSystem, QgsCoordinateTransform, QgsCsException, QgsProject, QgsVectorLayer, QgsWkbTypes

LAYER = "my points"  # change this: the name of the layer, without the number of records
NAME = ""  # a field to show in the lists, for example "name"
SHOW = 20  # how many records to show in each list
ZERO = 0.000001  # what counts as zero, in the unit of the layer and in degrees
ALMOST = 0.003  # degrees, about 300 metres: a zero that somebody rounded, or moved to another datum
FAR = {"degrees": 2, "layer": 1000}  # a zero is wrong if the other points are farther than this, in degrees and in metres or feet

layers = QgsProject.instance().mapLayersByName(LAYER)
if len(layers) != 1 or not isinstance(layers[0], QgsVectorLayer):
    raise ValueError(f"{len(layers)} layers with the name '{LAYER}'. There must be one, with points.")
layer = layers[0]
if layer.geometryType() != QgsWkbTypes.PointGeometry:
    raise ValueError(f"'{LAYER}' has no points.")
if NAME and layer.fields().lookupField(NAME) < 0:
    raise ValueError(f"'{LAYER}' has no field '{NAME}'.")
if not layer.crs().isValid():
    raise ValueError(f"'{LAYER}' has no CRS. Set it first.")
change = QgsCoordinateTransform(layer.crs(), QgsCoordinateReferenceSystem("EPSG:4326"), QgsProject.instance())
if layer.crs().isGeographic():
    FAR["layer"] = FAR["degrees"]
main = "degrees" if layer.crs().isGeographic() or not change.isShortCircuited() else "layer"

def places(point):  # the numbers of a point in the layer and in degrees: a zero can be in one and not in the other
    found = {("layer", 0): point.x(), ("layer", 1): point.y()}
    if main == "degrees":
        try:
            moved = change.transform(point.x(), point.y())
            found.update({("degrees", 0): moved.x(), ("degrees", 1): moved.y()})
        except QgsCsException:
            pass
    return found

def widen(points):  # the range of the good points, for each kind of number
    for point in points:
        for key, value in point.items():
            low, high = good.get(key, (value, value))
            good[key] = min(low, value), max(high, value)

def far(key):  # is zero far from all the good points?
    if key not in good:
        return True
    low, high = good[key]
    return max(low, -high) > max(FAR[key[0]], (high - low) / 2)

total, empty, good, doubt = 0, [], {}, []
for feature in layer.getFeatures():
    total += 1
    shape = feature.geometry()
    points = [] if shape.isNull() else [places(vertex) for vertex in shape.vertices()]
    zeros = {key for point in points for key, value in point.items() if abs(value) < (ALMOST if key[0] == "degrees" else ZERO)}
    if not points:
        empty.append((feature, zeros))
    elif zeros:
        doubt.append((feature, zeros, points))
    else:
        widen(points)

if not good:  # all the points are near a zero, as on the grid of a building site
    widen([point for _, _, points in doubt for point in points if all(abs(value) >= ZERO for value in point.values())])
wrong, look, fine = [], [], []
for feature, zeros, points in doubt:
    exact = {key for point in points for key, value in point.items() if abs(value) < ZERO}
    both = any({(kind, 0), (kind, 1)} <= zeros for kind in ("degrees", "layer")) and main == "degrees"
    if both or any(far(key) for key in zeros):
        wrong.append((feature, zeros))
    elif exact:
        look.append((feature, exact))
    else:
        fine.append(points)
for points in fine:
    widen(points)

def show(label, rows):
    print(f"{label}: {len(rows)}")
    for feature, zeros in rows[:SHOW]:
        axes = {axis for _, axis in zeros}
        what = ": zero in both coordinates" if len(axes) == 2 else ": zero in longitude or x" if axes == {0} else ": zero in latitude or y" if axes else ""
        print(f"    record {feature.id()}{' ' + str(feature[NAME]) if NAME else ''}{what}")
    if len(rows) > SHOW:
        print("    ... and more: use a larger SHOW")

print(f"{LAYER}: {total} records{', only the ones of the filter' if layer.subsetString() else ''}")
show("NO POINT", empty)
show("WRONG, a zero far from the other points", wrong)
show("LOOK, a zero that can be right", look)
print(f"NEAR ZERO, less than 300 metres from the line and not in the lists: {len(fine)}")
if good:
    (west, east), (south, north) = good.get((main, 0), good["layer", 0]), good.get((main, 1), good["layer", 1])
    print(f"The other {total - len(empty) - len(wrong) - len(look)} points{', in degrees' if main == 'degrees' else ''}: from {west:.4f} to {east:.4f}, and from {south:.4f} to {north:.4f}")
layer.selectByIds([feature.id() for feature, _ in wrong])
print(f"Selected in the layer: {len(wrong)}")
```

For the example it prints:

```text
my points: 148 records
NO POINT: 2
    record 32 Piazza San Martino
    record 92 Porta Lame
WRONG, a zero far from the other points: 5
    record 22 Autostazione: zero in both coordinates
    record 42 Marconi: zero in longitude or x
    record 62 Cignani: zero in both coordinates
    record 82 Bovi Campeggi Questura: zero in latitude or y
    record 102 Bolognina: zero in both coordinates
LOOK, a zero that can be right: 0
NEAR ZERO, less than 300 metres from the line and not in the lists: 0
The other 141 points, in degrees: from 11.3302 to 11.3553, and from 44.4969 to 44.5158
Selected in the layer: 5
```

A point is WRONG if one of its coordinates is zero and the other points are far from that zero. If they are near, it is in LOOK.
If both coordinates are zero, the point is always WRONG. In degrees there is only water there. Only on the grid of a building site it can be right.
NEAR ZERO counts the points that are almost on the meridian of Greenwich or on the equator. If your area is not there, look at them: they are zeros that somebody rounded.

## What can go wrong

- **Some rows are not in the layer.** "Add Delimited Text Layer" leaves out a row if only one coordinate is empty, or if it is a text such as `n/a` or `11,34`. In our test it left out 4 rows of 12.
  To keep them, open the table with "No geometry (attribute only table)", and run "Create points layer from table" in the Processing Toolbox. Then write the name of the new layer in `LAYER`.
  If almost all the rows are now in NO POINT, the decimals have a comma and the column is a text. Change the commas to points in a copy of the table.
- **NO POINT.** If both cells were empty, this is right: QGIS did not invent a position. But after "Create points layer from table" a row with a text or with only one coordinate is here too. Read these rows in the table before you write that their position is not known.
- **A good point is in WRONG.** The other points are far from it, for example one stop near Greenwich and all the others in the north of England. Remove it from the selection.
- **"The other points" go from one continent to another.** There is another error, for example a record with longitude and latitude in the wrong order. It can also be a zero that moved a lot when somebody saved the layer in a national system of another continent. Find these records on the map, correct them in a copy and run the snippet again. With a wide range, a wrong zero goes to LOOK.
- **The zero was born in metres, and the layer is now in degrees.** The snippet does not see it. The point is not at 0,0 any more: from the British grid it goes to the sea south-west of England. Run the snippet on the first table, with the CRS of its coordinates.
- **The coordinates in the layer are not zero, but the snippet says WRONG.** Somebody saved the layer in metres after the zero was born. The point is still at zero in degrees.
- **A position that is not known, but is not zero.** Some programs write -1, 999 or the middle of the town. The snippet does not see them. Look in the table for the same coordinates in many records.
- **All the points are in WRONG.** There is no good point to compare. You probably chose the wrong columns for X and Y. Open the table again.

## How to check

Do not use the snippet. Count the zeros in the table, not on the map.

1. Do this after the two exports, because it changes the selection. Click on the layer of step 2, and choose "Edit", "Select", "Select Features by Expression". Write the names of your two columns in this expression:

   ```text
   "lon" = 0 or "lat" = 0
   ```

2. Compare the number of selected records with WRONG and LOOK together.
3. Add the records of the two files of steps 7 and 8. The sum is the number of rows of the table.
4. Open the properties of the file of step 8, and read the "Extent". Then zoom to the layer.

**Expected result:** the numbers are the same. The extent has no 0, if your area is not near Greenwich or the equator. The map shows only your area. For our example they are 5 records with a zero, 143 in the other file, and 148 rows.
**Failed check:** the sum is smaller than the number of rows. The layer had a filter, or some rows did not enter the layer at step 2.
The expression can also find more records than WRONG and LOOK. A row with a zero and an empty cell has no point: it is in NO POINT, or it is not in the layer.

If the layer has no columns with the coordinates, use this expression in step 1. It also takes the good points that are less than 300 metres from the meridian of Greenwich or from the equator:

```text
abs(x($geometry)) < 0.000001 or abs(y($geometry)) < 0.000001 or abs(x(transform($geometry, @layer_crs, 'EPSG:4326'))) < 0.003 or abs(y(transform($geometry, @layer_crs, 'EPSG:4326'))) < 0.003
```

It works for single points and for a CRS with a code. For multipoints, run "Multipart to singleparts" before it.
This check finds zeros. It does not tell you if the other points are in the right place.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with the snippet and the tools in their Python. We did not follow the menus of the windows by hand. The formulas are tested with LibreOffice 26.8. We did not try Excel.
- Data: 148 bus stops around the station of Bologna, as they were on 30 December 2026, © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright). We removed the position of 7 stops: 3 with two zeros, 2 with one zero, 2 empty.
- Invented points with a known answer: near the meridian of Greenwich, in all the world, in metres, on the grid of a building site, and saved in metres after the zero was born.
- Half a million invented points: 5 seconds.
- Not tested: a table of a real delivery with this error, other countries, Linux and macOS.
- Date: 2026-12-31
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-points-are-all-there-but-some-are-in-the-ocean.md)
