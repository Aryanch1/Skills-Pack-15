---
name: Skill Update Announcement Planner
description: "Writes a skill update announcement that tells buyers what changed, what breaks, and what to do, in that order. Trigger with /skill-update-announcement-planner, or in plain words such as use Skill Update Announcement Planner for this. Help trigger: /skill-update-announcement-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Skill Update Announcement Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills Marketplace and Distribution

Writes a skill update announcement that tells buyers what changed, what breaks, and what to do, in that order.

## How to trigger this skill

**Command style**

- `/skill-update-announcement-planner`
- `/skill-update-announcement-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skill Update Announcement Planner for this"
- "Writes a skill update announcement that tells buyers what changed, what breaks, and what to do, in that order."
- "Run /skill-update-announcement-planner on my details"

**Help style** - hear what this skill does without running it:

- `/skill-update-announcement-planner help`
- "What does /skill-update-announcement-planner do?"
- "What does this skill do?"
- "Explain the Skill Update Announcement Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. changes in the new version
2. any breaking trigger or output change
3. how buyers get the update

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Lead with the buyer visible improvement, not internal refactors.
2. Name breaking changes separately with the exact new command.
3. Give update steps in three lines or fewer.
4. Invite bug reports with the detail that helps debugging.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SKILL UPDATE ANNOUNCEMENT PLANNER RESULT
Headline change: <...>
Breaking changes: <...>
Update steps: <...>
Bug report ask: <...>
```

## Honesty rules

- Never bury a breaking change under marketing lines.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Caption skill v4 adds brand voice memory and renames one command.

Output:

```
SKILL UPDATE ANNOUNCEMENT PLANNER RESULT
Headline change: New: captions now remember your brand voice between runs.
Breaking changes: Breaking: old command retired; new command named in the announcement.
Update steps: Update: replace the folder, run help once, keep your saved voice file.
Bug report ask: Bug reports ask for input type and expected versus actual output.
```
