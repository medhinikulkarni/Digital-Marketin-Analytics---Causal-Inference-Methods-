
# Paid Search Advertising Effectiveness at eBay

**Source:** Foster School of Business, University of Washington — Prof. Amin Sayedi, 2025  
**Inspired by:** Blake, Nosko & Tadelis, *Econometrica* 83(1), 2015

---

## Background

eBay had long devoted a large share of its marketing budget to **paid search advertising**, justified by strong metrics: high click-through rates, conversions, and return on ad spend (ROAS). But these metrics relied on **last-click attribution** — crediting the final ad touchpoint before a sale, even if the user would have converted anyway via organic results.

A pivotal accident exposed the flaw. After a dispute with Microsoft, eBay stopped bidding on all branded keywords on Bing. The expected traffic collapse never came — **organic clicks absorbed ~99.5% of the lost paid traffic**. If pulling branded ads had no measurable impact, were search ads actually driving incremental sales at all?

This prompted senior manager Lakshmi Srinivasan to design a rigorous causal test — this time on Google, eBay's primary search channel.

---

## The Challenge

Google Search doesn't support user-level RCTs. Advertisers can't target or exclude individual users by ID, making traditional A/B testing impossible. Lakshmi's solution: **geo-experiments**, randomizing at the level of geographic markets instead of individual users.

---

## Experimental Design

- **Unit of randomization:** 210 US Designated Market Areas (DMAs), reduced to 200 after data pipeline issues
- **Treatment:** Paid search ads (branded + generic) turned off in selected DMAs
- **Control:** DMAs continue receiving normal ad spend
- **Timing:** Q2 2024 (chosen to avoid holiday season volatility)

| Phase | Period | All DMAs |
|---|---|---|
| **Pre-treatment** | First 45 days | All DMAs receive ads normally |
| **Post-treatment** | Remaining days | Treatment DMAs: ads paused; Control DMAs: ads continue |

Pre-treatment data enables difference-in-differences estimation by establishing a baseline trend for each DMA.

---

## Dataset

Unit of observation: **DMA × day** (panel data)

| Variable | Description |
|---|---|
| `DMA` | Designated Market Area name |
| `Code` | Unique DMA identifier |
| `Date` | Calendar date (Q2 2024) |
| `Population` | DMA population (market size control) |
| `MedianHHIncome` | Median household income |
| `Broadband` | % households with high-speed internet |
| `Urbanization` | Urbanization score |
| `eCommIndex` | eBay's internal e-commerce propensity index |
| `MedianAge` | Median resident age |
| `CollegeDeg` | % adults with college degree |
| `CostIndex` | Cost-of-living index (100 = national avg) |
| `Treatment` | 1 = ads turned off during Post period |
| `Post` | 1 = post-treatment period; 0 = pre-treatment |
| `DayIndex` | Sequential day counter from April 1 |
| `AdSpend` | Daily paid search spend (0 for treatment DMAs post) |
| `PaidClicks` | Clicks from paid search ads |
| `OrganicClicks` | Clicks from organic (unpaid) search |
| `TotalClicks` | PaidClicks + OrganicClicks |
| `SalesAds` | Sales attributed to paid search traffic |
| `TotalSales` | All sales regardless of traffic source |

---

## Key Analytical Questions

### 1. Naive ROI
Using pre-treatment data only: `ROI = SalesAds / AdSpend`. This overstates true ROI because attributed sales include purchases that would have happened organically anyway (the Bing incident demonstrated exactly this).

### 2. Simple Group Comparison
Compare average daily `TotalSales` between treatment and control in pre- and post-periods. Pre-period differences reveal baseline imbalances; post-period differences alone can't be interpreted causally without accounting for those baselines.

### 3–4. Difference-in-Differences (DiD)

> **DiD = (Treatment post − Treatment pre) − (Control post − Control pre)**

Progressive model specifications:
- **Simple OLS:** Basic DiD with `Treatment × Post` interaction
- **+ Covariates:** Add market-level controls (income, urbanization, eCommIndex)
- **+ DMA Fixed Effects:** Absorb all time-invariant market differences (size, demographics)
- **+ Day Fixed Effects:** Absorb common daily shocks (weekends, holidays, platform events)
- **Fully specified:** Both DMA and day fixed effects — most rigorous estimate

### 5. Causal ROI
Apply DiD to `AdSpend` as well to estimate counterfactual spend in treatment DMAs (what would have been spent if ads hadn't been paused). Then:

```
Causal ROI = Incremental Sales (from DiD) / Counterfactual AdSpend (from DiD)
```

Compare to naive ROI to quantify how much attribution-based measurement overstates true returns.

### 6. Synthetic Control (Philadelphia DMA)
For a single treated market, construct a **weighted combination of control DMAs** that best matches Philadelphia's pre-treatment sales trend. The post-treatment gap between actual and synthetic Philadelphia estimates the causal impact for that specific market.

---

## Key Concepts

**Branded vs. Generic Keywords**
- *Branded* (e.g., "eBay shoes"): user already intends to visit eBay — ads likely just redirect organic traffic, minimal true lift
- *Generic* (e.g., "running shoes"): user is undecided — ads more likely to be genuinely incremental, but cost 5–10× more per click

**Last-Click Attribution vs. Causal Lift**
Attribution asks: *which ad got credit?* Causal lift asks: *would the sale have happened without the ad?* These can diverge dramatically, especially for high-awareness brands.

**Parallel Trends Assumption**
DiD is valid only if treatment and control DMAs would have followed the same sales trajectory absent the intervention. The pre-treatment period is used to verify this holds.

**Geo-experiment Trade-offs**
- ✅ Works when user-level randomization is impossible
- ⚠️ Far fewer units (DMAs) than users → lower statistical power
- ⚠️ Local market shocks can confound results
- ✅ Mitigated by fixed effects and pre-treatment baselines
