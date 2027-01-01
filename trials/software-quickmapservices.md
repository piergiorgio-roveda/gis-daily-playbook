# How we checked the card on QuickMapServices

This page shows some of the checks behind the [card](../software/quickmapservices.md), with our mistakes.
Each number comes from a real run on 1 January 2027. You do not need this page to use the card.

A separate reader, an agent that did not know the card, used it to help three invented people, and measured our claims again. It found 14 defects.

## 1. We counted 63 maps with a credit, and they are 23

The plugin has a small file for each map, with a line for the credit. In many files the line is there, and it is empty:

```text
copyright_text =
copyright_link =
terms_of_use =
```

Our first count read the next line as the credit, so it found one almost everywhere. The reader counted 23. We counted again and found 33: in ten files the text is two quotes with nothing inside.

![Three bars for the 65 maps of the plugin. Our first count gives 63 maps with a credit, the second one 33, and the right count 23.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/software-quickmapservices/v1/01-three-counts.svg)

The number decides what you do. For 42 maps, a label that asks QGIS for the credit stays empty, and no message tells you.

## 2. Our test of the credit was wrong too

QGIS has a function that writes the credits of a map on the page, `map_credits`. We tried it, and the label was empty. So we almost wrote that it cannot be done.
Before that we made a control: a layer with a credit of ours. The label was empty again, so the test was wrong, not QGIS. The function gives a list, and a label needs a text:

```text
[% map_credits('Map') %]                    (nothing)
[% array_to_string(map_credits('Map')) %]   Data source: <a href="https://www.basemap.at/">www.basemap.at</a>
```

The second line works. The credit of basemap.at has a link inside, so the label also needs "Render as HTML".

## 3. Without the internet the map was still there, and it was not true

We opened the project, then we closed the network, and we opened it again. The map was there. We had closed the door after QGIS had entered: it still had an open connection and the tiles in its memory.
In a new QGIS, with no internet from the start, the place of the map was white:

![A table with four results. The credit is not on the map or on the page. The tiles have zoom 16 on the screen and 17 on the page. In a QGIS without the plugin 96% of the map has a color. Without the internet it is 0%.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/software-quickmapservices/v1/02-after-one-click.svg)

## 4. Two measures that looked right

- **The stretched map.** Our first layer was in degrees, and the map was 1.5 times too wide. In the first picture it looked normal to us. We saw it only next to the same map in metres. The reader measured the places in the two pictures: 1.498.
- **The size of the letters.** To compare the screen with the page, we took 96 dots per inch for the screen. Ours has 142. So our first picture compared two different pieces of ground. The size of a pixel is now read from the file that QGIS saves.

## What we left out

The menu has the map of openstreetmap.org too. We read [its rules](https://operations.osmfoundation.org/policies/tiles/) before the trial: they do not allow a program that moves the map by itself. Our trial is one, so we used a second map of basemap.at.

## What these checks do not say

- We tried 3 of the 65 maps, one city, one scale and one version of QGIS.
- We saved the page as a picture. We did not use a real printer.
- The place on the large wheel of the Prater was on the wheel. We saw it in the pictures, and we did not measure it.
- We did not read the code of the plugin for its security.
- The last corrections were not given to another reader.

Tools: QGIS 4.2.3 with a new profile, QuickMapServices 1.5.6, Python 3.13 and Node.js 24, on Windows 11.
Maps: basemap.at, CC BY 4.0. OpenTopoMap, CC BY-SA, with data of OpenStreetMap contributors and SRTM. They are not in this repo.
Data: all the places are invented, but the position of the large wheel.

## Make the data again

This repo has no data files. This code makes the file with the 20 places. It writes one new file in `FOLDER`. It needs only Python 3, and it does not use the network.

```python
import json
from pathlib import Path

FOLDER = Path("path/to/empty-folder")  # change this

WHEEL = (16.3959, 48.2166)  # the large wheel of the Prater, in Vienna
places = [(f"Test place {n + 1:02d}", WHEEL[0] - 0.009 + 0.0045 * (n % 5), WHEEL[1] - 0.005 + 0.0033 * (n // 5)) for n in range(19)] + [("Test place 20, the wheel", *WHEEL)]
features = [{"type": "Feature", "geometry": {"type": "Point", "coordinates": [round(lon, 4), round(lat, 4)]}, "properties": {"name": name}} for name, lon, lat in places]
(FOLDER / "places.geojson").write_text(json.dumps({"type": "FeatureCollection", "features": features}), encoding="utf-8")
```

- **The stretched map.** Open `places.geojson` in an empty project, then choose "STANDARD" in "Web", "QuickMapServices", "BasemapAT". Look at a street name. Then set the project to EPSG:32633.
- **The page.** Make a layout with a map of 160 x 110 mm at 1:10,000, and export it as an image at 300 dpi.
- **The project without the internet.** Save it, close QGIS, turn off the network, and open it again.

This code counts the maps and their credits. It reads the .zip file of the plugin, from [its page](https://plugins.qgis.org/plugins/quick_map_services/), and writes nothing:

```python
import configparser
import zipfile

ZIP = "path/to/quick_map_services.zip"  # change this

credits = []
with zipfile.ZipFile(ZIP) as pack:
    for name in pack.namelist():
        if "/data_sources/" in name and name.endswith("metadata.ini"):
            file = configparser.ConfigParser(interpolation=None, strict=False)
            file.read_string(pack.read(name).decode("utf-8-sig"))
            credits.append(file.get("license", "copyright_text", fallback="").strip().strip("\"'").strip())
print(len(credits), "maps,", sum(map(bool, credits)), "with a credit")
```
