---
name: Self Hosted Model Hardware Match Planner
description: "Matches a self hosted model size to real hardware so it runs at usable speed instead of swapping and stalling. Trigger with /self-hosted-model-hardware-match-planner, or in plain words such as use Self Hosted Model Hardware Match Planner for this. Help trigger: /self-hosted-model-hardware-match-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Self Hosted Model Hardware Match Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Matches a self hosted model size to real hardware so it runs at usable speed instead of swapping and stalling.

## How to trigger this skill

**Command style**

- `/self-hosted-model-hardware-match-planner`
- `/self-hosted-model-hardware-match-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Self Hosted Model Hardware Match Planner for this"
- "Matches a self hosted model size to real hardware so it runs at usable speed instead of swapping and stalling."
- "Run /self-hosted-model-hardware-match-planner on my details"

**Help style** - hear what this skill does without running it:

- `/self-hosted-model-hardware-match-planner help`
- "What does /self-hosted-model-hardware-match-planner do?"
- "What does this skill do?"
- "Explain the Self Hosted Model Hardware Match Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. computer RAM, GPU or chip, and storage
2. tasks and context length needed
3. speed the user can tolerate

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Size the model plus context cache against available memory.
2. Leave headroom for the operating system and other apps.
3. Estimate tokens per second honestly for that hardware class.
4. Name the smaller fallback if the first choice crawls.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SELF HOSTED MODEL HARDWARE MATCH PLANNER RESULT
Memory budget: <...>
Headroom check: <...>
Speed estimate: <...>
Fallback model: <...>
```

## Honesty rules

- Never recommend a model that only fits by closing everything else the user needs.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Laptop with 16 GB RAM, no discrete GPU; wants chat and document summaries.

Output:

```
SELF HOSTED MODEL HARDWARE MATCH PLANNER RESULT
Memory budget: 7 to 8 billion parameter quantized model plus 8k context fits in about 7 GB.
Headroom check: Leaves room for browser and documents without swapping.
Speed estimate: Expect roughly 8 to 15 tokens per second on this class of laptop.
Fallback model: Fallback is a 3 billion model for quick drafts when speed matters.
```
