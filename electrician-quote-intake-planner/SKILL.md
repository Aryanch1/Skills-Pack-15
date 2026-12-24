---
name: Electrician Quote Intake Planner
description: "Collects electrician quote requests with photos and panel details so quotes are accurate without a free site visit for every job. Trigger with /electrician-quote-intake-planner, or in plain words such as use Electrician Quote Intake Planner for this. Help trigger: /electrician-quote-intake-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Electrician Quote Intake Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Collects electrician quote requests with photos and panel details so quotes are accurate without a free site visit for every job.

## How to trigger this skill

**Command style**

- `/electrician-quote-intake-planner`
- `/electrician-quote-intake-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Electrician Quote Intake Planner for this"
- "Collects electrician quote requests with photos and panel details so quotes are accurate without a free site visit for every job."
- "Run /electrician-quote-intake-planner on my details"

**Help style** - hear what this skill does without running it:

- `/electrician-quote-intake-planner help`
- "What does /electrician-quote-intake-planner do?"
- "What does this skill do?"
- "Explain the Electrician Quote Intake Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. job types quoted remotely
2. photos and details needed per job
3. jobs that always need a site visit

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Ask for panel photo, job photos, and room measurements where relevant.
2. Separate fixed price jobs from estimate range jobs.
3. Book site visits only for panel upgrades and fault finding.
4. Send quote with inclusions, exclusions, and validity days.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ELECTRICIAN QUOTE INTAKE PLANNER RESULT
Photo checklist: <...>
Fixed versus estimate: <...>
Site visit rule: <...>
Quote contents: <...>
```

## Honesty rules

- A photo quote must state what could change the price once walls are opened.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Requests for ceiling fans, extra outlets, and panel upgrades.

Output:

```
ELECTRICIAN QUOTE INTAKE PLANNER RESULT
Photo checklist: Checklist: panel photo, ceiling height, existing fitting photo.
Fixed versus estimate: Fans and outlets fixed price; panel upgrades estimate after visit.
Site visit rule: Fault finding and panel work always get a site visit first.
Quote contents: Quote lists inclusions, exclusions, and 30 day validity.
```
