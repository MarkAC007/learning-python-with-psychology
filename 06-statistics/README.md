# Module 06 — Statistics with scipy

**Time: ~3 hours total.**

You can clean, analyse, and chart data. Time to *test* hypotheses properly.

This module is short by design — there's a lifetime of statistics to learn, but you only need a small core to start doing real work and reading other people's analyses critically.

## Lessons

1. [`01-descriptives-and-tests.ipynb`](01-descriptives-and-tests.ipynb) — Descriptives, t-tests, effect sizes
2. [`02-correlation-and-regression.ipynb`](02-correlation-and-regression.ipynb) — Pearson r, simple linear regression

## A guiding principle

> A p-value tells you whether an effect is *unlikely under the null*. It tells you nothing about whether the effect is **important**.

Throughout this module we'll insist on three numbers, not one:
- **Effect size** (e.g. Cohen's d, Pearson's r) — *how big* is the effect?
- **Confidence interval** — *how precisely* did we estimate it?
- **p-value** — *how unlikely* under the null hypothesis?

A "significant" result with a tiny effect and a wide CI tells you almost nothing. A non-significant result with a precise zero estimate is a meaningful finding. Statistics is about saying what you do and don't know.

## Definition of Done

- [ ] You can compute mean, SD, and 95% CI of a sample
- [ ] You can run an independent-samples and a paired t-test
- [ ] You can compute Cohen's d
- [ ] You can compute and interpret a Pearson correlation with a CI
- [ ] You can fit a simple linear regression and explain the slope, intercept, and R²
- [ ] You can explain why p < .05 alone is not evidence of an important effect

## Exercises

[`exercises.md`](exercises.md) — solutions in [`../solutions/06-statistics.md`](../solutions/06-statistics.md).
