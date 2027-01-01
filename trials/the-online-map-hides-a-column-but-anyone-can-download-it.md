# How we tested: The online map hides a column, but anyone can download it

This page shows some of the tests behind the [play](../plays/the-online-map-hides-a-column-but-anyone-can-download-it.md), with the ones that failed.
Each output comes from a real run, on 1 January 2027. You do not need this page to use the play.
We ran the older drafts again on the same day to copy their answers for sections 1, 4 and 5.

![Table of what a stranger gets from our invented map. The popup shows only the name. The CSV file has the 20 phone numbers and the 20 notes. With all the layers shown it has also the 3 e-mail addresses, and so has the full backup. The clean map has only the names of 16 gardens.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/the-online-map-hides-a-column-but-anyone-can-download-it/v1/01-what-a-stranger-gets.svg)

We made a map of 20 invented gardens on uMap, and then we looked at it with no account. This is one row of the CSV file that a stranger downloads:

```text
name,phone,note,Latitude,Longitude
Test garden 08,020 7946 0107,Alone at home after 18:00,51.439,-0.274
```

In the popup of the same garden there is only its name. We did not choose it: uMap shows only the name from the start. So the author of the map has no reason to think of the phone numbers.

## 1. Our test file was good, and the real one was not

We wrote the first snippet with a backup file made by us, from memory. Then we downloaded a real backup from our map. The snippet answered:

```text
layer 1: 20 places
layer 2: 3 places
```

The second layer has the e-mail addresses, and it is not on the screen when the map opens. The snippet did not say it, and it did not know the names of the layers. uMap writes them in another place of the file. Now the snippet reads both forms:

```text
LAYER Gardens: 20 places
LAYER Organizers: 3 places. Not on the screen when the map opens
```

## 2. Our own step published somebody who had said no

Four of the invented gardens have this note: "Asked us not to share the address". Our first step said: delete the column with the notes, and keep the name and the position. So the request disappeared with the note, and the place went on the map.

A separate reader, an agent that did not know the play, found it. Now step 1 is another one: read the table first, and delete the whole row.

Then we made the same mistake again. Our clean table still had those four gardens, and we saw it only when we made the last picture of the page. Now it has 16 gardens, and not 20.

## 3. The check said "clean", and the map was not

The first "How to check" opened the CSV file and read the names of its columns. In our map this finds the phone numbers, and not the three e-mail addresses. They are in a layer that is not on the screen, and the file has only the layers that are on it. In a map where everything private is in such a layer, the check finds nothing.

A stranger can show that layer, with a click on its eye. We did it, and the same button gave another file:

```text
name,email,Latitude,Longitude,phone,note
Test organizer 1,organizer1@example.org,51.4405,-0.275,,
```

Now the check shows every layer first, and then downloads the file.

## 4. A group of layers hid what was in it

In uMap you can put layers in a group. We made a map with a layer "Hidden people" in a group, and downloaded its backup. The second draft of the snippet said:

```text
LAYER Group 1: 0 places
```

There was nothing about the layer, or about the phone number in it. Now the answer is:

```text
GROUP Group 1: 0 places
LAYER Hidden people: 1 places. Not on the screen when the map opens
    column "name": Test person 1
    column "mobile": 020 7946 0500
```

## 5. A sign that made us trust the wrong lines

The first drafts looked at each value, and wrote a sign near a phone number. We tried four values:

```text
    phone_a: 1 values, for example "01.23.45.67.89"
    phone_b: 1 values, for example "020.7946.0100"
    phone_c: 1 values, for example "Ring 020 7946 0100."
    updated: 1 values, for example "31/12/2026 18:00". LOOKS LIKE a phone number
```

Three phone numbers have no sign, and a date has one. A reader who sees a list with no sign stops looking. So we removed the signs. The snippet shows every column with some values, and you decide.

## What these tests do not show

- One site, uMap, in one version. Other sites for online maps have other buttons, and can send other data.
- Maps made with an account. We did not try a map without an account.
- A layer that takes its data from another address of the web. We tried it only with a file made by us.
- We read the answers of the download buttons in the page of the browser, and we did not save the CSV files.
- The separate readers had no network, so they judged the steps in uMap only by reading. Nobody tried the last corrections after us.
- One computer with Windows 11. No Linux and no macOS.

Tools: uMap 4.0.0b6 on umap.openstreetmap.fr, two browsers, one with an account and one without, and Python 3.13 on Windows 11. The last version of the snippet answers right in 21 cases, two of them with real backups of uMap.
Data: all invented. The phone numbers are from the ones that the United Kingdom reserves for films and books.

## Make the data again

This repo has no data files. This code makes the two tables and the file of the first map. It writes three new files in `FOLDER`. It needs only Python 3, and it does not use the network.

```python
import csv
import json
from pathlib import Path

FOLDER = Path("path/to/empty-folder")  # change this

notes = ["Key under the blue pot", "Away in August", "Alone at home after 18:00", "Asked us not to share the address", "Alarm off until Sunday"]
gardens = [{"name": f"Test garden {n + 1:02d}", "lat": f"{51.436 + 0.003 * (n // 5):.3f}", "lon": f"{-0.284 + 0.005 * (n % 5):.3f}", "phone": f"020 7946 {100 + n:04d}", "note": notes[n % 5]} for n in range(20)]
organizers = [{"name": f"Test organizer {n}", "lat": "51.4405", "lon": f"{-0.28 + 0.005 * n:.3f}", "email": f"organizer{n}@example.org"} for n in (1, 2, 3)]

def write(name, columns, rows):
    with open(FOLDER / name, "w", newline="", encoding="utf-8") as file:
        table = csv.DictWriter(file, columns, extrasaction="ignore")
        table.writeheader()
        table.writerows(rows)

def layer(name, shown, rows):
    places = [{"type": "Feature", "geometry": {"type": "Point", "coordinates": [float(row["lon"]), float(row["lat"])]},
               "properties": {key: value for key, value in row.items() if key not in ("lat", "lon")}} for row in rows]
    return {"type": "FeatureCollection", "features": places, "_umap_options": {"name": name, "displayOnLoad": shown, "browsable": True}}

write("all.csv", ["name", "lat", "lon", "phone", "note"], gardens)
write("public.csv", ["name", "lat", "lon"], [row for row in gardens if row["note"] != notes[3]])
(FOLDER / "test.umap").write_text(json.dumps({
    "type": "umap", "geometry": {"type": "Point", "coordinates": [-0.274, 51.4405]},
    "properties": {"name": "Test 2, invented data: open gardens", "description": "A test. All the gardens, the people, the phone numbers and the notes are invented.", "zoom": 15},
    "layers": [layer("Gardens", True, gardens), layer("Organizers", False, organizers)]}), encoding="utf-8")
```

- **The first map.** Create a map on uMap, choose "Import data", and load `test.umap`. Keep it as a draft: you can see it, and nobody else can.
- **The clean map.** Do the same in a new map, with `public.csv`.
- **The map with a group.** Add a layer to the first map, put it in a group, and switch it off. Ours had one place, with the columns `name` and `mobile`.
- **The map of the [exercise](https://umap.openstreetmap.fr/en/map/exercise-all-invented-neighbours-who-lend-tools_1503246).** It is another map, with 18 invented tools, and it is open to everybody. Download its "full backup" to have the file.
- **The four values of section 5.** One layer with one place, and the four columns that you see there.
