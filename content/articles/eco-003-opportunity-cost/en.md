---
lang: en
title: Opportunity Cost and Sunk Cost
slug: opportunity-cost
summary: >-
  Opportunity cost measures the value of the next-best alternative; a sunk cost
  is already unrecoverable and should not keep driving the next decision.
---


> By the end of this article, you can price a choice against its next-best alternative, separate accounting from economic profit, and make a forward-looking decision when money is already sunk.

## Definition

**Opportunity cost** is the value of the next-best alternative forgone when a choice is made. It is not the same as money already paid, and it may not appear in accounting records. OpenStax's *Principles of Economics 3e* defines it in the same terms (paraphrased here, not quoted verbatim); Econlib's entry stresses that a resource is valued by its best alternative use.

A **sunk cost**, by contrast, is an expense that has already occurred and cannot be recovered. Whether the decision maker continues or stops, that expense will not change, so it should not justify the next marginal decision.

## Intuition

Suppose you have two hours on Friday evening. You can study statistics or take a paid shift. The shift pays ¥200. If you study, the opportunity cost includes the ¥200 of forgone income and possibly less rest. If you take the shift, the opportunity cost includes the long-run benefit of studying. Neither option is free; they differ in what is given up.

The example also shows that opportunity cost is not only money. Time, attention, an owned building, and owned funds all have alternative uses. Valuing those uses makes the real cost of each option comparable.

## Formal expression

- Explicit cost: money actually paid to an outside party.
- Implicit cost: income forgone by using an owned resource, such as rent on an owned building or the owner's wage.
- Economic cost = explicit cost + implicit cost.
- Economic profit = total revenue - economic cost.
- Accounting profit = total revenue - explicit cost.

Therefore:

<div class="formula" role="math" aria-label="Economic profit equals total revenue minus explicit cost minus implicit cost">Economic profit = total revenue - explicit cost - implicit cost</div>

A budget constraint can be written with a simple model. Suppose 40 hours are available each week, the market wage is ¥100 per hour, hours worked are `h_w`, and hours studied are `h_s`:

<div class="formula" role="math" aria-label="Hours worked plus hours studied is at most forty; income equals one hundred times hours worked">h_w + h_s ≤ 40, income = 100 × h_w</div>

In this simplified model, one more hour of study has an opportunity cost of ¥100 in forgone wages. The long-run return to study, risk, and preferences are not included and must be stated separately.

## When it applies

1. **Use the next-best alternative only.** Opportunity cost is not the sum of every option not chosen. When several alternatives exist, the relevant value is normally the highest-valued one.
2. **Compare future increments affected by the choice.** An expense that has already occurred and cannot be recovered does not change with the current decision; it is a sunk cost.
3. **Do not treat non-monetary benefits as zero.** Health, learning, risk, and leisure have value. When they cannot be monetized, state the comparison basis rather than pretending they do not exist.
4. **Market prices are not always available.** Owned assets, regulated prices, or missing markets require estimates from rent, shadow prices, or replacement cost, with assumptions made explicit.

## Worked example

A small shop operates in a building it owns. Suppose the building could be rented for ¥8,000 per month. The shop's monthly revenue is ¥30,000 and its explicit costs are ¥20,000.

| Item | Amount (¥ per month) |
| --- | ---: |
| Shop revenue | 30,000 |
| Explicit costs | 20,000 |
| Forgone rent (implicit cost) | 8,000 |
| Accounting profit | 10,000 |
| Economic profit | 2,000 |

Amounts are in yuan (¥). Accounting profit is `30,000 - 20,000 = 10,000`; economic profit is `30,000 - 20,000 - 8,000 = 2,000`. If comparable nearby space rents for 15,000, economic profit becomes `-5,000`: the shop still reports an accounting profit, but it is worse than renting out the space once the opportunity cost is included.

The rent figures are illustrative assumptions, not observed market data for a particular location.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-budget-title-en fig-budget-desc-en" viewBox="0 0 420 260" width="100%">
    <title id="fig-budget-title-en">Study and work combinations under a budget constraint</title>
    <desc id="fig-budget-desc-en">The horizontal axis shows weekly study hours and the vertical axis shows weekly work hours, with forty hours in total. Combination A is ten study hours and thirty work hours; combination B is twenty study hours and twenty work hours. Moving from A to B adds ten study hours and removes ten work hours.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="30" x2="60" y2="210"></line>
      <line x1="60" y1="165" x2="380" y2="165" stroke-dasharray="3 4"></line>
      <line x1="60" y1="120" x2="380" y2="120" stroke-dasharray="3 4"></line>
      <line x1="60" y1="75" x2="380" y2="75" stroke-dasharray="3 4"></line>
      <line x1="140" y1="30" x2="140" y2="210" stroke-dasharray="3 4"></line>
      <line x1="220" y1="30" x2="220" y2="210" stroke-dasharray="3 4"></line>
      <line x1="300" y1="30" x2="300" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <line x1="60" y1="30" x2="380" y2="210" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="140" cy="75" r="4" fill="var(--accent)"></circle>
    <circle cx="220" cy="120" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="52" y="225">0</text>
      <text x="136" y="225">10</text>
      <text x="216" y="225">20</text>
      <text x="296" y="225">30</text>
      <text x="376" y="225">40</text>
      <text x="195" y="245">Study hours per week</text>
      <text x="18" y="125" transform="rotate(-90 18 125)">Work hours per week</text>
      <text x="150" y="66">A (10, 30)</text>
      <text x="234" y="112">B (20, 20)</text>
    </g>
  </svg>
  <figcaption>Figure 1: Study and work combinations under a simplified 40-hour budget constraint. The figure represents a time constraint only; it is not an estimate of real wages, preferences, or returns to study.</figcaption>
</figure>

Data table:

| Combination | Study hours | Work hours | Wages earned (¥) |
| --- | ---: | ---: | ---: |
| A | 10 | 30 | 3,000 |
| B | 20 | 20 | 2,000 |
| Change from A to B | +10 | -10 | -1,000 |

The table lists wages **earned** in each combination, not wages forgone. Moving from A to B adds 10 study hours and cuts pay from ¥3,000 to ¥2,000; the ¥1,000 no longer earned is what those 10 hours give up in this example, and that is the opportunity cost.

## Common mistakes

**“Free” means no cost.** Free activities still consume time, attention, and queueing opportunities that could be used elsewhere.

**Sunk cost is opportunity cost.** It is not. A non-refundable movie ticket does not change because you stay to the end. Whether to stay should compare the value of the remaining 90 minutes in “finish the film” versus “leave and do something else.” Arkes and Blumer found that people often continue a course of action because of prior investment, even when that investment cannot be recovered; this is the sunk cost effect [3].

**A positive accounting profit means the activity is worth continuing.** Accounting profit does not deduct the opportunity cost of owned resources. Positive economic profit means the use is at least as good as its next-best alternative.

**A larger opportunity cost is always worse.** Opportunity cost is the price of a choice, not the loss itself. Compare the net benefits of alternatives rather than staring at one cost figure.

## Figures in plain language

The three figures below do not repeat the definitions. They show how the money is peeled away layer by layer, why a sunk cost should stay out of the next branch, and where accounting profit and economic profit diverge.

<figure>
  <svg role="img" aria-labelledby="fig-oc-waterfall-title-en fig-oc-waterfall-desc-en" viewBox="0 0 440 280" width="100%">
    <title id="fig-oc-waterfall-title-en">A shop's revenue-to-economic-profit waterfall</title>
    <desc id="fig-oc-waterfall-desc-en">Starting from monthly revenue of 30,000 yuan, subtract 20,000 of explicit cost to leave 10,000 of accounting profit; subtract 8,000 of forgone rent to leave 2,000 of economic profit. The vertical scale is about four pixels per 1,000 yuan; all amounts are illustrative.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">From 30,000 revenue to 2,000 economic profit</text>
    <line x1="20" y1="240" x2="420" y2="240" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="50" y="120" width="50" height="120" fill="var(--accent)" opacity="0.85"/>
    <rect x="130" y="120" width="50" height="80" fill="var(--gold)" opacity="0.65"/>
    <rect x="210" y="200" width="50" height="32" fill="var(--gold)" opacity="0.65"/>
    <rect x="290" y="232" width="50" height="8" fill="var(--accent)" opacity="0.85"/>
    <line x1="100" y1="200" x2="130" y2="200" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="180" y1="232" x2="210" y2="232" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="260" y1="232" x2="290" y2="232" stroke="var(--muted)" stroke-width="1" stroke-dasharray="3 3"/>
    <line x1="50" y1="200" x2="290" y2="200" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 4"/>
    <g font-family="inherit" font-size="10.5" fill="var(--text)">
      <text x="75" y="112" text-anchor="middle">30,000</text>
      <text x="155" y="112" text-anchor="middle">−20,000</text>
      <text x="235" y="192" text-anchor="middle">−8,000</text>
      <text x="315" y="224" text-anchor="middle">2,000</text>
    </g>
    <g font-family="inherit" font-size="9.5" fill="var(--muted)">
      <text x="75" y="258" text-anchor="middle">Revenue</text>
      <text x="155" y="258" text-anchor="middle">Explicit cost</text>
      <text x="235" y="258" text-anchor="middle">Forgone rent</text>
      <text x="315" y="258" text-anchor="middle">Economic profit</text>
      <text x="284" y="196" fill="var(--secondary)">Accounting profit 10,000</text>
      <text x="20" y="276" text-anchor="start">Unit: yuan per month; illustrative assumptions, not an actual shop.</text>
    </g>
  </svg>
  <figcaption>Figure 2: Cost pass-through for the same shop, from 30,000 yuan of monthly revenue to 2,000 yuan of economic profit. Explicit cost of 20,000 is deducted first, leaving accounting profit of 10,000; forgone rent of 8,000 is then deducted, leaving economic profit of 2,000. Unit: yuan per month; figures are illustrative assumptions, not observed shop data.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-oc-sunk-tree-title-en fig-oc-sunk-tree-desc-en" viewBox="0 0 440 250" width="100%">
    <title id="fig-oc-sunk-tree-title-en">A paid ticket is sunk and stays outside the decision</title>
    <desc id="fig-oc-sunk-tree-desc-en">The ticket has already been paid and cannot be refunded, so it is a sunk cost outside the branch. The only branch compares the value of spending the remaining 90 minutes finishing the film with the value of leaving to do something else: finish if the former is higher, leave if the latter is higher.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The ticket is already paid; it does not belong in this branch</text>
    <rect x="20" y="40" width="400" height="42" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="36" y="58" font-size="10" fill="var(--secondary)" font-family="inherit">Ticket bought, non-refundable: the payment is unchanged either way.</text>
    <text x="36" y="73" font-size="10" font-weight="650" fill="var(--gold)" font-family="inherit">It is sunk, not an incremental cost of the next choice.</text>
    <line x1="220" y1="82" x2="220" y2="104" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M216 101 L220 105 L224 101" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="40" y="106" width="360" height="42" rx="8" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="124" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Remaining 90 minutes: finish the film vs leave for something else</text>
    <text x="220" y="140" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Compare future increments only, not the money already spent.</text>
    <line x1="150" y1="148" x2="110" y2="176" stroke="var(--border)" stroke-width="1.5"/>
    <line x1="290" y1="148" x2="330" y2="176" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="30" y="178" width="160" height="42" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="110" y="196" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Finishing is worth more</text>
    <text x="110" y="211" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stay; do not use the ticket price as a reason</text>
    <rect x="250" y="178" width="160" height="42" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="330" y="196" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Leaving is worth more</text>
    <text x="330" y="211" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Leave; the ticket money is lost either way</text>
    <text x="20" y="242" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Decision path; 90 minutes and ticket price are everyday assumptions.</text>
  </svg>
  <figcaption>Figure 3: The ticket is already paid and non-refundable, so it is a sunk cost outside the tree. The only comparison is the future value of the remaining 90 minutes: stay if finishing is worth more than leaving, leave if the alternative is worth more. Decision-path illustration; time and ticket price are everyday assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-oc-profit-matrix-title-en fig-oc-profit-matrix-desc-en" viewBox="0 0 440 250" width="100%">
    <title id="fig-oc-profit-matrix-title-en">Two profit ledgers for the same shop</title>
    <desc id="fig-oc-profit-matrix-desc-en">The accounting ledger subtracts 20,000 of explicit cost from 30,000 revenue and shows 10,000. The economic ledger also subtracts 8,000 of forgone rent and shows 2,000. The gap is 8,000 yuan per month; all amounts are illustrative.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Same shop, two ledgers: 8,000 yuan apart</text>
    <line x1="220" y1="42" x2="220" y2="218" stroke="var(--border)" stroke-width="1"/>
    <text x="110" y="62" font-size="10.5" font-weight="650" text-anchor="middle" fill="var(--accent)" font-family="inherit">Accounting profit</text>
    <text x="330" y="62" font-size="10.5" font-weight="650" text-anchor="middle" fill="var(--accent)" font-family="inherit">Economic profit</text>
    <g font-family="inherit" font-size="9.5" fill="var(--secondary)">
      <text x="30" y="90">Revenue 30,000</text>
      <text x="30" y="116">− Explicit cost 20,000</text>
      <text x="30" y="142">= 10,000</text>
      <text x="250" y="90">Revenue 30,000</text>
      <text x="250" y="116">− Explicit cost 20,000</text>
      <text x="250" y="142">− Implicit cost 8,000</text>
      <text x="250" y="168">= 2,000</text>
    </g>
    <rect x="30" y="154" width="160" height="34" rx="6" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="110" y="175" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Only cash paid to outside parties</text>
    <rect x="250" y="180" width="160" height="34" rx="6" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="330" y="201" font-size="9" text-anchor="middle" fill="var(--text)" font-family="inherit">Also the best alternative use of owned resources</text>
    <text x="20" y="240" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: yuan per month; figures are illustrative assumptions.</text>
  </svg>
  <figcaption>Figure 4: For the same shop, accounting profit deducts only 20,000 of explicit cost and shows 10,000; economic profit also deducts 8,000 of forgone rent and shows 2,000. The two ledgers differ by 8,000 yuan per month; figures are illustrative.</figcaption>
</figure>

### Decision sheet: opportunity cost, sunk cost and budget constraint on one table

This sheet does not repeat the definition of “Opportunity Cost and Sunk Cost”. It puts “opportunity cost”, “sunk cost” and “budget constraint” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in opportunity cost would move budget constraint? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of opportunity cost first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between opportunity cost and sunk cost? ““Free” means no cost.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from sunk cost to budget constraint. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-003: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-003: Write the refutation. If opportunity cost rises and budget constraint does not move as expected, sunk cost may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-003: Bring the institution back. opportunity cost is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-003: If only one line can survive, keep the threshold for budget constraint: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-003: This sheet is not a one-off exercise. Whenever a new number appears, return to the opportunity cost or budget constraint cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-003: When archiving the sheet for “Opportunity Cost and Sunk Cost”, write the opportunity cost and budget constraint headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-003: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- Economics station: [back to the station](../../)
- Continue with: What economics studies (ECO-001), Scarcity and choice (ECO-002), and Margin and incentives (ECO-004).
- The topic connects to budget constraints, production and cost, economic profit, and cost definitions in research methods.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. **Concept check.** Which of the following are opportunity costs? A. A non-refundable course fee already paid; B. Wages forgone by starting a business; C. Rent forgone by using an owned office; D. Advertising spending from last month.
2. **Calculation.** The hourly wage is ¥80 and 20 hours are available in a week. What income is forgone by choosing 5 additional hours of study? What else must be compared to judge whether the choice is worthwhile?
3. **Conditions.** Why should a sunk cost not affect a marginal decision about whether to continue? Explain using “future increments.”
4. In 100 words, state the core metric in "Opportunity Cost and Sunk Cost", including its denominator and unit.
5. Write "opportunity cost" and "sunk cost" as observable variables and name the time gap between them.
6. Find one rule change in "budget constraint" and explain how it changes sample coverage.
7. In "Opportunity Cost and Sunk Cost": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Opportunity Cost and Sunk Cost": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Opportunity Cost and Sunk Cost": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "opportunity cost".
11. **Counterfactual arithmetic.** Choose one key parameter in "Opportunity Cost and Sunk Cost", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Opportunity Cost and Sunk Cost", which claim does registered core source [1] ("Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget Constraint") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Continue with: What economics studies (ECO-001), Scarcity and choice (ECO-002), and Margin and incentives (ECO-004). Using the core concepts of "Opportunity Cost and Sunk Cost", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** B and C. A and D are expenses that have already occurred and cannot be recovered; they are sunk costs. They may affect psychology, but they are not the value of a current next-best alternative.

**2.** Forgone income is `5 × 80 = 400` yuan. One must also compare the future benefits of study, their probability, the value of time, and uncertainty. The ¥400 is only the current monetary opportunity cost, not a complete conclusion.

**3.** Because the sunk cost does not change whether one continues or stops. A marginal decision compares the future incremental benefits and costs of continuing versus stopping. Including a sunk cost lets an unrecoverable expense influence a choice that should be judged on its own forward-looking terms.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 2.1 How Individuals Make Choices Based on Their Budget Constraint" (https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Continue with: What economics studies (ECO-001), Scarcity and choice (ECO-002), and Margin and incentives (ECO-004). In light of the article's core idea: Opportunity cost is the value of the next-best alternative forgone when a choice is made.  Also state the boundary or counterexample: Use the next-best alternative only.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-003-01"></div>

<div data-photo="PH-ECO-003-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Opportunity cost is the value of the next-best alternative; a budget constraint represents affordable combinations. |
| [2] The Concise Encyclopedia of Economics, Liberty Fund (Econlib) | Opportunity cost is measured by the best alternative use of a resource, so decisions compare alternatives. |
| [3] Organizational Behavior and Human Decision Processes, 35(1), 124–140 | People may continue a course of action because of prior irreversible investments. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Agriculture, forestry, and fishing, value added (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Primary government expenditures as a proportion of original approved budget (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Average transaction cost of sending remittances to a specific country (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Average transaction cost of sending remittances from a specific country (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Middle Class ($10-50 a day) Headcount” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Self-Employed (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. OpenStax. *Principles of Economics 3e*, “2.1 How Individuals Make Choices Based on Their Budget Constraint.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint> (accessed 2026-10-30)
2. Henderson, David R. “Opportunity Cost.” *The Concise Encyclopedia of Economics*, Liberty Fund (Econlib), 2018. <https://www.econlib.org/library/Enc/OpportunityCost.html> (accessed 2026-10-30)
3. Arkes, Hal R., and Catherine Blumer. “The Psychology of Sunk Cost.” *Organizational Behavior and Human Decision Processes* 35, no. 1 (1985): 124–140. <https://doi.org/10.1016/0749-5978(85)90049-4> (accessed 2026-10-30)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Agriculture, forestry, and fishing, value added (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NV.AGR.TOTL.ZS> (accessed 2026-12-19)
8. World Bank. *Primary government expenditures as a proportion of original approved budget (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GF.XPD.BUDG.ZS> (accessed 2026-12-19)
9. World Bank. *Average transaction cost of sending remittances to a specific country (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.RMT.COST.IB.ZS> (accessed 2026-12-19)
10. World Bank. *Average transaction cost of sending remittances from a specific country (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.RMT.COST.OB.ZS> (accessed 2026-12-19)
11. World Bank. *Middle Class ($10-50 a day) Headcount — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.HCount.Mid10to50> (accessed 2026-12-19)
12. World Bank. *Self-Employed (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.SelfEmp.All> (accessed 2026-12-19)
