---
title: "MapLibre GL JS, maps inside your own web page"
description: "What it does, what you need before you start, and what happened when we put 20 places on a page with it."
slug: maplibre-gl-js
version: 1
kind: web-map
repository: maplibre/maplibre-gl-js
checked: 2027-01-01
---

# MapLibre GL JS, maps inside your own web page

A library for people who write web pages: it draws a map that the visitor of the page can move, zoom and click.
It draws your places without an account and without a key. The background map, with the streets, is not included: you choose where it comes from.

## Use it for

- A page of your own with your places on it, and a small window when the visitor clicks.
- A map with your colors and your texts, on a large and on a small screen.

Not for a map without writing code: that is the work of another kind of tool, for example uMap.
If you use one, [this play](../plays/the-online-map-hides-a-column-but-anyone-can-download-it.md) shows how to share the map without its private columns.

## At a glance

| | |
|---|---|
| Who makes it | [the MapLibre project](https://maplibre.org/) |
| What you need | a person who writes HTML and JavaScript, a web page that you can change, and a place to publish it. For a map with streets, also a service for the background map |
| What the visitors need | a browser with WebGL2, the part that draws fast graphics |
| Price | we found no price for the program in its guide. The service of the background map can have one |
| License | BSD-3-Clause, in [LICENSE.txt](https://github.com/maplibre/maplibre-gl-js/blob/main/LICENSE.txt). It lets you use and distribute the program, with three conditions. It does not mention paid products. The same file has the notes for the code of other projects. We are not lawyers: read it at the source |
| Guide | [documentation and examples](https://maplibre.org/maplibre-gl-js/docs/), in English |
| Where to ask | [discussions](https://github.com/maplibre/maplibre-gl-js/discussions) for questions, [issues](https://github.com/maplibre/maplibre-gl-js/issues) for errors |

## What we counted

Counted on 2027-01-01 for the whole year 2026, from the public pages of the project on GitHub.

| Fact | Value | Where |
|---|---|---|
| Last release | 6.23.1, 2026-12-21 | [releases](https://github.com/maplibre/maplibre-gl-js/releases) |
| Releases in the last 12 months | 43. There are 23 more that were only for tests | [releases](https://github.com/maplibre/maplibre-gl-js/releases) |
| Changes in the last 12 months | 1,728. Of these, 987 come from bots, programs that work alone | [changes](https://github.com/maplibre/maplibre-gl-js/commits/main) |
| People who made them | 180 with at least one change, without the bots. This is not the size of the team | [changes](https://github.com/maplibre/maplibre-gl-js/commits/main) |
| Archived by its owner, so with no more changes | no | [repository](https://github.com/maplibre/maplibre-gl-js) |

These numbers say how much the project changes. They do not say if it is good for your page.

## What we tried

One web page with 20 invented gardens in a GeoJSON, a text file with places that web maps read. A click shows the name of the garden. Version 6.23.1, in Chrome 159 on Windows 11.

- **There is no program to install.** The page takes three files from a public address: about 0.4 MB to download, compressed. All the 20 places were on the map, and the click showed the right name. A tap worked too, on a small screen that Chrome imitates. We did not use a real phone.
- **The page must come from a web server.** Opened from a folder of the computer, it showed no places, because the browser does not let it read the file.
- **Without a background map the places are on white.** With the demo background map of the project you see the countries. Near the places it has no streets, only one color. For streets you need another service, with its own rules. We did not try one.
- **With a file in metres the map is empty, and the visitor sees no message.** We saved the same 20 places in EPSG:3857, a coordinate system in metres. They were not on the map, in any part of the world. Only the console, the page of the browser for developers, had a line. It did not name the coordinate system. Export the file in degrees, EPSG:4326: see [this play](../plays/the-file-opens-but-it-is-wrong-for-the-next-job.md).
- **The visitor receives the whole file.** Our click shows only the name, but the file has 20 phone numbers and 20 notes too, and anyone can open it. Put in the file only what everybody can read.
- **Without WebGL2 the space of the map stays empty.** We turned off the fast graphics of Chrome. The library gives a clear message, but only in the console. The page can catch it and show its own text.

## Before you choose it

- Who will change the page when a new version comes? Version 6 is loaded in a new way. A page that asks for the "latest" version, and not for a number, can stop: read [the guide from version 5 to 6](https://maplibre.org/maplibre-gl-js/docs/guides/v5-to-v6-migration-guide/).
- Which background map will you use, and what does its service ask: a key, a price, a credit on the map?
- Do your visitors use old computers, or browsers where WebGL2 is off?
- How large is your file? The browser reads all of it. The project has [a guide for large files](https://maplibre.org/maplibre-gl-js/docs/guides/large-data/).
- In which format are your places? We tried only a GeoJSON, not a Shapefile.
- Who writes the page, and who answers when it does not work?

## Checked with

- Program: MapLibre GL JS 6.23.1, from `unpkg.com`, the address that its guide uses
- Tools: Chrome 159 without a window, with an empty profile, on Windows 11
- Counted again with: the search of GitHub, for the changes. The releases and the people have one count only
- Not checked: a real phone, other browsers, a background map with streets, large files, the code of the program and its security
