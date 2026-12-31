# How we tested: The value is exact, but the cell is bigger than the site

This page shows some of the tests behind the [play](../plays/the-value-is-exact-but-the-cell-is-bigger-than-the-site.md), with the ones that failed.
Each output comes from a real run, on 31 December 2026 and 1 January 2027. You do not need this page to use the play.
We ran the first drafts again on the last day to copy their answers for sections 2, 3 and 4.

![Four maps of the same place in Lavaux, 120 metres wide, with a round playground of 17 metres in the middle. The slope read in the middle is 0.1% with cells of 2 metres, 3.3% with 10, 9.5% with 25 and 23.4% with 100.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-value-is-exact-but-the-cell-is-bigger-than-the-site/v1/01-one-playground-four-slopes.svg)

## 1. Our own large cells were wrong

We made the large cells from the small ones, so only the size changes. For the playground, QGIS gave a slope of 4.6% with cells of 10 metres. Then we drew the figure above with another program, and it said 3.3%.

The files of the publisher have a reduced copy inside, with cells of 8 metres. It is there to draw the map fast. GDAL, the library that QGIS uses for rasters, made our large cells from that copy, and gave no warning:

| Cells | Largest difference from the true mean |
|---|---|
| 10 m, from the reduced copy | 2.1 m |
| 100 m, from the reduced copy | 0.6 m |
| 10 m and 100 m, from the real cells | 0.00003 m |

We made the cells again and measured everything again. The conclusions did not change, but four numbers did. If you resample a raster with GDAL, use the option `-ovr NONE`.

## 2. The area of two cells, and no cell inside

The first draft divided the area of the site by the area of a cell. If the result was more than 1, it said FEW CELLS. Then we tried a long car park:

```text
site 37: 2.45 cells of 10.0 x 10.0 metres. FEW CELLS
```

The car park is narrower than one cell, so no cell is completely inside it. Now the snippet counts the whole cells:

```text
site 37: 2.4 cells of 10.0 x 10.0 metres, 0 whole. NO WHOLE CELL
```

## 3. Many cells, and all of them outside

A separate reader, an agent that did not know the play, put a site in another part of Switzerland, far from our raster. The draft did not look at the data:

```text
site 1: 1024.0 cells of 10.0 x 10.0 metres. MANY CELLS
```

"MANY CELLS" told the reader to go on. Now the answer is:

```text
site 1: OUTSIDE THE RASTER, or partly outside
```

## 4. The range was the one of a box

For a site with no whole cell, the play shows the lowest and the highest value of the cells around. The draft took all the cells in the box around the site. For a long diagonal car park this was a large piece of the hill:

```text
in the middle 618.0, in the cells around from 596.0 to 646.1
```

Now only the cells that touch the site count, and their neighbours:

```text
in the cells around: from 605 to 639
```

The mean height of this car park is 617.8 metres. The range is still large, because the cells are large.

## 5. Our table said the opposite of the truth

We counted the squares with a wrong slope, and put all the sizes of the cell together. The table said: with 100 cells or more, only 6% are wrong. So we wrote that many cells are enough.

The reader did the same count for each size. The squares with many cells were almost all squares with small cells. We measured again, with the mean that the play tells you to use:

![Table of the squares with a wrong mean slope. With cells of 10 metres they go from 33% with no whole cell to 2% with 100 cells or more. With cells of 100 metres they go from 61% to 98%.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-value-is-exact-but-the-cell-is-bigger-than-the-site/v1/02-number-and-size.svg)

With cells of 100 metres and our limit of 5 points, more cells make it worse. A large cell makes the ground smoother, so in the middle case the slope is 7 points too low. A mean of many low numbers is a low number.
The last box comes from squares of 1.1 km in an area of 2 km. They cover each other, so 98% is almost one observation.
Now the play has a step for the slope, and it looks at the size first.

## What these tests do not show

- The large cells are ours. A real product with large cells is measured in another way, and it can be better or worse.
- One place, with many walls and terraces. On flat land the errors are smaller.
- "Right" means with cells of 2 metres. With smaller cells the mean slope is another number again.
- We tried height and slope. We did not try noise, heat, rain or trees.
- The shapes of OpenStreetMap can be some metres away from the real place.
- We used the Python of QGIS, not its windows, except for the pictures of the page.
- One computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3, with GDAL 3.12.4 and 3.13.3, on Windows 11. The last version answers right in 48 tests, in both versions of QGIS.
Data: swissALTI3D 2021, Federal Office of Topography swisstopo, [free with the source](https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices). Places as they were on 30 December 2026, © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright). The hill of the first test is invented.

## Make the data again

The [exercise](https://www.kaggle.com/code/pjhooker/how-many-cells-does-a-site-need) on Kaggle uses the same heights, with cells of 2 metres in one text file.

This repo has no data files. The heights are four files of about 1 MB, from the [page of swissALTI3D](https://www.swisstopo.admin.ch/en/height-model-swissalti3d). Put them in one folder:

```text
https://data.geo.admin.ch/ch.swisstopo.swissalti3d/swissalti3d_2021_2547-1148/swissalti3d_2021_2547-1148_2_2056_5728.tif
https://data.geo.admin.ch/ch.swisstopo.swissalti3d/swissalti3d_2021_2547-1149/swissalti3d_2021_2547-1149_2_2056_5728.tif
https://data.geo.admin.ch/ch.swisstopo.swissalti3d/swissalti3d_2021_2548-1148/swissalti3d_2021_2548-1148_2_2056_5728.tif
https://data.geo.admin.ch/ch.swisstopo.swissalti3d/swissalti3d_2021_2548-1149/swissalti3d_2021_2548-1149_2_2056_5728.tif
```

This code makes the rasters with larger cells. Run it in the editor of the Python Console of QGIS. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
from osgeo import gdal

FOLDER = Path("path/to/empty-folder")  # change this
TILES = Path("path/to/tiles")  # change this: the folder with the four files

gdal.UseExceptions()
gdal.BuildVRT(str(FOLDER / "all.vrt"), [str(path) for path in sorted(TILES.glob("*.tif"))]).FlushCache()
for cell in (10, 25, 100):
    gdal.Warp(str(FOLDER / f"elevation_{cell}.tif"), str(FOLDER / "all.vrt"), xRes=cell, yRes=cell, resampleAlg="average", targetAlignedPixels=True, dstNodata=-9999, overviewLevel="NONE")
```

- **The sites of the example.** The playground and the pitch are the ways 313681453 and 146910327 of OpenStreetMap. The large square goes from 2548300, 1149300 to 2548600, 1149600 in EPSG:2056.
- **The other places.** All the ways with `leisure` = `pitch`, `playground` or `swimming_pool`, or with `amenity` = `parking`, from longitude 6.7485 to 6.7742 and from latitude 46.4814 to 46.4990.
- **The invented hill.** 1 x 1 km with cells of 1 metre. It is flat at 100 metres, goes up by 20% between 300 and 800 metres from the west, and is flat again at 200. On the slope there is a flat terrace of 20 x 20 metres, on the flat land a bank of 6 metres, and on the top a hole of 15 x 15 metres, 10 metres deep.
