---
name: Trades Review Request After Job Planner
description: "Asks for reviews after a finished trades job at the right moment, with a direct link and no pressure or incentives. Trigger with /trades-review-request-after-job-planner, or in plain words such as use Trades Review Request After Job Planner for this. Help trigger: /trades-review-request-after-job-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Trades Review Request After Job Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Asks for reviews after a finished trades job at the right moment, with a direct link and no pressure or incentives.

## How to trigger this skill

**Command style**

- `/trades-review-request-after-job-planner`
- `/trades-review-request-after-job-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Trades Review Request After Job Planner for this"
- "Asks for reviews after a finished trades job at the right moment, with a direct link and no pressure or incentives."
- "Run /trades-review-request-after-job-planner on my details"

**Help style** - hear what this skill does without running it:

- `/trades-review-request-after-job-planner help`
- "What does /trades-review-request-after-job-planner do?"
- "What does this skill do?"
- "Explain the Trades Review Request After Job Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. job completion signal
2. review platform link
3. who sends the ask

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Trigger the ask when the job is marked complete and paid.
2. Thank the customer naming the actual work done.
3. Send the direct review link in one short message.
4. Route unhappy replies to the owner before any public ask.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TRADES REVIEW REQUEST AFTER JOB PLANNER RESULT
Trigger moment: <...>
Thank you line: <...>
Review link message: <...>
Unhappy path: <...>
```

## Honesty rules

- Never offer discounts or gifts for reviews and never filter only happy customers to public sites.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Plumbing jobs marked complete in the dispatch app; owner wants more Google reviews.

Output:

```
TRADES REVIEW REQUEST AFTER JOB PLANNER RESULT
Trigger moment: Ask sends two hours after completion and payment.
Thank you line: Message thanks them for the water heater replacement by name.
Review link message: One short text with the direct review link.
Unhappy path: Unhappy reply goes to owner same day with a fix offer, no public ask.
```
