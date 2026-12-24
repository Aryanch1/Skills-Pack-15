---
name: Vibe App Admin Access Lockdown Planner
description: "Locks down admin access in a vibe coded app: fewest admins, strong sign in, and an audit trail of admin actions. Trigger with /vibe-app-admin-access-lockdown-planner, or in plain words such as use Vibe App Admin Access Lockdown Planner for this. Help trigger: /vibe-app-admin-access-lockdown-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vibe App Admin Access Lockdown Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coded App Safety and Launch

Locks down admin access in a vibe coded app: fewest admins, strong sign in, and an audit trail of admin actions.

## How to trigger this skill

**Command style**

- `/vibe-app-admin-access-lockdown-planner`
- `/vibe-app-admin-access-lockdown-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Admin Access Lockdown Planner for this"
- "Locks down admin access in a vibe coded app: fewest admins, strong sign in, and an audit trail of admin actions."
- "Run /vibe-app-admin-access-lockdown-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-admin-access-lockdown-planner help`
- "What does /vibe-app-admin-access-lockdown-planner do?"
- "What does this skill do?"
- "Explain the Vibe App Admin Access Lockdown Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. who currently has admin access
2. what admins can see and change
3. sign in methods available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every admin account and remove stale ones.
2. Require strong passwords and two factor for admins.
3. Separate daily accounts from admin accounts.
4. Log admin actions: who viewed, changed, or exported data.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP ADMIN ACCESS LOCKDOWN PLANNER RESULT
Admin list cleanup: <...>
Sign in requirements: <...>
Account separation: <...>
Audit log: <...>
```

## Honesty rules

- Shared admin logins make every audit trail meaningless; one person, one account.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Marketplace app; four admin accounts including a former contractor.

Output:

```
VIBE APP ADMIN ACCESS LOCKDOWN PLANNER RESULT
Admin list cleanup: Contractor account removed; two active admins remain.
Sign in requirements: Two factor required for admin sign in, enforced by the platform.
Account separation: Owners use normal accounts daily, admin only when needed.
Audit log: Exports and refunds logged with admin name and time.
```
