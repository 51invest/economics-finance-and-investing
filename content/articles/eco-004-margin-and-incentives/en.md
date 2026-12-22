---
lang: en
title: Margin and Incentives
slug: margin-and-incentives
summary: >-
  Marginal decisions compare the benefit and cost of one more unit, and
  incentives change those two quantities.
---

## Definition

The **margin** is the change produced by one more or one fewer unit. **Marginal analysis** compares the extra benefit of one more unit with its extra cost; an **incentive** is a condition that changes those quantities and thus behavior. OpenStax's *Principles of Economics 3e* describes most choices as examining "the benefits and costs of choosing a little more or a little less" [1].

## Intuition

A bakery has already rented its shop, so rent does not change with today's output. The question is not whether opening is worthwhile but whether one more batch is: the batch brings ¥30 (Chinese yuan) and costs flour, electricity and casual labor. If that extra cost is below the extra revenue, bake it. Higher flour prices raise the cost; a subsidy raises the revenue. Both change the incentive without touching rent already paid.

## Formal expression

- Marginal benefit `MB = change in total revenue ÷ change in quantity`
- Marginal cost `MC = change in total cost ÷ change in quantity`
- Decision rule: increase quantity when `MB > MC`, reduce it when `MB < MC`, and stop adjusting when `MB = MC`.

Units are currency per output unit; with discrete units, use the gap between rows. Because the rule compares changes only, fixed costs do not enter. Incentives change MB or MC through prices, taxes, subsidies, rules or default options. U.S. federal income tax illustrates the idea: the Internal Revenue Service states that you pay the higher rate only on "the part that's in the new tax bracket" [2].

## When it applies

1. **The input is variable.** If it cannot be adjusted within the period, there is no marginal amount.
2. **Units can be compared.** A large indivisible project should be compared as a whole.
3. **Other things are equal.** MB and MC hold for given prices and technology; MC usually rises with scale.
4. **Incentives are met with responses, including avoidance.** Behavior may change for other reasons, or only formally meet the target.

## Worked example

Suppose each batch sells for ¥30, with these marginal costs, all in yuan per batch (teaching assumptions):

| Batch | Marginal cost | Marginal benefit | Profit on batch | Cumulative profit |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 12 | 30 | 18 | 18 |
| 2 | 18 | 30 | 12 | 30 |
| 3 | 24 | 30 | 6 | 36 |
| 4 | 31 | 30 | -1 | 35 |
| 5 | 40 | 30 | -10 | 25 |

The fourth batch costs ¥31 against a benefit of ¥30, so the optimum is 3 batches and profit is 18 + 12 + 6 = ¥36. With a subsidy of ¥5 per batch, marginal benefit becomes ¥35: batch 4 (¥31) is worth baking and batch 5 (¥40) is not, so output rises to 4 batches and profit is 35 + 4 × 5 = ¥55. The same cost table, a different decision.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-mc-title fig-mc-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-mc-title">Step marginal cost and a level marginal benefit</title>
    <desc id="fig-mc-desc">The horizontal axis is batches per day and the vertical axis is yuan per batch. Marginal cost rises step by step at 12, 18, 24, 31 and 40 yuan; marginal benefit is a level line at 30 yuan. The fourth batch costs more than it returns, so the optimal quantity is three batches.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="210" x2="400" y2="210"></line>
      <line x1="70" y1="40" x2="70" y2="210"></line>
    </g>
    <line x1="90" y1="108" x2="365" y2="108" stroke="var(--accent)" stroke-width="2" stroke-dasharray="5 4"></line>
    <path d="M90 169 H140 V149 H190 V128 H240 V105 H290 V74 H340" fill="none" stroke="var(--gold)" stroke-width="2.5"></path>
    <circle cx="240" cy="108" r="4" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="50" y="112">30</text>
      <text x="46" y="54">¥</text>
      <text x="262" y="100" fill="var(--accent)">MB 30</text>
      <text x="286" y="66" fill="var(--gold)">MC</text>
      <text x="232" y="226">3</text>
      <text x="62" y="226">0</text>
      <text x="340" y="226">batches/day</text>
      <text x="196" y="98">optimum</text>
    </g>
  </svg>
  <figcaption>Figure 1: Output stops where marginal cost exceeds marginal benefit. A teaching model, not a real bakery; numbers are in the table above.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**Margin equals average.** The first three batches average ¥18, yet the fourth costs ¥31; deciding on the average would overproduce.

**Marginal analysis means ignoring costs.** Fixed costs do not affect one more batch, but they do affect whether to renew the lease.

**Incentives are only money.** Time, reputation, compliance and default options also change the benefits and costs of behavior.

**A stronger incentive always works.** Piece rates can raise output at the expense of quality, and targets can be met in substitute ways.

## Deeper note: three margins, three questions

Practice uses at least three margins, and mixing them turns different questions into one ledger. **Gross margin** is (revenue − direct materials)/revenue and asks how much each yuan of sales leaves; **contribution margin** is revenue − variable cost and asks how much a extra unit covers fixed cost; **net margin** also deducts selling, administration and capital charges and asks whether the unit truly adds profit. For the bakery, flour and electricity are variable and rent is fixed; judging by gross margin overstates the value of another batch because delivery and selling costs are missing.

**Incentive design** must target the right margin. Paying stores on revenue encourages discounting for volume; paying on contribution margin encourages discount and return control; paying on net profit allocates head-office cost to stores and may suppress incremental business that covers fixed cost. The closer the metric is to net profit, the more it constrains full cost, but the more likely stores reject short-term orders with positive contribution and negative net profit.

A common trap is **treating average cost as marginal cost**. Suppose a plant has 1 million units of capacity and average cost of 10 yuan; unit 1,000,001 needs overtime and air freight, with marginal cost of 18. If a customer pays 15, average cost says a 5-yuan profit, marginal cost says a 3-yuan loss; the right answer is to decline unless learning-curve or channel benefits are quantified.

**Incentives are also gamed.** Output targets sacrifice quality, gross-margin targets hide after-sales cost, customer-count targets subsidise low-value users. Write down the gap between the measured metric and the ultimate goal, and cross-check with audits, refund rates, retention and long-run profit.

**Boundary**: marginal analysis suits divisible incremental decisions; whole projects, acquisitions and exits compare all costs and benefits. Fixed cost does not enter the short-run margin but determines long-run exit; mixing the two yields extremes such as 'every extra unit loses money' or 'never exit'[2].

### Decision sheet: margin, marginal analysis and marginal cost on one table

This sheet does not repeat the definition of “Margin and Incentives”. It puts “margin”, “marginal analysis” and “marginal cost” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in margin would move marginal cost? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of margin first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between margin and marginal analysis? “Margin equals average.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from marginal analysis to marginal cost. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-004: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-004: Write the refutation. If margin rises and marginal cost does not move as expected, marginal analysis may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-004: Bring the institution back. margin is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-004: If only one line can survive, keep the threshold for marginal cost: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-004: This sheet is not a one-off exercise. Whenever a new number appears, return to the margin or marginal cost cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-004: When archiving the sheet for “Margin and Incentives”, write the margin and marginal cost headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-004: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- Prerequisite: What economics studies (ECO-001).
- Related: opportunity cost and sunk cost (ECO-003), Supply, Demand and Equilibrium (ECO-005), elasticity of demand (ECO-006).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Margin and Incentives: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Margin and Incentives — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Margin and Incentives: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Marginal risks</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">distinction the…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Marginal risks</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distinction the</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">benefit and</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cost of one</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">more unit, and…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">margin is the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: The</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">margin is the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">change produced</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">by one more or</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">one fewer unit.…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose each</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">batch sells for…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose each</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">batch sells for</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">¥30, with these</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">marginal costs,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">all in yuan per…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 2: Margin and Incentives — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Margin and Incentives: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Margin and Incentives: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The margin is the change</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">produced by one more or one</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fewer unit.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Margin equals average.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Margin and Incentives — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Margin and Incentives: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Margin and Incentives: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Marginal risks</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">compare the benefit…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The margin is the</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">change produced by…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Margin equals average.</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 4: Margin and Incentives — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which is a marginal decision? A. Renewing the shop lease; B. One more hour of overtime; C. Last year's renovation cost; D. Closing the store.
2. **Calculation.** Using the table, what are the optimal quantity and profit with a ¥3 subsidy per batch?
3. **Conditions.** Why does a fixed cost not affect one more batch, yet may affect whether to open the shop?
4. **Deeper.** An order sells for 15, average cost is 10 and marginal cost is 18: accept it? Explain the two lenses.
5. **Deeper.** How does paying stores on revenue change behaviour? What does a contribution-margin scheme improve and what may it still miss?
6. **Source check (advanced).** In "Margin and Incentives", which claim does registered core source [1] ("Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget Constraint") support? State the claim and give two checks for the source's currency and definition.
7. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: What economics studies (ECO-001). Using the core concepts of "Margin and Incentives", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
8. **Concept check.** In 2–3 sentences, explain the core concept of "Margin and Incentives" and state one assumption or boundary.
9. **Condition check.** Condition 1 in the "when it applies" section of "Margin and Incentives" is: The input is variable. If it cannot be adjusted within the period, there is no marginal amount. Explain why it is necessary and give a counterexample or consequence when it fails.
10. **Condition check.** Condition 2 in the "when it applies" section of "Margin and Incentives" is: Units can be compared. A large indivisible project should be compared as a whole. Explain why it is necessary and give a counterexample or consequence when it fails.
11. **Condition check.** Condition 3 in the "when it applies" section of "Margin and Incentives" is: Other things are equal. MB and MC hold for given prices and technology; MC usually rises with scale. Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** B. A, C and D concern the whole operation or past spending.

**2.** Marginal benefit is ¥33: batch 4 at ¥31 is worth baking and batch 5 at ¥40 is not, so quantity is 4 batches and profit is 35 + 4 × 3 = ¥47.

**3.** Fixed cost does not vary with output, so it does not change the extra cost of one more batch. Opening the shop compares all costs with all revenues, so fixed costs count.

**4.** Decline. Average cost shows a 5-yuan profit; marginal cost shows a 3-yuan loss. Incremental decisions use marginal cost unless learning-curve or channel benefits can be quantified.

**5.** Revenue-based pay encourages discounting for volume and neglects returns and after-sales; contribution-margin pay encourages discount and variable-cost control but may still ignore fixed-cost allocation and long-run brand effects.

**6.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget Constraint" (https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**7.** Reference answer: Prerequisite: What economics studies (ECO-001). In light of the article's core idea: The margin is the change produced by one more or one fewer unit.  Also state the boundary or counterexample: The input is variable.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**8.** Reference answer: The margin is the change produced by one more or one fewer unit.  Boundary or assumption: The input is variable. 

**9.** Reference answer: The input is variable. If it cannot be adjusted within the period, there is no marginal amount. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

**10.** Reference answer: Units can be compared. A large indivisible project should be compared as a whole. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

**11.** Reference answer: Other things are equal. MB and MC hold for given prices and technology; MC usually rises with scale. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [3][4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-004-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Most choices involve marginal analysis, that is, examining the benefits and costs of choosing a little more or a little less. |
| [2] Internal Revenue Service, United States | A higher rate applies only to the part of income that falls in the new tax bracket, so rates apply to marginal income. |
| [3] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [4] OECD | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Official Moderate Poverty Rate-National” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Poverty Headcount ($4 a day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Vulnerable ($4-10 a day) Headcount” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Poverty Gap ($1.90 a day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Self-Employed-Bottom 40 Percent (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "2.1 How Individuals Make Choices Based on Their Budget Constraint." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint> (accessed 2026-10-30)
2. Internal Revenue Service. "Federal income tax rates and brackets." License: U.S. Government work. <https://www.irs.gov/filing/federal-income-tax-rates-and-brackets> (accessed 2026-10-30)
3. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Official Moderate Poverty Rate-National — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Ofcl> (accessed 2026-12-19)
8. World Bank. *Poverty Headcount ($4 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Poor4uds> (accessed 2026-12-19)
9. World Bank. *Vulnerable ($4-10 a day) Headcount — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Vul4to10> (accessed 2026-12-19)
10. World Bank. *Poverty Gap ($1.90 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PGap.1.90usd> (accessed 2026-12-19)
11. World Bank. *Self-Employed-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.SelfEmp.B40> (accessed 2026-12-19)
