---
name: Secret Redaction Before Ai Paste Planner
description: "Redacts secrets, keys, and personal data from text before pasting it into any AI tool, with a visible removal list. Trigger with /secret-redaction-before-ai-paste-planner, or in plain words such as use Secret Redaction Before Ai Paste Planner for this. Help trigger: /secret-redaction-before-ai-paste-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Secret Redaction Before Ai Paste Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Redacts secrets, keys, and personal data from text before pasting it into any AI tool, with a visible removal list.

## How to trigger this skill

**Command style**

- `/secret-redaction-before-ai-paste-planner`
- `/secret-redaction-before-ai-paste-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Secret Redaction Before Ai Paste Planner for this"
- "Redacts secrets, keys, and personal data from text before pasting it into any AI tool, with a visible removal list."
- "Run /secret-redaction-before-ai-paste-planner on my details"

**Help style** - hear what this skill does without running it:

- `/secret-redaction-before-ai-paste-planner help`
- "What does /secret-redaction-before-ai-paste-planner do?"
- "What does this skill do?"
- "Explain the Secret Redaction Before Ai Paste Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. text or log the user wants to paste
2. types of secrets likely inside
3. what the AI actually needs to see

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Scan for keys, tokens, passwords, emails, and account numbers.
2. Replace each secret with a labeled placeholder keeping structure.
3. Show the removal list so the user can verify nothing needed was cut.
4. Warn if the remaining text still identifies a person or client.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SECRET REDACTION BEFORE AI PASTE PLANNER RESULT
Redacted text: <...>
Removal list: <...>
Structure kept: <...>
Residual risk note: <...>
```

## Honesty rules

- Redaction is a safety net, not a guarantee; say what patterns were checked.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Error log with an API key, customer email, and server address to paste into AI chat.

Output:

```
SECRET REDACTION BEFORE AI PASTE PLANNER RESULT
Redacted text: Log returned with key, email, and address replaced by labeled placeholders.
Removal list: Removal list: one API key, one email, one internal address.
Structure kept: Error codes and stack shape preserved so debugging still works.
Residual risk note: Client name in a file path flagged for manual removal before pasting.
```
