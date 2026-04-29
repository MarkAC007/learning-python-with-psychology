# Module 03 — Pandas in depth

**Time: ~4 hours total** (across multiple sessions).

You've already used pandas a bit in Module 02. This module is about **fluency** — knowing the half-dozen patterns that cover 90% of real data work.

## Lessons

1. [`01-dataframes-intro.ipynb`](01-dataframes-intro.ipynb) — Selection, filtering, creating columns
2. *(coming)* `02-groupby.ipynb` — Group-by and aggregation
3. *(coming)* `03-merge.ipynb` — Joining datasets

## What you should already know going in

- How to `pd.read_csv` a file and inspect it
- The difference between a DataFrame and a Series
- How to compute simple stats with `.mean()`, `.std()`, `.value_counts()`

(If any of those are fuzzy, redo Module 02 lesson 5 first.)

## What this module covers — the 6 patterns

| # | Pattern | Example |
|---|---|---|
| 1 | **Select** | `df[\"col\"]`, `df[[\"a\", \"b\"]]` |
| 2 | **Filter** | `df[df[\"age\"] > 30]` |
| 3 | **Create** | `df[\"new\"] = df[\"a\"] + df[\"b\"]` |
| 4 | **Aggregate** | `df.groupby(\"gender\").mean()` |
| 5 | **Reshape** | `df.pivot_table(...)`, `df.melt(...)` |
| 6 | **Join** | `pd.merge(df_a, df_b, on=\"id\")` |

If you can do those six things without looking them up, you can do most data work.

## Definition of Done

- [ ] You can compute Big Five trait scores for the whole sample in one cell
- [ ] You can compare trait means across `gender` using `.groupby()`
- [ ] You can join the personality dataset with the reaction-time dataset on `participant_id`
