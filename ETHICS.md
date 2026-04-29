# Ethics

Working with psychology data — even synthetic data shaped like real instruments — carries responsibilities. This file is short on purpose: read it once, internalise it, and re-read at the start of any real project.

## Three principles

### 1. People are not rows

When you call `df.head()`, the rows that print are participants. Real or synthetic, treat them with the same care you'd want for your own data.

### 2. Anonymous is not the same as private

Removing a name doesn't anonymise. A combination of postcode + age + gender is enough to re-identify most adults. If you ever work with real data:
- Strip direct identifiers (name, email, IP)
- Aggregate or coarsen indirect identifiers (age band instead of age, region instead of postcode)
- Never publish raw participant data without explicit consent

### 3. Statistics describe, they don't excuse

A mean is just a number. The interpretation is the *human* part. Be careful with claims like:
- "Group A scored higher than Group B" — but how big was the difference, and was it reliable?
- "Personality predicts X" — correlation is not causation, and a small effect is still small even if statistically significant.
- "The data shows..." — the data shows whatever it shows; you are interpreting it.

## In this repo specifically

- All datasets are **synthetic or sampled** — no real participant data is committed.
- Every dataset has a `data/README.md` entry describing how it was generated and how to interpret it.
- If you fork and add real data, add it to `.gitignore` first. Twice. Then check.

## Further reading

- BPS Code of Human Research Ethics (UK) — https://www.bps.org.uk/guideline/bps-code-human-research-ethics
- ICO guidance on anonymisation — https://ico.org.uk/for-organisations/guide-to-data-protection/
