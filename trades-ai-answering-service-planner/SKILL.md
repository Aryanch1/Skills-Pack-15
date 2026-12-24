---
name: Trades Ai Answering Service Planner
description: "Plans an AI answering service for a trades business that books jobs, filters spam, and escalates emergencies to a human fast. Trigger with /trades-ai-answering-service-planner, or in plain words such as use Trades Ai Answering Service Planner for this. Help trigger: /trades-ai-answering-service-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Trades Ai Answering Service Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Plans an AI answering service for a trades business that books jobs, filters spam, and escalates emergencies to a human fast.

## How to trigger this skill

**Command style**

- `/trades-ai-answering-service-planner`
- `/trades-ai-answering-service-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Trades Ai Answering Service Planner for this"
- "Plans an AI answering service for a trades business that books jobs, filters spam, and escalates emergencies to a human fast."
- "Run /trades-ai-answering-service-planner on my details"

**Help style** - hear what this skill does without running it:

- `/trades-ai-answering-service-planner help`
- "What does /trades-ai-answering-service-planner do?"
- "What does this skill do?"
- "Explain the Trades Ai Answering Service Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. trade, service area, and hours
2. job types accepted and refused
3. who takes emergency escalation

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Script the greeting with business name, area, and what happens next.
2. Collect name, address area, job type, and urgency in that order.
3. Escalate emergencies to the on call human immediately with a summary.
4. Send the owner a call summary text after every answered call.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TRADES AI ANSWERING SERVICE PLANNER RESULT
Greeting script: <...>
Intake order: <...>
Emergency escalation: <...>
Owner summary: <...>
```

## Honesty rules

- The AI must identify itself as an assistant and never pretend to be the owner.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Plumbing company, three vans, misses calls during jobs and after 6 PM.

Output:

```
TRADES AI ANSWERING SERVICE PLANNER RESULT
Greeting script: Greeting names the company, says assistant, and promises a callback time.
Intake order: Intake: name, suburb, problem, urgency, best callback number.
Emergency escalation: Burst pipe or no water escalates to on call plumber at once.
Owner summary: Owner gets a text summary with job type and urgency after each call.
```
