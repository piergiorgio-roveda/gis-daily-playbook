---
title: "The map is right, but it answers another question"
description: "Find the choices that are hidden in a request, see which ones change the answer, and ask only about those before the map."
slug: the-map-is-right-but-it-answers-another-question
version: 1
---

# The map is right, but it answers another question

## Problem

Someone asks for "the towns that are far from a hospital". You decide what "far" means, you make the map, and it has no error.
The person had another meaning in mind, so the map cannot be used, or it is used for the wrong decision.
Your choice was not written on the map, so nobody saw it.

## When you need it

- The request has a word like "near", "far", "large", "served", "at risk" or "empty".
- The request names a map, but not what someone will decide with it.
- The person who writes to you speaks for another one.
- You are about to choose a number because nobody gave it to you.

You do not need it when a law or a contract fixes the numbers. Follow them, and write them on the map.
It does not say which answer is the best one. The person who decides chooses it.

## Steps

1. Ask one thing first: "What will you decide with this map?" For example, to choose one place, to make a list, or to give a number in a report.
2. Write the request again as one full sentence, with nothing left out. For example: "The towns with their centre more than 15 km, in a straight line, from a hospital of any size, in any region."
3. Mark each part that you added. These are your choices. Common words hide them:

   | The word | What it hides |
   |---|---|
   | near, far, served | how many metres, from which part of the place, in a straight line or on the road |
   | large, many | which number: area, people or beds. And from which value |
   | at risk | which level, and if a part of the place is enough |
   | empty, without | there is nothing, or nobody has looked |
   | new, now | the date of the data |

4. For each choice, write one or two other answers that the person could really mean. Leave out answers that nobody would use.
   If your data cannot give an answer, for example you have no roads, keep it for step 7.
5. Write how many places can enter or leave the map before the decision changes. It depends on step 1:
   - a number in a report, for example "about one town in ten": some places do not matter
   - a list of places to visit, or one place to choose: every place matters, so write 0
6. Count the places for each answer, and change one answer at a time.
   - For near, far and served, use the snippet. First make a layer with only the places of the request, with "Extract by expression". In the example it is `"COD_REG" = 8`. Do the same for the hospitals of your country, and do not cut them at the border of your area.
   - For the other words, use "Select by expression" and write down the count for each answer:

   | The word | An expression, to change |
   |---|---|
   | large | `$area / 1000000 > 50`, in square kilometres |
   | many | `"people" > 5000`, or `try(to_real("people")) > 5000` if the field is a text |
   | at risk, a part is enough | `overlay_intersects('flood zones')` |
   | at risk, all of it | `overlay_within('flood zones')`: the place is inside one zone |
   | new | `"opened" >= to_date('2025-01-01')`, or `try(to_date("opened"))` if the field is a text |

7. Send three questions at most, from the ones that change the map the most. Put the counts next to each answer. Add what your data cannot say, and a date:

   ```text
   Before I make the map, I need three answers from you.
   1. How far is far? With 10 km there are 112 towns, with 15 km there are 30, with 20 km there are none.
   2. When is a town far: when its centre is far (30 towns), or also when only a part of it is far (94)?
   3. Which hospitals? With all of them there are 30 towns. With 120 beds or more there are 113.
   I measure straight lines, because I have no data on roads. Is it enough for your decision?
   If you mean something else, write it in your words. I start the map on Thursday.
   ```

8. Choose the other answers yourself. If a fourth question can change the decision too, write your answer to it in the same message. When you have the answers, count again.
9. Make the map. Write the full sentence of step 2 under the title, with the final answers, and the source and date of the data.

## Snippet

It reads two layers that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs a recent QGIS, with no plugin: we ran it in 3.44 and in 4.2. The two layers can have different CRS (coordinate reference systems). It measures straight lines.

A reading is the request with one answer for each question. The snippet tries all the readings, because two answers can act together.
To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console. To leave out an answer, delete it. Each question needs at least one.

```python
import re
from itertools import product
from math import atan2, cos, degrees, hypot, radians, sin
from qgis.core import (QgsCoordinateReferenceSystem, QgsCoordinateTransform, QgsCsException, QgsExpression, QgsExpressionContext,
                       QgsExpressionContextUtils, QgsGeometry, QgsProject, QgsVectorLayer, QgsWkbTypes)

PLACES = "towns"  # change this: the layer with the places of the request, and only those
NAME = "town_name"  # the field with their names
SERVICES = "hospitals"  # change this: the layer with what must be near or far
FAR = True  # True: the map shows the places that are far. False: the ones that are near
# Change the questions and the answers. The first answer is the one that you would choose. Keep the four questions in this order
FAR_IS = ("How far is far?", {"more than 15 km": 15, "more than 10 km": 10, "more than 20 km": 20})  # kilometres
PART = ("Which part of the town must be far?", {"its centre": "centre", "all of it": "all", "at least a part": "part"})
WHICH = ("Which hospitals?", {"of any size": "", "with 120 beds or more": '"beds" >= 120'})  # "" or a filter, as in "Select by expression"
WHERE = ("Do the hospitals of other regions count?", {"yes": "everywhere", "no": "inside"})  # inside: only the ones inside the places
ENOUGH = 20  # how many places can enter or leave the map before the decision changes?

def layer_of(name):
    found = QgsProject.instance().mapLayersByName(name)
    if len(found) != 1 or not isinstance(found[0], QgsVectorLayer) or not found[0].isValid():
        raise ValueError(f"There must be one vector layer with the name '{name}'. Layers with this name: {len(found)}.")
    if not found[0].isSpatial() or not found[0].crs().isValid():
        raise ValueError(f"'{name}' must have shapes and a CRS.")
    if found[0].subsetString():
        print(f"NOTE: '{name}' has a filter, and only these records count: {found[0].subsetString()}")
    if next(found[0].getFeatures(), None) is None:
        raise ValueError(f"'{name}' is empty.")
    return found[0]

def metres_around(layer):  # a CRS in metres, with its centre in the middle of the places. Their mean on the globe is right also at 180 degrees
    move, total = QgsCoordinateTransform(layer.crs(), QgsCoordinateReferenceSystem("EPSG:4326"), QgsProject.instance()), [0, 0, 0]
    for feature in layer.getFeatures():
        try:
            point = move.transform(feature.geometry().boundingBox().center()) if not feature.geometry().isEmpty() else None
        except QgsCsException:
            point = None
        if point and abs(point.y()) <= 90 and abs(point.x()) <= 360:
            lon, lat = radians(point.x()), radians(point.y())
            total = [total[0] + cos(lat) * cos(lon), total[1] + cos(lat) * sin(lon), total[2] + sin(lat)]
    lon, lat = degrees(atan2(total[1], total[0])), degrees(atan2(total[2], hypot(total[0], total[1])))
    return QgsCoordinateReferenceSystem.fromProj(f"+proj=laea +lat_0={lat} +lon_0={lon} +datum=WGS84 +units=m")

def shapes_of(layer):  # the records with a shape, all in the same metres
    move, good, bad = QgsCoordinateTransform(layer.crs(), metres, QgsProject.instance()), [], 0
    for feature in layer.getFeatures():
        shape = QgsGeometry(feature.geometry())
        try:
            shape.transform(move)
        except QgsCsException:
            shape = QgsGeometry()
        if shape.isEmpty() or not shape.boundingBox().isFinite():
            bad += 1
        else:
            good.append((feature, shape if shape.isGeosValid() else shape.makeValid()))
    if bad:
        print(f"CAREFUL: {bad} records of '{layer.name()}' have no shape or a wrong position. They are left out")
    if not good:
        raise ValueError(f"'{layer.name()}' has no record with a shape.")
    return good

def chosen(text):  # the services that pass a filter
    test, context = QgsExpression(text or "true"), QgsExpressionContext(QgsExpressionContextUtils.globalProjectLayerScopes(services))
    if test.hasParserError():
        raise ValueError(f"QGIS cannot read the filter {text}: {test.parserErrorString()}")
    for field in test.referencedColumns():
        index = services.fields().lookupField(field)
        if index < 0:
            raise ValueError(f"'{SERVICES}' has no field '{field}'.")
        kind, word, sign = services.fields()[index], f'"?{re.escape(field)}"?', "(<|>|(not )?between)"
        if not kind.isNumeric() and not kind.isDateOrTime() and re.search(f"{word}\\s*{sign}|{sign}=?\\s*{word}", text.replace("<>", ""), re.I):
            raise ValueError(f"'{field}' is a text, so < and > can be wrong. Write try(to_real(\"{field}\")), or try(to_date(\"{field}\")) for a date.")
    found, empty = [], 0
    test.prepare(context)
    for feature, shape in service_shapes:
        context.setFeature(feature)
        value = test.evaluate(context)
        if test.hasEvalError():
            raise ValueError(f"QGIS cannot use the filter {text}: {test.evalErrorString()} Write try() around the function that fails.")
        if isinstance(value, (bool, int, float)):
            if value not in (0, 1):
                raise ValueError(f"A filter must be true or false, and {text} gives {value}.")
            found += [shape] if value else []
        else:
            empty += 1
    if empty:
        print(f"CAREFUL: {empty} records of '{SERVICES}' have an empty value for the filter {text}. They do not count")
    if not found:
        raise ValueError(f"No record of '{SERVICES}' passes the filter {text}.")
    return found

def on_map(reading):  # the numbers of the places on the map with these four answers
    limit, part, which, where = (answers[answer] for (_, answers), answer in zip(QUESTIONS, reading))
    if (limit, which, where) not in areas:  # the area that is near, made one time for all the parts
        near = [shape for shape in filtered[which] if where == "everywhere" or land.intersects(shape.constGet())]
        areas[limit, which, where] = QgsGeometry.unaryUnion(
            [shape.buffer(limit * 1000, 64) for shape in near if shape.boundingBox().buffered(limit * 1000).intersects(frame)])
    covered = areas[limit, which, where]
    if covered.isEmpty():
        return set(range(len(place_shapes))) if FAR else set()
    engine = QgsGeometry.createGeometryEngine(covered.constGet())
    engine.prepareGeometry()
    touches = {"centre": lambda n: engine.contains(centres[n].constGet()),
               "all": lambda n: engine.intersects(place_shapes[n][1].constGet()) if FAR else engine.contains(place_shapes[n][1].constGet()),
               "part": lambda n: engine.contains(place_shapes[n][1].constGet()) if FAR else engine.intersects(place_shapes[n][1].constGet())}[part]
    return {n for n in range(len(place_shapes)) if touches(n) != FAR}

places, services, QUESTIONS = layer_of(PLACES), layer_of(SERVICES), [FAR_IS, PART, WHICH, WHERE]
if places.id() == services.id():
    raise ValueError("PLACES and SERVICES are the same layer, so each place is near itself.")
if places.fields().lookupField(NAME) < 0:
    raise ValueError(f"'{PLACES}' has no field '{NAME}'.")
for (question, answers), good in zip(QUESTIONS, (lambda v: isinstance(v, (int, float)) and v > 0, lambda v: v in ("centre", "all", "part"),
                                                 lambda v: isinstance(v, str), lambda v: v in ("everywhere", "inside"))):
    if not answers or not all(good(value) for value in answers.values()):
        raise ValueError(f"A value is not right in the answers to: {question} {answers}")
if places.geometryType() != QgsWkbTypes.GeometryType.PolygonGeometry and "inside" in WHERE[1].values():
    raise ValueError(f"'{PLACES}' has no areas, so nothing is inside it. Delete the answer \"inside\".")
metres = metres_around(places)
place_shapes, service_shapes = shapes_of(places), shapes_of(services)
centres = [shape.centroid() for _, shape in place_shapes]
frame = QgsGeometry.collectGeometry([shape for _, shape in place_shapes]).boundingBox()
if max(frame.width(), frame.height()) > 2000000:
    raise ValueError("The places cover more than 2000 km, too much for these distances. Use a smaller area.")
whole = QgsGeometry.unaryUnion([shape for _, shape in place_shapes])
land = QgsGeometry.createGeometryEngine(whole.constGet())
land.prepareGeometry()
filtered, areas = {text: chosen(text) for text in WHICH[1].values()}, {}
found = {reading: on_map(reading) for reading in product(*(answers for _, answers in QUESTIONS))}
first = next(iter(found))

def moved(numbers):  # the most places that change when the answers to these questions are not your own
    return max(len(found[reading] ^ found[tuple(first[n] if n in numbers else a for n, a in enumerate(reading))]) for reading in found)

open_questions = [n for n, (_, answers) in enumerate(QUESTIONS) if len(answers) > 1]
ask, own = [], sorted(open_questions, key=lambda n: moved([n]))
while own and moved(own) > ENOUGH:  # together, the answers that you choose must not change the decision
    ask.append(own.pop())
print(f"{len(place_shapes)} places, {len(found)} readings of the same request")
for title, numbers in (("ASK", ask), ("YOU CAN CHOOSE", own)):
    for n in numbers:
        print(f"\n{title}: {QUESTIONS[n][0]} Up to {moved([n])} places change")
        for answer in QUESTIONS[n][1]:
            print(f"    {answer}: {len(found[first[:n] + (answer,) + first[n + 1:]])} places")
always, never = set.intersection(*found.values()), set(range(len(place_shapes))) - set.union(*found.values())
for title, numbers in (("On the map in every reading", always), ("Never on the map", never)):
    names = sorted(str(place_shapes[n][0][NAME]) for n in numbers)
    print(f"\n{title}: {len(names)} places. {', '.join(names[:5])}{' ...' if len(names) > 5 else ''}")
print(f"\nWith your answers: {len(found[first])} places. Write the answers on the map:")
for (question, _), answer in zip(QUESTIONS, first):
    print(f"    {question} {answer}")
```

In the example, the report must say about how many of the 330 towns are far. So 20 towns more or less do not matter, and `ENOUGH` is 20. It prints this, and then the names of some places:

```text
ASK: How far is far? Up to 146 places change
    more than 15 km: 30 places
    more than 10 km: 112 places
    more than 20 km: 0 places

ASK: Which part of the town must be far? Up to 128 places change
    its centre: 30 places
    all of it: 0 places
    at least a part: 94 places

ASK: Which hospitals? Up to 91 places change
    of any size: 30 places
    with 120 beds or more: 113 places

YOU CAN CHOOSE: Do the hospitals of other regions count? Up to 14 places change
    yes: 30 places
    no: 37 places
```

- The counts change one answer at a time.
- "Up to" compares your answer with the others, for all the readings. This is why it can be larger than the counts below it.
- ASK: with another answer the decision can change. Ask the person.
- YOU CAN CHOOSE: also all together, these answers move no more places than you wrote in `ENOUGH`. Choose, and write your choice on the map.

## What can go wrong

- **The person says "you are the expert, you choose".** Then propose one answer and say what it leaves out: "With 15 km, 82 towns that are more than 10 km away are not on the map". It is easier to correct a proposal than to answer an open question.
- **The person does not answer.** Ask again before you work. If you must start, write your answers on the map and in the message that you send with it.
- **The person asks for all the maps.** Send one map and the counts. With seven maps, someone who has less time than you must choose.
- **You ask ten questions, and nobody answers.** Ask three at most. Take the ones that change the most places.
- **The limit is too high.** For a number in a report, 14 towns of 330 can be few. For a list of 30 towns to visit they are many. For a list, or to choose one place, write 0 in `ENOUGH`. In the example, the farthest town changes when you leave out the other regions.
- **A question changes group after the first answers.** Write the answers that you received, delete the other ones and run the snippet again.
- **The right answer is not in your list.** The snippet tries only what you wrote. In the message, leave space for another answer.
- **The hospitals stop at the border.** If your layer has only one region, a town near the border looks far from everything. Use a layer that goes past the border by the longest distance of your answers.
- **A field with numbers is a text.** Then "60" can come after "120", and QGIS gives no warning. The snippet stops and says how to write the filter.
- **It is slow.** With 5,000 buildings and 3,000 roads, four readings took 2 seconds. With tens of thousands of lines it can take minutes: try one answer for each question first.
- **A town has two records.** Then it counts two times. Use "Dissolve" with its code first.
- **The data cannot answer.** In our hospitals, 129 of 1,272 are "Private", and among the "Public" ones there are private clinics. A map of the public hospitals would be wrong. Say it in the message.
- **The centre is not the main square.** It is the middle of the shape, and in the mountains it can be a wood. If the person thinks of the people, look for a layer of the houses.

## How to check

Do not use the snippet. Check one answer and one sentence.

1. Take one answer that changes many places, for example 120 beds. Count its places with the tools of the Processing Toolbox:
   - "Fix geometries" on the towns. Without it, a damaged shape can stop the next tools.
   - "Reproject layer" on both layers, to a CRS in metres that is right for your area. In the example it is EPSG:32632.
   - "Extract by expression" on the hospitals, with `"beds" >= 120`.
   - "Centroids" on the towns.
   - "Join attributes by nearest", from the centroids to the hospitals that you extracted.
   - "Extract by expression" on the result, with `"distance" > 15000`.
   - "List unique values" on the code of the towns. Two hospitals at the same distance repeat a town, so do not count the records.
2. The number must be the one of the snippet: 113 in the example. One place of difference is possible: each CRS changes the distances a little, and a town can be a few metres from the limit.
3. Give the sentence under the map to a colleague, without the map. Ask what is on the map, and what is not.

The check has failed if the counts are different, or if the colleague asks "far from what?" or gives another meaning. Then go back to step 2 of the play.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with their tools and the snippet in their Python
- Data: the 330 towns of Emilia-Romagna, from the boundaries of [ISTAT](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/), 1 January 2026, generalized, CC BY 4.0. The 1,272 hospitals of Italy, from [Eurostat, GISCO](../geodata/europe/eurostat-healthcare-services.md), file of 2 December 2026, source Ministero della Salute, IODL 2.0, modified: only Italy, with the beds as numbers. The hard cases are invented
- Date: 2026-12-28
- Not tested: the message with a real person who asks for a map, the windows of QGIS, Linux and macOS. The hospitals are an example, not a study: do not use these numbers to choose a hospital or a place
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-map-is-right-but-it-answers-another-question.md)
