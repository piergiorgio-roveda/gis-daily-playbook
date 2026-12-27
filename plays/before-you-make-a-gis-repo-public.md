---
title: "Before you make a GIS repo public"
description: "Find the passwords, server names, local paths and data that stay hidden in QGIS projects and in the git history."
slug: before-you-make-a-gis-repo-public
version: 2
---

# Before you make a GIS repo public

## Problem

A GIS repo carries things that you do not see on the map.
A QGIS project can hold a password, a server name and local paths, and a text search misses them inside a `.qgz` file.
A file that you deleted is still in the git history, and it goes public with the rest.

## When you need it

- You want to open a private repo that holds QGIS projects, scripts or data.
- You want to give the whole repo to a client or a colleague outside your team.
- You deleted a file from the repo because it should not have been there.

You do not need it to share a single map or a single dataset: export that and send it.

## Steps

1. Commit your open changes. Do not use a stash: the snippet reads it, but a clone does not have it.
2. Run the snippet on the repo. If you cannot run Python, use "How to check" instead: it covers only the QGIS projects.
3. Open the file of each finding and decide if it is real. Real means:
   - a password or a key that works, or worked;
   - a server name, a path or a text that is not yours to publish;
   - data that you cannot share.

   Your user name is in almost every QGIS project. You decide if it matters.
4. Change every real password and key where it is used, even if the file is already deleted.
5. For each data file, find its license: on the page where you got it, or in the file that came with it. Keep the data only if the license lets you share it again.
6. Clean the QGIS projects that stay:
   - for a layer with a saved password, create a QGIS authentication configuration;
   - **remove that layer from the project and add it again** with the new configuration. If you only change its source, the old password can stay in the file;
   - use a PostgreSQL service if the server name must stay private too;
   - save layer paths as relative, in the project properties, and keep every layer file inside the repo;
   - to leave out your user name, set one option to `true` in the advanced settings of QGIS: `core/projects/anonymize_saved_projects` in QGIS 3, `project/anonymize-saved` in QGIS 4. The name of the other version does nothing;
   - save the project, then delete the backup that QGIS leaves next to it, such as `map.qgs~`.
7. Decide about the history:
   - every finding in `history` is a false alarm: you can publish this repo;
   - one is real, or you are not sure: keep this repo private and publish a new one, with steps 8 and 9.
8. Commit the clean files and export them with `git archive --output=../clean.zip HEAD`. The zip has no history and no ignored files, such as `.env`. Extract it into an empty folder and run `git init` there.
9. Before the first commit, set the author that everyone will see: `git config user.name "Your Name"` and `git config user.email "you@example.org"`.
10. On the repo that you will publish, do both the snippet and "How to check". You are done when you have read every finding that is left, and each one can be public.

This play does not rewrite the git history, and it does not tell you if a license is right for your case.
It lowers the risk. It cannot prove that a repo is safe.

## Snippet

It reads every version of every file in one local repo. It writes nothing, deletes nothing and does not use the network.
It needs Python 3 and git, with no other library.

To run it, save it as `check_repo.py` outside the repo, change `REPO`, and type `python check_repo.py` in a terminal.
On Windows, if `python` gives an error, type `py check_repo.py`.

```python
import io, re, subprocess, zipfile

REPO = "path/to/your-repo"  # change this: the folder that contains .git. Use / on Windows too

LOOK_FOR = {
    "password": rb"password['\"]?\s*[=:]\s*['\"]?[^\s'\"&<>]{3,}|://[^\s:/@]+:[^\s:/@]+@",
    "key or token": rb"(api[_-]?key|token|secret)['\"]?\s*[=:]\s*['\"]?[\w-]{12,}|PRIVATE KEY-----",
    "server name": rb"\bhost['\"]?\s*[=:]\s*['\"]?(?!localhost|127\.)[\w.-]{2,}",
    "web service": rb"\burl=https?(:|%3a)",
    "local path": rb"(?<![a-z])[a-z]:[\\/]{1,2}[\w .-]+([\\/]|\.\w{2,4}\b)|/(home|users)/\w+",
    "network path": rb"\\\\[\w.-]{2,}\\\w{2,}|(?<=[>'\"])//[\w.-]{2,}/\w",
    "user name": rb"saveuser(full)?=\"[^\"]+\"",
    "project inside": rb"qgis_projects",  # a QGIS project saved in a GeoPackage
    "Git LFS file": rb"\Aversion https://git-lfs",  # the real file is not read
}
RISKY_FILE = r"(^|/)(\.env[^/]*|\.pgpass|\.?pg_service\.conf|qgis-auth\.db|[^/]+\.(pem|key|qg[sz]~))$"
DATA_FILE = r"\.(gpkg|shp|dbf|geojson|csv|tiff?|las|laz|sqlite|zip)$"

def git(*args):
    run = subprocess.run(["git", "-C", REPO, *args], capture_output=True)
    if run.returncode:
        raise SystemExit("Check REPO. git says: " + run.stderr.decode(errors="replace").strip())
    return run.stdout

def look(body):
    parts, kinds = [body], set()
    if body[:2] == b"PK":  # a zip: .qgz, .kmz, .docx and others
        try:
            with zipfile.ZipFile(io.BytesIO(body)) as z:
                parts += [z.read(name) for name in z.namelist()]
        except Exception:
            kinds.add("zip not readable")
    for kind, pattern in LOOK_FOR.items():
        if any(re.search(pattern, part, re.IGNORECASE) for part in parts):
            kinds.add(kind)
    return kinds

if git("rev-parse", "--is-shallow-repository").strip() == b"true":
    raise SystemExit("This clone has only part of the history. Run: git fetch --unshallow")

now = set()  # (content, path) of each file in the current version
for line in git("ls-tree", "-r", "-z", "HEAD").split(b"\0")[:-1]:
    info, path = line.split(b"\t", 1)
    now.add((info.split()[2], path))

paths = {}  # content -> every path that ever had it
raw = git("log", "--all", "-m", "--root", "--raw", "--no-abbrev", "--no-renames", "-z", "--format=").split(b"\0")
for i, line in enumerate(raw):
    if re.match(rb"\s*:\d+ (100|120)\d+ ", line):
        paths.setdefault(line.split()[3], set()).add(raw[i + 1])

found, data = set(), set()
cat = subprocess.Popen(["git", "-C", REPO, "cat-file", "--batch"], stdin=subprocess.PIPE, stdout=subprocess.PIPE)
for content, names in paths.items():
    cat.stdin.write(content + b"\n")
    cat.stdin.flush()
    size = int(cat.stdout.readline().split()[2])
    kinds = look(cat.stdout.read(size + 1)[:-1])
    for name in names:
        where, path = "now" if (content, name) in now else "history", name.decode(errors="replace")
        found |= {(where, kind, path) for kind in kinds}
        if re.search(RISKY_FILE, path, re.IGNORECASE):
            found.add((where, "risky file", path))
        if re.search(DATA_FILE, path, re.IGNORECASE):
            data.add((where, path))
cat.stdin.close()
messages = git("log", "--all", "--format=%B") + git("for-each-ref", "--format=%(contents)", "refs/tags")
found |= {("history", kind, "(commit and tag messages)") for kind in look(messages)}

print(f"{len(found)} findings")
for where, kind, path in sorted(found):
    print(f"  {where:8} {kind:16} {path}")
print(f"{len(data)} data files: check the license of each one")
for where, path in sorted(data):
    print(f"  {where:8} {path}")
print("Names and emails that become public:")
people = git("log", "--all", "--format=%an <%ae>%n%cn <%ce>").decode(errors="replace")
for person in sorted(set(people.splitlines())):
    print(f"  {person}")
```

`now` means that the file is in the current version. `history` means an older version, another branch or a message.

## What can go wrong

- **The list has findings that are not real.** The snippet matches words, not meaning. Code that reads a password from the environment is an example. Open the file and decide.
- **The list is empty, but the repo is not safe.** The snippet knows only the patterns in `LOOK_FOR`. It does not see names of people, private places, text in images, scanned PDFs or a zip inside a zip.
- **The password is still there after you cleaned the project.** You changed the source of the layer, but QGIS kept the old one. Remove the layer, add it again and save.
- **"project inside" appears.** A QGIS project is saved in a GeoPackage, and the snippet does not open it. Load it in QGIS, save it as `.qgs` and check that file.
- **"Git LFS file" appears.** Git LFS keeps large files outside the normal history. The snippet sees only a pointer, so check the real file by hand.
- **"zip not readable" appears.** The zip is damaged or has a password. Open it by hand, or leave it out.
- **A finding is in `history` and you cannot see the file.** Run `git log --all --oneline -- <path>` to find its commits.
- **You delete the file and publish.** The old version is still there. Use a new repo, as in step 8.
- **You publish a repo that was already shared.** Other people can have copies. Change the passwords, because removing them is not enough.

## How to check

Do this by hand, on a copy, without the snippet. It covers the QGIS projects, not the other files.

1. Clone the repo into a new folder: `git clone <your-repo> check-copy`. Open a terminal in `check-copy`.
2. List every QGIS project in the history, backups included:
   `git -c core.quotepath=false log --all --name-only --format= -- "*.qgz" "*.qgs" "*.qgs~"`.
3. List the commits of one project: `git log --all --diff-filter=AM --format=%h -- "<path>"`. An empty answer means that the path is wrong.
4. Take one version out: `git checkout <commit> -- "<path>"`.
5. If it is a `.qgz`, rename the copy to `.zip` and extract it. Open the `.qgs` file in a text editor.
6. Search for `password=`, `host=`, `saveUser=`, the letter of your disk, such as `C:`, and `\\`, which starts a network path.
7. Repeat steps 4 to 6 for each version and each project.

**Expected result:** no search finds anything that you want to keep private.
**Failed check:** you see a value after `password=`, a server name or a folder of your computer. Go back to step 4 of the play.

## Tested with

The test used two small repos, on Windows 11. The clean one gave 0 findings.
The other had a fake password in a deleted project, a backup file, a tag message and a copied file. The snippet found all of them.
The check by hand gave the same result on the QGIS projects.
A separate reader, an agent that did not know the play, followed a first draft. The published text corrects what stopped it.
Version 2 adds the option of QGIS 4 that leaves out the user name. We tried both names in both versions.

- Tools: git 2.54.0, Python 3.14.5, QGIS 3.44.10. For version 2, QGIS 4.2.3 too
- Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain
- Date: 2026-12-24, and 2026-12-27 for version 2
- Extracts of the tests, with the ones that failed: [how we tested](../trials/before-you-make-a-gis-repo-public.md)
- Not tested: Linux and macOS, a real PostgreSQL connection, real Git LFS files, repos with a long history. The QGIS projects were changed with Python, not in the QGIS windows.
