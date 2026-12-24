---
name: Agent Retry Cost Cap Planner
description: "Sets retry caps and stop rules for agents so a stuck task stops spending instead of looping quietly. Trigger with /agent-retry-cost-cap-planner, or in plain words such as use Agent Retry Cost Cap Planner for this. Help trigger: /agent-retry-cost-cap-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Retry Cost Cap Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Sets retry caps and stop rules for agents so a stuck task stops spending instead of looping quietly.

## How to trigger this skill

**Command style**

- `/agent-retry-cost-cap-planner`
- `/agent-retry-cost-cap-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Retry Cost Cap Planner for this"
- "Sets retry caps and stop rules for agents so a stuck task stops spending instead of looping quietly."
- "Run /agent-retry-cost-cap-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-retry-cost-cap-planner help`
- "What does /agent-retry-cost-cap-planner do?"
- "What does this skill do?"
- "Explain the Agent Retry Cost Cap Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent tasks and typical cost per attempt
2. failure modes seen
3. human escalation path

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cap retries per task type based on past success by attempt number.
2. Stop early when the same error repeats unchanged.
3. Escalate to a human with the attempt log attached.
4. Report weekly spend saved by caps and tasks escalated.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT RETRY COST CAP PLANNER RESULT
Retry caps: <...>
Repeat error rule: <...>
Escalation packet: <...>
Weekly report: <...>
```

## Honesty rules

- A retry with nothing changed is spend, not persistence.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Coding agent retries failing tests up to 12 times on some tasks.

Output:

```
AGENT RETRY COST CAP PLANNER RESULT
Retry caps: Cap at three attempts for test fixes; success after three was near zero.
Repeat error rule: Same error twice stops the loop immediately.
Escalation packet: Escalation includes diff, error, and what was already tried.
Weekly report: Weekly report shows capped tasks and estimated spend avoided.
```
