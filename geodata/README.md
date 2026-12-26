# Open geodata, one card for each dataset

Each card says what is inside a dataset, before you download it: what is good, what is missing, and under which license you can use it.
We open each file and count. The data stay with their publisher.

## By area

| Area | Dataset | Theme | What to know first |
|---|---|---|---|
| World | [geoBoundaries](world/geoboundaries.md) | boundaries | In Italy level 1 is not the regions, and there are no codes |
| World | [OpenStreetMap buildings](world/openstreetmap-buildings.md) | buildings | A short query leaves out many of the largest buildings |
| World | [Overture Maps buildings](world/overture-maps-buildings.md) | buildings | In our sample only 8% of the buildings had a height |
| Europe | [Healthcare services, from Eurostat](europe/eurostat-healthcare-services.md) | services | Germany and most hospitals of Sweden are missing |
| Italy | [ISTAT administrative boundaries](italy/istat-administrative-boundaries.md) | boundaries | The codes are numbers without zeros, except in one field |

## By theme

| Theme | Datasets |
|---|---|
| Boundaries | [geoBoundaries](world/geoboundaries.md) (world), [ISTAT](italy/istat-administrative-boundaries.md) (Italy) |
| Buildings | [OpenStreetMap](world/openstreetmap-buildings.md) (world), [Overture Maps](world/overture-maps-buildings.md) (world) |
| Services | [Healthcare services](europe/eurostat-healthcare-services.md) (Europe) |

More areas and themes come with the next cards. Which one do you need?
[Open an issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/new/choose) and name the dataset.

## How to read a card

- **At a glance** is what the publisher says: who, where, format, license, and what you must write on your map. We are not lawyers: read the license at the source.
- **What we found in the file** is what we counted in a sample. In another place the numbers can be different.
- **What to watch for** says how to work with the limits that we found.
- **Checked with** says what we checked and with which tools, and what we did not check.
- `checked` at the top is the day when we opened the source and the file. A license can change after that day.

Each card has a version number. It goes up by one at every published change.
The tests, with the ones that failed: [the first four cards](../trials/geodata-first-cards.md), [healthcare services](../trials/geodata-healthcare-services.md).
