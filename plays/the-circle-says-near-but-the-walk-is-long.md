---
title: "The circle says near, but the walk is long"
description: "Find which buildings are within a distance on foot, along the roads, and which ones only the circle has."
slug: the-circle-says-near-but-the-walk-is-long
version: 2
---

# The circle says near, but the walk is long

## Problem

You draw a circle of 500 metres around a bus stop, count the buildings inside, and write "served within 500 metres".
People walk along the streets, and the circle goes over rails, rivers and long blocks. At almost all the bus stops near the station of Bologna, more than a third of the buildings in the circle are farther than 500 metres on foot.
There is no error, so the number goes in the report.

## When you need it

- You write how many homes, schools or shops are "within" a distance from a stop, a park or a pharmacy.
- You compare two places with the same circle.
- There is a railway, a river, a motorway or a large closed area near the place.

You do not need it for a distance in a straight line, for example for noise or for a safety zone.
The circle is also enough to say what is surely too far: a walk is never shorter than the straight line.
This play counts buildings, not people. It does not know slopes, traffic lights, or what a person can walk.

## Steps

1. Get three layers:
   - the **roads**. In this play, a road is every line where a person can walk: also footpaths, steps and passages. A layer of roads for cars is not enough;
   - the **buildings**, or better one point for each entrance or address;
   - the **places**, as points: the stops, the schools or the parks. For a large park, use one point for each gate, in separate records.

   If you do not have them, take them from OpenStreetMap: see "Data for a try" below.
   The roads and the buildings must cover the whole circle. The roads must go well past it: if not, the longest walks come out too long.
2. Look at the roads near one place. Can you walk on each of them? Look for a passage that you know, and check that it is there.
   Two roads are joined only if they have a common vertex, which is a point of the line. If they only cross, the snippet cannot turn there.
3. Give the three layers the names `roads`, `buildings` and `stops`, or write your names in the snippet. Write the distance too.
   If you want only some places, select them. Then run the snippet.
   It counts the buildings in the circle, and the ones within the distance on foot.
4. Read each line that starts with CAREFUL. "What can go wrong" explains them.
5. Look for errors in the roads. For each place, the new layer "longest walks" has the buildings of the circle with the longest way round. For each of them, decide:
   - **There is a real obstacle**, for example rails, a river or a wall. The walk is right.
   - **A road is missing, or is not joined.** Correct it in a copy of your roads. Each end of a new road must be on a vertex of another road. If there is no vertex, add one with the Vertex Tool.
     Fill the fields that `WALK` uses. With OpenStreetMap, write `footway` in `highway`.
   - **The road is there, but `WALK` leaves it out**, for example because it is private. Can the people of that building use it? Then change `WALK`, or the value in your copy.
   - **The walk ends on the wrong road**: in a tunnel under the building, or in a courtyard while the door is on another street. If the entrance is important for you, use a point on it in place of the building.
   - **Nobody goes to that building**, for example a roof over a platform. If the data say what it is, leave it out with `COUNT`.

   Look also at some green buildings near an obstacle: the snippet takes the nearest road, also when it is on the other bank of the river.
   You need the rails, the rivers and the walls on the map, or an image from above. If you cannot decide, somebody must go there.
   After a correction, remove the new layers, write the name of your copy in `ROADS`, and run the snippet again.
   At one platform of the bus station, one new road of 28 metres moved the number from 88 to 202.
6. Read the line "close to the limit". It gives the number of buildings for a distance 10% shorter and 10% longer. A small error in the map can move your number between these two.
   When you compare two places, compare these two numbers. If the ranges overlap, do not say that one place serves more buildings.
   If they do not overlap, the difference is larger than an error of 10% in the distances. A missing road can still change it, so do step 5 first.
7. Follow "How to check".
8. Write the two numbers together, with the range, and say how you measured. For example:

   ```text
   About 350 buildings are within 500 metres on foot from the stop. In a straight line they are 694.
   With an error of 10% in the distance, the number is between 247 and 413.
   Measured along the roads and the paths of OpenStreetMap, 30 December 2026. Nobody checked the walks in the real place.
   ```

Do you want to use a smaller circle in place of the walk? We tried it with 67 bus stops, in a [notebook](https://www.kaggle.com/code/pjhooker/within-500-metres-the-circle-and-the-walk) for Python.
In that area, a circle of about 370 metres gives a much better count than the one of 500 metres. But it does not tell you which buildings: for each 100 that are really near, 26 are wrong. Do not use the 370 metres in another town.
You do not need the notebook for this play. It is on Kaggle, a site for data and notebooks, and you can read it without an account.

### Data for a try

This address gives the roads, the buildings, the bus stops and the obstacles of OpenStreetMap for a small area. Paste it in a browser, on one line, and save the answer as `area.osm`.
The four numbers are south, west, north and east. Keep the area small, for example 2 km by 2 km. Use only places whose circle is all inside it.
You get the data of today. To have the numbers of our example, write `[date:"2026-12-30T00:00:00Z"]` after `[timeout:120]`.

```text
https://overpass-api.de/api/interpreter?data=[out:xml][timeout:120][bbox:44.4970,11.3306,44.5148,11.3554];(way["highway"];way["railway"];way["waterway"];way["barrier"];way["building"];relation["building"];node["highway"="bus_stop"];);(._;>;);out;
```

Open the file in QGIS with its layers `lines`, `multipolygons` and `points`. Then run "Extract by expression" four times, and save each result in a file:

| From | Expression | Name of the result |
|---|---|---|
| `lines` | `"highway" is not null` | `roads` |
| `multipolygons` | `"building" is not null` | `buildings` |
| `points` | `"highway" = 'bus_stop'` | `stops` |
| `lines` | `coalesce("railway", "waterway", "barrier") is not null` | `obstacles`, for step 5 |

Write "© OpenStreetMap contributors" on your map and in your report. The data have the [ODbL license](https://www.openstreetmap.org/copyright).

## Snippet

It reads three layers that are open in QGIS. It adds three temporary layers to the project, and it does not change yours. It uses the network only if a layer is on a server.
It needs a recent QGIS, with no plugin: we ran it in 3.44 and in 4.2. The layers can have different CRS (coordinate reference systems).

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
import heapq
from math import hypot
from qgis.core import (Qgis, QgsCategorizedSymbolRenderer, QgsCoordinateReferenceSystem, QgsCoordinateTransform, QgsExpression, QgsFeature, QgsFeatureRequest, QgsField, QgsFields,
                       QgsGeometry, QgsMemoryProviderUtils, QgsPointXY, QgsProject, QgsRectangle, QgsRendererCategory, QgsSpatialIndex, QgsSymbol, QgsVectorLayer, QgsWkbTypes)
from qgis.PyQt.QtCore import QMetaType
from qgis.PyQt.QtGui import QColor

ROADS = "roads"  # change this: the layer with the roads and the paths
WALK = """"highway" not in ('motorway', 'motorway_link', 'trunk', 'trunk_link', 'construction', 'proposed', 'raceway', 'bus_guideway') and
          coalesce(map_get(hstore_to_map("other_tags"), 'foot'), map_get(hstore_to_map("other_tags"), 'access'), 'yes') not in ('no', 'private', 'use_sidepath')"""
# WALK says where a person can walk. This one is for OpenStreetMap. Write "" to use all the roads
BUILDINGS = "buildings"  # change this: polygons or points
COUNT = ""  # which buildings count, for example "building" not in ('garage', 'garages', 'roof', 'shed'). "" is all of them
PLACES = "stops"  # change this: points. If some are selected, only those
NAME = "name"  # a field of that layer, to tell the places apart
DISTANCE = 500  # metres
LOOK = 3  # how many long walks to draw, for each place

project = QgsProject.instance()

def layer_of(name, kinds, rule=""):
    found = project.mapLayersByName(name)
    if len(found) != 1 or not isinstance(found[0], QgsVectorLayer) or not found[0].isValid():
        raise ValueError(f"There must be one vector layer with the name '{name}'. Layers with this name: {len(found)}.")
    layer = found[0]
    if QgsWkbTypes.geometryDisplayString(layer.geometryType()) not in kinds:
        raise ValueError(f"'{name}' must have: {' or '.join(kinds)}.")
    if not layer.crs().isValid():
        raise ValueError(f"'{name}' has no CRS.")
    wrong = [field for field in QgsExpression(rule).referencedColumns() if layer.fields().lookupField(field) < 0] if rule else []
    if wrong or rule and QgsExpression(rule).hasParserError():
        raise ValueError(f"The rule for '{name}' is not right. Fields that are not there: {wrong}. The rule: {rule}")
    if layer.subsetString():
        print(f"NOTE: '{name}' has a filter, and only these records count: {layer.subsetString()}")
    return layer

def near(layer, rule, flat, far, point=False):  # the records around the place, with their shape, or a point inside it, in metres from the place
    square = QgsRectangle(-far, -far, far, far)
    request = QgsFeatureRequest().setFilterRect(QgsCoordinateTransform(flat, layer.crs(), project).transformBoundingBox(square))
    if rule:
        request.setFilterExpression(rule)
    move = QgsCoordinateTransform(layer.crs(), flat, project)
    for feature in layer.getFeatures(request):
        shape = QgsGeometry(feature.geometry())
        if not shape.isEmpty() and QgsWkbTypes.isCurvedType(shape.wkbType()):
            shape = QgsGeometry(shape.constGet().segmentize())
        if point and not shape.isEmpty():
            inside = shape.pointOnSurface()
            shape = QgsGeometry.fromPointXY(shape.boundingBox().center()) if inside.isEmpty() else inside
        shape.transform(move)
        if not shape.isEmpty() and shape.boundingBox().intersects(square):
            yield feature, shape

class Roads:
    def __init__(self, shapes):
        self.next, self.pieces = {}, []  # each point with its neighbours, and the pieces of road between two points
        for shape in shapes:
            for part in shape.constParts():
                line = [(round(v.x(), 2), round(v.y(), 2)) for v in part.vertices()]
                for a, b in zip(line, line[1:]):
                    if a != b:
                        self.pieces.append((a, b))
                        self.next.setdefault(a, []).append(b)
                        self.next.setdefault(b, []).append(a)
        group, sizes = {}, []
        for first in self.next:  # which roads are joined together
            if first not in group:
                group[first], wait, length = len(sizes), [first], 0
                while wait:
                    a = wait.pop()
                    for b in self.next[a]:
                        length += hypot(a[0] - b[0], a[1] - b[1]) / 2
                        if b not in group:
                            group[b] = len(sizes)
                            wait.append(b)
                sizes.append(length)
        self.group, self.main = group, sizes.index(max(sizes))
        self.all, self.joined = self.index(lambda a: True), self.index(lambda a: group[a] == self.main)

    def index(self, wanted):
        index = QgsSpatialIndex(QgsSpatialIndex.Flag.FlagStoreFeatureGeometries)
        for number, (a, b) in enumerate(self.pieces):
            if wanted(a):
                feature = QgsFeature(number)
                feature.setGeometry(QgsGeometry.fromPolylineXY([QgsPointXY(*a), QgsPointXY(*b)]))
                index.addFeature(feature)
        return index

    def enter(self, point):  # the nearest joined road: metres to it, its two ends, metres to each end, and if another road is nearer
        a, b = self.pieces[self.joined.nearestNeighbor(point, 1)[0]]
        alone = self.group[self.pieces[self.all.nearestNeighbor(point, 1)[0]][0]] != self.main
        long, (x, y) = hypot(b[0] - a[0], b[1] - a[1]), (point.x(), point.y())
        part = min(1, max(0, ((x - a[0]) * (b[0] - a[0]) + (y - a[1]) * (b[1] - a[1])) / long ** 2))
        spot = (a[0] + part * (b[0] - a[0]), a[1] + part * (b[1] - a[1]))
        return hypot(x - spot[0], y - spot[1]), a, b, part * long, (1 - part) * long, spot, alone

    def loose(self, far):  # near the place: where roads cross with no common point, and where a road stops just before another one
        turn = lambda p, q, r: (q[0] - p[0]) * (r[1] - p[1]) - (q[1] - p[1]) * (r[0] - p[0])
        found = []
        for number in self.all.intersects(QgsRectangle(-far, -far, far, far)):
            a, b = self.pieces[number]
            for other in self.all.intersects(QgsRectangle(QgsPointXY(*a), QgsPointXY(*b))):
                c, d = self.pieces[other]
                one, two = turn(c, d, a), turn(c, d, b)
                if other > number and one * two < 0 and turn(a, b, c) * turn(a, b, d) < 0:
                    found.append((a[0] + (b[0] - a[0]) * one / (one - two), a[1] + (b[1] - a[1]) * one / (one - two), "crossing"))
        for a, ends in self.next.items():
            if len(ends) == 1 and hypot(*a) < far:
                close = self.all.nearestNeighbor(QgsPointXY(*a), 5, 2)  # five roads, 2 metres at most
                if any(not {a, ends[0]} & set(self.pieces[other]) for other in close):
                    found.append((*a, "end"))
        return [spot for spot in found if hypot(*spot[:2]) < far], sum(len(ends) > 2 and hypot(*a) < far for a, ends in self.next.items())

    def walk(self, start):  # the shortest way from the place to each point of the roads
        _, a, b, to_a, to_b, _, _ = start
        far, before, wait = {}, {}, [(to_a, a, ()), (to_b, b, ())]
        heapq.heapify(wait)
        while wait:
            done, a, came = heapq.heappop(wait)
            if a not in far:
                far[a], before[a] = done, came
                for b in self.next[a]:
                    if b not in far:
                        heapq.heappush(wait, (done + hypot(a[0] - b[0], a[1] - b[1]), b, a))
        return far, before

def new_layer(name, kind, crs, fields):
    table = QgsFields()
    for field, sort in fields:
        table.append(QgsField(field, sort))
    return QgsMemoryProviderUtils.createMemoryLayer(name, table, kind, crs)

def add(layer, shape, values):
    feature = QgsFeature(layer.fields())
    feature.setAttributes(values)
    feature.setGeometry(shape)
    layer.dataProvider().addFeature(feature)

roads, buildings, places = layer_of(ROADS, ["Line"], WALK), layer_of(BUILDINGS, ["Polygon", "Point"], COUNT), layer_of(PLACES, ["Point"])
if places.fields().lookupField(NAME) < 0:
    raise ValueError(f"'{PLACES}' has no field '{NAME}'.")
TEXT, NUMBER, WHOLE = QMetaType.Type.QString, QMetaType.Type.Double, QMetaType.Type.LongLong
result = new_layer(f"within {DISTANCE} m", buildings.wkbType(), buildings.crs(), [("place", TEXT), ("building", WHOLE), ("straight", NUMBER), ("road", NUMBER), ("walk", NUMBER), ("answer", TEXT), ("careful", TEXT)])
ways = new_layer("longest walks", Qgis.WkbType.LineString, QgsCoordinateReferenceSystem("EPSG:4326"), [("place", TEXT), ("building", WHOLE), ("straight", NUMBER), ("walk", NUMBER)])
holes = new_layer("roads not joined", Qgis.WkbType.Point, QgsCoordinateReferenceSystem("EPSG:4326"), [("place", TEXT), ("what", TEXT)])
circle, on_foot, number = set(), set(), 0
for place in places.selectedFeatures() or places.getFeatures():
    number += 1
    title, spot = f"{number}. {place[NAME]} (record {place.id()})", QgsGeometry(place.geometry())
    if spot.isEmpty():
        print(f"\n{title}\n    CAREFUL: this place has no point. It is left out")
        continue
    if spot.constGet().partCount() > 1:
        print(f"\n{title}\n    CAREFUL: this record has more than one point. It is left out. Run \"Multipart to singleparts\" on the places")
        continue
    spot.transform(QgsCoordinateTransform(places.crs(), QgsCoordinateReferenceSystem("EPSG:4326"), project))
    middle = spot.boundingBox().center()
    flat = QgsCoordinateReferenceSystem.fromProj(f"+proj=aeqd +lat_0={middle.y()} +lon_0={middle.x()} +datum=WGS84 +units=m +no_defs")  # a flat map with the place in the middle
    shapes = [shape for _, shape in near(roads, WALK, flat, 4 * DISTANCE)]
    if not shapes:
        print(f"\n{title}\n    CAREFUL: no road is near this place. Look at the map, at the CRS of the layers and at WALK. It is left out")
        continue
    net = Roads(shapes)
    start = net.enter(QgsPointXY(0, 0))
    far, before = net.walk(start)
    around, sides = [], [0, 0, 0, 0]
    for building, shape in near(buildings, COUNT, flat, 1.5 * DISTANCE, point=True):
        point = shape.asPoint()
        straight = hypot(point.x(), point.y())
        sides = [max(side, way) for side, way in zip(sides, (-point.x(), point.x(), -point.y(), point.y()))]  # how far the buildings go to each side
        if straight > 1.1 * DISTANCE:
            continue
        end = net.enter(point)
        off, a, b, to_a, to_b, _, alone = end
        road, last = min((far[a] + to_a, a), (far[b] + to_b, b))
        if {a, b} == {start[1], start[2]}:  # on the same piece of road as the place
            along = abs(to_a - (start[3] if a == start[1] else start[4]))
            road, last = min((road, last), (along, ()), key=lambda way: way[0])
        around.append((start[0] + road + off, straight, road, building, end, last, point))
    rows = [row for row in around if row[1] <= DISTANCE]
    good = [row for row in rows if row[0] <= DISTANCE]
    circle |= {row[3].id() for row in rows}
    on_foot |= {row[3].id() for row in good}
    print(f"\n{title}\n    in the circle: {len(rows)}   on foot: {len(good)}   only in the circle: {len(rows) - len(good)}")
    print(f"    close to the limit: {sum(row[0] <= .9 * DISTANCE for row in around)} within {.9 * DISTANCE:.0f} metres on foot, {sum(row[0] <= 1.1 * DISTANCE for row in around)} within {1.1 * DISTANCE:.0f}")
    if start[6]:
        print("    CAREFUL: the road nearest to this place is not joined to the others. The walk starts from another road")
    if start[0] > 30:
        print(f"    CAREFUL: this place is far from the road, {start[0]:.0f} metres")
    edge = QgsRectangle(shapes[0].boundingBox())
    for shape in shapes:
        edge.combineExtentWith(shape.boundingBox())
    edge = min(-edge.xMinimum(), -edge.yMinimum(), edge.xMaximum(), edge.yMaximum())
    if edge < DISTANCE:
        print(f"    CAREFUL: on one side the roads end {abs(max(edge, 0)):.0f} metres from this place. Is it the sea, or does the layer end there?")
    if min(sides) < .95 * DISTANCE:
        print(f"    CAREFUL: on one side there is no building after {min(sides):.0f} metres. Is it true, or does the layer end there?")
    for layer, rule, what in ((roads, WALK, "roads left out because WALK"), (buildings, COUNT, "buildings left out because COUNT")):
        unknown = sum(1 for _ in near(layer, f"({rule}) is null", flat, DISTANCE)) if rule else 0
        if unknown:
            print(f"    CAREFUL: {what} finds an empty field: {unknown}. Did you draw them? Fill the field")
    loose, joints = net.loose(DISTANCE)
    cross = sum(kind == "crossing" for _, _, kind in loose)
    print(f"    the roads near here: {joints} joints, {cross} crossings with no common point, {len(loose) - cross} ends less than 2 metres from another road")
    if cross > joints / 3:
        print("    CAREFUL: many roads cross with no common point. The snippet cannot turn there, so the walks can be much too long")
    for x, y, kind in loose:
        spot = QgsGeometry.fromPointXY(QgsPointXY(x, y))
        spot.transform(QgsCoordinateTransform(flat, holes.crs(), project))
        add(holes, spot, [title, kind])
    alone = [row for row in rows if row[4][6]]
    if alone:
        print(f"    CAREFUL: buildings whose nearest road is not joined to the others: {len(alone)}, and {sum(row[0] <= DISTANCE for row in alone)} of them count as on foot. Their walk uses another road")
    lost = sum(row[4][0] > 50 for row in rows)
    if lost:
        print(f"    CAREFUL: buildings more than 50 metres from the road: {lost}. Is a road missing, or does WALK leave it out?")
    for walk, straight, road, building, end, _, _ in rows:
        add(result, building.geometry(), [title, building.id(), round(straight, 1), round(road, 1), round(walk, 1), "on foot" if walk <= DISTANCE else "only in the circle", "nearest road not joined" if end[6] else "far from the road" if end[0] > 50 else ""])
    for walk, straight, road, building, end, last, point in sorted(rows, key=lambda row: row[1] - row[0])[:LOOK]:
        line = [(point.x(), point.y()), end[5]]
        while last:
            line.append(last)
            last = before[last]
        way = QgsGeometry.fromPolylineXY([QgsPointXY(*p) for p in line + [start[5], (0, 0)]])
        way.transform(QgsCoordinateTransform(flat, ways.crs(), project))
        add(ways, way, [title, building.id(), round(straight, 1), round(walk, 1)])
        print(f"      building {building.id()}: {straight:.0f} metres in a straight line, {walk:.0f} on foot")
if number > 1:
    print(f"\nAll the places together, each building one time\n    in a circle: {len(circle)}   on foot: {len(on_foot)}   only in a circle: {len(circle) - len(on_foot)}")
colors = []
for answer, color in (("on foot", "#1b7837"), ("only in the circle", "#e08214")):
    symbol = QgsSymbol.defaultSymbol(result.geometryType())
    symbol.setColor(QColor(color))
    colors.append(QgsRendererCategory(answer, symbol, answer))
result.setRenderer(QgsCategorizedSymbolRenderer("answer", colors))
project.addMapLayers([result, ways, holes])
```

In the example, with seven stops of Bologna, it needs about one second for each stop. These are two of them:

```text
1. Stazione Centrale (record 1)
    in the circle: 694   on foot: 351   only in the circle: 343
    close to the limit: 247 within 450 metres on foot, 413 within 550
    the roads near here: 906 joints, 87 crossings with no common point, 61 ends less than 2 metres from another road
    CAREFUL: buildings whose nearest road is not joined to the others: 9, and 2 of them count as on foot. Their walk uses another road
    CAREFUL: buildings more than 50 metres from the road: 15. Is a road missing, or does WALK leave it out?

6. Porta Galliera (record 137)
    in the circle: 714   on foot: 254   only in the circle: 460
    close to the limit: 166 within 450 metres on foot, 351 within 550
    the roads near here: 799 joints, 57 crossings with no common point, 43 ends less than 2 metres from another road
    CAREFUL: buildings whose nearest road is not joined to the others: 16, and 9 of them count as on foot. Their walk uses another road
    CAREFUL: buildings more than 50 metres from the road: 9. Is a road missing, or does WALK leave it out?
      building 4866: 299 metres in a straight line, 1281 on foot
```

The layer "within 500 m" has the buildings of each circle. Green is on foot, orange is only in the circle. A building in two circles is there two times: set a filter on `place` to see one place.
The layer "roads not joined" has the crossings and the ends of the line "the roads near here". A bridge over a road is right. For the others, look at the map and decide if they must be joined.
The walk has three parts: from the place to the nearest road, along the roads, and from the road to one point inside the building. The field `road` is only the part along the roads.
The new layers disappear when you close QGIS. To keep one, save it in a file.

## What can go wrong

The first seven points explain the lines that start with CAREFUL.

- **"many roads cross with no common point".** Nobody has cut the roads at the crossings. In an invented town, 50 homes were near enough, and with roads like these the snippet found none.
  Run "Split with lines" on the roads with themselves. A bridge is now joined to the road under it: correct it by hand.
- **"the road nearest to this place is not joined to the others".** Often a footpath stops before the street. If you can walk there in the real place, join it (step 5).
  If the place is on a side of the river with no bridge, its number is wrong: the snippet starts from the longest group of roads, on the other side.
  The tools of QGIS do not tell you. For one stop, "Shortest path" gave no distance for all the 927 buildings, with no error.
- **"buildings whose nearest road is not joined to the others".** In the layer "within 500 m", the field `careful` says which ones they are.
- **"far from the road", or "more than 50 metres from the road".** The walk is not certain. Often a private road is near, and `WALK` leaves it out.
- **"the roads end" or "there is no building after".** At the sea or near a park it can be right. If your layer ends there, get a larger one. The snippet does not see each hole in the data, so look at the map too.
- **"finds an empty field".** A rule cannot answer for an empty value, so the record is left out. Write a value, for example `footway` in `highway`.
- **"It is left out".** The place has no road near it, no point, or more than one point. Look at the CRS and at `WALK`. For more than one point, run "Multipart to singleparts".
- **"The rule for 'roads' is not right".** `WALK` is made for the fields of OpenStreetMap. Write your own rule, or "" to use all the lines.
- **You use "Service area" in place of the snippet.** With roads in degrees, 500 is 500 degrees: in our test it gave 392 km of roads and not 55, with no warning. Run "Reproject layer" to a CRS in metres first.
- **A large building touches the place, and it is not in the circle.** The snippet measures to one point inside each building. Use the entrances for large buildings.
- **A square is empty.** OpenStreetMap has some squares as areas, and they are not in `lines`. With their border as a road, the number on foot changed for 45 of 67 stops, by 24 buildings at most.
- **The place is on the 180 degrees meridian.** The snippet finds no building. We have no solution for it.

## How to check

Do not use the snippet. Check one place with the tools of the Processing Toolbox. Choose a place with no CAREFUL about its nearest road: for the others, the tool gives no distance.
You need a CRS in metres that is right for your area, for example UTM.

1. Run "Extract by expression" on the roads, with the text of `WALK`. Then run "Reproject layer" on the result.
2. Run "Fix geometries" on the buildings, then "Point on surface", and then "Reproject layer". Keep this order: the point can change with the CRS.
3. Run "Reproject layer" on the places. Select your place in the result.
4. Run "Extract within distance" on the points of the buildings, from the places with "Selected features only", with your distance. Count the records: it is the number in the circle.
5. Run "Shortest path (layer to point)". The network is the result of step 1, the start points are the result of step 4, and the end point is your place. For the exact point, turn on the snapping before you click.
   Open the table of the result: `cost` is the length along the roads, in metres.
6. Count the records with this expression in "Select by expression": `"cost" <= 500`.
   In the layer "within 500 m", count the records of the same place with `"road" <= 500 and "careful" <> 'nearest road not joined'`.

**Expected result:** the same two numbers. For the stop Porta Galliera with `osm_id` 4506710090 they are 714 in the circle, and 274 with 500 metres of road or less. One or two buildings can be different: on the edge of the circle, or when two roads are at almost the same distance from them.
The records with an empty `cost` are the buildings whose nearest road is not joined. The snippet says 254 on foot and not 274, because it adds the part from the road to the building.
**Failed check:** the numbers are different by more than two buildings. Look for a filter, for two layers with the same name, for two places with the same name, and for roads in degrees.

This check uses the same roads. It does not tell you if a road is missing: only step 5 of the play, or a walk, can tell you.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with their tools and the snippet in their Python. We did not follow the menus of the windows by hand.
- Data: roads, buildings and bus stops around the station of Bologna, as they were on 30 December 2026, © OpenStreetMap contributors, ODbL.
- The seven stops of the example, with their `osm_id`: Stazione Centrale 250763448, Sacro Cuore 1628755112, Bologna Autostazione 2751927635, Piazza dell'Unità 3464895984, Carracci Stazione AV 4449722184, Porta Galliera 4506710090, Casa della Salute Navile 10250724920.
- The same distances with a second program, NetworkX: the largest difference is less than half a metre. One building of the seven circles is different, because two roads are at the same distance from it.
- An invented town with a river and one bridge, where the distances are calculated by hand.
- Not tested: a walk in the real place, other countries, Linux and macOS.
- Date: 2026-12-31
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-circle-says-near-but-the-walk-is-long.md)
