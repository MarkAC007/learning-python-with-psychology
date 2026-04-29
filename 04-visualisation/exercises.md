# Module 04 — Exercises

Open a new notebook in `04-visualisation/`. Try each before peeking at [`../solutions/04-visualisation.md`](../solutions/04-visualisation.md).

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_theme(style="whitegrid")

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

## 1. Your first labelled plot

a) Plot a histogram of participant `age` from `bf`. Use 8 bins. Add a title, x-label, and y-label.

b) Save it as `output/age_distribution.png` at 150dpi.

---

## 2. Compare groups visually

a) Make a violin plot of `trait_E` (Extraversion) split by `gender`. Title it.

b) Make the same comparison as a boxplot with a strip-plot overlay so the raw data points are visible.

c) In a markdown cell, write 1 sentence on which version you'd choose for a paper and why.

---

## 3. Two variables at once

a) Use `regplot` to show the relationship between `trait_C` (x) and `trait_N` (y). Title and label it.

b) Add a markdown cell stating the direction of the relationship in plain English.

---

## 4. Heatmap

a) Compute the correlation matrix of all five trait scores.

b) Plot it as a heatmap with diverging palette, fixed `vmin=-1, vmax=1`, annotated values, and a title.

c) Save the figure as both PNG and PDF.

---

## 5. Multi-panel — your own Figure 1

Build a 2×2 figure showing four views of the **personality** data:

- Top-left: histogram of `trait_O`
- Top-right: violin of `trait_O` by `gender`
- Bottom-left: scatter of `age` vs `trait_O` with regression line
- Bottom-right: heatmap of trait correlations (smaller version)

Add an overall title and save at 300dpi.

---

## 6. Interpretive

a) Pick one of the figures above. Imagine showing it to a friend who's never seen the data. List 3 things they'd be able to tell at a glance, and 2 things they'd *not* be able to tell.

b) The Stroop violin plot in lesson 11 showed clear separation between conditions. The trait correlation heatmap showed (probably) some moderate correlations. Which would you trust *more* as evidence of a real effect, and why? (Hint: think about sample sizes — n=100 trials vs n=28 participants.)

---

→ Solutions: [`../solutions/04-visualisation.md`](../solutions/04-visualisation.md)
