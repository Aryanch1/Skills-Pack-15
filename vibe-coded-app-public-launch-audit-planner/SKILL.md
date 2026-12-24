---
name: Vibe Coded App Public Launch Audit Planner
description: "Audits a vibe coded app before public launch: exposed keys, open databases, missing auth checks, and debug leftovers. Trigger with /vibe-coded-app-public-launch-audit-planner, or in plain words such as use Vibe Coded App Public Launch Audit Planner for this. Help trigger: /vibe-coded-app-public-launch-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vibe Coded App Public Launch Audit Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coded App Safety and Launch

Audits a vibe coded app before public launch: exposed keys, open databases, missing auth checks, and debug leftovers.

## How to trigger this skill

**Command style**

- `/vibe-coded-app-public-launch-audit-planner`
- `/vibe-coded-app-public-launch-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe Coded App Public Launch Audit Planner for this"
- "Audits a vibe coded app before public launch: exposed keys, open databases, missing auth checks, and debug leftovers."
- "Run /vibe-coded-app-public-launch-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-coded-app-public-launch-audit-planner help`
- "What does /vibe-coded-app-public-launch-audit-planner do?"
- "What does this skill do?"
- "Explain the Vibe Coded App Public Launch Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. app stack and where it is hosted
2. features touching user data or payments
3. who has admin access

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Search the shipped code for keys and secrets.
2. Test database rules as a logged out stranger.
3. Check every admin and data route requires real auth.
4. Remove debug pages, test accounts, and verbose errors.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE CODED APP PUBLIC LAUNCH AUDIT PLANNER RESULT
Secret scan: <...>
Database rules test: <...>
Auth route check: <...>
Debug cleanup: <...>
```

## Honesty rules

- An audit checklist is not a penetration test; say what was not tested.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Solo builder launching a habit app with user accounts and a public database.

Output:

```
VIBE CODED APP PUBLIC LAUNCH AUDIT PLANNER RESULT
Secret scan: One analytics key is public by design; no server secrets found in code.
Database rules test: Logged out test could read user habits; rules tightened to owner only.
Auth route check: Admin page required login but not admin role; role check added.
Debug cleanup: Debug endpoint and test user removed before launch.
```
