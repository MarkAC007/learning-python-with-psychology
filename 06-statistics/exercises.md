# Module 06 — Exercises

Open a new notebook in `06-statistics/`. Try each before peeking at [`../solutions/06-statistics.md`](../solutions/06-statistics.md).

```python
import pandas as pd
import numpy as np
from scipy import stats

rt = pd.read_csv("../data/reaction-time.csv")
bf = pd.read_csv("../data/big-five-sample.csv")
bf["age"] = pd.to_numeric(bf["age"].replace("thirty", "30"), errors="coerce")
bf = bf.dropna(subset=["O1","O2","C1","C2","E1","E2","A1","A2","N1","N2"])
for c in ["C2","A2","N2"]:
    bf[c+"_r"] = 6 - bf[c]
for trait, items in {"O":["O1","O2"], "C":["C1","C2_r"], "E":["E1","E2"],
                      "A":["A1","A2_r"], "N":["N1","N2_r"]}.items():
    bf[f"trait_{trait}"] = bf[items].mean(axis=1)
```

---

## 1. Descriptives

a) Write a function `report(x, label)` that prints `label`, mean, SD, n, and 95% CI on one line.

b) Use it on each Big Five trait in turn.

c) Use it on participant **age**.

---

## 2. The right test for the right design

a) Identify whether each scenario calls for a **paired** or **independent** t-test:
- Comparing PHQ-9 scores at week 1 and week 6 in the same patients
- Comparing reaction times in two different age groups
- Comparing Stroop interference in left-handers vs right-handers
- Comparing scores on two parallel forms of the same test in the same students

b) Run the correct t-test for the **first** scenario above using simulated data:
```python
week1 = np.array([14, 12, 18, 9, 16, 20, 11, 13, 15, 17])
week6 = np.array([10, 8, 14, 6, 12, 15, 9, 10, 11, 13])
```

Report t, p, 95% CI, and Cohen's d_paired.

---

## 3. Effect size matters

a) Two studies report:
- Study A: n = 20, p = 0.04
- Study B: n = 2000, p = 0.04

Both are "significant". Why might Study B's effect be **less practically important** than Study A's?

b) For our Stroop paired t-test, recompute Cohen's d using the formula `mean_diff / SD_of_differences`. Is the effect small, medium, or large?

---

## 4. Correlation

a) Compute Pearson's r between `trait_C` and `trait_N` in `bf`. Report r, p, and 95% CI.

b) Plot the relationship with `regplot` and put the r in the title.

c) Repeat using Spearman's rho. Are the answers similar? What would it mean if they weren't?

---

## 5. Regression

a) Fit a linear regression of `trait_E` (y) on `age` (x) using `stats.linregress`.

b) Print the slope, intercept, R², and p.

c) Make a scatter with the regression line drawn on top.

d) Compute and plot residuals.

---

## 6. Interpretive

a) Your regression in (5) likely shows a small slope and small R². Write 2 sentences interpreting this in plain English.

b) Suppose a journalist sees the result and writes the headline "**Age makes you less extraverted!**". List three things wrong with that headline.

c) Re-write the journalist's headline to be honest given the result.

---

→ Solutions: [`../solutions/06-statistics.md`](../solutions/06-statistics.md)
