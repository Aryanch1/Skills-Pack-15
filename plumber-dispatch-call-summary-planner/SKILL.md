---
name: Plumber Dispatch Call Summary Planner
description: "Turns plumbing call intake into a dispatch summary the assigned plumber can act on without calling back for basics. Trigger with /plumber-dispatch-call-summary-planner, or in plain words such as use Plumber Dispatch Call Summary Planner for this. Help trigger: /plumber-dispatch-call-summary-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Plumber Dispatch Call Summary Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Turns plumbing call intake into a dispatch summary the assigned plumber can act on without calling back for basics.

## How to trigger this skill

**Command style**

- `/plumber-dispatch-call-summary-planner`
- `/plumber-dispatch-call-summary-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Plumber Dispatch Call Summary Planner for this"
- "Turns plumbing call intake into a dispatch summary the assigned plumber can act on without calling back for basics."
- "Run /plumber-dispatch-call-summary-planner on my details"

**Help style** - hear what this skill does without running it:

- `/plumber-dispatch-call-summary-planner help`
- "What does /plumber-dispatch-call-summary-planner do?"
- "What does this skill do?"
- "Explain the Plumber Dispatch Call Summary Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. intake details collected on the call
2. dispatch board or app used
3. parts commonly needed per job type

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Summarize problem, access notes, and shutoff location if known.
2. Flag likely parts to load before leaving the yard.
3. Note pets, parking, and tenant versus owner contact.
4. Send summary to the assigned plumber and the office copy.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PLUMBER DISPATCH CALL SUMMARY PLANNER RESULT
Dispatch summary: <...>
Parts to load: <...>
Access notes: <...>
Send list: <...>
```

## Honesty rules

- Guessed parts are suggestions; label them likely, never certain.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Call: leaking water heater in a garage, tenant home, dog in yard.

Output:

```
PLUMBER DISPATCH CALL SUMMARY PLANNER RESULT
Dispatch summary: Summary: water heater leak, garage access, shutoff by the meter.
Parts to load: Likely parts: heater element, drain valve, flexible connectors.
Access notes: Dog in yard, park in driveway, tenant is contact, owner approves cost.
Send list: Summary sent to assigned plumber and office board.
```
