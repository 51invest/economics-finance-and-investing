---
lang: en
title: Comparability in Relative Valuation
slug: comparability-in-relative-valuation
summary: >-
  The hard part of relative valuation is comparability, not the multiple: define
  the question and peer set, align dates, capital structure and accounting, then
  explain differences; all example numbers are hypothetical.
---

## Problem and output

Relative valuation infers what a company is worth from how comparable companies are priced. It answers "relative to whom, and at what premium or discount?" The output is a defensible peer set, consistent multiples, adjustments for differences and a range, not a verdict that the stock is cheap or expensive. A multiple only standardizes price; without comparability, precision is misleading.

## Inputs and data requirements

3 to 5 years of statements and segment revenue, geography, customers, accounting policies, share counts, debt and cash for the target and candidate peers; prices on the same date; and a historical or forward earnings basis. Write the screening criteria before looking at multiples. Use filings and notes, and record fiscal year, currency and adjustments. If a peer is a conglomerate, split it by segment or exclude the non-comparable part; do not relax the criteria to enlarge the sample.


The SEC investor guide warns that no single financial statement tells the complete story: the income statement, balance sheet and cash-flow statement have to be read together, and the reporting basis must be checked before two companies are compared [1]. The definitions and calculations of P/E, P/B, P/S and P/CF, together with the point that a multiple reveals little on its own and becomes informative only against peers or its own history, come from the OpenStax business-finance chapter [2].

## Assumptions

All example numbers are hypothetical, use one illustrative currency and ratios are unitless: the target trades at 30, with EPS of 2.0 and P/E of 15.0; 100 shares give a market cap of 3,000; debt is 1,000 and cash is 200, so net debt is 800 and enterprise value (EV) is 3,800; EBITDA is 475, EV/EBITDA is 8.0 and net debt/EBITDA is 1.7. Peer medians are P/E 18.0, EV/EBITDA 7.0 and net debt/EBITDA 0.5. Target growth is 6%; peer growth is 10%.

## Steps

1. Define the question: is this about valuation, growth or capital structure? Different questions require different multiples.
2. Screen peers on business model, customers, geography, size, growth, margins, capital intensity and accounting policy; record why each is included or excluded.
3. Align dates, currency, fiscal year and share counts; adjust non-recurring items under one rule.
4. Build the EV bridge: `EV = market cap + debt + preferred stock + minority interest - cash`; use an EBITDA or EBIT denominator that matches EV.
5. Show the distribution and use the median and range; with a small sample, do not run a regression or pretend precision.
6. Cross-check enterprise value against equity value; the two should reconcile.
7. Explain the differences: how much comes from growth, margin, reinvestment, risk and leverage?
8. Run a counterfactual: if net debt falls from 800 to 200, EV becomes 3,200 and EV/EBITDA about 6.7, reversing the ranking. Spell out the mechanism and its limits: cutting net debt by 600 needs an identified source of funds (for example using free cash flow to repay debt), and holding the share price fixed at the moment of comparison is this article's static assumption, not a proof that it can happen. Interest expense also falls as debt is repaid, so pre-tax income and EPS rise and P/E does not move in step with EV/EBITDA. The interest saved equals the repayment times the average borrowing rate; this article deliberately does not add a rate or a tax rate - readers should substitute their own company's figures. That is this article's editorial judgement, dated 3 November 2026.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-010-chain-title fig-inv-010-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-010-chain-title">Comparability in Relative Valuation: three-stage chain</title>
    <desc id="fig-inv-010-chain-desc">Set the question: Valuation, growth or capital structure; Align conventions: Date, currency and EV bridge; Explain the gap: Growth, margins and risk</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Set the question</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Valuation, growth or capital structure</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Align conventions</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Date, currency and EV bridge</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Explain the gap</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Growth, margins and risk</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Comparability in Relative Valuation — Set the question → Align conventions → Explain the gap. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

P/E of 15.0 versus 18.0 shows roughly a 17% discount; EV/EBITDA of 8.0 versus 7.0 shows roughly a 14% premium. The gap is mainly leverage: target net debt/EBITDA is 1.7 versus 0.5, while target growth is also lower. Neither multiple is "wrong"; they answer different questions. Treating the P/E discount as cheapness would misread capital structure and growth differences as mispricing. If target growth were 10%, the discount might simply compensate for growth; if leverage matched peers, the EV/EBITDA premium would narrow.


Relative valuation writes value as the pricing of a comparable asset divided by a common variable; the comparables must be similar in cash flows, risk and growth, and multiples that disagree have to be explained rather than averaged away — the framework set out in Damodaran’s NYU Stern lecture notes [3].

## Failure conditions

- picking peers after seeing the multiples, or keeping only companies that support the conclusion
- mixing historical and forward bases, fiscal years, currencies or share counts
- different accounting for leases, capitalization, inventory or non-GAAP measures without adjustment
- a negative or near-zero denominator
- a sample so small that the mean hides outliers
- ignoring leverage and comparing P/E across different capital structures
- treating a peer multiple as intrinsic value

## Verification

Recompute each multiple from the annual report; cross-check with EBIT, P/B or P/S; build a sum-of-the-parts view; group the target and peers by growth and margin; use a regression or PEG only when the sample is large enough; finally, test how sensitive the conclusion is to including or excluding a peer.

## Reproduction

The table records company, date, price, shares, market cap, net debt, EV, denominator, multiple, adjustments and reason for inclusion. Formulas: `P/E = price/EPS`; `EV/EBITDA = (market cap + net debt)/EBITDA` (the example assumes no preferred stock or minority interest; otherwise use the full EV bridge in step 4); `net debt/EBITDA = (debt - cash)/EBITDA`. State the period, currency and source for every input.

### Decision sheet: comparable companies, valuation multiples and enterprise value on one table

This portfolio sheet starts with constraints, not views. For “Comparability in Relative Valuation”, ask what the liabilities, horizon, tax base and tradable universe are, and in which account and horizon “comparable companies” and “valuation multiples” are compared. This is a method article: write the inputs, steps and failure conditions in full.

First, the scope of comparable companies: total return or price return, before or after tax, local currency or foreign currency? “treating correlation as causation” usually puts returns from different accounts and horizons into one table. Align currency, fees and rebalancing frequency before ranking.

Next, the relationship between valuation multiples and enterprise value: how much risk budget, correlation, liquidity and trading cost change, and which portfolio line absorbs the effect. If a link is only an assumption, mark it; do not present it as a realised fact.

INV-010: Then, the worked example: copy the currency, fees, rebalancing frequency and original values into one table and recompute, then change one parameter to see whether the result flips. If the result holds only under one assumption, put that assumption in the header; a conclusion that flips with the assumption is a scenario, not an allocation rule.

INV-010: Finally, the refutation: if correlation rises, liquidity falls or after-tax return is eaten by fees, does the advantage of comparable companies survive? Write the switch condition into the sheet, so you know when to trim, switch or do nothing.

INV-010: Bring liabilities and horizon back. Long liabilities with short-duration assets, or floating liabilities with fixed income, can make an “average return” fail at the wrong moment. The sheet needs a cash-flow maturity ladder, not only expected return and volatility.

INV-010: If only one line can survive, keep the rebalancing rule for enterprise value: which signal triggers, how often to check, and the trading-cost cap. Compress the rest, but not this line; it decides whether the allocation can be executed consistently.

INV-010: This sheet is not a one-off exercise. Whenever a new number appears, return to the comparable companies or enterprise value cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

INV-010: When archiving the sheet for “Comparability in Relative Valuation”, write the comparable companies and enterprise value headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

INV-010: How to use the source: see the full citation at the end of the article. It supports the method or scope, not an investment recommendation. Cite author, title, year and access date in full, and do not treat a historical example as future return.

## Boundary case: Net debt falling from 800 to 200 can reverse an EV/EBITDA ranking

Market value is 2,400 and net debt 800, so enterprise value is 3,200. With EBITDA of 400, EV/EBITDA is 8.0. A peer has EBITDA of 400 and EV of 4,000, a multiple of 10.0, so the target looks 20% cheaper. If net debt falls to 200, EV is 2,600 and the multiple 6.5. If the peer's net debt is 1,200 and EV 4,400, its multiple is 11.0. The ranking changes because of capital structure, not operating quality. If tax rates and capital spending differ, EBITDA is not directly comparable either.

The conclusion reverses when the net-debt change has a real funding source: repaying 600 from free cash flow lowers interest expense and raises net income, so P/E and EV/EBITDA do not move together. The boundary is that relative valuation starts with comparability and only then looks at multiples. If net debt, share count, date and accounting conventions are not aligned, the ranking is artificial.

All numbers are teaching assumptions, not a valuation.

## Related

- Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009).
- Related reading: Cash-Flow Valuation: A Research Process (INV-009), The Accounting Equation (FIN-017), Indices and Investment Benchmarks (MKT-005).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Comparability in Relative Valuation: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Comparability in Relative Valuation — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Comparability in Relative Valuation: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The hard part of</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">relative valuatio…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The hard part</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">of relative</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">valuation is</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">comparability,</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not the multiple…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">The table records…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The table</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">records company,</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> date, price,</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shares, market…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">to 5 years of</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">statements and…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">to 5 years of</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">statements and</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">segment revenue,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> geography,</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">customers…</text>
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
  <figcaption>Figure 2: Comparability in Relative Valuation — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Comparability in Relative Valuation: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Comparability in Relative Valuation: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">picking peers after seeing</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the multiples, or keeping</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">only companies that support</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the conclusion mixing…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Relative valuation infers</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">what a company is worth</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">from how comparable</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">companies are priced.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Comparability in Relative Valuation — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Comparability in Relative Valuation: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Comparability in Relative Valuation: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The hard part of</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">relative valuation…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">picking peers after</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">seeing the multiples…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Relative valuation infers what</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a company is worth from how…</text>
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
  <figcaption>Figure 4: Comparability in Relative Valuation — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept.** Why can P/E and EV/EBITDA rank the same pair of companies in opposite orders?
2. **Calculation.** With the example, what are the target's P/E, EV/EBITDA and net debt/EBITDA?
3. **Applicability.** A peer keeps leases off-balance-sheet. How should you adjust?
4. In 100 words, state the core metric in "Comparability in Relative Valuation", including its denominator and unit.
5. Write "comparable companies" and "valuation multiples" as observable variables and name the time gap between them.
6. Find one rule change in "enterprise value" and explain how it changes sample coverage.
7. In "Comparability in Relative Valuation": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Comparability in Relative Valuation": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Comparability in Relative Valuation": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Comparability in Relative Valuation". Explain what evidence each type of claim would need to stand.
11. In "Comparability in Relative Valuation": **Source comparison.** Compare source [1], Beginners' Guide to Financial Statement, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Comparability in Relative Valuation", which claim does registered core source [1] ("Beginners' Guide to Financial Statement") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009). Using the core concepts of "Comparability in Relative Valuation", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** P/E looks only at equity value and net income and is affected by leverage; EV/EBITDA puts debt and cash into EV and uses a denominator shared by all capital providers, so leverage differences can reverse the ranking.

**2.** 15.0; 8.0; 1.7.

**3.** Capitalize the lease liabilities and adjust both EV and EBITDA (or use EBITDAR consistently) for all companies under one rule.

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Beginners' Guide to Financial Statement" (https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Cash-Flow Valuation: A Research Process (INV-009). In light of the article's core idea: The hard part of relative valuation is comparability, not the multiple: define the question and peer set, align dates, capital structure and accounting, then explain differences; all exampl… Also state the boundary or counterexample: The hard part of relative valuation is comparability, not the multiple: define the question and peer set, align dates, capital structure and accounting, then explain differences; all exampl… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-010-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | The guide stresses that no single financial statement tells the complete story and that the income statement, balance sheet and cash flow statement must be read together; comparing companies therefore requires checking statement bases, not just one number. |
| [2] OpenStax | The section defines P/E, P/B, P/S and P/CF multiples and their calculations, states that a multiple alone reveals little and becomes useful only when compared with industry peers or history, and explains that multiples standardize different prices and earnings levels. |
| [3] Aswath Damodaran, NYU Stern School of Business | The page explains that relative valuation derives value from the pricing of comparable assets standardized by a common variable; comparables should be similar in cash flows, risk and growth, are often defined as peer companies, and require controls for differences and for conflicting results across multiples. |
| [4] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Netherlands to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, USAID to Afghanistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, KfW to Ethiopia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Portugal to Mozambique (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statement.” <https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide> (accessed 2026-10-30)
2. OpenStax. “Principles of Finance 2e, 11.1 Multiple Approaches to Stock Valuation.” <https://openstax.org/books/principles-finance-2e/pages/11-1-multiple-approaches-to-stock-valuation> (accessed 2026-10-30)
3. Aswath Damodaran. “Intrinsic vs Relative Value.” <https://pages.stern.nyu.edu/~adamodar/New_Home_Page/littlebook/intrinsicvsrelative.htm> (accessed 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, Netherlands to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_MOZ.TOTA.AID.NLD> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, USAID to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.12_AFG.TOTA.AID.USAID> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, KfW to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.12_ETH.TOTA.AID.KFW> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, Portugal to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.12_MOZ.TOTA.AID.PRT> (accessed 2026-12-19)
