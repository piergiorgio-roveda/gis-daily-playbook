---
title: "The online map hides a column, but anyone can download it"
description: "Look at your online map as a stranger, find the columns that it gives away, and publish a clean one."
slug: the-online-map-hides-a-column-but-anyone-can-download-it
version: 1
---

# The online map hides a column, but anyone can download it

## Problem

You load a table in an online map and share the link. A click on a place shows only its name, in a small window: the popup.
But the map has all the columns of the table, also the phone numbers and the notes. Anyone who opens the link can download them.
In our test, a map of 20 gardens gave a stranger 20 phone numbers, and the popup showed none.

## When you need it

- You are going to share a map, and its table comes from your work.
- The table has people in it: customers, members, volunteers, owners.
- You shared a map some time ago, and you do not remember which columns it has.

You do not need it if the table has only data that everybody can read.
This play uses [uMap](https://umap.openstreetmap.fr/en/), a free site with no program to install. Ask the same question for every online map: the buttons are different.
It gives no legal advice on personal data.

## Steps

1. Read the table before you change it. Is there a row of somebody who does not want to be on the map? It can be written in a note. Delete the whole row, in a copy of the table.
2. In the same copy, delete every column that a stranger must not read. Delete it: a hidden column is still in the file.
   Keep the name of a person, or the exact place of a home, only if everybody can know it. If not, write another name, and use the position of a public place near it, such as a square or a station.
3. Save the copy as CSV, with the columns for the position: `lat` and `lon`. In some languages a spreadsheet writes a comma in the numbers.
   Open the file in a text editor: a position must look like `51.436`, with a point.
4. Log in to uMap, and choose "Create a map". With a login, a new map is a private draft: only you can see it. We did not try without a login.
5. Choose "Import data", load the clean copy, and save the draft.
6. Open "Update permissions and editors", the button with a key. In "Who can view", choose "Anyone with link", and save. Do not change other things in the same save.
   Who has the link can send it to other people. For the data, treat it as a public map.
7. Follow "How to check", before you send the link to anybody.
8. Send the link. If the map is for everybody, choose "Everyone (public)" only now. Then it is in the search of uMap, and search engines can find it.

Is a map with too many columns already online?

1. Open it, and download the full backup: "Share and download", "full backup". Keep this file in a private place. It tells you later what people could read.
2. Set the map to "Draft (private)" in "Who can view", and save. Do not change other things in the same save.
   Then open the link in a private window of the browser: it must say that the map is not available.
3. Tell the person who is responsible for these data what was online, and since when. What somebody has already downloaded does not come back.
4. Make a new map from a clean copy, with the steps above.
5. Delete the old map: "Map advanced properties", "Advanced actions", "Delete". Then send the new link.

## Snippet

It reads the full backup of one map of uMap, a file that ends with `.umap`. It writes nothing and does not use the network.
It prints every column of every layer, and the texts of the map, of the layers and of single places. It does not print the other settings, such as the rules for the colors.
A layer is a set of places. Some layers are not on the screen when the map opens, but they are in the backup.

It needs Python 3, with no other library. It does not say if a column is private: you decide.
To run it, save it as `what_is_inside.py`, and write the path of your file in `FILE`. Open a terminal in the folder of the script, and type `python what_is_inside.py`. On Windows, if `python` gives an error, type `py what_is_inside.py`.
No Python? "How to check" does not need it.

```python
import json

FILE = r"path/to/umap_backup_my-map.umap"  # change this, and keep the r before the quotes

def short(value, size):
    text = " ".join(str(value).split())
    return text if len(text) <= size else text[:size] + " [... more]"

def texts(settings, where):  # the texts in the settings of the map, of a layer or of a place
    for name, value in settings.items():
        if name != "name" and isinstance(value, str) and value.strip():
            print(f"    text of {where}, \"{name}\": {short(value, 200)}")

def look(layers):
    for layer in layers or []:
        settings = layer.get("properties") or layer.get("_umap_options") or {}
        rows = [place.get("properties") or {} for place in layer.get("features") or []]
        shown = "" if settings.get("displayOnLoad", True) else ". Not on the screen when the map opens"
        print(f"{'GROUP' if 'layers' in layer else 'LAYER'} {settings.get('name', 'with no name')}: {len(rows)} places{shown}")
        for column in dict.fromkeys(column for row in rows for column in row if column != "_umap_options"):
            values = list(dict.fromkeys(short(row[column], 40) for row in rows if row.get(column) not in (None, "")))
            print(f"    column \"{column}\": " + (" | ".join(values[:3]) or "always empty") + (" | ..." if len(values) > 3 else ""))
        texts(settings, "the layer")
        for row in rows:
            texts(row.get("_umap_options") or {}, f"the place {row.get('name', 'with no name')}")
        address = (settings.get("remoteData") or {}).get("url")
        if address:
            print(f"    MORE DATA come from another address. Open it, and look there too: {address}")
        look(layer.get("layers"))

try:
    with open(FILE, encoding="utf-8-sig") as file:
        backup = json.load(file)
except ValueError:
    backup = None
if not isinstance(backup, dict) or backup.get("type") != "umap":
    raise SystemExit("This file is not a full backup of uMap. Download it again: \"Share and download\", \"full backup\".")

settings = backup.get("properties") or {}
print("Everybody who can open the map can read all this.")
print(f"THE MAP {settings.get('name', 'with no name')}")
texts(settings, "the map")
look(backup.get("layers"))
```

For our map with too many columns it prints:

```text
Everybody who can open the map can read all this.
THE MAP Test 2, invented data: open gardens
    text of the map, "description": A test. All the gardens, the people, the phone numbers and the notes are invented.
LAYER Gardens: 20 places
    column "name": Test garden 01 | Test garden 02 | Test garden 03 | ...
    column "phone": 020 7946 0100 | 020 7946 0101 | 020 7946 0102 | ...
    column "note": Key under the blue pot | Away in August | Alone at home after 18:00 | ...
LAYER Organizers: 3 places. Not on the screen when the map opens
    column "name": Test organizer 1 | Test organizer 2 | Test organizer 3
    column "email": organizer1@example.org | organizer2@example.org | organizer3@example.org
```

It prints only three values for each column, and it cuts the long ones: then you see `...`. If a column can have free text, such as a note, read all of it in your table.

## What can go wrong

- **You hide the button "Share and download".** The data are still there. The map needs them to draw the places, so it sends them to everybody who opens it.
- **You write a short popup.** It changes what a click shows, and not what the map has.
- **You hide a layer.** A stranger can show it again, in the list of the layers. It is in the full backup too.
- **You look at the CSV file, and not at the layers.** The file has only the layers that are on the screen.
- **The phone number is in a text.** The description of the map, of a layer or of a place can have it too. The CSV file does not have these texts. The full backup has them.
- **A layer takes its data from another address.** The backup has the address, and not the data. Who reads the address can open it.

## How to check

Do not use the snippet. Look at your map as a stranger.

1. Copy the link of the map. Open it in a private window of the browser, where you are not logged in.
   There must be no button "Edit". If there is one, you are still logged in.
2. Open the list of the layers: the button "Open browser". Is there a layer in grey? It is not on the screen. Click on its eye, also for a group, until every layer is on.
3. Open "Share and download". Under "Download", choose "csv", and then "full backup".
   Is the button not there? In your usual window, edit the map, and show it for this check: "Map advanced properties", "User interface options", "Display the embed control". Then save, and open the link again.
4. Open the CSV file in a spreadsheet. Read the names of all the columns, and then the rows. Look also for the people that you left out.
5. Open the backup in a text editor. On Windows: right click, "Open with", "Notepad". It is one very long line, so use the search of the editor. Here you look for what is in the texts of the map. Search for:
   - the sign `@`, for the e-mail addresses;
   - the last four digits of some phone numbers of your first table;
   - the word `description`, and read what comes after it.

   A letter with an accent is written in another way there: `é` is `\u00e9`. So do not search for a word with an accent.

**Expected result:** the CSV file has the columns that you kept, and `Latitude` and `Longitude`. The search finds nothing that a stranger must not read.
**Failed check:** the CSV file has one more column, or the search finds a value. Set the map to "Draft (private)" and save. Then make a new map from a clean copy, and delete this one.

This check looks at one map on one day. It does not tell you who has already downloaded the data.

Do you want to try it first? There is an [exercise](https://umap.openstreetmap.fr/en/map/exercise-all-invented-neighbours-who-lend-tools_1503246) on uMap: an invented map that looks clean, with six questions and the answers. You do not need it to use the play.

## Tested with

- Tools: uMap 4.0.0b6 on umap.openstreetmap.fr, with an account, in Chrome on Windows 11. The snippet in Python 3.13.
- We downloaded the data in another browser, with no account. There we also showed the hidden layers, and the CSV file then had their columns.
- Data: all invented. 20 gardens in a park of London, 3 organizers in a layer that is not on the screen, and some more layers for the difficult cases. The phone numbers are from the ones that the United Kingdom reserves for films and books.
- Not tested: a map made without an account, a layer with data from another address of the web, other sites for online maps, Linux and macOS.
- Date: 2027-01-01
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-online-map-hides-a-column-but-anyone-can-download-it.md)
