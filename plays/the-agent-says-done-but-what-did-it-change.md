---
title: "The agent says done, but what did it change?"
description: "Give an agent, or a colleague, a copy of your QGIS project that cannot touch your data, and then list every difference."
slug: the-agent-says-done-but-what-did-it-change
version: 2
---

# The agent says done, but what did it change?

## Problem

You ask an agent for two small changes in a QGIS project. It says "done", and the map looks right.
It can also have deleted records, added a filter or changed a value, and nothing tells you.
If its copy of the project still opens your original files, those changes are in your real data.

## When you need it

- An agent works in your QGIS project, or changes its files.
- A colleague or a supplier gives you back a project that you gave them.
- The request was small, so nobody will look at the rest.
- The project opens files that other people use, or a database.

You do not need it if the other person only reads the project and cannot write to your files.
It shows what changed. It does not tell you if a change is right, and it does not limit what an agent can do on your computer.

## Steps

Before the work:

1. Make a new folder and call it `start`. Copy there the project file and all the data that it opens, also from other folders. Your original files stay where they are.
   Keep the subfolders if you have them, or put everything together. Copy also the notes that the other person must read.
2. Open the project of `start`. Hold the mouse on each layer to see the path of its file. If the file is not in `start`, right-click the layer, "Change Data Source", and choose its copy.
   For a layer of a database, use "Export", "Save Features As" to make a GeoPackage in `start`, and choose that one.
3. In "Project", "Properties", "General", set "Save paths" to "Relative". Save, and close QGIS.
4. Copy the folder `start` two times. Call the copies `keep` and `work`. From now on, do not open or change `keep`.
5. Write in the snippet the two folders, the name of the project, and a field that names each record for the important layers. For a Shapefile or a CSV this field is necessary. Run it. Before the work it must say two things:
   - **Layers outside WORK: 0**
   - **Differences from KEEP to WORK: 0**

   If a layer is OUTSIDE, the line shows its path, and the copy can still change that file. Go back to step 2 for that layer.
   A background map from a server is not a problem: a project can only look at it.
6. Write the request. Say what can change, what must stay as it is, and what to do in a case that you did not think of. For example:

   ```text
   Work only in the folder "work". Open job/town.qgs and do two things:
   1. Rename the layer "stops_v2_final" to "Bus stops".
   2. In the field "shelter", write only yes or no. Now it also has Y, N and YES.
   Change nothing else: no filter, no color, no other field, no record.
   If a value is empty or strange, do not change it: tell me.
   First tell me the steps, and wait. At the end, give me the list of what you changed.
   ```

7. Give only the folder `work`. If you can, give the agent no access to other folders. Read its steps before you say yes.

After the work:

8. Close the project everywhere. Run the snippet again, if you can with the version of QGIS that saved `work`.
9. Put each difference in one of three groups: asked, needed for what you asked, not asked. Ask why for each one of the third group.
10. If all is right, use `work` as your new project. If not, do not repair it by hand: copy `keep` again to a new folder, and write a better request.
    If you want only a part, start from a new copy and ask only for that part.
11. Follow "How to check". Do not delete `keep` until the new project is in use.

Do you want to try it first? There is a small [exercise](https://huggingface.co/datasets/pjhooker/the-agent-says-done-but-what-did-it-change) with an invented project, before and after the work, and the answers.
It is on Hugging Face, a site for data and models. You can download it without an account.

## Snippet

It reads two folders and the projects inside them. It writes nothing, deletes nothing and does not change the project that is open. It uses the network only if a layer is on a server.
It needs a recent QGIS, with no plugin: we ran it in 3.44 and in 4.2.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
import hashlib
import re
from collections import Counter
from pathlib import Path
from xml.etree import ElementTree
from qgis.core import Qgis, QgsProject, QgsProviderRegistry, QgsReadWriteContext, QgsVariantUtils, QgsVectorLayer
from qgis.PyQt.QtXml import QDomDocument

KEEP = r"path/to/keep"  # change this: the copy that nobody touched
WORK = r"path/to/work"  # change this: the copy that the agent, or the colleague, worked on
PROJECT = r"job/town.qgs"  # change this: the project file, from inside these folders
KEYS = {}  # a field that names each record, for example {"stops": "code"}, with the name of the layer in KEEP. Without it, the number of the record

PARTS = (".dbf", ".shx", ".prj", ".cpg", ".qix", ".sbn", ".sbx")  # the other files of a Shapefile
WEB = ("wms", "wcs", "arcgismapserver", "xyzvectortiles", "arcgisvectortileservice")  # maps on a server: a project can only look at them

def text_of(save):  # a style or a layout as text, without the numbers that QGIS gives to each symbol
    page = QDomDocument("page")
    node = save(page)
    page.appendChild(node)
    return re.sub(r' id="\{[^}]*\}"', "", ElementTree.canonicalize(page.toString()))

def file_of(layer):  # the file of a layer, or None for a database, a server or a temporary layer
    path = QgsProviderRegistry.instance().decodeUri(layer.providerType(), layer.source()).get("path")
    return Path(path).resolve() if path and layer.providerType() not in ("memory", "WFS") and "://" not in path else None

def table_of(layer):  # the table inside a file, for example in a GeoPackage
    return QgsProviderRegistry.instance().decodeUri(layer.providerType(), layer.source()).get("layerName") or (file_of(layer).stem if file_of(layer) else None)

def tables_in(path):  # every table with records that a file has, also the ones that no layer opens
    return {one.name(): one.uri() for one in QgsProviderRegistry.instance().querySublayers(str(path)) if one.providerKey() == "ogr"}

def place_of(layer, folder):
    file = file_of(layer)
    if file is None:
        return "a temporary layer, its data are lost when QGIS closes" if layer.providerType() == "memory" else "a map on a server" if layer.providerType() in WEB else f"a database or a server ({layer.providerType()})"
    return file.relative_to(folder).as_posix() if folder in file.parents else str(file)

def open_project(folder):
    folder = Path(folder).resolve()
    if not (folder / PROJECT).is_file():
        raise ValueError(f"There is no '{PROJECT}' in {folder}.")
    project = QgsProject()
    if not project.read(str(folder / PROJECT)):
        raise ValueError(f"QGIS cannot read the project in {folder}: {project.error()}")
    return folder, project

def labels_of(layer):
    if not layer.labelsEnabled() or not layer.labeling():
        return "off"
    return f"on, from {layer.labeling().settings().fieldName}" if layer.labeling().type() == "simple" else "on, by rules"

def look_of(layer):
    looks = {"opacity": layer.opacity(), "blend mode": str(layer.blendMode()), "visible only at some scales": (layer.hasScaleBasedVisibility(), layer.minimumScale(), layer.maximumScale())}
    if isinstance(layer, QgsVectorLayer) and layer.renderer():
        looks["colors and symbols"] = text_of(lambda page: layer.renderer().save(page, QgsReadWriteContext()))
        looks["look of the labels"] = labels_of(layer), labels_of(layer) != "off" and text_of(lambda page: layer.labeling().save(page, QgsReadWriteContext()))
    elif not isinstance(layer, QgsVectorLayer) and hasattr(layer, "renderer") and layer.renderer():
        def save(page):
            box = page.createElement("box")
            layer.renderer().writeXml(page, box)
            return box
        looks["colors and symbols"] = text_of(save)
    return looks

def settings_of(layer):
    form = layer.editFormConfig()
    settings = {"labels": labels_of(layer), "read only": layer.readOnly(), "actions": str([(one.name(), one.command()) for one in layer.actions().actions()]), "map tip": layer.mapTipTemplate(),
                "code of the form": form.initCode() + form.initFunction() + form.initFilePath(), "joins": str([(one.joinLayerId(), one.joinFieldName()) for one in layer.vectorJoins()])}
    for field in layer.fields():
        settings[f"field '{field.name()}', its alias"] = field.alias()
        settings[f"field '{field.name()}', its default value"] = field.defaultValueDefinition().expression()
        settings[f"field '{field.name()}', its form"] = field.editorWidgetSetup().type()
    return settings

def short(value):
    text = "empty" if value is None else repr(value) if isinstance(value, str) else str(value)
    return text if len(text) <= 60 else text[:57] + "..."

def some(values, most=5):
    values = list(values)
    return ", ".join(map(str, values[:most])) + (f" and {len(values) - most} more" if len(values) > most else "")

def records_of(layer, key):  # the records by their key, or None if the key does not name each one
    names, records = [field.name() for field in layer.fields()], {}
    if key and key not in names:
        return None
    for feature in layer.getFeatures():
        values = {name: None if QgsVariantUtils.isNull(value) else value for name, value in zip(names, feature.attributes())}
        name = values[key] if key else feature.id()
        if name in records or name is None:
            return None
        records[name] = values, feature.geometry()
    return records

def compare_records(old, new, key, say):
    a, b = records_of(old, key), records_of(new, key)
    if a is None:
        raise ValueError(f"In KEEP, the field '{key}' of '{old.name()}' does not exist, or it is empty or the same in two records. Choose another field in KEYS. Its fields: {', '.join(field.name() for field in old.fields())}.")
    if b is None:
        say(f"the field '{key}' of KEYS is gone, or it is empty or the same in two records. So the records are compared by their number")
        key, a, b = None, records_of(old, None), records_of(new, None)
    gone, more = [n for n in a if n not in b], [n for n in b if n not in a]
    if gone or more:
        say(f"records: {len(a)} -> {len(b)}" + (f". Gone: {some(gone)}" if gone else "") + (f". New: {some(more)}" if more else ""))
    fields = [{field.name(): field.typeName() for field in layer.fields()} for layer in (old, new)]
    for name in [n for n in fields[0] if n not in fields[1]]:
        say(f"field '{name}': gone")
    for name in [n for n in fields[1] if n not in fields[0]]:
        say(f"field '{name}': new")
    same = [n for n in a if n in b]
    for name in [n for n in fields[0] if n in fields[1]]:
        if fields[0][name] != fields[1][name]:
            say(f"field '{name}': its type was {fields[0][name]}, now it is {fields[1][name]}")
        other = [n for n in same if a[n][0][name] != b[n][0][name]]
        if other:
            pairs = Counter((short(a[n][0][name]), short(b[n][0][name])) for n in other)
            line = f"values of '{name}', records changed: {len(other)}. " + some((f"{x} -> {y}" + (f" ({count} times)" if count > 1 else "") for (x, y), count in pairs.most_common()), 10)
            if len(pairs) > 10:  # one wrong value is easy to lose between many good ones
                rare = {pair for pair, _ in pairs.most_common()[-5:]}
                line += ". The least common: " + some(f"{short(a[n][0][name])} -> {short(b[n][0][name])} in {n}" for n in other if (short(a[n][0][name]), short(b[n][0][name])) in rare)
            say(f"{line}. Records: {some(other)}")
    moved = [n for n in same if a[n][1].asWkb() != b[n][1].asWkb()]
    if moved:
        far = [a[n][1].hausdorffDistance(b[n][1]) if not a[n][1].isNull() and not b[n][1].isNull() else None for n in moved[:5]]
        say(f"shapes changed: {len(moved)}. " + some([f"{n} ({'no shape on one side' if d is None else f'by about {float(format(d, ".3g")):g} units of the layer'})" for n, d in zip(moved, far)] + moved[5:]))

def tree_of(project):  # each layer with its groups and its order
    nodes = project.layerTreeRoot().findLayers()
    def groups(node):
        return [] if node.parent() is None or node.parent().parent() is None else groups(node.parent()) + [node.parent().name()]
    return {node.layerId(): {"group": " / ".join(groups(node)) or "none", "on the map": node.isVisible()} for node in nodes}, [node.layerId() for node in nodes]

def compare():  # a function, so QGIS closes the two projects at the end
    (keep, before), (work, after) = open_project(KEEP), open_project(WORK)
    if keep == work:
        raise ValueError("KEEP and WORK are the same folder.")
    found, notes, outside, filters = [], [], 0, {}
    for side, project in (("KEEP", before), ("WORK", after)):
        for layer in project.mapLayers().values():
            if isinstance(layer, QgsVectorLayer):
                filters[side, layer.id()] = layer.subsetString()
                layer.setSubsetString("")  # only in the memory of this snippet: count the hidden records too
    print(f"What the project in WORK opens. Paths saved as: {'relative' if after.filePathStorage() == Qgis.FilePathType.Relative else 'absolute'}")
    unknown = [name for name in KEYS if name not in [layer.name() for layer in before.mapLayers().values()]]
    if unknown:
        raise ValueError(f"KEYS has a layer that is not in KEEP: {some(unknown)}. Its layers: {', '.join(sorted(layer.name() for layer in before.mapLayers().values()))}.")
    for layer in sorted(after.mapLayers().values(), key=lambda one: one.name()):
        file, place = file_of(layer), place_of(layer, work)
        away = layer.providerType() not in ("memory", *(WEB if file is None else ())) and (file is None or work not in file.parents)
        outside += away
        print(f"    {'OUTSIDE  ' if away else ''}{layer.name()}: {place}{'. NOT FOUND, so its data are not compared' if not layer.isValid() else f', {layer.featureCount()} records' if isinstance(layer, QgsVectorLayer) else ''}")
    print(f"    Layers outside WORK: {outside}. {'A change in these layers changes the original data' if outside else 'A change in WORK stays in WORK'}\n")

    def section(title):
        lines = []
        found.append((title, lines))
        return lines.append

    say = section("The project")
    for what, get in (("title", lambda p: p.title()), ("CRS", lambda p: p.crs().authid()), ("Python macros", lambda p: p.readEntry("Macros", "/pythonCode")[0]), ("Python functions", lambda p: p.readEntry("ExpressionFunctions", "/pythonCode")[0]), ("map themes", lambda p: str(sorted(p.mapThemeCollection().mapThemes()))), ("relations", lambda p: str(sorted(p.relationManager().relations()))), ("variables", lambda p: str(sorted(p.customVariables().items())))):
        if get(before) != get(after):
            say(f"{what}: {short(get(before))} -> {short(get(after))}")
    layouts = [{one.name(): text_of(lambda page: one.writeXml(page, QgsReadWriteContext())) for one in project.layoutManager().printLayouts()} for project in (before, after)]
    for name in sorted(set(layouts[0]) | set(layouts[1])):
        if layouts[0].get(name) != layouts[1].get(name):
            say(f"print layout '{name}': {'new' if name not in layouts[0] else 'gone' if name not in layouts[1] else 'different'}")

    old_layers, new_layers = before.mapLayers(), after.mapLayers()
    pairs = {i: i for i in old_layers if i in new_layers}
    for i in [i for i in old_layers if i not in pairs]:  # a layer that was removed and added again has a new id
        twins = [j for j in new_layers if j not in pairs.values() and new_layers[j].name() == old_layers[i].name()]
        if len(twins) == 1:
            pairs[i] = twins[0]
    (old_tree, old_order), (new_tree, new_order) = tree_of(before), tree_of(after)
    for i in [i for i in old_layers if i not in pairs]:
        say(f"layer '{old_layers[i].name()}': gone from the project")
    for j in [j for j in new_layers if j not in pairs.values()]:
        say(f"layer '{new_layers[j].name()}': new in the project, from {place_of(new_layers[j], work)}")
    if [pairs[i] for i in old_order if i in pairs] != [j for j in new_order if j in pairs.values()]:
        say("the order of the layers: " + ", ".join(old_layers[i].name() for i in old_order if i in pairs) + " -> " + ", ".join(new_layers[j].name() for j in new_order if j in pairs.values()))

    done = set()  # the tables that are already compared
    for i, j in pairs.items():
        old, new = old_layers[i], new_layers[j]
        say = section(f"The layer '{old.name()}'")
        facts = [{"name": layer.name(), "data": place_of(layer, folder), "table": table_of(layer), "CRS": layer.crs().authid(), **tree.get(layer.id(), {})} for layer, folder, tree in ((old, keep, old_tree), (new, work, new_tree))]
        if i != j:
            say("it has a new id: someone removed it and added it again")
        for what in facts[0]:
            if facts[0][what] != facts[1].get(what):
                say(f"{what}: {short(facts[0][what])} -> {short(facts[1].get(what))}")
        if isinstance(old, QgsVectorLayer) and isinstance(new, QgsVectorLayer):
            settings = [settings_of(layer) for layer in (old, new)]
            for what in settings[0]:
                if what in settings[1] and settings[0][what] != settings[1][what]:
                    say(f"{what}: {short(settings[0][what])} -> {short(settings[1][what])}")
        looks = [look_of(layer) for layer in (old, new)]
        for what in looks[0]:
            if looks[0][what] != looks[1].get(what) and not (what == "look of the labels" and looks[0][what][0] != looks[1][what][0]):  # the line "labels" says it
                say(f"{what}: different")
        if isinstance(old, QgsVectorLayer) and isinstance(new, QgsVectorLayer):
            if filters["KEEP", i] != filters["WORK", j]:
                say(f"filter: {filters['KEEP', i] or 'none'} -> {filters['WORK', j] or 'none'}")
            if old.isValid() and new.isValid():
                compare_records(old, new, KEYS.get(old.name()), say)
                done.add((file_of(old), table_of(old)))
                if file_of(old) and file_of(old).suffix.lower() in (".shp", ".csv", ".txt", ".dbf", ".geojson") and old.name() not in KEYS:
                    notes.append(f"'{old.name()}' has no field in KEYS. This type of file numbers its records again after a deletion, so the list can name the wrong record")

    say = section("The files")
    left_out = r"(-wal|-shm|-journal|\.qg[sz]~|_attachments\.zip|\.aux\.xml)$"  # QGIS writes these files by itself
    files = [{path.relative_to(folder).as_posix(): path for path in folder.rglob("*") if path.is_file() and not re.search(left_out, path.name)} for folder in (keep, work)]
    for name in sorted(set(files[0]) | set(files[1])):
        if name not in files[1] or name not in files[0]:
            say(f"{name}: {'gone' if name not in files[1] else 'new'}")
            continue
        old, new = files[0][name], files[1][name]
        if name == Path(PROJECT).as_posix() or (old.suffix.lower() in PARTS and old.with_suffix(".shp").exists()) or (old.suffix.lower() != ".shp" and hashlib.sha256(old.read_bytes()).digest() == hashlib.sha256(new.read_bytes()).digest()):
            continue
        tables = [tables_in(path) for path in (old, new)]
        if not tables[0] and not tables[1]:
            say(f"{name}: different")
        for table in sorted(set(tables[0]) ^ set(tables[1])):
            say(f"{name}: the table '{table}' is {'gone' if table in tables[0] else 'new'}")
        for table in sorted(set(tables[0]) & set(tables[1])):
            if (old, table) not in done:
                compare_records(*[QgsVectorLayer(side[table], table, "ogr") for side in tables], None, lambda text: say(f"{name}, the table '{table}', which the project does not open in the two copies: {text}"))
    if before.lastSaveVersion().text() != after.lastSaveVersion().text():
        notes.append(f"KEEP was saved with QGIS {before.lastSaveVersion().text().split("-")[0]} and WORK with {after.lastSaveVersion().text().split("-")[0]}. A version can write the same thing in another way, for example a print layout")

    print(f"Differences from KEEP to WORK: {sum(len(lines) for _, lines in found)}")
    for title, lines in found:
        if lines:
            print(f"\n{title}:")
            for line in lines:
                print(f"    {line}")
    for note in notes:
        print(f"\nNOTE: {note}")

compare()
```

In the example, a project has bus stops, depots and districts. It prints this, after the request of step 6 and with `KEYS = {"stops_v2_final": "stop", "Districts": "district"}`:

```text
What the project in WORK opens. Paths saved as: relative
    Bus stops: job/town.gpkg, 58 records
    Depots: job/town.gpkg, 3 records
    Districts: shared/districts.gpkg, 6 records
    Layers outside WORK: 0. A change in WORK stays in WORK

Differences from KEEP to WORK: 9

The layer 'Depots':
    on the map: True -> False

The layer 'Districts':
    colors and symbols: different
    values of 'people', records changed: 1. 1875 -> 18750. Records: Hill

The layer 'stops_v2_final':
    name: 'stops_v2_final' -> 'Bus stops'
    filter: none -> "lines" > 1
    records: 60 -> 58. Gone: S-023, S-048
    field 'old_code': gone
    values of 'shelter', records changed: 35. 'YES' -> 'yes' (16 times), 'N' -> 'no' (12 times), 'Y' -> 'yes' (7 times). Records: S-001, S-002, S-003, S-004, S-005 and 30 more
    shapes changed: 1. S-017 (by about 250 units of the layer)
```

Two differences were asked: the name, and the values of `shelter`. The other seven were not. For this example a script made them, to have different kinds of change.

- The titles have the name of the layer in `keep`.
- The records are counted without the filters, so a filter cannot hide a deletion.
- The tables that no layer opens are compared too, by the number of the record.
- "Units of the layer" are metres for most projected systems, and degrees for longitude and latitude.

## What can go wrong

- **"OUTSIDE", and the file is in `work` too.** The project still opens the file of the old place. A copy of the file is not enough: do step 2 for that layer. It happens also when the paths are saved as relative.
- **"NOT FOUND".** You copied only a part of the files, or a file has another name. Its records are not compared.
- **Almost every record is different.** The numbers of the records changed. It happens with a Shapefile after a deletion, and with a layer that someone exported again. The snippet can also name the wrong record as "gone". Write a field that names each record in `KEYS`.
- **"Choose another field in KEYS".** In `keep` the field does not exist, is empty, or is the same in two records. Before the work, choose another one.
- **"the field … of KEYS is gone, or it is empty or the same in two records".** It is a change of the work: someone changed the field, or copied a record. Ask why.
- **"it has a new id".** The snippet found the layer by its name. If its name changed too, you read "gone" for one layer and "new" for another.
- **"colors and symbols: different", and you see no difference.** A small thing can be different, for example the width of a line. Look at "Layer Styling" in the two projects.
- **"Python macros", "Python functions", "actions" or "code of the form".** Someone put code in the project, and QGIS can run it. If you did not ask for it, do not open the project of `work`: go to step 10 and use a new copy.
- **Someone opened `keep` and saved it.** The comparison starts from a wrong point. Compare `keep` with `start`: write `start` in `WORK`, and the differences must be 0.
- **A change is right, but the reason is not.** The snippet shows what changed. Ask the person or the agent why.
- **What it does not compare.** "Differences: 0" does not speak of these things:
  - in a layer: brightness and resampling of a raster, diagrams, other saved styles, notes, metadata, display name, hidden columns, constraints, variables, the details of a form
  - in the project: annotations, reports, bookmarks, snapping, text of the legend, empty groups, the details of a map theme or a relation, settings of plugins and of QGIS Server
  - outside the folder: images that a style or a layout opens, code in an external file, data in a database

## How to check

Do not use the snippet. Never open `keep`: make one more copy of it, and call it `look`.

Before the work, see if the copy is safe:

1. Close QGIS, and give another name to the folders of the original data for a moment. Do not do it on a disk that other people use.
2. Open the project of `look`. If all the layers open, the copy does not need the original files. If QGIS shows the window "Handle Unavailable Layers", a layer still opens the original file.
3. Close QGIS, and give the folders their names again.

If you cannot change the names, open `look` and hold the mouse on each layer. Every path must be in the folder `look`.

After the work, read the list of the snippet first. If it has Python code that you did not ask for, do not open the project of `work`: add its data files to an empty project, and do only the points 5, 6 and 7.
If not, open `look` and `work` in two windows of QGIS:

4. Compare the two lists of the layers: names, order, ticks, colors, labels, and the funnel of a filter. Compare the list in "Project", "Layouts" too.
5. Remove the filters in the two windows, without saving. For each layer, right-click and choose "Show Feature Count". The numbers must be the ones of the first list of the snippet.
6. Open the panel "Statistics" and choose a field with numbers. In the example, the sum of `people` in the districts is 25,425 in `look` and 42,300 in `work`.
7. For a shape that changed, find the record in the two windows and compare its place.

**Expected result:** every difference that you see is in the list of the snippet.
**Failed check:** you see a difference that is not in the list. See if it is one of the things that the snippet does not compare, and see if `KEEP` and `WORK` are the right folders.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with their Python. We did not follow the menus of the windows by hand.
- Data: all invented. A project with 60 bus stops, 3 depots and 6 districts, and 200,000 trees for the time: about 6 seconds.
- Cases: 29, for example absolute paths, a project in `.qgz`, a layer that was removed with its data, a Shapefile, print layouts, Python code, empty values and missing files.
- A real agent did the two requests of the example, one time: it changed only what we asked. The seven other changes of the example are made by a script.
- Not tested: databases, rasters, Linux and macOS. For a layer on a server we tried only the address of a background map, without the network.
- Date: 2026-12-30
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-agent-says-done-but-what-did-it-change.md)
