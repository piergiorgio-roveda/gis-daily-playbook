---
title: "The join runs, but some records stay empty"
description: "Find the codes that lost their first zeros, see if you can bring them back safely, and check the join with the totals."
slug: the-join-runs-but-some-records-stay-empty
version: 2
---

# The join runs, but some records stay empty

## Problem

You join a table to a layer with a code. The join gives no error, and most records have their data.
But the codes that start with zero stay empty, because in the table `06` has become the number `6`.
On the map these areas look like areas without data, and in a total they are missing.

## When you need it

- The code of your layer can start with zero: states, towns, postal areas, parcels.
- After a join, some records are empty and you do not know why.
- The table came from a spreadsheet, a text file or a script.

You do not need it if the code is a real number, such as a counter, in both tables.

## Steps

1. Keep the original table as it is, and work on a copy. Do not open it and save it with another program before you have checked the codes.
2. Find in the description of the data how many characters the code has, and if it can start with zero.
3. Open the table in QGIS with the code as text. For a text file, use "Add delimited text layer" and switch off the option that detects the field types. The other fields become text too: convert the ones that you need as numbers.
4. Run the snippet before the join. It compares the codes of the layer and of the table.
5. If it prints a line with CHANGED, and the code was opened as a number, open it again as text and repeat step 4. This is the best correction, because nothing is guessed.
6. If CHANGED is still there, the file itself has lost the zeros. Look for an older copy. If there is none, use the expression that the snippet prints, in the layer or table that it names. Put it in a new virtual text field with the field calculator.
7. If the snippet says "Do not add zeros", do not use the join, not even for the codes that match. Ask for a table with the complete codes.
8. Write the name of the new field in `LAYER_KEY` or `TABLE_KEY`, and run the snippet again. The line with CHANGED must not be there.
9. Explain each code in the lines OTHER, TWICE and EMPTY. If they are many, use a larger `SHOW`. Zeros are not the only reason for an empty record.
10. Make the join in the properties of the layer, with the text field. Export the result to a new file.
11. Follow "How to check" with the totals.
12. When you deliver the data, write how many records are empty and why.

This play does not find a code that is wrong but exists, and it does not follow borders that changed with time.

## Snippet

It reads one layer and one table that are open in QGIS. It writes nothing and deletes nothing. It uses the network only if a layer is on a server.
It needs QGIS 3 or 4, with no plugin.

To run it, open the Python Console of QGIS and its editor. Paste the code there, change the values at the top and run it.
Do not paste it line by line in the console.

```python
from collections import Counter
from qgis.core import QgsExpression, QgsProject, QgsVectorLayer

LAYER, LAYER_KEY = "my layer", "code"  # change these: the layer and its field with the code
TABLE, TABLE_KEY = "my table", "code"  # change these: the table and its field with the code
SHOW = 10  # how many codes to show in each line

class Side:
    def __init__(self, name, key):
        layers = QgsProject.instance().mapLayersByName(name)
        if len(layers) != 1 or not isinstance(layers[0], QgsVectorLayer):
            raise ValueError(f"{len(layers)} layers with the name '{name}'. There must be one, with a table.")
        fields = layers[0].fields()
        if fields.lookupField(key) < 0:
            raise ValueError(f"'{name}' has no field '{key}'.")
        self.name, self.key, self.codes, self.whole, self.empty = name, key, Counter(), {}, 0
        self.number = fields.field(fields.lookupField(key)).isNumeric()
        for feature in layers[0].getFeatures():
            self.add(feature[key])
        sizes = ", ".join(f"{n} with {size}" for size, n in sorted(Counter(map(len, self.whole.values())).items()))
        zeros = sum(len(code) > 1 and code.startswith("0") for code in self.codes)
        print(f"{name}: {'number' if self.number else 'text'} field, {len(self.codes)} different codes, {self.empty} records without a code")
        print(f"        characters: {sizes or 'none'}. Codes that start with zero: {zeros}")

    def add(self, value):
        if value is None or str(value) in ("NULL", ""):
            self.empty += 1
            return
        code = whole = str(value)
        if isinstance(value, float):  # a join writes a decimal number as QGIS does: 6, but also 1e+06
            code = QgsExpression(f"to_string({value!r})").evaluate()
            whole = str(int(value)) if value.is_integer() else code
        self.codes[code] += 1
        self.whole[code] = whole

def show(label, codes):
    if codes:
        print(f"{label}: {len(codes)}: {', '.join(sorted(codes)[:SHOW])}{', ...' if len(codes) > SHOW else ''}")

def why_not(full, cut):  # the reasons that make it unsafe to add zeros to the codes of "cut"
    sizes = {len(code) for code in full.whole.values()}
    size = max(sizes)
    padded = {code: whole.rjust(size, "0") for code, whole in cut.whole.items()}
    if len(sizes) > 1:
        yield f"the codes of '{full.name}' do not have one length"
    if any(len(whole) > size for whole in cut.whole.values()):
        yield f"'{cut.name}' has codes with more than {size} characters"
    if len(set(padded.values())) < len(padded):
        yield f"two different codes of '{cut.name}' become the same"
    if any(code in full.codes and new != code for code, new in padded.items()):
        yield "a code that matches now would change"

layer, table = Side(LAYER, LAYER_KEY), Side(TABLE, TABLE_KEY)
by_short = {whole.lstrip("0"): code for code, whole in table.whole.items()}
missing = [code for code in layer.codes if code not in table.codes]
changed = {code: by_short[layer.whole[code].lstrip("0")] for code in missing if layer.whole[code].lstrip("0") in by_short}
used = set(changed.values())
print(f"Codes of the layer that are in the table: {len(layer.codes) - len(missing)} of {len(layer.codes)}")
show("CHANGED, the same code with zeros lost or written in another way", [f"{a} = {b}" for a, b in changed.items()])
show("OTHER, codes of the layer that are not in the table", [repr(code) for code in missing if code not in changed])
show("OTHER, codes of the table that are not in the layer", [repr(c) for c in table.codes if c not in layer.codes and c not in used])
for side in (layer, table):
    show(f"TWICE, codes with more than one record in '{side.name}'", [code for code, n in side.codes.items() if n > 1])
if layer.empty and table.empty:
    print("EMPTY: both have records without a code, and a join can put them together.")
if changed:
    lost_in_table = all(len(table.whole[b]) <= len(layer.whole[a]) for a, b in changed.items())
    full, cut = (layer, table) if lost_in_table else (table, layer)
    reasons = list(why_not(full, cut))
    if cut.number:
        print(f"The code of '{cut.name}' is a number. Open it again as text before you correct anything.")
    if reasons:
        print(f"Do not add zeros: {', and '.join(reasons)}.")
    else:
        inside = f'to_int("{cut.key}")' if cut.number else f'"{cut.key}"'
        print(f"If '{cut.name}' has lost the zeros in the file too, use this expression there:")
        print(f"lpad(to_string({inside}), {len(next(iter(full.whole.values())))}, '0')")
        if any(len(code) > 1 and code.startswith("0") for code in cut.codes):
            print("Only some codes have lost the zeros. Check that the short ones are the same kind of area as the others.")
elif not missing:
    print("Every code of the layer is in the table.")
```

The snippet describes the join in the properties of the layer. The tool "Join attributes by field value" is different: there a number never matches a text.

## What can go wrong

- **"number field" for a table with codes.** The program that opened the table has read the codes as numbers. The file can still be right: open it again as text.
- **CHANGED.** The code is the same, but the zeros are lost on one side, or a large number is written as `1e+06`. Follow steps 5 to 8.
- **"Do not add zeros".** An expression would put data on the wrong record. For example, if a layer has both `1` and `01`, nobody can know which one a `1` in the table was. Also, `lpad` cuts a code that is too long: `123` becomes `12`.
- **"Only some codes have lost the zeros".** The short codes can be another kind of area. A `1` can be a region, and `001` a town. The snippet cannot see it: read the names.
- **OTHER.** The table has no data for that code, or the code has a space, a `.0` at the end, or an old value. The quotes in the line show the spaces. Compare the two lines.
- **TWICE in the table.** The join takes only one of the records, and you cannot choose which. Correct the table first. If the zeros are lost, two different codes can also have become one.
- **TWICE in the layer.** The same record of the table goes to more than one area, so the total grows.
- **EMPTY.** A row of the table without a code, for example a total, can go to an area without a code. Remove that row from the copy.
- **The zeros come back, but the join is still empty.** The new field is a number, or it has too few characters. Make it a text field.
- **You cannot edit the table.** QGIS does not write in a text file. Use a virtual field, or export the table to a GeoPackage first.
- **The file is right in a text editor, and wrong in a spreadsheet.** The spreadsheet can change it when it opens it. If you save it there, the zeros are lost in the file too.
- **In Python, pandas removes the zeros.** Use `read_csv("table.csv", dtype={"code": str}, keep_default_na=False)`. Without the last option, a code `NA` becomes empty.

## How to check

Do this without the snippet, with `ogrinfo`. It comes with QGIS: on Windows, open the OSGeo4W Shell.
It compares the totals of the original table with the totals of the layer that you exported after the join.

1. Choose a field with numbers in the table, for example `value`.
2. Run this on the original table:
   `ogrinfo -q -dialect SQLite -sql "SELECT COUNT(NULLIF(value, '')) AS records, SUM(CAST(value AS REAL)) AS total FROM people" people.csv`
3. Run this on the exported layer. After the join, the field has the name of the table in front:
   `ogrinfo -q -dialect SQLite -sql "SELECT COUNT(people_value) AS records, SUM(CAST(people_value AS REAL)) AS total FROM joined" joined.gpkg`
4. Compare the two answers.
5. If they are different, add the values of the codes that you explained in step 9: codes that are only in the table, and records that the join did not take.

**Expected result:** the same number of records and the same total, or a difference that step 5 explains completely.
**Failed check:** the layer has less, and you cannot explain it. Some data did not arrive: go back to step 4 of the play. If the layer has more, one record of the table went to more than one area.

This check does not see two records that exchanged their data. For that, compare three codes that start with zero by hand.

## Tested with

The snippet ran on 27 cases, and each one was compared with a real join of QGIS. The cases were these:

- codes as text, as whole numbers and as decimal numbers
- zeros lost in the table, in the layer, in both, or only in part
- codes of different length, with letters, with spaces, empty or written twice
- a total row, very long codes, and a table without records

When the snippet gave an expression, it was used and the join was done again. No record had wrong data, except where the snippet had printed "Only some codes have lost the zeros".
A text file with 51 codes was opened with and without the detection of the field types. With it, 7 codes did not match. After the correction all 51 did.
The steps were followed with a virtual field, and `ogrinfo` gave the same records and the same total before and after the join.
A separate reader, an agent that did not know the play, followed a first draft on five pairs of layers and tables. This version corrects what the reader found.

- Tools: QGIS 3.44.10 and QGIS 4.2.3, GDAL 3.12.4, pandas 3.0, on Windows 11
- Data: the `states_provinces` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain. The state codes are the last two characters of its field `fips`. The values in the tables were invented
- Date: 2026-12-26
- Extracts of the tests, with the ones that failed: [how we tested](../trials/the-join-runs-but-some-records-stay-empty.md)
- Not tested: Linux and macOS, spreadsheets, tables on a database server. The snippet and the expressions ran in the Python of QGIS, not in its windows. The names of tools and options were not checked there
