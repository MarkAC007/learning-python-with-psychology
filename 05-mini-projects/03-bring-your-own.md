# Project 03 — Bring Your Own Data

**Time:** open-ended (8–15 hours).

The most useful project is one you actually care about the answer to. This file is a template for picking and running your own analysis with data you've sourced yourself.

## Step 1 — Find a dataset

Three good places to start:

### Option A — An online personality test
Many sites let you take and **export** the results of validated instruments:
- [Open-Source Psychometrics Project](https://openpsychometrics.org/) — many tests, downloadable raw data
- [International Personality Item Pool (IPIP)](https://ipip.ori.org/) — reference items
- [Big Five Inventory (BFI-2)](https://fetzer.org/sites/default/files/images/stories/pdf/selfmeasures/Personality-BigFiveInventory.pdf) — printable form, give to friends

### Option B — A public dataset
- [Kaggle psychology datasets](https://www.kaggle.com/datasets?search=psychology) — variety, often messy
- [PsychData (DIPF)](https://psychdata.dipf.de/) — German repository, English available
- [openICPSR](https://www.openicpsr.org/openicpsr/) — research data, real-world quality

### Option C — Collect your own
- A short survey to family/friends using Google Forms (export to CSV)
- A simple reaction-time task you build yourself (PsychoPy, jsPsych)
- Mood diary entries from yourself over 30 days

Whatever you pick, **write down the source** and any consent/ethics considerations.

---

## Step 2 — Define your question

Before opening the file, write:

1. **One specific research question** (not "what does the data show?" — too vague)
2. **A hypothesis** (what you predict and why)
3. **What outcome would change your mind**

A good question is narrow enough that one chart and one statistical test could answer it.

**Examples that work:**
- "Do people who score high on Conscientiousness report more daily exercise?"
- "Is reaction time slower in the morning than evening for me personally?"
- "Do PHQ-9 scores correlate with self-reported sleep hours in my sample?"

**Examples that don't:**
- "What is mental health?"
- "Is social media bad?"

---

## Step 3 — Build a notebook

Use the structure from projects 01 and 02:

```
1. Setup (imports, load, clean)
2. Sample description (who, how many)
3. Descriptives of key variables
4. Main analysis (the statistical test that answers your question)
5. Visualisation (a Figure 1 worth showing someone)
6. Findings (plain English)
7. Limitations (honest)
8. Next steps (optional)
```

Save as `my-project.ipynb` in this folder. **Add your raw data file to `.gitignore`** if it contains real participant info.

---

## Step 4 — The standard rubric

- [ ] Notebook runs top-to-bottom on a fresh kernel
- [ ] Sample description is complete
- [ ] Pre-processing decisions documented
- [ ] Statistics reported with effect size + CI + p
- [ ] Figure 1 has labels, title, saved as PNG and PDF
- [ ] Plain-English findings paragraph
- [ ] Honest limitations paragraph
- [ ] No raw data accidentally committed (`git status` clean before commit)
- [ ] Pre-registered hypothesis (the version you wrote before opening the file) is in the notebook

---

## Common pitfalls to avoid

- **HARKing** — Hypothesising After Results are Known. Don't update your hypothesis after seeing the data. If a different question becomes interesting, write a *new* analysis with a *new* prediction.
- **p-hacking** — running 30 tests until one is significant. Decide your tests in advance.
- **Overfitting your story to the noise** — with small n, almost any pattern can appear. Treat findings as "worth a closer look" not "proven".
- **Forgetting the reader** — every chart and number should be there because it helps the reader understand. If you can't say why an element is in the notebook, delete it.

---

## When you're done

Push the notebook to a personal GitHub repo, share it with Mark, and write a 1-paragraph summary in plain English for a non-technical reader.

That summary is the most valuable artefact of the whole project. The code is for the computer; the summary is for the humans you'll work with for the rest of your career.
