---
name: Vibe App Rate Limit Abuse Planner
description: "Adds rate limits and abuse guards to a vibe coded app so bots and runaway scripts cannot drain APIs or spam users. Trigger with /vibe-app-rate-limit-abuse-planner, or in plain words such as use Vibe App Rate Limit Abuse Planner for this. Help trigger: /vibe-app-rate-limit-abuse-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Vibe App Rate Limit Abuse Planner

Author: Aryanmouli Cherupalli

Theme: Vibe Coded App Safety and Launch

Adds rate limits and abuse guards to a vibe coded app so bots and runaway scripts cannot drain APIs or spam users.

## How to trigger this skill

**Command style**

- `/vibe-app-rate-limit-abuse-planner`
- `/vibe-app-rate-limit-abuse-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Vibe App Rate Limit Abuse Planner for this"
- "Adds rate limits and abuse guards to a vibe coded app so bots and runaway scripts cannot drain APIs or spam users."
- "Run /vibe-app-rate-limit-abuse-planner on my details"

**Help style** - hear what this skill does without running it:

- `/vibe-app-rate-limit-abuse-planner help`
- "What does /vibe-app-rate-limit-abuse-planner do?"
- "What does this skill do?"
- "Explain the Vibe App Rate Limit Abuse Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. expensive or abusable endpoints
2. expected normal usage per user
3. alert channel for abuse spikes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank endpoints by cost and abuse potential.
2. Set per user and per IP limits above normal use, below abuse.
3. Add captcha or proof steps only where bots actually hit.
4. Alert the owner when limits trigger repeatedly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VIBE APP RATE LIMIT ABUSE PLANNER RESULT
Risky endpoints: <...>
Limit settings: <...>
Bot friction choice: <...>
Abuse alerts: <...>
```

## Honesty rules

- Limits set from guesses can lock out real users; base them on observed normal use.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: AI summary app; free users run 20 summaries a day; bots found the endpoint.

Output:

```
VIBE APP RATE LIMIT ABUSE PLANNER RESULT
Risky endpoints: Summary endpoint is the cost risk; signup is the spam risk.
Limit settings: Limit 60 summaries a day per account, 10 signups an hour per IP.
Bot friction choice: Captcha on signup only after bot pattern confirmed.
Abuse alerts: Alert fires when one account hits the cap three days running.
```
