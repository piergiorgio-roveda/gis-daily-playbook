---
title: "Overture Maps buildings"
description: "Building outlines for the whole world, joined from many sources. In our sample the shapes were clean, but few buildings had a height."
slug: overture-maps-buildings
version: 1
area: world
themes: [buildings]
checked: 2026-12-26
---

# Overture Maps buildings

Building outlines from OpenStreetMap, Microsoft and other sources, joined in one layer.
The file has a field for the height, but in the centre of Milan only 8% of the buildings had a value.

## Use it for

- A base layer of buildings where the city has no open data.
- Counts and footprints of an area, with one format for every country.

Not for heights, before you count how many have a value in your area. For the number of levels, look at the [OpenStreetMap card](openstreetmap-buildings.md).

## At a glance

| | |
|---|---|
| Publisher | [Overture Maps Foundation](https://docs.overturemaps.org/guides/buildings/) |
| Origin | copy of OpenStreetMap, Microsoft, Google, Esri and other sources, named for each building |
| Coverage | world |
| Format and CRS | GeoParquet, longitude and latitude in WGS 84 |
| License | ODbL for the buildings, from the [attribution page](https://docs.overturemaps.org/attribution/) |
| What to write | "© OpenStreetMap contributors, Overture Maps Foundation", with a link to the license |
| Commercial use | the page sets no limit for the buildings. If you publish data made from these, use the same license |
| Account | not needed |
| Updates | each release has a date in its name. How often is not in the pages that we read |

## What we found in the file

Sample: 2,709 buildings in the centre of Milan, about 2 km by 2 km, release 2026-12-16.0.
Only the buildings that are completely between 9.178, 45.456 and 9.203, 45.474.

| Measure | Result |
|---|---|
| Invalid, empty or repeated shapes | 0 |
| Pairs of buildings that share more than 1 m² | 3 |
| Shapes from OpenStreetMap | 2,691 |
| Shapes from Microsoft | 18 |
| Buildings with a height | 212 (8%), about half of them from Microsoft |
| Heights | from 0.1 to 84 metres, and 10 are under 3 metres |
| Buildings with a class, for example `apartments` | 1,506 (56%) |
| Buildings with a name | 287 (11%) |

## What to watch for

- **A field exists but it is almost empty.** A map of the heights shows only a few buildings. Count the filled values before you use a field, and look at the lowest ones: a building of 0.1 metres is an error.
- **It is not a second opinion on OpenStreetMap.** Almost all the shapes of our sample come from there. To check OpenStreetMap, look for a map made by the city.
- **You may not find your release again.** On the day of the check the [catalog](https://stac.overturemaps.org/catalog.json) had only the last two. Write down the release, and keep your file.
- **The coordinates are in degrees.** Choose a projected CRS before you measure. See [The area looks right, but it is almost double](../../plays/the-area-looks-right-but-it-is-almost-double.md).

## How to get it

1. Open the [guide of the publisher](https://docs.overturemaps.org/getting-data/) and choose a tool.
2. Ask only for the theme `buildings` and for your area. The file of the whole world is very large.
3. Write down the release, for example `2026-12-16.0`.

We read our sample with a script of ours, 5 MB in all. We did not try the tools of the guide.

## Checked with

- Sample: centre of Milan, release 2026-12-16.0, compared with OpenStreetMap on the same day as the check
- Tools: pyarrow, shapely and pyproj, then the same counts with GDAL in QGIS 3.44.10
- Not checked: other places, and if the heights are right. The numbers change from place to place.

© OpenStreetMap contributors, Overture Maps Foundation
