# How we tested: Before you make a GIS repo public

This page shows some of the tests behind the [play](../plays/before-you-make-a-gis-repo-public.md), with the ones that failed.
Each output comes from a real run. You do not need this page to use the play.

The failures of points 1 and 2 were found before the publication, on 2026-12-24. For this page we ran the [first draft](https://github.com/piergiorgio-roveda/gis-daily-playbook/blob/ee733d6/plays/before-you-make-a-gis-repo-public.md) again on 2026-12-27, next to the published version.
The failure of point 3 was in the published play until version 2.

## 1. The first draft did not see the deleted project

We made a small repo with an invented password in a QGIS project. Then we copied the project, deleted the original, and wrote a false key in the message of a tag.
The first draft gave 6 findings, and these are the ones on projects:

```text
now      local path       project/copy.qgz
now      password         project/copy.qgz
now      password         project/old.qgs~
now      user name        project/copy.qgz
```

The deleted project is not there. Git keeps two identical files only once, and the first draft printed one name for each content.
If you correct `copy.qgz`, you think that the work is finished. A separate reader, an agent that did not know the play, found it.

The published version prints every name, and it reads the messages of the tags. It gives 17 findings, for example:

```text
history  key or token     (commit and tag messages)
history  password         project/mappa città.qgz
now      password         project/copy.qgz
now      password         project/old.qgs~
now      risky file       project/old.qgs~
```

## 2. The password stays after you change the layer

The first draft said to replace a saved password with an authentication configuration of QGIS. The same reader did it, and the password was still in the file.
We repeated the case. The server of the layer cannot be reached, as on the computer of a person outside the office:

| What we did in the project | Is the password in the file? |
|---|---|
| Saved it with the password | yes |
| Changed the source of the layer to the authentication configuration | yes |
| Removed the layer, and added it again with the configuration | no |
| Looked at the backup next to it, `.qgs~` | yes |

The result is the same in QGIS 3.44.10 and 4.2.3. This is why step 6 asks you to remove the layer, and to delete the backup.

## 3. An option that does nothing in QGIS 4

Version 1 of the play gave one option to leave out your user name. We had tested it only in QGIS 3. On 2026-12-27 we ran the tests again in both versions:

| Option set to `true` | QGIS 3.44.10 | QGIS 4.2.3 |
|---|---|---|
| `core/projects/anonymize_saved_projects` | the name is not saved | the name is saved |
| `project/anonymize-saved` | the name is saved | the name is not saved |

QGIS 4 changed the name of the option, and an option with the wrong name gives no error. Version 2 of the play has both names.

## 4. What the snippet finds and you can ignore

The list also has two findings in `load.py` that are not a problem:

```text
now      password         load.py
now      web service      load.py
```

The file has two lines. The first one reads the password from the environment, and this is right.
The second is `url=http://geoserver/ows`, the address of a server that we invented. If yours is real, you decide if other people can see it. The snippet matches words, not meaning, so the play asks you to open each file.

The reader found 17 defects in all. We corrected 16, and one is still open: the play does not give the names of the QGIS menus for step 6.

## What these tests do not show

- The projects were changed with Python, not in the windows of QGIS.
- We did not use a real PostgreSQL server, real Git LFS files, or a repo with a long history.
- We did not test Linux or macOS.
- An empty list does not prove that a repo is safe.

Tools: git 2.54.0, Python 3, QGIS 3.44.10 and 4.2.3, on Windows 11.
Data: the repos and the passwords are invented.

## Make the data again

This repo has no data files. This code makes a small repo with an invented password in a deleted project, in a copy, and a false key in a tag.
It needs Python and git. Run it from a terminal, because the Python of QGIS may not find git. It writes only in `FOLDER`, which must be empty, and it does not use the network.

```python
import subprocess
import zipfile
from pathlib import Path

FOLDER = Path("path/to/empty-folder")  # change this
INVENTED = "not-a-real-one"  # the password and the key of this test
SOURCE = f"dbname='gis' host=dbserver port=5432 user='editor' password='{INVENTED}' table=\"public\".\"roads\" (geom)"

def git(*args):
    who = ["-c", "user.name=Test Author", "-c", "user.email=author@example.org", "-c", "commit.gpgsign=false"]
    subprocess.run(["git", "-C", str(FOLDER), *who, *args], check=True)

project = f'<qgis saveUser="someone"><projectlayers><maplayer><datasource>{SOURCE}</datasource></maplayer></projectlayers></qgis>'
with zipfile.ZipFile(FOLDER / "map.qgz", "w") as pack:
    pack.writestr("map.qgs", project)
(FOLDER / "copy.qgz").write_bytes((FOLDER / "map.qgz").read_bytes())
git("init", "-b", "main")
git("add", "-A")
git("commit", "-m", "Add maps")
git("tag", "-a", "v1", "-m", f"secret={INVENTED}")
git("rm", "map.qgz")
git("commit", "-m", "Remove map")
```

The project has only the lines that the snippet looks for, and QGIS cannot use it as a map. The snippet of the play gives 7 findings: password, server name and user name in each project, and the key in the tag.

For points 2 and 3 you need a project that QGIS has saved. These lines make it in the Python of QGIS, with a server that does not exist. We ran them without the windows of QGIS. If QGIS asks for a user and a password, cancel.

```python
from qgis.core import QgsProject, QgsVectorLayer

FILE = "path/to/map.qgs"  # change this
INVENTED = "not-a-real-one"
source = f"dbname='gis' host=dbserver port=5432 user='editor' password='{INVENTED}' table=\"public\".\"roads\" (geom)"
project = QgsProject()
project.addMapLayer(QgsVectorLayer(source, "roads", "postgres"))
print(project.write(FILE))
```

Open `map.qgs` in a text editor. For point 2 look for `not-a-real-one`, and for point 3 look for `saveUser`.
The files of point 4 and the backup of point 1 are not in this code.
