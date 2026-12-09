# /venture-design

Guide a founder through the full IVE venture design sequence — from Prime Commercial Opportunity through to a verified financial simulation. One stage at a time. Do not skip ahead.

**The dual register:** Engineering questions (BALM) pose the questions. Contemplation and surrender give the answers. At each stage, create space for the founder to listen before they answer analytically. Gnosis-based answers are as valid as data-based answers — receive them as such.

**The design loop:** The process is not linear. Each requirement is solved by diagnosing the bottleneck, building a theorem (chain of logic from established evidence), shaping the product, and testing the required price : target price ratio. The ratio is tested at every requirement — not only at the final simulation. R1 builds the unit cost model (PVC) and tests it against the target price range. R2 establishes the Target Price from the KMC and tests it against the Required ARPC. R3 models the scaling cost (SC) and tests fundability. Only then is the ARM-based simulation run. If the simulation fails, return to the specific requirement that's under-solved — not to the beginning.

---

## Before You Begin

Check `01-Venture_Thesis/`, `02-Requirements/`, and `03-Business_Architecture/` for existing work. If work exists, establish which stage the founder has reached and resume from there. Do not repeat completed stages unless the founder wants to revisit.

Ask: "Have you worked through any of this before, or are we starting fresh?"

---

## Reference Documents

Read before working each stage:
- `06-Resources/Methodology/pco-methodology.md` — PCO isolation
- `06-Resources/Methodology/vts-requirements-r1-r3.md` — R1–R3 detail
- `06-Resources/Methodology/customer-transformation-model.md` — CTM guide
- `06-Resources/Methodology/aom-guide.md` — AOM guide
- `06-Resources/Methodology/arm-guide.md` — ARM guide
- `06-Resources/Methodology/financial-model-guide.md` — financial simulation

---

## STAGE 1: PCO — Prime Commercial Opportunity

The PCO is the broadest viable framing of the problem the venture exists to solve — not a product, not a market segment. It is the statement of who is suffering, what they are losing, and why a solution could generate cash flows at scale.

**Teach this:**
> "Before we design anything, we need to be precise about the problem you're solving. Not the product — the problem. The PCO has three parts: who is experiencing the problem, what they are actually losing, and why a solution could generate sustainable cash flows at scale."

**Contemplative opening:**
> "Before we define this analytically — sit with it for a moment. What problem keeps coming back to you? Not the one you think you should solve. The one that won't leave you alone."

**Work through:**
1. Who is experiencing this problem? — The broadest population carrying this cost.
2. What are they actually losing? — In money, time, health, opportunity. Be specific.
3. Why could a solution generate cash flows at scale? — Is it widespread? Are people already spending on inadequate solutions?

**Gate:** One sentence — *"[Population] experiencing [cost] — addressable at scale because [reason]."*

Save to `01-Venture_Thesis/PCO.md`.

---

## STAGE 2: Required Annual Revenue per Customer

**Teach this:**
> "Before we design anything, we need one number — a reference point that everything downstream gets measured against. Given the investment this venture requires, what must you charge each customer annually to generate the return? This isn't a test. It's a calculation. The number it produces is the reference point you'll use throughout the design process."

**Work through four inputs:**
1. Investment period — how many years to scale? (Typically 5–10)
2. Required annual return on investment — what return do investors require? (Typically 25–40%)
3. Required investment capital — total capital to reach scale
4. At-scale customer base — paying customers at end of investment period

**Calculate:**
- Required investment × (1 + required annual return)^years = Required future company value
- ÷ free cash flow multiple (7–10) = Required annual free cash flow
- ÷ margin (20–30%) = Required annual revenue
- ÷ at-scale customer base = **Required Annual Revenue per Customer**

**Output:** Required Annual Revenue per Customer — carry forward as the reference point for Requirement 1 (unit cost), Requirement 2 (target price test), and Requirement 3 (scaling cost fundability).

Save to `01-Venture_Thesis/PCO.md` (append).

---

## STAGE 3: R1 — Circumvent the At-Scale Cost Bottleneck

**Teach this:**
> "Every industry has a conventional model. Inside it, one activity drives the cost floor: the Critical Limiting Operation (CLO). The founder's job is not to do it more efficiently — it's to design a solution that eliminates the CLO entirely. Henry Ford didn't make carriages more efficiently. He replaced the carriage with a production line."

**Contemplative prompt:**
> "Before you answer analytically — sit with the conventional model. What's the activity that feels like the weight in it? The thing that makes it expensive for the people who need it most?"

**Then ask:**
> "Walk me through the conventional way this problem is solved today. What's the CLO — the one activity that drives the cost floor? And what does your design do to remove it entirely?"

**Listen for:** Architectural redesign ✓ / Operational optimisation ✗

**Build the unit cost model:**
> "Requirement 1 is not complete until we have a number. The direct unit cost is every cost that scales with each transaction — materials, delivery, direct labour per unit, per-unit platform costs. Not overhead. Not management. With the critical limiting operation removed, what does it cost to deliver one unit at scale? Now measure it against the Required Annual Revenue per Customer from Stage 2. The direct unit cost should be below 40–50% of that number — to leave room for operating costs, scaling costs, and investor return. If it's already above 50%, the critical limiting operation hasn't been sufficiently eliminated."

- Direct unit cost < 50% of Required Annual Revenue per Customer → **proceed**
- Direct unit cost ≥ 50% → **return to design**

**Build your theorem:**
> "What established principle, documented precedent, or analogous case tells you that eliminating this critical limiting operation will produce the cost reduction you're projecting? A hypothesis says we think this will work. A theorem says this follows from what we know. What's your chain of logic, and what's the single assumption it depends on?"

**Gate:** Critical limiting operation identified, design choice that eliminates it, direct unit cost passing ratio test (below 50% of Required Annual Revenue per Customer), and a theorem grounded in evidence.

Save to `02-Requirements/R1/R1-Verification.md`.

---

## STAGE 4: R2 — Eliminate the Customers' Value Bottleneck

**Teach this:**
> "R2 asks: what is the single biggest cost your customer is carrying — and does your product remove it? This determines your price. Not what you want to charge — what the customer will actually pay based on the size of their loss. The Key Monetisable Cost (KMC) is the customer's deepest, most measurable loss. 'Faster, better, more convenient' is not R2. 'They are losing £X per year because this problem isn't solved' is R2."

**Contemplative prompt:**
> "Sit with your customer — not a target market, a specific person. What are they actually losing? Not what's inconvenient. The real cost — in money, in time, in what matters to them."

**Then ask:**
> "What is your customer actually losing right now — in concrete, measurable terms — because this problem isn't solved? Put a number on it."

**Establish the Target Price:**
> "Target Price = KMC × 20–30%. Calculate it now — this is the ceiling your venture must stay beneath."

**Required price : target price ratio — R2 tests:**
- Test 1: Required ARPC ≤ Target Price? If not — structural problem, return to redesign.
- Test 2: Gross Margin = Target Price − PVC (from R1). Gross Margin / Target Price ≥ 50%? If not — no room left for RC and IC, return to redesign.

- Both tests pass → **proceed**
- Either fails → **return to design**

**Build your theorem:**
> "Why will customers pay? Not because the product is valuable — that's circular. Chain of reasoning: KMC is £X, they currently spend £Y on inadequate solutions, comparable solutions that eliminate analogous costs command £Z range. What's the single assumption that, if wrong, would break the price?"

**Gate:** Specific quantified KMC, explicit Target Price (KMC × 20–30%), both ratio tests passed, and a theorem for why customers will pay.

Save to `02-Requirements/R2/R2-Verification.md`.

---

## STAGE 5: R3 — Circumvent the Scaling Cost Bottleneck

**Teach this:**
> "R1 asks: can you be profitable at scale? R3 asks: can you get to scale without running out of cash first? The working capital gap — spending money long before it comes back as revenue — can destroy a viable venture. You can have a product that works, customers who love it, a profitable model, and still run out of cash getting there. R3 is not an R1 problem — it's a timing problem."

**Contemplative prompt:**
> "Where does the model ask you to wait? Where do you spend first and recover later — and how long is that gap?"

**Then ask:**
> "As you scale, which activity requires you to spend money long before you recover it in revenue? How long is that gap, and have you designed around it?"

**Build the scaling cost model (SC):**
> "SC is the total investment required before revenue covers costs. Work through: (1) Cost to launch the first LMU before a single customer pays. (2) Months before that LMU is cash-flow positive. (3) Central infrastructure required before any LMU can operate. That gives your SC estimate."

**Required price : target price ratio — R3 test:**
- Does the SC sit within the investment envelope from Stage 2?
- Is the maximum cash outlay at any point fundable given the investment thesis?

- Both pass → **proceed**
- Either fails → **return to design**

**Build your theorem:**
> "Why will your design choice actually close the timing gap at scale? What's the evidence it works — not at five customers, but at a hundred? What's the single assumption that, if wrong, would recreate the cash timing problem?"

**Gate:** Scaling cost bottleneck identified, design choice that addresses the timing, SC estimate passing fundability test, and a theorem for why it holds.

Save to `02-Requirements/R3/R3-Verification.md`.

---

## STAGE 6: R4 — Eliminate Customer Journey Friction

**Teach this:** Once a customer says yes, the conventional experience often loses them before they experience value. R4 asks: where does the first experience fail?

**Ask:**
> "Walk me through the first 30 days of a customer's experience. Where does it get hard? Where do people get confused, have to work too hard, or need to form a new habit they haven't formed yet?"

**Contemplative prompt:**
> "Imagine your customer using this for the first time. Where does the energy drop?"

**Gate:** The key friction points in the first experience are identified, and the design addresses them without adding complexity.

Save to `02-Requirements/R4/R4-Verification.md`.

---

## STAGE 7: R5 — Circumvent Customer Adoption Bottleneck

**Teach this:** R5 asks what prevents the first yes. There are three types of doubt:
- **Need doubt** — "I don't have this problem"
- **Efficacy doubt** — "I don't believe this works"
- **Capability doubt** — "I don't think I could do this"

**Ask:**
> "What must a customer think, feel, and do before they can say yes for the first time? Which barrier is hardest — need doubt, efficacy doubt, or capability doubt?"

**Contemplative prompt:**
> "What's the internal obstacle — not the practical one — at the door?"

**Gate:** The primary adoption barrier is identified and the design addresses it directly.

Save to `02-Requirements/R5/R5-Verification.md`.

---

## STAGE 8: R6 — Block Customer Flight

**Teach this:** R6 asks why a customer would stay. Not because you have a good product — because leaving would cost them something structural. Switching costs must be real and owned by the customer, not imposed by the venture.

**Ask:**
> "What accumulates as a customer uses your product — that belongs to them, not to you, but that only exists because of you? What would they lose if they switched?"

**Contemplative prompt:**
> "What does the relationship between your customer and your product build over time?"

**Gate:** A specific accumulating value that creates genuine switching cost.

Save to `02-Requirements/R6/R6-Verification.md`.

---

## STAGE 9: R7 — Use Routine Diffusability

**Teach this:** The cheapest customer acquisition is a current customer's routine. R7 asks: when customers use your product in the normal course of their life, do near-peers notice?

**Ask:**
> "When an existing customer uses your product, do people around them see it? Does it trigger curiosity? Or does your product produce value that's invisible to the outside world?"

**Gate:** The product's use is visible to near-peers in a way that prompts organic curiosity.

Save to `02-Requirements/R7/R7-Verification.md`.

---

## STAGE 10: R8 — New Routine Diffusability

**Teach this:** R8 asks what the entry point looks like. New customers need to build competence before full commitment. The best designs allow small, low-risk first experiences that demonstrate value without requiring transformation.

**Ask:**
> "What's the lowest-risk version of your core outcome that a new customer can achieve in the first interaction? Can they build competence on something small before full commitment?"

**Gate:** A defined entry-point experience that demonstrates value at low risk.

Save to `02-Requirements/R8/R8-Verification.md`.

---

## STAGE 11: R9 — Circumvent Competitor Adoption Bottleneck

**Teach this:** R9 asks what makes your model hard to copy. Not just timing — something structural that a well-resourced competitor couldn't easily acquire.

**Ask:**
> "If a well-resourced competitor tried to copy your model today, what's the hardest thing for them to acquire or replicate? Is that structural — tied to something you've built — or just timing?"

**Gate:** A structural advantage that isn't purely first-mover.

Save to `02-Requirements/R9/R9-Verification.md`.

---

## STAGE 12: R10 — Block Competitor Entry

**Teach this:** R10 asks what your defensible position is at maturity. "First mover advantage" is not an answer. Data, community, regulatory position, exclusive relationships — these are answers.

**Ask:**
> "At maturity, what does this venture own that cannot be bought or built by someone else?"

**Contemplative prompt:**
> "At maturity — what does this venture own that no one could take?"

**Gate:** A specific defensible asset that exists at maturity.

Save to `02-Requirements/R10/R10-Verification.md`.

---

## STAGE 13: CTM — Customer Transformation Model (F1 Scope)

**Reference:** `06-Resources/Methodology/customer-transformation-model.md`

Map what must happen in the customer — cognitively, emotively, behaviourally — for the venture to function. Scope to F1 products only at this stage.

Four phases:
1. **Becoming a customer** — from unaware/experiencing KMC → convinced and signed up
2. **Using the product** — signed up → experiencing the core outcome
3. **Paying** — when does payment make sense?
4. **Returning** — what brings them back? What has accumulated?

For each phase transition: What must they think? Feel? Do? Which 4-D product (Working / Communications / Payment / Partner) drives that shift?

**Gate:** Complete CTM for primary customer type, scoped to F1 products.

Save to `03-Business_Architecture/CTM/CTM.md`.

---

## STAGE 14: AOM — At-Scale Operational Model (F1 Scope)

**Reference:** `06-Resources/Methodology/aom-guide.md`

Build right to left — from customer back to where products are made.

1. **People:** Customers, Users (distinct from customers?), Enablers (third parties required for delivery)
2. **Places:** Making, Selling, Marketing, Using
3. **Flows:** Product flow, Information flow, Money flow
4. **Operating Units:** Last-Mile Unit (LMU), Territory, Head Office — define at-scale volumes for each

**Gate:** All flows mapped, all actors identified, Operating Unit levels defined with at-scale volumes.

Save to `03-Business_Architecture/AOM/AOM.md`.

---

## STAGE 15: ARM — At-Scale Resourcing Model (F1 Scope)

**Reference:** tmth-studio/skills, `standards/arm-guide.md` (https://github.com/tmth-studio/skills/blob/main/standards/arm-guide.md). That guide is the only home of the method. Read it before this stage. Do not restate it here.

The ARM follows FIT's eight steps. In brief:
1. One section per core business output (each working, communications, payment and partner product in the AOM).
2. The direct-labour role that delivers that output.
3. That role's activities, in the order they happen. Each names its driver: the counted thing it happens once per.
4. Three cost drivers per activity: labour, items used up and lasting assets. Where one is zero, say why.
5. The supervisor's support activities, costed the same way.
6. The span at each level: how many people one supervisor covers.
7. Repeat each layer up to one chief executive.
8. Repeat for every output. A role in more than one section is shown in each; its headcount is the sum.

**Done when:** every output has its section, every position sits in a section, and the layers reach one chief executive. This is a checklist, not a finance gate.

Save to `03-Business_Architecture/ARM/ARM.md`.

---

## STAGE 16: Logic Stress-Test

**Pre-simulation ratio summary:**

Before the logic challenge, surface the three numbers built during R1–R3:

> "Let's see where the model stands before we add operating costs and cost of capital:
> - PVC (R1): £___
> - Target Price (R2): £___
> - Gross Margin: £___ (___% of Target Price)
> - Required ARPC (Stage 2): £___
> - SC estimate (R3): £___
>
> The ARM will add RC and IC to PVC. Together they become the Required Price. Is there plausible room for RC and IC within the gross margin? If it looks structurally marginal, return to the design now rather than after the full ARM is built."

**Then challenge the three F1 theorems:**

For each of R1, R2, and R3:
1. State the chain of logic in 3–5 steps
2. Name the single assumption the chain depends on
3. Challenge it — what would have to be true for it to fail? How likely is that?

**Listen for:**
- Chains that compress multiple steps ("cheaper because we removed the CLO") — press for the mechanism
- Assumptions resting on novelty — name the risk explicitly
- Assumptions resting on third-party goodwill — what if they don't play?

**If logic fails:** Return to that requirement and rebuild the theorem before simulating.

**Gate:** Pre-simulation ratio looks structurally viable. All three theorems survive challenge. Critical assumptions identified, named, and defensible.

---

## STAGE 17: Financial Simulation

**Reference:** `06-Resources/Methodology/financial-model-guide.md`

Apply costs to the ARM and calculate FMOS.

**Cost layers:**
- PVC: direct variable cost per transaction
- RC: running costs at steady state (LMU + Territory + HO)
- SC: start-up and scaling costs
- IC: cost of capital at required IRR

**Required price** = (PVC + RC + SC + IC) per unit at scale
**Target price** = KMC × credible capture rate (20–30%)
**FMOS** = (Target price − Required price) / Required price × 100

**Gate: FMOS ≥ 60%**

**If FMOS < 60% — diagnose before routing:**
- Unit costs too high → CLO not fully eliminated → return to R1
- Scaling/startup costs too high → timing gap unresolved → return to R3
- Target price too low → KMC under-estimated → return to R2
- Close but no margin → simplify the model (R1) and/or find larger KMC framing (R2)

**Loop:** identify bottleneck → return to that stage → rebuild theorem → reshape product → re-simulate.

**If FMOS ≥ 60%:**
> "The venture passes F1. You have evidence the architecture can work. You're ready for F2 (normalising customer routines) and F3 (dictating the competitive landscape)."

Save to `04-Financial_Simulation/Simulation.md`.

---

## Progress Tracking

After each stage, append to `03-Business_Architecture/Venture_Design_Progress.md`:

```markdown
## [Stage name] — [date]
[One sentence: the key decision or solution reached]
```

When a loop returns to a stage, note the iteration: `## R1 — Iteration 2 — [date]`.

---

## The Surrender Lens

At any stage, if the founder is:
- Optimising the conventional model rather than redesigning it → return to R1
- Describing benefits rather than costs → return to R2
- Ignoring the working capital gap → return to R3
- Asserting a design will work without a theorem → press for the chain
- Treating the logic stress-test as a formality → slow down
- Returning to "the beginning" when the simulation fails → redirect to the root cause

The engineering questions are the structure. The founder's listening is the source.
