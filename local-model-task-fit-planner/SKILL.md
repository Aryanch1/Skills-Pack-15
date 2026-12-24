---
name: Local Model Task Fit Planner
description: "Decides which tasks a local model can own, which need cloud help, and which must stay human, based on tested quality. Trigger with /local-model-task-fit-planner, or in plain words such as use Local Model Task Fit Planner for this. Help trigger: /local-model-task-fit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Local Model Task Fit Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Decides which tasks a local model can own, which need cloud help, and which must stay human, based on tested quality.

## How to trigger this skill

**Command style**

- `/local-model-task-fit-planner`
- `/local-model-task-fit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local Model Task Fit Planner for this"
- "Decides which tasks a local model can own, which need cloud help, and which must stay human, based on tested quality."
- "Run /local-model-task-fit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/local-model-task-fit-planner help`
- "What does /local-model-task-fit-planner do?"
- "What does this skill do?"
- "Explain the Local Model Task Fit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks the user runs weekly
2. local model and hardware available
3. quality bar per task

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Test the local model on five real examples per task.
2. Score pass, fixable, or fail against the quality bar.
3. Assign each task local, hybrid, or cloud with the test evidence.
4. Retest after any model or prompt change.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL MODEL TASK FIT PLANNER RESULT
Test results: <...>
Task assignments: <...>
Evidence notes: <...>
Retest trigger: <...>
```

## Honesty rules

- Local and private does not mean good enough; failed tasks stay on stronger models.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 16 GB laptop; tasks are summaries, email drafts, code help, and invoice reading.

Output:

```
LOCAL MODEL TASK FIT PLANNER RESULT
Test results: Summaries pass 5 of 5; email drafts fixable; code help fails 3 of 5; invoices pass with review.
Task assignments: Local owns summaries; hybrid for email and invoices; cloud for code help.
Evidence notes: Evidence saved per task with the five examples used.
Retest trigger: Retest when the local model version changes.
```
