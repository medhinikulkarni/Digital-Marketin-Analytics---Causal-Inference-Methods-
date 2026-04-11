
# Patagonia Attribution: Evaluating Marketing Impact Through Experiments and ROI Analysis

**Source:** Foster School of Business, University of Washington — Prof. Amin Sayedi, 2025

---

## Background

In fall 2024, Patagonia hired two analytics managers — Tom Garland (retail analytics) and Vivian Chen (causal inference / data science) — to bring rigor to their marketing measurement. Their diagnosis: Patagonia's budget decisions relied on **attribution models that assigned credit without measuring causality**. These models told marketers what they wanted to hear, not what was actually true.

The core problem with standard attribution:
- **Last-touch:** All credit goes to the final channel before purchase
- **First-touch:** All credit goes to the first channel encountered
- **Linear:** Credit split evenly across all touchpoints

None of these ask whether the channel *caused* the conversion. Customers who would have bought anyway still get attributed to whichever channel happened to touch them last. This inflates apparent marketing effectiveness by design — 100% of every sale gets credited to *some* channel, with zero allowance for organic conversions.

---

## The Experiment

To directly compare naive attribution against true incremental measurement, Tom and Vivian ran a **randomized holdout experiment** across 5 digital channels, using 2 million customers from Patagonia's CRM.

### Channels Tested
- Email (newsletters + personalized recommendations)
- Instagram (in-stream video ads)
- YouTube (30-second brand spots)
- Google Search (keyword-based ads)
- Contextual Display (banners on aligned sites: Backpacker.com, GearJunkie, National Geographic, Treehugger.com)

### Holdout Design
For each customer × channel combination, customers had a **20% chance of being assigned to the holdout group** (excluded from that channel) independently across all five channels. This means:
- A customer could be held out of email but still see search ads
- Each channel's effect can be isolated while controlling for exposure to others
- The design enables clean channel-level causal estimates

**Search ads exception:** Google doesn't allow individual-level suppression, so the team paused search ads in geographic regions (ZIP codes / DMAs) representing ~20% of the experimental population.

The study ran for **3 weeks**.

---

## Dataset

Unit of observation: **one customer**

### Demographics & Behavior
| Variable | Description |
|---|---|
| `age` | Customer age |
| `gender` | Male / Female |
| `days_since_last_visit` | Days since last website visit |
| `days_since_last_purchase` | Days since last purchase |
| `num_past_purchases` | Historical purchase count |
| `sales_past_12m` | Total spend in past 12 months |
| `time_on_site_last_visit` | Minutes on site during last visit |
| `time_on_site_12m` | Cumulative site time over 12 months |

### Experimental Assignment & Exposure
| Variable | Description |
|---|---|
| `[channel]_T` | 1 = treatment group for that channel; 0 = holdout (e.g. `email_T`, `youtube_T`) |
| `[channel]_touchpoints` | Number of times customer was exposed to that channel during the study |

### Outcomes & Journey
| Variable | Description |
|---|---|
| `sales` | Purchase value during the 3-week study ($) |
| `touchpoint_sequence` | Ordered list of channels the customer interacted with |
| `first_touch` | First channel encountered during the study |
| `last_touch` | Channel immediately preceding conversion (or last touch if no purchase) |

> **Important design note:** For customers who converted, all marketing touches *after* the purchase are excluded. Only pre-conversion touches are recorded.

---

## Channel Costs (per touchpoint)

| Channel | Cost |
|---|---|
| Email | $0.12 per email sent |
| YouTube | $0.20 per completed 30-second view |
| Instagram | $0.10 per in-stream view (3+ seconds) |
| Google Search | $2.30 per click |
| Contextual Display | $0.02 per viewable impression (≥50% pixels, ≥1 second) |

---

## Key Analytical Questions

### Q1 — Attribution Without Incrementality
Apply last-touch, first-touch, and linear attribution to allocate sales across the 5 channels. Compare which channels gain or lose credit depending on the model. Identify the risks of using these models to drive budget decisions.

### Q2 — Experimental Lift (ITT)
For each channel, compare average sales between treatment and holdout groups:

> **ITT = Mean sales (treatment) − Mean sales (holdout)**

Multiply ITT by treatment group size to get **total incremental sales per channel**. Estimate **organic sales** (conversions that would have happened with all channels turned off) using holdout group behavior.

### Q3 — Regression-Based Incrementality
Run a regression of `sales` on all five treatment indicators simultaneously. This controls for overlap across channels and gives a cleaner multi-channel picture. Extend with demographic/behavioral controls and optionally test interaction terms (e.g., does email work differently for high-frequency buyers?).

### Q4 — ROI by Channel
```
ROI = Incremental Sales / Total Channel Cost
```
Compare ROI using experimental estimates vs. naive attribution models. Identify which channels are genuinely profitable vs. which appear profitable only under flawed attribution.

### Q5 — Was Simple Good Enough?
Was the divergence between naive attribution and incremental measurement large enough to matter for decisions? What are the limitations of the experimental approach itself (assumptions, external validity, 3-week window)?

---

## Key Concepts

**Incremental Sales vs. Attributed Sales**
Attribution asks *who touched the customer*. Incrementality asks *would the sale have happened without this channel?* A customer who Googles "Patagonia jacket" and clicks an ad may have bought anyway — the search ad gets attributed credit but generated zero lift.

**Holdout group = counterfactual**
By randomly excluding some customers from each channel, the holdout group reveals what would have happened without that channel — the true baseline for measuring lift.

**Organic conversions**
Naive attribution implicitly assumes zero organic conversions — every sale needs a channel to credit. In reality, some customers buy without any marketing touch. The experiment quantifies this directly.
