---
lang: en
title: Production and Cost
slug: production-and-cost
summary: A production function turns inputs into output, and costs depend on output and input prices. This article covers short-run cost and output decisions only. Marginal cost decides whether one more unit is worth making; average variable cost decides whether to shut down in the short run, and average total cost whether the price covers all costs.
---


> By the end of this article, you can use a cost table to choose an output level, decide when to shut down, and explain why the cost of the next unit is not average cost.

## Definition

A **production function** describes how inputs become output under a given technology. **Cost** is the economic value of the resources used in production. In the short run at least one input is fixed; in the long run all inputs can change [2]. Fixed costs do not vary with output, variable costs do, and marginal cost is the change in total cost from one more unit. Average total cost is total cost divided by output [3].

## Intuition

A workshop pays 60 yuan a day in rent and 30 yuan per worker; rent is fixed for the day. The first worker adds 10 units, the second 8, the third 6: equipment and space are fixed, so later workers have less to work with. That is diminishing marginal product [2]. Marginal cost starts low and average cost falls; then both turn upward as bottlenecks appear.

## Formal expression

The short-run production function is `Q = f(L, K̄)`, with capital K fixed and labor L variable; marginal product is `MP_L = ΔQ/ΔL`.

The cost relationships are
`TC = FC + VC`,
`ATC = TC/Q`,
`AVC = VC/Q`,
`MC = ΔTC/ΔQ` [3].
Economic cost also includes the implicit cost of owned funds, premises and the owner's time. Accounting profit subtracts only explicit payments, while economic profit subtracts both explicit and implicit costs [1]. For a price-taking firm the profit-maximizing output satisfies `P = MC`, and it stays in operation only while price exceeds the minimum average variable cost[4].

## When it applies

1. **Technology is given.** There is no significant innovation, learning effect or change in product quality during the period.
2. **At least one input is fixed in the short run.** Buildings, equipment or land cannot be adjusted immediately; in the long run all inputs can be re-chosen.
3. **Inputs are divisible and homogeneous.** Labor hours and materials can be added continuously; with indivisible inputs, compare discrete rows instead.
4. **Costs use opportunity cost.** Owned resources should be valued at their best alternative use, or economic profit will be overstated.
5. **`P = MC` applies only to price takers.** The textbook derives it for a firm that takes the market price and can sell any quantity at it[4]; a monopolist faces a downward-sloping demand curve and chooses output where `MR = MC`[5].

## Worked example

Suppose the workshop has fixed cost of 60 yuan a day and each worker costs 30 yuan; all costs in the table are in yuan (teaching assumptions):

| Workers L | Output Q | Marginal product | Fixed cost | Variable cost | Total cost | Marginal cost | Average total cost |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | — | 60 | 0 | 60 | — | — |
| 1 | 10 | 10 | 60 | 30 | 90 | 3.00 | 9.00 |
| 2 | 18 | 8 | 60 | 60 | 120 | 3.75 | 6.67 |
| 3 | 24 | 6 | 60 | 90 | 150 | 5.00 | 6.25 |
| 4 | 28 | 4 | 60 | 120 | 180 | 7.50 | 6.43 |
| 5 | 30 | 2 | 60 | 150 | 210 | 15.00 | 7.00 |

At a price of 7 yuan per unit, output of 24 units gives revenue of 168 yuan, total cost of 150 yuan and profit of 18 yuan. The next 4 units cost 7.50 yuan each, above the price of 7 yuan, so production stops at 24. Profit at 28 units is 196 − 180 = 16 yuan. All figures are teaching assumptions, not real firm data.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-cost-title fig-cost-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-cost-title">Average total cost and marginal cost</title>
    <desc id="fig-cost-desc">The horizontal axis is output and the vertical axis is cost per unit in yuan. Average total cost is lowest at 24 units, at 6.25 yuan; marginal cost pulls average cost down when it is below it and pushes it up when it is above [3]. Values are in the table.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="210" x2="60" y2="45"></line>
    </g>
    <polyline points="160,125.6 240,147.5 300,151.4 340,149.7 360,144.4" fill="none" stroke="var(--gold)" stroke-width="2.5"></polyline>
    <polyline points="110,181.9 200,174.8 270,163.1 320,139.7 350,69.4" fill="none" stroke="var(--accent)" stroke-width="2" stroke-dasharray="5 4"></polyline>
    <circle cx="300" cy="151.4" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="46" y="214">0</text>
      <text x="150" y="226">10</text>
      <text x="250" y="226">20</text>
      <text x="350" y="226">30</text>
      <text x="340" y="245">output Q</text>
      <text x="10" y="38">cost/unit</text>
      <text x="306" y="145" fill="var(--gold)">ATC</text>
      <text x="354" y="76" fill="var(--accent)">MC</text>
      <text x="300" y="176" text-anchor="middle" fill="var(--gold)">min 6.25</text>
    </g>
  </svg>
  <figcaption>Figure 1: average total cost and marginal cost. Average cost falls while marginal cost is below it and rises once marginal cost is above it. A teaching model drawn from the table, not real firm costs.</figcaption>
</figure>

## Common mistakes

**Fixed cost affects the decision to make one more unit.** Fixed cost does not vary with output and is not part of marginal cost; it matters for whether to renew the lease or exit.

**Average cost equals marginal cost.** They meet only near the minimum of average cost; pricing on average cost ignores the true increment of the next unit.

**Diminishing marginal product means output falls.** Total output keeps rising while marginal product is positive, only more slowly.

**Accounting profit equals economic profit.** Accounting profit omits implicit costs and can overstate the true return.

## Figures in plain language

The three figures turn “one more unit” into three questions: why the next worker adds less, where the profit goes, and which cost line determines whether to keep producing.

<figure>
  <svg role="img" aria-labelledby="fig-mp-bars-title-en fig-mp-bars-desc-en" viewBox="0 0 440 250" width="100%">
    <title id="fig-mp-bars-title-en">Marginal output falls as more workers are added</title>
    <desc id="fig-mp-bars-desc-en">With fixed rent of 60 yuan and a wage of 30 yuan per worker, workers 1 to 5 add 10, 8, 6, 4, and 2 units. Bar height uses 12 pixels per unit; total output still rises, but the increment falls.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Worker 1 adds 10 units; worker 5 adds 2</text>
    <line x1="50" y1="210" x2="400" y2="210" stroke="var(--border)" stroke-width="1.5"/>
    <g fill="var(--accent)" opacity="0.85">
      <rect x="70" y="90" width="40" height="120"/>
      <rect x="130" y="114" width="40" height="96"/>
      <rect x="190" y="138" width="40" height="72"/>
      <rect x="250" y="162" width="40" height="48"/>
      <rect x="310" y="186" width="40" height="24"/>
    </g>
    <g font-family="inherit" font-size="10.5" fill="var(--text)" text-anchor="middle">
      <text x="90" y="82">10</text><text x="150" y="106">8</text><text x="210" y="130">6</text><text x="270" y="154">4</text><text x="330" y="178">2</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="90" y="228">1 worker</text><text x="150" y="228">2</text><text x="210" y="228">3</text><text x="270" y="228">4</text><text x="330" y="228">5</text>
      <text x="20" y="244" text-anchor="start">Unit: units per day; illustrative assumptions.</text>
    </g>
  </svg>
  <figcaption>Figure 2: With fixed rent of 60 yuan and a wage of 30 yuan per worker, workers 1 to 5 add 10, 8, 6, 4, and 2 units per day. Bar height uses 12 pixels per unit. Total output still rises, but marginal output falls. Figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-profit-waterfall-title-en fig-profit-waterfall-desc-en" viewBox="0 0 440 270" width="100%">
    <title id="fig-profit-waterfall-title-en">At 24 units, how 168 yuan of revenue becomes 18 yuan of profit</title>
    <desc id="fig-profit-waterfall-desc-en">At a price of 7 yuan and output of 24 units, revenue is 168; variable cost of 90 leaves 78; fixed cost of 60 leaves 18. Scale is about 0.95 pixels per yuan; illustrative.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">168 yuan of revenue leaves 18 yuan of profit</text>
    <line x1="20" y1="232" x2="420" y2="232" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="50" y="72" width="50" height="160" fill="var(--accent)" opacity="0.85"/>
    <rect x="130" y="72" width="50" height="86" fill="var(--gold)" opacity="0.65"/>
    <rect x="210" y="158" width="50" height="57" fill="var(--gold)" opacity="0.65"/>
    <rect x="290" y="215" width="50" height="17" fill="var(--accent)" opacity="0.85"/>
    <line x1="100" y1="158" x2="130" y2="158" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="180" y1="215" x2="210" y2="215" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="260" y1="215" x2="290" y2="215" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <g font-family="inherit" font-size="10.5" fill="var(--text)" text-anchor="middle">
      <text x="75" y="64">168</text><text x="155" y="64">−90</text><text x="235" y="150">−60</text><text x="315" y="207">18</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="75" y="250">Revenue</text><text x="155" y="250">Variable cost</text><text x="235" y="250">Fixed cost</text><text x="315" y="250">Profit</text>
      <text x="20" y="266" text-anchor="start">Unit: yuan per day; 7 yuan per unit and 24 units are illustrative.</text>
    </g>
  </svg>
  <figcaption>Figure 3: At a price of 7 yuan per unit and output of 24 units, the profit pass-through from 168 yuan of revenue is: variable cost of 90 leaves 78; fixed cost of 60 leaves 18. Variable cost changes with output; fixed cost does not. Unit: yuan per day; figures are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-output-tree-title-en fig-output-tree-desc-en" viewBox="0 0 440 260" width="100%">
    <title id="fig-output-tree-title-en">At a price of 7 yuan, where output stops and when to shut down</title>
    <desc id="fig-output-tree-desc-en">First compare the marginal cost of the next four units, 7.50, with the price of 7: because it is higher, do not expand and stop at 24 units. Then compare the price with the minimum average variable cost of 3.00: stay in business if the price is higher, shut down if it is lower.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Check marginal cost first, then average variable cost</text>
    <rect x="20" y="40" width="400" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="36" y="58" font-size="10" fill="var(--secondary)" font-family="inherit">At Q = 24 and P = 7, the next four units have marginal cost 7.50.</text>
    <text x="36" y="73" font-size="10" font-weight="650" fill="var(--accent)" font-family="inherit">7.50 &gt; 7, so expanding would cut profit; stop at 24.</text>
    <line x1="220" y1="80" x2="220" y2="104" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M216 101 L220 105 L224 101" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="35" y="106" width="370" height="38" rx="8" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="124" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Short run: is P above minimum average variable cost of 3.00?</text>
    <text x="220" y="138" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">The 60 yuan fixed cost is paid even if output stops, so it is not in the next-unit comparison.</text>
    <line x1="150" y1="144" x2="110" y2="174" stroke="var(--border)" stroke-width="1.5"/>
    <line x1="290" y1="144" x2="330" y2="174" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="30" y="176" width="160" height="44" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="110" y="194" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">P &gt; 3.00: keep producing</text>
    <text x="110" y="209" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">24 units cover variable cost</text>
    <rect x="250" y="176" width="160" height="44" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="330" y="194" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">P &lt; 3.00: shut down</text>
    <text x="330" y="209" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">More output loses more; fixed cost remains</text>
    <text x="20" y="250" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Decision path; 3.00 is the table's minimum average variable cost.</text>
  </svg>
  <figcaption>Figure 4: At a price of 7 yuan, the next four units have a marginal cost of 7.50, above the price, so output stops at 24. In the short run, the firm keeps producing only if the price is above the minimum average variable cost of 3.00 per unit. Fixed cost is not part of the next-unit decision. Decision-path illustration; figures are illustrative.</figcaption>
</figure>

<!-- kp-supplement:start -->
## Knowledge-point review

### production function

**Definition**: A production function maps input combinations to the maximum output attainable with a given technology, usually labour, capital and materials.

**Mechanism**: Diminishing marginal product means extra output from one more input falls as other inputs stay fixed; technical progress shifts the whole function upward.

**Example**: For example, the first bags of fertiliser raise a field's yield sharply, later bags add less and too much can reduce output.

**Boundary**: The function simplifies technology and omits organisation, incentives and quality; short-run fixed inputs must be separated from long-run adjustable ones.

### cost

**Definition**: Cost is the value of resources forgone to produce output, including explicit payments and implicit opportunity costs.

**Mechanism**: Total cost splits into fixed and variable components; average and marginal cost shape short-run supply and shutdown, and profit peaks where marginal cost equals marginal revenue.

**Example**: For example, a bakery's rent is fixed while flour and labour hours are variable; the extra cost of another batch is mainly ingredients and overtime.

**Boundary**: Accounting and economic cost differ; sunk costs should not drive marginal decisions, and joint costs need a defensible allocation rule.

### economies of scale

**Definition**: Economies of scale mean unit costs fall as output expands, driven by specialisation, dedicated equipment, bulk purchasing and learning.

**Mechanism**: They slope long-run average cost downward; diseconomies arise from managerial complexity, coordination and bottlenecks, so the curve may fall, flatten and then rise.

**Example**: For example, an auto plant making 100,000 cars spreads tooling and R&D better than one making 10,000, but at one million management and logistics may become harder.

**Boundary**: Scale is not automatically good; economies of scope, network effects and minimum efficient scale differ, and market size and transport costs limit realisation.

### profit

**Definition**: Economic profit is total revenue minus all opportunity costs, while accounting profit deducts only explicit costs; normal profit rewards entrepreneurship.

**Mechanism**: Competition tends to drive economic profit toward zero, but entry barriers, innovation rents and risk premia can sustain it; profit signals resource entry and exit.

**Example**: For example, a restaurant reports 200,000 yuan accounting profit but forgoes 250,000 in owner wages and shop rent, so economic profit is negative.

**Boundary**: Profit depends on accounting rules, horizon, risk and monopoly rents; a short boom does not prove replicability, and losses may reflect investment or sunk costs.

### entry and exit

**Definition**: Entry brings new producers into a market and exit removes existing ones, changing competition and prices.

**Mechanism**: Positive economic profit attracts entry and expands supply, while losses trigger exit and contraction; entry barriers determine how fast adjustment occurs.

**Example**: For example, ride-hailing subsidies attracted many drivers, then excess supply and lower subsidies pushed some to leave.

**Boundary**: Entry and exit face licences, capital, sunk costs and exit barriers; price signals lag, and entrants differ in quality and scale.

### boundaries of the firm

**Definition**: Firm boundaries decide which activities are organised internally and which are bought in markets, balancing coordination costs against transaction costs.

**Mechanism**: Specific assets, frequent transactions and uncertainty raise market costs and encourage vertical integration, while larger firms face managerial and incentive costs.

**Example**: For example, an automaker sources seats from several suppliers but keeps critical engines in-house to protect technology and quality.

**Boundary**: Boundaries are not fixed; outsourcing, platforms and long-term contracts sit between markets and hierarchies, and asset specificity and incomplete contracts shift the choice.
### Data and institutional check: production function

Before using "production function" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns marginal product.

Third, the institutional boundary. fixed and variable costs is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: production function

Learning "production function" should not stop at a definition. The real exercise is to separate it from "marginal product": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "fixed and variable costs" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of production function still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind marginal product reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "production function" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "marginal product" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

### Review questions: production function

1. State the numerator, denominator and unit of "production function" in one sentence, then explain why it is not the same metric as "marginal product".
2. Give an example where a change in "fixed and variable costs" reverses the conclusion, and name the rule that changed.
3. Find a time series and show how seasonal adjustment, base period or revision changes its direction.
4. Design a transfer test: from firm to household, or bank to fund; which parameters must be re-estimated?
5. Write a falsifiable claim: which observable signal would make you abandon this article's conclusion?

Short answers are enough, but each must leave a number, date or source location. If you cannot answer, the module is still at the noun level; if you can, you have the minimum condition for transferring the concept to new data.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (ECO-M03)

This module registers 6 knowledge points: production function; cost; economies of scale; profit; entry and exit; boundaries of the firm. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- production function (linked articles: ECO-008, ECO-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- cost (linked articles: ECO-008, ECO-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- economies of scale (linked articles: ECO-008, ECO-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- profit (linked articles: ECO-008, ECO-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- entry and exit (linked articles: ECO-008, ECO-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- boundaries of the firm (linked articles: ECO-008, ECO-035): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Production and Cost: Case Study on "Production Function" and "Cost" (ECO-076).
- Prerequisite: margin and incentives (ECO-004).
- Related: utility and the budget constraint (ECO-007), competition and monopoly (ECO-009), elasticity of demand (ECO-006).
- See also: Supply, Demand and Equilibrium (ECO-005).
- Background: [6] FRED; used only to check the concept and institutional convention, not to replace numbers in the body.
- Background entry points: [7][8]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. **Concept check.** Which is a fixed cost in the short run? A. Workshop rent; B. Hourly wages; C. Flour; D. Electricity billed by usage.
2. **Calculation.** At a price of 8 yuan per unit, what are the optimal output, revenue, total cost and profit?
3. **Conditions.** Why does `P = MC` not apply to a monopolist?
4. **Source check (advanced).** In "Production and Cost", which claim does registered core source [1] ("Principles of Economics 3e, 7.1 Explicit and Implicit Costs, and Accounting and Economic Profit") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: margin and incentives (ECO-004). Using the core concepts of "Production and Cost", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Production and Cost", what is the definition of the knowledge point "production function", and what mechanism does it describe?
7. **Boundary check.** How does "Production and Cost" describe the boundary of the knowledge point "production function"? Give one example or counterexample from the article.
8. **Key-point check.** In "Production and Cost", what is the definition of the knowledge point "cost", and what mechanism does it describe?
9. **Boundary check.** How does "Production and Cost" describe the boundary of the knowledge point "cost"? Give one example or counterexample from the article.
10. **Key-point check.** In "Production and Cost", what is the definition of the knowledge point "economies of scale", and what mechanism does it describe?
11. **Boundary check.** How does "Production and Cost" describe the boundary of the knowledge point "economies of scale"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** A. Rent does not vary with output in the short run; wages and flour do. Electricity counts as variable here because the question bills it by usage — if a supply contract carries a fixed capacity charge unrelated to units used, that part belongs to fixed cost, so the classification follows the contract rather than the label.

**2.** Output is 28 units: the next 4 units cost 7.50 yuan each, below 8, while the following 2 units cost 15 yuan each, above 8. Revenue is 8 × 28 = 224 yuan, total cost 180 yuan and profit 44 yuan.

**3.** A monopolist faces a downward-sloping demand curve, so selling one more unit requires a lower price and marginal revenue is below price. Its optimum is `MR = MC`, not `P = MC`.

**4.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 7.1 Explicit and Implicit Costs, and Accounting and Economic Profit" (https://openstax.org/books/principles-economics-3e/pages/7-1-explicit-and-implicit-costs-and-accounting-and-economic-profit, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: Prerequisite: margin and incentives (ECO-004). In light of the article's core idea: A production function describes how inputs become output under a given technology.  Also state the boundary or counterexample: Technology is given.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: A production function maps input combinations to the maximum output attainable with a given technology, usually labour, capital and materials. Mechanism: Diminishing marginal product means extra output from one more input falls as other inputs stay fixed; technical progress shifts the whole function upward.

**7.** Reference answer — Boundary: The function simplifies technology and omits organisation, incentives and quality; short-run fixed inputs must be separated from long-run adjustable ones. Example: For example, the first bags of fertiliser raise a field's yield sharply, later bags add less and too much can reduce output.

**8.** Reference answer — Definition: Cost is the value of resources forgone to produce output, including explicit payments and implicit opportunity costs. Mechanism: Total cost splits into fixed and variable components; average and marginal cost shape short-run supply and shutdown, and profit peaks where marginal cost equals marginal revenue.

**9.** Reference answer — Boundary: Accounting and economic cost differ; sunk costs should not drive marginal decisions, and joint costs need a defensible allocation rule. Example: For example, a bakery's rent is fixed while flour and labour hours are variable; the extra cost of another batch is mainly ingredients and overtime.

**10.** Reference answer — Definition: Economies of scale mean unit costs fall as output expands, driven by specialisation, dedicated equipment, bulk purchasing and learning. Mechanism: They slope long-run average cost downward; diseconomies arise from managerial complexity, coordination and bottlenecks, so the curve may fall, flatten and then rise.

**11.** Reference answer — Boundary: Scale is not automatically good; economies of scope, network effects and minimum efficient scale differ, and market size and transport costs limit realisation. Example: For example, an auto plant making 100,000 cars spreads tooling and R&D better than one making 10,000, but at one million management and logistics may become harder.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-008-01"></div>

<div data-photo="PH-ECO-008-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Explicit costs are payments, implicit costs are the opportunity cost of owned resources; accounting profit subtracts explicit costs only, while economic profit subtracts both. |
| [2] OpenStax | In the short run fixed inputs cannot easily be adjusted while variable inputs can; with fixed capital, marginal product eventually diminishes. |
| [3] OpenStax | Total cost equals fixed plus variable cost; average total cost is total cost divided by output and marginal cost is the change in total cost divided by the change in output; average cost falls while marginal cost is below it. |
| [4] OpenStax | The price-taker output rule reads verbatim "we can also write the profit-maximizing rule for a perfectly competitive firm as a recommendation to produce at the quantity of output where P = MC." with the shutdown condition "This rule means that the firm checks the market price, and then looks at its marginal cost to determine the quantity to produce—and makes sure that the price is greater than the minimum average variable cost.", and the price taker is defined as "Since a perfectly competitive firm is a price taker, it can sell whatever quantity it wishes at the market-determined price.." |
| [5] OpenStax | The monopoly rule reads verbatim "a profit-maximizing monopoly should follow the rule of producing up to the quantity where marginal revenue is equal to marginal cost"; that section gives MR = MC only and does not discuss deadweight loss. |
| [6] FRED | Background and institutional entry point only; used to check the historical origin or official convention behind the concept. Numbers in the body still follow the original sources. |
| [7] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [9] World Bank | The World Bank Open Data indicator “100000:GROSS DOMESTIC PRODUCT” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “1000000:GROSS DOMESTIC PRODUCT” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “150000:GROSS FIXED CAPITAL FORMATION” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “1501000:GROSS FIXED CAPITAL FORMATION” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Barley production (metric tons)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "7.1 Explicit and Implicit Costs, and Accounting and Economic Profit." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/7-1-explicit-and-implicit-costs-and-accounting-and-economic-profit> (accessed 2026-10-30)
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "7.2 Production in the Short Run." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/7-2-production-in-the-short-run> (accessed 2026-10-30)
3. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "7.3 Costs in the Short Run." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/7-3-costs-in-the-short-run> (accessed 2026-10-30)
4. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “8.2 How Perfectly Competitive Firms Make Output Decisions.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/8-2-how-perfectly-competitive-firms-make-output-decisions> (accessed 2026-11-03)
5. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “9.2 How a Profit-Maximizing Monopoly Chooses Output and Price.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/9-2-how-a-profit-maximizing-monopoly-chooses-output-and-price> (accessed 2026-11-03)
6. Federal Reserve Bank of St. Louis. *Nonfarm Business Sector: Real Output Per Hour of All Persons*. FRED. <https://fred.stlouisfed.org/series/OPHNFB> (accessed 2026-11-25)
8. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
9. World Bank. *100000:GROSS DOMESTIC PRODUCT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/100000> (accessed 2026-12-19)
10. World Bank. *1000000:GROSS DOMESTIC PRODUCT — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1000000> (accessed 2026-12-19)
11. World Bank. *150000:GROSS FIXED CAPITAL FORMATION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/150000> (accessed 2026-12-19)
12. World Bank. *1501000:GROSS FIXED CAPITAL FORMATION — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1501000> (accessed 2026-12-19)
13. World Bank. *Barley production (metric tons) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.PRD.BLY.MT> (accessed 2026-12-19)
