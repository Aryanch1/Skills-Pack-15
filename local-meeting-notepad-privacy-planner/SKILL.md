---
name: Local Meeting Notepad Privacy Planner
description: "Sets up a local first meeting notepad: on device recording and transcription, with clear consent and sharing rules. Trigger with /local-meeting-notepad-privacy-planner, or in plain words such as use Local Meeting Notepad Privacy Planner for this. Help trigger: /local-meeting-notepad-privacy-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Local Meeting Notepad Privacy Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Sets up a local first meeting notepad: on device recording and transcription, with clear consent and sharing rules.

## How to trigger this skill

**Command style**

- `/local-meeting-notepad-privacy-planner`
- `/local-meeting-notepad-privacy-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local Meeting Notepad Privacy Planner for this"
- "Sets up a local first meeting notepad: on device recording and transcription, with clear consent and sharing rules."
- "Run /local-meeting-notepad-privacy-planner on my details"

**Help style** - hear what this skill does without running it:

- `/local-meeting-notepad-privacy-planner help`
- "What does /local-meeting-notepad-privacy-planner do?"
- "What does this skill do?"
- "Explain the Local Meeting Notepad Privacy Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. meeting types and sensitivity
2. devices available
3. who receives notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record and transcribe on device by default.
2. Ask consent at meeting start and note it in the file.
3. Share summaries, not raw audio, unless everyone agrees.
4. Set retention: delete audio after notes are confirmed.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL MEETING NOTEPAD PRIVACY PLANNER RESULT
Local setup: <...>
Consent step: <...>
Sharing rules: <...>
Retention rule: <...>
```

## Honesty rules

- Local first still needs consent; private storage is not permission to record.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Client calls with pricing discussions; laptop and phone available.

Output:

```
LOCAL MEETING NOTEPAD PRIVACY PLANNER RESULT
Local setup: Laptop records and transcribes locally; no cloud upload by default.
Consent step: Opening line asks consent and the note records the yes.
Sharing rules: Clients receive summary and actions; raw audio stays with the owner.
Retention rule: Audio deleted seven days after notes are confirmed.
```
