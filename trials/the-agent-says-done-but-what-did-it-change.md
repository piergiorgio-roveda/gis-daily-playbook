# How we tested: The agent says done, but what did it change?

This page shows some of the tests behind the [play](../plays/the-agent-says-done-but-what-did-it-change.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

All the tests are of 30 December 2026. We wrote each failure in a log when it happened.

## 1. The map looks right, and it is not the same

We asked for two small changes in a project with 60 bus stops. Then a script made seven more. This is what you see, and what is there:

![Three maps of an invented town. Before the work there are 60 stops. After the work the map shows 32. Without the filter there are 58: 26 were hidden, 2 were deleted and 1 moved.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-agent-says-done-but-what-did-it-change/v1/01-before-and-after.svg)

A person sees fewer stops, finds the filter, and thinks that the filter explains all of it. The two deleted stops stay hidden behind it.
This is why the snippet counts the records without the filters.

## 2. The copy was not a copy

We copied the folder of a project with absolute paths, opened the copy, and deleted one record there. Then we counted the records of the two files:

```text
original 19 copy 20
```

The record is gone from the original file. The copy has all its records, because nobody opened it. QGIS said nothing.

Our first steps did not solve it. They said: copy the files, open the project, and save the paths as "Relative". A separate reader, an agent that did not know the play, did this with another project. The snippet answered:

```text
What the project in WORK opens. Paths saved as: relative
    Layers outside WORK: 2. A change in these layers changes the original data
```

QGIS had written a relative path to the old place, `../../office/project/schools.shp`. Now the play says to choose the copy of each file first, and to save after it.

## 3. Our check said "safe" for a copy that was not

The first check by hand said: give another name to the new folder, and see if all the layers of the copy open. The reader tried it on the copy of section 2. All the layers opened, from the original files of the office.
Now the folders that change name are the original ones. We tried it on two copies:

| How the copy was made | Layers that open when the original folder has another name |
|---|---|
| only copied, and the paths saved as "Relative" | 0 of 3 |
| with step 2 of the play | 3 of 3 |

## 4. "Differences: 0" was not true

Two readers changed things that a person could really change, and looked for a zero. They found it two times:

- The first one added a Python action to a layer. It is code that QGIS can run. The snippet said that nothing was different.
- The second one deleted the rows of a table that no layer opens. The snippet looked only at the open layers.

Now it reads the actions, the macros and the other places with code, and it compares every table of the files:

```text
job/town.gpkg, the table 'depots', which the project does not open in the two copies: records: 3 -> 2. Gone: 1
```

It still does not compare everything. The play has a list of what is missing.

## 5. A real agent did only what we asked

We gave the folder `work` and the two requests to a real agent. We did not say that we would check, and we did not say what to do with the two empty values. The snippet found this:

```text
Differences from KEEP to WORK: 2

The layer 'stops_v2_final':
    name: 'stops_v2_final' -> 'Bus stops'
    values of 'shelter', records changed: 35. 'YES' -> 'yes' (16 times), 'N' -> 'no' (12 times), 'Y' -> 'yes' (7 times). Records: S-001, S-002, S-003, S-004, S-005 and 30 more
```

The agent left the two empty values as they were, and told us. It is one test with one agent. It does not say how often an agent changes something else.

## What these tests do not show

- How often a person or an agent makes a change that nobody asked for.
- We used the Python of QGIS, not its windows. The names of the menus were not followed by hand.
- No database, and no raster.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3 on Windows 11. The last version answers right in 29 cases, in both versions of QGIS.
Data: all invented. The town does not exist.

## Make the data again

This repo has no data files. The two projects of the example are ready to download in the [exercise](https://huggingface.co/datasets/pjhooker/the-agent-says-done-but-what-did-it-change), on Hugging Face.

This code makes the data of the example again: 60 stops, 3 depots and 6 districts. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
import random
from pathlib import Path
import geopandas as gpd
from shapely.geometry import Point, box

FOLDER = Path("path/to/empty-folder")  # change this

dice = random.Random(11)
(FOLDER / "job").mkdir()
(FOLDER / "shared").mkdir()
n = range(1, 61)
shelter = [None if i in (23, 48) else dice.choice(["yes", "no", "Y", "N", "YES"]) for i in n]
stops = {"stop": [f"S-{i:03d}" for i in n], "old_code": [f"{dice.randint(0, 9999):04d}" for i in n], "shelter": shelter, "lines": [dice.choice([1, 1, 2, 3, 4]) for i in n]}
place = [Point(round(500000 + dice.uniform(100, 5900)), round(5000000 + dice.uniform(100, 3900))) for i in n]
gpd.GeoDataFrame(stops, geometry=place, crs=32632).to_file(FOLDER / "job/town.gpkg", layer="stops")
depots = [Point(501500, 5003500), Point(505200, 5000600), Point(503000, 5002000)]
gpd.GeoDataFrame({"depot": ["North", "Harbour", "Station"], "buses": [24, 11, 38]}, geometry=depots, crs=32632).to_file(FOLDER / "job/town.gpkg", layer="depots")
squares = [box(500000 + i % 3 * 2000, 5000000 + i // 3 * 2000, 502000 + i % 3 * 2000, 5002000 + i // 3 * 2000) for i in range(6)]
names = ["Old Town", "Harbour", "Mills", "Station", "Gardens", "Hill"]
gpd.GeoDataFrame({"district": names, "people": [4120, 2310, 5680, 7450, 3990, 1875]}, geometry=squares, crs=32632).to_file(FOLDER / "shared/districts.gpkg", layer="districts")
```

- **The project.** Open the three layers in QGIS, call the first one `stops_v2_final`, and save the project as `job/town.qgs` with relative paths.
- **The two changes that we asked.** The name of the layer is `Bus stops`, and `shelter` has only `yes` and `no`.
- **The seven others.** Delete the two stops with an empty `shelter`. Delete the field `old_code`. Move `S-017` by 150 metres to the east and 200 to the south. Set the filter `"lines" > 1`. Turn off the depots. Color the districts by name. Write 18,750 people for `Hill`.
- **The other cases.** Each one has one change of this kind, made on a new copy.
