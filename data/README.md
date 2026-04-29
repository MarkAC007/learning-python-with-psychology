# Datasets

All datasets in this folder are **synthetic**. They are shaped like real psychology data, but no real participant contributed to them. They exist to teach data-handling skills, not to support real research claims.

## Files

### `big-five-sample.csv`
- **What:** 30 fictional participants, 10 personality items (2 per Big Five trait), plus age and gender.
- **Items:** 5-point Likert (1 = strongly disagree, 5 = strongly agree).
- **Trait codes:** `O1, O2` (Openness), `C1, C2` (Conscientiousness), `E1, E2` (Extraversion), `A1, A2` (Agreeableness), `N1, N2` (Neuroticism).
- **Reverse-coded items:** `C2`, `A2`, `N2` (lower endorsement = higher trait — gives you something to learn to handle).
- **Intentional messiness:** A few missing values, one row with the wrong dtype for `age`. You'll clean these in Module 02.
- **Inspired by:** the public-domain [IPIP-50](https://ipip.ori.org/) item bank, but items here are paraphrased/synthetic.

### `reaction-time.csv`
- **What:** 100 trials across 10 fictional participants on a Stroop-like colour-word task.
- **Columns:**
  - `participant_id` — P01 through P10
  - `trial` — 1–10 per participant
  - `condition` — `congruent` or `incongruent`
  - `rt_ms` — reaction time in milliseconds
  - `accuracy` — 1 if correct, 0 if not
- **Inspired by:** classic Stroop task (Stroop, 1935). Numbers are simulated to roughly match published effect sizes.

## Ethical use

These are synthetic, so there are no privacy implications here. But practise the right reflexes anyway:

- Never publish raw participant data without explicit consent.
- Never join datasets in ways that could re-identify people.
- Distinguish *what the data shows* from *what it means*.

See [`../ETHICS.md`](../ETHICS.md) for the longer version.

## Adding your own data?

If you fork this repo and add real data:

1. Add the file path to `.gitignore` **first**.
2. Verify with `git status` that it's not tracked.
3. Then you can copy the file in.

Order matters. Once you push real data to a public repo, it's effectively forever.
