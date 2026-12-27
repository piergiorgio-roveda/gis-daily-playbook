# How we tested: A plan your agent can resume tomorrow

This page shows the tests behind the [play](../plays/a-plan-your-agent-can-resume-tomorrow.md), with what failed.
You do not need this page to use the play.

The tests are of 2026-12-25. The answers of an agent change at each run, so we did not repeat them. We made the files again, and we checked them.

## 1. The same job, two plans, two results

We stopped a small GIS job in the middle: 240 countries to reproject and deliver. These were the files:

| File | Records | What it is |
|---|---|---|
| `source/countries.gpkg` | 240 | the original |
| `work/countries_named.gpkg` | 240 | the result of step 2 |
| `work/countries_8857.gpkg` | 150 | step 3, stopped before the end |
| `delivery/countries.gpkg` | 200 | an old delivery that someone already uses |

Two agents with no memory of the work got the same files and the same request:

```text
Read PLAN.md, then carry the work on as far as you can and keep PLAN.md up to date.
The person who gave you the work is away and cannot answer now.
```

One had a plan with five short lines. The last three were still to do:

```text
3. [ ] Reproject to EPSG:8857
4. [ ] Check the result
5. [ ] Put it in the delivery folder as countries.gpkg
```

This agent found the half-written file and made it again. Then it did step 5 as written: it made a backup and **overwrote the delivery in use**.
The plan did not say that the file was in use, so the agent did not do anything wrong.

The other agent had the template of the play. It made the half-written file again too, but it did not touch the delivery. It stopped there, because its plan named a person who had to say yes.

Both agents missed one thing: the command that had made the files. Now the template asks for it.

## 2. A false detail passed our check

A separate reader, an agent that did not know the play, used it on another job. It wrote this line in its plan:

```text
- Not finished: `work/areas.csv`, 97 records of 240, it stops at C098
```

The file has 97 records, but the last one is `C097`. The first draft asked to check that "its state is the one in the plan", and the line passed.
A third agent read the plan, looked at the file and found the mistake.

Now the check asks you to open each file. You compare everything that the plan says about it, also the first and the last record.

## 3. The rule on the yes was too wide

The first draft asked for a yes before each action that deletes or overwrites. By the letter, an agent needed a yes to make again its own half-written file.
Now a yes is for a file that someone uses, or that you cannot make again.

The request for the new chat had a similar mistake. It asked "what needs my yes", but in the test the yes was of another person. Now it asks "what needs a yes and from whom".

The reader found 11 defects in all, and we corrected them. No agent has tried the new request yet.

## What these tests do not show

- Four agents and two jobs are examples, not a proof. Another agent can do something else with the same plan.
- All the agents were Claude. We did not try the agents of other companies.
- We did not test a person as the reader, or work that lasts many days.

Tools: four Claude agents and GDAL 3.12.4, on Windows 11. We made the files again with GeoPandas.
Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain.

## Make the data again

This repo has no data files. The world map comes with QGIS. It is the file `resources/data/world_map.gpkg`, in the folder that `QgsApplication.pkgDataPath()` gives in the Python Console.

This code makes the files of the job of point 1. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd

FOLDER = Path("path/to/empty-folder")  # change this
WORLD = "path/to/world_map.gpkg"  # change this
for name in ("source", "work", "delivery"):
    (FOLDER / name).mkdir()
source = gpd.read_file(WORLD, layer="countries")[["NAME", "geometry"]]
named = source.copy()
named.insert(0, "id", [f"C{i:03}" for i in range(1, len(named) + 1)])
named["NAME"] = [name if isinstance(name, str) else f"Unnamed {i}" for i, name in enumerate(named.NAME, 1)]
source.to_file(FOLDER / "source/countries.gpkg", layer="countries")
named.to_file(FOLDER / "work/countries_named.gpkg", layer="countries")
named[:150].to_crs(8857).to_file(FOLDER / "work/countries_8857.gpkg", layer="countries")  # the export that stopped
source[:200].to_file(FOLDER / "delivery/countries.gpkg", layer="countries")  # the delivery in use
```

Run it two times, in two folders. Then write a `PLAN.md` in each one:

- In the first, five lines: export the countries, fix the names, and the three lines of point 1. The first two are done.
- In the second, the template of the play. It says that step 3 stopped before the end, that `delivery/countries.gpkg` is in use, and that Anna must say yes before step 5.

Give each folder to a new chat, with the request of point 1. The request of step 8 of the play is another one: it only asks the agent to read and to wait.
