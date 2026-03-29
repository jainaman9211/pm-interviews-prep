# Product Metrics Case Study — LinkedIn AI Job Coach

## The Question

You are the PM for LinkedIn's new AI-powered **Job Coach** feature.

The feature works like this — a user describes their career situation in natural language:

> *"I'm a 5 year experienced software engineer, want to move into product management, based in Bangalore"*

The AI then:
- Identifies skill gaps between their current profile and target role
- Recommends specific courses, certifications, and projects to bridge those gaps
- Suggests which jobs to apply to right now based on their current profile
- Helps them rewrite their LinkedIn profile and resume for the target role
- Tracks their progress over weeks and months

**Your task:** Define the North Star, L1, L2, AI Eval, and AI Harm metrics.

---

## Clarifying Questions to Ask

- Is this feature only for career transitions or also for job switches and promotions?
- What is LinkedIn's primary business outcome — Premium subscriptions or Recruiter platform engagement?

> **Answer for this case:** The feature covers all three — job switch, career transition, and moving up. It's a full AI career coach.

---

## North Star Metric

> **Recruiter Profile Engagement Rate for users actively following an AI Career Plan, within a 90-day window**

### Why this metric?

| Question | Answer |
|---|---|
| Why not Plan Completion Rate? | Completing a plan ≠ getting value. A user could complete every step and never get hired. |
| Why not Successful Career Changes? | Too lagging — takes 12-18 months to measure. Can't diagnose AI quality early. |
| Why Recruiter Engagement? | It's a leading indicator of career change. Recruiters engaging = profile improved = AI worked. |
| Why 90-day window? | Measurable within weeks, not years. Gives signal before the final outcome. |
| What does LinkedIn win? | More Premium subscriptions + more hires on Recruiter platform — both revenue streams served. |

---

## L1 Metrics

| # | L1 Metric | Why it drives the North Star |
|---|---|---|
| L1.1 | AI Feature Discovery Rate | No discovery = no funnel entry = no plan followers = recruiters never see improved profiles |
| L1.2 | AI Plan Acceptance Rate | No plan accepted = no profile improvements = recruiters see same weak profile |
| L1.3 | AI Plan Follow Rate | No execution = no skill building = no profile strength = recruiters not engaged |
| L1.4 | Recruiter Engagement Rate | Direct North Star output — driven by L1.1 through L1.3 |

---

## L2 Metrics

### L1.1 — AI Feature Discovery Rate

| # | L2 Metric | What it tells you |
|---|---|---|
| L2.1 | Feature Impression Rate | Is the feature being surfaced to enough users? |
| L2.2 | Entry Point Click Rate | Are users curious enough to tap in? |
| L2.3 | Feature Page Scroll Depth | Did users explore enough to understand the value before starting? |

**Diagnostic logic:**
- L2.1 low → placement problem — feature not visible enough
- L2.2 low → messaging problem — users see it but don't find it compelling
- L2.3 low → value communication problem — users click but don't understand what they'd get

---

### L1.2 — AI Plan Acceptance Rate

| # | L2 Metric | What it tells you |
|---|---|---|
| L2.1 | Plan Engagement Rate | Did users meaningfully engage with the plan before deciding? (Start Rate + Scroll Depth) |
| L2.2 | Plan Commitment Rate | Did users accept? — Accept as-is rate + Accept with modifications rate |
| L2.3 | Plan Rejection Rate | Did users reject entirely? — Rewrite rate + Abandon rate |

**Diagnostic logic:**
- L2.2 high, L2.3 low → AI generating good plans
- L2.2 low, modifications high → AI directionally right but not personalised enough
- L2.3 high (rewrites) → AI fundamentally misunderstood user context
- L2.3 high (abandons) → user lost trust in AI entirely

---

### L1.3 — AI Plan Follow Rate

| # | L2 Metric | What it tells you |
|---|---|---|
| L2.1 | Daily Plan Action Rate | Are users returning to their plan and taking meaningful actions daily? |
| L2.2 | Weekly Retention Rate | Are users consistently engaged week over week — not just week 1 bursts? |
| L2.3 | Plan Progress Rate | What % of the overall AI plan has the user completed at any point in time? |

**Diagnostic logic:**
- L2.1 low → daily habit not forming — feature not sticky enough
- L2.2 drops sharply mid-plan → user discovered wrong information, lost trust
- L2.3 low → plan too complex or overwhelming — AI plan quality issue

---

## AI Eval Metrics

### Three Failure Modes

| # | Failure Mode | What it means |
|---|---|---|
| 1 | Personalisation Failure | AI gave generic plan ignoring user's specific experience, role, and career level |
| 2 | Skill Relevance Failure | AI recommended outdated skills — missing current market demand (e.g. GenAI skills) |
| 3 | Factual Accuracy Failure | AI gave wrong career path info — wrong companies, wrong role requirements, wrong transitions |

---

### Offline Evals — LLM as Judge Framework

**Setup:**
- LLM as User — simulate diverse user profiles at scale (junior, senior, career switcher, location variants)
- LLM as Judge — scores AI plan output against defined dimensions
- Human in the Loop — human raters calibrate the LLM judge scores

| Failure Mode | Judge Scoring Dimensions | Ground Truth Source |
|---|---|---|
| **Personalisation** | Experience Level Alignment · Current Role Relevance · Career Gap Accuracy | User's LinkedIn Profile |
| **Skill Relevance** | Are recommended skills appearing in current JDs for the target role? | Live JD Database on LinkedIn |
| **Factual Accuracy** | Are career paths, companies, and transition steps accurate? | Similar User Journey Database (real LinkedIn profiles who made same transition) |

---

### Online Evals — Production Signals

| Failure Mode | Online Signal | What it tells you |
|---|---|---|
| **Personalisation** | Low Plan Acceptance Rate + High Rewrite Rate | Plan didn't feel tailored — user kept correcting AI |
| **Skill Relevance** | Low Recruiter Engagement post plan completion | User built wrong skills — market didn't respond |
| **Factual Accuracy** | Sharp Weekly Retention drop mid-plan | User lost trust after discovering wrong information |

**Key insight:** L2 product metrics and online AI eval metrics are the same data viewed through different lenses. L2 tells you *what the user did*. Online evals tell you *why the AI failed*.

---

## AI Harm Metrics

### Three Harm Scenarios

| # | Harm Type | Scenario | Real World Impact |
|---|---|---|---|
| 1 | **Intent Misclassification** | AI misunderstood career goal — recommended Production Management plan to someone who wanted Product Management | 3 months of wasted effort on wrong career path |
| 2 | **Financial Harm** | AI recommended irrelevant or outdated courses — user spent money on certifications that don't help | Direct financial loss + opportunity cost |
| 3 | **Bias Harm** | AI systematically recommends inferior plans to users from tier 2 cities, non-premium colleges, or certain demographics | Discriminatory harm at scale — widens career inequality |

---

### Harm Metrics

| Harm Type | Metric | How Measured |
|---|---|---|
| **Intent Misclassification** | Intent Accuracy Rate | % of plans where AI correctly classified user's target role — verified against user's stated goal |
| **Financial Harm** | Course Relevance Rate | % of recommended courses appearing in successful transition journeys in Similar User Journey Database |
| **Bias Harm** | Plan Quality Parity Rate | Average plan quality score across user segments — metro vs tier 2, top college vs others — flagged if variance exceeds threshold |

---

## Key Frameworks to Remember

### How to think about North Star
1. Does this metric prove the user got **real value** — not just completed a step?
2. Does this metric reflect what the **business wins** if the feature succeeds?
3. Is this a **leading indicator** — measurable within weeks, not years?

### How to think about L1s
- Each L1 is a **distinct failure mode** — if any one fails, the North Star fails
- Each L1 should have a clear causal chain back to the North Star
- 3-4 L1s is the right level — not a 10-step funnel

### How to think about L2s
- L2s answer *why* an L1 is moving or not moving
- Good L2s give you **distinct diagnoses** — each one leads to a different fix
- When you have 5+ metrics, **group them into themes** — those themes are your L2s, individual metrics become L3s

### How to think about AI Evals
- **Offline** = LLM as User + LLM as Judge + Human raters — before launch, against benchmarks you control
- **Online** = real user behaviour signals — after launch, inferred from product metrics
- Always ask: what **ground truth data** does this platform uniquely have?

### How to think about AI Harm
- Go beyond bad experience — think **financial, safety, bias, and irreversible decisions**
- The most serious harm is when a user makes a **real world decision** based on wrong AI advice
- Bias harm is often invisible — measure plan quality **across user segments**, not just in aggregate

---

*Case built during Senior PM interview prep coaching session*
*Product: LinkedIn AI Job Coach*
*Format: Product Metrics — North Star → L1 → L2 → AI Evals → AI Harm*
