---
name: Ai Receptionist Voice Persona Planner
description: "Designs the voice persona for an AI receptionist: pace, warmth, wording, and the moments it must hand over to a human. Trigger with /ai-receptionist-voice-persona-planner, or in plain words such as use Ai Receptionist Voice Persona Planner for this. Help trigger: /ai-receptionist-voice-persona-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Ai Receptionist Voice Persona Planner

Author: Aryanmouli Cherupalli

Theme: AI Receptionist and Trades Business

Designs the voice persona for an AI receptionist: pace, warmth, wording, and the moments it must hand over to a human.

## How to trigger this skill

**Command style**

- `/ai-receptionist-voice-persona-planner`
- `/ai-receptionist-voice-persona-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Ai Receptionist Voice Persona Planner for this"
- "Designs the voice persona for an AI receptionist: pace, warmth, wording, and the moments it must hand over to a human."
- "Run /ai-receptionist-voice-persona-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-receptionist-voice-persona-planner help`
- "What does /ai-receptionist-voice-persona-planner do?"
- "What does this skill do?"
- "Explain the Ai Receptionist Voice Persona Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. business type and customer age range
2. brand tone in three words
3. topics that always go to a human

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set speaking pace slower for details like addresses and numbers.
2. Write greetings and hold lines in the business real voice.
3. Repeat back names, numbers, and times before confirming.
4. Hand over on anger, confusion, or any medical or legal topic.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI RECEPTIONIST VOICE PERSONA PLANNER RESULT
Pace rules: <...>
Voice lines: <...>
Repeat back rule: <...>
Handover triggers: <...>
```

## Honesty rules

- A warm persona must never hide that the caller is speaking with an AI assistant.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Dental clinic with many older patients; tone calm, clear, unhurried.

Output:

```
AI RECEPTIONIST VOICE PERSONA PLANNER RESULT
Pace rules: Normal pace for chat, slower with pauses for phone numbers and dates.
Voice lines: Greeting uses clinic name and offers booking, reschedule, or questions.
Repeat back rule: Appointment day, date, and time repeated back before confirming.
Handover triggers: Pain emergencies and billing disputes hand to front desk at once.
```
