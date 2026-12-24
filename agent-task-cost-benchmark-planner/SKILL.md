---
name: Agent Task Cost Benchmark Planner
description: "Benchmarks agent cost per finished task across models using the same task set, including retries and human fixes. Trigger with /agent-task-cost-benchmark-planner, or in plain words such as use Agent Task Cost Benchmark Planner for this. Help trigger: /agent-task-cost-benchmark-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Task Cost Benchmark Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Benchmarks agent cost per finished task across models using the same task set, including retries and human fixes.

## How to trigger this skill

**Command style**

- `/agent-task-cost-benchmark-planner`
- `/agent-task-cost-benchmark-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Task Cost Benchmark Planner for this"
- "Benchmarks agent cost per finished task across models using the same task set, including retries and human fixes."
- "Run /agent-task-cost-benchmark-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-task-cost-benchmark-planner help`
- "What does /agent-task-cost-benchmark-planner do?"
- "What does this skill do?"
- "Explain the Agent Task Cost Benchmark Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task types to benchmark
2. models or tools compared
3. what counts as finished and accepted

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Freeze ten representative tasks with acceptance checks.
2. Run each model on the same tasks and record retries.
3. Add human fix minutes to every run cost.
4. Rank by cost per accepted task, not cost per attempt.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT TASK COST BENCHMARK PLANNER RESULT
Benchmark set: <...>
Retry counts: <...>
True cost per task: <...>
Ranking: <...>
```

## Honesty rules

- A benchmark on easy demo tasks misleads; use real work with real acceptance checks.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support reply drafting compared across three models, ten real tickets each.

Output:

```
AGENT TASK COST BENCHMARK PLANNER RESULT
Benchmark set: Ten tickets covering refunds, shipping, and account questions with acceptance rules.
Retry counts: Cheap model retried 6 of 10; mid model 2 of 10; premium 1 of 10.
True cost per task: True cost adds fix minutes; cheap model ends most expensive per accepted reply.
Ranking: Mid model wins for support drafting; premium reserved for escalations.
```
