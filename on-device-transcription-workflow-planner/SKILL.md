---
name: On Device Transcription Workflow Planner
description: "Builds an on device transcription workflow for voice notes and interviews with speaker labels and cleanup steps. Trigger with /on-device-transcription-workflow-planner, or in plain words such as use On Device Transcription Workflow Planner for this. Help trigger: /on-device-transcription-workflow-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# On Device Transcription Workflow Planner

Author: Aryanmouli Cherupalli

Theme: Cost Per Task and Local Models

Builds an on device transcription workflow for voice notes and interviews with speaker labels and cleanup steps.

## How to trigger this skill

**Command style**

- `/on-device-transcription-workflow-planner`
- `/on-device-transcription-workflow-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use On Device Transcription Workflow Planner for this"
- "Builds an on device transcription workflow for voice notes and interviews with speaker labels and cleanup steps."
- "Run /on-device-transcription-workflow-planner on my details"

**Help style** - hear what this skill does without running it:

- `/on-device-transcription-workflow-planner help`
- "What does /on-device-transcription-workflow-planner do?"
- "What does this skill do?"
- "Explain the On Device Transcription Workflow Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. audio sources and lengths
2. languages and accents
3. where transcripts are used

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick an on device model sized to the hardware.
2. Add speaker separation and timestamp steps.
3. Clean fillers only in a copy; keep the raw transcript.
4. Spot check names and numbers against the audio.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ON DEVICE TRANSCRIPTION WORKFLOW PLANNER RESULT
Model choice: <...>
Speaker and time steps: <...>
Cleanup rule: <...>
Accuracy check: <...>
```

## Honesty rules

- Transcription errors on names, prices, and dates must be flagged, not smoothed over.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Weekly 45 minute interviews in English with regional accents.

Output:

```
ON DEVICE TRANSCRIPTION WORKFLOW PLANNER RESULT
Model choice: Small on device model runs faster than real time on the laptop.
Speaker and time steps: Two speakers labeled with timestamps every topic change.
Cleanup rule: Clean copy removes fillers; raw transcript kept unchanged.
Accuracy check: Names, dates, and amounts checked against audio before publishing.
```
