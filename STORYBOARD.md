# Storyboard

How the work in this collection went, one story for each finished step. The newest is first.
Each story has the same four scenes: the problem, what we did not expect, the result, and what is still open.

What comes next is in the [roadmap](ROADMAP.md).

## 2027-01-02: The list is two years old, and some shops are gone

**In one line:** In two years few shops of our list were gone. For many others nobody had changed anything on the map, so nobody can say if they are still there.

1. **The problem.** You use again a list of shops that you saved for another job. All the points are on the map, and nothing says that the list is old.
2. **What we did not expect.** In the centre of Turin only 61 of 648 shops were different. It was not good news: nobody had changed anything for 374 of the others.
   We were wrong two times. We wrote, also in our public issue, that some shops had been drawn again. A separate reader, an agent that did not know the play, found that most of them were two times in the old list.
   And we wrote that OpenStreetMap cannot say that a shop has closed. It can.
3. **The result.** A snippet for QGIS that writes one word next to each shop, from "marked as closed" to "checked since", so you know where to start. An exercise shows why the answer is a range, and not one number.
4. **Still open.** We did not call the shops, and we did not go there. We did not try a list that comes from another source.

**Links:** [play](plays/the-list-is-two-years-old-and-some-shops-are-gone.md),
[how we tested](trials/the-list-is-two-years-old-and-some-shops-are-gone.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/55).

## 2027-01-01: The card of QuickMapServices

**In one line:** One click puts a map under your data. On the page its letters were half as large as on our screen, and its credit was not there.

1. **The problem.** You choose a background map on the screen, and you deliver a page. Nothing tells you that the page has another drawing, or that the owner of the map asks for a credit.
2. **What we did not expect.** We counted the maps with a credit, and we were wrong two times: 63, then 33. They are 23 of 65. A separate reader, an agent that did not know the card, found the first error.
   We also closed the internet and the map was still there. It was not true: QGIS had kept it in its memory.
   And one map stayed out. The rules of openstreetmap.org do not allow a program that moves the map by itself, and our trial is one.
3. **The result.** A card with facts, a small trial in Vienna, and the line that writes the credit on the page. It works only for the maps that have one.
4. **Still open.** We tried 3 maps of 65, and no real printer. A map on a server can change tomorrow.

**Links:** [card](software/quickmapservices.md),
[how we checked](trials/software-quickmapservices.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/53).

## 2027-01-01: The first card of a GIS program

**In one line:** Our old review said that a program had 10 changes in 90 days. They were 275, and the review did not say what happens when you use it.

1. **The problem.** You must choose a program, and you look at its stars and its last change. They do not say what you need before you start, or what your visitors will see.
2. **What we did not expect.** The wrong number was ours: we had asked for the last ten changes, and had counted ten.
   Then we wrote that an empty map gave no error. A separate reader, an agent that did not know the card, found the message in a place where we had not looked.
   The same reader helped an invented manager, who asked for the price and the security. Our draft said nothing about the two.
3. **The result.** A new section with one card, on MapLibre GL JS. It has facts with a date and a link, a small trial, and questions in place of a mark.
4. **Still open.** One program is not a comparison. We did not try a real phone, a background map with streets, or a large file, and we do not check if a program is secure.

**Links:** [card](software/maplibre-gl-js.md),
[how we checked](trials/software-maplibre-gl-js.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/51).

## 2027-01-01: The online map hides a column, but anyone can download it

**In one line:** A click on our map showed only the name of each garden. A stranger downloaded 20 phone numbers from it, because the map has the whole table.

1. **The problem.** You load a table in an online map and share the link. The popup shows only the name, so the map looks clean. But everybody who opens it can download all the columns.
2. **What we did not expect.** We hid nothing: on uMap the popup shows only the name from the start, so the author has no reason to think of the other columns.
   Our first advice was wrong too. We said to delete the column with the notes, and one note said "Asked us not to share the address". The note disappeared, and the place went on the map.
   A separate reader, an agent that did not know the play, found it. Then we made the same mistake again in our clean table.
3. **The result.** Steps to publish a clean map, and steps for a map that is already online. A check that you do in your browser, as a stranger, and a snippet that lists everything in the backup of your map.
   There is also a small invented map where you can try it first.
4. **Still open.** We tried one site, uMap, with an account. Other sites have other buttons. We do not know who has already downloaded the data of a map.

**Links:** [play](plays/the-online-map-hides-a-column-but-anyone-can-download-it.md),
[how we tested](trials/the-online-map-hides-a-column-but-anyone-can-download-it.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/49).

## 2027-01-01: The value is exact, but the cell is bigger than the site

**In one line:** A flat playground has a slope of 23.369787%, because one cell of the raster is 100 metres wide and the playground is 17.

1. **The problem.** You click on a raster to read the height or the slope of a small site. The number has many decimals, and it describes the ground around the site too.
2. **What we did not expect.** More cells do not always help. With cells of 100 metres the slope of a large site is about 7 points too low, and a mean of many cells keeps the error.
   Our first table said the opposite, because it put small and large cells together. A separate reader, an agent that did not know the play, found it.
   Our own test data were wrong too: GDAL had made the large cells from a reduced copy inside the file, with no warning.
3. **The result.** A snippet that counts how many cells are completely inside each site, and says what you can write for a height and for a slope. Sometimes the answer is "not known".
4. **Still open.** We made the large cells ourselves, from a real model with cells of 2 metres. We did not try a product that has large cells from its publisher, and we tried only height and slope.

**Links:** [play](plays/the-value-is-exact-but-the-cell-is-bigger-than-the-site.md),
[how we tested](trials/the-value-is-exact-but-the-cell-is-bigger-than-the-site.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/45).

## 2026-12-31: The points are all there, but some are in the ocean

**In one line:** An empty cell became a zero before the table came to you. The count is right, and some of your points are in the ocean, in France or in Gabon.

1. **The problem.** You open a table with coordinates, and the layer has as many points as the table has rows. Nothing tells you that some of them are at 0,0.
2. **What we did not expect.** We thought that QGIS made the zero. It does not: the zero is already in the file, for example because a sheet took an empty cell from another sheet.
   With only one zero the point can be on land, and it looks like a real place.
   Our first snippet missed a zero that somebody had rounded, and it called wrong a good point near Greenwich. Two separate readers, agents that did not know the play, found these errors and an instruction that was wrong.
3. **The result.** A snippet that lists each zero, compares it with the other points, and selects the ones that are very probably wrong. The steps keep these records apart, and say how many have no position.
4. **Still open.** We did not find a public table with this error. The snippet does not see a zero that was born in metres, if the layer is now in degrees.

**Links:** [play](plays/the-points-are-all-there-but-some-are-in-the-ocean.md),
[how we tested](trials/the-points-are-all-there-but-some-are-in-the-ocean.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/43).

## 2026-12-31: The circle says near, but the walk is long

**In one line:** Around one bus stop of Bologna, 714 buildings are in the circle of 500 metres, and 254 are within 500 metres on foot.

1. **The problem.** You draw a circle around a stop, a school or a park, and you write what is "within 500 metres". People walk along the streets, and the circle goes over rails and rivers.
2. **What we did not expect.** The rails are only a part of it. In an invented town with a perfect grid and no obstacle, a third of the homes in the circle are too far on foot.
   The tools of QGIS found no way for 927 buildings, because the platform of a stop is not joined to the roads. They gave no warning. Our first snippet had the same fault with streets that cross without a common point: a separate reader, an agent that did not know the play, found it.
3. **The result.** A snippet that measures the walk to each building and shows where the roads are not joined. The play gives a range next to the number, and a rule to compare two places.
4. **Still open.** Nobody walked there. A passage can be missing in the map, and only a person in the place can tell.

**Links:** [play](plays/the-circle-says-near-but-the-walk-is-long.md),
[how we tested](trials/the-circle-says-near-but-the-walk-is-long.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/39).

## 2026-12-30: The agent says done, but what did it change?

**In one line:** You ask for two small changes in a QGIS project. The map looks right, and seven other things are different. A copy of the project does not always protect the original data.

1. **The problem.** An agent, a colleague or a supplier gives you back a project and says "done". You see what you asked for. Nothing tells you about the rest.
2. **What we did not expect.** Our own first steps were not safe. We said to save the paths as "Relative", and the copy still opened the files of the office. Our check by hand said that this copy was safe.
   A separate reader, an agent that did not know the play, found both. A second one deleted the rows of a table that no layer opens, and our snippet said "Differences: 0".
3. **The result.** Steps to make a copy that cannot touch the original data, and a snippet that lists what is different, record by record. We gave the same request to a real agent, one time, and it changed only what we asked.
4. **Still open.** We did not try a database. The snippet does not compare everything, and the play says what is missing.

**Links:** [play](plays/the-agent-says-done-but-what-did-it-change.md),
[how we tested](trials/the-agent-says-done-but-what-did-it-change.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/35).

## 2026-12-29: Same data, two maps, and each one tells another story

**In one line:** The groups behind the colors decide what people see. With the same table, 66 of 330 towns have the darkest color, or 4, or 2.

1. **The problem.** You press "Classify" and the program puts the values in groups. There are several ways to do it, and usually nobody chooses one or writes it on the map.
2. **What we did not expect.** QGIS counts an empty value as 0 when it makes the groups, with no warning. And one infinite value in the data closes QGIS when you choose "Natural Breaks".
   We typed round limits by hand, and Bologna lost its color: the window rounds the highest value. Two separate readers, agents that did not know the play, found the last two.
3. **The result.** A snippet that says how many places change color with another way, and a table to choose the way from what the reader must see. Two maps get the same limits.
4. **Still open.** We did not ask real people what they understand from the four maps.

**Links:** [play](plays/same-data-two-maps-and-each-one-tells-another-story.md),
[how we tested](trials/same-data-two-maps-and-each-one-tells-another-story.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/33).

## 2026-12-29: The map stops at the circle, but the count does not

**In one line:** You clip the census areas with a circle, and each piece keeps all the people of its area. Near the station of Bologna the sum is 10,252 people, where an estimate gives 6,520.

1. **The problem.** You count the people in a circle, a flood zone or a project area. The map is cut at the line, and the table is not. There is no warning.
2. **What we did not expect.** Our snippet lost people too. Two circles that overlap, in one shape, gave 310 people in place of 409, because the repair of the shape made a hole. A separate reader, an agent that did not know the play, found it.
   A second reader found that after a lot of work on the uncertain areas the decision was still open. Now that work changes all three numbers.
3. **The result.** A snippet that gives an estimate, with the lowest and the highest number that are possible, and names the areas to look at. In an invented town where we know each home, the real number was always between the two.
4. **Still open.** In a real town nobody knows the right number. We tried only the census of one region of Italy.

**Links:** [play](plays/the-map-stops-at-the-circle-but-the-count-does-not.md),
[how we tested](trials/the-map-stops-at-the-circle-but-the-count-does-not.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/31).

## 2026-12-28: The map is right, but it answers another question

**In one line:** Someone asks for the towns that are far from a hospital. With one choice changed, the answer is 0 towns or 113, and no map is wrong.

1. **The problem.** A request for a map has choices inside, and nobody says them. You choose alone, the map has no error, and the person needed another one.
2. **What we did not expect.** Our first snippet hid the most important question. The number of beds was a text in the file, so the map did not change when we asked for large hospitals only.
   With the right numbers it goes from 30 towns to 113. A separate reader, an agent that did not know the play, found it.
3. **The result.** A snippet that tries all the answers and says which ones are worth a question. The message for the person has three short questions, with the counts.
4. **Still open.** Nobody has used the message with a real person yet. The snippet is only for "near" and "far", in a straight line.

**Links:** [play](plays/the-map-is-right-but-it-answers-another-question.md),
[how we tested](trials/the-map-is-right-but-it-answers-another-question.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/29).

## 2026-12-27: The file opens, but it is wrong for the next job

**In one line:** You send 330 towns with a color for each province, and they arrive all in one color. The file is right, and it is wrong for the next job.

1. **The problem.** You export a layer in your usual format and it opens. The person who receives it has another job, and the colors, the names or the shapes that they need are not in the file.
2. **What we did not expect.** Our first check looked at labels and not at places. It said READY for a file that a web map cannot show.
   For a drawing of points it refused the good file and accepted the one without names. A separate reader, an agent that did not know the play, found both.
3. **The result.** Six jobs, each with its format and the way to make it. A snippet opens what you are going to send and says what is missing for that job.
4. **Still open.** We did not try a commercial CAD program, Excel or a web page in a browser.

**Links:** [play](plays/the-file-opens-but-it-is-wrong-for-the-next-job.md),
[how we tested](trials/the-file-opens-but-it-is-wrong-for-the-next-job.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/27).

## 2026-12-27: One small area, and QGIS reads the whole file

**In one line:** Which flood zones touch 55 towns? On the original file QGIS needed 58 minutes. On the part that the question needs, it needed 8 seconds, with the same answer.

1. **The problem.** You have a few places and a file of a whole country. QGIS can read the file again for each place, and you do not know if you must wait or stop.
2. **What we did not expect.** Our first answer was "create a spatial index". On the real file it changed nothing.
   One record joins the rivers of the north of Italy in a single shape with 2,756,811 points, and QGIS read all of it for each town.
3. **The result.** A snippet that tells you the time before you start, and one step that cuts out the part around your places.
4. **Still open.** The times come from one computer. We did not try network disks or layers on a server.

**Links:** [play](plays/one-small-area-and-qgis-reads-the-whole-file.md),
[how we tested](trials/one-small-area-and-qgis-reads-the-whole-file.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/23).

## 2026-12-27: No overlap does not mean no constraint

**In one line:** In 195 towns of one Italian region the layer of frequent floods shows nothing, because nobody had the data. The result in QGIS is zero, as in a town without floods.

1. **The problem.** You overlay a site with the flood zones and the result is zero, so the report says "no constraint".
   But zero is also the result where nobody studied the land.
2. **What we did not expect.** Our own example was wrong. We took each town with data as studied, and Pesaro has data for one corner only.
   A separate reader, an agent that did not know the play, found it.
3. **The result.** Three answers for each layer, in hectares: touched, not verified, not touched. The land that nobody studied is not hidden in a zero any more.
4. **Still open.** We know which towns have no data, not where the study ends. The play leaves out the towns next to the gap, which is prudent and not exact.

**Links:** [play](plays/no-overlap-does-not-mean-no-constraint.md),
[how we tested](trials/no-overlap-does-not-mean-no-constraint.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/21).

## 2026-12-26: One point for each address, and some addresses disappear

**In one line:** We kept one point for each street and number of the French health services, and more than 900 places left the map. There was no error.

1. **The problem.** A layer has many points with the same address, and you want one of them on the map.
   But two cities can have the same street, and many records have no house number.
2. **What we did not expect.** Our first draft made one town of two towns with the same name, 938 km apart. Its check used the same fields, so it said that all was right.
   A separate reader, an agent that did not know the play, found it.
3. **The result.** Two filters for the layer, one for the points to show and one for the hidden ones. A point far from the shown one stays on the map. No record is deleted.
4. **Still open.** Villages without street names keep all their points. `Main St` and `Main Street` are still two addresses.

**Links:** [play](plays/one-point-for-each-address-and-some-addresses-disappear.md),
[how we tested](trials/one-point-for-each-address-and-some-addresses-disappear.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/19).

## 2026-12-26: The hospitals of Europe, and the ones that are missing

**In one line:** The file has the hospitals of 31 countries. Germany is not there, and in Sweden the names stop at the letter D. Nothing in the layer tells you.

1. **The problem.** Eurostat publishes the hospitals of Europe in one file. You draw the map and count, with no error.
   But each country sends different data, and some data are missing.
2. **What we did not expect.** Our draft said that Sweden has 200 hospitals. The number looked possible.
   A second reader, an agent that did not know the card, saw that all the names start with A, B, C or D. In the edition 2023 they go from A to Ö.
3. **The result.** The first card for Europe. It says which countries and records are missing, how to leave out what is not a hospital,
   and that the license is not clear for most countries.
4. **Still open.** We do not know why the records of Sweden are missing. We did not read the license of each country at its source.

**Links:** [card](geodata/europe/eurostat-healthcare-services.md),
[how we checked](trials/geodata-healthcare-services.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/17).

## 2026-12-26: Open geodata, one card for each dataset

**In one line:** The file has a field for the height, but only 8% of the buildings have a value. The new cards say it before you download.

1. **The problem.** You choose a dataset from a page that says the format and the license.
   You learn what is inside only when the map is half done.
2. **What we did not expect.** An earlier query of ours for OpenStreetMap had missed some large buildings in the centre of Milan, with no warning.
   When we compared two sources for these cards, we saw how much: 41% of the built area.
3. **The result.** Four cards, on buildings and on administrative boundaries. Each one shows what we counted in the file and what to watch for.
   You can look for them by area or by theme.
4. **Still open.** The samples of buildings are the centre of one city. We counted the values, and we did not check if they are right.

**Links:** [cards](geodata/README.md),
[how we checked](trials/geodata-first-cards.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/15).

## 2026-12-26: The layer is in the right city, but 200 metres away

**In one line:** The layer opens in the right city, but the cathedral of Milan is 215 metres from its place. The shapes are right, and the label of the CRS is wrong.

1. **The problem.** A layer from an old project opens without an error, a few streets away from its place.
   Someone moves it by hand or reprojects it, and the error stays.
2. **What we did not expect.** A turned layer looks like an old CRS.
   Our first draft advised a new label for a layer that no label can correct.
   Then a separate reader found that the computer treats a CRS without a formula as if it were WGS 84, and says nothing.
3. **The result.** You take three points, and the play tests every CRS used in that place. It says when the points do not agree, and what it could not test.
4. **Still open.** A layer moved by hand by the same distance gives the same answer. Only its documents can tell. We did not have a real old layer to try.

**Links:** [play](plays/the-layer-is-in-the-right-city-but-200-metres-away.md),
[how we tested](trials/the-layer-is-in-the-right-city-but-200-metres-away.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/13).

## 2026-12-26: The Shapefile export runs, but the table changed

**In one line:** You export population_2020 and population_2021, and you get population and populati_1. The export gives no error, and the years are gone.

1. **The problem.** Someone asks for a Shapefile. You export the layer, and the file looks right.
   But its table has old limits: names, texts, dates and long codes change, and nobody tells you.
2. **What we did not expect.** We made two mistakes on the way.
   The first text of our issue said that decimals are cut. It was an effect of our test layer, and we corrected it in public.
   Then our first draft said "0 changes expected" while whole records were lost.
   A separate reader, an agent that did not know the play, found it.
3. **The result.** The play says what will change before the export, and compares every value after it.
   It names the records that did not arrive.
4. **Still open.** We tested QGIS and GDAL, not the other programs that open a Shapefile.

**Links:** [play](plays/the-shapefile-export-runs-but-the-table-changed.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/7).

## 2026-12-26: The join runs, but some records stay empty

**In one line:** The code 06 becomes 6, and California disappears from the map. The join gives no error: 7 records of 51 are empty.

1. **The problem.** You join a table to a layer with a code. Most records have their data, so the join looks right.
   But the codes that start with zero are empty, because a program has read them as numbers.
2. **What we did not expect.** To bring the zeros back can be worse than to lose them.
   Our first draft said that a correction was safe when it was not: it gave the data of the area `01` to the area `1`.
   A separate reader, an agent that did not know the play, found it.
3. **The result.** The play finds the codes that changed, and says if you can add the zeros safely.
   If you cannot, it gives the reason and tells you to stop.
   Now each test is compared with a real join of QGIS.
4. **Still open.** Spreadsheets were not tested, and many zeros are lost there. We tested the functions of QGIS, not its windows.

**Links:** [play](plays/the-join-runs-but-some-records-stay-empty.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/5).

## 2026-12-25: The area looks right, but it is almost double

**In one line:** In the CRS of web maps Italy measures 562,074 km². On the Earth it is 301,387. QGIS gives no error, so check how an area was calculated.

1. **The problem.** You calculate the area of a layer and use it for a density or a cost. The number looks credible.
   But the layer comes from a web map, where areas grow with the distance from the equator.
2. **What we did not expect.** The right function can give a wrong area too.
   In a project without an ellipsoid, `$area` made Italy 1.36 times larger, with no error.
   Our first draft had errors as well. It said that every area was right even when the layer was empty.
   A separate reader, an agent that did not know the play, found it.
3. **The result.** The play finds the wrong areas in a table and says which method gave them.
   Then it explains how to calculate them again, and how to check the new numbers with another program.
4. **Still open.** We tested the functions of QGIS, not its windows. Nobody has tried it on Linux or macOS.

**Links:** [play](plays/the-area-looks-right-but-it-is-almost-double.md),
[issue](https://github.com/piergiorgio-roveda/gis-daily-playbook/issues/3).

## 2026-12-25: The row count is right, the geometry is wrong

**In one line:** 240 records before, 240 after, and every shape on the wrong record. A count does not see it. A comparison by key does.

1. **The problem.** You convert a layer and count the records. The number is the same, so you deliver it.
   Then someone clicks on a country and reads the name of another one.
2. **What we did not expect.** A separate reader, an agent that did not know the play, tried the first draft.
   It used eleven copies of a world map, damaged on purpose. The draft missed two.
   For a copy without a coordinate system, it even said that every shape was the same.
3. **The result.** The corrected play reports all eleven copies.
   It also explains how to check five records without the snippet.
4. **Still open.** Nobody has tested it on Linux, on macOS, on a database server or on millions of records.

**Links:** [play](plays/the-row-count-is-right-the-geometry-is-wrong.md),
[page in English](https://cityplanner.biz/gis-daily-playbook/the-row-count-is-right-the-geometry-is-wrong/),
[page in Italian](https://cityplanner.biz/gis-daily-playbook/it/the-row-count-is-right-the-geometry-is-wrong/).
This play is older than our public issues, so it has no issue and no pull request.
