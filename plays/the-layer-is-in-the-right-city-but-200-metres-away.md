---
title: "The layer is in the right city, but 200 metres away"
description: "Find the CRS that a layer really has with three measured points, correct its label, and check what is left."
slug: the-layer-is-in-the-right-city-but-200-metres-away
version: 2
---

# The layer is in the right city, but 200 metres away

## Problem

You add a layer to a map. It opens without an error, but every building is a few streets away from its place.
The distance and the direction are the same everywhere.
Often the shapes are right and the label is wrong: the coordinates belong to an old CRS (coordinate reference system), and the file says a newer one.
If you move the layer by hand, or if you reproject it, the error stays and becomes harder to find.

## When you need it

- A layer is some tens or hundreds of metres from the background map, always in the same direction.
- A file came without its CRS, and someone chose one from the list.
- You received a layer from an old project or from a drawing.

You do not need it if the layer is in another country or in the sea. There the numbers often show the error: degrees read as metres, or another zone.

## Steps

1. Keep the original file as it is, and work on a copy.
2. Read the CRS of the layer in its properties. This is the label. If the layer has none, use the CRS of the project as the label.
3. Add a background map that you trust, for example OpenStreetMap.
4. Give the project the same CRS as the label. Now the coordinates in the status bar are the numbers of the layer.
5. Find a corner of a building that you recognize both in the layer and on the map. Zoom in until you see the corner well. Write the coordinates of the two points, first the layer and then the map.
6. Do it for three buildings at the edges of the layer, as far from each other as you can, and not on one line. In a large layer, take five or six.
7. Write the label and the pairs in the snippet and run it. It tests the CRS that are used in that place, and shows the ones that bring the layer on the map.
8. If a line says STOP or CAREFUL, or if the answer is "none", go to "What can go wrong". Do not change the label yet.
9. Choose a CRS from the list with the documents of the data: the year, the country, the program that made it. If they say nothing, ask who made the layer.
10. Give this CRS to the layer with "Set layer CRS". It changes the label only in the project, not in the file. Do not use "Reproject layer" here: it keeps the error.
11. Follow "How to check" with a building that you have not used.
12. Export the layer to a new file, in the CRS that you need. Only this file has the right label.
13. Write in the notes of the new file which CRS you found, how, and how many metres are left.

This play finds one wrong label for a whole layer. It does not correct a layer that is turned or stretched, or a layer that someone has moved by hand.

Do you want to try it first? There is an [exercise](https://huggingface.co/datasets/pjhooker/the-layer-is-in-the-right-city-but-200-metres-away) with five layers of the same buildings in Madrid. You find which ones are in the wrong place, which ones another CRS can correct, and then you read the answers. You do not need it to use the play.
It is on Hugging Face, a site for data and models. You can download it without an account.

## Snippet

It reads only the numbers that you write in it. It does not open your layer, writes nothing and deletes nothing.
It needs the Python of QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.

```python
from itertools import combinations
from math import hypot
from osgeo import osr

LABEL = "EPSG:32632"  # change this: the CRS that the layer says it has, or the CRS of the project if it says none
PAIRS = [  # change these: a point in the layer, then the same point on the map, both in the CRS above
    ((514229, 5034238), (514146, 5034039)),
    ((515811, 5034542), (515727, 5034343)),
    ((515050, 5035790), (514967, 5035592)),
]
LIMIT = 25  # metres: a CRS that leaves a point farther than this is not shown

def crs(text):
    found = osr.SpatialReference()
    found.SetFromUserInput(text)
    found.SetAxisMappingStrategy(osr.OAMS_TRADITIONAL_GIS_ORDER)  # first east, then north
    return found

def move(points, source, target):
    options = osr.CoordinateTransformationOptions()
    options.SetBallparkAllowed(False)  # no guess when the formula between two CRS is not known
    return [point[:2] for point in osr.CoordinateTransformation(source, target, options).TransformPoints(points)]

def is_used_near(info, lon, lat, margin):  # margin: degrees outside the official area of the CRS
    width = (info.east_lon_degree - info.west_lon_degree) % 360 or 360
    inside = (lon - info.west_lon_degree + margin) % 360 <= width + 2 * margin
    return inside and info.south_lat_degree - margin <= lat <= info.north_lat_degree + margin

def height(points):  # of the best triangle: it is small if the points are near each other, or on one line
    triangles = []
    for (a, b), (c, d), (e, f) in combinations(points, 3):
        longest = max(hypot(a - c, b - d), hypot(c - e, d - f), hypot(e - a, f - b))
        triangles.append(abs((c - a) * (f - b) - (e - a) * (d - b)) / longest if longest else 0)
    return max(triangles)

numbers = [value for pair in PAIRS for point in pair for value in point]
if len(PAIRS) < 3 or len(numbers) != 4 * len(PAIRS) or any(len(point) != 2 for pair in PAIRS for point in pair):
    raise ValueError("Write at least three pairs. Each point has two numbers, with a dot and not a comma for the decimals.")
in_layer, on_map = zip(*PAIRS)
results, no_formula = {}, []

with osr.ExceptionMgr():
    try:
        label = crs(LABEL)
    except RuntimeError:
        raise ValueError(f"LABEL is '{LABEL}'. Write it as EPSG:32632.") from None
    degrees = crs("EPSG:4326")
    places = move(on_map, label, degrees)
    lon, lat = places[0]
    metres = crs(f"+proj=aeqd +lat_0={lat} +lon_0={lon} +datum=WGS84 +units=m")  # a flat grid around the first point
    truth = move(places, degrees, metres)

    def test(code, name, system):  # where each point would be, seen from its place on the map, if the layer had this CRS
        try:
            there = move(move(in_layer, system, degrees), degrees, metres)
        except RuntimeError as error:  # this CRS cannot hold these numbers, or has no formula
            if "domain" not in str(error) and "Invalid" not in str(error):
                no_formula.append(f"{code} {name}")
            return
        left = [(x - a, y - b) for (x, y), (a, b) in zip(there, truth)]
        far = [hypot(*step) for step in left]
        if max(far) < 1e9:  # a number without end is an answer too, when the CRS cannot hold the point
            disagree = max(hypot(a - c, b - d) for (a, b), (c, d) in combinations(left, 2))
            results[code] = max(far), disagree, far, name

    own = f"{label.GetAuthorityName(None)}:{label.GetAuthorityCode(None)}"
    test(own, label.GetName(), label)
    kinds = (osr.OSR_CRS_TYPE_PROJECTED, osr.OSR_CRS_TYPE_GEOGRAPHIC_2D)
    current = [info for info in osr.GetCRSInfoListFromDatabase("EPSG") if info.type in kinds and not info.deprecated and info.bbox_valid]
    tested = {own}
    for margin in (0, 6):  # first the CRS that are used there, then the ones of the next zones and countries
        for info in current:
            code = f"EPSG:{info.code}"
            if code not in tested and is_used_near(info, lon, lat, margin):
                tested.add(code)
                test(code, info.name, crs(code))
        order = sorted(results, key=lambda code: (round(results[code][0]), code != own, results[code][0]))
        good = [code for code in order if results[code][0] <= LIMIT]
        if good:
            break

print(f"The first point is at latitude {lat:.3f}, longitude {lon:.3f}. Tested {len(tested)} CRS that are used there or near.")
if own in results:
    print(f"With its label, {own}, the layer is {results[own][0]:.0f} metres from the map.")
if no_formula:
    print(f"Not tested, because this computer has no formula for them: {len(no_formula)}: {', '.join(no_formula[:5])}")
print(f"CRS that bring the layer within {LIMIT} metres: {len(good) or 'none'}")
for code in good:
    far, disagree, _, name = results[code]
    print(f"{far:.1f} m, points disagree by {disagree:.1f} m: {code} {name}{' <- the label' if code == own else ''}")
if order and results[order[0]][0] < 1000:
    far, disagree, each, name = results[order[0]]
    print(f"The nearest is {order[0]} {name}. Pair by pair it leaves {', '.join(f'{d:.1f}' for d in each)} metres.")
    if disagree > 10:
        print("STOP: the points disagree. One pair is wrong, or the layer is turned, stretched or wrong only in a part. A new label does not correct that.")
    elif disagree > 3:
        print(f"CAREFUL: the points disagree by {disagree:.1f} m. If you took them with more precision than that, the layer is turned or stretched.")
    if own in good and results[own][0] < far + 5 and disagree <= 10:
        print("The label is one of the nearest. Keep it, if the documents of the data do not say another CRS.")
if height(truth) < 250:
    print("CAREFUL: the points are near each other, or almost on one line. They cannot show if the layer is turned or stretched.")
```

## What can go wrong

- **STOP: the points disagree.** Look at the metres of each pair. If one is very different, check that its two points are the same corner. If the pairs are right, the layer is turned or stretched, for example a drawing, or only a part of it is wrong. Ask for the original.
- **CAREFUL: the points disagree by some metres.** It can be your click, or a layer that is turned a little. Take points at the edges of the layer. A layer turned by 0.6 degrees showed only 6 metres between points 600 metres apart, but the error is 52 metres at 5 kilometres.
- **CAREFUL: the points are near each other.** If the layer is that small, you cannot do more. Say it in the notes.
- **None.** Look at the latitude and longitude in the first line. If they are wrong, you wrote the north before the east, or the project had another CRS. If they are right, you may have written the map before the layer. If not, the layer has a local grid, or someone has moved it by hand: a distance in round numbers, such as 100 metres, is a sign.
- **Someone has moved a right layer by hand.** If the move is similar to the one between two CRS, the snippet shows a CRS that is false. No measure can see it. Ask who worked on the layer.
- **Not tested.** For some old CRS there is no public formula, so the snippet cannot measure them. If the documents name one of them, ask the mapping office of that country.
- **More than one CRS in the list.** Often they are the same place with another name, such as WGS 84 and ETRS89. A name with `(N-E)` only writes the north first. If two are different, only the documents can tell you which is right. If the label is in degrees the list can be long, because WGS 84 has many versions.
- **WGS 72 is in the list, sometimes first.** It is an old CRS of satellites, about 13 to 23 metres from WGS 84. A map that is some metres off can put it first. It is rare: choose it only if a document says so.
- **Some metres are left.** There is more than one formula between an old CRS and a new one. For ED50 in Milan they differ by up to 10 metres, and QGIS chooses one for you. If your work needs more precision, choose the formula in the transformations of the project, with the documents of the mapping office. Write its name in the notes.
- **The label says US feet and the data are in international feet, or the opposite.** The two units are almost equal, so a few metres are left and the snippet can say "Keep it". Read the unit in the documents.
- **You used "Reproject layer".** The numbers have changed, and the layer is still in the wrong place. Go back to the copy of the original.
- **It takes some seconds.** The snippet tests from one hundred to some hundreds of CRS. QGIS does not answer until it ends.

## How to check

Do this without the snippet, with `gdaltransform`. It comes with QGIS: on Windows, open the OSGeo4W Shell.

1. Choose one more building, far from the ones that you used. Write the coordinates of the same corner in the layer and on the map, as in step 5.
2. Run this with the CRS that you found and with the label:
   `gdaltransform -s_srs EPSG:23032 -t_srs EPSG:32632 -output_xy`
3. Type the coordinates of the point in the layer, with a space between them, and press Enter. For example `514378 5035441`.
4. Compare the answer with the coordinates of the point on the map.
5. In QGIS, look at the four corners of the layer. The buildings must be on the map everywhere, not only near your points.

**Expected result:** the distance between the two points is the one that the snippet gave for this CRS, or up to 3 metres more. The buildings are on the map in the whole layer.
**Failed check:** this point is farther than the others. The layer is turned or stretched, or only a part of it is wrong. Go back to step 5 with other points.

If the label is in degrees, the answer is in degrees too, first the longitude. Then use a CRS in metres after `-t_srs`, and read the point of the map in that CRS.

This check cannot tell an old CRS from a layer that someone moved by the same distance. Only the documents can.

## Tested with

The error was made for the tests, on copies of open data. The original data are right.

- 2,709 buildings in the centre of Milan, with a wrong label. With the CRS that the snippet found, all of them went back to their original place.
- 13 cases on the corners of real buildings, with OpenStreetMap as the map: an old CRS, a layer moved by hand, a turned layer, a wrong point, a map that is 13 metres off, and others.
- 419 cases in 12 cities on five continents, one for each projected CRS used there. Each number had an error of up to 2 metres. The right CRS was in the list in 368, always within 1 metre from the first. Of the others, 37 have no public formula, so the snippet says that it did not test them. In 14 the tools did not agree on the formula: 12 of these are EPSG:4087, a CRS for the whole world.
- 19 more cases from the points of the separate reader.

A separate reader, an agent that did not know the play, followed a first draft on five layers without names. All its answers were right. Then it found 13 defects. This version corrects or explains them.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, GDAL 3.12.4 and 3.13.3, on Windows 11. The wrong copies were made with pyproj 3.7.2
- Data: buildings of Overture Maps, release 2026-12-16.0, and buildings of OpenStreetMap, 2026-12-26. Both have the license ODbL: © OpenStreetMap contributors, Overture Maps Foundation. Most of these buildings of Overture come from OpenStreetMap, so the two are not independent
- Date: 2026-12-26
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-layer-is-in-the-right-city-but-200-metres-away.md)
- Not tested: Linux and macOS, older versions of QGIS 3, a real old layer with its documents. The snippet and the tools ran in the Python of QGIS, not in its windows. The names of tools, the status bar and the choice of the transformation were not checked there
