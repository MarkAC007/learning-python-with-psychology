# Module 03 — Exercises

Open a new notebook in `03-pandas/`. Try each before peeking at [`../solutions/03-pandas.md`](../solutions/03-pandas.md).

```python
import pandas as pd

bf = pd.read_csv("../data/big-five-sample.csv")
bf["age"] = pd.to_numeric(bf["age"].replace("thirty", "30"), errors="coerce")
bf = bf.dropna(subset=["O1", "O2", "C1", "C2", "E1", "E2", "A1", "A2", "N1", "N2"])
for c in ["C2", "A2", "N2"]:
    bf[c + "_r"] = 6 - bf[c]
for trait, items in {"O": ["O1","O2"], "C":["C1","C2_r"], "E":["E1","E2"], "A":["A1","A2_r"], "N":["N1","N2_r"]}.items():
    bf[f"trait_{trait}"] = bf[items].mean(axis=1)

rt = pd.read_csv("../data/reaction-time.csv")
```

---

## 1. Selection refresher

a) From `bf`, select only the participant id and the five trait columns.

b) Use `.iloc[]` to print the trait scores of the **first** and **last** participant (by row position).

c) Set `participant_id` as the index of `bf` and use `.loc[]` to look up P05's traits.

---

## 2. Vectorised columns

a) Add a column `total_score` to `bf` that sums the five trait scores.

b) Add a column `dominant_trait` that contains the name of each participant's *highest* trait. (Hint: `.idxmax(axis=1)` on the trait columns.)

c) How many participants have Openness as their dominant trait?

---

## 3. Group-by

a) Compute mean **trait_E** by `gender` from `bf`. Which group scores highest?

b) Compute mean RT **and** proportion correct per `condition` from `rt` in a single `.agg()` call. Round to 1 decimal.

c) For each participant, compute their per-trial accuracy. Then find the participant with the **lowest** overall accuracy.

---

## 4. The Stroop effect, your way

a) Compute a per-participant table with columns: `participant_id`, `mean_congruent`, `mean_incongruent`, `stroop_effect`.

b) Add a column `is_above_average` that's True when a participant's `stroop_effect` exceeds the sample mean.

c) Sort by `stroop_effect` descending and print the top 3.

---

## 5. Merge

a) Build the personality summary table (`participant_id`, `gender`, the 5 trait scores).

b) Build the RT summary table (`participant_id`, `stroop_effect`, `mean_accuracy`).

c) Merge them with `how="inner"`. How many participants are in the merged table?

d) Run the "key check" pattern — which `participant_id`s are in personality but not in RT?

---

## 6. Interpretive

After merging in (5c):

a) Compute the correlation between **trait_C** and **mean_accuracy**. State the value.

b) In a markdown cell, write 3–5 sentences answering: "Given n=10, what would we be wrong to claim from this correlation? What would we *cautiously* be allowed to say?"

(Look up the term *power* if you want to make a sharper argument.)

---

→ Solutions: [`../solutions/03-pandas.md`](../solutions/03-pandas.md)
