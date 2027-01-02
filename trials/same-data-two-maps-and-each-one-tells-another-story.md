# How we tested: Same data, two maps, and each one tells another story

This page shows some of the tests behind the [play](../plays/same-data-two-maps-and-each-one-tells-another-story.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

All the tests are of 29 December 2026. We wrote each failure in a log when it happened.

## 1. One table, four right maps

We colored the 330 towns of Emilia-Romagna by the people per km², always with five colors:

![Four maps of the people per square kilometre in the 330 towns of Emilia-Romagna, with five colors. With Equal Count 66 towns have the darkest color. With Natural Breaks they are 4, with Equal Interval 2, and with our limits 11.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/same-data-two-maps-and-each-one-tells-another-story/v1/01-four-maps.svg)

No map is wrong. The first one says that a wide band of the region is crowded, and the third one says that almost nobody lives there.
We calculated the groups again with our own code. With "Equal Count" and "Equal Interval" all the counts are the same. With "Natural Breaks" one town is in another group: programs do not all calculate them in the same way.

## 2. The same town, two colors

Then we colored two provinces, each one alone, as you do for two separate reports:

![Two bars with the ranges of the five colors, for the provinces of Piacenza and Reggio Emilia. At 200 people per square kilometre Piacenza has the darkest color, and Reggio Emilia the second lightest.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/same-data-two-maps-and-each-one-tells-another-story/v1/02-two-provinces.svg)

If someone puts the two maps next to each other, the colors are the same and their meaning is not. This is why the play has a step for two maps.

## 3. QGIS counted ten empty values as zero, and so did we

We made 100 points: 90 with the values from 1 to 90, and 10 without a value. With "Equal Count" each color must have 18 of the 90 places. The map had this:

```text
Your groups:
    0 to 10.8: 10 places, from 1 to 10
    10.8 to 30.6: 20 places, from 11 to 30
    30.6 to 50.4: 20 places, from 31 to 50
    50.4 to 70.2: 20 places, from 51 to 70
    70.2 to 90: 20 places, from 71 to 90
```

When QGIS makes the groups with "Equal Count" or "Natural Breaks", an empty value counts as 0. The first group starts at 0, and no place has a 0. There is no warning, in both versions.
Our first snippet asked QGIS to make the groups again, so it repeated the mistake and said that 0 places change color. Now it gives QGIS only the real values, and it says what to do before you press "Classify".

## 4. Our snippet closed QGIS

A separate reader, an agent that did not know the play, used a layer with one infinite value. Another program had written it after a division by zero. The map was fine. Then our first snippet asked QGIS for "Natural Breaks", and QGIS closed, with all the work that was not saved.
We did it again without the snippet, on 99 numbers and one infinite value. In both versions of QGIS the result is the same:

```text
Quantile ...
    5 groups
Jenks ...
Segmentation fault
```

Now the snippet leaves these values out before QGIS sees them, and it tells you that they are there.

## 5. We gave a false sentence to write on the map

For "Natural Breaks" the first draft said to write: "The limits are where the values have a gap". It is what many people think. The reader looked at our own example. The first limit is between a town with 149.5 people per km² and one with 150.5:

```text
between 149.5 and 150.5: 1.0, number 152 of 329 from the largest
```

There is no real gap there. The other three limits are at larger gaps, but the first one is between two towns that are almost the same.
This way puts together similar values. Now the sentence says this.

## 6. We typed the limits, and the largest town lost its color

The play says to choose round limits and to write them in the classes of QGIS. A second reader did it, with a density that nobody had rounded. The window of a class shows six decimals, and it writes them back also for the value that you do not change:

| | Lowest and highest value | Towns in each color |
|---|---|---|
| What the snippet had promised | 2.9013139 and 2753.4645311 | 131, 81, 83, 24, 11 |
| After typing in the window | 2.901314 and 2753.464531 | 130, 81, 83, 24, 10 |

Two towns are now outside the groups, so they have no color. One of them is Bologna, with 387,842 people.
Now the play says to start well below the lowest value and to end well above the highest one, for example 0 and 3,000. The snippet gives two round numbers, and it names the places that are outside.

## What these tests do not show

- Nobody read the four maps for us. What people understand from a color is our opinion.
- We used the Python of QGIS, not its windows. The names of the menus come from the program.
- No other program that makes maps.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3 on Windows 11. The last version answers right in 57 cases, in both versions of QGIS.
Data: the census areas of 2021 from [ISTAT](https://www.istat.it/notizia/basi-territoriali-e-variabili-censuarie/), joined by town, CC BY 4.0. The points are invented.

## Make the data again

This repo has no data files. The table of the towns is ready to download in the [exercise](https://www.kaggle.com/code/pjhooker/one-table-three-maps-which-towns-change-color), on Kaggle. Its borders are light, so the code here makes the files of the example again.

The example needs one download: the census areas of Emilia-Romagna, [41 MB](https://www.istat.it/storage/cartografia/basi_territoriali/2021/R08_21.zip), file of 15 April 2025. Do not extract the file.

This code makes the 330 towns and the points with empty values. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd
from shapely.geometry import Point

FOLDER = Path("path/to/empty-folder")  # change this
ISTAT = "path/to/R08_21.zip"  # change this

areas = gpd.read_file(f"zip://{ISTAT}!SHP/R08_21_WGS84.shp", columns=["PRO_COM", "POP21"])
areas["geometry"] = areas.geometry.make_valid()
made = areas.dissolve("PRO_COM", aggfunc="sum").reset_index()
code = made.PRO_COM.astype(int)
towns = gpd.GeoDataFrame({"town": code, "province": code // 1000, "people": made.POP21, "km2": (made.area / 1e6).round(3)}, geometry=made.geometry, crs=areas.crs)
towns["density"] = (towns.people / towns.km2).round(1)
towns.sort_values("town").to_file(FOLDER / "towns.gpkg", layer="towns")

values = [float(n) for n in range(1, 91)] + [None] * 10
points = [Point(500000 + n * 10, 4900000) for n in range(100)]
gpd.GeoDataFrame({"value": values}, geometry=points, crs=32632).to_file(FOLDER / "empty.gpkg", layer="empty")
```

- **The two provinces.** The field `province` is 33 for Piacenza and 35 for Reggio Emilia. Set a filter on two copies of the layer.
- **The other points.** Each layer has one value for each point: 60 zeros and the numbers from 1 to 40, twenty times 5, the numbers from 1 to 99 and 10,000, the numbers from 1 to 97 and three times -9999, the numbers from -50 to 50.
- **The 12,000 places.** Random values with many small ones and few large ones. Your counts will be different, so compare them with the counts of the legend.
