---
title: "The map stops at the circle, but the count does not"
description: "Count the people in a zone that cuts the census areas: an estimate, with the lowest and the highest number that are possible."
slug: the-map-stops-at-the-circle-but-the-count-does-not
version: 2
---

# The map stops at the circle, but the count does not

## Problem

You need the number of people within 500 metres of a station. You clip the census areas with the circle and add up the people.
The map is right, and the number is too high: "Clip" cuts the shapes, and each piece keeps all the people of its area.
There is no warning, so the number goes in the report.

## When you need it

- You count people, homes or jobs in a circle, a flood zone, a district or the area of a project.
- The numbers belong to areas, like census areas or postcodes, and your zone cuts some of them.
- You add up the people of zones that overlap, for example the circles of a line of stops.

You do not need it when you have one point for each home, or when your zone is made of whole areas.
It does not tell you where people live inside an area. It tells you how much this matters for your number.

## Steps

1. Look at the field with the people. It must be a count for each area. You cannot add up a density or a percentage.
2. Put the zone in a layer of polygons. For a distance, run "Buffer" on your points:
   - The points must be in a CRS (coordinate reference system) in metres that is right for your area, for example UTM. If they are not, run "Reproject layer" first.
   - Set "Segments" to 100. With the usual 5 the circle is a little too small.
3. Open the areas and the zone in one project. Look at the map: the zone must be on top of the right place.
4. Write the names of the layers and of the fields in the snippet, and run it. The result of "Buffer" is called "Buffered". If you work without the snippet, "How to check" gives the same numbers by hand.
   First look at the size of the zone: a circle of 500 metres has 0.79 km². If it is not right, go back to step 2. Then you have three numbers:
   - **estimate**: each area gives people in proportion to its land in the zone. If 12% of the land is inside, 12% of the people count.
   - **lowest**: only the people of the areas that are all inside.
   - **highest**: all the people of all the areas that the zone touches.
5. Think of your decision with the lowest number, and then with the highest. If it is the same, use the estimate and go to step 8.
6. If it is not the same, look at the areas in the list "Look at these areas". They are the most uncertain ones: many people, and land on both sides of the line. By hand, take the areas with the most people that the line cuts.
   Put a satellite image or a layer of buildings under them, and see which part of the homes is inside. Then correct the three numbers for each area:

   | Homes inside | Estimate | Lowest | Highest |
   |---|---|---|---|
   | all | + the first number of the list | + all its people | no change |
   | none | - the second number of the list | no change | - all its people |
   | a part, for example 60% | - the second number, + 60% of its people | + 60% of its people | - 40% of its people |

   A large building has more homes than a small one. If you can, compare the ground that the buildings cover, and not how many they are.
   Then go back to step 5. To see more areas, write a larger number in `LOOK`.
   Each list is only for its zone. For the total of zones that overlap, run "Dissolve" on them first, and use the result as your zone.
7. If the decision is still open, look for smaller areas. If there are none, give the estimate, and say that these data do not exclude the other answer.
8. Round the estimate and write the three numbers together. Say how you counted, and give the date of the data. For example:

   ```text
   About 6,500 people live within 500 metres of the station. The number is between 3,763 and 10,252.
   Census of 2021. The areas on the edge count in proportion to their land.
   ```

9. Follow "How to check".

Do you know some Python? There is an [exercise](https://www.kaggle.com/code/pjhooker/how-many-people-live-near-the-station) with the census areas near three places. One is the station of the example. It looks for how large a circle must be before you can trust the estimate. You do not need it to use the play.
It is on Kaggle, a site for data and code. You can read it without an account.

## Snippet

It reads two layers that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs a recent QGIS, with no plugin: we ran it in 3.44 and in 4.2. The two layers can have different CRS.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
from collections import Counter
from qgis.core import (Qgis, QgsCoordinateTransform, QgsDistanceArea, QgsFeatureRequest, QgsGeometry, QgsProject, QgsVectorLayer, QgsWkbTypes)

AREAS = "R08_21_WGS84"  # change this: the layer with the census areas
PEOPLE = "POP21"  # the field with the number of people of each area
CODE = "SEZ21_ID"  # the field with the code of each area
ZONES = "circles"  # change this: the layer with your zone, or with more than one
NAME = "name"  # a field of that layer, to tell the zones apart
LOOK = 3  # how many areas to look at, for each zone

def layer_of(name, *fields):
    found = QgsProject.instance().mapLayersByName(name)
    if len(found) != 1 or not isinstance(found[0], QgsVectorLayer) or not found[0].isValid():
        raise ValueError(f"There must be one vector layer with the name '{name}'. Layers with this name: {len(found)}.")
    layer = found[0]
    if layer.geometryType() != QgsWkbTypes.GeometryType.PolygonGeometry:
        raise ValueError(f"'{name}' has no polygons. For a distance from a point or a line, run \"Buffer\" first.")
    if not layer.crs().isValid():
        raise ValueError(f"'{name}' has no CRS.")
    for field in fields:
        if layer.fields().lookupField(field) < 0:
            raise ValueError(f"'{name}' has no field '{field}'.")
    if layer.subsetString():
        print(f"NOTE: '{name}' has a filter, and only these records count: {layer.subsetString()}")
    if layer.selectedFeatureCount():
        print(f"NOTE: some records of '{name}' are selected, but all of them count. To use only some, set a filter")
    return layer

def right(shape):  # a damaged shape is repaired. Parts that overlap become one part
    return shape if shape.isGeosValid() else shape.makeValid(Qgis.MakeValidMethod.Structure)

def words(value):  # a code like 370060001449.0 without its .0
    return str(int(value)) if isinstance(value, float) and value.is_integer() else str(value)

def count(zone):  # for each area that the zone touches: its code, its people, and which part of its land is inside
    engine, rows, covered, unknown = QgsGeometry.createGeometryEngine(zone.constGet()), [], 0, 0
    engine.prepareGeometry()
    for code, people, shape in near:
        if not shape.boundingBox().intersects(zone.boundingBox()) or not engine.intersects(shape.constGet()):
            continue
        whole = land = measure.measureArea(shape)  # square metres on the ground, in any CRS
        if not engine.contains(shape.constGet()):
            piece = zone.intersection(shape)
            speck = 0.01 * shape.area() / whole  # 0.01 square metres, in the units of the layer
            if piece.area() < speck:  # only the edges touch
                continue
            land = measure.measureArea(piece) if shape.area() - piece.area() > speck else whole
        covered += land
        if people is None:
            unknown += 1
        else:
            rows.append((code, people, land / whole))
    return rows, covered, unknown

def show(title, zone, look=LOOK):
    (rows, covered, unknown), ground = count(zone), measure.measureArea(zone)
    cut, covered = [row for row in rows if row[2] < 1], covered / ground
    print(f"\n{title}: {ground / 1e6:,.2f} km²\n    estimate {sum(p * part for _, p, part in rows):,.0f}   lowest {sum(p for _, p, part in rows if part == 1):,.0f}   "
          f"highest {sum(p for _, p, _ in rows):,.0f}   areas: {len(rows)}, cut by the edge: {len(cut)}")
    if unknown:
        print(f"    CAREFUL: {unknown} areas have no number of people, or a number below zero. They do not count, so the three numbers can be too low")
    if covered < 0.999:
        print(f"    CAREFUL: {1 - covered:.1%} of the zone has no census area. Is it the sea, or does the layer end there?")
    if covered > 1.001:
        print("    CAREFUL: some areas are on top of others, so people count more than one time")
    twice = [code for code, times in Counter(code for code, _, _ in rows).items() if times > 1]
    if twice:
        print(f"    CAREFUL: {len(twice)} codes are there more than one time, for example {twice[0]}. Do their people count twice?")
    edges = sum(not 0.01 < part < 0.99 for _, _, part in cut)
    if edges > 2 and edges > len(cut) / 2:
        print(f"    CAREFUL: the line of your zone is almost the border of {edges} areas. If the zone is made of whole areas, choose them by their code. The lowest and the highest are wrong here")
    cut = sorted((row for row in cut if row[1] >= 1), key=lambda row: -row[1] * row[2] * (1 - row[2]))[:look]
    if cut:
        print("    Look at these areas. All the homes are inside: + the first number. All outside: - the second number")
    for code, people, part in cut:
        print(f"      {code}: {people:,.0f} people, {part:.1%} of the land is inside. +{people * (1 - part):,.0f} or -{people * part:,.0f}")

areas, zones = layer_of(AREAS, PEOPLE, CODE), layer_of(ZONES, NAME)
if not areas.fields()[areas.fields().lookupField(PEOPLE)].isNumeric():
    raise ValueError(f"'{PEOPLE}' is a text. Make a field with numbers first, with \"Refactor fields\".")
measure = QgsDistanceArea()
measure.setSourceCrs(areas.crs(), QgsProject.instance().transformContext())
measure.setEllipsoid("WGS84")
move, wanted, near = QgsCoordinateTransform(zones.crs(), areas.crs(), QgsProject.instance()), [], []
for number, feature in enumerate(zones.getFeatures(), 1):
    shape = right(QgsGeometry(feature.geometry()))
    if shape.isEmpty() or not shape.area() > 0:
        print(f"CAREFUL: record {number} of '{ZONES}' has no land. It is left out")
        continue
    if zones.crs() != areas.crs():
        shape = shape.densifyByDistance(0.1 if zones.crs().isGeographic() else 10000)  # a long straight side becomes a curve in another CRS
        shape.transform(move)
    wanted.append((f"{number}. {words(feature[NAME])}", right(shape)))
if not wanted:
    raise ValueError(f"'{ZONES}' has no shape.")
together = QgsGeometry.unaryUnion([shape for _, shape in wanted])
for feature in areas.getFeatures(QgsFeatureRequest().setFilterRect(together.boundingBox())):
    shape, people = right(QgsGeometry(feature.geometry())), feature[PEOPLE]
    if shape.area() > 0:
        near.append((words(feature[CODE]), people if isinstance(people, (int, float)) and people >= 0 else None, shape))
if not any(shape.intersects(together) for _, _, shape in near):
    raise ValueError("No census area is near your zone. Look at the map, and check the CRS of the two layers.")
lost = [feature[PEOPLE] for feature in areas.getFeatures(QgsFeatureRequest().setFilterExpression("is_empty_or_null(@geometry)"))]
if lost:
    print(f"CAREFUL: {len(lost)} records of '{AREAS}' have no shape. Nobody knows if their people are in your zone: {sum(p for p in lost if isinstance(p, (int, float))):,.0f}")
for name, shape in wanted:
    show(name, shape)
if len(wanted) > 1:
    show("All the zones together, each person one time", together, look=0)
```

The estimate thinks that people live evenly on the land of each area. The lowest and the highest number do not need this idea. If the census is right and there is no CAREFUL, the real number is between them.
In an invented town with 30 circles, where we know where each person lives, the real number was always between the two. The circles had 123 people on average, and the estimate was wrong by 27 people on average. After step 6 for three areas of each circle it was wrong by 5, because there we know where the homes are.
With the 60,171 areas of our region it needs about one second for three circles, and more than a minute for 500 zones.

## What can go wrong

- **"has no polygons".** The snippet counts in a zone, and a point has no land. Run "Buffer" first.
- **"some areas are on top of others".** The layer has two levels, for example towns and their census areas, or the same record two times. Keep one level with a filter.
- **"of the zone has no census area".** At the sea or on a large river it can be right. At the border of a region it is an error: add the areas of the other region.
- **An area is missing, and there is no message.** The snippet sees a hole only if it is more than one part in a thousand of the zone. A small area can have many people: in our data, one that is made for people without a home has 712 on 232 square metres. Compare the sum of the whole layer with the total of the publisher.
- **"areas have no number of people".** Some publishers hide small numbers, or write -1 or -9999. Read the notes of the data. The real number can be above the highest one.
- **An area is large, and it has few homes.** In the countryside the people are in some houses, not in the fields. The estimate is weak there, so look at the image (step 6).
- **You have only the number of the whole town.** With a circle of 1 km in the largest settlement of each town of our region, the estimate usually found less than a fifth of the people. Look for census areas.
- **The sum of the circles is larger than the town.** The circles overlap. Use the line "All the zones together".
- **Some people are in a place where nobody lives.** A census can put people without a home in an area made for this. In the data of ISTAT the field `SEZ21` of this area starts with 888888. In our circle of Zocca, the one person of the lowest number is there.
- **"is almost the border of".** The zone is made of whole areas, but its line is not exactly the same. It happens when a layer is simplified, or saved as a GeoJSON. The estimate is good. For the exact number, choose the areas by their code and add them up.
- **The zone is on the 180 degrees meridian.** The numbers can be wrong, and we have not tested a solution. Try with the two layers in a CRS in metres for that place, and do "How to check".
- **You need families, homes or jobs.** Write that field in `PEOPLE`. The way is the same, but jobs can all be in one building.

## How to check

Do not use the snippet. Check the three numbers of one zone with the Processing Toolbox. If you have more than one zone, select one of them first.

1. Run "Fix geometries" on the areas. Run it on the zone too, with "Selected features only" if you have more than one. Use the two results from here on. A damaged shape can stop the tools.
2. **Highest.** Run "Extract by location" on the areas, with "intersect" and the zone. Then run "Basic statistics for fields" on the result, for the field with the people. Read the sum.
3. **Lowest.** Do the same with "are within" in place of "intersect".
4. **Estimate.** Run "Field calculator" on the areas, with a new decimal field `each` and the expression `"POP21" / area(@geometry)`. Run "Intersection" with the result and the zone.
   Run "Field calculator" on this new layer, with a decimal field `inside` and the expression `"each" * area(@geometry)`. Then read the sum of `inside`.

**Expected result:** the numbers of the snippet. In the example, for the station of Bologna, they are 10,252, 3,763 and 6,520. The estimate can differ by one person. The lowest and the highest can differ by one area, when its border touches the line: the snippet ignores pieces of less than 0.01 square metres.
**Failed check:** the estimate is not between the other two, or a number is different by more than one area. Look for a filter, for records that are selected, and for two layers with the same name.

This check is not for a zone made of whole areas: "intersect" takes also the areas around it. There, add up the areas by their code.
It uses the same people and the same areas. It does not tell you if the census is old or if the circle is in the right place.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with their tools and the snippet in their Python. We did not follow the menus of the windows by hand.
- Data: the 60,171 census areas of Emilia-Romagna, 2021, from [ISTAT](https://www.istat.it/notizia/basi-territoriali-e-variabili-censuarie/), CC BY 4.0. In the example the circles have 500 metres, and their centres are, in longitude and latitude: Bologna 11.3430, 44.5059. Modena 10.9305, 44.6536. Zocca 10.9929, 44.3455.
- We did step 6 in Zocca with the buildings of OpenStreetMap in place of an image (© OpenStreetMap contributors, ODbL). For the three areas of the list we counted the part of the buildings that has its centre inside. The estimate went from 1,130 to 1,145 people by the number of the buildings, and to 1,222 by the ground that they cover.
- The town where we know each person, the squares and the five stops are invented.
- Not tested: other countries, Linux and macOS, and a satellite image.
- Date: 2026-12-29
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-map-stops-at-the-circle-but-the-count-does-not.md)
