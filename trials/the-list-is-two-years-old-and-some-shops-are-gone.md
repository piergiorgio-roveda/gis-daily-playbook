# How we tested: The list is two years old, and some shops are gone

This page shows some of the tests behind the [play](../plays/the-list-is-two-years-old-and-some-shops-are-gone.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

The tests are of 1 January 2027. We wrote each failure in a log when it happened.

## 1. Few shops were gone, and this was not good news

We thought that many shops of an old list would be gone. We took the shops of the centre of Turin from OpenStreetMap, as they were on 1 January 2025, and compared them with the map of two years later. Only 61 of 648 were different.
Then we looked at the day of the last change. Nobody had changed anything for 374 of the others. The map of Turin could not say if they were still there.

![Two bars. Graz, 1,025 shops: 170 changed, 360 that nobody edited, 495 edited since the list. Turin, 648 shops: 61 changed, 374 that nobody edited, 213 edited since the list.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-list-is-two-years-old-and-some-shops-are-gone/v1/02-two-cities.svg)

So the play has a word for these shops, "nobody edited it", and the issue changed before we published it.

## 2. Every shop had the wrong word, and nothing said so

The first run on the shops of Graz, in both versions of QGIS:

```text
    another name: 67 (7%)
    drawn again: 7 (1%)
    edited since: 848 (83%)
```

There was no error, but 360 of these 848 shops had no change after the list. QGIS reads the day of the last change as a date, not as a text. Our snippet put it in a text that starts with "PyQt", and compared it with "2025-01-01". A letter comes after a number, so every shop was "edited since".
We found it with a small invented street, where we know the right word of each shop: 7 of 24 were wrong. Now the snippet reads the dates, and it prints CAREFUL if it finds none.

## 3. A reader wrote the day in another way, and the error came back

A separate reader, an agent that did not know the play, got a list from an invented colleague: "I saved it on 1 January 2025". So it wrote `OLD_DATE = "1 January 2025"`. Again no message, and again no shop was "nobody edited it":

| `OLD_DATE` | nobody edited it | edited since |
|---|---|---|
| `2025-01-01` | 360 | 488 |
| `1 January 2025` | 0 | 848 |
| `2025-1-1` | 506 | 342 |

Now the snippet stops if the day is not written as 2025-01-31.
The same reader found that our "How to check" did not see this error, because it looked only at the numbers of the shops. It has a second point now, on the day of the last change. It gives 360 without the snippet.

## 4. The map can say that a shop has closed

We had written that OpenStreetMap cannot say it. It was wrong. Some mappers keep the shop and mark it: `disused:shop`, or `shop=vacant` for empty premises.
Our first new list did not ask for `disused:shop`. So in Graz 97 shops were "not there any more", and the map knew the answer for 39 of them. The second address of the play asks for them now, and the word is "marked as closed".

## 5. "Drawn again" was a good story, and it was wrong

Each place of OpenStreetMap has a number. A comparison by number says that 66 shops of Graz are not in the new list. For 7 of them, the same name is a few metres away. We wrote, also in our public issue, that somebody had drawn these shops again.
A second separate reader looked at the numbers of those neighbours. All 7 were already in the old list, with their own number. Nobody had drawn anything: the old list had the same shop two times, and one of the two was deleted.

```text
graz:  near, a new object: 0    near, already in the old list: 7
turin: near, a new object: 4    near, already in the old list: 2
```

The play has two words now, "drawn again" and "listed twice". If the same name is more than 50 metres away and it was already in the list, it is another shop of a chain, and the word is "missing".
We have corrected the issue too.

![Map of the centre of Graz with one mark for each of the 1,025 shops of the old list. 170 have a cross: closed, missing or with another name. 360 have a ring: nobody changed anything since the list. 495 have a dot: somebody changed them after the list. The three kinds are mixed in every street.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-list-is-two-years-old-and-some-shops-are-gone/v1/01-old-list-on-the-map.svg)

## What these tests do not show

- If a shop is open. We did not call the shops, and we did not go there.
- If "edited since" is better than "nobody edited it" in real life. An edit can correct only an address.
- Another source of places, or a list of more than 1,200 places.
- We used the Python of QGIS, not its windows, on one computer with Windows 11. No Linux and no macOS.

Tools: QGIS 3.44.10 and 4.2.3, on Windows 11. The last version of the snippet answers right in 37 cases, in both versions of QGIS. A second program, in Python without QGIS, gives the same numbers for the shops that are missing, have another name, or have no change.
Data: shops of Graz and Turin, as they were on 1 January 2025 and on 1 January 2027, © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright). The street with 29 shops is invented.

## Make the data again

This repo has no data files. The play has the two addresses for Graz, about 0.1 MB each. For Turin, write these numbers in the place of the ones of Graz: `45.0620,7.6730,45.0799,7.6983`.

This code makes the invented street. It needs only Python, so you can use the editor of the Python Console of QGIS. It writes two new files in `FOLDER` and does not use the network.

```python
from pathlib import Path

FOLDER = Path("path/to/empty-folder")  # change this
OLD_DAY, NEW_DAY, STEP = "2024-03-01T10:00:00Z", "2026-05-01T10:00:00Z", 0.0004  # a step is about 30 metres
old, new = [], []

def shop(number, name, word, word_by_name, now=None, day=NEW_DAY, kind="clothes", closed="", look="", new_number=None, east=0, beside=0):
    lon = old[-1][3] + beside * STEP if beside else 15.44 + len(old) * STEP * 4
    old.append(["node", number, 47.07, round(lon, 7), OLD_DAY, name, "clothes", word, word_by_name])
    if now is not None:  # it is in the new list
        new.append(["node", new_number or number, 47.07, round(lon + east * STEP, 7), day, now, kind, closed, look])

for n in range(1, 10):
    word = "nobody edited it" if n < 7 else "checked since"
    shop(n, f"Shop {n}", word, word, f"Shop {n}", OLD_DAY if n < 7 else NEW_DAY, look="" if n < 7 else "2026-05-01")
shop(10, "Café Ünal", "edited since", "edited since", "CAFE UNAL")
shop(11, "Shop 11", "another name", "another name", "New tenant 11", "2026-06-01T10:00:00Z")
shop(12, "Shop 12", "another name", "another name", "New tenant 12", "2025-06-01T10:00:00Z")
shop(13, "Shop 13", "another name", "another name", "", "2025-06-01T10:00:00Z")
shop(14, "Shop 14", "missing", "missing")
shop(15, "Shop 15", "missing", "missing")
shop(16, "Shop 16", "missing", "missing", "Shop 16", OLD_DAY, new_number=116, east=400)
shop(17, "Shop 17", "marked as closed", "marked as closed", "Shop 17", "2025-09-01T10:00:00Z", "", "clothes")
shop(18, "Shop 18", "marked as closed", "missing", "", "2025-09-01T10:00:00Z", "vacant")
shop(19, "Shop 19", "drawn again", "edited since", "Shop 19", "2026-02-01T10:00:00Z", new_number=119)
shop(20, "Shop 20", "drawn again", "moved", "Shop 20", "2026-02-01T10:00:00Z", new_number=120, east=2)
shop(21, "Shop 21", "edited since", "edited since", "Shop 21", "2026-02-01T10:00:00Z", east=1)
shop(22, "Chain", "nobody edited it", "nobody edited it", "Chain", OLD_DAY)
shop(23, "Chain", "missing", "missing")
shop(24, "Shop 24", "missing", "another name", "New tenant 24", "2026-07-01T10:00:00Z", new_number=124)
shop(25, "Shop 25", "moved", "moved", "Shop 25", "2026-02-01T10:00:00Z", east=3)
shop(26, "Twice", "nobody edited it", "nobody edited it", "Twice", OLD_DAY)
shop(27, "Twice", "listed twice", "nobody edited it", beside=.3)
shop(28, "Branch", "nobody edited it", "nobody edited it", "Branch", OLD_DAY)
shop(29, "Branch", "missing", "moved", beside=2.6)
new += [["node", 200 + n, 47.072, 15.44 + n * STEP, "2026-08-01T10:00:00Z", f"Opened {n}", "books", "", ""] for n in range(5)]
head = ["@type", "@id", "@lat", "@lon", "@timestamp", "name", "shop"]
for file, rows in (("old.tsv", [head + ["right", "right_by_name"], *old]), ("new.tsv", [head + ["disused:shop", "check_date"], *new])):
    (FOLDER / file).write_text("".join("\t".join(map(str, row)) + "\n" for row in rows), encoding="utf-8")
```

- **The right words.** The field `right` has the word that the snippet must write, and `right_by_name` the one with `NUMBER = []`. The day of this list is `2025-01-01`.
- **The pharmacies.** The play says how to change the two addresses.
