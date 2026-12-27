# How we tested: One small area, and QGIS reads the whole file

This page shows some of the tests behind the [play](../plays/one-small-area-and-qgis-reads-the-whole-file.md), with the ones that failed.
Each number and each figure comes from a real run. You do not need this page to use the play.

We wrote each failure in a log on the day of the test, 2026-12-27.

## 1. An index was our answer, and it did not help

The first plan of the play had one answer: create a spatial index. On one million invented buildings it works: from 72 seconds to 0.2.
Then we tried the flood zones of Italy, a Shapefile with only 28,791 records, and the 55 towns around Bologna.
Without an index one town needed 64 seconds. With an index it needed 72. The difference is only noise.

One record is the reason:

![Map of one record of the flood zones. It is a single shape that follows the rivers of the north of Italy, from the Po valley to the north-east. A small rectangle marks the 55 towns around Bologna.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/one-small-area-and-qgis-reads-the-whole-file/v1/01-one-record.svg)

An index tells QGIS which records it needs. It does not make a record smaller. Each town touches the extent of this shape, so QGIS reads all of it, 55 times.

## 2. Our snippet said one minute, for more than an hour

We saved the zones as a GeoPackage, where the same shape is read in 1.5 seconds. The first version of the snippet said:

```text
One place: 1.53 seconds. 55 places, one after the other: about 1 minutes
```

But the tools of QGIS also check if each shape is valid. For this shape the check needs more than a minute, for each town. The snippet did not count it. Now it does:

```text
One place: 79.65 seconds. 55 places, one after the other: about 73 minutes
```

## 3. What helped was to cut the shape

"Extract/clip by extent" can cut the shapes at the edge of the area. The largest one went from 2,756,811 points to 286,482:

![Three bars for the same question on 55 towns. Original Shapefile without an index: about 2 hours, calculated. GeoPackage with an index: about 73 minutes, calculated. The part, cut at the extent: 11 seconds, measured.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/one-small-area-and-qgis-reads-the-whole-file/v1/02-times.svg)

We also measured the original for all the towns, with the check of the shapes turned off: 58 minutes. The part needed 8 seconds. Both give the same 280 pairs of town and zone.

## 4. An old index loses records, with no warning

We put the index of an old Shapefile next to a newer one, as when you unzip a new version in the same folder. The question had 11 points in its answer. QGIS found 0, and wrote no warning.
We wrote a check in the snippet, and it failed two times. QGIS does not use the index when the question covers the whole layer, so the first check compared two complete readings. The second one missed 500 points that had moved a little: 94 pairs, not 593.
To create the index again takes some seconds. Now step 3 asks you to do it, and the snippet does not try to judge an index.

## 5. A result in 0.10 seconds, and it was empty

We ran the steps in the windows of QGIS too, with a script. The first time "Extract/clip by extent" ended in 0.10 seconds. The part was empty.
The script had given the extent of the towns with the CRS of the flood zones, so the rectangle was in the wrong place. With the menu "Calculate from Layer" the CRS is right. For this reason step 6 asks you to read the CRS in the square brackets.

## 6. We had saved time, and lost the answer

In the first draft, step 9 said to use the places as the input layer in "Intersection", because it is faster. A separate reader, an agent that did not know the play, did it with trees:

```text
places as the input layer: 0 records
trees as the input layer: 1395 records
```

There was no error. "Intersection" keeps the type of its input layer, and a tree is not a polygon. We had tried it only with polygons.
The same reader found that 1,395 was wrong too. The circles of "Buffer" were a little too small, and the right number is 1,426.

Two readers, one after the other, found 15 and 11 defects. We corrected them, and no reader has tried the last version.

## What these tests do not show

- The times are from one computer, with a local disk, and other programs were running. The same step needed from 64 to 143 seconds.
- The two long times in the figure are calculated from one town. The 58 minutes are measured, but without the check of the shapes.
- No network disk and no layer on a server.

Tools: QGIS 3.44.10 and 4.2.3, on Windows 11.
Data: ISPRA, [Mosaicatura delle aree a pericolosità idraulica](https://idrogeo.isprambiente.it/app/page/open-data), v. 5.0, 2020, CC BY-SA 4.0. ISTAT, boundaries of 1 January 2026, CC BY 4.0. The buildings are invented.
