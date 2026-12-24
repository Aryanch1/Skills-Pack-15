---
name: Cloud To Local Migration Planner
description: "Plans moving a workflow from cloud AI to local models in stages, with quality gates and a rollback path. Trigger with /cloud-to-local-migration-planner, or in plain words such as use Cloud To Local Migration Planner for this. Help trigger: /cloud-to-local-migration-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Cloud To Local Migration Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Plans moving a workflow from cloud AI to local models in stages, with quality gates and a rollback path.

## How to trigger this skill

**Command style**

- `/cloud-to-local-migration-planner`
- `/cloud-to-local-migration-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Cloud To Local Migration Planner for this"
- "Plans moving a workflow from cloud AI to local models in stages, with quality gates and a rollback path."
- "Run /cloud-to-local-migration-planner on my details"

**Help style** - hear what this skill does without running it:

- `/cloud-to-local-migration-planner help`
- "What does /cloud-to-local-migration-planner do?"
- "What does this skill do?"
- "Explain the Cloud To Local Migration Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. workflow and current cloud cost
2. privacy or offline reason to move
3. quality checks that must still pass

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Move read only, low risk steps first.
2. Run local and cloud side by side on real inputs for one week.
3. Cut over only steps that pass the quality gate.
4. Keep cloud fallback wired for failures and spikes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CLOUD TO LOCAL MIGRATION PLANNER RESULT
Migration order: <...>
Parallel run plan: <...>
Cutover gates: <...>
Rollback path: <...>
```

## Honesty rules

- Saving money by silently lowering quality is not a migration, it is a downgrade.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Email triage costs rising; owner wants local first for privacy.

Output:

```
CLOUD TO LOCAL MIGRATION PLANNER RESULT
Migration order: Step one local: label and sort. Step two: draft replies. Sending stays human.
Parallel run plan: One week parallel run compares labels and drafts on real mail.
Cutover gates: Cut over labeling after 95 percent agreement; drafts stay hybrid.
Rollback path: Cloud path remains one toggle away if agreement drops.
```
