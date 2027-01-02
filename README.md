# gis-daily-playbook

Practical plays for everyday GIS work: data, maps, plans, deliveries.

Each play starts from a real problem and gives you the steps, a snippet
and a way to check the result. Follow it by hand or with your agent:
Claude Code, Codex, Kimi Code.

## When it helps

Many GIS errors give no warning. The work looks finished, and the person
who receives it finds the problem. These plays help you find it first.

| You have just... | Ask yourself | Play |
|---|---|---|
| received a request for a map | Which choices are hidden in it? | [The map is right, but it answers another question](plays/the-map-is-right-but-it-answers-another-question.md) |
| converted or reprojected a layer | Is each shape still on the right record? | [The row count is right, the geometry is wrong](plays/the-row-count-is-right-the-geometry-is-wrong.md) |
| joined a table to a layer | Why are some records empty? | [The join runs, but some records stay empty](plays/the-join-runs-but-some-records-stay-empty.md) |
| opened a table with coordinates | Are all the points where they should be? | [The points are all there, but some are in the ocean](plays/the-points-are-all-there-but-some-are-in-the-ocean.md) |
| found a list of places that somebody saved years ago | Which ones do you check first? | [The list is two years old, and some shops are gone](plays/the-list-is-two-years-old-and-some-shops-are-gone.md) |
| read a value for a small site from a raster | Is the cell larger than the site? | [The value is exact, but the cell is bigger than the site](plays/the-value-is-exact-but-the-cell-is-bigger-than-the-site.md) |
| exported to a Shapefile | Did the table change? | [The Shapefile export runs, but the table changed](plays/the-shapefile-export-runs-but-the-table-changed.md) |
| prepared a file for someone else | Can they do their job with it? | [The file opens, but it is wrong for the next job](plays/the-file-opens-but-it-is-wrong-for-the-next-job.md) |
| received a layer that is near its place, but not on it | Is the label of the CRS wrong? | [The layer is in the right city, but 200 metres away](plays/the-layer-is-in-the-right-city-but-200-metres-away.md) |
| hidden the repeated points of a layer | Is every address still on the map? | [One point for each address, and some addresses disappear](plays/one-point-for-each-address-and-some-addresses-disappear.md) |
| compared a few places with a very large file | Does QGIS need seconds or an hour? | [One small area, and QGIS reads the whole file](plays/one-small-area-and-qgis-reads-the-whole-file.md) |
| found that a site touches no constraint | Did someone study that land? | [No overlap does not mean no constraint](plays/no-overlap-does-not-mean-no-constraint.md) |
| counted the people in a circle or a zone | Did the line cut the people too? | [The map stops at the circle, but the count does not](plays/the-map-stops-at-the-circle-but-the-count-does-not.md) |
| drawn a circle to say what is near | Is it near on foot too? | [The circle says near, but the walk is long](plays/the-circle-says-near-but-the-walk-is-long.md) |
| colored a map by a number | Do the colors say what the data say? | [Same data, two maps, and each one tells another story](plays/same-data-two-maps-and-each-one-tells-another-story.md) |
| calculated areas or densities | Is this number real? | [The area looks right, but it is almost double](plays/the-area-looks-right-but-it-is-almost-double.md) |
| made an online map from a table | What can a stranger download from it? | [The online map hides a column, but anyone can download it](plays/the-online-map-hides-a-column-but-anyone-can-download-it.md) |
| decided to publish a project | Is there a password inside? | [Before you make a GIS repo public](plays/before-you-make-a-gis-repo-public.md) |
| received your project back from an agent or a colleague | What else did they change? | [The agent says done, but what did it change?](plays/the-agent-says-done-but-what-did-it-change.md) |
| stopped work with an agent | Will it know where to start tomorrow? | [A plan your agent can resume tomorrow](plays/a-plan-your-agent-can-resume-tomorrow.md) |

The collection is small and grows one problem at a time.

## Open geodata

Do you need data to start from? Each [data card](geodata/README.md) says what is inside an open dataset, before you download it.
We open the file and count: what is good, what is missing, and which license it has.
You can look for a card by area or by theme. The data stay with their publisher.

## GIS software

Do you have to choose a program? Each [software card](software/README.md) says what you need before you start, and what happened when we tried it.
We count the facts and give no marks. There are two cards: [MapLibre GL JS](software/maplibre-gl-js.md), for maps inside your own web page, and [QuickMapServices](software/quickmapservices.md), for background maps in QGIS.

## Nothing to install

No plugins, no hooks, no scripts that run on their own. Code lives inside
the Markdown files.

**Read a snippet before anyone runs it.** An agent that reads a play may also
run the code it finds there. Read the snippet yourself first, then tell your
agent what it may do.

## How to use a play

1. Pick the play that matches your problem.
2. Read it to the end, including "What can go wrong".
3. Copy only what you need into your own project.
4. Follow "How to check" and compare the result.

## What is in a play

| Section | What it gives you |
|---|---|
| Problem | What goes wrong in real work, and what it costs |
| When you need it | The signs that this is the right play |
| Steps | What to do, in order, by hand or with an agent |
| Snippet | Short code, with what it reads, writes or deletes |
| What can go wrong | The real mistakes, and what to do about them |
| How to check | A check that does not depend on the snippet |
| Tested with | Tools, open data and date of the test |

Each play has a version number. It goes up by one at every published change.

## Take part

Do you have a GIS problem that comes back every week? Did a play not work for you?
[Open an issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/new/choose) and describe it.

Issues and comments are public. Do not write client names, passwords or real client data.
How the work goes from an issue to a play is in [CONTRIBUTING.md](CONTRIBUTING.md).
What comes next is in [ROADMAP.md](ROADMAP.md).
How the finished steps went is in [STORYBOARD.md](STORYBOARD.md).

## Who writes this

Piergiorgio Roveda, urban planner and GIS developer. More at
[cityplanner.biz](https://cityplanner.biz).

## License

Text: CC BY 4.0. Code snippets: MIT.
