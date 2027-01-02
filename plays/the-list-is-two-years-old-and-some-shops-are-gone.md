---
title: "The list is two years old, and some shops are gone"
description: "Compare an old list of places with the map of today, and get the ones to check first."
slug: the-list-is-two-years-old-and-some-shops-are-gone
version: 1
---

# The list is two years old, and some shops are gone

## Problem

You use again a list of shops that you saved for another job: a round of deliveries, a leaflet, a map for visitors.
All the points are on the map, and nothing says that the list is old.
In the centre of Graz, 170 of 1,025 shops were closed, missing or had another name on the map two years later. For 360 others nobody had changed anything, so nobody can say if they are still there.

## When you need it

- You find a list of shops, and you do not know how old it is.
- You need to visit or call the shops, and you cannot check all of them.
- You print a map from a list that somebody else made.

You do not need it if you can call every shop on the list: call them. A list with only addresses, and no positions, is not enough for this play.
This play does not tell you if a shop is open. It gives you an order: which ones to check first.

## Steps

1. Find the day of your list, and write it down as year-month-day, for example 2025-01-01. Ask who made it. The date of the file is not enough: a copy has the date of the copy.
2. Get the list of today: the same kind of places, in the same area, from the same source. If your list comes from OpenStreetMap, see "Data for a try" below.
3. Open the two lists in QGIS as points, and name the layers `old` and `new`.
   For a text file use "Layer", "Add Layer", "Add Delimited Text Layer". Choose there the sign between the columns, the two fields with the position, and the CRS (the coordinate reference system) of your list.
4. Run the snippet below. It adds the layer "old list, checked", with one word for each place, in the field `check_word`:

   | Word | What the new list says | What you do |
   |---|---|---|
   | marked as closed | the map itself says that the shop has closed | take it off, or find where it went |
   | missing | the shop is not in the new list | check it first |
   | another name | the same place has another name, or no name | read the two names: is it another shop, or another spelling? |
   | moved | the same shop is more than 50 metres away | check the address before you go |
   | nobody edited it | it looks the same, but nobody changed anything after your list | check it before you rely on it |
   | the same name | the new list does not say when it was changed | as for "nobody edited it" |
   | edited since | somebody changed something after your list | check it if it is important |
   | drawn again | the same name is near, as a new object on the map | look at the position |
   | listed twice | your list had the shop two times, and the map has it only once now | take one of the two off |
   | checked since | somebody wrote on the map the day when they looked at it | the last ones, if you have time |

5. Read each line that starts with CAREFUL. "What can go wrong" explains them.
6. Save the new layer in a file, with the day in its name: right click on it, "Export", "Save Features As". It is a temporary layer, and it is lost when you close QGIS.
7. Open the table of the saved file and sort it by `check_order`: it is the order of the table above. `check_name` is the name on the map of today, `check_day` is the day of its last change, and `check_metres` is how far the place has moved.
8. Add a field for your checks. Choose the shops that count for you, and check them from the top: a call, the website of the shop, or a walk. Write the result and the day.
   An edit is not a visit: somebody can correct the address of a shop that has closed.
9. Write the day on each map that you make from the list. For example:

   ```text
   Shops: © OpenStreetMap contributors, 1 January 2027. 40 of 1,025 shops checked by phone.
   ```

### Data for a try

These two addresses give the shops of the centre of Graz, in Austria: the first one as they were on 1 January 2025, the second one two years later.
Paste each one in a browser, on one line. Save the answers as `old.tsv` and `new.tsv`: if the browser shows the text, press Ctrl+S. If it gives the file another name, rename it.

```text
https://overpass-api.de/api/interpreter?data=[out:csv(::type,::id,::lat,::lon,::timestamp,name,shop)][date:"2025-01-01T00:00:00Z"][bbox:47.0610,15.4270,47.0789,15.4533];nwr["shop"]["name"]["shop"!="vacant"];out meta center;
```

```text
https://overpass-api.de/api/interpreter?data=[out:csv(::type,::id,::lat,::lon,::timestamp,name,shop,"disused:shop",check_date)][date:"2027-01-01T00:00:00Z"][bbox:47.0610,15.4270,47.0789,15.4533];(nwr["shop"];nwr["disused:shop"];);out meta center;
```

In "Add Delimited Text Layer" choose "Custom delimiters" and "Tab", then `@lon` as X field, `@lat` as Y field and EPSG:4326.
Each object of OpenStreetMap has a number, in the field `@id`. With the word in `@type` it tells one shop from all the others, also if two shops have the same name.

For your own list:

- **The area.** The four numbers are south, west, north and east, in degrees. To find them, run "Reproject layer" on your list with EPSG:4326, then look at "Extent" in "Layer Properties", "Information". QGIS writes west, south, east and north. Keep the area small, for example 2 km by 2 km.
- **A whole city, or more.** Do not send many of these requests: the server is free, and it stops answering. [Geofabrik](https://download.geofabrik.de/) has a file for each country and for many regions, also of 1 January of the past years. You take the shops out of it on your computer. This play does not show how.
- **The day.** For the shops of today, delete `[date:"2027-01-01T00:00:00Z"]` from the second address.
- **Another kind of place**, for example pharmacies. In the lists of fields write `amenity` in place of `shop`, and `"disused:amenity"` in place of `"disused:shop"`.
  In the first address the part after the four numbers becomes `nwr["amenity"="pharmacy"]["name"];`, and in the second one `(nwr["amenity"="pharmacy"];nwr["disused:amenity"="pharmacy"];);`.
  In the snippet write `CLOSED = """("amenity" is null or "amenity" = '') and "disused:amenity" <> ''"""`.
- **The numbers.** If your list has them in fields with other names, write those names in `NUMBER`. If it has no numbers, write `NUMBER = []`, and read "Your list has no numbers" in "What can go wrong".

Write "© OpenStreetMap contributors" on your map and in your list. The data have the [ODbL license](https://www.openstreetmap.org/copyright).

Do you know some Python? There is an [exercise](https://www.kaggle.com/code/pjhooker/an-old-list-of-shops-how-many-are-gone) with the shops of Graz and Turin over six years. It asks how many are gone, and why the answer is a range.
It is on Kaggle, a site for data and code. You can read it without an account, and you do not need it for this play.

## Snippet

It reads the two layers that are open in QGIS. It adds one temporary layer to the project, and it does not change yours. It does not use the network.
It needs a recent QGIS, with no plugin: we ran it in 3.44 and in 4.2. The layers can have different CRS.

To run it, open "Plugins", "Python Console", and press "Show Editor". Paste the code in the editor, change the values at the top and press "Run Script".
Do not paste it line by line in the console.

```python
import re
import unicodedata
from collections import Counter, defaultdict
from datetime import date
from qgis.core import (Qgis, QgsCategorizedSymbolRenderer, QgsCoordinateReferenceSystem, QgsCoordinateTransform, QgsDistanceArea, QgsExpression, QgsExpressionContext, QgsExpressionContextUtils,
                       QgsFeature, QgsField, QgsFields, QgsGeometry, QgsMarkerSymbol, QgsMemoryProviderUtils, QgsProject, QgsRendererCategory, QgsSpatialIndex, QgsVectorLayer)
from qgis.PyQt.QtCore import QMetaType

OLD = "old"  # change this: the layer with your list
OLD_DATE = "2025-01-01"  # change this: the day of your list, written as year-month-day. Keep the quotes
NEW = "new"  # change this: the layer with the same kind of places today
NUMBER = ["@type", "@id"]  # the fields with the number of a place, in the old layer. [] if your list has no numbers
NEW_NUMBER = ["@type", "@id"]  # the same, in the new layer. They can have other names, in the same order
NAME = "name"  # the field with the name, in the old layer
NEW_NAME = "name"  # the same, in the new layer
EDITED = "@timestamp"  # the field of the new layer with the day of the last change. "" if it has none
CHECKED = "check_date"  # the field of the new layer with the day when somebody looked at the place. "" if it has none
CLOSED = """"shop" = 'vacant' or ("shop" is null or "shop" = '') and "disused:shop" <> ''"""  # an expression of QGIS: how the new layer says that a place is closed. "" if it does not
NEAR = 100  # metres: how far a place with the same name can be
MOVED = 50  # metres: from here, a place has moved

project = QgsProject.instance()
WORDS = {"marked as closed": ("#762a83", "cross2"), "missing": ("#b2182b", "cross2"), "another name": ("#ef8a62", "triangle"), "moved": ("#fdb863", "diamond"), "nobody edited it": ("#ffe08a", "circle"),
         "the same name": ("#bdbdbd", "circle"), "edited since": ("#67a9cf", "circle"), "drawn again": ("#9ecae1", "square"), "listed twice": ("#c7b3dd", "square"), "checked since": ("#2166ac", "circle")}  # in the order of the checks, each with its color and its sign
OURS = ("check_order", "check_word", "check_name", "check_day", "check_metres")  # the fields that this snippet adds
if not re.fullmatch(r"\d{4}-\d\d-\d\d", OLD_DATE):
    raise ValueError(f"OLD_DATE must be written as 2025-01-31, and it is '{OLD_DATE}'.")
date.fromisoformat(OLD_DATE)  # it stops if there is no such day

def layer_of(name, fields):
    found = project.mapLayersByName(name)
    if len(found) != 1 or not isinstance(found[0], QgsVectorLayer) or not found[0].isValid():
        raise ValueError(f"There must be one vector layer with the name '{name}'. Layers with this name: {len(found)}.")
    layer, wrong = found[0], [field for field in fields if field and found[0].fields().lookupField(field) < 0]
    if wrong:
        raise ValueError(f"'{name}' has no field {', '.join(wrong)}. Its fields: {', '.join(field.name() for field in layer.fields())}.")
    if not layer.isSpatial() or not layer.crs().isValid():
        raise ValueError(f"'{name}' has no points, or no CRS.")
    if layer.subsetString():
        print(f"NOTE: '{name}' has a filter, and only these records count: {layer.subsetString()}")
    return layer

def text(value):  # an empty field is "", the number 12.0 is "12", and a date is 2025-01-01
    if hasattr(value, "toString"):
        return value.toString("yyyy-MM-dd")
    value = "" if value is None or str(value) == "NULL" else str(value).strip()
    return value[:-2] if value.endswith(".0") and value[:-2].isdigit() else value

def plain(name):  # "Café Ünal" and "CAFE UNAL" are the same name
    letters = re.sub("[\u0300-\u036f]", "", unicodedata.normalize("NFKD", name.casefold()))
    return " ".join("".join(c if unicodedata.category(c)[0] in "LMN" else " " for c in letters).split())

def places_of(layer, keys, name, closed="", edited="", checked=""):
    move = QgsCoordinateTransform(layer.crs(), QgsCoordinateReferenceSystem("EPSG:4326"), project)
    rule, context = QgsExpression(closed), QgsExpressionContext(QgsExpressionContextUtils.globalProjectLayerScopes(layer))
    wrong = [field for field in rule.referencedColumns() if layer.fields().lookupField(field) < 0] if closed else []
    if wrong or closed and rule.hasParserError():
        raise ValueError(f"CLOSED does not work with '{layer.name()}'. Fields that are not there: {', '.join(wrong) or 'none'}. Is it the right layer? If it cannot say that a place is closed, write CLOSED = \"\"")
    for feature in layer.getFeatures():
        shape = QgsGeometry(feature.geometry())
        if shape.isEmpty():
            yield feature, None, "", "", False, "", ""
            continue
        shape = shape if shape.wkbType() == Qgis.WkbType.Point else shape.pointOnSurface()
        shape.transform(move)
        context.setFeature(feature)
        number = [text(feature[field]) for field in keys]
        yield feature, shape.asPoint(), " ".join(number) if number and all(number) else "", text(feature[name]), bool(closed and rule.evaluate(context)), text(feature[edited])[:10] if edited else "", text(feature[checked])[:10] if checked else ""

old = layer_of(OLD, [*NUMBER, NAME])
new = layer_of(NEW, [*(NEW_NUMBER if NUMBER else []), NEW_NAME, EDITED, CHECKED])
in_old = {number for _, _, number, *_ in places_of(old, NUMBER, NAME) if number}
measure = QgsDistanceArea()
measure.setEllipsoid("WGS84")
today, numbers, names, known, index = [], defaultdict(list), defaultdict(list), set(), QgsSpatialIndex()  # known: the places of today that have their own record in the old list
for feature, point, number, name, closed, edited, checked in places_of(new, NEW_NUMBER if NUMBER else [], NEW_NAME, CLOSED, EDITED, CHECKED):
    if point:
        spot = QgsFeature(len(today))
        spot.setGeometry(QgsGeometry.fromPointXY(point))
        index.addFeature(spot)
        names[plain(name)].append(len(today))
        if number:
            numbers[number].append(len(today))
        if number in in_old:
            known.add(len(today))
        today.append((point, name, closed, edited, checked))

def nearest(point, which, far):
    metres, one = min(((measure.measureLine(point, today[i][0]), i) for i in which), default=(None, None))
    return (metres, one) if one is not None and metres <= far else (None, None)

mine, fields = [field for field in old.fields() if field.name() not in OURS], QgsFields()
for field in [*mine, *(QgsField(name, kind) for name, kind in zip(OURS, (QMetaType.Type.Int, QMetaType.Type.QString, QMetaType.Type.QString, QMetaType.Type.QString, QMetaType.Type.Double)))]:
    fields.append(field)
if len(mine) < len(old.fields()):
    print(f"NOTE: '{OLD}' was already checked once. The fields {', '.join(OURS)} are written again")
result = QgsMemoryProviderUtils.createMemoryLayer("old list, checked", fields, Qgis.WkbType.Point, QgsCoordinateReferenceSystem("EPSG:4326"))
count, used, lost, unnamed, blind, loose, twice, outside, rows = Counter(), defaultdict(list), 0, 0, 0, 0, 0, 0, []
area = QgsGeometry.fromMultiPointXY([place[0] for place in today]).boundingBox()
area.grow(.001)  # about 100 metres
for feature, point, number, name, _, _, _ in places_of(old, NUMBER, NAME):
    if point is None:
        lost += 1
        continue
    unnamed += bool(number) and not plain(name)
    blind += not number and not plain(name)
    loose += bool(NUMBER) and not number
    twice += len(numbers[number]) > 1 if number else 0
    outside += not area.contains(point)
    metres, one, word = None, None, ""
    if number and numbers[number]:
        metres, one = nearest(point, numbers[number], float("inf"))
    elif plain(name) and not number:
        metres, one = nearest(point, names[plain(name)], NEAR)
    elif plain(name):  # its number is not there any more: is the same name near, as a new object, or as another record of the old list?
        metres, one = nearest(point, [i for i in names[plain(name)] if i not in known], NEAR)
        word = "drawn again"
        if one is None:
            metres, one = nearest(point, names[plain(name)], MOVED)
            word = "listed twice"
    if one is None and not number and plain(name):  # no number and no such name: which open place is there now?
        metres, one = nearest(point, [i for i in index.nearestNeighbor(point, 5) if not today[i][2]], 10)
    if one is None:
        word = "missing"
    elif today[one][2]:
        word = "marked as closed"
    elif plain(today[one][1]) != plain(name):
        word = "another name"
    elif not word:
        day, look = today[one][3:]
        word = ("moved" if metres > MOVED else "checked since" if re.match(r"\d{4}-\d\d", look) and look >= OLD_DATE else
                "the same name" if not day else "nobody edited it" if day < OLD_DATE else "edited since")
    count[word] += 1
    if one is not None and word != "listed twice":
        used[one].append(name)
    record = QgsFeature(fields)
    record.setGeometry(QgsGeometry.fromPointXY(point))
    record.setAttributes([*(feature[field.name()] for field in mine), list(WORDS).index(word) + 1, word, today[one][1] if one is not None else "", today[one][3] if one is not None else "", round(metres, 1) if metres is not None else None])
    rows.append(record)
result.dataProvider().addFeatures(rows)

print(f"\n{len(rows)} places in '{OLD}', {len(today)} in '{NEW}'")
for word in WORDS:
    if count[word]:
        print(f"    {word}: {count[word]} ({100 * count[word] / len(rows):.0f}%)")
if lost:
    print(f"CAREFUL: {lost} records of '{OLD}' have no point. They are left out")
if outside:
    print(f"CAREFUL: {outside} places of '{OLD}' are outside the area of '{NEW}'. Does the new list cover the same area?")
for word, why in {"marked as closed": "Look at CLOSED", "missing": f"Is '{NEW}' the same kind of places, from the same source?", "another name": "Look at NAME and NEW_NAME",
                  "moved": "Look at the CRS of the two layers", "drawn again": "Did a spreadsheet change the numbers of your list?"}.items():
    if count[word] > len(rows) / 4:
        print(f"CAREFUL: more than a quarter of the places have the word '{word}'. {why}")
if loose:
    print(f"CAREFUL: {loose} places of '{OLD}' have no number. They were compared by name and position")
if unnamed:
    print(f"CAREFUL: {unnamed} places of '{OLD}' have no name. Only their number was compared")
if blind:
    print(f"CAREFUL: {blind} places of '{OLD}' have no name and no number. They are 'missing', because there is nothing to compare")
if twice:
    print(f"CAREFUL: {twice} places have a number that is in '{NEW}' more than once")
many = sorted({found[0] for found in used.values() if len(found) > 1})
if many:
    print(f"CAREFUL: two or more places of '{OLD}' have the same answer in '{NEW}'. Look at these names: {', '.join(many[:5])}{' and others' if len(many) > 5 else ''}")
days = [place[3] for place in today if re.fullmatch(r"\d{4}-\d\d-\d\d", place[3])]
if EDITED and len(days) < len(today):
    print(f"CAREFUL: {len(today) - len(days)} places of '{NEW}' have no day in '{EDITED}', or it is not written as 2025-01-01. \"Nobody edited it\" can be wrong")
looks = [place[4] for place in today if place[4] and not re.match(r"\d{4}(-\d\d)?", place[4])]
if looks:
    print(f"CAREFUL: {len(looks)} days in '{CHECKED}' are not written as 2025-01-01. These checks do not count")
if days and max(days) < OLD_DATE:
    print(f"CAREFUL: nothing in '{NEW}' was changed after {OLD_DATE}. Is it really the new list?")
colors = []
for word, (color, sign) in WORDS.items():
    first = list(WORDS).index(word) < 4
    symbol = QgsMarkerSymbol.createSimple({"name": sign, "color": color, "outline_color": color if sign == "cross2" else "#555555", "outline_width": ".7" if first else ".2", "size": "3.2" if first else "2.2"})
    colors.append(QgsRendererCategory(word, symbol, f"{word} ({count[word]})"))
result.setRenderer(QgsCategorizedSymbolRenderer("check_word", colors))
project.addMapLayer(result)
```

With the two lists of Graz it writes:

```text
1025 places in 'old', 1161 in 'new'
    marked as closed: 44 (4%)
    missing: 59 (6%)
    another name: 67 (7%)
    moved: 4 (0%)
    nobody edited it: 360 (35%)
    edited since: 340 (33%)
    listed twice: 7 (1%)
    checked since: 144 (14%)
```

## What can go wrong

- **"are outside the area of".** The new list covers a smaller area, so the places outside it look missing. Take the new list again for the whole area.
- **"more than a quarter of the places have the word".** Probably it is not true, and a value or a layer is wrong. The line says where to look.
  For "missing": a business directory and OpenStreetMap do not have the same shops. For "drawn again": a spreadsheet can round long numbers, so take them again from the first file, or write `NUMBER = []`.
- **"have no day in".** The day of the last change is empty, or it is written in another way, for example 31/12/2024. Then "nobody edited it" and "edited since" are not reliable. Make a field with the day as 2024-12-31, and write its name in `EDITED`.
- **"Is it really the new list?"** You have probably opened the old list two times.
- **"CLOSED does not work with".** The new list does not have the field that says if a place has closed. Did you take it with the second address? Are the two names of the layers inverted?
- **"have the same answer".** Two or more shops of your list have the same name and are near each other. Look at their rows, and decide by hand.
- **"another name" is only another spelling.** For the snippet "Café Ünal" and "CAFE UNAL" are the same name. "Miller" and "Miller Shoes", or "Joe's" and "Joes", are two names. Read them.
- **A shop is "missing", but you see it in the street.** On the map it can be another kind of place now. A shop that became a café is not in a list of shops.
- **Most places are "nobody edited it".** This is not an error. In the centre of Turin they were 374 of 648. Nobody had changed those shops on the map, so the map cannot answer you.
- **Your list has no numbers.** The snippet looks for the same name less than 100 metres away. If there is none, it takes the name of an open shop less than 10 metres from the old point.
  In Graz this finds 168 of the 170 shops that were closed, missing or had another name, and in Turin 57 of 61. But the word can be another one: for 26 of the 59 missing shops of Graz it took the name of the shop next door.

## How to check

1. Open the Processing Toolbox of QGIS and run "Join attributes by field value". It does not use the snippet.
   Take `old` and its field `@id`, then `new` and its field `@id`. In "Joined field prefix" write `new_`.
   The log says how many features could not be matched. This number is "missing" plus "drawn again" plus "listed twice". For Graz it is 66, and 59 + 0 + 7 is 66.
2. In the result, use "Select Features Using an Expression" with `"@timestamp" = "new_@timestamp"`. These shops have the same last change in the two lists. Their number is "nobody edited it": 360 for Graz.
   If one of the two numbers is different, look at `OLD_DATE` and at the other values at the top of the snippet.
3. If your list has no numbers, skip the first two points. Take ten places, search each name in the table of `new`, and compare what you find with the word.
4. Take five places with the word "nobody edited it" and call them, or go there.
   If one of the five has closed, this group is not safe for you: check all the places that you need.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with the Python of QGIS
- Data: shops of OpenStreetMap in the centre of Graz and of Turin and pharmacies of Graz, on 1 January 2025 and 1 January 2027, from the Overpass service, ODbL. An invented street of 29 shops, where we know the right answer
- Date: 2027-01-01
- Not tested: a list that does not come from OpenStreetMap, a list of more than 1,200 places. We did not call the shops or go there
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-list-is-two-years-old-and-some-shops-are-gone.md)
