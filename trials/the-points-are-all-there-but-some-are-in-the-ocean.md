# How we tested: The points are all there, but some are in the ocean

This page shows some of the tests behind the [play](../plays/the-points-are-all-there-but-some-are-in-the-ocean.md), with the ones that failed.
Each output comes from a real run, on 31 December 2026. You do not need this page to use the play.
We ran the first draft again on the same day to copy its answers for sections 3, 4 and 5.

## 1. Our first idea was wrong: QGIS does not make the zero

We thought that QGIS changed an empty coordinate into a zero. So we opened a table with 12 kinds of coordinates:

```text
Add Delimited Text Layer: featureCount 8
    good          Point (11.3426 44.5058)
    both empty    no geometry
    both 0        Point (0 0)
    lat 0         Point (11.3426 0)
```

An empty position stays empty. The zero is already in the file. We found where it can come from: we took an empty cell from another sheet, and saved the result as text with LibreOffice.

| How the sheet takes the empty cell | In the file |
|---|---|
| a reference | 0 |
| `INDEX` and `MATCH` | 0 |
| `VLOOKUP` | empty |

The same test showed a second trap: 12 rows went in, and only 8 came out. A row with only one empty coordinate is left out. This is why the play asks you to count the rows.

## 2. One zero is worse than two

We took 148 real bus stops of Bologna. We put two zeros in 3 of them, one zero in 2, and left 2 empty:

![Map of Europe and Africa. 141 bus stops are in Bologna, in Italy. 3 stops are at 0,0, in the ocean south of Ghana. One stop with longitude 0 is in France, and one with latitude 0 is in Gabon.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-points-are-all-there-but-some-are-in-the-ocean/v1/01-where-the-zeros-go.svg)

A point in the ocean is easy to see. A point in France looks like a real place. So the play looks for one zero too, not only for 0,0.

## 3. The snippet missed a zero, and said nothing

A separate reader, an agent that did not know the play, saved the wrong points in metres and rounded them to one metre. Our first draft found 2 wrong points of 3:

```text
WRONG, a zero far from all the other points: 2
The other 6 points, in degrees: from -0.0007 to 11.3500, and from 44.5000 to 44.5133
```

One of the "other" points was at longitude -0.0007. It was a zero that moved a little when somebody changed the datum of the layer and rounded the numbers.
Now a number that is almost zero counts too, if all the other points are far. The snippet finds 3 of 3.

## 4. A good point near Greenwich was "wrong"

The first draft said that a zero is wrong if it is outside the range of the other points. The reader tried a good point on the meridian of Greenwich, at the edge of its group:

```text
WRONG, a zero far from all the other points: 1
LOOK, a zero that can be right: 0
The other 3 points, in degrees: from 0.0100 to 0.0500, and from 51.4700 to 51.4900
```

The point was right, and the play would have taken it out of the layer. Now the other points must be far from the zero, not only on one side of it. This point is in LOOK.

![12 invented points in London, on the two sides of the meridian of Greenwich. 1 of them has longitude 0 and it is inside the group, so the snippet says LOOK. 2 other points have latitude 0. They are far to the south, and the snippet says WRONG.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-points-are-all-there-but-some-are-in-the-ocean/v1/02-greenwich.svg)

Our correction made a new error. On the grid of a building site all the coordinates are near zero, so all the points were wrong. A test found it, and we corrected it.

A second reader then found points that were almost at zero and in no list. Now the line NEAR ZERO counts them. The same reader saw that our step 6 was wrong: "record 22" is not row 22 of the attribute table.

## 5. The check failed on a right answer

"How to check" looked for the zeros in degrees. With a table in metres, the snippet was right and the check was not:

```text
WRONG, a zero far from all the other points: 3
the check by hand selects 0
```

A reader would think that the snippet is wrong. Now the check counts the zeros in the columns of the table. It is simpler, and it does not use the map at all.

## What these tests do not show

- We did not find a public table with this error. The zeros in the bus stops are ours.
- We did not try Excel. For LibreOffice we did not try the Italian version.
- We used the Python of QGIS, not its windows, except for the pictures of the page.
- The snippet does not find a zero that was born in metres, if the layer is now in degrees. In the British grid 0,0 is then in the sea, at longitude -7.6 and latitude 49.8. The play tells you to run the snippet on the first table.
- We corrected the play after the second reader, and no third reader tried it.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3, LibreOffice 26.8, pandas 3.0 and GeoPandas, on Windows 11. The last version answers right in 53 cases, in both versions of QGIS.
Data: bus stops of Bologna, as they were on 30 December 2026, © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright). The other points are invented. The countries in the drawing are from Natural Earth, public domain.

## Make the data again

The [exercise](https://huggingface.co/datasets/pjhooker/the-points-are-all-there-but-some-are-in-the-ocean) has another table, with invented sensors in London. It is ready to download, on Hugging Face.

This repo has no data files. The bus stops come from one address. Paste it in a browser, on one line, and save the answer as `stops.txt`:

```text
https://overpass-api.de/api/interpreter?data=[out:csv(::id,::lon,::lat,name;true;"|")][timeout:120][date:"2026-12-30T00:00:00Z"];(way["highway"](44.4970,11.3306,44.5148,11.3554);way["railway"](44.4970,11.3306,44.5148,11.3554);way["waterway"](44.4970,11.3306,44.5148,11.3554);way["barrier"](44.4970,11.3306,44.5148,11.3554);way["building"](44.4970,11.3306,44.5148,11.3554);relation["building"](44.4970,11.3306,44.5148,11.3554);node["highway"="bus_stop"](44.4970,11.3306,44.5148,11.3554););(._;>;);node._["highway"="bus_stop"];out;
```

This code puts the errors in the table. It needs only Python, so you can use the editor of the Python Console of QGIS. It writes one new file in `FOLDER` and does not use the network.

```python
import csv
from pathlib import Path

FOLDER = Path("path/to/empty-folder")  # change this
STOPS = Path("path/to/stops.txt")  # change this: the answer of the address

rows = [line.split("|", 3) for line in STOPS.read_text(encoding="utf-8").splitlines()[1:] if line]
rows.sort(key=lambda row: int(row[0]))
for number, lon, lat in ((20, "0", "0"), (60, "0", "0"), (100, "0", "0"), (40, "0", None), (80, None, "0"), (30, "", ""), (90, "", "")):
    rows[number][1] = rows[number][1] if lon is None else lon
    rows[number][2] = rows[number][2] if lat is None else lat
with open(FOLDER / "delivery.csv", "w", newline="", encoding="utf-8") as file:
    table = csv.writer(file)
    table.writerow(["stop", "name", "lon", "lat"])
    table.writerows([code, name, lon, lat] for code, lon, lat, name in rows)
```

- **The points near Greenwich.** Longitude 0.01, 0.02, 0.05 and 0, with a latitude of about 51.48. The one at 0 is right.
- **The rounded zeros.** Put five points near longitude 11.33 and latitude 44.5, one at 0,0, one at 0,44.5 and one at 11.34,0. Save the layer in EPSG:3003, and round x and y to one metre.
- **The table in metres.** In EPSG:3003, six points near 1686000, 4930000, then 0,0, then 0,4930000 and 1686000,0.
