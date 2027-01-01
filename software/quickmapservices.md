---
title: "QuickMapServices, background maps for QGIS"
description: "What it adds to QGIS, and what happened when we put a background map under 20 places and printed a page."
slug: quickmapservices
version: 1
kind: plugin
repository: nextgis/quickmapservices
checked: 2027-01-01
---

# QuickMapServices, background maps for QGIS

A plugin of QGIS: you choose a background map from a menu, and it goes under your layers. You do not write any address.
Each map belongs to somebody else, with its own rules. You must write its credit on your page yourself.

## Use it for

- A background map under your data, on the screen or on a page.
- A search among many public maps, when you do not know their address.

Not for work without the internet: the maps stay on their servers.
For a map inside a web page, see the card of [MapLibre GL JS](maplibre-gl-js.md).

## At a glance

| | |
|---|---|
| Who makes it | [NextGIS](https://nextgis.com/) |
| What you need | QGIS 3.32 or later, and the internet. No account |
| Where it is | install it from "Plugins", "Manage and Install Plugins". Then look in the menu "Web", "QuickMapServices" |
| Price | we found no price for the plugin in its guide. Each map has its own rules, also on the price |
| License | GPL, version 2 or later, for the plugin. See its [LICENSE file](https://github.com/nextgis/quickmapservices/blob/master/LICENSE). It does not cover the maps. We are not lawyers: read it at the source |
| Guide | [the page of NextGIS](https://docs.nextgis.com/docs_ngqgis/source/qms.html), in English |
| Where to ask | [issues](https://github.com/nextgis/quickmapservices/issues) for errors, [forum](https://community.nextgis.com) for questions |

## What we counted

Counted on 2027-01-01, from the public pages of the project on GitHub. The last 12 months are the year 2026.

| Fact | Value | Where |
|---|---|---|
| Last release | 1.5.6, 2026-12-09 | [releases](https://github.com/nextgis/quickmapservices/releases) |
| Releases in the last 12 months | 13 | [releases](https://github.com/nextgis/quickmapservices/releases) |
| Changes in the last 12 months | 59, none of them from bots, programs that work alone | [changes](https://github.com/nextgis/quickmapservices/commits) |
| People who made them | 3 with at least one change. This is not the size of the team | [changes](https://github.com/nextgis/quickmapservices/commits) |
| Archived by its owner, so with no more changes | no | [repository](https://github.com/nextgis/quickmapservices) |

These numbers say how much the project changes. They do not say if a map of its menu will be there tomorrow.

## What we tried

20 invented places in Vienna, over three maps of the menu. Two are of [basemap.at](https://basemap.at/en/), which covers only Austria: "STANDARD" and "HIGH DPI". The third is [OpenTopoMap](https://opentopomap.org/). Then a page for each one, saved as a picture at 300 dpi. Version 1.5.6, in QGIS 4.2.3 on Windows 11, with a new profile: no other plugin and no setting of ours.

- **The menu is ready after the installation.** It has 65 maps in 12 groups. Some have only names, traffic or paths, to put over another map. A panel searches more maps in a catalog. The map went under our layer, and the place on the large wheel of the Prater was on the wheel.
- **With a layer in degrees the map looks stretched.** QGIS takes the coordinate system of the project from your first layer. Our places were in EPSG:4326, and the map was 1.5 times too wide. This is for Vienna: the number grows away from the equator. Give the project the UTM zone of your area. EPSG:3857, the system of web maps, looks right but measures wrong: see [the play on areas](../plays/the-area-looks-right-but-it-is-almost-double.md).
- **The page is not what you see on the screen.** These maps are made of small squares, the tiles, and for the page QGIS took the tiles of another zoom. At 1:10,000 the capital letters of basemap.at were about 0.7 mm high on the page, and 1.4 mm on our screen. "HIGH DPI" had the same letters as "STANDARD". OpenTopoMap drew the buildings in another way. Another screen or another scale can give another result.
- **The credit does not go on the page by itself.** In version 1.5.6, 23 of the 65 maps of the menu give their credit to the layer. For these, write `[% array_to_string(map_credits()) %]` in a label of the layout. Then turn on "Render as HTML". For the other 42 the label stays empty, with no message. In both cases compare it with what the website of the map asks.
- **The background map works without the plugin, but not without the internet.** In a QGIS without the plugin the map was there. Without the internet its place was white. QGIS showed two messages on other things, and none on the map.

We did not try "OSM Standard", the map of openstreetmap.org. [Its rules](https://operations.osmfoundation.org/policies/tiles/) do not allow a program that moves the map by itself, and our trial is one. For a person who looks at the map, read what they say.

## Before you choose it

- Which map do you need, and what do its rules say on printing, on selling and on the credit? The menu has the maps of large companies too, and each one has its own terms.
- Who receives the project? Will they have the internet when they open it?
- Do you need the map without the internet? Then look for one that its owner lets you download.
- Is the map for the screen or for paper? At which scale, and from how far will people read it?
- Will you deliver the same page again in a year? A map on a server changes, and it can stop.
- Do you need the plugin for only one map? QGIS can keep an address by itself, in "XYZ Tiles" of the Browser panel.

## Checked with

- Program: QuickMapServices 1.5.6, from [the plugins of QGIS](https://plugins.qgis.org/plugins/quick_map_services/)
- Tools: QGIS 4.2.3 with a new profile, on Windows 11. The screen had 142 dots per inch, and the page 300
- Maps: basemap.at, CC BY 4.0. OpenTopoMap, CC BY-SA, with data of OpenStreetMap contributors and SRTM
- Counted again with: the search of GitHub, for the changes. The releases and the people have one count only
- Not checked: the other 62 maps, QGIS 3, Linux and macOS, a real printer, the code of the plugin and its security
