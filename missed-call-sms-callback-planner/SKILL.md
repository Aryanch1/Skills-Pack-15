---
name: Missed Call Sms Callback Planner
description: "Sends an instant text after a missed call that recovers the job: apology, one question, and a booking link or callback promise. Trigger with /missed-call-sms-callback-planner, or in plain words such as use Missed Call Sms Callback Planner for this. Help trigger: /missed-call-sms-callback-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Missed Call Sms Callback Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Sends an instant text after a missed call that recovers the job: apology, one question, and a booking link or callback promise.

## How to trigger this skill

**Command style**

- `/missed-call-sms-callback-planner`
- `/missed-call-sms-callback-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Missed Call Sms Callback Planner for this"
- "Sends an instant text after a missed call that recovers the job: apology, one question, and a booking link or callback promise."
- "Run /missed-call-sms-callback-planner on my details"

**Help style** - hear what this skill does without running it:

- `/missed-call-sms-callback-planner help`
- "What does /missed-call-sms-callback-planner do?"
- "What does this skill do?"
- "Explain the Missed Call Sms Callback Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. business type and hours
2. booking link or callback process
3. tone the owner wants

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Text within one minute of the missed call.
2. Ask one question: what do you need help with.
3. Offer booking link or a callback window, whichever is real.
4. Stop after one follow up if there is no reply.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MISSED CALL SMS CALLBACK PLANNER RESULT
Text timing: <...>
Opening question: <...>
Booking path: <...>
Follow up limit: <...>
```

## Honesty rules

- Only text people who called the business; never buy numbers for this flow.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Salon misses calls during appointments; online booking link exists.

Output:

```
MISSED CALL SMS CALLBACK PLANNER RESULT
Text timing: Text lands within a minute: sorry we missed you, this is the salon.
Opening question: One question asks service wanted and preferred day.
Booking path: Booking link included with two nearest open slots named.
Follow up limit: One gentle follow up next day, then stop.
```
