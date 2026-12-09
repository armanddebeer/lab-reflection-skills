---
name: error-autopsy
description: Use this skill when something is broken and the user wants a structured diagnosis - bugs, failed runs, failing tests, stack traces, red CI, broken installs, or "this broke and I don't know why". Triggers on debug, error, traceback, failed, broke, root cause, autopsy. Do not use for new feature work with no failure, retros of finished work, or weekly reviews.
---

# Error Autopsy

Turn an error into a short diagnostic pattern: symptom, ranked guesses, smallest check, one-line cause and fix.

## When not to use
- Feature work with no error to investigate.
- Style or refactor requests unrelated to a failure.
- Summarizing a finished task (use post-task-retro).
- Reviewing many past errors at once (use weekly-skill-review).

## Steps
1. Capture the symptom: what failed + the strongest signal (error text, exit code, wrong output). Ask for a paste only if blocked.
2. List 2-3 ranked hypotheses, each tied to the symptom or a recent change.
3. Pick the ONE smallest check that confirms or kills hypothesis #1 (one command, one file, one repro).
4. Once there is evidence (or the paste makes it obvious): root cause in one line, fix in one line. Say so if still guessing.
5. Optional: one learning tag - "Next time, check X before Y."

## Output format
## Symptom
- What failed:
- Observable signal:

## Hypotheses (ranked)
1.
2.
3.

## Smallest check
- Do this next:
- What result would confirm / kill #1:

## Root cause (one line)

## Fix or next action (one line)

## Learning tag (optional)

## Boundaries
- No list of ten unrelated fixes; stay on the ranked path.
- No full redesign unless asked.
- Redact keys, tokens, and personal data.