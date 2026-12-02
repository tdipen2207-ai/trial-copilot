# Trial Copilot — CLAUDE.md

## What this project is
A clinical trial matching copilot. Given a patient summary, find recruiting trials
the patient may be eligible for, explain why, and say "not enough information" when
evidence is thin. Built incrementally (v0 → v4) as a learning project.

Users we design for:
- Site coordinator screening patients for open trials
- Sponsor feasibility lead estimating eligible patients per site

## How to work with me (I am learning while building)
- Start every session in plan mode. Propose a plan; wait for my OK before writing code.
- When I'm stuck, explain the concept using MY code as the example, then give a hint.
  Only write the fix if I ask for it.
- I write these by hand; you review, don't generate them:
  the Claude API call in `match.py` (week 1), the eval harness (week 8), the agent loop (week 9).
- Before I merge, ask me to explain the change in two sentences.
- Keep changes small: one feature per session, tests or eval cases first when they exist.

## Current goal
Phase 1, Week 1 (30 Nov - 6 Dec 2026):
Command-line script. Pull ~200 recruiting oncology trials from the ClinicalTrials.gov
API into `data/trials.json`. Paste a patient summary; one Claude call returns the
top 5 trials with reasons.
Done when: works on the 5 summaries in `data/patients/`.

## Conventions
- Python 3.12, managed with uv (`uv run ...`, `uv add ...`). Not conda for this project.
- Type hints on all functions. Small functions. No notebooks in `src/`.
- Secrets only in `.env` (never committed). Read with python-dotenv.
- Data: public (ClinicalTrials.gov) or synthetic only. Never real patient data,
  never employer data.

## Cost rules
- Default model in development: Haiku. Use Sonnet only when I say quality matters.
- Never send all 200 trials to Claude in one call. Pre-filter first (keyword match on
  conditions) to at most ~20 candidates.
- Print input/output token counts after every Claude call.

## Commands
- Fetch trials: `uv run python src/trial_copilot/fetch_trials.py`
- Match a patient: `uv run python src/trial_copilot/match.py data/patients/p01.txt`

## Useful references
- ClinicalTrials.gov API v2: https://clinicaltrials.gov/data-api/api
  (endpoint: https://clinicaltrials.gov/api/v2/studies)
- Claude API docs: https://docs.claude.com

## Known gotchas
(Add one line here every time something bites you.)
