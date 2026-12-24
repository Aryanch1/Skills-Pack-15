---
name: Skill Marketplace Search Keyword Planner
description: "Picks marketplace search keywords and tags for a skill from buyer language, not builder jargon. Trigger with /skill-marketplace-search-keyword-planner, or in plain words such as use Skill Marketplace Search Keyword Planner for this. Help trigger: /skill-marketplace-search-keyword-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Skill Marketplace Search Keyword Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills Marketplace and Distribution

Picks marketplace search keywords and tags for a skill from buyer language, not builder jargon.

## How to trigger this skill

**Command style**

- `/skill-marketplace-search-keyword-planner`
- `/skill-marketplace-search-keyword-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skill Marketplace Search Keyword Planner for this"
- "Picks marketplace search keywords and tags for a skill from buyer language, not builder jargon."
- "Run /skill-marketplace-search-keyword-planner on my details"

**Help style** - hear what this skill does without running it:

- `/skill-marketplace-search-keyword-planner help`
- "What does /skill-marketplace-search-keyword-planner do?"
- "What does this skill do?"
- "Explain the Skill Marketplace Search Keyword Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. skill job and target buyer
2. words buyers use in reviews or requests
3. marketplace tag limits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List buyer phrases for the problem, the outcome, and the tool used.
2. Rank phrases by intent: ready to buy beats curious.
3. Map top phrases to title, subtitle, and tags without stuffing.
4. Drop jargon only builders search for.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SKILL MARKETPLACE SEARCH KEYWORD PLANNER RESULT
Buyer phrases: <...>
Intent ranking: <...>
Title and tag map: <...>
Dropped jargon: <...>
```

## Honesty rules

- Keyword volume claims need a source; without one, rank by intent and say so.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Invoice chasing skill for freelancers; buyers say get paid faster and late payment reminder.

Output:

```
SKILL MARKETPLACE SEARCH KEYWORD PLANNER RESULT
Buyer phrases: Phrases: get paid faster, late payment reminder, polite invoice follow up.
Intent ranking: Late payment reminder ranks highest intent; get paid faster is broad.
Title and tag map: Title carries late payment reminder; tags carry the other two phrases.
Dropped jargon: Dropped: dunning automation and receivables agent, builder words buyers skip.
```
