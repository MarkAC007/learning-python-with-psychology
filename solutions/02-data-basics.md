# Solutions — Module 02

---

## 1. Lists & dicts

```python
participants = [
    {\"id\": \"P01\", \"age\": 24, \"gender\": \"F\", \"phq9_score\": 6},
    {\"id\": \"P02\", \"age\": 31, \"gender\": \"M\", \"phq9_score\": 14},
    {\"id\": \"P03\", \"age\": 22, \"gender\": \"F\", \"phq9_score\": 2},
    {\"id\": \"P04\", \"age\": 45, \"gender\": \"M\", \"phq9_score\": 18},
    {\"id\": \"P05\", \"age\": 28, \"gender\": \"NB\", \"phq9_score\": 9},
]

# (b)
ages = [p[\"age\"] for p in participants]
phqs = [p[\"phq9_score\"] for p in participants]
print(\"Mean age:\", sum(ages) / len(ages))
print(\"Mean PHQ-9:\", sum(phqs) / len(phqs))

# (c)
elevated = [p for p in participants if p[\"phq9_score\"] >= 10]
print(elevated)
```

---

## 2. Reading the reaction-time data

```python
import pandas as pd
rt = pd.read_csv(\"../data/reaction-time.csv\")

print(rt.shape)
rt.head()
rt.tail()
rt.info()
rt.describe()

# (c)
print(rt[\"participant_id\"].nunique())  # 10

# (d)
print(rt[\"rt_ms\"].mean())  # ~750ms
```

---

## 3. Filtering

```python
incongruent = rt[rt[\"condition\"] == \"incongruent\"]

correct = rt[rt[\"accuracy\"] == 1]

correct_incongruent = rt[(rt[\"condition\"] == \"incongruent\") & (rt[\"accuracy\"] == 1)]

# (d) — per participant
for pid in rt[\"participant_id\"].unique():
    subset = rt[(rt[\"participant_id\"] == pid)
                & (rt[\"condition\"] == \"incongruent\")
                & (rt[\"accuracy\"] == 1)]
    print(f\"{pid}: mean RT = {subset['rt_ms'].mean():.1f} ms (n={len(subset)})\")

# Faster pandas-only version using groupby (preview of Module 03):
mask = (rt[\"condition\"] == \"incongruent\") & (rt[\"accuracy\"] == 1)
rt[mask].groupby(\"participant_id\")[\"rt_ms\"].mean()
```

---

## 4. Cleaning the Big Five data

```python
import pandas as pd, os
df = pd.read_csv(\"../data/big-five-sample.csv\")

# (a)
print(df.isna().any(axis=1).sum())

# (b)
df[\"age\"] = pd.to_numeric(df[\"age\"].replace(\"thirty\", \"30\"), errors=\"coerce\")

# (c)
for col in [\"C2\", \"A2\", \"N2\"]:
    df[col + \"_r\"] = 6 - df[col]

# (d)
df[\"trait_O\"] = df[[\"O1\", \"O2\"]].mean(axis=1)
df[\"trait_C\"] = df[[\"C1\", \"C2_r\"]].mean(axis=1)
df[\"trait_E\"] = df[[\"E1\", \"E2\"]].mean(axis=1)
df[\"trait_A\"] = df[[\"A1\", \"A2_r\"]].mean(axis=1)
df[\"trait_N\"] = df[[\"N1\", \"N2_r\"]].mean(axis=1)

# (e)
os.makedirs(\"output\", exist_ok=True)
df.to_csv(\"output/my-cleaned.csv\", index=False)
```

After saving, run `git status` in your terminal. `output/my-cleaned.csv` should **not** appear — it's in `.gitignore`.

---

## 5. Interpretive

### (a) Is mean Conscientiousness ~3.7 expected?

Yes, broadly. Real-world Big Five samples typically show means slightly above the scale midpoint (3.0 on a 1–5 scale) for most traits, partly because people self-report what they aspire to and partly because socially-valued traits get inflated. A mean around 3.5–4.0 for Conscientiousness is normal. If we saw a mean of 1.5 or 4.9, *that* would warrant suspicion.

### (b) What does a small SD suggest about synthetic data?

Synthetic data generated from a fixed pattern (or by a small number of \"templates\") will under-represent the real variance you'd see in an actual sample. Real Big Five SDs on a 1–5 scale tend to be ~0.7–0.9. If our synthetic SDs are ~0.5, we'd be missing the genuine spread of personality types — fine for *learning pandas*, misleading for *making claims about people*.

### (c) What one additional analysis?

Several valid answers. Strong ones include:
- **Reliability (Cronbach's α)** for each trait — are the items measuring the same thing?
- **Known-groups validity** — do clinicians score higher on Conscientiousness than the general population, as theory predicts?
- **Test-retest** — would the same participant give the same answers a week later?
- **Demographic breakdowns** — are means consistent across age and gender bands, or is something weird happening in one subgroup?

---

→ Move on to [Module 03 — Pandas](../03-pandas/)
