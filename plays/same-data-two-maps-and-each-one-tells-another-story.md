---
title: "Same data, two maps, and each one tells another story"
description: "See how many places change color when the groups are made in another way, choose limits that mean something, and write them on the map."
slug: same-data-two-maps-and-each-one-tells-another-story
version: 2
---

# Same data, two maps, and each one tells another story

## Problem

You color the towns by density and press "Classify". The map says that one town in five is crowded.
A colleague makes it from the same table, and it says that only two towns are.
The program has put the values in groups, one for each color. There are several ways to do it, and the way decides what people see.

## When you need it

- You color areas or points by a number: density, income, prices, percentages, risk.
- A few values are much higher than the others.
- Someone will compare your map with another one, of another place or another year.
- You are about to use the groups that the program proposes.

You do not need it for a map of categories, for example land use.
It does not tell you which map is the best one. It tells you how much of the story comes from the groups.

## Steps

1. Look at the number. For areas it must be a rate, for example people per km² or a percentage. With a total, large areas have the darkest color only because they are large.
2. Color the layer as you do every day: "Layer Styling", "Graduated", choose the field, press "Classify".
   QGIS calls the groups "classes". It proposes "Equal Count (Quantile)" with 5 classes.
3. Write the name of the layer in the snippet, and run it. Read three things:
   - **your groups**: from which value to which value each color goes, and how many places have it
   - **in another way**: how many places change color if the same number of groups is made in another way
   - **limits**: the two places that are nearest to each limit. If they are almost the same, only the limit makes them look different.
4. Does a law or a plan give a limit? Go to step 5. Will people compare this map with another one? Go to step 6.
   In the other cases, look at the line with the most places that change color. You decide how many are too many. For a general picture, one place in ten can be fine. For a list of places, even one matters.
   If they are few, your map says the same with all the three ways: go to step 7. If not, go to step 5.
5. Choose the way from what the reader must see:

   | The reader must see | Use | What to write on the map |
   |---|---|---|
   | which places are over a limit of a law, a plan or a standard | your own limits, and one of them is the limit of the law | where the limit comes from |
   | what grows and what falls | your own limits, and one of them is 0. Use two colors that start from it | "The colors change at zero" |
   | who is among the first and who is among the last | "Equal Count (Quantile)", if the counts are similar | "Each color has about the same number of towns" |
   | how large the differences are | "Equal Interval", if no color takes almost all the places | "Each color covers the same range" |
   | which places are similar | "Natural Breaks (Jenks)" | "Each color puts together similar values" |

   Limits that you choose are often the best ones: round numbers that a person can remember.
   - Write them in `MINE` and run the snippet again. See how many places are in each group.
   - In "Layer Styling", set "Classes" to one more than your limits. Then double-click the values of each class, and write the new ones.
   - Start the first class well below the lowest value, and end the last one well above the highest, for example 0 and 3,000. QGIS rounds what you see in that window, and the highest place can lose its color.
   - A place that is exactly on a limit goes in the lower group. If the law says "more than 500", write 500. If it says "500 or more", write a number just below, with one decimal more than your data: 499.9 for whole numbers, 499.999 for data with two decimals.
   - Run the snippet again. "Your groups" must have the counts of your limits.
6. For two maps, use one list of limits. Color the two layers by a field with the same name.
   - Write the second layer in `OTHER` and run the snippet. Its last line says where the first group must start and where the last one must end.
   - Choose limits that are good for the two maps, as in step 5, and put them in the first layer. If one map has much higher values, a list made for the other one gives it only one color.
   - Right-click the first layer, "Styles", "Copy Style", "Symbology". With all the categories you copy the labels too. Then use "Paste Style" on the second one.
   - Do not press "Classify" again, because it makes new limits. Run the snippet again: limits and colors must be the same, and no place must be outside.
7. Write the way in one line under the legend, and leave the numbers of the limits in the legend. For example:

   ```text
   People per km², 2021. We chose the limits: 100, 200, 500 and 1,000.
   11 of the 330 towns have the darkest color.
   ```

8. Follow "How to check".

Do you know some Python? There is an [exercise](https://www.kaggle.com/code/pjhooker/one-table-three-maps-which-towns-change-color) with the same 330 towns. It counts how many change color when the groups are made in another way, and looks for the cause. You do not need it to use the play.
It is on Kaggle, a site for data and code. You can read it without an account.

## Snippet

It reads the colors of a layer that is open in QGIS. It writes nothing, deletes nothing and does not change your map. It uses the network only if a layer is on a server.
It needs a recent QGIS, with no plugin: we ran it in 3.44 and in 4.2.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console. With 50,000 places it needs about one second, with 200,000 about ten.

```python
from math import ceil, floor, isclose, isfinite, log10
from qgis.core import QgsApplication, QgsExpression, QgsExpressionContext, QgsExpressionContextUtils, QgsGraduatedSymbolRenderer, QgsProject, QgsVectorLayer

LAYER = "towns"  # change this: a layer that has graduated colors
MINE = []  # your own limits between the groups, for example [100, 200, 500, 1000]. Empty: none
OTHER = ""  # the second map, if people will compare the two. Empty: none
WAYS = ["Quantile", "Jenks", "EqualInterval"]  # the ways of QGIS to compare

def layer_of(name):
    found = QgsProject.instance().mapLayersByName(name)
    if len(found) != 1 or not isinstance(found[0], QgsVectorLayer) or not found[0].isValid():
        raise ValueError(f"There must be one vector layer with the name '{name}'. Layers with this name: {len(found)}.")
    if not isinstance(found[0].renderer(), QgsGraduatedSymbolRenderer) or not found[0].renderer().ranges():
        raise ValueError(f"'{name}' has no graduated colors. In \"Layer Styling\" choose \"Graduated\", then a field, and press \"Classify\".")
    if found[0].subsetString():
        print(f"NOTE: '{name}' has a filter, and only these records count: {found[0].subsetString()}")
    return found[0]

def values_of(layer):  # the numbers that give the colors, how many places have no value, and how many have one that is not a number
    text = layer.renderer().classAttribute()
    test, context = QgsExpression(text), QgsExpressionContext(QgsExpressionContextUtils.globalProjectLayerScopes(layer))
    if layer.fields().lookupField(text) >= 0:
        test = QgsExpression(QgsExpression.quotedColumnRef(text))
    lost = [field for field in test.referencedColumns() if field != "*" and layer.fields().lookupField(field) < 0]
    if layer.fields().lookupField(text) >= 0 and not layer.fields()[layer.fields().lookupField(text)].isNumeric():
        print(f"CAREFUL: '{text}' is a text. QGIS counts a word as 0. Make a field with numbers first, with \"Refactor fields\"")
    if lost:
        raise ValueError(f"The colors of '{layer.name()}' use the field '{lost[0]}', and the layer does not have it. Choose its field in \"Layer Styling\", and do not press \"Classify\".")
    test.prepare(context)
    values, empty, strange = [], 0, 0
    for feature in layer.getFeatures():
        context.setFeature(feature)
        try:
            value = float(test.evaluate(context))
        except (TypeError, ValueError):
            empty += 1
            continue
        if isfinite(value):
            values.append(value)
        else:
            strange += 1
    if not values:
        raise ValueError(f"No record of '{layer.name()}' has a number for its color.")
    return values, empty, strange

def groups_of(renderer):  # each group in the order of the list of QGIS: its place from low to high, its two limits, and if it is on
    order = sorted(range(len(renderer.ranges())), key=lambda n: (renderer.ranges()[n].lowerValue(), renderer.ranges()[n].upperValue()))
    return [(order.index(n), one.lowerValue(), one.upperValue(), one.renderState()) for n, one in enumerate(renderer.ranges())]

def group(value, groups):  # the first group of the list that has the value, as in QGIS. None: no color
    for n, low, high, on in groups:
        if low - 1e-15 <= value <= high + 1e-15:
            return n if on else None
    return None

def short(value):
    return f"{value:.0f}" if abs(value) >= 1e7 else f"{value:.7g}"

def around(low, high):  # two round numbers, one below and one above all the values. QGIS rounds the limits that you type
    step = 10.0 ** (floor(log10(high - low)) - 1) if high > low else 1
    first = (floor(low / step) - 1) * step
    return f"{short(max(first, 0) if low >= 0 else first)} or lower, and the last one must end at {short((ceil(high / step) + 1) * step)} or higher"

def counts(colors, groups):
    return [colors.count(n) for n in range(len(groups))]

if not isinstance(MINE, (list, tuple)):
    raise ValueError("Write MINE as a list, for example [500].")
layer = layer_of(LAYER)
values, empty, strange = values_of(layer)
mine = groups_of(layer.renderer())
color = [group(value, mine) for value in values]
print(f"'{LAYER}': {len(values)} places with a number, colored by {layer.renderer().classAttribute()}, in {len(mine)} groups\n\nYour groups:")
for n, low, high, on in sorted(mine):
    here = [value for value, one in zip(values, color) if one == n]
    print(f"    {short(low)} to {short(high)}: {len(here)} places" + (f", from {short(min(here))} to {short(max(here))}" if here else "") + ("" if on else ". This group is turned off"))
if empty or strange:
    print(f"    CAREFUL: {empty + strange} places have no color: {empty} without a value, {strange} with a value that is not a number. Say it in the legend")
if None in color:
    print(f"    CAREFUL: {color.count(None)} places have no color, because they are outside the groups or in a group that is off. The first group must start at {around(min(values), max(values))}")
if not all(color.count(n) for n, _, _, on in mine if on):
    print("    CAREFUL: some colors have no place. Use fewer classes, or your own limits")
if max(counts(color, mine)) > 0.8 * len(values):
    print(f"    CAREFUL: one color has {max(counts(color, mine))} of {len(values)} places, so the map shows almost only that color")
if empty and layer.renderer().classificationMethod().id() not in ("EqualInterval", "Pretty", "Fixed"):
    print(f"    NOTE: when you press \"Classify\" with Equal Count, Natural Breaks or Standard Deviation, QGIS counts the {empty} empty values as 0, and the limits are wrong. Set a filter without them, press \"Classify\", then take the filter away")
if strange:
    print("    NOTE: with a value that is not a number, for example infinite, QGIS can close when you choose Natural Breaks. Correct the value first")

def compare(name, groups):
    new = [group(value, groups) for value in values]
    text = f"    {name}: {', '.join(map(str, counts(new, groups)))} places"
    if len(groups) != len(mine):
        print(f"{text}. These are {len(groups)} groups, and your map has {len(mine)}. To compare the colors, set \"Classes\" to {len(groups)} and run again")
        return color
    moved = [abs(a - b) for a, b in zip(color, new) if a is not None and b is not None]
    print(f"{text}. {sum(m > 0 for m in moved)} change color, {sum(m > 1 for m in moved)} by two colors or more")
    return new

print("\nIn another way, with the same number of groups:")
registry, always = QgsApplication.classificationMethodRegistry(), [True] * len(values)
for way in WAYS:
    if way not in registry.methodNames().values():
        raise ValueError(f"QGIS has no way '{way}'. Write one of these: {', '.join(registry.methodNames().values())}.")
    made = registry.method(way).classes(values, len(mine))
    new = compare(registry.method(way).name(), [(n, one.lowerBound(), one.upperBound(), True) for n, one in enumerate(made)])
    always = [ok and a == b for ok, a, b in zip(always, color, new)]
print(f"    {sum(always)} of {len(values)} places keep their color in all these ways")
if MINE:
    steps = [min(values)] + sorted(MINE) + [max(values)]
    compare(f"your limits {sorted(MINE)}", [(n, low, high, True) for n, (low, high) in enumerate(zip(steps, steps[1:]))])

print("\nLimits, with the nearest place on each side:")
for limit in sorted({high for _, _, high, _ in mine})[:-1]:
    low, high = [v for v in values if v <= limit], [v for v in values if v > limit]
    if low and high:
        print(f"    {short(limit)}: {short(max(low))} | {short(min(high))}")

if OTHER:
    second = layer_of(OTHER)
    more, no_value, not_number = values_of(second)
    theirs = groups_of(second.renderer())
    pairs = [(a, b) for one, two in zip(sorted(mine), sorted(theirs)) for a, b in zip(one[1:3], two[1:3])]
    size = lambda symbol: symbol.size() if hasattr(symbol, "size") else symbol.width() if hasattr(symbol, "width") else 0
    looks = [[(one.symbol().dump(), one.symbol().opacity(), size(one.symbol())) for one in sorted(which.renderer().ranges(), key=lambda one: (one.lowerValue(), one.upperValue()))] for which in (layer, second)]
    its = [group(value, theirs) for value in more]
    print(f"\nThe second map, '{OTHER}', colored by {second.renderer().classAttribute()}:")
    print(f"    limits: {'the same' if len(mine) == len(theirs) and all(isclose(a, b, rel_tol=1e-9, abs_tol=1e-12) for a, b in pairs) else 'NOT the same'}, colors: {'the same' if looks[0] == looks[1] else 'NOT the same'}")
    print(f"    places in each group: {', '.join(map(str, counts(its, theirs)))}")
    print(f"    {its.count(None) + no_value + not_number} places have no color: {no_value} without a value, {not_number} with a value that is not a number, {its.count(None)} outside the groups or in a group that is off")
    if max(counts(its, theirs)) > 0.8 * len(more):
        print(f"    CAREFUL: one color has {max(counts(its, theirs))} of {len(more)} places. Choose limits that are good for the two maps")
    print(f"    For the two maps, the first group must start at {around(min(values + more), max(values + more))}")
```

In the example, 330 towns are colored by `density`, the people per km², and `MINE` has the limits `[100, 200, 500, 1000]`. It prints this, after the five groups:

```text
In another way, with the same number of groups:
    Equal Count (Quantile): 66, 66, 66, 66, 66 places. 0 change color, 0 by two colors or more
    Natural Breaks (Jenks): 175, 114, 29, 8, 4 places. 260 change color, 163 by two colors or more
    Equal Interval: 303, 20, 3, 2, 2 places. 262 change color, 194 by two colors or more
    68 of 330 places keep their color in all these ways
    your limits [100, 200, 500, 1000]: 131, 81, 83, 24, 11 places. 252 change color, 45 by two colors or more
```

- The places are counted from the group with the lowest values to the one with the highest.
- "Change color" compares each way with your map. The line of your way has 0.

## What can go wrong

- **"has no graduated colors".** The layer has one color, or colors by category. Do step 2 first.
- **Empty values change the groups.** With "Equal Count", "Natural Breaks" and "Standard Deviation", QGIS counts an empty value as 0 when it makes the groups, and gives no warning. The places have no color, but the limits are wrong. The snippet writes a NOTE when your layer uses one of these ways and has empty values.
- **"a value that is not a number".** A division by zero can write an infinite value in a file. With 3.44 and 4.2, QGIS closed when we chose "Natural Breaks" on such a layer. The snippet leaves these values out.
- **"almost only that color".** A few values are very high, and "Equal Interval" gives the other colors to them. Use your own limits.
- **The first group starts at -9999, or at another strange number.** Someone wrote "no data" as a number. Set a filter without it and press "Classify" again.
- **"some colors have no place".** Many places have the same value, often zero. Give the zero its own group with your own limits, for example `MINE = [0, 5, 10]`.
- **The legend shows "0 - 0".** The values are very small. Write a larger number in "Precision", in "Layer Styling".
- **You need more groups.** With more than seven, people cannot find a color in the legend.
- **A new edition of the data.** The limits stay the same if you do not press "Classify", and this is good for a comparison. But a value above the last limit has no color. Run the snippet again.
- **A place is exactly on a limit.** In the legend "100 - 200" and "200 - 500" both show 200. The place has the color of the first class in the list, so of the lower one if the list goes from low to high.
- **"the layer does not have it".** You pasted the style on a layer with another field name. Choose its field, and do not press "Classify".
- **A colleague has other limits with "Natural Breaks".** Programs do not all calculate them in the same way: with our own code, one town of 330 was in another group. Send the limits, not the name of the way.
- **Few places change color, but the map is wrong.** The snippet looks only at the groups. It does not see a wrong field, a total in place of a rate, or colors that depend on the data.

## How to check

Do not use the snippet. Work on a copy: right-click the layer and choose "Duplicate Layer".

1. Without the snippet you can count the places of each color, but not all the places that change it.
   Right-click each of the two layers and choose "Show Feature Count". The numbers next to the colors must be the ones of "Your groups".
2. In "Layer Styling" of the copy, change the mode to "Equal Interval" and press "Classify". The numbers must be the ones of that line of the snippet.
3. Count the places that have the darkest color in your map and the lightest one in the copy. They are above the last limit of your map, and not above the first limit of the copy. Run "Select by Expression", for example:

   ```text
   "density" > 285.6 and "density" <= 553
   ```

   In the example they are 39.
4. Give the map to a person who does not know the data, and ask: "What does the darkest color mean?" The answer must be the line under the legend.

**Expected result:** the numbers are the same, and the person says what you want to say.
**Failed check:** a number is different. Look for a filter, for empty values, and for a class that is turned off.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with their Python. We did not follow the menus of the windows by hand.
- Data: the 330 towns of Emilia-Romagna, 2021. We joined the census areas of [ISTAT](https://www.istat.it/notizia/basi-territoriali-e-variabili-censuarie/), CC BY 4.0, and divided the people by the land. It is an example of a map, not a study of the towns.
- Invented points: many zeros, equal values, one very large value, empty values, "no data" as a number, values below and above zero, and 12,000 places.
- Not tested: Linux and macOS, and step 4 of the check with a real person.
- Date: 2026-12-29
- Extracts of the tests, with the ones that failed: [how we tested](../trials/same-data-two-maps-and-each-one-tells-another-story.md)
