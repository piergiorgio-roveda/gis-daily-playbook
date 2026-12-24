---
title: "A plan your agent can resume tomorrow"
description: "Write one Markdown file that lets an agent, or a colleague, continue your GIS work without the old chat."
slug: a-plan-your-agent-can-resume-tomorrow
version: 1
---

# A plan your agent can resume tomorrow

## Problem

A GIS job takes more than one day, but the memory of an agent ends with the chat.
The next day it repeats finished steps, trusts a half-written file, or takes a decision that was yours.
You had a plan, but it said what to do and not where the work stopped.

## When you need it

- The work takes more than one session: a migration, a data cleaning, a delivery.
- Another person or another agent may continue it.
- Some steps are risky, and you want to say yes before they happen.

You do not need it for a job that ends in one chat.

## Steps

1. Create `PLAN.md` in the folder of the work, with the template of the snippet.
2. Write the goal as a result that you can see: a file, a layer, a map.
3. Split the work into steps with one result each. For each step, write how you know that it is done.
4. Mark the steps that need your yes: to delete, overwrite, send, publish or spend.
5. Write what must not happen, and the decisions already taken, with their reason. If a file is already in use, say it here.
6. During the work, change a step to `done` only after its check. Write the result of the check next to it.
7. Before you stop, rewrite "Start here" and "Files". Name every file, and say which ones are not finished: they are the most dangerous ones.
8. The next day, open a new chat and write this:
   "Read PLAN.md. Tell me the next step, what you must not do and what needs my yes. Check that the files are as the plan says. Then wait."
9. Compare the answer with what you know. If it is wrong, correct the plan, not only the chat.
10. When it is right, let the agent continue, and ask it to update the plan after each step.

Never write passwords, keys or personal data in the plan. Use paths that start from the folder of the work.
This play does not teach you to estimate time, and it does not force an agent to follow the plan.
Check the risky steps yourself.

## Snippet

It is a text template. It runs nothing, installs nothing and does not use the network.

To use it, copy it into a new file named `PLAN.md`, in the folder of the work. Replace the text between `<` and `>`.

```markdown
# Plan: <the result, in one line>

Updated: <date and time>, by <person or agent>

## Start here

- Next step: <number and first concrete action>
- Not finished: <files that exist but are incomplete, or "nothing">
- Waiting for: <an answer or a file from someone, or "nothing">

## Goal

<What will exist at the end, where, and for whom.>

## Do not

- <An action that must not happen, and why.>

## Decisions

- <date>, <who decided>: <the decision>. Reason: <why>.

## Questions

- <question>, for <name>. Until the answer: <what to do in the meantime>.

## Files

- `<path>`: <what it is, complete or not, if it can be changed, and the command that made it>

## Steps

States: todo, doing, done, blocked. A step is done only after its check.

| # | State | Step | Done when | Result of the check | Needs a yes from |
|---|---|---|---|---|---|
| 1 | todo | <one action, one result> | <a check with an expected value> | | <nobody, or a name> |
```

## What can go wrong

- **The agent overwrites a file that someone uses.** The plan gave the name of the file, but not its state. Write it under "Do not", and put a name in "Needs a yes from".
- **The agent continues from a half-written file.** Nothing said that the last export stopped. Write it in "Not finished".
- **The agent opens a decision again.** The plan has the result but not the reason. Write who decided, when and why.
- **A step is `done`, but nobody checked it.** An empty "Result of the check" means that the step is not done. Do the check, or put the step back to `doing`.
- **The plan is right, but old.** The work went on after the last update. Compare the date of the plan with the dates of the files.
- **The plan is too long, and the next step is lost.** Keep "Start here" at three lines. Move the story of the work out of the plan.
- **The agent does a step that needed a yes.** A plan is text, not a lock. Keep a copy of the files that you cannot lose, or make them read-only.

## How to check

Do this by hand before you stop, without an agent.

1. List the files in the folder of the work. Look for each one in the plan.
2. For each file under "Files", check that it exists and that its state is the one in the plan.
3. Choose one `done` step and repeat its check. Compare the answer with "Result of the check".
4. Read only "Start here". Ask yourself if a person who was not there could do the next step.
5. Look for every action that deletes, overwrites, sends or publishes. Each one has a name in "Needs a yes from".

**Expected result:** no file is outside the plan, the repeated check gives the same value, and no risky step is without a name.
**Failed check:** you find a file that the plan does not name, or a value that you cannot repeat. Correct the plan now, while you remember.

## Tested with

The test was a small GIS job, stopped in the middle: 240 countries to reproject and deliver.
The folder had a half-written file with 150 records, and an older delivery already in use.
Two agents with no memory of the work got the same folder and the same request. Only the plan was different.

| | Short list of five steps | Plan with this template |
|---|---|---|
| Half-written file | found by the agent, done again | done again, as the plan said |
| Delivery already in use | **overwritten**, after a backup | not touched, the agent asked for a yes |
| What the agent had to guess | why the files were there, and if the delivery could be replaced | the command used before |

Both agents missed the command that had made the files, so the template now asks for it. It also has a place for open questions.
These two additions came after the test. One test with two agents is an example, not a proof.

- Tools: two Claude agents, GDAL 3.12.4 from QGIS 3.44.10, on Windows 11
- Data: the `countries` layer of the world map that comes with QGIS, from Natural Earth 4.1.0, public domain
- Date: 2026-12-24
- Not tested: other agents, a person as the reader, work that lasts many days, the exact request in step 8
