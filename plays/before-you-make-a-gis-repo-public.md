---
title: "Before you make a GIS repo public"
description: "Find the passwords, server names, local paths and data that stay hidden in QGIS projects and in the git history."
slug: before-you-make-a-gis-repo-public
version: 1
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

1. Commit or set aside your open changes, so that you know what you are checking.
2. Run the snippet on the repo. By hand, follow "How to check" for every QGIS project.
3. Look at each finding. A finding is a place to look, not a proof.
4. Change every real password and key where it is used, even if the file is already deleted.
5. For each data file, read its license. Keep it only if the license lets you share it again.
6. Clean the QGIS projects that stay:
   - replace saved passwords with a QGIS authentication configuration: the project then holds only its short code;
   - use a PostgreSQL service if the server name must stay private too;
   - save layer paths as relative, in the project properties;
   - set `core/projects/anonymize_saved_projects` to `true`, in the advanced settings of QGIS, to leave out your user name;
   - save the project again.
7. Decide about the history:
   - no real finding in the history: you can publish this repo;
   - any real finding, or a doubt: keep this repo private and publish a new one.
8. For a new repo, copy the clean files into an empty folder, without the `.git` folder. Then run `git init` there.
9. Before the first commit, set the author name and email that you want everyone to see.
10. Run the snippet and "How to check" again, on the repo that you will publish.

This play does not rewrite the git history, and it does not tell you if a license is right for your case.
It lowers the risk. It cannot prove that a repo is safe.

## Snippet

It reads every file in every commit of one local repo. It writes nothing, deletes nothing and does not use the network.
It needs Python 3 and git, with no other library.

```python
import io, re, subprocess, zipfile

REPO = "path/to/your-repo"  # change this: the folder that contains .git

LOOK_FOR = {
    "password": rb"password['\"]?\s*[=:]\s*['\"]?[^\s'\"&<>]{3,}|://[^\s:/@]+:[^\s:/@]+@",
    "key or token": rb"(api[_-]?key|token|secret)['\"]?\s*[=:]\s*['\"]?[\w-]{12,}|PRIVATE KEY-----",
    "server name": rb"\bhost['\"]?\s*[=:]\s*['\"]?[\w-]+\.[\w.-]+",
    "local path": rb"(?<![a-z])[a-z]:[\\/][\w .-]+[\\/]|/(home|users)/\w+",
    "user name": rb"saveuser(full)?=\"[^\"]+\"",
    "project inside": rb"qgis_projects",  # a QGIS project saved in a GeoPackage
    "Git LFS file": rb"\Aversion https://git-lfs",  # the real file is not read
}
RISKY_FILE = r"(^|/)(\.env[^/]*|\.pgpass|\.?pg_service\.conf|qgis-auth\.db|[^/]+\.(pem|key))$"
DATA_FILE = r"\.(gpkg|shp|dbf|geojson|csv|tiff?|las|laz|sqlite|zip)$"

def git(*args):
    return subprocess.run(["git", "-C", REPO, *args], capture_output=True, check=True).stdout

def look(where, path, body):
    parts = [body]
    if body[:2] == b"PK":  # a zip: .qgz, .kmz, .docx and others
        try:
            with zipfile.ZipFile(io.BytesIO(body)) as z:
                parts += [z.read(name) for name in z.namelist()]
        except Exception:
            found.add((where, "zip not readable", path))
    for what, pattern in LOOK_FOR.items():
        if any(re.search(pattern, part, re.IGNORECASE) for part in parts):
            found.add((where, what, path))

if git("rev-parse", "--is-shallow-repository").strip() == b"true":
    raise SystemExit("This clone has only part of the history. Run: git fetch --unshallow")

found, data = set(), set()
now = {line.split()[2] for line in git("ls-tree", "-r", "HEAD").splitlines()}
cat = subprocess.Popen(["git", "-C", REPO, "cat-file", "--batch"], stdin=subprocess.PIPE, stdout=subprocess.PIPE)
for line in git("rev-list", "--objects", "--all").splitlines():
    oid, _, path = line.partition(b" ")
    if not path:
        continue
    cat.stdin.write(oid + b"\n")
    cat.stdin.flush()
    kind, size = cat.stdout.readline().split()[1:]
    body = cat.stdout.read(int(size) + 1)[:-1]
    if kind != b"blob":
        continue
    where, path = "now" if oid in now else "history", path.decode(errors="replace")
    look(where, path, body)
    if re.search(RISKY_FILE, path, re.IGNORECASE):
        found.add((where, "risky file", path))
    if re.search(DATA_FILE, path, re.IGNORECASE):
        data.add((where, path))
cat.stdin.close()
look("history", "(commit messages)", git("log", "--all", "--format=%B"))

print(f"{len(found)} findings")
for where, what, path in sorted(found):
    print(f"  {where:8} {what:16} {path}")
print(f"{len(data)} data files: check the license of each one")
for where, path in sorted(data):
    print(f"  {where:8} {path}")
print("Names and emails that become public:")
people = git("log", "--all", "--format=%an <%ae>%n%cn <%ce>").decode(errors="replace")
for person in sorted(set(people.splitlines())):
    print(f"  {person}")
```

`now` means that the file is in the current version. `history` means an older version, another branch or a commit message.

## What can go wrong

- **The list has findings that are not secrets.** The snippet matches words, not meaning. Code that reads a password from the environment is an example. Open the file and decide.
- **The list is empty, but the repo is not safe.** The snippet knows a few patterns. It does not read text in images, scanned PDFs, old binary formats or a zip inside a zip.
- **"project inside" appears.** A QGIS project is saved in a GeoPackage, and the snippet does not open it. Load it in QGIS, save it as `.qgs` and check that file.
- **"Git LFS file" appears.** Git LFS keeps large files outside the normal history. The snippet sees only a pointer, so check the real file by hand.
- **"zip not readable" appears.** The zip is damaged or has a password. Open it by hand, or leave it out.
- **A finding is in `history` and you cannot see the file.** Run `git log --all --oneline -- <path>` to find its commits.
- **You delete the file and publish.** The old version is still there. Use a new repo, as in step 8.
- **You publish a repo that was already shared.** Other people can have copies. Change the passwords, because removing them is not enough.

## How to check

Do this by hand, on a copy, without the snippet.

1. Clone the repo into a new folder: `git clone <your-repo> check-copy`. Open a terminal in `check-copy`.
2. List every QGIS project in the history: `git log --all --name-only --format= -- "*.qgz" "*.qgs"`.
3. List the commits of one project: `git log --all --diff-filter=AM --format=%h -- <path>`.
4. Take one version out: `git checkout <commit> -- <path>`.
5. If it is a `.qgz`, rename the copy to `.zip` and extract it. Open the `.qgs` file in a text editor.
6. Search for `password=`, `host=`, `saveUser=` and the letter of your disk, such as `C:`.
7. Repeat steps 4 to 6 for each version and each project.

**Expected result:** no search finds anything that you want to keep private.
**Failed check:** you see a value after `password=`, a server name or a folder of your computer. Go back to step 4 of the play.

## Tested with

The test used two small repos. The clean one gave 0 findings.
The other had a project with a fake password, deleted in a later commit. The snippet and the check by hand both found it.

- Tools: git 2.54.0, Python 3.14.5, QGIS 3.44.10, on Windows 11
- Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain
- Date: 2026-12-24
- Not tested: Linux and macOS, a real PostgreSQL connection, repos with a large history. The QGIS settings were changed with Python, not in the QGIS windows.
