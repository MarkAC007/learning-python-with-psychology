# Module 02 — Exercises

Open a new notebook in `02-data-basics/` called `my-exercises.ipynb`. Try each exercise before peeking at [`../solutions/02-data-basics.md`](../solutions/02-data-basics.md).

---

## 1. Lists & dicts — model a small dataset

a) Build a list of dictionaries representing **5 fictional participants**. Each dict should have `id`, `age`, `gender`, and a single `phq9_score` (integer 0–27).

b) Print the **mean** age and the **mean** PHQ-9 score across the sample.

c) Build a *new* list containing only the participants whose PHQ-9 score is ≥ 10.

---

## 2. Reading the reaction-time data

a) Load `data/reaction-time.csv` into a DataFrame called `rt`.

b) Run all five inspection methods (`.shape`, `.head()`, `.tail()`, `.info()`, `.describe()`) — read each one and write a 1-sentence observation in a markdown cell underneath.

c) How many unique participants are there? (Hint: `.nunique()`.)

d) What is the mean reaction time across **all** trials, ignoring condition?

---

## 3. Filtering

Using the same `rt` DataFrame:

a) Filter to only `incongruent` trials.

b) Filter to only correct trials (`accuracy == 1`).

c) Combine the two — only correct, incongruent trials.

d) For each participant individually (you can do this with a `for` loop over `rt[\"participant_id\"].unique()`), print the mean RT on correct incongruent trials.

---

## 4. Cleaning the Big Five data

Reload the raw data:

```python
df = pd.read_csv(\"../data/big-five-sample.csv\")
```

a) How many rows have **any** missing value? Print the count.

b) Fix the bad `age` value (`\"thirty\"`) and convert the column to a proper number.

c) Reverse-code C2, A2, N2 into `_r` columns.

d) Compute trait_O, trait_C, trait_E, trait_A, trait_N for each row.

e) Save the cleaned DataFrame to `output/my-cleaned.csv`. Verify it's not in git status (it should be ignored).

---

## 5. Interpretive — be a careful researcher

After running exercise 4, look at `df[\"trait_C\"].describe()`.

In a markdown cell, answer:

a) The mean Conscientiousness in this synthetic sample is around 3.5–4.0. Is that what you'd expect from a real population? Why or why not?

b) The standard deviation is fairly small. What might that suggest about the **synthetic data** (not real participants)?

c) If a real research team got these numbers from real participants, what *one* additional analysis would you want to see before believing the result?

(There's no single right answer — the *thinking* is the exercise.)

---

→ Solutions: [`../solutions/02-data-basics.md`](../solutions/02-data-basics.md)
