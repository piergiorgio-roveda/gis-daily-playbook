---
title: "One point for each address, and some addresses disappear"
description: "Show one point for each address with a filter, delete nothing, and see on the map which records are hidden."
slug: one-point-for-each-address-and-some-addresses-disappear
version: 1
---

# One point for each address, and some addresses disappear

## Problem

A layer has many points with the same address, and on the map you want only one of them.
You write a rule that keeps the first point of each address, and the map looks clean.
But two cities can have the same street, and some records have no street or no number. Their points disappear too, with no error.

## When you need it

- The layer has one record for each building, entrance, office or department.
- You want a cleaner map, but you must keep all the records.
- The file is replaced often, so you do not want to delete the repeated records each time.
- You use an expression in the style of the layer, and the map has become slow.

You do not need it if the repeated records are errors that must leave the data. This play only hides them.

## Steps

1. Choose the fields that together name one address in the whole layer. Street and number are not enough: add the city, or better the code of the municipality. Use an official code of the address only if every record has it, and if each code has one street and one number.
2. Decide which of these fields can be empty in a good address. For example, a house in a small village can have no number. If there are none, write `[]`.
3. Open the layer in QGIS. If it is not a GeoPackage, export it to a new GeoPackage first, and use that one.
4. Change the values at the top of the snippet and run it. It counts, and it prints two filters. It does not change the layer. If you want to choose the record that is shown, for example the largest building, write a field with numbers in `LARGEST`.
5. Read WORDS. A word such as `-` or `99` can mean "no value", or it can be a real number. If it means "no value", write it in `EMPTY_WORDS`. If it means "not known", also take that field out of `MAY_BE_EMPTY`.
6. Read ALWAYS SHOWN. These records have no complete address, so all of them stay on the map, repeated ones too. If they are many, look where the address is. If some records have it in another field, make a new saved text field with the complete address, in a copy of the data.
7. Read FAR. These points have the same address but they are far from the shown one, so they are shown too. If they are many, a field is missing in the address: add it.
8. Read HIDDEN. Look at the first ones on the map: they are the farthest from the shown point. If they are other places, use a smaller `FAR`.
9. Read SIMILAR and SAME POINT. These addresses can be one place written in two ways, and each one keeps its point. If they are many, correct them in a copy of the data.
10. If you changed a value, repeat step 4.
11. Duplicate the layer in the project two times, with "Duplicate Layer". Call one copy "one point for each address" and the other "hidden records".
12. Open "Filter…" for each copy, and paste filter 1 in the first and filter 2 in the second.
13. Use "Show Feature Count" on both copies. The numbers must be those of the snippet.
14. Follow "How to check".
15. If the map is still slow, export the first copy to a new GeoPackage and draw that one.

**When the data change.** The filters have the numbers of some records, so they are right only for this file as it is now. After an edit, run the snippet again and change both filters.
For a new file, close QGIS before you replace the old one, and keep the same names for the file, the table and the fields. Then open the project and repeat the steps from 4, with the copies that you have.

## Snippet

It reads one layer that is open in QGIS. It writes nothing and deletes nothing. It uses the network only if the file is on a server.
It needs QGIS 3 or 4, with no plugin, and a layer in a GeoPackage.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
import re
from collections import Counter, defaultdict
from qgis.core import QgsDistanceArea, QgsProject, QgsProviderRegistry, QgsVectorLayer

LAYER = "my points"  # change this: the name of the layer
KEYS = ["city", "street", "house_number"]  # change these: the fields that together name one address
MAY_BE_EMPTY = ["house_number"]  # change these: the ones that can be empty in a good address. It can be []
EMPTY_WORDS = {}  # the words that mean "no value", for each field. For example {"house_number": ["-", "99"]}
LARGEST = ""  # a field with numbers: the record with the largest one is shown. With "" it is the first of the file
FAR = 500  # metres: a point that is farther than this from the shown one is shown too
SHOW = 5  # how many cases to show in each line
SPACES = " \t\n\r\u00a0"
SUSPECT = {"0", "99", "999", "9999", "null", "none", "n/a", "na", "nd", "n.d.", "sn", "s/n", "snc", "unknown"}

def get_layer():
    layers = QgsProject.instance().mapLayersByName(LAYER)
    if len(layers) != 1 or not isinstance(layers[0], QgsVectorLayer) or not layers[0].isValid():
        raise ValueError(f"{len(layers)} layers with the name '{LAYER}'. There must be one, and QGIS must find its file and its table.")
    layer = layers[0]
    if layer.storageType() != "GPKG" or not layer.primaryKeyAttributes():
        raise ValueError(f"'{LAYER}' is not a table of a GeoPackage. Export it to a new GeoPackage first.")
    if layer.subsetString() or layer.isEditable():
        raise ValueError(f"'{LAYER}' has a filter or is in edit mode. Remove the filter, and save or stop the edits.")
    if not layer.crs().isValid():
        raise ValueError(f"'{LAYER}' has no CRS, so nobody can measure it. Set the right one first.")
    saved = layer.dataProvider().fields()  # without virtual and joined fields: the filter cannot use them
    lost = [key for key in KEYS + [LARGEST] * bool(LARGEST) if saved.indexOf(key) < 0]
    if lost:
        raise ValueError(f"The file of '{LAYER}' does not have these fields: {lost}")
    if LARGEST and not saved.field(LARGEST).isNumeric():
        raise ValueError(f"'{LARGEST}' is not a field with numbers.")
    if not set(MAY_BE_EMPTY) < set(KEYS) or not set(EMPTY_WORDS) <= set(KEYS):
        raise ValueError("MAY_BE_EMPTY and EMPTY_WORDS can have only fields of KEYS, and MAY_BE_EMPTY not all of them.")
    return layer

def is_null(value):  # the text "NULL" is not an empty value
    return value is None or not isinstance(value, str) and str(value) == "NULL"

def clean(key, value):
    text = "" if is_null(value) else str(value).strip(SPACES)
    return "" if text in map(str, EMPTY_WORDS.get(key, [])) else text

def quoted(name):
    return '"' + name.replace('"', '""') + '"'

def in_sql(key):  # the same as clean(), for the filter
    text = f"trim(coalesce({quoted(key)}, ''), char(32, 9, 10, 13, 160))"
    for word in map(str, EMPTY_WORDS.get(key, [])):
        text = "coalesce(nullif({}, '{}'), '')".format(text, word.replace("'", "''"))
    return text

def plain(text):  # without capital letters, spaces and signs, but 1-3 is not 13
    return re.sub(r"[^\w#]|_", "", re.sub(r"(?<=\d)[\W_]+(?=\d)", "#", text.casefold()))

def show(label, items):
    print(f"{label}: {len(items)}{': ' if items else ''}{'; '.join(items[:SHOW])}{'; ...' if len(items) > SHOW else ''}")

layer = get_layer()
ruler = QgsDistanceArea()
ruler.setSourceCrs(layer.crs(), QgsProject.instance().transformContext())
ruler.setEllipsoid(layer.crs().ellipsoidAcronym())
needed = [key for key in KEYS if key not in MAY_BE_EMPTY]
groups, always, words = defaultdict(list), 0, Counter()
for feature in layer.getFeatures():
    address = tuple(clean(key, feature[key]) for key in KEYS)
    words.update((key, text) for key, text in zip(KEYS, address) if text and (text.casefold() in SUSPECT or not plain(text)))
    if any(text == "" for key, text in zip(KEYS, address) if key in needed):
        always += 1
    else:
        shape, size = feature.geometry(), feature[LARGEST] if LARGEST else 0
        order = (is_null(size), 0 if is_null(size) else -size, feature.id())
        groups[address].append((order, None if shape.isEmpty() else shape.boundingBox().center()))

far, more, hidden, similar, places = [], [], [], defaultdict(list), defaultdict(set)
for address, records in groups.items():
    name = ", ".join(address)
    records.sort(key=lambda record: record[0])
    shown = [records[0][1]] if records[0][1] is not None else []  # the filter shows this record
    for order, point in records[1:]:
        near = min((ruler.measureLine(other, point) for other in shown), default=float("nan")) if point is not None else 0
        if near <= FAR:
            hidden.append((near, name))
        else:  # also if a position is missing or wrong
            more.append(order[2])
            shown.append(point)
            far.append((near if near < float("inf") else float("inf"), name))
    for point in shown:
        places[round(point.x(), 6), round(point.y(), 6)].add(name)
    similar[tuple(map(plain, address))].append(name)

expected = always + len(groups) + len(more)
total = expected + len(hidden)
print(f"{LAYER}: {total} records, {len(groups)} different addresses")
show('WORDS that can mean "no value"', [f"{key} {text} ({n})" for (key, text), n in words.most_common()])
print(f"ALWAYS SHOWN, because {' or '.join(needed)} is empty: {always}{'. They are many: read step 6' if always > total / 10 else ''}")
show(f"FAR, shown because the point with the same address is more than {FAR} m away", [f"{name} ({metres:.0f} m)" for metres, name in sorted(far, reverse=True)])
show("HIDDEN, the farthest from the shown point first", [f"{name} ({metres:.0f} m)" for metres, name in sorted(hidden, reverse=True)])
show("SIMILAR, different only for capital letters, spaces or signs", [" = ".join(names) for names in similar.values() if len(names) > 1])
show("SAME POINT, more addresses in one position", [" = ".join(sorted(names)) for names in places.values() if len(names) > 1])

fid = quoted(layer.fields()[layer.primaryKeyAttributes()[0]].name())
table = QgsProviderRegistry.instance().decodeUri("ogr", layer.source()).get("layerName") or layer.dataProvider().subLayers()[0].split("!!::!!")[1]
same = ", ".join(map(in_sql, KEYS))
first = f"SELECT min({fid}) FROM {quoted(table)} GROUP BY {same}"
if LARGEST:
    first = f"SELECT one FROM (SELECT {fid} AS one, row_number() OVER (PARTITION BY {same} ORDER BY {quoted(LARGEST)} DESC, {fid}) AS place FROM {quoted(table)}) WHERE place = 1"
rule = " OR ".join(f"{in_sql(key)} = ''" for key in needed) + f" OR {fid} IN ({first})"
if more:
    rule += f" OR {fid} IN ({', '.join(map(str, sorted(more)))})"
trial = QgsVectorLayer(layer.source(), "trial", "ogr")
count = sum(1 for _ in trial.getFeatures()) if trial.setSubsetString(rule) else "no"  # featureCount() can be an estimate
if count == expected:
    print(f"\nFILTER 1, for the copy with one point for each address: {expected} records\n{rule}")
    print(f"\nFILTER 2, for the copy with the hidden records: {len(hidden)} records\nNOT ({rule})")
else:
    print(f"\nDo not use a filter: it gives {count} records and not {expected}.")
```

## What can go wrong

- **"inf m" in FAR.** The position of one of the two points is missing or wrong, so nobody can measure the distance. Both are shown.
- **Two places nearer than `FAR` have the same address.** One of them is hidden. Only HIDDEN and the copy with the hidden records show it.
- **A village without street names.** All its records are shown. The play does not find the repeated ones there.
- **SIMILAR is only a help.** It does not find `Main St` and `Main Street`, or a second name of the city.
- **The words in `EMPTY_WORDS` must be written as the snippet prints them.** `n/a` is not `N/A`.
- **The hidden records are missing in other places too.** A filter works also on the table, the statistics, the joins and the exports of that copy. Use the original layer for them.
- **"does not have these fields" for a field that you see.** It is a virtual field or it comes from a join, and the filter cannot use it. Export the layer to a new GeoPackage.
- **"has a filter or is in edit mode".** The filter of the snippet looks at the whole table, so it cannot be added to another filter.
- **The snippet takes minutes.** For some million records about one minute is normal. If the layer is small, the fields in `KEYS` are too few.
- **The map is slow with millions of points.** QGIS runs the filter again each time it draws. Follow step 15.
- **A script counts too many records.** For more than 100,000 records `featureCount()` can ignore the filter. "Show Feature Count" was right in our test.
- **An expression in the style does a similar job, but slowly.** It looks for the first record again for each point. See the times in "Tested with".

## How to check

Do this without the snippet, with the tool "Delete duplicates by attribute" of the Processing Toolbox. It makes a new layer, and it does not change yours.

1. Run it on the original layer, with the fields of `KEYS`. Count the records of the result.
2. Run it on the copy with one point for each address, with the same fields. Count again.
3. Repeat both with one more field that is not in `KEYS`, for example the postal code.
4. If the two numbers of step 3 are different, some places are hidden. Look at the copy with the hidden records, and decide if they are other places.
5. Look at five hidden records in different cities. Compare the address of each one with the shown point next to it.

**Expected result:** the two numbers of steps 1 and 2 are equal, and you can explain each difference of step 4.
**Failed check:** the copy has fewer addresses. The filter is not the right one for this file: go back to step 4 of the play. If the difference of step 4 is another city or another street, add that field to `KEYS`.

In our test on Poland, without the city in `KEYS`, step 3 with the city gave 1,286 and 1,283. Three places were hidden by mistake.
A space at the end of a text, or a word in `EMPTY_WORDS`, can make a small difference in steps 1 and 2.

## Tested with

The snippet ran on 44 cases in both versions of QGIS, with the same answers. For example: strange names of tables and fields, records without a position, wrong coordinates, empty values of different kinds, and a new file in the place of the old one.
Two separate readers, agents that did not know the play, tried it one after the other. They found 15 and 12 defects. The first draft could still hide a real place. This version corrects what they found, and no reader has tried it again.

| Points | Expression in the style | Filter 1 | Export of step 15 |
|---|---|---|---|
| 3,898, France | about 30 s | 0.1 s | not needed |
| 300,000, invented | not tried | 1.4 s | 0.3 s |
| 3,000,000, invented | not tried | 40 s | 4 s |

These are the times to draw the whole layer once.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, on Windows 11. The times are of 3.44.10
- Data: the hospitals and health services of France and Poland, from [Eurostat, GISCO](../geodata/europe/eurostat-healthcare-services.md), and small tables that we invented
- Date: 2026-12-26
- Extracts of the tests, with the ones that failed: [how we tested](../trials/one-point-for-each-address-and-some-addresses-disappear.md)
- Not tested: Linux and macOS, a file on a server, lines, and the speed with `LARGEST`. The snippet and the steps ran in the Python of QGIS, not in its windows. The names of tools and menus were not checked there
