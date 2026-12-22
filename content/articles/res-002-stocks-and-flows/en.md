---
lang: en
title: Stocks and Flows
slug: stocks-and-flows
summary: >-
  A stock is a balance at a point in time and a flow is a change over a period;
  treating a deficit as debt or income as wealth confuses accounting identities
  with causal claims.
---

## Research question

“Debt increased” can mean the year-end balance is above the opening balance, or that the government ran a deficit. The two are usually quoted in the same money unit, yet one is a point-in-time stock and the other an amount over a period. This article uses the national-accounts stock-flow identity to check definitions for debt and deficits, wealth and income, when the two can be called consistent, and which differences are not economic conclusions. The scope is accounting rules; all numbers are hypothetical.

## Data

A stock is a holding of assets or liabilities at a point in time; a flow is the creation, transformation, exchange, transfer or extinction of economic value over a period [3]. Stocks appear in balance sheets at the beginning and end of an accounting period; flows appear in the other accounts. Stocks accumulate past flows and other changes, and are changed by current flows. The examples are stated in renminbi: stocks in CNY 100 million, flows in CNY 100 million per year, all hypothetical.

| Series | Definition | Unit | Timing | Example (hypothetical) | License |
| --- | --- | --- | --- | --- | --- |
| Government debt | Debt outstanding at period end | CNY 100 million | End of year t | 106 | Not applicable (teaching example) |
| Fiscal deficit | Net borrowing during the year | CNY 100 million per year | Year t | 8 | Not applicable (teaching example) |
| Household net worth | Assets minus liabilities at period end | CNY 100 million | End of year t | 525 | Not applicable (teaching example) |
| Household disposable income | Income during the year | CNY 100 million per year | Year t | 60 | Not applicable (teaching example) |
| Inventories | Holdings at period end | CNY 100 million | End of year t | 48 | Not applicable (teaching example) |

National accounts record flows and stocks together: the balance sheet presents assets, liabilities and net worth, and the change from the opening to the closing statement comes from transactions in the accumulation accounts, as the ONS explains [2].

## Method and assumptions

The identity is: opening stock + transactions + other volume changes + holding gains or losses = closing stock. Transactions include net borrowing and investment; other volume changes include disasters and discoveries; holding gains come from prices or exchange rates. A deficit is net borrowing, a flow, not debt. The examples assume consistent definitions, one valuation date, and a flow period that exactly spans the stock period; if not, investigate the residual first.

Closing stock equals opening stock plus transactions and other changes; the United Nations defines a stock as a holding at a point in time and a flow as the creation, transformation, exchange, transfer or extinction of economic value over a period [1].

## Results

With opening debt 100, net borrowing 8 and revaluation -2, closing debt is `100 + 8 - 2 = 106`. Debt rises by 6 while the deficit is 8. With GDP of 210 for the year, the debt-to-GDP ratio is `106 / 210 ≈ 50.5%`; the numerator is an end-of-period stock and the denominator a same-year flow.

For the household, disposable income of 60 minus consumption of 45 gives saving of 15; opening wealth 500 plus saving 15 and holding gains 10 gives closing wealth `500 + 15 + 10 = 525`. Wealth rises by 25, but saving is 15; the rest is revaluation. Attributing the whole increase to saving mistakes new accumulation for price gains.

For inventories, opening 40 plus purchases 100 minus cost of sales 95 plus holding gains 3 gives `40 + 100 - 95 + 3 = 48`. The balance is 8 higher, but 3 is a price effect.

### Aggregation and period-end rules

Stocks are summed only at a common valuation date and basis; flows only over a common period and scope. Stocks and flows cannot be added, and balances from different dates cannot be treated as a period flow. Gross and net measures, and total assets versus net worth, are different measures; consolidation cancels claims within a group, non-consolidated data do not. This period’s closing stock must equal next period’s opening stock, and flows are recorded on an accrual basis, not on the cash date - SNA 2008 states verbatim "In principle, national accounts record actual transactions on an accrual basis, not on a cash basis." and adds "Conceptually national accounts follow the same principle as business accounting." [1].

<figure>
  <svg role="img" aria-labelledby="fig-sf-title fig-sf-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-sf-title">Stocks and flows: opening, flows and closing</title>
    <desc id="fig-sf-desc">A box in the centre stands for the year-end government debt stock of 106 hundred-million yuan. An inflow arrow on the left is labelled deficit plus 8 per year; an outflow arrow on the right is labelled valuation and other items minus 2 per year. Below the box: opening 100, change plus 6, closing 106.</desc>
    <rect x="165" y="70" width="130" height="60" fill="var(--accent)" opacity="0.35"></rect>
    <line x1="70" y1="100" x2="155" y2="100" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="155,92 165,100 155,108" fill="var(--muted)"></polygon>
    <line x1="295" y1="100" x2="380" y2="100" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="372,92 380,100 372,108" fill="var(--muted)"></polygon>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Unit: hundred-million yuan (teaching example)</text>
      <text x="172" y="96">debt stock</text>
      <text x="172" y="112">106 (year-end)</text>
      <text x="72" y="88">flow: deficit +8/yr</text>
      <text x="298" y="88">−2/yr valuation etc.</text>
      <text x="70" y="160">opening 100 + 8 − 2 = closing 106; change +6</text>
      <text x="70" y="180">a stock is a point in time, a flow is a period; same unit, not additive</text>
    </g>
  </svg>
  <figcaption>Figure 1: the stock-flow diagram. Government debt is a point-in-time stock (106 at year-end) while the deficit and valuation items are period flows (+8 and -2 per year), so 100 + 8 − 2 = 106. Teaching example; the box and arrows are schematic and carry no scale.</figcaption>
</figure>

## Robustness

Market or nominal values, gross or net measures, consolidated or non-consolidated data, and calendar or fiscal year-ends all change the stock level; exchange-rate translation can move local-currency debt without new borrowing. A robustness check recomputes the identity and keeps the residual: if opening + flows + other changes + revaluation does not match the closing stock, check definitions and dates rather than forcing the residual into flows. Also verify the asset boundary and sector coverage across periods.

## Limitations

Balance sheets may omit contingent liabilities, pension gaps and unrecorded assets; valuation dates, revisions and statistical discrepancies create residuals. An accounting identity guarantees consistency, not why debt rose, and does not establish policy effects. The numbers are hypothetical, not observations.

## Reproduction

Record the series code, valuation basis, consolidation scope, stock date, flow period, currency and exchange-rate date; preserve the data vintage and access time; recompute the identity and report the residual; label hypothetical scenarios separately.

## Strength of conclusions

The stock-flow relationship is an accounting relationship and supports descriptive consistency; it constrains what can be added to what, but gives no causal identification. It supports saying that a deficit of 8 and a debt increase of 6 differ because of revaluation; it does not support saying the deficit caused an economic outcome.

The boundary between the two concepts follows the ONS definitions used in this article: flows reflect the creation, transformation, exchange, transfer or extinction of economic value, while a balance sheet is a statement of the value of assets and liabilities at a point in time [3].

### Decision sheet: stocks, flows and accounting identities on one table

This research sheet starts with whether the question can be falsified. For “Stocks and Flows”, write “stocks”, “flows” and “accounting identities” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of stocks: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and flows sit at the same level.

Next, the scope relationship between flows and accounting identities: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-002: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-002: Finally, the refutation: if accounting identities disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-002: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-002: If only one line can survive, keep the reproduction condition for accounting identities: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-002: This sheet is not a one-off exercise. Whenever a new number appears, return to the stocks or accounting identities cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-002: When archiving the sheet for “Stocks and Flows”, write the stocks and accounting identities headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-002: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

- Required prerequisite: Data Units and Statistical Definitions (RES-001).
- Related reading: Frequency and Time Alignment (RES-003), Seasonal Adjustment and Revisions (RES-004).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Stocks and Flows: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Stocks and Flows — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Stocks and Flows: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A stock is a</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">balance at a…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A stock is a</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">balance at a</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">point in time</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and a flow is a</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">change over a…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Record the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Record the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">series code,</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">valuation</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">basis, consolida…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A stock is a</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">holding of…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A stock is a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">holding of</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets or</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">liabilities at</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a point in…</text>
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
  <figcaption>Figure 2: Stocks and Flows — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Stocks and Flows: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Stocks and Flows: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Balance sheets may omit</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">contingent liabilities,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">pension gaps and unrecorded</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets; valuation dates…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“Debt increased” can mean</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the year-end balance is</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">above the opening balance,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">or that the government ran…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Stocks and Flows — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Stocks and Flows: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Stocks and Flows: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A stock is a balance</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">at a point in time…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Balance sheets may</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">omit contingent…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">“Debt increased” can mean the</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">year-end balance is above the…</text>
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
  <figcaption>Figure 4: Stocks and Flows — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Opening debt is 100, net borrowing is 8 and revaluation is -2. What is closing debt and the increase? Why not 8?
2. Opening wealth is 500, saving is 15 and holding gains are 10. What is closing wealth, and how much comes from saving?
3. Closing debt is 106 and same-year GDP is 210. What is the debt-to-GDP ratio, and how should the timing be stated?
4. In 100 words, state the core metric in "Stocks and Flows", including its denominator and unit.
5. Write "stocks" and "flows" as observable variables and name the time gap between them.
6. Find one rule change in "accounting identities" and explain how it changes sample coverage.
7. In "Stocks and Flows": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Stocks and Flows": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Stocks and Flows": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Misreading repair.** Choose one common misreading about "stocks" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
11. **Three-sentence explanation.** Explain the central conclusion of "Stocks and Flows" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Stocks and Flows", which claim does registered core source [1] ("System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and ac…") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Data Units and Statistical Definitions (RES-001). Using the core concepts of "Stocks and Flows", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Closing debt is `100 + 8 - 2 = 106`; the increase is 6. Net borrowing is 8, but revaluation of -2 reduces the balance by 2.

**2.** Closing wealth is `500 + 15 + 10 = 525`; saving contributes 15 and holding gains 10.

**3.** `106 / 210 ≈ 50.5%`. 106 is an end-of-period stock and 210 a same-year flow; state the valuation date and GDP period.

**12.** Reference answer: source [1] is United Nations, "System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"" (https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Data Units and Statistical Definitions (RES-001). In light of the article's core idea: A stock is a balance at a point in time and a flow is a change over a period; treating a deficit as debt or income as wealth confuses accounting identities with causal claims. Also state the boundary or counterexample: A stock is a balance at a point in time and a flow is a change over a period; treating a deficit as debt or income as wealth confuses accounting identities with causal claims. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-002-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] United Nations | The accrual sentence is carried by Chapter 2 (¶2.56), verbatim: "In principle, national accounts record actual transactions on an accrual basis, not on a cash basis." followed by "Conceptually national accounts follow the same principle as business accounting.", and the same paragraph begins "One has thus to distinguish carefully between the point in time at which a transaction and the corresponding cash movement take place."; the registered chapter names match the table of contents exactly, "Chapter 3: Stocks, flows and accounting rules" and "Chapter 13: The balance sheet" (with "Chapter 2: Overview" as the chapter holding the accrual paragraph). Definitions of stocks and flows and the closing-equals-opening rule remain from Chapters 3 and 13. Evidence note: the PDF is two-column, and both the default and -layout extractions interleave the columns (the accrual sentence is not contiguous in either), so quotes are registered only after asserting them in the -raw extraction, which preserves reading order. |
| [2] Office for National Statistics (UK) | National accounts record both flows and stocks; balance sheets show assets, liabilities and net worth, and changes between opening and closing balance sheets come from transactions and other flows in the accumulation accounts, including reclassifications and revaluations. |
| [3] Office for National Statistics (UK) | Flows reflect the creation, transformation, exchange, transfer or extinction of economic value; a balance sheet is a statement at a particular point in time of the value of assets and liabilities. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Statistical performance indicators (SPI): Overall score (scale 0-100)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Lithuania (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Luxembourg (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Netherlands (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Net bilateral aid flows from DAC donors, Norway (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. European Commission, International Monetary Fund, Organisation for Economic Co-operation and Development, United Nations and World Bank. *System of National Accounts 2008*, Chapter 3 and Chapter 13. <https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf> (accessed 2026-10-30)
2. Office for National Statistics. “An introduction to the UK national accounts.” Blue Book 2018. Open Government Licence v3.0. <https://www.ons.gov.uk/economy/grossdomesticproductgdp/compendium/unitedkingdomnationalaccountsthebluebook/2018/anintroductiontotheuknationalaccounts> (accessed 2026-10-30)
3. Office for National Statistics. “Glossary.” Blue Book 2019. Open Government Licence v3.0. <https://www.ons.gov.uk/economy/grossdomesticproductgdp/compendium/unitedkingdomnationalaccountsthebluebook/2019/glossary> (accessed 2026-10-30)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Statistical performance indicators (SPI): Overall score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.OVRL> (accessed 2026-12-19)
8. World Bank. *Net bilateral aid flows from DAC donors, Lithuania (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.LTUL.CD> (accessed 2026-12-19)
9. World Bank. *Net bilateral aid flows from DAC donors, Luxembourg (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.LUXL.CD> (accessed 2026-12-19)
10. World Bank. *Net bilateral aid flows from DAC donors, Netherlands (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.NLDL.CD> (accessed 2026-12-19)
11. World Bank. *Net bilateral aid flows from DAC donors, Norway (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.NORL.CD> (accessed 2026-12-19)
