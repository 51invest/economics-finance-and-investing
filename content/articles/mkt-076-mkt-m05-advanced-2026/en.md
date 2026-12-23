---
lang: en
title: "Fund Structures: Advanced Topic on \"Open-End and Closed-End Funds\" and \"Public and Private Funds\""
slug: mkt-m05-advanced-2026
summary: "This advanced case compares open-end and closed-end funds, public and private vehicles, in terms of redemption mechanics, pricing and access constraints, and how liquidity mismatch and governance affect investors."
---

## Definition

Public mutual funds raise money from the general public under strict disclosure and diversification rules, while private funds cater to qualified investors with higher minimums and lighter disclosure. Open-end funds usually redeem at daily net asset value, closed-end funds trade on exchanges without direct redemption, and private equity or hedge funds have lock-ups and quarterly or annual redemption. [1][2]

## Intuition

An open-end fund grants daily redemption, yet if it holds illiquid assets a wave of redemptions forces fire sales that hurt remaining investors; a closed-end fund avoids redemption pressure but can trade at a persistent discount. The less liquid the underlying, the less it should promise daily redemptions. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Fundraising and investor access → Asset liquidity → Redemption and valuation mechanics → Premiums and investor protection. Across the four teaching scenarios (Open-end fund holding illiquid assets, Mixed-fund baseline, Closed-end matching long assets, Concentrated redemptions), Premiums and investor protection takes 64 / 100 / 114 / 46 (fund liquidity-alignment index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Fund-structure comparison fits markets with clear legal structures, custody and valuation rules. With opaque valuations or abuse of side pockets, published NAV may not reflect realisable value, and private equity or property fund cash flows diverge from secondary prices. [3][4]

## Worked example

Suppose an open-end fund holds 30% illiquid private bonds and the rest listed equities. If 20% of investors redeem at once the fund must sell assets, with private bonds discounted 10%, hurting remaining holders' NAV; a closed-end structure or redemption gates matched to lock-ups shift the discount to the market and avoid forced sales. [4][5]

| Scenario | Value (fund liquidity-alignment index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Open-end fund holding illiquid assets | 64 | -36 | -36.0% |
| Mixed-fund baseline | 100 | 0 | 0.0% |
| Closed-end matching long assets | 114 | +14 | 14.0% |
| Concentrated redemptions | 46 | -54 | -54.0% |

Taking Mixed-fund baseline (100 fund liquidity-alignment index points) as the baseline, Closed-end matching long assets is 114: the difference is 114 − 100 = +14 (fund liquidity-alignment index points), or (+14 ÷ 100) × 100% = 14.0%; Concentrated redemptions is 46, a difference of 46 − 100 = -54 (fund liquidity-alignment index points), or (-54 ÷ 100) × 100% = -54.0%. Fund structure should match underlying liquidity: open-end suits liquid assets, closed-end or lock-ups suit private equity and private debt; fund assessment needs redemption terms, valuation transparency and governance together.

The table for "Fund Structures: Advanced Topic on "Open-End and Closed-End Funds" and "Public and Private Funds"" recomputes teaching assumptions in fund liquidity-alignment index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading equates public funds with low risk or assumes private funds guarantee higher returns. Public funds can lose through leverage, concentration or liquidity mismatch; private funds carry lock-ups and low transparency, and reported NAV may be smoothed. [1][5]

## Related

- Prerequisite: MKT-006 (Fund Structures); related reading: MKT-006 (Fund Structures); MKT-007 (ETF Creation, Redemption and Premiums).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Fund Structures: Advanced Topic on "Open-End and Closed-End Funds" and "Public and Private Funds""; figures 2 and 3 use one set of teaching assumptions in fund liquidity-alignment index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-076-en-1-title mkt-076-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-en-1-title">Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot; Figure 1</title>
    <desc id="mkt-076-en-1-desc">Figure 1 shows the mechanism chain in &quot;Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot;&quot;: Fundraising and investor access, Asset liquidity, Redemption and valuation mechanics, Premiums and investor protection; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Fundraising</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and investor</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Asset</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">liquidity</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Redemption</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and valuation</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Premiums and</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">investor</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Fundraising → Asset → Redemption → Premiums and</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Fundraising and investor access&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-076-en-2-title mkt-076-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-en-2-title">Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot; Figure 2</title>
    <desc id="mkt-076-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot;&quot;: Open-end fund holding illiquid assets 64, Mixed-fund baseline 100, Closed-end matching long assets 114, Concentrated redemptions 46, in fund liquidity-alignment index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Open-end fund</text>
    <rect x="180" y="68" width="95" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="281" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Mixed-fund baseline</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Closed-end matching</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Concentrated</text>
    <rect x="180" y="200" width="69" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="255" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">46</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 114 / 46). Unit: fund liquidity-alignment index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-076-en-3-title mkt-076-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-en-3-title">Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot; Figure 3</title>
    <desc id="mkt-076-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot;&quot;: Open-end fund holding illiquid assets 64, Mixed-fund baseline 100, Closed-end matching long assets 114, Concentrated redemptions 46, baseline 100, in fund liquidity-alignment index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="148" width="56" height="72" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="141" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Open-end</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">fund</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Mixed-fund</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Closed-end</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">matching</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">46</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Concentrated</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">redemptions</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: fund liquidity-alignment index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-076-en-4-title mkt-076-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-076-en-4-title">Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot; Figure 4</title>
    <desc id="mkt-076-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Fund Structures: Advanced Topic on &quot;Open-End and Closed-End Funds&quot; and &quot;Public and Private Funds&quot;&quot; in two columns: the left covers &quot;Fundraising and investor access&quot;, &quot;Asset liquidity&quot;, &quot;Redemption and valuation mechanics&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Fundraising and investor</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">access&quot; is observable and</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Asset</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">liquidity&quot; to &quot;Redemption and</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Fund structure should match</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">underlying liquidity: open-end</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Premiums and investor</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Asset liquidity&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Fundraising and investor access&quot; → &quot;Premiums and investor protection&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Fundraising and investor access" to "Premiums and investor protection" as a conditional chain. If someone sees improvement in "Fundraising and investor access" and concludes that "Premiums and investor protection" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Open-end fund holding illiquid assets" with "Closed-end matching long assets": how do Asset liquidity and Redemption and valuation mechanics change, and how do those changes push Premiums and investor protection to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Closed-end matching long assets).** The worked example gives Open-end fund holding illiquid assets 64, Mixed-fund baseline 100, Closed-end matching long assets 114 and Concentrated redemptions 46 (unit: fund liquidity-alignment index points). Compute the gap and percentage change of Closed-end matching long assets versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Concentrated redemptions).** Compute the gap and ratio between Concentrated redemptions 46 and Open-end fund holding illiquid assets 64 (ratio to two decimals), then compute the percentage change of Concentrated redemptions versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Mutual Funds and ETFs – A Guide for Investors" (U.S. Securities and Exchange Commission). What kind of claim about "Fundraising and investor access" or "Asset liquidity" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 114 and 46 (Open-end fund holding illiquid assets, Mixed-fund baseline, Closed-end matching long assets, Concentrated redemptions; unit: fund liquidity-alignment index points). What type of evidence are these numbers? If a report says the Concentrated redemptions scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Fund structure should match underlying liquidity: open-end suits liquid assets, closed-end or lock-ups suit private equity and private debt; fund assessment needs redemption terms, valuation transparency and governance together." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-006 ("Fund Structures"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Asset liquidity → Redemption and valuation mechanics" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Premiums and investor protection" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Fund structure should match underlying liquidity: open-end suits liquid assets, closed-end or lock-ups suit private equity and private debt; fund assessment needs redemption terms, valuation transparency and governance together." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Concentrated redemptions (46 fund liquidity-alignment index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Open-end fund holding illiquid assets, Mixed-fund baseline, Closed-end matching long assets and Concentrated redemptions at 64 / 100 / 114 / 46 (fund liquidity-alignment index points). If a report cites only Closed-end matching long assets (114) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Premiums and investor protection", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Fundraising and investor access → Asset liquidity → Redemption and valuation mechanics → Premiums and investor protection" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Fundraising and investor access" → "Asset liquidity" → "Redemption and valuation mechanics" → "Premiums and investor protection"; unless "Asset liquidity" or "Redemption and valuation mechanics" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Open-end fund holding illiquid assets", the combination of Asset liquidity and Redemption and valuation mechanics leaves Premiums and investor protection at 64 (fund liquidity-alignment index points); under "Closed-end matching long assets" both improve and Premiums and investor protection reaches 114. The chain breaks if Asset liquidity is offset by an external institutional or price shock, or if Redemption and valuation mechanics cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (fund liquidity-alignment index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 46 − 64 = -18 (fund liquidity-alignment index points); ratio 46 ÷ 64 ≈ 0.72; versus baseline (46 − 100) ÷ 100 × 100% = -54.0%. Concentrated redemptions (46) is above the lowest Open-end fund holding illiquid assets (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Fundraising and investor access" and "Asset liquidity". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Redemption and valuation mechanics" to "Premiums and investor protection", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in fund liquidity-alignment index points with Concentrated redemptions set to 46, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Premiums and investor protection; (ii) the unit (fund liquidity-alignment index points) and baseline scenario (Mixed-fund baseline, baseline value 100); (iii) the four scenario labels and values (Open-end fund holding illiquid assets, Mixed-fund baseline, Closed-end matching long assets, Concentrated redemptions); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Fundraising and investor access" that moves both "Asset liquidity" and "Premiums and investor protection", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Redemption and valuation mechanics". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Premiums and investor protection should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Asset liquidity" and "Redemption and valuation mechanics" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the fund liquidity-alignment index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Asset liquidity" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Redemption and valuation mechanics" are comparable; and (iii) whether the measurement convention and baseline (100) for fund liquidity-alignment index points are consistent. Conditional hypothesis: if these three conditions hold, then "Fund structure should match underlying liquidity: open-end suits liquid assets, closed-end or lock-ups suit private equity and private debt; fund assessment needs redemption terms, valuation transparency and governance together."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (fund liquidity-alignment index points), baseline (Mixed-fund baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Mixed-fund baseline (100) and the other scenarios Open-end fund holding illiquid assets and Concentrated redemptions. Accurate version: under teaching assumptions in fund liquidity-alignment index points, Closed-end matching long assets is 114, used to show the "Asset liquidity → Redemption and valuation mechanics" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Redemption and valuation mechanics and Premiums and investor protection rules out the misreading that a change in "Fundraising and investor access" alone implies the outcome. Second, comparative or counterfactual evidence where "Asset liquidity" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Mixed-fund baseline" as the baseline, observe (1) a change indicator for "Fundraising and investor access"; (2) intermediate indicators for "Asset liquidity" and "Redemption and valuation mechanics"; and (3) an outcome indicator for "Premiums and investor protection" measured in fund liquidity-alignment index points or a compatible convention. Boundary: Fund structure should match underlying liquidity: open-end suits liquid assets, closed-end or lock-ups suit private equity and private debt; fund assessment needs redemption terms, valuation transparency and governance together.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Mutual Funds and ETFs – A Guide for Investors (U.S. Securities and Exchange Commission) | checks definitions, conventions or institutional background for "Fundraising and investor access" and "Asset liquidity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Mutual Funds (Investor.gov) | checks institutional facts and measurement conventions behind "Asset liquidity" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Mutual Funds (FINRA) | checks evidence or measurement conventions linking "Redemption and valuation mechanics" to "Premiums and investor protection"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Private Funds (SEC) | offers alternative explanations, cross-case context or background for "Premiums and investor protection"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Investor Bulletin: Index Funds (SEC) | adds research background and further-reading leads on "Fundraising and investor access"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] Money Market Funds: Investor Bulletin (SEC) | checks definitions, conventions or institutional background for "Fundraising and investor access" and "Asset liquidity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Commitments of Traders reports (CFTC) | checks institutional facts and measurement conventions behind "Asset liquidity" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] EIA energy data (EIA) | checks evidence or measurement conventions linking "Redemption and valuation mechanics" to "Premiums and investor protection"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, optimal competency — World Bank Open Data indicator (World Bank) | offers alternative explanations, cross-case context or background for "Premiums and investor protection"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] National assessment at the end of secondary (BAC) in Guinea, optimal competency — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Fundraising and investor access"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, maximal competency — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Fundraising and investor access" and "Asset liquidity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] National assessment at the end of secondary (BAC) in Guinea, maximal competency — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Asset liquidity" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Fund Structures: Advanced Topic on "Open-End and Closed-End Funds" and "Public and Private Funds"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-MKT-006-01"></div>

<div data-photo="PH-MKT-076-01"></div>

## Sources

1. U.S. Securities and Exchange Commission. *Mutual Funds and ETFs – A Guide for Investors*. U.S. Securities and Exchange Commission. <https://www.investor.gov/sites/investorgov/files/2019-02/mutual-funds-ETFs.pdf> (accessed: 2026-10-30)
2. U.S. Securities and Exchange Commission, Investor.gov. *Mutual Funds*. Investor.gov. <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-1> (accessed: 2026-10-30)
3. FINRA. *Mutual Funds*. FINRA. <https://www.finra.org/investors/investing/investment-products/mutual-funds> (accessed: 2026-11-05)
4. U.S. Securities and Exchange Commission. *Private Funds*. SEC. <https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/private-funds> (accessed: 2026-11-24)
5. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Index Funds*. SEC. <https://www.sec.gov/oiea/investor-alerts-and-bulletins/ib_indexfunds> (accessed: 2026-11-24)
6. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Money Market Funds: Investor Bulletin*. SEC. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/investoralertsmmf-investoralerthtm> (accessed: 2026-11-24)
7. U.S. Commodity Futures Trading Commission. *Commitments of Traders reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm> (accessed: 2026-11-25)
8. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed: 2026-11-25)
9. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, optimal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.18_GIN.LEAR.TEST.BEPC.OPTIM> (accessed 2026-12-19)
10. World Bank. *National assessment at the end of secondary (BAC) in Guinea, optimal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_GIN.LEAR.TEST.BAC.OPTIM> (accessed 2026-12-19)
11. World Bank. *National assessment at the end of lower secondary (BEPC) in Guinea, 10 grade, maximal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.21_GIN.LEAR.TEST.BEPC.MAX> (accessed 2026-12-19)
12. World Bank. *National assessment at the end of secondary (BAC) in Guinea, maximal competency — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.22_GIN.LEAR.TEST.BAC.MAX> (accessed 2026-12-19)
