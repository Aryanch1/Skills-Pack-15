---
name: Vibe App Dependency Update Planner
description: "Plans dependency updates for a vibe coded app without breaking production: audit first, batch small, test the money paths. Trigger with /vibe-app-dependency-update-planner, or in plain words such as use Vibe App Dependency Update Planner for this. Help trigger: /vibe-app-dependency-update-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vibe App Dependency Update Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coded App Safety and Launch

Plans dependency updates for a vibe coded app without breaking production: audit first, batch small, test the money paths.

## How to trigger this skill

**Command style**

- `/vibe-app-dependency-update-planner`
- `/vibe-app-dependency-update-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Dependency Update Planner for this"
- "Plans dependency updates for a vibe coded app without breaking production: audit first, batch small, test the money paths."
- "Run /vibe-app-dependency-update-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-dependency-update-planner help`
- "What does /vibe-app-dependency-update-planner do?"
- "What does this skill do?"
- "Explain the Vibe App Dependency Update Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. package list and audit warnings
2. test coverage on critical flows
3. deploy and rollback method

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Run the audit and separate critical fixes from noise.
2. Update in small batches: patches, then minors, majors alone.
3. Test signup, payment, and core flow after each batch.
4. Keep rollback one deploy away until batches settle.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP DEPENDENCY UPDATE PLANNER RESULT
Audit triage: <...>
Batch order: <...>
Critical flow tests: <...>
Rollback readiness: <...>
```

## Honesty rules

- Never update everything at once the night before a launch or demo.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: App shows 14 audit warnings, two critical, no automated tests.

Output:

```
VIBE APP DEPENDENCY UPDATE PLANNER RESULT
Audit triage: Two critical fixes first; eleven low warnings scheduled monthly.
Batch order: Patches batch one, minors batch two, one major alone later.
Critical flow tests: Manual checklist covers signup, checkout, and main dashboard.
Rollback readiness: Previous deploy kept ready to restore for 48 hours.
```
