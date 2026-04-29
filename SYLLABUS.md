# Syllabus

A 12-week progression. Pace is a guide, not a rule — go faster or slower as suits you.

---

## Bridge from HTML to Python

If HTML taught you how to **structure a document**, Python teaches you how to **process information**. Where HTML asks "what does this page contain?", Python asks "given some data, what should happen next?". Same skill — being precise to a machine — applied to a different problem.

| HTML concept | Python equivalent |
|---|---|
| Tags `<div>...</div>` | Code blocks (indented) |
| Attributes `class="x"` | Variables `class_name = "x"` |
| Nesting tags | Nested control flow |
| A page = a tree of elements | A program = a sequence of statements |
| Browser renders the file | Python *runs* the file |

You're not starting from zero. You already know how to be careful with brackets, files, and naming. That's most of the battle.

---

## Week-by-week

### Week 1 — Setup & first program
**Module 00 + 01 lesson 1**
Install the toolchain. Run your first Python program. Understand variables, types, and `print()`.
*Outcome:* You can open Jupyter Lab and write a cell that does arithmetic.

### Week 2 — Control flow
**Module 01 lesson 2**
`if/elif/else`, `for` loops. Why indentation matters.
*Outcome:* You can write a loop that classifies a list of personality scores.

### Week 3 — Functions
**Module 01 lesson 3**
Defining functions. Parameters. Return values. Why functions exist.
*Outcome:* You can write a function that scores a 10-item Likert questionnaire.

### Week 4 — Data structures
**Module 02 lesson 1**
Lists, dicts, tuples. Modelling a participant record.
*Outcome:* You can build and query a list of participant dictionaries.

### Week 5 — Reading real data
**Module 02 lesson 2**
Files, CSVs, pandas's `read_csv`. The first `DataFrame`.
*Outcome:* You load `big-five-sample.csv` and inspect it.

### Week 6 — Cleaning data
**Module 02 lesson 3**
Missing values. Wrong dtypes. Duplicates. Reverse-coded items.
*Outcome:* You produce a clean version of a messy dataset.

### Week 7 — Pandas DataFrames in depth
**Module 03 lesson 1**
Selection, filtering, creating columns.
*Outcome:* You compute Big Five trait scores from raw item responses.

### Week 8 — Group-by and aggregation
**Module 03 lesson 2** *(stub — to be written)*
`groupby`, `agg`, pivot tables.
*Outcome:* You compare trait means across demographic groups.

### Week 9 — Joining datasets
**Module 03 lesson 3** *(stub)*
Merging on keys, handling mismatches.
*Outcome:* You combine a personality dataset with a reaction-time dataset.

### Week 10 — Visualisation
**Module 04** *(stub)*
matplotlib basics, then seaborn for statistical charts.
*Outcome:* A clean correlation heatmap and a faceted distribution plot.

### Week 11 — Stats with scipy
*(future)*
t-tests, correlations, simple regression.
*Outcome:* You report a Pearson r with confidence interval.

### Week 12 — Mini project
**Module 05**
Pick a question. Load data. Clean. Analyse. Visualise. Write a one-page notebook.
*Outcome:* A reproducible analysis you could show off.

---

## How to know you're ready to move on

Each module has a **"Definition of Done"** in its README. If you can do those things from memory (not by re-reading), you're ready for the next module. If you can't, repeat the lesson — that's normal.
