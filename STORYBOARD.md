# Storyboard

How the work in this collection went, one story for each finished step. The newest is first.
Each story has the same four scenes: the problem, what we did not expect, the result, and what is still open.

What comes next is in the [roadmap](ROADMAP.md).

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
