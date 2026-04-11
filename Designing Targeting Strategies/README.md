# Artea: Designing Targeting Strategies

**Source:** Harvard Business School (9-521-021) — Ascarza & Israeli, 2021  
*(Fictional company and characters)*

---

## Background

Artea is an online retailer selling handmade clothing and accessories. Despite strong engagement metrics, **87% of website visitors never made a purchase**. CEO Alex Campbel faced a core question: should Artea send discount coupons to nudge non-buyers, and if so, to whom?

Key tension: heavy discounting can "train" customers to only buy on sale, destroying margins and brand equity. Campbel's solution — target coupons selectively, starting with **recent website visitors who hadn't yet transacted** (warm leads still in the consideration phase).

---

## The A/B Test

**Population:** ~5,000 users who visited the website in the past 2 months but had not made a purchase.

| Group | Size | Treatment |
|---|---|---|
| Treatment | ~2,500 | Received a 20% discount coupon (non-transferable, valid 1 month) |
| Control | ~2,500 | No coupon |

Assignment was random. Outcomes (transactions and revenue) were tracked for one month after the coupon was sent.

---

## Datasets

### Tab 1: `AB_Test` (5,000 users — experiment participants)

| Variable | Description |
|---|---|
| `id` | Unique customer ID |
| `trans_after` | Number of transactions after the experiment |
| `revenue_after` | Total revenue after the experiment (USD) |
| `test_coupon` | 1 = received coupon; 0 = control |
| `channel_acq` | Acquisition channel (1=Google, 2=Facebook, 3=Instagram, 4=Referral, 5=Other) |
| `num_past_purch` | Number of prior purchases |
| `spent_last_purchase` | Amount spent on most recent purchase (USD) |
| `weeks_since_visit` | Weeks since last website visit |
| `browsing_minutes` | Time spent on site during last visit (minutes) |
| `shopping_cart` | 1 = added item to cart but did not purchase during last visit |

### Tab 2: `Next_Campaign` (6,000 users — targeting candidates)

Same behavioral/demographic variables as above, **excluding** `trans_after`, `revenue_after`, and `test_coupon` (outcomes not yet known — these are the users to decide whether to target).

---

## Key Analytical Questions

### 1. Did the coupon campaign work?
Compare `trans_after` and `revenue_after` between treatment and control groups. Use a t-test to assess statistical significance. Estimate the **lift in conversions and revenue** caused by the coupon.

### 2. Should Artea keep sending coupons?
Consider both the revenue lift *and* the cost of the coupon (20% discount on purchases that may not have happened otherwise). The correct comparison:

> **Net lift = Incremental revenue from coupon users − Revenue given away in discounts**

Some customers who received the coupon would have bought anyway — the discount on those customers is pure margin loss with no incremental benefit.

### 3. Who should receive a coupon in the next campaign?
Using the A/B test data, build a **predictive model** to identify which of the 6,000 new users in `Next_Campaign` are most likely to respond to a coupon. Candidate predictors: `channel_acq`, `num_past_purch`, `spent_last_purchase`, `weeks_since_visit`, `browsing_minutes`, `shopping_cart`.

> **Key targeting insight:** The goal isn't to target customers most likely to buy — it's to target customers whose *purchase probability changes most* because of the coupon (i.e., those with the highest **uplift**). High-propensity buyers will purchase regardless; giving them a coupon wastes margin.

### 4. What proportion of the 6,000 users should be targeted?
There's a trade-off: targeting more users increases potential revenue lift but also increases discount costs. The optimal targeting threshold depends on the incremental revenue per coupon user vs. the cost of the discount.

---

## Key Concepts

**Uplift vs. Propensity**
- *Propensity to buy* = likelihood of purchasing regardless of intervention
- *Uplift* = change in purchase probability *caused by* the coupon
- Good targeting maximizes uplift, not propensity. Sending coupons to sure-buyers destroys margin without adding sales.

**Four customer segments (classic uplift framing)**

| Segment | Without coupon | With coupon | Action |
|---|---|---|---|
| **Persuadables** | Won't buy | Will buy | ✅ Target — pure upside |
| **Sure things** | Will buy | Will buy | ❌ Don't target — wasted discount |
| **Lost causes** | Won't buy | Won't buy | ❌ Don't target — no effect |
| **Do-not-disturb** | Will buy | Won't buy | ❌ Avoid — coupon actively hurts |

**Coupon cannibalization risk**
Discounts given to customers who would have paid full price reduce margins without generating incremental revenue. The experiment's control group reveals the baseline purchase rate, making it possible to quantify this cannibalization.
