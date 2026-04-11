# AdVantage Digital: Bridging Experimental Rigor with Observational Innovation

**Source:** Foster School of Business, University of Washington — Prof. Amin Sayedi, 2025  
**Inspired by:** Gordon, Moakler & Zettelmeyer, *Marketing Science* 42.4 (2023)

---

## Background

Melanie and Xinyu, quantitative marketers at AdVantage Digital, ran randomized controlled trials (RCTs) on Facebook to measure ad campaign effectiveness. While RCTs gave reliable causal estimates, they came with real costs — direct operational expenses and the opportunity cost of withholding ads from control users.

The central question: **Can modern observational methods (IPW, Double ML) replicate experimental results without the cost of running a full RCT?**

---

## Experimental Setup

A Facebook RCT with **2,000,000 users**, split evenly:

| Group | Size | What they saw |
|---|---|---|
| Treatment (Z=1) | ~1,000,000 | Ads actively delivered |
| Control (Z=0) | ~1,000,000 | No ads |

**Key innovation — Ghost Ads methodology:** Meta's tooling infers whether each control user *would have* been exposed had they been in the treatment group. This gives an exposure indicator (W) for every user, enabling counterfactual analysis even for the control group.

---

## Dataset Variables

| Variable | Type | Description |
|---|---|---|
| `age` | Integer (18–70) | User age in years |
| `gender` | Binary (0/1) | Gender indicator |
| `activity` | Continuous (0–1) | Platform engagement level |
| `num_friends` | Integer (100–1000) | Social connections on platform |
| `mobile_frac` | Continuous (0–1) | Share of activity on mobile |
| `prior_conversion` | Continuous (0–1) | Historical conversion propensity |
| `income` | Continuous ($25K–$200K) | Proxy for socioeconomic status |
| `urban_index` | Continuous (0–1) | Urbanization level |
| `Z` | Binary (0/1) | Treatment assignment (1 = treatment group) |
| `W` | Binary (0/1) | Actual ad exposure (treatment); ghost ad prediction (control) |
| `Y` | Binary (0/1) | Conversion outcome (1 = purchased/signed up) |

---

## Core Analytical Framework

The team's clever design: use only the **treatment group** to benchmark observational methods against the experimental ground truth. In the real world, there's no control group — everyone is treated. Restricting to treatment-only data mimics that setting.

### Methods Compared

**1. Experimental Benchmark**
- **ATT** (Average Treatment effect on the Treated): Causal lift for users actually exposed to the ad
- **ITT** (Intent-to-Treat): Simple difference in conversion rates between treatment vs. control groups, ignoring actual exposure

**2. Observational Methods (treatment group only)**
- **Naive Comparison:** Raw difference in conversion rates between exposed (W=1) vs. unexposed (W=0) users — no covariate adjustment
- **Adjusted Regression:** Regression of Y on W plus covariates to control for observable differences
- **IPW (Inverse Probability Weighting):** Weight observations by inverse propensity of exposure to create a balanced pseudo-population
- **Double ML:** Two-stage ML approach — first estimate nuisance functions (outcome & exposure models), then orthogonalize to isolate the treatment effect

---

## Why Observational Methods Are Hard Here

Three sources of bias inflate naive estimates when comparing exposed vs. unexposed users within the treatment group:

**Activity Bias** — Active users are more likely to both see the ad *and* convert organically. Unexposed users skew toward low-baseline converters, making exposed users look more effective than they are.

**Targeting-Induced Bias** — Facebook's delivery algorithm optimizes over time, serving ads more to high-propensity converters. Exposed users aren't a random sample.

**Competition-Induced Bias** — Other advertisers winning auctions for certain segments can push high-value users into the unexposed group, distorting baseline conversion rates downward.

> The RCT sidesteps all three: random assignment + ghost ads provide clean counterfactuals.

---

## Key Concepts

**Propensity Score** — The probability that a user is exposed (W=1) given their covariates. Used in IPW to reweight unexposed users.

**ATT vs. ITT**
- ATT answers: *"What was the effect on users who actually saw the ad?"*
- ITT answers: *"What was the effect of being assigned to the treatment group?"* (includes non-compliers)

**Double ML intuition** — Uses cross-fitting + orthogonalization to remove the bias introduced by estimating nuisance parameters (outcome & exposure models), yielding a doubly robust causal estimate.
