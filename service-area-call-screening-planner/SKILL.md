---
name: Service Area Call Screening Planner
description: "Screens calls by service area and job fit so crews stop driving to jobs the business cannot profitably take. Trigger with /service-area-call-screening-planner, or in plain words such as use Service Area Call Screening Planner for this. Help trigger: /service-area-call-screening-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Service Area Call Screening Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Screens calls by service area and job fit so crews stop driving to jobs the business cannot profitably take.

## How to trigger this skill

**Command style**

- `/service-area-call-screening-planner`
- `/service-area-call-screening-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Service Area Call Screening Planner for this"
- "Screens calls by service area and job fit so crews stop driving to jobs the business cannot profitably take."
- "Run /service-area-call-screening-planner on my details"

**Help style** - hear what this skill does without running it:

- `/service-area-call-screening-planner help`
- "What does /service-area-call-screening-planner do?"
- "What does this skill do?"
- "Explain the Service Area Call Screening Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. service area boundaries
2. minimum job size or type
3. referral partners for out of area work

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Ask suburb or postcode early in the call, politely.
2. Decline out of area with a referral name, not a dead end.
3. Flag small jobs for bundling by area on set days.
4. Log declined areas monthly to spot expansion demand.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SERVICE AREA CALL SCREENING PLANNER RESULT
Area question: <...>
Polite decline: <...>
Small job bundling: <...>
Demand log: <...>
```

## Honesty rules

- Screening must be about area and fit, never about who the caller is.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Cleaning company serves a 15 mile radius; calls come from 40 miles out.

Output:

```
SERVICE AREA CALL SCREENING PLANNER RESULT
Area question: Second question asks suburb before quoting anything.
Polite decline: Out of area callers get a named partner company recommendation.
Small job bundling: Small jobs grouped by neighborhood on Tuesdays.
Demand log: Monthly log shows one suburb with steady demand worth adding.
```
