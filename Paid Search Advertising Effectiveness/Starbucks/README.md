
# Starbucks: Local Search Advertising on Google Maps

**Source:** Foster School of Business, University of Washington — Mummalaneni, Sayedi & Jain, 2023

---

## Background

As of early 2022, Starbucks had largely avoided online display and search advertising in the US — brand awareness was already near-universal and stores were easy to find. Marketing efforts focused instead on the Starbucks Rewards loyalty program via email and app.

Jason Phillips, newly appointed Director of Customer Outreach, saw one exception worth testing: **local search ads on Google Maps**. Unlike broad display advertising, these ads appear at the top of results when users search specific keywords (e.g. "coffee shop") while looking at a map area containing a Starbucks — placing the ad directly in front of high-intent, near-by users at the bottom of the purchase funnel.

An added urgency: competitors were already running these ads, meaning Starbucks was potentially losing foot traffic to rivals appearing above it in Maps search results.

---

## Experimental Design

Phillips ran a **market-level randomized controlled trial** across 200 of Starbucks' biggest US markets:

| Design Choice | Detail |
|---|---|
| **Ad type** | Local search ads on Google Maps, keyword: "coffee shop" |
| **Pre-period (no ads)** | January – May (5 months) |
| **Treatment period (ads live)** | June – December (7 months) |
| **Treatment markets** | 100 randomly selected markets — ads turned on |
| **Control markets** | 100 randomly selected markets — no ads |

A user only sees a Starbucks local search ad if they: (1) search "coffee shop" on Google Maps, (2) during June–December, (3) in a treatment market.

---

## Dataset (`starbucks.csv`)

Unit of observation: **market × month**

| Variable | Description |
|---|---|
| `geo_ID` | Unique market identifier |
| `geo_name` | Main city of the market |
| `month` | Month (1 = January, 12 = December) |
| `sales` | Avg unit sales per hour, per store |
| `price` | Average price of items sold |
| `treatment` | 1 = treatment market; 0 = control market |
| `age_21over_pct` | % customers aged 21+ |
| `age_55over_pct` | % customers aged 55+ |
| `age_85over_pct` | % customers aged 85+ |
| `race_native_pct` | % Native American customers |
| `race_asian_pct` | % Asian customers |
| `race_black_pct` | % Black customers |
| `race_hispanic_pct` | % Hispanic customers |
| `race_white_pct` | % White customers |
| `unemployed_pct` | Local unemployment rate |
| `incomeK` | Median income (in $100K) |

---

## Key Analytical Questions

### 1. Modeling Approach
The data has a **panel structure** (markets observed over multiple months, with a pre- and post-period). The right approach is **Difference-in-Differences (DiD)**, which compares the change in sales from pre- to post-period in treatment markets vs. control markets. This isolates the ad effect from pre-existing trends or market-level differences.

### 2. Estimating the Effect
Run a DiD regression:

```
sales ~ treatment × post + controls + market FE + time FE
```

The coefficient on the `treatment × post` interaction term estimates the causal lift from the ads.

### 3. Should Starbucks Scale Up?
Depends on whether the estimated lift is statistically significant and large enough to justify ad costs given Starbucks' already high brand awareness and store density.

### 4. Improving Future Tests
Potential improvements: longer pre-period for better trend estimation, finer geographic granularity, and tracking foot traffic (not just sales) as an additional outcome.

---

## Key Concept: Difference-in-Differences (DiD)

> **DiD = (Treatment post − Treatment pre) − (Control post − Control pre)**

By subtracting the control group's trend, DiD removes confounds like seasonal sales patterns that would affect both groups equally. The key assumption: treatment and control markets would have followed **parallel trends** in the absence of advertising.
