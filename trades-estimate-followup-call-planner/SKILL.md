---
name: Trades Estimate Followup Call Planner
description: "Follows up open trades estimates with a helpful call sequence that answers objections instead of nagging on price. Trigger with /trades-estimate-followup-call-planner, or in plain words such as use Trades Estimate Followup Call Planner for this. Help trigger: /trades-estimate-followup-call-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Trades Estimate Followup Call Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Follows up open trades estimates with a helpful call sequence that answers objections instead of nagging on price.

## How to trigger this skill

**Command style**

- `/trades-estimate-followup-call-planner`
- `/trades-estimate-followup-call-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Trades Estimate Followup Call Planner for this"
- "Follows up open trades estimates with a helpful call sequence that answers objections instead of nagging on price."
- "Run /trades-estimate-followup-call-planner on my details"

**Help style** - hear what this skill does without running it:

- `/trades-estimate-followup-call-planner help`
- "What does /trades-estimate-followup-call-planner do?"
- "What does this skill do?"
- "Explain the Trades Estimate Followup Call Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. open estimates and their ages
2. common objections heard
3. owner rules on discounts

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Call at day two with one helpful addition, such as a start date option.
2. Second touch answers the top objection with proof or warranty detail.
3. Final touch closes the loop politely and keeps the door open.
4. Log every outcome reason to fix future estimates.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TRADES ESTIMATE FOLLOWUP CALL PLANNER RESULT
Day two call: <...>
Objection answer: <...>
Closing touch: <...>
Outcome log: <...>
```

## Honesty rules

- Follow up must never invent a discount the owner did not approve.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bathroom remodel estimates sit open two weeks; price is the stated objection.

Output:

```
TRADES ESTIMATE FOLLOWUP CALL PLANNER RESULT
Day two call: Day two call offers two possible start weeks if they proceed.
Objection answer: Objection answer details warranty and what the cheaper quote excludes.
Closing touch: Final message thanks them and keeps the estimate valid 30 days.
Outcome log: Outcomes logged: price, timing, chose competitor, no reply.
```
