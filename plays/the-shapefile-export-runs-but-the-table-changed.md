---
title: "The Shapefile export runs, but the table changed"
description: "See which fields a Shapefile will change, prepare them before the export, and compare every value after it."
slug: the-shapefile-export-runs-but-the-table-changed
version: 2
---

# The Shapefile export runs, but the table changed

## Problem

You export a layer to a Shapefile, and the file is there. But its table is a DBF file, a format with old limits.
Names, texts, dates and long codes can change, and some records can be missing. Often there is no error.
The person who receives the file does not know it, and works with wrong or missing data.

## When you need it

- Someone asks you for a Shapefile, and you cannot change the format.
- Your fields have names with more than 10 characters, long texts, dates with a time, or codes with many digits.
- You received a Shapefile and also have the original, and you want to know what was lost.

You do not need it if the other person accepts a GeoPackage. It does not have these limits.

## Steps

If you received a Shapefile and also have the original, do only steps 2, 6 and 10. In step 6, the Shapefile is the copy.

1. Ask if a GeoPackage is accepted. If it is, stop here.
2. Keep the original layer as it is. Choose a key: a field with a different value in each record, and never empty.
3. Run the snippet on the original, with `COPY` empty. It shows what the export will change, and it exports nothing.
4. Decide what to do for each line:
   - NAME and CLASH: choose a name yourself, with 10 characters at most and no accents, for example `pop_2020`.
   - A date with a time: make a date field with `to_date("inspected_at")`, and a text field with `format_date("inspected_at", 'HH:mm:ss.zzz')`. Write the time zone in the delivery.
   - A code with too many digits: make a text field with `to_string("long_id")`.
   - A text that is too long: export the key and the complete text to a CSV file. In the layer, keep a short part with `left("notes", 100)`.
   - LOST: change that value or remove that field. If not, the record does not arrive.
5. Make these changes with the tool "Refactor fields", where each field has its expression, name and type. Set the length and the precision of decimals to 0. Save the result as a GeoPackage.
6. Compare the original with the new layer: write them in `SOURCE` and `COPY`, and the old and new names in `PAIRS`. Every line must be a change that you decided.
7. Write the new layer in `SOURCE`, with `COPY` and `PAIRS` empty, and run the snippet. Go on if you can accept every line. For example, spaces at the end that nobody uses.
8. Export the new layer to a Shapefile, with all its fields and the encoding UTF-8. Read the message of the export. If some records were not written, stop.
9. Open the Shapefile, write its name in `COPY` and run the snippet again. It compares every value.
10. Follow "How to check".
11. Deliver all the files of the Shapefile, the CSV file and the list of the old and new names. Add a line that says what is different.

This play compares the table, not the shapes. For the shapes, use the play [The row count is right, the geometry is wrong](the-row-count-is-right-the-geometry-is-wrong.md).

Do you want to try it first? There is an [exercise](https://huggingface.co/datasets/pjhooker/the-shapefile-export-runs-but-the-table-changed) with a layer of 80 invented playgrounds and two Shapefiles made from it. You find what changed in each one, and then you read the answers. You do not need it to use the play.
It is on Hugging Face, a site for data and models. You can download it without an account.

## Snippet

It reads one or two layers that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
import re
from collections import Counter
from qgis.core import QgsProject, QgsVectorLayer
from qgis.PyQt.QtCore import QByteArray, QDate, QDateTime, QTime

SOURCE = "my layer"  # change this: the layer before the change, as it is written in the Layers panel
COPY = ""  # leave it empty before the export. After it, write the name of the copy in the Layers panel
KEY_SOURCE, KEY_COPY = "id", "id"  # change these: the key field in each layer
PAIRS = {}  # leave it empty if the fields are the same and in the same order. If not: {"old name": "new name"}, key included
SHOW = 3  # how many records to show in each line

NO_ZONE = QDateTime(QDate(2000, 1, 1), QTime(0, 0)).timeSpec()

def find(name):
    layers = QgsProject.instance().mapLayersByName(name)
    if len(layers) != 1 or not isinstance(layers[0], QgsVectorLayer):
        raise ValueError(f"{len(layers)} layers with the name '{name}'. There must be one, with a table.")
    return layers[0]

def position(layer, name):
    if layer.fields().lookupField(name) < 0:
        raise ValueError(f"'{layer.name()}' has no field '{name}'.")
    return layer.fields().lookupField(name)

def plain(value):  # the same form for a value and for its copy in the DBF file
    if not isinstance(value, str) and str(value) in ("NULL", "None"):
        return None
    if isinstance(value, QDateTime):
        return value.toString("yyyy/MM/dd HH:mm:ss.zzz")
    if isinstance(value, QDate):
        return value.toString("yyyy/MM/dd")
    if isinstance(value, QTime):
        return value.toString("HH:mm:ss.zzz")
    if isinstance(value, list):
        return ",".join(str(item) for item in value)
    return int(value) if isinstance(value, float) and value.is_integer() else value

def same(a, b):
    if isinstance(a, float) and isinstance(b, (int, float)):
        return a == b or (a != a and b != b) or abs(a - b) <= 1e-12 * abs(a)
    return a == b

def has_zone(value):
    return isinstance(value, QDateTime) and value.isValid() and value.timeSpec() != NO_ZONE

def kind(field):
    return "number" if field.isNumeric() else "date" if field.isDateOrTime() else "text"

def keys_of(rows, i):
    return Counter("" if plain(row[i]) is None else str(plain(row[i])) for row in rows)

def some(items):
    return ", ".join(sorted(items)[:SHOW]) + (", ..." if len(items) > SHOW else "")

def decimal_changes(value, field):
    if field.length() > 0:  # the field declares how many digits it has
        digits = max(field.precision(), 0)
        return not same(value, round(value, digits)) or len(f"{value:.{digits}f}") > field.length()
    return abs(value) >= 1e23 or not same(value, round(value, 15))

def before(layer):
    rows, lines, i_key = list(layer.getFeatures()), 0, position(layer, KEY_SOURCE)
    keys = keys_of(rows, i_key)
    if "" in keys or len(keys) < len(rows):
        print(f"KEY: '{KEY_SOURCE}' has {keys['']} empty values, and these are repeated: {some([k for k, n in keys.items() if n > 1 and k]) or 'none'}")
        lines += 1
    start = lambda name: name.encode("utf-8")[:10].upper()
    starts = Counter(start(field.name()) for field in layer.fields())
    for i, field in enumerate(layer.fields()):
        name, length, found = field.name(), field.length(), []
        values = [row[i] for row in rows if plain(row[i]) is not None]
        texts = [value for value in values if isinstance(value, str)]
        numbers = [value for value in values if isinstance(value, int) and not isinstance(value, bool)]
        if starts[start(name)] > 1:
            found.append("CLASH: other fields have the same first 10 characters")
        elif len(name.encode("utf-8")) > 10:
            found.append("NAME: too long, it will be cut. An accented letter counts 2")
        elif max(starts.values()) > 1 and re.fullmatch(r".{7,8}_\d{1,2}", name):
            found.append("CLASH: it looks like a name that the export invents, so it can go to another field")
        json = field.typeName().upper() == "JSON"
        for count, text in (
            (len(values) if json else 0, "LOST: a JSON value. The record is not written, or the value is lost"),
            (sum(isinstance(v, (QByteArray, bytes)) for v in values), "LOST: a binary value. The export fails"),
            (sum(v == -2 ** 31 for v in numbers) if "64" not in field.typeName() else 0, "LOST: the number -2147483648. The record is not written"),
            (sum(len(v) > length for v in texts) if length > 0 else 0, "LOST: a text longer than its field declares. The record is not written"),
            (sum(isinstance(v, (QDateTime, QTime)) for v in values), "TYPE: a time becomes a text"),
            (sum(map(has_zone, values)), "VALUES: the time zone is lost"),
            (sum(isinstance(v, list) for v in values) if not json else 0, "TYPE: a list becomes a text"),
            (sum(int(float(v)) != v for v in numbers) if not 0 < length <= 18 else 0, "VALUES: a number with too many digits, the last ones can change"),
            (sum(isinstance(v, float) and decimal_changes(v, field) for v in values), "VALUES: a decimal loses its last digits, or is too large"),
            (sum(len(v.encode("utf-8")) > 254 for v in texts), "VALUES: a text longer than 254 bytes is cut. An accented letter counts 2"),
            (sum(v == "" for v in texts), "VALUES: an empty text becomes NULL"),
            (sum(v != "" and v != v.strip(" ") for v in texts), "VALUES: spaces at the start or at the end are lost"),
        ):
            if count:
                found.append(f"{text} ({count} records)")
        for line in found:
            print(f"{name}: {line}")
        lines += len(found)
    if len(layer.fields()) > 255:
        print("TOO MANY FIELDS: more than 255. Other programs can refuse the file.")
        lines += 1
    print(f"{layer.name()}: {len(rows)} records, {len(layer.fields())} fields, {lines} lines to look at")

def brief(value, other):
    if value is None:
        return "NULL"
    text = str(value)
    if not isinstance(value, str) or len(text) <= 30:
        return repr(value)
    first = next((i for i, (x, y) in enumerate(zip(text, str(other))) if x != y), min(len(text), len(str(other))))
    return f"{text[max(first - 10, 0):first + 10]!r} at character {first + 1} of {len(text)}"

def pairs_of(source, copy):
    old, new = source.fields(), copy.fields()
    if PAIRS:
        return [(position(source, a), position(copy, b)) for a, b in PAIRS.items()]
    if len(old) != len(new) or any(a.name()[:7].lower() != b.name()[:7].lower() for a, b in zip(old, new)):
        raise ValueError("The two layers do not have the same fields in the same order. Write the names in PAIRS.")
    return [(i, i) for i in range(len(old))]

def after(source, copy):
    old, new, pairs = source.fields(), copy.fields(), pairs_of(source, copy)
    a, b, lines = position(source, KEY_SOURCE), position(copy, KEY_COPY), 0
    rows, copies = list(source.getFeatures()), list(copy.getFeatures())
    in_source, in_copy = keys_of(rows, a), keys_of(copies, b)
    good = {key for key in in_source if key and in_source[key] == 1 and in_copy[key] == 1}
    for text, keys in (
        ("MISSING in the copy", [k for k in in_source if k and k not in in_copy]),
        ("ONLY in the copy", [k for k in in_copy if k and k not in in_source]),
        ("KEY repeated, not compared", [k for k in in_source | in_copy if k and max(in_source[k], in_copy[k]) > 1]),
        ("KEY empty, not compared", ["in the source"] * in_source[""] + ["in the copy"] * in_copy[""]),
    ):
        if keys:
            print(f"{text}: {len(keys)}: {some(keys)}")
            lines += 1
    first = {str(plain(row[a])): row for row in rows}
    second = {str(plain(row[b])): row for row in copies}
    for i, j in pairs:
        name, found, different = old[i].name(), [], []
        if name != new[j].name():
            found.append(f"NAME: now it is {new[j].name()}")
        if kind(old[i]) != kind(new[j]):
            found.append(f"TYPE: {kind(old[i])} before, {kind(new[j])} now")
        for key in sorted(good):
            x, y = plain(first[key][i]), plain(second[key][j])
            if "text" in (kind(old[i]), kind(new[j])) and kind(old[i]) != kind(new[j]) and None not in (x, y):
                x, y = str(x), str(y)
            if not same(x, y):
                different.append(f"{key}: {brief(x, y)} -> {brief(y, x)}")
        if different:
            found.append(f"VALUES: {len(different)} are different. {'; '.join(different[:SHOW])}")
        zones = sum(has_zone(first[key][i]) and not has_zone(second[key][j]) for key in good)
        if zones:
            found.append(f"VALUES: the time zone is lost ({zones} records)")
        for line in found:
            print(f"{name}: {line}")
        lines += len(found)
    left = [field.name() for i, field in enumerate(old) if i not in {pair[0] for pair in pairs}]
    if left:
        print(f"NOT COMPARED, fields that are not in PAIRS: {', '.join(left)}")
    print(f"{len(good)} records and {len(pairs)} fields compared, {lines} lines to explain")
    if good and not lines:
        print("The compared fields are the same." if left else "The table is the same.")

if COPY:
    after(find(SOURCE), find(COPY))
else:
    before(find(SOURCE))
```

## What can go wrong

- **LOST.** The export leaves out the complete record, or stops. QGIS says it in its message, but the file is there and looks normal. Change the value, for example `-2147483648` to an empty one.
- **MISSING in the copy.** These records did not arrive. This is the most serious line: do not deliver the file.
- **CLASH.** Two fields have the same first 10 characters, so QGIS invents a name such as `populati_1`. Nobody can say which field it was. Choose the names yourself.
- **NAME.** The name is cut. `inspected_at` becomes `inspected_`. A program that looks for the old name does not find it.
- **"a time becomes a text".** The Shapefile has a type for dates, but not for times. A filter by date can give wrong records on that text, with no error.
- **"the time zone is lost".** `23:30` in Rome and `23:30` in London become the same text. Write the zone in the delivery, or move all the times to one zone first.
- **"a number with too many digits".** The digits are in the file, but QGIS reads a field with room for more than 18 digits as a decimal number. Then only the first 15 digits are always right. In our test 240 different codes became 121. A code is not a number: make it a text.
- **"a decimal loses its last digits".** The field declares fewer decimals than the value has, or the value is very small or very large. If the lost digits do not matter for you, accept the line.
- **"longer than 254 bytes".** The end of the text is lost. With accents or other alphabets the limit comes sooner, because each letter counts 2 or more.
- **"an empty text becomes NULL".** NULL means "no value". A filter such as `"notes" = ''` finds nothing.
- **"Write the names in PAIRS".** The fields are not the same, or not in the same order. Write each old name and its new name, also the key. A field that you divided in two stays out: check it by eye.
- **The accents are wrong in another program.** The encoding is written in the small file `.cpg`, and some programs do not read it. Tell the encoding to the person who receives the file.
- **Only the `.shp` file was sent.** The table is in the `.dbf` file. A Shapefile is a group of files with the same name: send them all.

## How to check

Do this without the snippet, with `ogrinfo`. It comes with QGIS: on Windows, open the OSGeo4W Shell and go to the folder of the files with `cd`.
It compares totals of the original with totals of the Shapefile.

1. Choose one text field and one numeric code that are in both files, with their old and new names.
2. Run this on the original, with your file, layer and fields:
   `ogrinfo -q -dialect SQLite -sql "SELECT COUNT(*) AS records, COUNT(DISTINCT code) AS codes, SUM(CAST(code AS INTEGER) % 2) AS odd_codes, SUM(LENGTH(notes)) AS characters FROM 'sites'" sites.gpkg`
3. Run the same command on the Shapefile, with the new names. After `FROM`, between the quotes, write the name of the file without `.shp`.
4. Compare the two answers.
5. Open the original and the Shapefile, and read three records in both, with the longest texts.

**Expected result:** the four numbers are the same, or the difference is a change that you wrote in the delivery.
**Failed check:** a number is different, and you cannot explain it. Go back to step 3 of the play.
Fewer records means that some did not arrive. Fewer odd codes means that long codes were rounded: they become even numbers.

This check does not see two values that were exchanged between records. The snippet does.

## Tested with

The snippet ran on 39 cases. The original tables were written with tools outside QGIS and exported to a Shapefile by QGIS.
For numbers and texts, the different values were counted again with GDAL, and the number was the same. Each lost record was announced before the export.
The cases were these:

- names that are cut, that clash, that look like invented names, with accents or with other capital letters
- texts at the limit, with accents and Chinese letters, empty, with spaces, with a new line, longer than their field
- codes with 16 digits, the lowest integer, very small and very large decimals, decimals with a declared length
- dates, times, time zones, lists, JSON and binary values
- keys that are empty, repeated or changed by the export, a lost record, two exchanged values

All the steps were followed on a table with 60 records, from the original to the Shapefile. `ogrinfo` gave the same four numbers for both.
A separate reader, an agent that did not know the play, followed a first draft on an original and two deliveries. This version corrects what the reader found.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, GDAL 3.12.4, on Windows 11
- Data: invented values, because the play is about the table and not about the shapes
- Date: 2026-12-26
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-shapefile-export-runs-but-the-table-changed.md)
- Not tested: Linux and macOS, layers on a database server, files near the limit of 2 GB, other programs that read the Shapefile. The snippet and the tools ran in the Python of QGIS, not in its windows. The names of tools and options were not checked there
