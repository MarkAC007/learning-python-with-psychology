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

## Modules at a glance

| Module | Lessons | Topic |
|---|---|---|
| 00 | 5 install guides | Setup the macOS toolchain |
| 01 | 3 notebooks + exercises | Foundations: variables, control flow, functions |
| 02 | 3 notebooks + exercises | Data basics: lists/dicts, CSVs, cleaning |
| 03 | 3 notebooks + exercises | Pandas: DataFrames, groupby, merge |
| 04 | 3 notebooks + exercises | Visualisation: matplotlib, seaborn, publication figures |
| 06 | 2 notebooks + exercises | Statistics: t-tests, correlation, regression |
| 05 | 3 mini-projects | End-to-end analyses you carry to completion |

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
**Module 01 lesson 3 + Module 01 exercises**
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
**Module 02 lesson 3 + Module 02 exercises**
Missing values. Wrong dtypes. Duplicates. Reverse-coded items.
*Outcome:* You produce a clean version of a messy dataset.

### Week 7 — Pandas DataFrames in depth
**Module 03 lesson 1**
Selection, filtering, creating columns.
*Outcome:* You compute Big Five trait scores from raw item responses.

### Week 8 — Group-by and aggregation
**Module 03 lesson 2**
`groupby`, `agg`, named aggregations.
*Outcome:* You compute the Stroop effect for every participant in three lines.

### Week 9 — Joining datasets
**Module 03 lesson 3 + Module 03 exercises**
Merging on keys, inner/outer/left, mismatched-key gotchas.
*Outcome:* You combine the personality and reaction-time datasets.

### Week 10 — Visualisation
**Module 04 (all 3 lessons) + exercises**
matplotlib basics → seaborn statistical plots → publication figures.
*Outcome:* A multi-panel "Figure 1" worth showing someone.

### Week 11 — Statistics
**Module 06 (both lessons) + exercises**
Descriptives, paired/independent t-tests, Cohen's d, correlation, simple regression. Effect-size + CI + p as the standard reporting format.
*Outcome:* You can report a paired t-test in proper journal style and explain why p < .05 alone isn't enough.

### Week 12 — Mini project
**Module 05** (pick one)
Open question. Open data (or use ours). Apply everything you've learned end-to-end.
*Outcome:* A reproducible analysis you could show off.

---

## How to know you're ready to move on

Each module has a **"Definition of Done"** in its README. If you can do those things from memory (not by re-reading), you're ready for the next module. If you can't, repeat the lesson — that's normal.
