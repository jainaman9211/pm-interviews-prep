# Product Metrics Case Study — Zepto AI Smart Basket

## The Question

You are the PM for Zepto's new AI-powered feature — **"AI Smart Basket."**

Zepto is a 10-minute grocery delivery app. The AI Smart Basket feature works like this:

- Based on a user's past orders, household size, and consumption patterns — the AI **predicts what the user needs to reorder** before they even open the app
- It sends a notification: *"Hey, looks like you're running low on milk, eggs, and bread — want to reorder?"*
- The user can **accept the basket as-is, edit it, or dismiss it**
- Over time the AI learns from accepts, edits, and dismissals to get smarter

**Context:**
- Zepto's core business is **order frequency and GMV**
- Their biggest retention challenge is **users forgetting to reorder** and switching to BigBasket or Blinkit
- This feature is available to **all users** — not just premium

---

## Clarifying Questions to Ask

- What counts as a "successful" order — placed, delivered, or not returned?
- How do we attribute an order to the AI basket vs a user who would have ordered anyway?

> **Attribution decision:** Orders placed within the same day of receiving an AI Smart Basket notification are attributed to the feature. Reasoning — Zepto is primarily used for perishable items like milk and vegetables. If the AI predicted the item is running low today, the need is today. Same-day window captures genuine AI influence without over-attributing.

---

## North Star Metric

> **Number of repeat orders placed within the same day of an AI Smart Basket notification, attributed to the AI basket**

### Why this metric?

| Question | Answer |
|---|---|
| Why repeat orders specifically? | Zepto's core problem is users forgetting to reorder and churning to Blinkit. Repeat orders directly measures retention. |
| Why same-day attribution window? | Perishable goods have same-day urgency. If milk runs out today, the need is today — not tomorrow. |
| Why not GMV directly? | GMV is an output of repeat orders. North Star should capture the behaviour that drives GMV, not GMV itself. |
| Why not DAU or app opens? | Opens don't prove the AI added value. Orders attributed to AI basket prove the feature changed user behaviour. |

---

## L1 Metrics

| # | L1 Metric | Why it drives the North Star |
|---|---|---|
| L1.1 | AI Basket Creation Rate | No basket created = no notification = no order possible. Feature can't work without this. |
| L1.2 | AI Basket Notification Click Rate | No click = user never sees the basket = North Star stays zero. |
| L1.3 | AI Basket Acceptance Rate | No acceptance = user rejected AI's prediction = no order attributed to AI basket. |
| L1.4 | AI Basket Order Rate | Acceptance ≠ order. Users can accept but drop off at checkout. This captures the final conversion. |

---

## L2 Metrics

### L1.1 — AI Basket Creation Rate

| # | L2 Metric | What it tells you |
|---|---|---|
| L2.1 | Eligibility Rate | % of users with enough order history (min orders, min items, min frequency) for AI to make a prediction. Cold start problem. |
| L2.2 | Eligible to Basket Created Rate | Of eligible users, what % actually get a basket generated? AI model failure signal. |
| L2.3 | Basket Creation Confidence Score | Is the AI consistently confident enough to generate baskets for eligible users over time? Catches irregular generation. |

**Diagnostic logic:**
- L2.1 low → **data sparsity problem** — not enough users with sufficient order history
- L2.2 low → **model failure** — AI can't generate predictions even with enough data
- L2.3 low → **consistency problem** — AI generating baskets irregularly, users can't rely on it

> **Note:** Data sparsity threshold (min orders, frequency criteria) sits at L2 — not L1. L1 is about whether baskets are being created at scale. L2 is about why they aren't.

---

### L1.2 — AI Basket Notification Click Rate

| # | L2 Metric | What it tells you |
|---|---|---|
| L2.1 | Notification Eligibility Rate | % of users who have notifications enabled. Opt-out problem — feature invisible to these users. |
| L2.2 | Notification Delivery Rate | Of sent notifications, % that actually reached the device. Infrastructure, frequency cap, internet failures. |
| L2.3 | Notification Dismiss Rate | User saw it and actively rejected — **timing problem.** Wrong moment, user was busy. |
| L2.4 | Notification Click Rate | User saw it but ignored — **relevance problem.** Basket contents not compelling enough. |

**Why dismiss and click rate are separate metrics:**
- High dismiss rate → timing fix — send at a better moment (morning, evening, weekend)
- Low click rate (high ignore) → relevance fix — AI recommended wrong items, notification copy not compelling

---

### L1.3 — AI Basket Acceptance Rate

| # | L2 Metric | What it tells you |
|---|---|---|
| L2.1 | Accepted with Minimal Changes (<20% items changed) | AI nailed it — basket closely matched user's actual needs |
| L2.2 | Accepted with Moderate Changes (20-50% items changed) | AI directionally right but not precise — needs better personalisation |
| L2.3 | Rejected or >50% Items Deleted | AI got it badly wrong — irrelevant recommendations or wrong quantities |

**Why the three-tier split matters:**
- L2.1 high → AI is performing well
- L2.2 high → AI is close but needs tuning — personalisation improvement opportunity
- L2.3 high → fundamental AI failure — wrong items, wrong user context

---

### L1.4 — AI Basket Order Rate

| # | L2 Metric | What it tells you |
|---|---|---|
| L2.1 | Basket to Order Conversion Rate | Of users who accepted the basket, % who actually placed the order |
| L2.2 | Cart Abandonment Rate | Where in checkout did users drop off? Price shock, payment failure, delivery slot unavailable |
| L2.3 | Order Frequency & GMV Lift over 90 days | Is the feature actually increasing repeat orders and spend over time? Core business impact metric. |

**Diagnostic logic:**
- L2.1 low → **checkout friction** — users accepting but not completing
- L2.2 high → **specific drop-off point** — price surprise, payment issue, slot unavailable
- L2.3 flat → **feature not solving the core problem** — no long term frequency or GMV lift

---

## AI Eval Metrics

### Three Failure Modes

| # | Failure Mode | What it means |
|---|---|---|
| 1 | **Relevance Failure** | AI recommended wrong items — not matching user's actual needs |
| 2 | **Timing & Frequency Failure** | AI notified at wrong time or too frequently — right items, wrong moment |
| 3 | **Personalisation Failure** | AI gave generic basket ignoring individual consumption patterns — treats all users the same |

---

### Offline Evals — Backtesting Framework

**Method:** Take 6 months of historical order data per user. Run AI predictions against this data. LLM Judge scores predicted basket vs what user actually ordered.

| Failure Mode | Judge Scoring Dimension | How Scored |
|---|---|---|
| **Relevance** | Item Prediction Accuracy | % match between predicted items and actually ordered items |
| **Timing** | Frequency Prediction Accuracy | Predicted reorder timing vs actual reorder timing — days variance |
| **Personalisation** | Price Accuracy | Predicted basket value vs actual basket value — % variance per user segment |

**Ground truth source:** User's historical order data on Zepto — minimum 6 months of order history.

**Eval setup:**
- LLM as User — simulate diverse user profiles at scale (family, single, health-conscious, budget-sensitive)
- LLM as Judge — scores AI basket output against above dimensions
- Human in the Loop — human raters calibrate LLM judge scores on edge cases

---

### Online Evals — Production Signals

| Failure Mode | Online Signal | What it tells you |
|---|---|---|
| **Relevance** | >50% Cart Deletion Rate + Cart Abandonment Rate | AI recommended wrong items — user had to heavily edit or abandon |
| **Timing & Frequency** | Notification Dismiss Rate | AI notified at wrong moment — user actively rejected the notification |
| **Personalisation** | Flat Order Frequency & GMV over 90 days | AI not learning from user behaviour — generic baskets, no improvement over time |

**Key insight:** L2 product metrics and online AI eval metrics are the same data viewed through different lenses. L2 tells you *what the user did*. Online evals tell you *why the AI failed*.

---

## AI Harm Metrics

### Three Harm Scenarios

| # | Harm Type | Scenario | Real World Impact |
|---|---|---|---|
| 1 | **Dietary & Cultural Harm** | Veg user gets non-veg items recommended in AI basket | Religious and cultural violation — severe trust damage, immediate churn |
| 2 | **Health Harm** | Health-conscious user gets unhealthy products recommended | User who orders organic/low-sugar consistently gets chips and soft drinks | Undermines health goals, erodes trust in AI |
| 3 | **Financial Harm** | AI inflates basket with indulgent or unnecessary items | User's normal ₹500 basket becomes ₹900 through AI additions | Budget harm — users on tight grocery budgets over-spend |

---

### Harm Metrics

| Harm Type | Metric | How Measured |
|---|---|---|
| **Dietary & Cultural** | % Contradictory Products Recommended | % of AI-recommended items that contradict user's established dietary pattern (e.g. non-veg items for user with zero non-veg order history) |
| **Health** | % Items Contradicting Health Pattern | % of recommended items that contradict user's established healthy purchase pattern — flagged when unhealthy items recommended to consistently health-conscious users |
| **Financial** | % Cart Price Increase vs Historical Average | % variance between AI basket value and user's historical average basket value — alert when AI basket exceeds historical average by >30% |

---

## Key Frameworks to Remember

### North Star thinking for transactional AI features
- North Star should capture **behaviour change** not just activity
- For retention-focused features — North Star should directly measure the **retention problem being solved**
- Always define **attribution clearly** — what counts as AI-influenced vs organic?

### L1 thinking
- Each L1 is a **gate** — if any gate fails, North Star fails
- For notification-driven features — always include a **delivery layer L1** — most PMs skip it
- Think funnel: Creation → Delivery → Acceptance → Conversion

### L2 thinking
- For acceptance metrics — always use **three tiers** (full accept, partial accept, reject) — binary metrics lose signal
- For notification metrics — **dismiss vs ignore are different signals** — different diagnosis, different fix
- Always include a **long-term impact L2** (90-day frequency/GMV lift) — proves feature solves the core business problem

### Offline Eval thinking
- For prediction features — **backtesting against historical data** is your primary offline eval method
- Judge dimensions = what a human expert would manually check in the AI output
- For grocery AI — item accuracy, timing accuracy, price accuracy are the three natural dimensions

### AI Harm thinking for grocery/consumer apps
- **Dietary and cultural harm** is severe in India — veg/non-veg is a religious and cultural boundary, not just a preference
- **Health harm** — AI should never contradict established user health patterns
- **Financial harm** — always compare AI basket value against user's historical spend baseline

---

*Case built during Senior PM interview prep coaching session*
*Product: Zepto AI Smart Basket*
*Format: Product Metrics — North Star → L1 → L2 → AI Evals → AI Harm*
*Difficulty: Advanced — minimal coaching nudges, mostly independent*
