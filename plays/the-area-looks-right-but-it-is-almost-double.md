---
title: "The area looks right, but it is almost double"
description: "Find the areas that were calculated in the wrong CRS, see which method gave them, and calculate them again."
slug: the-area-looks-right-but-it-is-almost-double
version: 3
---

# The area looks right, but it is almost double

## Problem

You calculate the area of a layer, and the number looks credible. But the layer is in the CRS (coordinate reference system) of a web map, where areas grow with the distance from the equator.
In that CRS Italy is 1.9 times larger than on the Earth, and Norway 9 times.
Every density, cost or total that uses the area is wrong too.

## When you need it

- A layer comes from a web service or a web map, often in EPSG:3857 (Web Mercator).
- A table has an area field, and nobody knows how it was calculated.
- Two people measured the same polygons and have different numbers.

You do not need it if a law or a contract says which CRS to use for the area. Use that one, and write it next to the number.

## Steps

1. Run "Check validity" of QGIS on the layer. A shape that crosses itself, or has parts one over the other, has a wrong area in every method. Correct it first.
2. Read the CRS of the layer in its properties. EPSG:3857 and a CRS in degrees, such as EPSG:4326, are not good for a flat area.
3. Choose the method. An area on the ellipsoid follows the curved shape of the Earth, and it is the same in every CRS: use steps 4 and 5. A flat area is measured on the plane of a CRS: use step 6.
4. For the ellipsoid, give the project a CRS. After that, open the general properties of the project. Choose the ellipsoid of your layer, usually WGS 84 (EPSG:7030), and square metres for areas.
5. In the field calculator, use `$area` for square metres, `$area / 10000` for hectares or `$area / 1000000` for square kilometres.
6. For a flat area, use an equal-area CRS, which keeps the size of the shapes: EPSG:3035 in Europe, EPSG:6933 for most of the world. Move the layer there with "Reproject layer", do not only change its CRS label. Then use `area(@geometry)`, divided in the same way.
7. Write the result in a new decimal field, and put the unit and the method in its name, for example `km2_ellipsoid`. Keep the old field until the end.
8. Run the snippet on the old field and on the new one.
9. Read the result. The new field must have no line that starts with WRONG. In the old field, if one method explains most of the records, the whole field comes from that method: do not correct only the records in the list.
10. Follow "How to check" on at least three records.
11. Calculate again every number that used the old area: densities, costs and totals.
12. When you deliver the data, write the CRS, the method and the unit.

This play does not repair shapes. It does not replace a cadastral or a surveyed area, and it does not add the slope of the ground.

Do you know some Python? There is an [exercise](https://www.kaggle.com/code/pjhooker/the-web-map-makes-countries-larger-by-how-much) with the borders of 237 countries and territories. It shows how much larger the web map makes each one, and from which latitude it matters. You do not need it to use the play.
It is on Kaggle, a site for data and code. You can read it without an account.

## Snippet

It reads one polygon layer that is open in QGIS. It writes nothing and deletes nothing. It uses the network only if the layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
import math
from collections import defaultdict
from statistics import median
from qgis.core import (QgsCoordinateReferenceSystem, QgsCoordinateTransform, QgsCsException, QgsDistanceArea,
                       QgsProject, QgsUnitTypes, QgsVectorLayer, QgsWkbTypes)

LAYER = "my layer"  # change this: the name in the Layers panel
KEY, AREA = "id", "area"  # change these: the field that identifies a record, and the field with the area
UNIT = 1_000_000  # change this: square metres in one unit of the field. 1 = m2, 10_000 = hectares, 1_000_000 = km2
TOLERANCE = 0.01  # the largest difference you accept: 0.01 is 1%
SHOW = 5  # how many keys to show in each line

project = QgsProject.instance()
layers = project.mapLayersByName(LAYER)
if len(layers) != 1:
    raise ValueError(f"{len(layers)} layers with the name '{LAYER}'. There must be one.")
layer = layers[0]
if not isinstance(layer, QgsVectorLayer) or layer.geometryType() != QgsWkbTypes.PolygonGeometry:
    raise ValueError("This is not a polygon layer.")
for field in (KEY, AREA):
    if layer.fields().lookupField(field) < 0:
        raise ValueError(f"The layer has no field '{field}'.")
crs = layer.crs()
if not crs.isValid():
    raise ValueError("The layer has no CRS. Find the right one first.")
earth = QgsDistanceArea()
earth.setSourceCrs(crs, project.transformContext())
if not earth.setEllipsoid(crs.ellipsoidAcronym()) or not earth.willUseEllipsoid():
    earth.setEllipsoid("EPSG:7030")  # WGS 84
metres = QgsUnitTypes.fromUnitToUnitFactor(crs.mapUnits(), QgsUnitTypes.DistanceMeters)
to_web = QgsCoordinateTransform(crs, QgsCoordinateReferenceSystem("EPSG:3857"), project)

def web_area(shape):
    try:
        shape.transform(to_web)
    except QgsCsException:
        return math.nan
    return shape.area()

def close(a, b):
    return abs(a - b) <= TOLERANCE * b

IN_CRS = "WRONG: square degrees, or $area without an ellipsoid" if crs.isGeographic() else "WRONG: flat area in the CRS of the layer"
found, ratios, flat_ratios, strange = defaultdict(list), [], [], []
for feature in layer.getFeatures():
    key, shape = str(feature[KEY]), feature.geometry()
    right = 0 if shape.isEmpty() else earth.measureArea(shape) / UNIT
    if right > 0 and not shape.isGeosValid():
        found["CHECK: the shape is not valid, so no method gives its real area"].append(key)
    try:
        value = float(feature[AREA])
    except (TypeError, ValueError):
        found["CHECK: no number in the field, or a number with a comma"].append(key)
        continue
    if not right > 0:
        found["CHECK: the shape has no area"].append(key)
        continue
    flat, degrees = shape.area() * metres ** 2 / UNIT, shape.area()
    ratios.append(value / right)
    flat_ratios.append(flat / right)
    if close(value, right):
        continue
    if close(value, web_area(shape) / UNIT):
        found["WRONG: flat area in Web Mercator"].append(key)
    elif close(value, flat) or (crs.isGeographic() and close(value, degrees)):
        found[IN_CRS].append(key)
    else:
        found["WRONG: another reason"].append(key)
        strange.append(value / right)

print(f"{LAYER}: {crs.authid()}, {len(ratios)} records compared")
if crs.isGeographic():
    print("The CRS is in degrees: do not use a flat area.")
elif ratios:
    print(f"A flat area in this CRS is from {min(flat_ratios):.3f} to {max(flat_ratios):.3f} times the area on the Earth.")
for kind, keys in sorted(found.items()):
    print(f"{len(keys):6}  {kind}: {', '.join(sorted(keys)[:SHOW])}")
if ratios:
    print(f"Field / area on the Earth: from {min(ratios):.4g} to {max(ratios):.4g}, in the middle {median(ratios):.4g}")
if 2 * len(strange) > len(ratios) and sum(close(r, median(strange)) for r in strange) > 0.9 * len(strange) > 1:
    print("The ratio is almost the same everywhere: check UNIT before you look at the CRS.")
if not ratios:
    print("Nothing was compared. Look at the filter of the layer and at the lines above.")
elif not any(kind.startswith("WRONG") for kind in found):
    print("Every compared area agrees with the area on the Earth, within the tolerance.")
```

Before each line there is the number of records, and after it the first keys.

## What can go wrong

These lines come from the snippet:

- **"flat area in Web Mercator".** The area was calculated in EPSG:3857, even if the layer is now in another CRS. Calculate the whole field again from step 3.
- **"flat area in the CRS of the layer".** The CRS is not good for areas in this place. Use the ellipsoid or an equal-area CRS.
- **"square degrees, or $area without an ellipsoid".** The layer is in degrees and the project had no ellipsoid, or no CRS. QGIS gives no error. In our test Italy was 1.36 times larger, a number that still looks credible.
- **Two of these lines together, with some records near the equator.** There the methods give almost the same number. The line with more records shows the method of the whole field.
- **"The ratio is almost the same everywhere".** The field is in another unit, for example hectares. Change `UNIT` and run the snippet again.
- **"another reason" for every record, with ratios that change.** The unit and the CRS can both be wrong: try `UNIT` with `1` and `10_000`. If nothing changes, the number comes from another CRS or layer. Calculate it again, do not correct it with a factor.
- **"another reason" for a few records.** The shape was edited after the calculation, someone typed the number, or a small area was rounded. For example, `0.01` hectares can be 120 square metres.
- **"the shape is not valid".** The number can agree and still be wrong. Correct the shape first, then calculate again.

These come from the place of the data:

- **Near the equator everything agrees.** In Kenya the error of Web Mercator is less than 1%. Test on the records that are farthest from the equator.
- **A national or UTM CRS gives a small difference.** UTM divides the Earth into zones, and outside the right zone the difference grows. The snippet shows it in the line on the flat area.

## How to check

Do this without the snippet, with `ogrinfo`. It comes with QGIS: on Windows, open the OSGeo4W Shell.
It uses another program and another method: a flat area in an equal-area CRS.

1. Look at the map and choose at least three records: the largest, the smallest, and the one farthest from the equator.
2. Run this with your file, layer, fields and keys. The last number is in square kilometres:
   `ogrinfo -q -dialect SQLite -sql "SELECT id, km2_ellipsoid, ST_Area(ST_Transform(geom, 6933)) / 1000000 AS km2 FROM parcels WHERE id IN ('A1', 'A2', 'A3')" parcels.gpkg`
3. If the name of the layer has a hyphen or a space, write it between single quotes: `FROM 'my-parcels'`. This works with a GeoPackage and with a Shapefile.
4. In a Shapefile the layer has the name of the file, and the geometry field is `geometry`. A long field name is cut: `km2_ellipsoid` becomes `km2_ellips`.
5. Compare the two numbers of each record.

**Expected result:** the numbers differ by less than 1%.
**Failed check:** a number is larger or smaller by more. Then the new field is wrong: go back to step 3 of the play.

There are three limits:

- EPSG:6933 does not cover the poles. Do not use it north of 86 degrees or south of -86 degrees.
- A very large shape with few vertices can differ by more than 1% even if it is right. A grid cell of 30 degrees is an example. Add vertices along its sides and repeat the check.
- This check does not find shapes that are not valid. Step 1 does.

## Tested with

Layers with a correct area gave no line that starts with WRONG: countries in Web Mercator, in degrees and in EPSG:3035, and small parcels in UTM.
In these layers the area was wrong, and the snippet reported it:

- a flat area in Web Mercator, also in a layer moved later to degrees, and in four old codes of that CRS
- square degrees, and `$area` in a project without an ellipsoid
- a flat area in UTM far from its zone, and in a CRS in feet
- hectares read as square kilometres, alone and together with Web Mercator
- a correct field with four wrong records

Empty fields, a number with a comma, missing shapes and shapes that are not valid are listed on their own line.
`ogrinfo` agreed with the new field on 239 countries, without Antarctica: the largest difference was 0.4%. On the wrong field it found the error.
A separate reader, an agent that did not know the play, followed a first draft on six layers. The text corrects what the reader found.
Version 2 corrects the command of "How to check" for names with a hyphen or a space. It was tested again on both formats, with GDAL 3.12.4 and 3.13.3.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, GDAL 3.12.4, on Windows 11
- Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain. The parcels are squares drawn for the test
- Date: 2026-12-25, and 2026-12-26 for the command of "How to check"
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-area-looks-right-but-it-is-almost-double.md)
- Not tested: Linux and macOS, layers on a database server. The snippet and the expressions ran in the Python of QGIS, not in its windows. The names of tools and settings were not checked there
