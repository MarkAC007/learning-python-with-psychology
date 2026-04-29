# Solutions — Module 01

These are *one* working solution per exercise. There are usually several right answers — don't worry if yours differs in style.

---

## 1. Variables & types

```python
participant_id = "P01"
age = 24
consented = True
mean_rt_ms = 612.5

print(participant_id, type(participant_id))
print(age, type(age))
print(consented, type(consented))
print(mean_rt_ms, type(mean_rt_ms))

# (b)
mean_rt_s = mean_rt_ms / 1000
print(f"Mean RT: {mean_rt_s} seconds")
```

---

## 2. Decisions

```python
# (a)
def classify_neuroticism(score):
    if score < 2.5:
        return "Low"
    elif score <= 3.5:
        return "Average"
    else:
        return "High"

for s in [1.8, 3.0, 4.5]:
    print(s, classify_neuroticism(s))

# (b)
def score_phq9_with_recommendation(score):
    if score >= 20:
        return "severe", "urgent clinical referral"
    elif score >= 15:
        return "moderately severe", "consider clinical referral"
    elif score >= 10:
        return "moderate", "consider clinical referral"
    elif score >= 5:
        return "mild", "monitor"
    else:
        return "minimal", "monitor"

label, rec = score_phq9_with_recommendation(14)
print(label, "→", rec)
```

---

## 3. Loops

```python
rts = [612, 798, 594, 845, 621, 812, 587, 901, 633, 776]

# (a)
mean_rt = sum(rts) / len(rts)
print(f"Mean: {mean_rt}")
print(f"Fastest: {min(rts)}")
print(f"Slowest: {max(rts)}")

n_faster = 0
for rt in rts:
    if rt < mean_rt:
        n_faster += 1
print(f"Faster than mean: {n_faster}")

# (b)
rts_seconds = []
for rt in rts:
    rts_seconds.append(rt / 1000)
print(rts_seconds)

# Or as a list comprehension:
rts_seconds = [rt / 1000 for rt in rts]
print(rts_seconds)
```

---

## 4. Functions

```python
# (a)
def bmi(weight_kg, height_m):
    return weight_kg / (height_m ** 2)

print(bmi(70, 1.75))  # ~22.86

# (b)
def score_phq9(item_responses):
    total = sum(item_responses)
    if total >= 20:
        label = "severe"
    elif total >= 15:
        label = "moderately severe"
    elif total >= 10:
        label = "moderate"
    elif total >= 5:
        label = "mild"
    else:
        label = "minimal"
    return total, label

print(score_phq9([2, 1, 3, 0, 1, 2, 0, 1, 2]))

# (c)
def reverse_score(value, scale_max=5, scale_min=1):
    return (scale_max + scale_min) - value
```

---

## 5. Putting it together

```python
participant = {"C1": 5, "C2": 1}

def conscientiousness_score(p):
    c1 = p["C1"]
    c2_reversed = reverse_score(p["C2"])
    return (c1 + c2_reversed) / 2

print(conscientiousness_score(participant))  # 5.0
```

### (b) Why be cautious about a high score from two items?

Three reasons among many:

1. **Reliability with so few items is poor.** The Big Five sub-scales in published instruments use 8–20 items each precisely because two items can't reliably capture a trait. With n=2, one careless click moves the score by 25%.
2. **Response style.** Some people simply tend to pick extreme options ("acquiescence" or "extremity bias") regardless of content. With only two items, you can't separate trait from style.
3. **Social desirability.** "Conscientiousness" sounds *good*. Self-reports skew toward what the person wishes were true, especially with transparent items. A behavioural measure (e.g. did they actually return the consent form on time?) would be more honest.

(Other valid answers: ceiling effects, item wording bias, cultural calibration of the scale, the participant might be answering quickly to finish the survey.)

---

→ Move on to [Module 02 — Data Basics](../02-data-basics/)
