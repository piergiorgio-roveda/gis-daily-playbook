# How we tested: The row count is right, the geometry is wrong

This page shows some of the tests behind the [play](../plays/the-row-count-is-right-the-geometry-is-wrong.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

The failures were found before the publication, on 2026-12-25. For this page we ran the [first draft](https://github.com/piergiorgio-roveda/gis-daily-playbook/blob/65bd4f5/plays/the-row-count-is-right-the-geometry-is-wrong.md) again on 2026-12-27, next to the published version.

## 1. Every shape is on the wrong record, and three checks say that all is right

We took 240 countries and moved each shape to the record before. Then we compared the copy with the source, as people often do:

| | Source | Copy |
|---|---|---|
| Records | 240 | 240 |
| Extent | -179.90, -89.90, 179.90, 83.63 | -179.90, -89.90, 179.90, 83.63 |
| Total area, in square degrees | 21387.137 | 21387.137 |

The shapes are all there, so the totals cannot change. Only a comparison record by record sees it:

```text
   240  3 area or length changed by more than 0.1%: C001, C002, C003, C004, C005
   182  3 different number of parts: C001, C002, C003, C004, C005
   123  3 fewer vertices: C001, C002, C003, C005, C010
   117  3 more vertices: C004, C006, C007, C008, C009
   240  3 moved or resized: C001, C002, C003, C004, C005
The largest shift is about 3.85e+07 metres.
```

This is why the play asks for a key.

## 2. A copy without a CRS passed as good

A separate reader, an agent that did not know the play, made eleven damaged copies. The first draft missed two of them. One had lost its CRS:

```text
Records: 240 in the source, 240 in the copy
Every key has the same geometry, within the tolerance.
```

The numbers were the same, and QGIS cannot transform a layer without a CRS, so it left them as they were. Now the snippet stops first:

```text
ValueError: The layer 'copy layer' has no CRS. Find the right one before you compare.
```

## 3. One vertex moved, and nobody saw it

In the other copy one vertex of Germany was moved by 0.03 degrees, about 2 kilometres, inside the extent of the shape. The first draft gave the same good answer.
It compared the extent, the area, the parts and the number of vertices. None of them changed enough.

Now the snippet compares the coordinates too, when the number of vertices is the same:

```text
     1  3 vertices moved inside the shape: C003
```

## 4. All the copies

Each copy has 240 records. A tick means that the version reports the damage, or that it reports nothing on a good copy:

| Copy | First draft | Published |
|---|---|---|
| Good: GeoPackage, Shapefile, another CRS | ✓ | ✓ |
| Latitude and longitude exchanged | ✓ | ✓ |
| 12 records without a shape | ✓ | ✓ |
| Only the largest part of each country | ✓ | ✓ |
| Simplified shapes | ✓ | ✓ |
| Each shape on the wrong record | ✓ | ✓ |
| Two countries exchanged | ✓ | ✓ |
| Metres with the label of degrees | ✓ | ✓ |
| Degrees with the label of metres | ✓ | ✓ |
| One key written twice | ✓ | ✓ |
| No CRS | ✗ | ✓ |
| One vertex moved | ✗ | ✓ |

The reader found 14 defects in all, most of them in the text. We corrected them.

## What these tests do not show

- We damaged the copies ourselves. A real error can be of another kind.
- The snippet does not compare the Z values.
- It ran in the Python of QGIS, not in the window of its console. We did not try layers with millions of records, or layers on a server.
- We did not test Linux or macOS.

Tools: QGIS 3.44.10 and 4.2.3, on Windows 11. Both gave the same results. The copies were made with GeoPandas.
Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain.

## Make the data again

This repo has no data files. There is a smaller set ready to download in the [exercise](https://huggingface.co/datasets/pjhooker/the-row-count-is-right-the-geometry-is-wrong), on Hugging Face: one layer and eight copies. The code here makes the files of the example.

The world map comes with QGIS. It is the file `resources/data/world_map.gpkg`, in the folder that `QgsApplication.pkgDataPath()` gives in the Python Console.

This code makes the source, a good copy and six damaged ones. It needs Python with GeoPandas. QGIS for Windows brings it, so you can use the editor of its Python Console. It writes new files in `FOLDER` and does not use the network.

```python
from pathlib import Path
import geopandas as gpd
import shapely

FOLDER = Path("path/to/empty-folder")  # change this
WORLD = "path/to/world_map.gpkg"  # change this
source = gpd.read_file(WORLD, layer="countries")[["NAME", "geometry"]]
source.insert(0, "id", [f"C{i:03}" for i in range(1, len(source) + 1)])
shapes = list(source.geometry)
germany = source.index[source.NAME == "Germany"][0]
place = shapely.get_coordinates(shapes[germany])[10]  # one vertex of its border

def move(points):  # 0.03 degrees to the east, only for that vertex
    points = points.copy()
    points[(points == place).all(axis=1), 0] += 0.03
    return points

copies = {
    "source": shapes,
    "good": shapes,
    "wrong_records": shapes[1:] + shapes[:1],  # each shape on the record before
    "exchanged_xy": [shapely.transform(shape, lambda points: points[:, ::-1]) for shape in shapes],
    "empty": [None if i % 20 == 0 else shape for i, shape in enumerate(shapes)],
    "simple": [shape.simplify(1) for shape in shapes],
    "vertex": [shapely.transform(shape, move) if i == germany else shape for i, shape in enumerate(shapes)],
}
for name, geometry in copies.items():
    gpd.GeoDataFrame(source[["id", "NAME"]], geometry=geometry, crs=4326).to_file(FOLDER / f"{name}.gpkg", layer=name)
gpd.GeoDataFrame(source[["id", "NAME"]], geometry=shapes).to_file(FOLDER / "no_crs.gpkg", layer="no_crs")
```

GeoPandas can warn you that the last layer has no CRS. This is what we want.
The other copies of the table:

- **Degrees with the label of metres.** Give `good` the label EPSG:3857, without a transformation.
- **Metres with the label of degrees.** Transform `good` to EPSG:8857, then give it the label EPSG:4326.
- **Two countries exchanged.** Give Italy the shape of Spain, and Spain the shape of Italy.
- **Only the largest part.** Keep the largest polygon of each country.
- **One key written twice.** Write `C002` in the first record.
