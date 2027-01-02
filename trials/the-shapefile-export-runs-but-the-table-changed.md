# How we tested: The Shapefile export runs, but the table changed

This page shows some of the tests behind the [play](../plays/the-shapefile-export-runs-but-the-table-changed.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

The failures were found before the publication, on 2026-12-26. For this page we ran the first draft again on 2026-12-27, next to the published version. That draft is not online.

## 1. "0 changes expected", and a record is lost

A table has three records, and one of them has the lowest whole number that fits in the field. Before the export the first draft said:

```text
lowest: 3 records, 3 fields, 0 changes expected
```

Then QGIS wrote the Shapefile, with 2 records of 3:

```text
Error converting value (-2147483648) for attribute field depth: Value "-2.14748e+09" is too large for integer field
Only 2 of 3 features written.
```

A separate reader, an agent that did not know the play, found four cases like this. Now the snippet announces the loss before the export:

```text
depth: LOST: the number -2147483648. The record is not written (1 records)
lowest: 3 records, 3 fields, 1 lines to look at
```

Step 8 of the play also asks you to read the message of the export.

## 2. Thirty wrong codes, and the check by hand said that all was right

60 records have a code with 16 digits. The digits are in the Shapefile, but QGIS reads them as a decimal number, and the last one can change.
Our first "How to check" counted the different codes. After the export they are still 60:

| | Original | Shapefile |
|---|---|---|
| Records | 60 | 60 |
| Different codes | 60 | 60 |
| Odd codes | 30 | 0 |

The third line was not in the first draft. A code of this size becomes the nearest even number, so 30 of the 60 codes are wrong, and no two are the same.
The reader found it. Now the check counts the odd codes too.

## 3. The same fields in another order

After the export, the first draft compared the first field with the first, the second with the second. We gave it a layer with the length and the width exchanged:

```text
length_m: NAME: now it is width_m
length_m: VALUES: 2 are different. a: '120.5' -> '4'; b: '80.25' -> '3.5'
```

Here you can see the mistake in the names. With other names it looks like an error in the data. Now the snippet does not guess:

```text
ValueError: The two layers do not have the same fields in the same order. Write the names in PAIRS.
```

## 4. The cases that come from the reader

We test the snippet on 39 cases, and many of them come from what the reader found: a text longer than its field, a JSON value, decimals with a declared length.
For numbers and texts we counted the changed values again with GDAL, without the snippet. The numbers of the published version were the same.

The reader found 20 points in all, and we corrected them.

## What these tests do not show

- The snippet and the tools ran in the Python of QGIS, not in its windows.
- We did not open the Shapefile in other programs. Some of them can read it in another way.
- We did not test files near the limit of 2 GB, layers on a database server, Linux or macOS.

Tools: QGIS 3.44.10 and 4.2.3, with their GDAL, on Windows 11. Both gave the same results.
Data: all the values are invented.

## Make the data again

This repo has no data files. There are a layer and two Shapefiles ready to download in the [exercise](https://huggingface.co/datasets/pjhooker/the-shapefile-export-runs-but-the-table-changed), on Hugging Face. They are other data, invented for the exercise.

This code makes the tables of points 1, 2 and 3. It needs Python with GeoPandas and PyArrow. QGIS for Windows brings them, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from datetime import date, datetime
from pathlib import Path
import geopandas as gpd
import pandas as pd
from shapely.geometry import Point

FOLDER = Path("path/to/empty-folder")  # change this
n = range(60)
sites = {
    "site": [f"S{i:03d}" for i in n],
    "municipality_name": [["Forlì", "Cantù", "Lodi"][i % 3] for i in n],  # long names and accents
    "residents_2020": pd.Series([1000 + i * 7 for i in n], dtype="int32"),  # two names with the same first letters
    "residents_2021": pd.Series([1010 + i * 9 for i in n], dtype="int32"),
    "last_inspection": pd.to_datetime([datetime(2026, 11, i % 28 + 1, i % 9, 15) for i in n]),  # a date with a time
    "built_on": [date(1950 + i % 40, 5, 10) for i in n],
    "remarks": ["" if i % 6 == 0 else "Città " * 45 if i % 7 == 0 else "ok" for i in n],  # empty and long texts
    "cadastral_code": [9100000000000001 + i * 3 for i in n],  # 16 digits
    "slope": [i / 7 for i in n],
    "owner": [None if i % 5 == 0 else "public" if i % 2 else " private" for i in n],  # a space at the start
}
points = [Point(9 + i / 100, 45) for i in n]
gpd.GeoDataFrame(sites, geometry=points, crs=4326).to_file(FOLDER / "sites.gpkg", layer="sites", use_arrow=True)
lowest = {"id": ["a", "b", "c"], "depth": pd.Series([1, -2147483648, 3], dtype="int32")}
gpd.GeoDataFrame(lowest, geometry=points[:3], crs=4326).to_file(FOLDER / "lowest.gpkg", layer="lowest")
original = gpd.GeoDataFrame({"id": ["a", "b"], "length_m": [120.5, 80.25], "width_m": [4.0, 3.5]}, geometry=points[:2], crs=4326)
original.to_file(FOLDER / "original.gpkg", layer="original")
original[["id", "width_m", "length_m", "geometry"]].to_file(FOLDER / "prepared.gpkg", layer="prepared")
```

Export `sites` and `lowest` from QGIS as Shapefiles. The snippet and "How to check" of the play show what changed. The key of `sites` is the field `site`, and the key of the others is `id`.
For point 3, compare `original` with `prepared`.
