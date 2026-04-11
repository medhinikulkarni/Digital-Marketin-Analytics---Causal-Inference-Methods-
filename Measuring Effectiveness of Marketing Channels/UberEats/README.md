
# Uber Eats: Evaluating a Display Advertising Campaign

**Source:** Foster School of Business, University of Washington — Sayedi & Mummalaneni, 2023

---

## Background

In late 2022, Uber Eats ran a two-week experimental display advertising campaign to measure the causal impact of ads on food delivery sales. Rather than using real-time bidding (RTB), Uber Eats signed **guaranteed contracts with 4 popular websites** — ensuring predictable ad placement and clean experimental conditions.

---

## Experimental Design

- **Total users:** 576,344 Uber Eats users
- **Assignment:** Random 50/50 split into treatment and control
- **Treatment group:** Shown Uber Eats display ads when visiting the 4 partner websites
- **Control group:** Shown a PSA for an unrelated charity — same placement, same timing
- **Outcome measured:** Sales revenue (USD) over the 2-week campaign window

**Important nuance:** Some users in both groups never visited the 4 websites at all, so they were never shown any ad or PSA. This creates a distinction between being *assigned* to treatment and actually *seeing* an ad.

---

## Dataset (`ubereats.csv`)

| Variable | Description |
|---|---|
| `treatment` | 1 = assigned to treatment group; 0 = control group |
| `sales` | Uber Eats purchases (USD) during the 2-week campaign |
| `past_revenue` | Uber Eats purchases (USD) in the 2 weeks *before* the campaign |
| `country` | User's country of residence: American or non-American |
| `saw_ads` | 1 = saw at least 1 ad or PSA; 0 = saw none |

---

## Key Analytical Questions

### 1. Randomization Check (Balance Test)
Verify the experiment was properly randomized by comparing treatment vs. control groups on baseline characteristics *before* the campaign. Tests include:
- Proportion of American users across groups (all users, and among those who saw ads)
- Average past revenue across groups (all users, and among those who saw ads)

> If randomization worked, these should be statistically indistinguishable. Imbalance among users *who saw ads* would signal selection bias in ad delivery.

### 2. Ad Effectiveness Estimates

| Estimate | Method | Who's included |
|---|---|---|
| **ITT** (Intent-to-Treat) | Compare all treatment vs. all control | Everyone, regardless of ad exposure |
| **ATT** (Average Treatment on Treated) | Compare treatment saw-ads vs. control saw-ads | Only users who actually saw ads |

ITT captures the real-world policy effect; ATT isolates the effect on actually-reached users.

### 3. Geographic Segmentation
Compute ATT separately for **American** vs. **non-American** users who saw ads. Implications for geographic budget allocation.

### 4. Past Revenue Segmentation
Compute ATT separately for users with **past revenue > 0** (existing customers) vs. **past revenue = 0** (lapsed/new users). Implications for targeting strategy.

### 5. Naive Within-Treatment Comparison (What NOT to do)
Comparing *saw ads* vs. *did not see ads* within the treatment group only — ignoring the control group entirely. This is biased because users who visited the websites (and thus saw ads) likely differ systematically from those who didn't (e.g., more active, higher baseline spend). The ATT using the control group as a counterfactual is the correct approach.

---

## Key Concepts

**ITT vs. ATT**
- ITT = effect of being *assigned* to receive ads (includes non-compliers who never saw anything)
- ATT = effect of *actually seeing* the ad — a tighter causal estimate for users the campaign reached

**Why PSA control groups work**
Showing control users a PSA instead of nothing ensures that any difference in outcomes is due to the *content* of the ad, not merely the act of visiting a website or seeing an impression.

**Selection bias risk**
Users who saw ads are not a random subset — they happened to visit the partner websites. Comparing them only to each other (without the control group) would confound ad effects with underlying engagement differences.
