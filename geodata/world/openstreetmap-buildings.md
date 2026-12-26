---
title: "OpenStreetMap buildings"
description: "Buildings mapped by volunteers in the whole world. A short query leaves out many of the largest ones, without a warning."
slug: openstreetmap-buildings
version: 1
area: world
themes: [buildings]
checked: 2026-12-26
---

# OpenStreetMap buildings

Buildings mapped by volunteers, with tags for use, levels, height and name.
The shortest query returns only the simple shapes. In the centre of Milan it left out 41% of the built area.

## Use it for

- A recent map of the buildings, where people map often.
- The use of the buildings and the number of levels, after you count how many have a value.

Not for an official count of buildings: nobody guarantees that a place is complete.

## At a glance

| | |
|---|---|
| Publisher | [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Downloading_data) contributors |
| Origin | original source, made by volunteers |
| Coverage | world, with more detail in some places than in others |
| Format and CRS | XML (`.osm`, opens in QGIS) or JSON from Overpass, longitude and latitude in WGS 84 |
| License | ODbL, from the [copyright page](https://www.openstreetmap.org/copyright) |
| What to write | "© OpenStreetMap contributors", with a link to the copyright page |
| Commercial use | the page sets no limit. If you publish data made from these, use the same license |
| Account | not needed to download |
| Updates | all the time: the answer has the date and the hour of the data |

## What we found in the file

Sample: 2,833 buildings in the centre of Milan, about 2 km by 2 km, data of 2026-12-26 at 11:36 UTC.
All the buildings that touch the area between 9.178, 45.456 and 9.203, 45.474. So they are more than in the [Overture card](overture-maps-buildings.md), which has only those completely inside.

| Measure | Result |
|---|---|
| Buildings with a simple shape (ways) | 2,281 |
| Relations, almost all with a courtyard or more parts | 552, and 41% of the built area |
| Invalid or open shapes | 0 |
| Use not said (`building=yes`) | 1,207 (43%) |
| With the number of levels | 1,425 (50%) |
| With a height | 110 (4%) |
| With a name | 304 (11%) |
| Last edit in 2025 or 2026 | 1,526 (54%) |

## What to watch for

- **Many of the largest buildings can be missing.** A query with only `way["building"]` gives no warning. Ask for `relation["building"]` too.
- **`building=yes` means "a building", not a use.** Do not count it as residential.
- **There are contact data.** 13 buildings of the sample have a phone or an email, and `out meta` adds the names of the mappers. Remove what you do not need.
- **The data change every day.** Write down the date in the answer, and keep your file.
- **The coordinates are in degrees.** Choose a projected CRS before you measure. See [The area looks right, but it is almost double](../../plays/the-area-looks-right-but-it-is-almost-double.md).

## How to get it

1. Save this query as `query.txt`. The four numbers are south, west, north and east. Keep the area small.

   ```text
   [out:xml][timeout:90][bbox:45.456,9.178,45.474,9.203];
   (way["building"];relation["building"];);
   (._;>;);
   out;
   ```

2. Send it from the same folder. On Windows write `curl.exe` in place of `curl`. The name after `-A` says who asks: without it we had an error.

   ```bash
   curl -A "gis-query/1.0" --data-urlencode "data@query.txt" -o buildings.osm https://overpass-api.de/api/interpreter
   ```

3. Open `buildings.osm` in QGIS and take the layer `multipolygons`. Keep the records where `building` has a value.
4. The levels and the height are inside the field `other_tags`.

For a whole city or a country, use an extract: the [download page](https://wiki.openstreetmap.org/wiki/Downloading_data) lists them. We did not try them.

## Checked with

- Sample: centre of Milan, 2026-12-26. We used `out meta geom` to read the dates of the edits.
- Tools: shapely and pyproj. Then QGIS 3.44.10 and 4.2.3 opened the file of the steps above and found the same 2,833 buildings.
- The 2,691 shapes that Overture Maps takes from here in the same area are all in our answer.
- Not checked: other places, missing buildings, and if a height is right.

© OpenStreetMap contributors
