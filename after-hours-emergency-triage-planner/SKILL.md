---
name: After Hours Emergency Triage Planner
description: "Triages after hours calls into emergency now, first job tomorrow, or wait for business hours, with clear caller wording. Trigger with /after-hours-emergency-triage-planner, or in plain words such as use After Hours Emergency Triage Planner for this. Help trigger: /after-hours-emergency-triage-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# After Hours Emergency Triage Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Triages after hours calls into emergency now, first job tomorrow, or wait for business hours, with clear caller wording.

## How to trigger this skill

**Command style**

- `/after-hours-emergency-triage-planner`
- `/after-hours-emergency-triage-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use After Hours Emergency Triage Planner for this"
- "Triages after hours calls into emergency now, first job tomorrow, or wait for business hours, with clear caller wording."
- "Run /after-hours-emergency-triage-planner on my details"

**Help style** - hear what this skill does without running it:

- `/after-hours-emergency-triage-planner help`
- "What does /after-hours-emergency-triage-planner do?"
- "What does this skill do?"
- "Explain the After Hours Emergency Triage Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. emergencies the business truly handles
2. on call roster and limits
3. callout fee policy the owner set

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Ask three triage questions: safety, damage spreading, service fully out.
2. Sort into now, tomorrow first, or business hours with reasons.
3. State the callout fee before dispatch when the owner policy requires it.
4. Give wait category callers a booked slot, not a vague promise.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AFTER HOURS EMERGENCY TRIAGE PLANNER RESULT
Triage questions: <...>
Sort categories: <...>
Fee wording: <...>
Booked alternative: <...>
```

## Honesty rules

- Never talk a caller out of a real safety emergency to protect the roster.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Electrician gets night calls: sparking board, one dead outlet, quote requests.

Output:

```
AFTER HOURS EMERGENCY TRIAGE PLANNER RESULT
Triage questions: Questions cover sparks or smell, power fully out, and medical equipment at home.
Sort categories: Sparking board is now; dead outlet is tomorrow first; quotes wait for hours.
Fee wording: Callout fee stated before dispatch and confirmed by the caller.
Booked alternative: Wait callers leave with a booked morning slot and text confirmation.
```
