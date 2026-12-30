---
name: Trades Job Intake Agent Question Planner
description: "Builds the intake question set a trades business agent asks before quoting: job scope, photos, access, urgency, and safety flags. Trigger with /trades-job-intake-agent-question-planner, or in plain words such as use Trades Job Intake Agent Question Planner for this. Help trigger: /trades-job-intake-agent-question-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Trades Job Intake Agent Question Planner

Author: Aryanmouli Cherupalli

Theme: AI Agents for Small Business Operations

Builds the intake question set a trades business agent asks before quoting: job scope, photos, access, urgency, and safety flags.

## How to trigger this skill

**Command style**

- `/trades-job-intake-agent-question-planner`
- `/trades-job-intake-agent-question-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Trades Job Intake Agent Question Planner for this"
- "Builds the intake question set a trades business agent asks before quoting: job scope, photos, access, urgency, and safety flags."
- "Run /trades-job-intake-agent-question-planner on my details"

**Help style** - hear what this skill does without running it:

- `/trades-job-intake-agent-question-planner help`
- "What does /trades-job-intake-agent-question-planner do?"
- "What does this skill do?"
- "Explain the Trades Job Intake Agent Question Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. trade and job types
2. quote requirements
3. service area and hours

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List must ask questions per job type in plain words.
2. Add photo requests that replace a site visit where safe.
3. Flag emergency and safety cases for immediate human callback.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TRADES JOB INTAKE AGENT QUESTION PLANNER RESULT
Intake questions: <...>
Photo requests: <...>
Emergency flags: <...>
Quote ready summary: <...>
```

## Honesty rules

- Never quote a firm price from intake alone when the job needs inspection, and never delay a safety emergency.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Plumber: leaks, water heaters, blocked drains. Area within 20 miles. Emergencies: burst pipe, no water.

Output:

```
TRADES JOB INTAKE AGENT QUESTION PLANNER RESULT
Intake questions: Questions: problem, location in home, water shutoff known, urgency, address area.
Photo requests: Photos: leak source, heater label, drain access point.
Emergency flags: Burst pipe and no water flagged for immediate callback.
Quote ready summary: Summary gives job type, urgency, photos received, and visit window.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
