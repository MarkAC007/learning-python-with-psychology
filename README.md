# learning-python-with-psychology

A self-paced course that teaches Python, Jupyter, and data processing through the lens of psychology data — personality scales, reaction-time experiments, and clinical surveys.

Designed for someone who already understands a little HTML and is ready to take the next step into actually *doing things* with data.

> **Note on scope** — this repo is macOS-only by design. Every install command, path, and shortcut assumes you're on a Mac. If you're on Windows, almost everything still works, but you'll have to translate the install steps yourself.

---

## Start here

1. Read **[`START_HERE.md`](START_HERE.md)** — a 5-minute orientation.
2. Work through **[`00-setup/`](00-setup/)** in order. Don't skip steps. By the end you'll have a working Python + Jupyter environment.
3. Then follow the **[Syllabus](SYLLABUS.md)** module by module.

---

## What you'll build

By the end of the course you'll be able to:

- Read raw psychology data from CSV / Excel files into Python.
- Clean, transform, and reshape it without ever opening a spreadsheet.
- Compute descriptive statistics (means, SDs, correlations) on real instruments.
- Run paired and independent t-tests and report effect sizes properly.
- Fit and interpret a simple linear regression.
- Produce publication-quality multi-panel figures.
- Write a small reproducible analysis as a Jupyter notebook you could hand to a supervisor.

---

## Modules

| # | Module | What you learn |
|---|---|---|
| 00 | [Setup](00-setup/) | macOS toolchain — Homebrew, pyenv, Python, VS Code, Jupyter, git |
| 01 | [Foundations](01-foundations/) | Variables, types, control flow, functions |
| 02 | [Data Basics](02-data-basics/) | Lists, dicts, reading CSVs, cleaning data |
| 03 | [Pandas](03-pandas/) | DataFrames, groupby, merge — the workhorse of data work |
| 04 | [Visualisation](04-visualisation/) | matplotlib + seaborn for psychology charts and publication figures |
| 06 | [Statistics](06-statistics/) | t-tests, effect sizes, correlation, simple linear regression with scipy |
| 05 | [Mini Projects](05-mini-projects/) | End-to-end analyses you carry through to completion |

(Modules are named for their **logical order in the syllabus**, not the directory name. Module 06 follows Module 04 because statistics builds on visualisation.)

---

## Why psychology data?

Most "learn Python" tutorials use sales figures or iris flowers. Boring, and they don't connect to anything you care about. This course uses:

- **Big Five personality** data (IPIP-50 style)
- **Reaction-time** experimental data (Stroop-like task)
- **Clinical screening scales** (PHQ-9, GAD-7 structure — appears in exercises)

Every dataset is small, documented, and ethically framed (see [`ETHICS.md`](ETHICS.md)).

---

## License

MIT — see [`LICENSE`](LICENSE).
