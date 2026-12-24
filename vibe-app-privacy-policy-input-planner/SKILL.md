---
name: Vibe App Privacy Policy Input Planner
description: "Collects the true inputs a privacy policy needs from what the app actually collects, shares, and keeps. Trigger with /vibe-app-privacy-policy-input-planner, or in plain words such as use Vibe App Privacy Policy Input Planner for this. Help trigger: /vibe-app-privacy-policy-input-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vibe App Privacy Policy Input Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coded App Safety and Launch

Collects the true inputs a privacy policy needs from what the app actually collects, shares, and keeps.

## How to trigger this skill

**Command style**

- `/vibe-app-privacy-policy-input-planner`
- `/vibe-app-privacy-policy-input-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Privacy Policy Input Planner for this"
- "Collects the true inputs a privacy policy needs from what the app actually collects, shares, and keeps."
- "Run /vibe-app-privacy-policy-input-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-privacy-policy-input-planner help`
- "What does /vibe-app-privacy-policy-input-planner do?"
- "What does this skill do?"
- "Explain the Vibe App Privacy Policy Input Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. data the app collects per feature
2. third party services receiving data
3. retention and deletion behavior

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List collection by feature, not by legal category.
2. Name every third party that receives user data and why.
3. State retention periods that match real settings.
4. Flag gaps between policy claims and actual behavior for fixing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP PRIVACY POLICY INPUT PLANNER RESULT
Collection list: <...>
Third parties: <...>
Retention facts: <...>
Gap flags: <...>
```

## Honesty rules

- This prepares inputs, not legal advice; a professional should review the final policy.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Habit app collects email, habits, analytics, and crash reports.

Output:

```
VIBE APP PRIVACY POLICY INPUT PLANNER RESULT
Collection list: Collection: email for account, habits for the core feature, device data for crashes.
Third parties: Third parties: analytics and crash reporting, each with purpose named.
Retention facts: Deleted accounts purged in 7 days; backups rotate in 30.
Gap flags: Gap flagged: analytics collects more than the draft policy admits.
```
