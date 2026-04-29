# Solutions — Module 04

(Setup code from the exercises file is assumed.)

---

## 1. First plot

```python
import os
os.makedirs("output", exist_ok=True)

fig, ax = plt.subplots(figsize=(7, 4))
ax.hist(bf["age"].dropna(), bins=8, edgecolor="black")
ax.set_xlabel("Age (years)")
ax.set_ylabel("N participants")
ax.set_title("Sample age distribution")
fig.savefig("output/age_distribution.png", dpi=150, bbox_inches="tight")
plt.show()
```

---

## 2. Compare groups

```python
# (a)
fig, ax = plt.subplots(figsize=(7, 5))
sns.violinplot(bf, x="gender", y="trait_E", ax=ax)
ax.set_title("Extraversion by gender")
plt.show()

# (b)
fig, ax = plt.subplots(figsize=(7, 5))
sns.boxplot(bf, x="gender", y="trait_E", ax=ax)
sns.stripplot(bf, x="gender", y="trait_E", color="black", alpha=0.5, ax=ax)
ax.set_title("Extraversion by gender (raw points overlaid)")
plt.show()
```

### (c) Choice
For a paper with **small n per group** (here, NB has only 2), I'd prefer the boxplot+strip combination — the violin is misleading when there are too few points to estimate a smooth distribution. The strip plot makes the sample size honest.

---

## 3. Regression scatter

```python
fig, ax = plt.subplots(figsize=(6, 5))
sns.regplot(bf, x="trait_C", y="trait_N", ax=ax)
ax.set_title("Conscientiousness vs Neuroticism")
plt.show()
```

### Direction
The line slopes downward — higher Conscientiousness associates with lower Neuroticism in this sample. (In real research this is one of the most replicated Big Five intercorrelations.)

---

## 4. Heatmap

```python
trait_cols = ["trait_O", "trait_C", "trait_E", "trait_A", "trait_N"]
corr = bf[trait_cols].corr()

fig, ax = plt.subplots(figsize=(6, 5))
sns.heatmap(corr, annot=True, fmt=".2f", cmap="vlag",
             center=0, vmin=-1, vmax=1, ax=ax)
ax.set_title("Big Five trait correlations (n=28)")
fig.savefig("output/trait_corr.png", dpi=300, bbox_inches="tight")
fig.savefig("output/trait_corr.pdf", bbox_inches="tight")
plt.show()
```

---

## 5. Multi-panel Figure 1

```python
fig, axes = plt.subplots(2, 2, figsize=(11, 9))

# Top-left
sns.histplot(bf["trait_O"], bins=8, ax=axes[0, 0])
axes[0, 0].set_title("A. Openness distribution")
axes[0, 0].set_xlabel("Trait Openness (1–5)")

# Top-right
sns.violinplot(bf, x="gender", y="trait_O", ax=axes[0, 1])
axes[0, 1].set_title("B. Openness by gender")

# Bottom-left
sns.regplot(bf, x="age", y="trait_O", ax=axes[1, 0])
axes[1, 0].set_title("C. Openness vs age")

# Bottom-right
sns.heatmap(corr, annot=True, fmt=".2f", cmap="vlag", center=0,
             vmin=-1, vmax=1, ax=axes[1, 1], cbar=False)
axes[1, 1].set_title("D. Trait correlations")

fig.suptitle("Figure 1. Personality structure in pilot sample (n=28)",
              fontsize=13, fontweight="bold", y=1.01)
fig.tight_layout()
fig.savefig("output/figure_1_personality.png", dpi=300, bbox_inches="tight")
plt.show()
```

---

## 6. Interpretive

### (a) Friend would see at a glance

From Figure 1: that we have ~28 people, the age range is roughly 20s to 50s, that gender groups have different sample sizes, that some traits cluster together while others don't.

What they would NOT see: whether the "trait correlations" are statistically significant; whether the sample is representative of any real population; whether the items used are validated; whether the synthetic data was generated to mimic certain patterns. **A chart shows the data, not its meaning.**

### (b) Stroop vs trait correlation — which to trust more

The Stroop result, despite n=10 participants. Reasons:
- It rests on n=100 trial-level observations (10 participants × 10 trials), and the within-subject design lets each participant act as their own control — so individual differences cancel out.
- The effect itself (~150–200ms separation) is enormous relative to the variance.
- It replicates a finding that has been reproduced thousands of times since Stroop (1935).

The trait correlation is from n=28 participants, between-subjects, on synthetic data. Its r value, however striking, is statistically unstable. If the heatmap had shown the *same* moderate correlation in a sample of 5,000 real participants on a validated instrument — *that* would be trustworthy.

The lesson: **design and sample size matter more than the size of the effect on the chart.**

---

→ Move on to [Module 05 — Mini Projects](../05-mini-projects/) and [Module 06 — Statistics](../06-statistics/)
