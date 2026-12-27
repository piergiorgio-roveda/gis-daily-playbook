---
title: "The file opens, but it is wrong for the next job"
description: "Choose the format from the work of the person who receives the file, and open it as they will, before you send it."
slug: the-file-opens-but-it-is-wrong-for-the-next-job
version: 1
---

# The file opens, but it is wrong for the next job

## Problem

You send a layer in the format that you always use, and it opens on your computer.
The other person has another job: a map without its colors, a drawing without names, a web page that stays empty.
You learn it from an email some days later, and you do the delivery again.

## When you need it

- You send data to someone who uses another program, or uses the same program for another job.
- You see colors and names on your map, and you think that they are in the file.
- The request says "send me the data", and it does not say what for.

You do not need it when you and the other person open the same project in the same folder.
It does not say if the data are right. It is about vector layers: points, lines and areas.

## Steps

1. Ask three questions before the export. Who opens the file, and with which program? To do what? Do they change the data, or only look?
2. Find the job in this table. If one person has two jobs, or two persons have one each, make two deliveries.

   | The next person wants to | Send | What stays behind |
   |---|---|---|
   | see your map in QGIS (`map`) | a GeoPackage with the styles | print layouts, groups, background maps |
   | open your project, with its layouts (`project`) | a folder with the project and its data | everything that is outside the folder |
   | work on the data in a GIS (`data`) | a GeoPackage, or a Shapefile only if they ask for it | the colors, if nobody asked for them |
   | use the table in a spreadsheet (`table`) | an XLSX | the shapes and the colors |
   | draw in a CAD program (`cad`) | a DXF | the table. A name arrives only as a label |
   | show the data on a web page (`web`) | a GeoJSON, or a FlatGeobuf if it is large | the colors |

3. Make the file, in the way of its job:
   - **GeoPackage with the styles.** Save your edits first, because "Package layers" leaves them out. Run it in the Processing Toolbox, with "Save layer styles into GeoPackage" on. "Save Features As" writes a GeoPackage too, but without the colors.
   - **Folder with the project.** Put the data in the folder and open them from there. In "Project", "Properties", "General", set "Save paths" to "Relative". Then save the project in the same folder.
   - **XLSX.** Right-click the layer, then "Export", "Save Features As", and choose the spreadsheet format XLSX. Do not send a CSV: a spreadsheet can cut the first zeros of a code, and accents can break.
   - **DXF.** The layer must be in metres, in a CRS (coordinate reference system) that is right for your area. EPSG:3857 is not: its metres are not real metres. The snippet accepts only metres, not feet. If your layer is in another CRS, run "Reproject layer" first and use the new layer from here on.
     Turn on the labels of the names that the drawing needs, and allow them to overlap, or QGIS leaves some out. Then use "Project", "Import/Export", "Export Project to DXF":
     - Symbology mode: "Feature symbology". With "No symbology" the labels do not arrive.
     - Symbology scale: the scale of the drawing. It decides how large the texts are.
     - Export labels as MTEXT elements: off. Some programs do not read those texts.
   - **GeoJSON or FlatGeobuf.** Use "Save Features As" and change the CRS to EPSG:4326. Web maps read these numbers as degrees. In a GeoJSON, set `COORDINATE_PRECISION` to 6: the file is smaller, and the shapes move by 10 centimetres at most.
4. Make an empty folder for each delivery, and copy there only the files that you will send. A Shapefile needs all its files.
5. Write the name of your layer, the folder and the job in the snippet, and run it.
6. Read the last line of each layer:
   - READY: go to step 7.
   - READY with CAREFUL: read each line with CAREFUL and decide if the other person can live with it.
   - NOT READY: it names what is wrong. Make the file again in a new folder and go back to step 5. QGIS keeps the old file open for about a minute, so you cannot replace it at once.
7. Follow "How to check". Then write in the delivery what the file is for, what it leaves behind, and which file is the original.

## Snippet

It opens the files of the folder, not in your project, and compares them with your layer. It writes no file and deletes nothing.
QGIS itself can change a few bytes of a GeoPackage when it opens it, or remove a small `.aux.xml` of a raster. The data do not change.
It uses the network only if a layer is on a server.
It needs a recent QGIS, with no plugin: we ran it in 3.44 and in 4.2. With 200,000 records it can take a minute.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the three values at the top and run it.
Do not paste it line by line in the console.

```python
import re
from collections import Counter
from pathlib import Path
from xml.etree.ElementTree import canonicalize
from qgis.core import NULL, Qgis, QgsCoordinateTransform, QgsDxfExport, QgsMapLayer, QgsProject, QgsProviderRegistry, QgsRectangle, QgsVectorLayer, QgsWkbTypes
from qgis.PyQt.QtXml import QDomDocument

LAYERS = ["towns"]  # change this: the names in the Layers panel
SENT = r"path/to/folder"  # change this: a folder with only the files that you will send
JOB = "map"  # change this: map, project, data, table, cad or web

NEEDS = {  # what each job cannot do without, and the formats that its programs open
    "map": ("records shapes values place CRS style", ()),
    "project": ("records shapes values place CRS style", (".qgz", ".qgs")),
    "data": ("records shapes values place CRS", ()),
    "table": ("records values", (".xlsx", ".ods")),
    "cad": ("place metres", (".dxf",)),
    "web": ("records shapes values place degrees", (".geojson", ".json", ".fgb")),
}
SIDE = (".shx", ".dbf", ".prj", ".cpg", ".qix", ".qmd", ".sbn", ".sbx", ".qml", ".sld")  # not layers
notes, projects = [], []

def careful(words):
    notes.append(words)
    print("CAREFUL:", words)

def opened(folder):
    """What the other person can open: (the end of the file name, what to print, the layers). The parts of a DXF are one drawing."""
    registry = QgsProviderRegistry.instance()
    for path in sorted(p for p in folder.rglob("*") if p.is_file()):
        name, end = path.relative_to(folder).as_posix(), path.suffix.lower()
        if end in (".qgz", ".qgs"):
            project = QgsProject()
            projects.append(project)  # its layers are lost without it
            if not project.read(str(path)) or not project.mapLayers():
                careful(f"{name} does not open, or it has no layers.")
            if project.filePathStorage() == Qgis.FilePathType.Absolute:
                careful(f"{name} has the full paths of your computer. Set 'Save paths' to 'Relative'.")
            print(f"{name} has {len(project.layoutManager().printLayouts())} print layouts")
            for layer in project.mapLayers().values():
                if layer.type() in (Qgis.LayerType.Annotation, Qgis.LayerType.Group):
                    continue  # they are inside the project
                source = registry.decodeUri(layer.providerType(), layer.source()).get("path") or ""
                if layer.providerType() == "memory":
                    careful(f"{name} has the temporary layer '{layer.name()}'. It arrives empty: save it in a file.")
                elif not source or "://" in source:
                    careful(f"{name} has '{layer.name()}', that is not a file. Can the other person reach it?")
                elif not layer.isValid() or folder not in Path(source).resolve().parents:
                    careful(f"{name} needs '{layer.name()}' from outside the folder: {Path(source).name}")
                elif layer.type() == Qgis.LayerType.Vector:
                    yield end, f"{name}, layer {layer.name()}", [layer]
        elif end not in SIDE:
            # in a table the first row has the names of the fields, and in a GeoJSON a text that looks like a date is a text
            head = {".xlsx": "|option:HEADERS=FORCE", ".ods": "|option:HEADERS=FORCE", ".geojson": "|option:DATE_AS_STRING=YES", ".json": "|option:DATE_AS_STRING=YES"}.get(end, "")
            layers = [QgsVectorLayer(d.uri() + head, d.name(), "ogr") for d in registry.querySublayers(str(path)) if d.providerKey() == "ogr" and d.type() == Qgis.LayerType.Vector]
            if end == ".dxf" and layers:
                yield end, name, layers
            else:
                yield from ((end, f"{name}, layer {layer.name()}", [layer]) for layer in layers)

def text(value, number):
    """The same words for the same value, also if a format keeps a number in another way."""
    if value is None or value == NULL:
        return ""
    if not number or isinstance(value, int):
        return str(value)
    try:
        value = float(value) + 0.0
    except ValueError:
        return str(value)
    return f"{value:.0f}" if value.is_integer() else f"{value:.10g}"

def table(layer, fields):
    """One line for each record. For dates and other types it says only if there is a value."""
    def exact(field):
        kind = field.typeName().lower()
        return field.isNumeric() or kind.startswith(("string", "text", "varchar")) and "list" not in kind
    kinds = [(layer.fields().lookupField(f.name()), f.isNumeric(), exact(f)) for f in fields]
    return [tuple(text(f[k], number) if whole or text(f[k], False) == "" else "a value" for k, number, whole in kinds) for f in layer.getFeatures()]

def values(mine, layer):
    """The fields that do not arrive as they are."""
    fields = [f for f in mine.fields() if f.name().lower() != "fid"]  # QGIS can number the records again
    here = [f for f in fields if layer.fields().lookupField(f.name()) >= 0]
    lost = [f"{f.name()} (missing)" for f in fields if f not in here]
    one, two = table(mine, here), table(layer, here)
    for k, field in enumerate(here):
        a, b = Counter(row[k] for row in one), Counter(row[k] for row in two)
        if a != b:
            lost.append(f"{field.name()} ({(a & b).total()} of {len(one)} values)")
        elif field.isNumeric() and set(a) - {""} and not layer.fields().field(field.name()).isNumeric():
            lost.append(f"{field.name()} (numbers written as text)")
    return lost if lost or Counter(one) == Counter(two) else ["some values are on another record"]

def style(layer):
    """The symbols and the labels, as QGIS saves them, without the codes that change each time."""
    parts, twin = QgsMapLayer.StyleCategory.Symbology | QgsMapLayer.StyleCategory.Labeling, layer.clone()
    for turn in range(2):  # QGIS writes some words of a style in another way after it has read them once
        page = QDomDocument()
        twin.exportNamedStyle(page, categories=parts)
        twin.importNamedStyle(page, parts)
    words = page.toString()
    return canonicalize(re.sub(r'"\{[0-9a-f-]{36}\}"', '""', words[words.index("<qgis"):]))

def box(features, change=None):
    found = QgsRectangle()
    for shape in (f.geometry() for f in features if f.hasGeometry() and not f.geometry().isEmpty()):
        if change:
            shape.transform(change)
        found.combineExtentWith(shape.boundingBox())
    return found

def near(one, two, share, least):
    """Are the four sides of the two boxes near? share: a part of the size. least: always accepted."""
    limit = max(share * max(two.width(), two.height()), least)
    return all(abs(getattr(one, side)() - getattr(two, side)()) <= limit for side in ("xMinimum", "yMinimum", "xMaximum", "yMaximum"))

def compare(mine, layers, drawing):
    """What arrives: {what: (is it good, the words to print)}."""
    layer, crs, answer = layers[0], layers[0].crs(), {}
    if drawing:  # it has no records and no CRS, only lines and texts in a place
        drawn = [f for part in layers for f in part.getFeatures()]
        own = QgsDxfExport.dxfLayerName(mine.name())
        drawn = [f for f in drawn if f["Layer"] == own] or drawn
        lines = [f for f in drawn if "Text" not in str(f["SubClasses"])]  # a label can start far from its shape
        good = near(box(lines or drawn), box(mine.getFeatures()), 0.1, 100)
        words = {text(f[k], False) for f in drawn for k in ("Layer", "Text")} - {own}
        names, whole = [], False
        for k, field in enumerate(mine.fields()):
            all_of_them = {text(v, field.isNumeric()) for v in mine.uniqueValues(k)} - {""}
            whole = whole or bool(all_of_them) and all_of_them <= words
            if len(all_of_them & words) * 2 > len(all_of_them):
                names.append(f"{field.name()} ({len(all_of_them & words)} of {len(all_of_them)})")
        answer["place"] = good, "the coordinates of your layer" if good else "not the coordinates of your layer"
        metres = mine.crs().mapUnits() == Qgis.DistanceUnit.Meters and mine.crs().projectionAcronym() != "merc"
        answer["metres"] = metres, "yes" if metres else f"no, your layer is in {mine.crs().authid()}"
        answer["names"] = whole, ", ".join(names) or "the values of no field are in the drawing"
        return answer
    def shapes(which):
        return sum(1 for f in which.getFeatures() if f.hasGeometry() and not f.geometry().isEmpty())
    flat = QgsWkbTypes.hasZ(mine.wkbType()) and not QgsWkbTypes.hasZ(layer.wkbType())
    here, all_mine = (sum(1 for f in which.getFeatures()) for which in (layer, mine))  # featureCount() can be -1
    answer["records"] = here == all_mine, f"{here} of {all_mine}"
    answer["shapes"] = shapes(layer) == shapes(mine) and not (flat and shapes(mine)), f"{shapes(layer)} of {shapes(mine)}" + (", without heights" if flat else "")
    lost = values(mine, layer)
    answer["values"] = not lost, "the same" if not lost else "NOT the same: " + ", ".join(lost)
    if shapes(layer):
        change = QgsCoordinateTransform(mine.crs(), crs, QgsProject.instance()) if crs.isValid() and mine.crs().isValid() else None
        good = near(box(layer.getFeatures()), box(mine.getFeatures(), change), 0.01, 0.0001 if crs.isGeographic() else 10)
        answer["place"] = good, "the same" if good else "NOT the same"
        answer["style"] = style(layer) == style(mine), "the same" if style(layer) == style(mine) else "NOT the same"
    elif not shapes(mine):
        answer["place"] = answer["style"] = True, "no shapes"
    answer["CRS"] = crs.isValid() or not mine.isSpatial(), crs.authid() or "none"
    answer["degrees"] = crs.authid() in ("EPSG:4326", "OGC:CRS84"), "yes" if crs.isGeographic() else "no"
    return answer

def main():
    folder = Path(SENT).resolve()
    if JOB not in NEEDS or not folder.is_dir():
        raise ValueError(f"JOB must be one of {', '.join(NEEDS)}, and SENT must be a folder that exists.")
    needs, ends = NEEDS[JOB]
    everything = list(opened(folder))
    common = len(notes)  # what is true for all the layers
    for name in LAYERS:
        del notes[common:]
        mine = QgsProject.instance().mapLayersByName(name)
        if len(mine) != 1:
            raise ValueError(f"{len(mine)} layers with the name '{name}'. There must be one.")
        tries = []
        for end, label, layers in everything:
            answer = compare(mine[0], layers, end == ".dxf")
            answer["format"] = not ends or end in ends, end
            tries.append(([w for w in [*needs.split(), "format"] if not answer.get(w, (False,))[0]], label, answer))
        print(f"\n{name}, for the job '{JOB}'")
        if not tries:
            print("NOT READY: nothing in the folder opens as a layer")
            continue
        bad, label, answer = min(tries, key=lambda t: len(t[0]))
        print("  file    ", label)
        for what in [w for w in [*needs.split(), "names", "format"] if w in answer]:
            print(f"  {what:8} {answer[what][1]}")
        if not answer.get("names", (True,))[0]:
            careful("not all the values of a field are in the drawing. If the other person needs names, look for them there.")
        print("NOT READY. This job needs: " + ", ".join(bad) if bad else "READY only if you accept the lines with CAREFUL" if notes else "READY for this job")

main()
```

Example, for a GeoPackage made with "Save Features As":

```text
towns, for the job 'map'
  file     towns.gpkg, layer towns
  records  330 of 330
  shapes   330 of 330
  values   the same
  place    the same
  CRS      EPSG:32632
  style    NOT the same
  format   .gpkg
NOT READY. This job needs: style
```

## What can go wrong

- **The project opens, but its layers are missing.** You sent the project without its data, or with the full paths of your computer. The snippet writes CAREFUL. Do the "Folder with the project" part of step 3 again.
- **The snippet says READY, but a symbol or a picture is missing.** Fonts, SVG symbols and pictures of a layout can be outside the folder. Look for them on another computer.
- **The web page is empty.** The file is in metres, and the page reads the numbers as degrees. QGIS shows it in the right place, because it knows the CRS. Do not change only the label of the CRS: the numbers must change too.
- **The FlatGeobuf is not written.** QGIS says "NULL geometry not supported with spatial index": some records have no shape. Remove them, or set `SPATIAL_INDEX` to NO. Without the index a web page reads the whole file.
- **The web page is slow.** A browser reads the whole GeoJSON, also for a small area. Above some MB use FlatGeobuf. The server must allow the reading of a part of a file, so ask who manages it.
- **Some records are not in the drawing.** A DXF has only what your map draws. With colors by class, a record with an empty value has no class, no symbol and no label. Give it a class, or use one symbol for all.
- **The names are in the DXF, but you do not see them.** A filled area can cover them. Use a symbol with only the outline, and export again.
- **The snippet compares records, not each shape.** It looks at the values of each record and at the edges of the whole layer. A single shape on the wrong record is [another problem](the-row-count-is-right-the-geometry-is-wrong.md).
- **A long code changes in the spreadsheet.** A spreadsheet keeps about 15 digits of a number. Make the code a text field before the export. The snippet cannot see this, because the file is right.
- **The export stops with an error.** After "Multipart to singleparts" the field `fid` has the same number many times: leave it out of the export. A field with a structure inside, for example JSON, does not go in a GeoJSON or an XLSX: make it a text.
- **The letters of a DXF become `?`.** Its usual encoding has only the letters of Western Europe. Choose the encoding of your language in the export.
- **A time is missing.** A FlatGeobuf does not keep a field with only the hour. Make it a text before the export.
- **A Shapefile loses its accents.** It can happen when the file `.cpg`, which says how letters are written, is missing. Send a GeoPackage.
- **NOT READY, but you wanted it.** You sent only some records or some fields. Then the lines of the snippet are the list to write in the delivery.

## How to check

Do not use the snippet, and do not use your project.

1. Copy the folder to another computer. If you have only one, copy it to another place and rename the folder of your data for a moment. If not, a project can find your data and look right.
2. Open the file with the program of the other person. If you do not have it, use a free one: an empty project of QGIS for a GeoPackage, LibreOffice Calc for an XLSX, LibreOffice Draw for a DXF.
3. Look for one record that you know, with an accent or a code that starts with zero. Compare its values with your layer. Then compare the number of records.
4. For a GeoJSON, open it in a text editor and find the first `coordinates`. The first number is the longitude, from -180 to 180. The second is the latitude, from -90 to 90.
5. Do for one minute the job of the other person: find a town by its name, sort the table, measure a side.

The check has failed if you see random colors, `33001` in place of `033001`, a drawing without names, or coordinates like `540401.5, 4982704.0`.

## Tested with

- Tools: QGIS 3.44.10 and 4.2.3 on Windows 11, with their tools and the snippet in their Python. LibreOffice 26.8 for the XLSX, the CSV and the DXF.
- Data: the 330 towns and the 9 provinces of Emilia-Romagna, from the boundaries of [ISTAT](https://www.istat.it/notizia/confini-delle-unita-amministrative-a-fini-statistici-al-1-gennaio-2018-2/), 1 January 2026, generalized, CC BY 4.0. 60 invented points with dates, codes, heights and empty values. The colors and the wrong files are ours.
- Date: 2026-12-27
- Not tested: the windows of QGIS, a commercial CAD program, Microsoft Excel, a web page in a browser, ArcGIS, Linux and macOS.
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-file-opens-but-it-is-wrong-for-the-next-job.md)
