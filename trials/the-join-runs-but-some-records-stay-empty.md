# How we tested: The join runs, but some records stay empty

This page shows some of the tests behind the [play](../plays/the-join-runs-but-some-records-stay-empty.md), with the ones that failed.
Each number and each figure comes from a real run. You do not need this page to use the play.

The failures were found before the publication, on 2026-12-26. For this page we ran the first draft again, next to the published version.

## 1. Seven states disappear, and nothing tells you

We wrote a text file with 51 codes, one for each state and one for the capital. The codes go from `01` to `56`.
Then we joined it to a map in QGIS, with the detection of the field types.

![Map of the United States. Alabama, Alaska, Arizona, Arkansas, California, Colorado and Connecticut are empty after the join. Their codes start with zero.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-join-runs-but-some-records-stay-empty/v1/01-empty-states.svg)

QGIS gave no error. The totals show what is missing. This is what `ogrinfo` printed for three files:

| File | Records with a value | Total |
|---|---|---|
| The original table | 51 | 13260 |
| The layer after the join, with detection | 44 | 12980 |
| The layer after the join, code opened as text | 51 | 13260 |

This is why the play asks you to compare the totals, and not to look only at the map.

## 2. The same file is right in one program and wrong in another

We expected the same mistake from every program that detects the types. It was not so.

![The file has the code 06. QGIS with detection reads the number 6, and California is empty. QGIS without detection reads the text 06. GDAL with its own detection reads the text 06 too.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-join-runs-but-some-records-stay-empty/v1/02-three-readers.svg)

GDAL looked at the same file, with its own detection on. It made a number of the value, but it kept the code as text:

```text
ogrinfo -so -oo AUTODETECT_TYPE=YES people.csv people

code: String (0.0)
value: Integer (0.0)
```

So the file was never wrong. This is why the play tells you to open it again as text before you correct anything.

## 3. Our first draft put data on the wrong area

The first draft of the snippet found the lost zeros and advised an expression to add them. In most cases it was right.
Then a separate reader, an agent that did not know the play, tried a layer with both `1` and `01`.

![The expression changes the code 1 into 01. So area 1 takes the data of area 01. The areas 01, 02 and 10 are right.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-join-runs-but-some-records-stay-empty/v1/03-wrong-record.svg)

The first draft said:

```text
Codes of the layer that are in the table: 3 of 4
ZEROS, the same code only without the first zeros: 1: 1 = 01
The zeros are lost in 'my layer'. If you cannot open the original again, use this expression there:
lpad(to_string("code"), 2, '0')
```

The published version says:

```text
Codes of the layer that are in the table: 3 of 4
CHANGED, the same code with zeros lost or written in another way: 1: 1 = 01
Do not add zeros: two different codes of 'my layer' become the same.
```

An empty record is easy to see. A record with the data of another area is not. This is why the snippet now looks for reasons to refuse.

## 4. "Every code is in the table", but two records were empty

The reader also tried large codes in a table with decimal numbers. The first draft said that all was right:

```text
Codes of the layer that are in the table: 5 of 5
Every code of the layer is in the table.
```

The real join of QGIS 3.44.10 found 3 codes of 5. QGIS writes the number 1000000 as `1e+06` before it compares, and our draft did not.
The published version uses the text that QGIS writes:

```text
Codes of the layer that are in the table: 3 of 5
CHANGED, the same code with zeros lost or written in another way: 2: 1000000 = 1e+06, 2000000 = 2e+06
```

With QGIS 4.2.3 the join found 2 codes, not 3. The published version gave the right number there too.

## 5. All the cases

We compared each answer with a real join. When the snippet advised an expression, we used it and made the join again.

![Table of 27 cases. The first draft failed six: 1 and 01 in the same layer, a code such as 10-19, 10 and 10B in the table, a region 1 among towns, and large decimals in two cases. The published version is right in 26 cases and warns the reader in one.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-join-runs-but-some-records-stay-empty/v1/04-cases.svg)

The six failures come from what the separate reader found, not from our own tests. This is why every play has a reader who did not write it.

In one case the published version cannot decide. If the table has a region `1` among towns such as `002`, it warns you. You must read the names.

## What these tests do not say

- A tick means a right count and no data on a wrong record. It does not say that the text of the draft was clear.
- They ran in the Python of QGIS, not in its windows. So there is no picture of the program here.
- We did not test spreadsheets, database servers, Linux or macOS.
- With GDAL we tested how it reads the file. We did not make the join there.

Tools: QGIS 3.44.10 and 4.2.3, GDAL 3.12.4 and 3.13.3, on Windows 11. Both pairs gave the same results, except where the page says so.
Data: the `states_provinces` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain. The values of the table are invented.

## Make the data again

This repo has no data files. The world map comes with QGIS. It is the file `resources/data/world_map.gpkg`, in the folder that `QgsApplication.pkgDataPath()` gives in the Python Console.
The states are the records of `states_provinces` with `iso_a2` = `US`, and their code is the last two characters of `fips`.

This code makes the layer and the table with the 51 codes. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd

FOLDER = Path("path/to/empty-folder")  # change this
WORLD = "path/to/world_map.gpkg"  # change this
states = gpd.read_file(WORLD, layer="states_provinces", where="iso_a2 = 'US'")
states["code"] = states.fips.str[2:]
states = states.sort_values("code")[["code", "name", "geometry"]]
states.to_file(FOLDER / "states.gpkg", layer="states")
rows = [f"{code},{10 * i}" for i, code in enumerate(states.code, 1)]
(FOLDER / "people.csv").write_text("\n".join(["code,value", *rows]) + "\n", encoding="utf-8")
```

The values are 10, 20, 30 and so on, so the total is 13,260.
The other cases are short lists of codes, and you can write them by hand:

- **Point 3.** The layer has `1`, `01`, `02` and `10`. The table has `01`, `02` and `10`.
- **Point 4.** The table has decimal numbers, and some are large, such as 1000000 and 2000000.
