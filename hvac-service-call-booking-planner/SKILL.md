---
name: Hvac Service Call Booking Planner
description: "Books HVAC service calls with system details collected upfront so the first visit fixes instead of just looking. Trigger with /hvac-service-call-booking-planner, or in plain words such as use Hvac Service Call Booking Planner for this. Help trigger: /hvac-service-call-booking-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Hvac Service Call Booking Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Books HVAC service calls with system details collected upfront so the first visit fixes instead of just looking.

## How to trigger this skill

**Command style**

- `/hvac-service-call-booking-planner`
- `/hvac-service-call-booking-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Hvac Service Call Booking Planner for this"
- "Books HVAC service calls with system details collected upfront so the first visit fixes instead of just looking."
- "Run /hvac-service-call-booking-planner on my details"

**Help style** - hear what this skill does without running it:

- `/hvac-service-call-booking-planner help`
- "What does /hvac-service-call-booking-planner do?"
- "What does this skill do?"
- "Explain the Hvac Service Call Booking Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. systems serviced and brands
2. common faults by season
3. technician schedule rules

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Collect system type, age, brand, and symptoms on the call.
2. Ask filter and thermostat checks the caller can safely do.
3. Book visit windows with realistic duration by fault type.
4. Text confirmation with prep steps and arrival window.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HVAC SERVICE CALL BOOKING PLANNER RESULT
Intake details: <...>
Safe caller checks: <...>
Visit windows: <...>
Confirmation text: <...>
```

## Honesty rules

- Never ask callers to open panels or handle refrigerant; safety checks stay external.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Summer no cooling calls spike; two technicians; many older split systems.

Output:

```
HVAC SERVICE CALL BOOKING PLANNER RESULT
Intake details: Intake captures brand, age, last service, and whether fan runs.
Safe caller checks: Caller checks filter and thermostat batteries only, nothing opened.
Visit windows: No cooling visits booked 90 minutes; maintenance visits 60.
Confirmation text: Confirmation text lists arrival window and clear access to the unit.
```
