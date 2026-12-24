---
name: Agent Search Api Budget Planner
description: "Budgets search and data API calls for agents so research stays thorough without surprise bills. Trigger with /agent-search-api-budget-planner, or in plain words such as use Agent Search Api Budget Planner for this. Help trigger: /agent-search-api-budget-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Search Api Budget Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Budgets search and data API calls for agents so research stays thorough without surprise bills.

## How to trigger this skill

**Command style**

- `/agent-search-api-budget-planner`
- `/agent-search-api-budget-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Search Api Budget Planner for this"
- "Budgets search and data API calls for agents so research stays thorough without surprise bills."
- "Run /agent-search-api-budget-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-search-api-budget-planner help`
- "What does /agent-search-api-budget-planner do?"
- "What does this skill do?"
- "Explain the Agent Search Api Budget Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. research tasks per week
2. search or data APIs available and their pricing
3. quality needed per task

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set a per task call budget by task value.
2. Cache repeated queries and reuse results across agents.
3. Prefer one good query over five vague ones; log query quality.
4. Alert at 80 percent of monthly budget with top spending tasks.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SEARCH API BUDGET PLANNER RESULT
Per task budgets: <...>
Cache rules: <...>
Query quality log: <...>
Budget alert: <...>
```

## Honesty rules

- Cheaper search that returns junk costs more in retries; budget for accepted answers.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent researches 30 leads a week using a paid search API.

Output:

```
AGENT SEARCH API BUDGET PLANNER RESULT
Per task budgets: Budget five calls per lead, fifteen for high value accounts.
Cache rules: Company lookups cached 30 days and shared across runs.
Query quality log: Queries logged; vague queries rewritten before spending calls.
Budget alert: Alert at 80 percent monthly spend naming the priciest task type.
```
