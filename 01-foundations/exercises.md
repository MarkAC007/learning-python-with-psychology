# Module 01 — Exercises

Work through these in a new notebook (`File → New → Notebook` in Jupyter, save as `01-foundations/my-exercises.ipynb`). Try each one before checking [`../solutions/01-foundations.md`](../solutions/01-foundations.md).

The goal is **fluency**, not cleverness. Short, readable answers are right answers.

---

## 1. Variables & types

a) Create variables for: a participant's ID (string), their age (int), whether they consented (bool), and their average reaction time in milliseconds (float). Print each one along with its type.

b) Compute the participant's reaction time in **seconds** and print it.

---

## 2. Decisions

a) Given a Big Five **Neuroticism** score, classify it:
- < 2.5 → "Low"
- 2.5 to 3.5 → "Average"
- \> 3.5 → "High"

Test with scores `1.8`, `3.0`, `4.5`.

b) Given a PHQ-9 score, return *both* the severity label **and** a recommendation string. Severity bands as in Lesson 2. Recommendations:
- minimal/mild → "monitor"
- moderate/moderately severe → "consider clinical referral"
- severe → "urgent clinical referral"

(Hint: you can return two values from a function with `return label, recommendation` — the caller gets a tuple.)

---

## 3. Loops

a) Given the list `rts = [612, 798, 594, 845, 621, 812, 587, 901, 633, 776]`:
- Print the **mean** reaction time
- Print the **fastest** and **slowest** reaction time (look up `min()` and `max()`)
- Print **how many** trials were faster than the mean

b) Given the same list, build a *new* list containing each RT in **seconds** (divide by 1000), without modifying the original.

---

## 4. Functions

a) Write a function `bmi(weight_kg, height_m)` that returns body-mass index (`weight / height**2`).

b) Write a function `score_phq9(item_responses)` that takes a list of 9 integers (each 0–3) and returns a tuple `(total, severity_label)`. Use the bands from Lesson 2.

c) Write a function `reverse_score(value, scale_max=5, scale_min=1)` (you saw this one in the lesson — re-write it from memory; don't peek).

---

## 5. Putting it together — interpretive question

a) Take the participant data below. Compute their **Conscientiousness** score by hand on paper, *then* write a Python function to do it, *then* compare.

```python
participant = {
    "C1": 5,  # positive item
    "C2": 1,  # reverse item
}
```

b) **Interpretive (no code needed — write a paragraph in a markdown cell):** This participant scored very high on Conscientiousness based on these two items. What are *three reasons* you should be cautious about taking that score at face value?

(Think about: number of items, response style, social desirability, scale validity.)

---

## When you're done

Compare with [`../solutions/01-foundations.md`](../solutions/01-foundations.md). Then move on to [Module 02 — Data Basics](../02-data-basics/).
