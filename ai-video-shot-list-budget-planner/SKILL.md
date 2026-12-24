---
name: Ai Video Shot List Budget Planner
description: "Builds an AI video shot list with generation budget per shot, retries allowed, and cheaper alternatives for risky scenes. Trigger with /ai-video-shot-list-budget-planner, or in plain words such as use Ai Video Shot List Budget Planner for this. Help trigger: /ai-video-shot-list-budget-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Ai Video Shot List Budget Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and AI Video Briefs

Builds an AI video shot list with generation budget per shot, retries allowed, and cheaper alternatives for risky scenes.

## How to trigger this skill

**Command style**

- `/ai-video-shot-list-budget-planner`
- `/ai-video-shot-list-budget-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Ai Video Shot List Budget Planner for this"
- "Builds an AI video shot list with generation budget per shot, retries allowed, and cheaper alternatives for risky scenes."
- "Run /ai-video-shot-list-budget-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-video-shot-list-budget-planner help`
- "What does /ai-video-shot-list-budget-planner do?"
- "What does this skill do?"
- "Explain the Ai Video Shot List Budget Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. script or scene outline
2. generation tool and credit cost
3. total budget the owner set

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Break the script into shots with duration and difficulty.
2. Assign credits per shot including expected retries.
3. Flag shots likely to fail: hands, crowds, readable text.
4. Plan a cheaper fallback shot for each risky scene.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI VIDEO SHOT LIST BUDGET PLANNER RESULT
Shot list: <...>
Credit budget: <...>
Risky shots: <...>
Fallback shots: <...>
```

## Honesty rules

- Retry estimates must come from past generations, not hope; state the assumption.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 30 second product video, eight shots, fixed credit budget from the owner.

Output:

```
AI VIDEO SHOT LIST BUDGET PLANNER RESULT
Shot list: Eight shots listed with seconds and movement per shot.
Credit budget: Budget weights hero product shot highest, cutaways lowest.
Risky shots: Close hand interaction and on screen text flagged risky.
Fallback shots: Fallback: product on rotating stand replaces hand shot if retries fail.
```
