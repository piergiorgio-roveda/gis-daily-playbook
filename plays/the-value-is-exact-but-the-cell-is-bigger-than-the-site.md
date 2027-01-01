---
title: "The value is exact, but the cell is bigger than the site"
description: "Compare the cell of a raster with your site, look at the ground around it, and write the value with its cell."
slug: the-value-is-exact-but-the-cell-is-bigger-than-the-site
version: 2
---

# The value is exact, but the cell is bigger than the site

## Problem

You click on a raster to read the height or the slope of a small site, and QGIS shows a number with many decimals.
But one cell of the raster can be larger than the site. Then the number describes the ground around it too.
In our test, a flat playground had a slope of 23% with cells of 100 metres.

A raster is a grid of cells, and each cell has one value.

## When you need it

- A report needs one value for a plot, a school, a shed or a pitch.
- The raster covers a region, a country or the world.
- Nobody wrote how large its cells are.

You do not need it for a mean over a town or a valley, where there are thousands of cells.
This play does not make a finer raster. It does not say if the raster is right.

## Steps

1. Draw the site as a polygon, or use a layer that has it. A point is not enough: it has no size.
2. Find the size of the cell that the publisher measured. Look for "resolution" in the page of the dataset.
   The snippet prints the size of the cells of your file, in metres. If the page has a larger number, write it in `CELL`, at the top of the snippet, and run the snippet again.
3. Write the names of the raster and of the sites in the snippet, and run it: the section "Snippet" says how. For a slope, use the elevation model here, not the raster of the slope.
4. Look at the word next to each site. It says what you can write:

   | Word | For a height, or another mean of the cell | For a slope |
   |---|---|---|
   | NO WHOLE CELL | The range of the cells around. If it is too wide for your report, "not known" | "Not known" |
   | FEW CELLS | The mean, with the minimum and the maximum | "Not known" |
   | MANY CELLS | The mean | The mean, with cells of 10 metres or less. With larger cells, write also that the real slope is higher |

   With NO WHOLE CELL the number that you read can be right, but the raster cannot tell you.
5. Take the mean, the minimum and the maximum from "Zonal statistics", in the Processing Toolbox. For a slope, run "Slope" on the elevation model first, then "Zonal statistics" on its result.
   There are two tools with the name "Slope". The one of GDAL has the option "Express slope as percent instead of degrees". The other one gives degrees.
6. If the answer is "not known", look for a raster with smaller cells. The region or the country often has one. If there is none, measure on the ground.
7. Look at the site on an aerial photo or in person. A terrace, a wall or a hole can be smaller than the cell, and then the raster does not know it.
8. Follow "How to check".
9. Write the size of the cell next to the value, and leave out the decimals that mean nothing. For example:

   ```text
   Height of the playground: between 599 and 610 metres. The model has cells of 25 metres, and no cell is completely inside the playground.
   Slope of the playground: not known. The model has cells of 25 metres, and the playground is 17 metres wide.
   Height of the football pitch: 596.3 metres on average, from 595.9 to 596.8. The model has cells of 25 metres, and few of them are inside the pitch.
   ```

Do you know some Python? There is an [exercise](https://www.kaggle.com/code/pjhooker/how-many-cells-does-a-site-need) with the same hills. It asks how many cells a site needs, and why a table can deceive. You do not need it to use the play.
It is on Kaggle, a site for data and code. You can read it without an account.

## Snippet

It reads one raster and one layer of polygons that are open in QGIS. It writes nothing and changes nothing. It uses the network only if a layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.

```python
from math import ceil, floor, isfinite, log10
from qgis.core import QgsCoordinateTransform, QgsCsException, QgsDistanceArea, QgsGeometry, QgsPointXY, QgsProject, QgsRasterLayer, QgsRectangle, QgsVectorLayer, QgsWkbTypes

RASTER = "elevation"  # change this: the name of the raster
SITES = "my sites"  # change this: the name of the layer with the polygons
NAME = ""  # a field to show, for example "name"
BAND = 1  # the band of the raster
CELL = 0  # metres: the size of the cell in the page of the dataset, if the file has smaller cells
MANY = 100  # from this number of whole cells, a site has many

def find(name, kind):
    layers = [layer for layer in QgsProject.instance().mapLayersByName(name) if isinstance(layer, kind)]
    if len(layers) != 1:
        raise ValueError(f"{len(layers)} layers of the right kind with the name '{name}'. There must be one.")
    if not layers[0].crs().isValid():
        raise ValueError(f"'{name}' has no CRS. Set it first.")
    return layers[0]

raster, sites = find(RASTER, QgsRasterLayer), find(SITES, QgsVectorLayer)
if raster.providerType() == "wms":
    raise ValueError(f"'{RASTER}' is a picture from a server. It has no values.")
if not 1 <= BAND <= raster.bandCount():
    raise ValueError(f"'{RASTER}' has no band {BAND}.")
if sites.geometryType() != QgsWkbTypes.PolygonGeometry:
    raise ValueError(f"'{SITES}' has no polygons.")
if NAME and sites.fields().lookupField(NAME) < 0:
    raise ValueError(f"'{SITES}' has no field '{NAME}'.")

whole = raster.extent()
change = QgsCoordinateTransform(sites.crs(), raster.crs(), QgsProject.instance())
measure = QgsDistanceArea()
measure.setSourceCrs(raster.crs(), QgsProject.instance().transformContext())
measure.setEllipsoid(raster.crs().ellipsoidAcronym() or "EPSG:7030")

def look(shape, width, height):  # the groups of cells that touch the site: first and last column and row, and if they are whole in it
    engine = QgsGeometry.createGeometryEngine(shape.constGet())
    engine.prepareGeometry()
    left, top, box, tiny, found = whole.xMinimum(), whole.yMaximum(), shape.boundingBox(), .001, []
    parts = [(floor((box.xMinimum() - left) / width), floor((top - box.yMaximum()) / height), ceil((box.xMaximum() - left) / width), ceil((top - box.yMinimum()) / height))]
    while parts:  # cut the area in two, again and again, and leave the parts that are outside the site
        a, b, c, d = parts.pop()
        part = QgsGeometry.fromRect(QgsRectangle(left + (a + tiny) * width, top - (d - tiny) * height, left + (c - tiny) * width, top - (b + tiny) * height))
        if not engine.intersects(part.constGet()):
            continue
        inside = engine.contains(part.constGet())
        if inside or (c - a <= 1 and d - b <= 1):
            found.append((a, b, c, d, inside))
        elif c - a > d - b:
            parts += [(a, b, (a + c) // 2, d), ((a + c) // 2, b, c, d)]
        else:
            parts += [(a, b, c, (b + d) // 2), (a, (b + d) // 2, c, d)]
    return found

def values(cells, width, height):  # the value in the middle of each cell
    for column, row in cells:
        value, good = raster.dataProvider().sample(QgsPointXY(whole.xMinimum() + (column + .5) * width, whole.yMaximum() - (row + .5) * height), BAND)
        yield value if good and isfinite(value) else None

def report(shape):
    if shape.isEmpty():
        return "NO SHAPE"
    if not shape.isGeosValid():
        return "WRONG SHAPE. Run \"Fix geometries\" first"
    try:
        shape.transform(change)
    except QgsCsException:
        return "NOT IN THE AREA of the CRS of the raster"
    box = shape.boundingBox()
    if not all(map(isfinite, (box.xMinimum(), box.yMinimum(), box.xMaximum(), box.yMaximum()))):
        return "NOT IN THE AREA of the CRS of the raster"
    if not whole.contains(box):
        return "OUTSIDE THE RASTER, or partly outside"
    width, height, middle = raster.rasterUnitsPerPixelX(), raster.rasterUnitsPerPixelY(), shape.pointOnSurface().asPoint()
    wide = measure.measureLine(middle, QgsPointXY(middle.x() + width, middle.y()))
    high = measure.measureLine(middle, QgsPointXY(middle.x(), middle.y() + height))
    if CELL and CELL < .99 * max(wide, high):
        return f"CELL is smaller than the cells of the file: {wide:.1f} x {high:.1f} metres"
    if CELL:
        width, height, wide, high = width * round(CELL / wide, 2), height * round(CELL / high, 2), CELL, CELL
    cells = measure.measureArea(shape) / (wide * high)
    found = look(shape, width, height)
    inside = sum((c - a) * (d - b) for a, b, c, d, good in found if good)
    word = "MANY CELLS" if inside >= MANY else "FEW CELLS" if inside else "NO WHOLE CELL"
    text = f"{cells:.{'1f' if cells >= 1 else '2g'}} cells of {wide:.1f} x {high:.1f} metres, {inside} whole. {word}"
    step = max(1, floor((cells / 10000) ** .5))  # a very large site: look only at some of its cells
    touch = [(column, row) for a, b, c, d, _ in found for column in range(a, c, step) for row in range(b, d, step)]
    if None in values(touch, width, height):
        return f"{text}. SOME CELLS HAVE NO DATA"
    if inside >= MANY:
        return text
    near = {(column + x, row + y) for column, row in touch for x in (-1, 0, 1) for y in (-1, 0, 1)}
    around = [value for value in values(near, width, height) if value is not None]
    low, high = min(around), max(around)
    digits = max(0, min(1 - floor(log10(high - low or 1)), 3 - floor(log10(abs(high) or 1))))  # no useless decimals
    down, up = floor(low * 10 ** digits) / 10 ** digits, ceil(high * 10 ** digits) / 10 ** digits
    return f"{text}\n    in the cells around: from {down:.{digits}f} to {up:.{digits}f}"

print(f"{RASTER}: {raster.width()} x {raster.height()} cells")
for site in sites.getFeatures():
    print(f"{site[NAME] if NAME else f'site {site.id()}'}: {report(site.geometry())}")
```

The example has three sites in Lavaux, in Switzerland, and an elevation model with cells of 25 metres. With `NAME = "name"` the snippet prints:

```text
elevation: 80 x 80 cells
playground: 0.37 cells of 25.0 x 25.0 metres, 0 whole. NO WHOLE CELL
    in the cells around: from 599 to 610
football pitch: 9.1 cells of 25.0 x 25.0 metres, 4 whole. FEW CELLS
    in the cells around: from 595.3 to 598.8
large square: 144.0 cells of 25.0 x 25.0 metres, 144 whole. MANY CELLS
```

The first number is the area of the site divided by the area of one cell. The second one counts the cells that are completely inside the site. A long and thin site can have many cells and no whole one.
"The cells around" are the ones that touch the site and their neighbours. The low number is rounded down and the high number is rounded up.

100 is our choice, not a law. We tried thousands of squares on the hills of Lavaux. The table says how many had a wrong mean slope, by more than 5 percentage points, compared with cells of 2 metres:

| Whole cells in the site | 10 m | 20 m | 50 m | 100 m |
|---|---|---|---|---|
| none | 33% | 39% | 54% | 61% |
| from 1 to 9 | 17% | 23% | 41% | 67% |
| from 10 to 99 | 12% | 19% | 46% | 86% |
| 100 or more | 2% | 5% | 50% | 98% |

A large cell makes the ground smoother, so the slope of a large site is too low. In the middle case it was too low by 2 points with cells of 10 metres, 3 with 20, 5 with 50 and 7 with 100.
More cells do not correct this error. This is why the last column gets worse. If you accept an error of 10 points, the large cells look better.
For a small site the slope can also be too high. A playground is often a flat place on a slope, and the large cell sees only the slope.
On flat land the errors are smaller.

## What can go wrong

- **The file has small cells, and the data do not.** Somebody saved a raster of 100 metres again with cells of 1 metre. The snippet says MANY CELLS, and the information is the same as before. Only the page of the dataset tells you. Write its number in `CELL`. The snippet puts these cells from the corner of the file, so the number of whole cells is approximate.
- **The range does not have the right height.** In our test it had it for 43 of 46 small real places with cells of 25 metres, and for 43 of 51 with cells of 100. The others were wrong by 0.6 metres or less. Most of them are low and flat places near a hill.
- **You write a range for a slope.** Do not do it. For small random squares the right slope was in the range of the cells around only in 6 cases of 10.
- **The raster looks flat, but the site is not.** The side of an earth bank can be smaller than the cell. In our test it had a slope of 60%, and the raster said 0.15%.
- **The mean of a small and flat site is not flat.** With small cells, the walls on its edge are in the mean too. Look at the median, or draw the site a little smaller.
- **OUTSIDE THE RASTER, or SOME CELLS HAVE NO DATA.** Do not use the mean: it is only of a part of the site. Look for another raster, or for the tile next to it.
- **"Pixel Size" and the snippet are different.** The snippet measures the metres on the ground. "Pixel Size" can be in degrees or in feet, and in Web Mercator (EPSG:3857) its metres are too long. Write the number of the snippet.
- **The raster has classes, such as the use of the land.** A mean or a range of classes means nothing. Only the number of cells is useful.

## How to check

Do not use the snippet. Look at the cells, and let QGIS count them.

1. Zoom in on one site until you see the squares of the raster. Look if one whole square is inside the site. The answer must agree with the word of the snippet.
2. Measure the side of one square with "Measure Line". It must be the size that the snippet prints.
3. Open the Processing Toolbox and run "Zonal statistics" with your sites and your raster. In "Statistics to calculate" choose the count, the mean, the minimum and the maximum.
4. Open the attribute table of the result. For each site with MANY CELLS, compare `_count` with the first number of the snippet.

**Expected result:** for MANY CELLS the two numbers are almost the same. For the large square of the example they are 144 and 144.
For a small site they can be different: the pitch has 9.1 cells for the snippet and 8 for "Zonal statistics", which counts the cells with their center in the site. If there is none, or only one, it gives a part of a cell: 0.37 for the playground.
**Failed check:** `_count` is empty, or much smaller than the number of the snippet. A part of the site has no data, or you chose another raster.

If you wrote a number in `CELL`, the squares on the map are smaller than the ones of the snippet. Then this check cannot help you: read the page of the dataset again.
This check counts the cells. It does not tell you if the value is right for your site. Only smaller cells or a measure on the ground can do it.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with the snippet and the tools in their Python. We did not follow the menus of the windows by hand.
- Data: swissALTI3D 2021 with cells of 2 metres, 2 x 2 km in Lavaux, Federal Office of Topography swisstopo, [free with the source](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices). We made the larger cells: they are the mean of the small ones.
- The sites are pitches, playgrounds, car parks and swimming pools, as they were on 30 December 2026, © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright).
- An invented hill with a terrace, a bank and a hole, where the right answer is known.
- Not tested: a model that has large cells from its publisher, a raster of noise, heat or rain, Linux and macOS.
- Date: 2027-01-01
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-value-is-exact-but-the-cell-is-bigger-than-the-site.md)
