# Module 04 — Visualisation

**Status: coming soon.**

This module will cover:

- **matplotlib** — the foundational plotting library. A bit verbose, but everything else builds on it.
- **seaborn** — high-level statistical plots: distributions, correlations, faceted comparisons.
- Producing **publication-quality** figures (titles, axis labels, sensible colours).

## Sneak peek of what you'll build

- A correlation **heatmap** of Big Five traits
- A **violin plot** comparing reaction times across `congruent` vs `incongruent` conditions
- A **scatter** of trait Openness against age, with a regression line
- A **multi-panel** figure showing all five trait distributions side by side

For now, you can experiment with the basics:

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd

df = pd.read_csv(\"../data/reaction-time.csv\")
sns.violinplot(data=df, x=\"condition\", y=\"rt_ms\")
plt.show()
```

If you can run that, you're already further than most people.
