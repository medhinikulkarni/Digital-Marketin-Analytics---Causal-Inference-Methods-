
# Rocket Fuel: Measuring the Effectiveness of Online Advertising

**Source:** Berkeley-Haas Case Series (B5894) — Katona & Bell, 2017  
**Setting:** February 2016, Rocket Fuel Inc., Redwood City, CA

---

## Background

Rocket Fuel Inc. (NASDAQ: FUEL) was an AI-driven programmatic advertising platform founded in 2008. By 2016 it had grown to nearly $500M in annual revenue, using real-time bidding (RTB) and machine learning to optimize ad placements across dozens of ad exchanges.

---

## The Business Problem

TaskaBella Inc., a women's luxury accessories brand, ran a pilot campaign with Rocket Fuel for a newly released handbag (~$100+ price point). The core challenge: **how do you prove that online ads actually caused purchases**, rather than sales that would have happened anyway (e.g. via word-of-mouth)?

---

## The Experiment Design

Rocket Fuel used a **randomized controlled trial (RCT)**:

- **Test group:** Users shown the real TaskaBella handbag ad
- **Control group (4%):** Users shown a neutral Public Service Announcement (PSA) instead — same size, same placement
- Random assignment ensures any difference in purchase rates is attributable to the ad

**Why 4% control group?**
- Display ad conversion rates are low → need enough data to detect a signal
- Lift from advertising can be small → need statistical power
- Larger control enables segment-level analysis

---

## Campaign Stats

| Metric | Value |
|---|---|
| Total impressions served | ~14.5 million |
| Average CPM | $9 |
| Total users identified | ~590,000 |
| Total conversions (purchases) | ~15,000 |
| Value per conversion | $40 (marginal revenue - variable costs) |

---

## Dataset (`rocketfuel_data.csv`)

Each row = one user. Columns:

| Column | Description |
|---|---|
| `user_id` | Unique user identifier |
| `test` | 1 = shown real ad; 0 = shown PSA (control) |
| `converted` | 1 = purchased handbag; 0 = did not |
| `tot_impr` | Total impressions served to user |
| `mode_impr_day` | Day of week with most impressions (1=Mon, 7=Sun) |
| `mode_impr_hour` | Hour of day (0–23) with most impressions |

---

## Key Analytical Questions

1. **Did the ads work?** Compare conversion rates between test and control groups to measure **lift**
2. **Was ROI positive?** Total ad spend vs. incremental conversions × $40
3. **Frequency effects:** How does number of impressions affect conversion?
4. **Timing effects:** Do day-of-week or hour-of-day patterns affect ad effectiveness?

---

## Key Concept: Ad Lift

> **Lift = Conversion rate (exposed) − Conversion rate (control)**

Without a control group, you can't separate ad-driven conversions from organic ones — making ROI measurement meaningless.
