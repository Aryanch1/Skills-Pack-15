---
name: Vibe App Backup Restore Drill Planner
description: "Plans backups and a real restore drill for a vibe coded app so recovery is proven, not assumed. Trigger with /vibe-app-backup-restore-drill-planner, or in plain words such as use Vibe App Backup Restore Drill Planner for this. Help trigger: /vibe-app-backup-restore-drill-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vibe App Backup Restore Drill Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coded App Safety and Launch

Plans backups and a real restore drill for a vibe coded app so recovery is proven, not assumed.

## How to trigger this skill

**Command style**

- `/vibe-app-backup-restore-drill-planner`
- `/vibe-app-backup-restore-drill-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Backup Restore Drill Planner for this"
- "Plans backups and a real restore drill for a vibe coded app so recovery is proven, not assumed."
- "Run /vibe-app-backup-restore-drill-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-backup-restore-drill-planner help`
- "What does /vibe-app-backup-restore-drill-planner do?"
- "What does this skill do?"
- "Explain the Vibe App Backup Restore Drill Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. database and file storage used
2. how much data loss is acceptable
3. who can run a restore

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Schedule automatic backups matched to the loss tolerance.
2. Restore into a test environment, not over production.
3. Time the restore and check sample records open correctly.
4. Write the restore steps where a second person can follow them.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP BACKUP RESTORE DRILL PLANNER RESULT
Backup schedule: <...>
Restore drill: <...>
Timing and checks: <...>
Runbook location: <...>
```

## Honesty rules

- An untested backup is a hope; only a timed restore counts as protection.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Small CRM with customer records; daily backups claimed by the host.

Output:

```
VIBE APP BACKUP RESTORE DRILL PLANNER RESULT
Backup schedule: Daily database backup plus weekly export the owner controls.
Restore drill: Drill restores last night backup into a test project.
Timing and checks: Restore took 22 minutes; sample customers and notes verified.
Runbook location: Runbook stored with account recovery details, reviewed quarterly.
```
