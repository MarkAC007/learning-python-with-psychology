# Solutions — Module 06

(Setup code from the exercises file is assumed.)

---

## 1. Descriptives

```python
def report(x, label):
    x = np.asarray(x)
    x = x[~pd.isna(x)]
    n = len(x)
    m = x.mean()
    sd = x.std(ddof=1)
    se = sd / np.sqrt(n)
    t_crit = stats.t.ppf(0.975, df=n - 1)
    half = t_crit * se
    print(f"{label:25s} M = {m:.2f}, SD = {sd:.2f}, n = {n}, "
          f"95% CI [{m-half:.2f}, {m+half:.2f}]")

for trait in ["trait_O", "trait_C", "trait_E", "trait_A", "trait_N"]:
    report(bf[trait], trait)

report(bf["age"], "age")
```

---

## 2. Right test for right design

(a)
- PHQ-9 week 1 vs week 6 in same patients → **paired**
- RT in two age groups → **independent**
- Stroop in left- vs right-handers → **independent**
- Two parallel forms in same students → **paired**

(b)
```python
week1 = np.array([14, 12, 18, 9, 16, 20, 11, 13, 15, 17])
week6 = np.array([10, 8, 14, 6, 12, 15, 9, 10, 11, 13])

result = stats.ttest_rel(week1, week6)
ci = result.confidence_interval(0.95)

diff = week1 - week6
d = diff.mean() / diff.std(ddof=1)

print(f"t({len(week1)-1}) = {result.statistic:.2f}, p = {result.pvalue:.4f}")
print(f"95% CI for difference: [{ci.low:.2f}, {ci.high:.2f}]")
print(f"Cohen's d_paired = {d:.2f}")
```

---

## 3. Effect size

(a) Study B's p = 0.04 with n = 2000 likely reflects a **tiny** real effect — large samples make even trivial differences statistically detectable. Study A's p = 0.04 with n = 20 reflects a comparatively **larger** effect that managed to be detectable with low power. Always look at effect size, not just p.

(b)
```python
by_p = rt.groupby(["participant_id", "condition"])["rt_ms"].mean().unstack()
diff = by_p["incongruent"] - by_p["congruent"]
d = diff.mean() / diff.std(ddof=1)
print(f"Cohen's d_paired = {d:.2f}")  # very large, likely > 1.5
```
A d > 1.5 is a *very large* effect — far above the conventional "large" threshold of 0.8.

---

## 4. Correlation

```python
import matplotlib.pyplot as plt, seaborn as sns
sns.set_theme(style="whitegrid")

# (a)
result = stats.pearsonr(bf["trait_C"], bf["trait_N"])
print(f"r = {result.statistic:.3f}, p = {result.pvalue:.4f}")
print(f"95% CI: {result.confidence_interval(0.95)}")

# (b)
fig, ax = plt.subplots()
sns.regplot(bf, x="trait_C", y="trait_N", ax=ax)
ax.set_title(f"Conscientiousness vs Neuroticism (r = {result.statistic:.2f})")
plt.show()

# (c)
rho = stats.spearmanr(bf["trait_C"], bf["trait_N"])
print(f"rho = {rho.statistic:.3f}, p = {rho.pvalue:.4f}")
```
Pearson and Spearman should give similar values here — the data is well-behaved. Big divergence between them would suggest non-linearity or outliers driving the Pearson correlation.

---

## 5. Regression

```python
result = stats.linregress(bf["age"], bf["trait_E"])
print(f"Intercept = {result.intercept:.3f}")
print(f"Slope     = {result.slope:.4f}")
print(f"R²        = {result.rvalue**2:.3f}")
print(f"p         = {result.pvalue:.4f}")

# Plot
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(7, 5))
ax.scatter(bf["age"], bf["trait_E"], alpha=0.7)
xs = sorted(bf["age"].dropna())
ax.plot(xs, [result.intercept + result.slope * x for x in xs], color="red")
ax.set_xlabel("Age")
ax.set_ylabel("Trait Extraversion")
ax.set_title("Extraversion vs Age")
plt.show()

# Residuals
y_pred = result.intercept + result.slope * bf["age"]
residuals = bf["trait_E"] - y_pred

fig, ax = plt.subplots(figsize=(7, 4))
ax.scatter(y_pred, residuals, alpha=0.7)
ax.axhline(0, color="black", linewidth=0.8)
ax.set_xlabel("Predicted")
ax.set_ylabel("Residual")
plt.show()
```

---

## 6. Interpretive

(a) The slope is small (a year of age changes trait_E by only a tiny amount in our sample) and R² is small (age explains very little of the variance in Extraversion). In this sample, age is a poor predictor of Extraversion.

(b) Three things wrong with "Age makes you less extraverted":
1. **Causal language** — we have a correlational design; "makes" implies causation we haven't established
2. **Generalisation** — n = 28 synthetic participants is not "you" or anyone
3. **Strength implied** — the headline implies a strong effect; our slope and R² suggest a weak one

(c) Honest version: *"In a small pilot sample of 28 participants, age and self-reported Extraversion showed a weak negative association (β = X, R² = X). A larger, representative study would be needed to test whether the trend holds."*

---

→ Move on to [Module 05 — Mini Projects](../05-mini-projects/) to put it all together.
