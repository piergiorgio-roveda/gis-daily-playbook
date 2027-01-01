# How we checked the card on MapLibre GL JS

This page shows some of the checks behind the [card](../software/maplibre-gl-js.md), with our mistakes.
Each number comes from a real run on 1 January 2027. You do not need this page to use the card.

A separate reader, an agent that did not know the card, used it to help three invented people, and then repeated our trial. It found 15 defects.

## 1. We counted ten changes, because we had asked for ten

An old review on our site said that the project had 10 changes in 90 days, and that the work had stopped. Its program asked GitHub for the last ten changes, and did not read the next pages of the list.

![Bars with the changes of MapLibre GL JS before 28 March 2026. In 90 days: 10 in the old review, 275 counted again. In 30 days: 10 in the old review, 111 counted again.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/software-maplibre-gl-js/v1/01-ten-is-a-limit.svg)

Now a script reads the list to its last page, and compares the result with the search of GitHub. For the year 2026 both give 1,728 changes. If a page is missing, the script stops and gives no number.

## 2. Another page of GitHub gives other numbers

Our first second count used the weekly statistics of GitHub. For the same weeks, from 4 January to 26 December 2026, we found:

| What we counted | The list | The weekly statistics |
|---|---|---|
| Changes | 1,699 | 2,373 |
| People, without the bots | 177 | 109 |

For the people we know the main reason: the statistics stop at 500 people, and 72 of our 177 are not among them.
For the changes we do not know it. Many changes name more than one author, and the statistics can count them in another way. This is our guess, and we did not prove it.
The search of GitHub gives 1,699 too, so the card uses the list.

## 3. We wrote "no error", and we had not looked everywhere

We saved the same 20 places in metres, and the map was empty. The draft of the card said: "There was no error in the browser."
MapLibre reads the files in a second program of the page, called a worker. Our test did not read its messages. The reader looked there, and found one. Then we repeated all the cases:

![A table with five tests of the same page. With the file in degrees the map has 20 places. With the file in metres, with the page opened from a folder, and without WebGL2 it has none. The visitor sees an empty map, and only the console gives a reason.](https://geo-source.ams3.digitaloceanspaces.com/gis-daily-playbook/software-maplibre-gl-js/v1/02-what-the-visitor-sees.svg)

```text
metres, whole world        0 places   warning: Geometry exceeds allowed extent, reduce your vector tile buffer size
metres, moved to them      0 places   Error: Invalid LngLat latitude value: must be between -90 and 90
degrees, moved to them    20 places   no message
```

The card now says that the visitor sees no message, and that the console has one. No message names the coordinate system.

## 4. The manager found no answer

One of the three invented people had to approve the program for a product. She asked what it costs and if it is secure. The draft of the card said nothing about the two.
Now the card has a line for the price, and it says that we did not check the security. The draft also forgot to say that somebody must write code.

## What these checks do not say

- We did not try a real phone. Chrome imitated a small screen and the tap.
- We tried one browser, one version and one small file. We did not try a background map with streets, or a large file.
- We did not read the code of the program, and we did not check its security.
- The number of people has one count only. A person with two accounts counts twice.
- The last corrections were not given to another reader.

Tools: MapLibre GL JS 6.23.1, Chrome 159 without a window, Node.js 24, on Windows 11.
Data: all the places are invented. The numbers of the project come from its public pages on GitHub. We saved no name of a person.

## Make the data again

This repo has no data files. This code makes the page and the two files with places. It writes three new files in `FOLDER`. It needs only Python 3, and it does not use the network.

```python
import json
import math
from pathlib import Path

FOLDER = Path("path/to/empty-folder")  # change this

notes = ["Key under the blue pot", "Away in August", "Alone at home after 18:00", "Asked us not to share the address", "Alarm off until Sunday"]
gardens = [(-0.284 + 0.005 * (n % 5), 51.436 + 0.003 * (n // 5), {"name": f"Test garden {n + 1:02d}", "phone": f"020 7946 {100 + n:04d}", "note": notes[n % 5]}) for n in range(20)]

def degrees(lon, lat):
    return [round(lon, 3), round(lat, 3)]

def metres(lon, lat):  # EPSG:3857
    return [round(math.radians(lon) * 6378137, 1), round(math.log(math.tan(math.pi / 4 + math.radians(lat) / 2)) * 6378137, 1)]

for name, change in (("degrees", degrees), ("metres", metres)):
    places = [{"type": "Feature", "geometry": {"type": "Point", "coordinates": change(lon, lat)}, "properties": garden} for lon, lat, garden in gardens]
    (FOLDER / f"{name}.geojson").write_text(json.dumps({"type": "FeatureCollection", "features": places}), encoding="utf-8")

(FOLDER / "index.html").write_text("""<!doctype html>
<meta charset="utf-8">
<title>Open gardens, invented data</title>
<link rel="stylesheet" href="https://unpkg.com/maplibre-gl@6.23.1/dist/maplibre-gl.css">
<div id="map" style="height: 95vh"></div>
<script type="module">
  import * as maplibregl from 'https://unpkg.com/maplibre-gl@6.23.1/dist/maplibre-gl.mjs';
  const map = new maplibregl.Map({ container: 'map', style: { version: 8, sources: {}, layers: [] }, center: [-0.274, 51.4405], zoom: 14 });
  map.on('load', () => {
    map.addSource('places', { type: 'geojson', data: './degrees.geojson' });
    map.addLayer({ id: 'places', type: 'circle', source: 'places', paint: { 'circle-radius': 8, 'circle-color': '#1f6f8b' } });
    map.on('click', 'places', (event) => new maplibregl.Popup().setLngLat(event.lngLat).setText(event.features[0].properties.name).addTo(map));
  });
</script>
""", encoding="utf-8")
```

- **To see the page,** run `python -m http.server` in the folder, and open `http://localhost:8000`. The page takes MapLibre from `unpkg.com`.
- **To see the empty map,** write `metres.geojson` in the page in place of `degrees.geojson`. Then open the console of the browser.
- **Our page is a little longer.** It also shows the demo background map of the project, and it can move the map to the places.
- **To count the changes again,** open the [search of GitHub](https://github.com/search?q=repo%3Amaplibre%2Fmaplibre-gl-js+committer-date%3A2026-01-01..2026-12-31&type=commits). It can ask you to sign in.
