# Solutions — Module 03

(Setup code from the exercises file is assumed.)

---

## 1. Selection

```python
bf[["participant_id", "trait_O", "trait_C", "trait_E", "trait_A", "trait_N"]]

# (b)
trait_cols = ["trait_O", "trait_C", "trait_E", "trait_A", "trait_N"]
print(bf[trait_cols].iloc[0])
print(bf[trait_cols].iloc[-1])

# (c)
bf_indexed = bf.set_index("participant_id")
bf_indexed.loc["P05", trait_cols]
```

---

## 2. Vectorised columns

```python
trait_cols = ["trait_O", "trait_C", "trait_E", "trait_A", "trait_N"]

bf["total_score"] = bf[trait_cols].sum(axis=1)

bf["dominant_trait"] = bf[trait_cols].idxmax(axis=1)

# (c)
(bf["dominant_trait"] == "trait_O").sum()
```

---

## 3. Group-by

```python
# (a)
bf.groupby("gender")["trait_E"].mean()

# (b)
rt.groupby("condition").agg(
    mean_rt=("rt_ms", "mean"),
    accuracy=("accuracy", "mean"),
).round(1)

# (c)
acc = rt.groupby("participant_id")["accuracy"].mean()
print("Lowest accuracy:", acc.idxmin(), acc.min())
```

---

## 4. The Stroop effect

```python
by_p = rt.groupby(["participant_id", "condition"])["rt_ms"].mean().unstack()
by_p = by_p.rename(columns={"congruent": "mean_congruent",
                             "incongruent": "mean_incongruent"})
by_p["stroop_effect"] = by_p["mean_incongruent"] - by_p["mean_congruent"]
by_p = by_p.reset_index()
by_p

# (b)
by_p["is_above_average"] = by_p["stroop_effect"] > by_p["stroop_effect"].mean()

# (c)
by_p.sort_values("stroop_effect", ascending=False).head(3)
```

---

## 5. Merge

```python
personality_summary = bf[["participant_id", "gender",
                          "trait_O", "trait_C", "trait_E", "trait_A", "trait_N"]]

rt_summary = by_p[["participant_id", "stroop_effect"]].copy()
rt_summary["mean_accuracy"] = rt.groupby("participant_id")["accuracy"].mean().values

merged = pd.merge(personality_summary, rt_summary, on="participant_id", how="inner")
print(len(merged))  # 10

# (d)
left_only = set(personality_summary["participant_id"]) - set(rt_summary["participant_id"])
print(sorted(left_only))
```

---

## 6. Interpretive

```python
merged[["trait_C", "mean_accuracy"]].corr()
```

### Written answer

With n=10, the correlation is essentially uninterpretable on its own. Even a "large" Pearson r (say 0.6) would have a 95% confidence interval that crosses zero — meaning the data are statistically consistent with **no relationship at all**, or with a moderate-to-strong relationship in either direction.

We'd be wrong to claim:
- "Conscientiousness predicts accuracy" — even if r is positive
- "There is no relationship" — if r is small but the CI is wide

We'd cautiously be allowed to say:
- "In this small pilot sample, Conscientiousness and accuracy correlated at r = X, but the sample is too small to draw firm conclusions. A study of N≈100+ participants would be needed to detect a small-to-medium effect with adequate power."

This is a real-world version of the "underpowered study" problem — a huge proportion of published psychology findings come from samples that can't reliably distinguish "no effect" from "moderate effect" (the replication crisis, in one sentence).

---

→ Move on to [Module 04 — Visualisation](../04-visualisation/)
