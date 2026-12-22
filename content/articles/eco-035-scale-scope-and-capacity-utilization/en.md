---
lang: en
title: 'Economies of Scale, Economies of Scope and Capacity Utilization'
slug: scale-scope-and-capacity-utilization
summary: >-
  Economies of scale come from spreading fixed costs over more output and from
  specialization; economies of scope come from sharing capabilities across
  products, and capacity utilization measures how far actual output is from
  sustainable maximum output. All three can lower cost, but all have limits:
  coordination cost, weak demand and quality loss can make “bigger” more
  expensive.
---


> By the end of this article, you can use a unit-cost table to judge whether expansion pays, separate economies of scale from economies of scope, and explain why 100% capacity utilization is not automatically good.

## Definition

**Economies of scale** means unit cost falls as output rises; **diseconomies of scale** means unit cost rises as output expands further [1]. **Economies of scope** means producing several products or services together is cheaper than producing them separately. **Capacity utilization** is actual output divided by sustainable maximum output; the Federal Reserve defines it as an output index divided by a capacity index [2].

The three ideas are often confused. Scale is about how much of one product a plant makes; scope is about making several products together; utilization is about how much of existing capacity is used.

## Intuition

A factory pays 120,000 yuan a month in fixed cost whether it runs or not, and each extra unit costs 6 yuan in variable cost. At 6,000 units, fixed cost is 20 yuan per unit and total unit cost is 26 yuan. At 10,000 units, fixed cost is 12 yuan per unit and total unit cost is 18 yuan. Spreading fixed cost over more output is the most visible source of scale economies.

But bigger is not always cheaper. Beyond sustainable capacity, the plant needs overtime, outsourcing and expedited shipping, which raise variable cost. More management layers add coordination and communication cost. Unit cost can then turn upward.

## Formal expression

Let fixed cost be `FC`, output `Q`, variable cost per unit `v`, and average total cost:

`AC(Q) = FC/Q + v`

The relationship among fixed cost, variable cost and average total cost follows the short-run cost definitions [3]. In the simple case where only fixed cost is spread, `AC` falls with `Q`. More generally, scale elasticity measures how cost responds to output:

`E_scale = (ΔAC/AC) / (ΔQ/Q)`

`E_scale < 0` indicates economies of scale, a value near 0 indicates constant returns to scale, and a positive value indicates diseconomies of scale.

Economies of scope are defined by a cost comparison:

`S = [C(Q1,0) + C(0,Q2) − C(Q1,Q2)] / [C(Q1,0) + C(0,Q2)]`

`S > 0` means joint production is cheaper; `S < 0` means diseconomies of scope. Capacity utilization is:

`u = Q / Q_cap`

where `Q_cap` is sustainable maximum output, not a theoretical peak. The Federal Reserve treats capacity as the greatest output a plant can maintain under a realistic work schedule, after normal downtime and with sufficient inputs available [2]. It is not the limit of running machinery until it overheats.

## When it applies

1. **Use long-run average cost.** Economies of scale require all inputs to be adjustable. With a fixed plant, only short-run cost curves apply.
2. **Fixed cost must truly not vary with output.** If expansion requires a new plant, more maintenance or overtime, that spending is a new fixed or variable cost, not something to spread.
3. **Variable cost must not hide quality losses.** Rework, defects and customer attrition during rush production belong in the cost calculation.
4. **Demand must absorb the extra output.** Lower unit cost is not higher profit if inventory sits unsold and ties up capital.
5. **Measure capacity against sustainable maximum output.** Using a theoretical peak as the denominator understates utilization and overstates room to expand [2].

## Worked example

A plant has monthly capacity of 10,000 units, fixed cost of 120,000 yuan and variable cost of 6 yuan per unit. Unit costs at different utilization rates are shown below (teaching assumptions, yuan per unit):

| Utilization | Output (units/month) | Fixed cost (yuan) | Variable cost (yuan) | Total cost (yuan) | Unit cost (yuan/unit) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 60% | 6,000 | 120,000 | 36,000 | 156,000 | 26.00 |
| 80% | 8,000 | 120,000 | 48,000 | 168,000 | 21.00 |
| 100% | 10,000 | 120,000 | 60,000 | 180,000 | 18.00 |

Moving from 60% to 80% cuts unit cost by 5 yuan; moving from 80% to 100% cuts it by another 3 yuan. The spreading effect is strongest at low utilization and weaker near full capacity.

Now consider scope. Two product lines each build a warehouse with fixed cost of 80,000 yuan, for 160,000 yuan in total. A shared warehouse costs 130,000 yuan, saving 30,000 yuan; economies of scope are `30,000/160,000 = 18.75%`. If sharing adds 40,000 yuan in coordination, scheduling and cross-product management, net cost becomes 170,000 yuan, 10,000 yuan more than separate operation. That is diseconomies of scope.

All figures are teaching assumptions, not real firm data.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-lrac-title-en fig-lrac-desc-en" viewBox="0 0 440 280" width="100%">
    <title id="fig-lrac-title-en">Long-run average cost: economies and diseconomies of scale</title>
    <desc id="fig-lrac-desc-en">The horizontal axis is monthly output in thousands of units and the vertical axis is unit cost in yuan. Average cost falls from 32 yuan at 10 thousand units to 18 yuan at 60 thousand, then rises to 28 yuan beyond 70 thousand as coordination and overtime costs appear. The curve is an illustrative teaching model, not real firm data.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="58" y1="232" x2="410" y2="232"></line>
      <line x1="58" y1="232" x2="58" y2="42"></line>
    </g>
    <path d="M 78 92 C 130 66, 190 48, 250 54 C 300 60, 330 92, 370 135" fill="none" stroke="var(--accent)" stroke-width="2.6"></path>
    <circle cx="250" cy="54" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="46" y="236">0</text>
      <text x="110" y="248">20</text>
      <text x="190" y="248">40</text>
      <text x="270" y="248">60</text>
      <text x="350" y="248">80</text>
      <text x="348" y="268">output (000 units/month)</text>
      <text x="8" y="48">yuan/unit</text>
      <text x="72" y="70" fill="var(--accent)">scale economies</text>
      <text x="298" y="74" fill="var(--accent)">diseconomies</text>
      <text x="250" y="40" text-anchor="middle" fill="var(--gold)">minimum 18 yuan</text>
      <text x="82" y="92" font-size="10">32 yuan</text>
      <text x="330" y="126" font-size="10">28 yuan</text>
    </g>
  </svg>
  <figcaption>Figure 1: the mechanism behind economies of scale is fixed-cost spreading and specialization; diseconomies come from coordination, overtime and quality loss. Illustrative curve; horizontal axis in thousands of units per month, vertical axis in yuan per unit.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-util-title-en fig-util-desc-en" viewBox="0 0 440 280" width="100%">
    <title id="fig-util-title-en">Capacity utilization and unit cost: worked example</title>
    <desc id="fig-util-desc-en">A teaching example with fixed cost of 120,000 yuan and variable cost of 6 yuan per unit. Utilization of 60%, 80% and 100% corresponds to 6,000, 8,000 and 10,000 units, with unit costs of 26, 21 and 18 yuan. Values come from the table in the text.</desc>
    <line x1="72" y1="220" x2="400" y2="220" stroke="var(--border)" stroke-width="1.5"></line>
    <g fill="var(--accent)" opacity="0.82">
      <rect x="96" y="90" width="58" height="130" rx="4"></rect>
      <rect x="186" y="115" width="58" height="105" rx="4"></rect>
      <rect x="276" y="130" width="58" height="90" rx="4"></rect>
    </g>
    <g fill="var(--text)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="125" y="82">26.0 yuan</text>
      <text x="215" y="107">21.0 yuan</text>
      <text x="305" y="122">18.0 yuan</text>
      <text x="125" y="238">60%</text>
      <text x="215" y="238">80%</text>
      <text x="305" y="238">100%</text>
      <text x="125" y="256">6,000 units</text>
      <text x="215" y="256">8,000 units</text>
      <text x="305" y="256">10,000 units</text>
    </g>
    <text x="20" y="26" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">Fixed cost 120,000 yuan; variable cost 6 yuan/unit</text>
    <text x="352" y="238" fill="var(--muted)" font-size="10" font-family="inherit">utilization</text>
    <text x="14" y="64" fill="var(--muted)" font-size="10" font-family="inherit">yuan/unit</text>
  </svg>
  <figcaption>Figure 2: worked example. Raising utilization from 60% to 100% cuts unit cost from 26 to 18 yuan per unit; the benefit gets smaller as utilization rises. Teaching assumptions, not real firm data.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-scope-title-en fig-scope-desc-en" viewBox="0 0 440 280" width="100%">
    <title id="fig-scope-title-en">Economies versus diseconomies of scope: a comparison</title>
    <desc id="fig-scope-desc-en">Two separate warehouses cost 80,000 yuan each, or 160,000 yuan in total. A shared warehouse costs 130,000 yuan, saving 30,000 yuan. If sharing adds 40,000 yuan in coordination cost, total cost becomes 170,000 yuan, 10,000 yuan more than separate operation. Teaching assumptions.</desc>
    <rect x="24" y="52" width="180" height="148" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="236" y="52" width="180" height="148" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="76" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">separate: 160,000 yuan</text>
    <text x="254" y="76" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">shared: 130,000 yuan</text>
    <text x="42" y="104" font-size="11" fill="var(--muted)" font-family="inherit">warehouse A: 80,000 yuan</text>
    <text x="42" y="128" font-size="11" fill="var(--muted)" font-family="inherit">warehouse B: 80,000 yuan</text>
    <text x="254" y="104" font-size="11" fill="var(--muted)" font-family="inherit">shared warehouse: 130,000 yuan</text>
    <text x="254" y="128" font-size="11" fill="var(--gold)" font-family="inherit">apparent saving: 30,000 yuan</text>
    <text x="254" y="158" font-size="11" fill="var(--accent)" font-family="inherit">plus 40,000 yuan coordination</text>
    <text x="254" y="182" font-size="11" fill="var(--accent)" font-family="inherit">net cost: 170,000 yuan</text>
    <line x1="204" y1="126" x2="236" y2="126" stroke="var(--border)" stroke-width="1.5"></line>
    <text x="24" y="232" font-size="11" fill="var(--muted)" font-family="inherit">Test: S = (separate cost − joint cost) / separate cost</text>
    <text x="24" y="254" font-size="11" fill="var(--muted)" font-family="inherit">S &gt; 0: economies of scope; S &lt; 0: diseconomies. Teaching assumptions.</text>
  </svg>
  <figcaption>Figure 3: comparison of scope effects. Sharing saves 30,000 yuan, but 40,000 yuan of coordination turns an apparent 18.75% saving into a 6.25% net diseconomy; teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-scale-boundary-title-en fig-scale-boundary-desc-en" viewBox="0 0 440 300" width="100%">
    <title id="fig-scale-boundary-title-en">Boundary conditions for expansion that lowers unit cost</title>
    <desc id="fig-scale-boundary-desc-en">Four conditions to check in order: demand can absorb new output, fixed cost can truly be spread, variable cost does not rise with overtime, and coordination cost stays below the saving. If any condition fails, expansion may not lower cost. Illustrative teaching model, not a decision template.</desc>
    <rect x="24" y="42" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="72" font-size="12" fill="var(--text)" font-family="inherit">1. Can demand absorb the extra output?</text>
    <text x="330" y="72" font-size="11" fill="var(--accent)" font-family="inherit">no → inventory</text>
    <rect x="24" y="102" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="132" font-size="12" fill="var(--text)" font-family="inherit">2. Can fixed cost truly be spread?</text>
    <text x="330" y="132" font-size="11" fill="var(--accent)" font-family="inherit">no → unchanged</text>
    <rect x="24" y="162" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="192" font-size="12" fill="var(--text)" font-family="inherit">3. Does variable cost rise with overtime?</text>
    <text x="330" y="192" font-size="11" fill="var(--accent)" font-family="inherit">yes → costlier</text>
    <rect x="24" y="222" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="252" font-size="12" fill="var(--text)" font-family="inherit">4. Is coordination cost below the saving?</text>
    <text x="330" y="252" font-size="11" fill="var(--accent)" font-family="inherit">no → diseconomy</text>
    <g stroke="var(--border)" stroke-width="1.2">
      <line x1="220" y1="90" x2="220" y2="102"></line>
      <line x1="220" y1="150" x2="220" y2="162"></line>
      <line x1="220" y1="210" x2="220" y2="222"></line>
    </g>
  </svg>
  <figcaption>Figure 4: boundary conditions for expansion. Demand, fixed-cost spreading, variable cost and coordination cost must all pass; this is an illustrative 4-point check, not a corporate decision template.</figcaption>
</figure>

## Common mistakes

**“More output always means lower unit cost.”** That is true only inside the economies-of-scale range. Beyond sustainable capacity, overtime, outsourcing, defects and management layers push cost up.

**“Higher capacity utilization is always better.”** Near 100%, there is no room for maintenance and delivery flexibility; running above sustainable maximum output also sacrifices quality and safety [2].

**“Economies of scope are vertical integration.”** Scope is about whether sharing capabilities across products saves money. Vertical integration is about internalizing upstream or downstream stages. They can overlap, but they are not the same test.

**“Fixed cost can always be spread.”** If expansion needs new capacity, more maintenance or a different organization, the new spending is a new fixed cost, not something to divide by the old denominator.

## Deeper note: utilisation, operating leverage and the full-capacity trap

High capacity utilisation is not automatically good; three cases matter. **First, real demand at prices above marginal cost**: full utilisation spreads fixed cost and builds delivery credibility, and expansion deserves review. **Second, demand supported by discounts or credit**: full utilisation spreads fixed cost over loss-making orders and may worsen cash flow. **Third, no maintenance window**: 100% utilisation leaves no time for repairs or product changeovers; breakdowns and defects rise and long-run cost increases.

**Operating leverage** links utilisation to profit volatility. The higher the fixed-cost share, the faster unit cost rises and profit falls when utilisation drops 10%. A plant with 10,000 units of capacity and 120,000 yuan of fixed cost sees unit cost rise from 18 to 21 when utilisation falls from 100% to 80%; at a price of 24, unit profit falls from 6 to 3, halving profit. With only 60,000 of fixed cost, unit cost rises from 12 to 15 and unit profit falls from 12 to 9, a much smaller drop.

**Scale and scope can offset each other.** A shared warehouse cuts fixed cost but cross-product scheduling, quality control and coordination raise variable cost; a shared sales team broadens coverage but may dilute expertise. Compare total cost after combination with total cost of separate operation, not one line-item saving.

**Demand is the boundary of scale economies.** Lower unit cost only means supply is cheaper; if the market absorbs only 8,000 units, expanding to 10,000 builds inventory and price pressure. Scale economies require demand to absorb output, or the cost is shifted into inventory and receivables.

**Policy implication**: capacity utilisation is a cyclical indicator, not a target that is better when higher; maintenance headroom, changeover capability and supply-chain buffers are part of sustainable capacity[2][3].

### Decision sheet: Economies of scale and scope, Capacity utilization and Cost boundaries of expansion on one table

This sheet does not repeat the definition of “Economies of Scale, Economies of Scope and Capacity Utilization”. It puts “Economies of scale and scope”, “Capacity utilization” and “Cost boundaries of expansion” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Economies of scale and scope would move Cost boundaries of expansion? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Economies of scale and scope first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Economies of scale and scope and Capacity utilization? ““More output always means lower unit cost.”” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Capacity utilization to Cost boundaries of expansion. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-035: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-035: Write the refutation. If Economies of scale and scope rises and Cost boundaries of expansion does not move as expected, Capacity utilization may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-035: Bring the institution back. Economies of scale and scope is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-035: If only one line can survive, keep the threshold for Cost boundaries of expansion: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-035: This sheet is not a one-off exercise. Whenever a new number appears, return to the Economies of scale and scope or Cost boundaries of expansion cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-035: When archiving the sheet for “Economies of Scale, Economies of Scope and Capacity Utilization”, write the Economies of scale and scope and Cost boundaries of expansion headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-035: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-008 Production and Cost** covers short-run marginal cost and the shutdown point; this article covers long-run average cost and multi-product sharing.
- **ECO-009 Competition and Monopoly** explains how scale economies can create natural monopoly or entry barriers, but low cost is not the same as market power.
- **ECO-017 Growth and Productivity** connects firm-level cost effects to technology, organization and allocative efficiency.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Fixed cost is 90,000 yuan, variable cost is 8 yuan per unit and monthly capacity is 6,000 units. Calculate unit cost at 50%, 75% and 100% utilization.
2. Two product lines each have fixed cost of 50,000 yuan; sharing costs 80,000 yuan and adds 15,000 yuan in coordination. Calculate scope measure `S` and decide whether to share.
3. A plant raises utilization from 85% to 95%. Unit cost falls only 0.8 yuan, while the defect rate rises from 1% to 3%. Explain why unit cost may understate the true cost.
4. Fixed cost 120,000 yuan, variable cost 6 yuan, price 24 yuan: how does unit profit change when utilization falls from 100% to 80%?
5. Why can 100% capacity utilization be a full-capacity trap? Give three conditions.
6. In 100 words, state the core metric in "Economies of scale, economies of scope and capacity utilization", including its denominator and unit.
7. Write "Economies of scale and scope" and "Capacity utilization" as observable variables and name the time gap between them.
8. Find one rule change in "Cost boundaries of expansion" and explain how it changes sample coverage.
9. In "Economies of Scale, Economies of Scope and Capacity Utilization": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
10. In "Economies of Scale, Economies of Scope and Capacity Utilization": If you switched to an independent source, which order of magnitude would move most, and why?
11. In "Economies of Scale, Economies of Scope and Capacity Utilization": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
12. **Three-sentence explanation.** Explain the central conclusion of "Economies of Scale, Economies of Scope and Capacity Utilization" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
13. **Source comparison.** Compare source [1], Principles of Economics 3e, 7.5 Long-Run Costs and Economies of Scale, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
14. **Source check (advanced).** In "Economies of Scale, Economies of Scope and Capacity Utilization", which claim does registered core source [1] ("Principles of Economics 3e, 7.5 Long-Run Costs and Economies of Scale") support? State the claim and give two checks for the source's currency and definition.
15. **Cross-article synthesis (advanced).** The Related section notes: ECO-008 Production and Cost covers short-run marginal cost and the shutdown point; this article covers long-run average cost and multi-product sharing. Using the core concepts of "Economies of Scale, Economies of Scope and Capacity Utilization", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**14.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 7.5 Long-Run Costs and Economies of Scale" (https://openstax.org/books/principles-economics-3e/pages/7-5-costs-in-the-long-run, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**15.** Reference answer: ECO-008 Production and Cost covers short-run marginal cost and the shutdown point; this article covers long-run average cost and multi-product sharing. In light of the article's core idea: Economies of scale means unit cost falls as output rises; diseconomies of scale means unit cost rises as output expands further [1].  Also state the boundary or counterexample: Use long-run average cost.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-035-01"></div>

<div data-photo="PH-ECO-035-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the definitions of economies and diseconomies of scale, long-run average cost and minimum efficient scale; firm numbers in the text are teaching examples, not real data. |
| [2] Board of Governors of the Federal Reserve System | Used to check that capacity utilization equals the output index divided by the capacity index, and that capacity is sustainable maximum output under a realistic work schedule and normal downtime; a theoretical peak is not treated as capacity. |
| [3] OpenStax | Used to check the definitions of fixed cost, variable cost, average total cost and marginal cost; this article uses them only to build unit-cost examples. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Disaster risk reduction progress score (1-5 scale; 5=best)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “WBL: Enforcement Perceptions Index (scale 0-100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “WBL: Legal Framework Index (scale 0-100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “WBL: Supportive Framework Index (scale 0-100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Merchandise imports from low- and middle-income economies outside region (% of total merchandise imports)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. OpenStax, *Principles of Economics 3e*, 7.5 Long-Run Costs and Economies of Scale. https://openstax.org/books/principles-economics-3e/pages/7-5-costs-in-the-long-run
2. Board of Governors of the Federal Reserve System, *Industrial Production and Capacity Utilization*, G.17 Capacity and Capacity Utilization. https://www.federalreserve.gov/releases/g17/capnotes.htm
3. OpenStax, *Principles of Economics 3e*, 7.3 Costs in the Short Run. https://openstax.org/books/principles-economics-3e/pages/7-3-costs-in-the-short-run
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Disaster risk reduction progress score (1-5 scale; 5=best) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.CLC.DRSK.XQ> (accessed 2026-12-19)
8. World Bank. *WBL: Enforcement Perceptions Index (scale 0-100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GD_WBL_OVL_ENF> (accessed 2026-12-19)
9. World Bank. *WBL: Legal Framework Index (scale 0-100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GD_WBL_OVL_LAW> (accessed 2026-12-19)
10. World Bank. *WBL: Supportive Framework Index (scale 0-100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GD_WBL_OVL_SFR> (accessed 2026-12-19)
11. World Bank. *Merchandise imports from low- and middle-income economies outside region (% of total merchandise imports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.MRCH.OR.ZS> (accessed 2026-12-19)
