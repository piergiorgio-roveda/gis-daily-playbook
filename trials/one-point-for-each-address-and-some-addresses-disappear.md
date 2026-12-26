# How we tested: One point for each address, and some addresses disappear

This page shows some of the tests behind the [play](../plays/one-point-for-each-address-and-some-addresses-disappear.md), with the ones that failed.
Each number and each figure comes from a real run. You do not need this page to use the play.

We wrote each failure in a log on the day of the test, 2026-12-26.

## 1. A simple rule loses 944 points

The first idea is a rule that keeps the first record of each street and number. We tried it on the hospitals and health services of two countries:

![Bars for France and Poland. France has 3,898 records. The rule on street and number shows 2,477 points, and the filter of the play 3,421. Poland has 1,476 records: 1,237 points with the rule and 1,286 with the filter.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/one-point-for-each-address-and-some-addresses-disappear/v1/01-missing-addresses.svg)

In Poland `Szpitalna 1` is an address in 7 cities. In France 951 records have no house number, and the rule makes them one point.
Our [issue 19](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/19) says 937 for France. The play finds 7 more: see point 3.

## 2. The word NULL is not an empty value

The first snippet counted the addresses in Python and then in SQL. For Poland, with street and number, the two numbers were different:

```text
Do not use a filter: it gives 1237 records and not 1250.
```

In that file 67 records have the word `NULL` as the name of the street. Python writes an empty value of QGIS with the same four letters, so our code mixed the two.
Without the second count we did not see it. The snippet still does both, and it gives no filter if they are different.

## 3. The first draft hid real places, and its check said that all was right

A separate reader, an agent that did not know the play, tried invented towns. Two of them have the same name, 938 km apart. With the name of the town, the street and the number, the first draft showed 227 points and not 287.
"How to check" used the same fields, so it gave 227 too.

We changed the method. A point that is far from the shown one stays on the map, even if its address is the same:

![One address with 5 points. The first point is shown, and the two points inside its circle of 500 metres are hidden. A point outside the circle is shown, and the one next to it is hidden.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/one-point-for-each-address-and-some-addresses-disappear/v1/02-near-and-far.svg)

With the same wrong fields, the snippet now shows 292 points, as many as with the code of the municipality. Five of them are far points of one long road.
In France this gives 7 more points. For example, a road without house numbers in Plougonven has two places 6.8 km apart.

The check is new too. It counts the addresses again with one more field. For Poland, without the city in the fields of the snippet:

| Fields of the check | Original layer | Copy with the filter |
|---|---|---|
| Street and number | 1,237 | 1,237 |
| City, street and number | 1,286 | 1,283 |

The second row shows that three places are still hidden, because they are near other points with the same street and number.

## 4. QGIS counted 300,000 records, and there were 132,328

With 300,000 invented points, the new snippet refused its own filter:

```text
Do not use a filter: it gives 300000 records and not 132328.
```

The filter was right. The number came from `featureCount()`, which can be an estimate for more than 100,000 records. It did not look at the filter.
"Show Feature Count", in the list of the layers, gave 132,328. Now the snippet counts the records one by one.

## 5. The largest building, until the next file

A second reader wanted the largest building of each address. Our text said to sort the file first, and it worked.
Then a new file came, not sorted. The filter and all the checks were right, but 90 of 229 addresses showed a building that was not the largest.
Now a line at the top of the snippet, `LARGEST`, puts this choice inside the filter.

The two readers found 27 defects in all. We corrected them, and no reader has tried the last version.

## What these tests do not show

- We did not check if an address or a position of the file is right.
- We used the Python of QGIS, not its windows.
- The times are of one computer.
- There is no map of the French and Polish points here: the license of these data is not clear for every country.

Tools: QGIS 3.44.10 and 4.2.3, pyogrio and pandas, on Windows 11.
Data: Eurostat, GISCO, from national registers. The other layers are invented.
