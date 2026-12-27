---
title: "No overlap does not mean no constraint"
description: "Check a site against constraint layers, and separate the land without zones from the land that nobody studied."
slug: no-overlap-does-not-mean-no-constraint
version: 1
---

# No overlap does not mean no constraint

## Problem

You overlay a site with a layer of constraints, for example flood zones. The result is zero, so the report says "no constraint".
But the result is also zero where nobody studied the land, or where the layer ends. QGIS gives no warning.
The missing constraint comes out later, when the project is already paid for.

## When you need it

- You check a site against flood zones, landslides, protected areas or other layers of constraints.
- The layer has only the zones with a constraint. It does not say where someone looked and found nothing.
- The site is near the border of a region, a river basin or a country.
- The layer joins the work of many offices, and one of them can be missing.

This is a first check, before the project. It does not say if you can build, and it does not replace the answer of the authorities.

## Steps

1. Write a list of the constraints that matter for your project. Ask the authority or a colleague which ones, because a layer that is not in the list gives no answer at all.
2. For each layer write the source, the date and the license. If the source has more than one scenario, for example frequent and rare floods, treat each one as a layer: duplicate the layer, and give each copy its name and its filter. Read the scenarios together, because a zone can be in one of them only.
3. Read the classes of each layer. If one of them means "no hazard" or "not studied", remove it with a filter.
4. Read the documents of each layer: the metadata, the license file, the report. Look for the land that was studied, and for words such as "not available", "in progress" or "missing".
5. Get a layer with the land that was studied, as polygons. Use the first of these that you find:
   - a layer of the studied land, from the same source, for example the river basins. If it has a status such as "in progress", keep only the finished parts;
   - a sentence such as "the whole region". Then use the boundary of that region;
   - a list of the towns with data. Then follow step 6.
6. A list of towns is only approximate, because a town can have data for one corner only. Make the studied land in this way:
   - Use the column of the same scenario. Look for a code that means "no data", for example `-1`, `-9999` or an empty value. A zero is a result, and `-1` is not.
   - Join the list to the boundaries of the towns, and read how many towns have no match. If they are all, one code is a text and the other is a number: see [the play on codes](the-join-runs-but-some-records-stay-empty.md). Treat a town without a match as a town without data.
   - Export the towns with data to a new layer. Leave out also the ones that touch a town without data ("Extract by location", with "are disjoint"). This rule is prudent, not perfect: ask the source where the study ends. If a tool stops on an invalid geometry, run "Fix geometries" first.
7. If you find nothing, do not draw the land yourself around the zones. Write `""` in the snippet: the answer will be "not verified".
8. Open all the layers in one QGIS project. Draw the site as a polygon. Look at the map: each layer must be in its right place, or its CRS (coordinate reference system) is wrong.
9. Change the values at the top of the snippet and run it. If a rule has a distance, for example 150 metres from a river, write it there. Do not make a buffer yourself.
10. Read the answers. One site can have all three:
    - TOUCHED: a zone covers this part of the site, or it is nearer than the distance.
    - NOT VERIFIED: nobody studied this part, or you do not know. Write to the office that is responsible, and ask.
    - not touched: this part was studied, and the layer has nothing there.
11. If there is a CAREFUL under a line, its "not touched" is not sure. Solve the reason and run the snippet again, or explain it in the report, or treat it as "not verified". A NOTE is there to be read: go on if you made that filter.
12. Copy the result in your report, with the source and the date of each layer. Do not write "no constraint": write "not touched in this layer, at this date".
13. Follow "How to check".

## Snippet

It reads the layers that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
from qgis.core import (Qgis, QgsCoordinateReferenceSystem, QgsCoordinateTransform, QgsFeatureRequest, QgsGeometry,
                       QgsProject, QgsVectorLayer, QgsWkbTypes)

SITE = "my site"  # change this: the layer with one or more sites, as polygons
NAME = ""  # a field with the name of each site. With "" the snippet writes the number of the record
LAYERS = [  # change these: constraints, land that was studied, distance to respect in metres, source and date
    ("flood zones", "land studied for floods", 0, "River office, 2020"),
    ("rivers", "land studied for rivers", 150, "Water office, 2022"),
    ("protected areas", "", 0, "Region, 2024"),  # "" means: I do not know which land was studied
]
LINE, POLYGON = QgsWkbTypes.GeometryType.LineGeometry, QgsWkbTypes.GeometryType.PolygonGeometry
SQUARE_METRE = 0.0001  # in hectares: a smaller piece is not shown

def get_layer(name, polygons):
    found = QgsProject.instance().mapLayersByName(name)
    if len(found) != 1 or not isinstance(found[0], QgsVectorLayer) or not found[0].isValid():
        raise ValueError(f"There must be one vector layer with the name '{name}', and QGIS must be able to open it. Layers with this name: {len(found)}.")
    if not found[0].crs().isValid():
        raise ValueError(f"'{name}' has no CRS. Set the right one first.")
    if polygons and found[0].geometryType() != POLYGON:
        raise ValueError(f"'{name}' must have polygons.")
    return found[0]

def sure(shape, failed=False):  # when QGIS cannot calculate a shape it gives nothing, and nothing looks like "no constraint"
    if failed or shape.isNull() and shape.lastError():
        raise ValueError(f"QGIS could not calculate a shape: {shape.lastError() or 'no reason given'}. Use 'Fix geometries' on the layers.")
    return shape

def valid(shape):  # the other method of QGIS can make a hole where a damaged shape covers the land two times
    return shape if shape.isGeosValid() else sure(shape.makeValid(Qgis.MakeValidMethod.Structure, False))

def common(one, two):
    both = one.intersection(two)
    return sure(both, both.isNull() and one.intersects(two))

def move(shape, source, target):
    moved = QgsGeometry(shape)
    moved.transform(QgsCoordinateTransform(source, target, QgsProject.instance()))
    return valid(moved)

def join(shapes):  # only the polygons: where two shapes meet, there can also be lines and points
    parts = [part for shape in shapes for part in shape.asGeometryCollection() if part.type() == POLYGON]
    return sure(QgsGeometry.unaryUnion(parts)) if parts else QgsGeometry()

def ha(shape):
    return 0 if shape.isEmpty() else shape.area() / 10000

def text(number):
    return "less than 0.01 ha" if number < 0.01 else f"{number:.2f} ha"

def pieces(layer, site, flat, metres):  # the shapes of the layer around the site, on the flat grid of the site
    window = QgsCoordinateTransform(flat, layer.crs(), QgsProject.instance()).transformBoundingBox(site.boundingBox().buffered(2 * metres + 100))
    frame, found = QgsGeometry.fromRect(window), []
    for feature in layer.getFeatures(QgsFeatureRequest().setFilterRect(window)):
        near = common(valid(feature.geometry()), frame)  # cut before moving: a long side can bend
        if not near.isEmpty():
            found.append(move(near, layer.crs(), flat))
    return found

def look(layer):  # what can hide a constraint in this layer
    count, empty, closed, notes = 0, 0, 0, []
    for feature in layer.getFeatures(QgsFeatureRequest().setNoAttributes()):
        shape = feature.geometry()
        count, empty = count + 1, empty + shape.isEmpty()
        closed += layer.geometryType() == LINE and any(line.constGet().isClosed() for line in shape.asGeometryCollection())
    if not count:
        notes.append(f"CAREFUL: '{layer.name()}' is empty")
    if empty:
        notes.append(f"CAREFUL: {empty} records of '{layer.name()}' have no shape")
    if closed:
        notes.append(f"CAREFUL: {closed} lines of '{layer.name()}' are closed, and their inside does not count")
    if layer.subsetString():
        notes.append(f"NOTE: '{layer.name()}' has the filter {layer.subsetString()}")
    return count > empty, notes

sites = get_layer(SITE, True)
if NAME and sites.fields().indexOf(NAME) < 0:
    raise ValueError(f"'{SITE}' has no field '{NAME}'.")
if sites.subsetString() or not sites.featureCount():
    print(f"CAREFUL: '{SITE}' {'has a filter, so some sites can be missing' if sites.subsetString() else 'is empty'}.")
checks = []
for row in LAYERS:
    if len(row) != 4 or not isinstance(row[2], (int, float)) or row[2] < 0:
        raise ValueError(f"Write four values, and the distance as a number from 0 up, without quotes: {row}")
    name, studied, metres, source = row
    layer, land = get_layer(name, False), get_layer(studied, True) if studied else None
    good, notes = look(layer)
    if land:
        notes = notes + look(land)[1]
    checks.append((layer, land if good else None, metres, source, notes))

for feature in sites.getFeatures():
    label = feature[NAME] if NAME else f"site {feature.id()}"
    if feature.geometry().isEmpty():
        print(f"\n{label}: CAREFUL, this record has no shape")
        continue
    centre = QgsGeometry.fromPointXY(feature.geometry().boundingBox().center())
    lon, lat = move(centre, sites.crs(), QgsCoordinateReferenceSystem("EPSG:4326")).asPoint()
    flat = QgsCoordinateReferenceSystem.fromProj(f"+proj=laea +lat_0={lat} +lon_0={lon} +datum=WGS84 +units=m")
    site = move(valid(feature.geometry()), sites.crs(), flat)
    if ha(site) <= SQUARE_METRE:
        print(f"\n{label}: CAREFUL, it is smaller than one square metre. Its CRS can be wrong")
        continue
    print(f"\n{label}: {text(ha(site))}")
    for layer, studied, metres, source, notes in checks:
        near = pieces(layer, site, flat, metres)
        if metres:
            near = [sure(shape.buffer(metres, 90)) for shape in near]
        found = [common(shape, site) for shape in near if shape.intersects(site)]
        land = join(pieces(studied, site, flat, metres)) if studied else QgsGeometry()
        if not land.isEmpty():  # close the gaps under one metre. Near the end of the study, nobody knows what is on the other side
            land = sure(sure(land.buffer(0.5, 90)).buffer(-0.5 - metres, 90))
        touched = join(found)
        known = join([touched] + ([common(land, site)] if land.intersects(site) else []))
        answers, where = [], f"within {metres} m of it: " if metres else ""
        if ha(touched) > SQUARE_METRE:
            answers.append(f"TOUCHED {where}{text(ha(touched))}")
        if not metres and layer.geometryType() != POLYGON and found:
            answers.append(f"TOUCHED by {len(found)} records without an area")
        if ha(site) - ha(known) > SQUARE_METRE:
            answers.append(f"NOT VERIFIED {text(ha(site) - ha(known))}")
        if ha(known) - ha(touched) > SQUARE_METRE:
            answers.append(f"not touched {text(ha(known) - ha(touched))}")
        here = QgsCoordinateTransform(flat, layer.crs(), QgsProject.instance()).transformBoundingBox(site.boundingBox().buffered(metres))
        away = [] if layer.extent().intersects(here) else ["CAREFUL: the site is outside the extent of the layer. Its CRS can be wrong, or it is only a part"]
        print(f"  {layer.name()}: {', '.join(answers)} [{source}]")
        for note in away + notes:
            print(f"    {note}")
```

## What can go wrong

- **"not touched", and the river is there.** The layer can have only the main rivers, or the study only a part of the town. Compare it with a map and with the other scenarios of the same source.
- **"not touched" a few metres from a zone.** The maps are not that precise. Write a distance, for example 20 metres, and look again.
- **"lines are closed, and their inside does not count".** Some plans have the outline of the zones and not the zones. Convert the lines to polygons first. For the shore of a lake or a small circle in a river, go on.
- **"the site is outside the extent of the layer".** The layer is a part of a larger one, or its CRS is wrong, or there is really nothing near. Look at the map. If only the CRS is wrong by some hundred metres, this line does not appear.
- **"NOT VERIFIED" along the sea or a border, with a distance.** The snippet does not know what is on the other side of the studied land. Here you can explain it, without writing to an office.
- **"is empty".** Some services give an empty file when they have no data. The snippet says "not verified". Ask the source what it means.
- **A layer from a server shows only a part of its records.** Many servers have a limit. Export the layer to a file and count the records.
- **A town changed its code.** It has no match in the list, so its land becomes "not verified". This is safe, but it is not the right answer.
- **The areas are a little different from those of another tool.** The snippet measures on the ground. A map grid can give 20.00 hectares for 20.02. A distance has an error of about 1 %.
- **A very large site.** The play is for sites of some hectares. In a test with a site 100 kilometres wide the snippet missed a small zone on the border. Cut a site of many kilometres in parts.
- **The layer is an image.** The snippet reads only shapes. Look at the image by eye, and ask the source for the shapes.
- **It takes more than a minute.** The snippet reads all the records of each layer, to find those without a shape. With the flood zones of all Italy, a file of 340 MB, it took about 100 seconds.
- **"QGIS could not calculate a shape".** A shape is damaged. Run "Fix geometries" and use the new layer.

## How to check

Do this without the snippet, with the Processing Toolbox. The tools make new layers and do not change yours.

1. Run "Overlap analysis". The input is the site. The overlay layers are the constraints and the studied land. If it stops on an invalid geometry, run "Fix geometries" on that layer and use the result.
2. In the new table read the percentage of the studied land. If it is less than 100, a part of the site is not verified.
3. Read the percentage of the constraints, and compare it with TOUCHED. Compare the land outside the study with NOT VERIFIED: it can be larger, because a zone can be there too. For lines, points and rules with a distance, this tool is not enough: use point 4.
4. Run "Join attributes by nearest" from the site to the constraints, and read the distance. The site must have a CRS in metres. Look at the zone that it finds. If it is on another river or in another basin, look again for the land that was studied.
5. If the source has a table with the hectares of each town, compare it with the layer for the towns of your site. If the layer has less, your copy is not complete.

**Expected result:** the percentages agree with the hectares of the snippet, and you can explain the zone that is the nearest.
**Failed check:** the studied land is 0 % and your report says "no constraint". Change the report, and ask the office.

## Tested with

We used the flood zones of Italy for frequent floods, published by ISPRA. Its license file says that this scenario was not available for the old river basin authority of the Marche region.
The same office publishes a table of the towns, with `-1` for "no data": 195 of the 225 towns of the region. In the layer they have no zone at all, as a town without floods.

We put five sites of about 20 hectares there, by rule. They are not real projects:

| Site | Overlap in the layer | Answer of the play | Nearest zone |
|---|---|---|---|
| Colli del Tronto | 8.92 ha | touched 8.92 ha, not touched 11.02 ha | 0 m |
| Folignano | 0 ha | not touched 19.95 ha | 2.5 km |
| Senigallia | 0 ha | not verified 19.96 ha | 43 km |
| Between Castel di Lama and Ascoli Piceno | 0 ha | not verified 10.47 ha, not touched 9.48 ha | 0.3 km |
| Between Pesaro and Fano | 0 ha | not verified 19.97 ha | 14 km |

Pesaro is the reason for the last point of step 6. The table has data for this town, but all its zones are in one corner. Our first draft said "not touched" for a part of a site there.

GeoPandas gives the same hectares. The snippet also ran on 45 invented cases in both versions of QGIS, with the same answers. For example: damaged shapes, holes in the studied land, layers with different CRS, lines, points, empty layers and distances.
Two separate readers, agents that did not know the play, tried it one after the other. They found 10 and 12 defects. The first draft could say "not touched" on a damaged zone. This version corrects what they found, and no reader has tried it again.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, on Windows 11, and GeoPandas for a second count
- Data: ISPRA, [Mosaicatura delle aree a pericolosità idraulica](https://idrogeo.isprambiente.it/app/page/open-data), v. 5.0, 2020, CC BY-SA 4.0, and its table of indicators for the towns, CC BY 4.0. [ISTAT boundaries](../geodata/italy/istat-administrative-boundaries.md) of 2026, CC BY 4.0. The other layers are invented
- Date: 2026-12-27
- Extracts of the tests, with the ones that failed: [how we tested](../trials/no-overlap-does-not-mean-no-constraint.md)
- Not tested: Linux and macOS, layers on a server. The snippet and the tools ran in the Python of QGIS, not in its windows. The new layers of step 6 were made with tools of the Processing Toolbox
