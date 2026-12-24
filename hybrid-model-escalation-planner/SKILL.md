---
name: Hybrid Model Escalation Planner
description: "Designs hybrid routing where a small local model tries first and escalates to cloud only on defined triggers. Trigger with /hybrid-model-escalation-planner, or in plain words such as use Hybrid Model Escalation Planner for this. Help trigger: /hybrid-model-escalation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Hybrid Model Escalation Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Designs hybrid routing where a small local model tries first and escalates to cloud only on defined triggers.

## How to trigger this skill

**Command style**

- `/hybrid-model-escalation-planner`
- `/hybrid-model-escalation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Hybrid Model Escalation Planner for this"
- "Designs hybrid routing where a small local model tries first and escalates to cloud only on defined triggers."
- "Run /hybrid-model-escalation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/hybrid-model-escalation-planner help`
- "What does /hybrid-model-escalation-planner do?"
- "What does this skill do?"
- "Explain the Hybrid Model Escalation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks and volume
2. local model strengths and limits
3. cost of a wrong answer per task

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define escalation triggers: low confidence, long input, high stakes.
2. Let local handle routine volume end to end.
3. Send escalations with local draft attached to save cloud tokens.
4. Review escalated cases weekly to tune triggers.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HYBRID MODEL ESCALATION PLANNER RESULT
Escalation triggers: <...>
Local owned work: <...>
Escalation packet: <...>
Trigger tuning: <...>
```

## Honesty rules

- Escalation rules must be observable, not the model quietly guessing it did fine.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support inbox: 200 messages a day, local model drafts, cloud for hard cases.

Output:

```
HYBRID MODEL ESCALATION PLANNER RESULT
Escalation triggers: Triggers: billing disputes, angry tone, missing order data, low confidence.
Local owned work: Local drafts routine shipping and hours questions fully.
Escalation packet: Cloud receives the message plus local draft and the trigger reason.
Trigger tuning: Weekly review moves two repeat triggers into local templates.
```
