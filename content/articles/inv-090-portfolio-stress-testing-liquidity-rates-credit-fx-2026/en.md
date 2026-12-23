---
lang: en
title: "Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks"
slug: portfolio-stress-testing-liquidity-rates-credit-fx-2026
summary: "Standard volatility models tend to understate rising correlation and evaporating liquidity in crises."
---

## Definition

Standard volatility models tend to understate rising correlation and evaporating liquidity in crises. This article explains how to design joint stress scenarios in which rates, credit spreads, FX, commodities and redemptions act together, and checks margin and collateral constraints.

The analysis connects Portfolio Stress Testing, Liquidity Shock and Risk Co-movement. Stress testing is not forecasting one bad day but specifying a logically consistent severe scenario: yield-curve shifts, wider credit spreads, FX depreciation, higher volatility and thinner trading occur together to test losses and capital adequacy. [1][2]

## Intuition

Testing rate rises, credit-spread widening and currency depreciation separately tends to understate losses because these shocks often arrive together. Higher domestic rates may attract capital and lift the currency while hurting exporters and commodities; for firms with foreign debt, depreciation brings margin calls, tighter liquidity and forced asset sales. Portfolio resilience depends on joint shocks and liquidity, not single-factor sensitivities alone.

## Formal expression

Writing the relation as a conditional function gives Portfolio loss = F(Rates & credit shock, FX & commodity spillover, Liquidity & redemptions; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Single-factor stress/Baseline/Joint stress/Margin call: 82/70/100/48 portfolio-resilience index points) only illustrate this relation and are not measured data.

## Conditions

There is no unique severity-probability pair for a stress scenario; history misses new risks, and parameters and correlations break when institutions change, so expert judgement and reverse stress testing are needed.

Liquidity dimensions include haircuts, redemption speed, margin calls and collateral discounts; leveraged positions can be forced to unwind in stress, making losses nonlinear, so summing static positions understates risk. [2][3]

## Worked example

Ordinary volatility models often understate rising correlations in crises. A single rate-shock test scores 82 on a portfolio-resilience index; the baseline 70; a joint stress with rising rates, wider credit spreads, currency depreciation and redemptions scores 100 when liquidity buffers are sufficient; a margin call forcing asset sales at depressed prices cuts it to 48. Stress scenarios should be internally consistent and include collateral and margin constraints.

| Scenario | Value (portfolio-resilience index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Single-factor stress | 82 | +12 | 17.1% |
| Baseline | 70 | 0 | 0.0% |
| Joint stress | 100 | +30 | 42.9% |
| Margin call | 48 | -22 | -31.4% |

Taking Baseline (70 portfolio-resilience index points) as the baseline, Joint stress is 100: the difference is 100 − 70 = +30 (portfolio-resilience index points), or (+30 ÷ 70) × 100% = 42.9%; Margin call is 48, a difference of 48 − 70 = -22 (portfolio-resilience index points), or (-22 ÷ 70) × 100% = -31.4%. Portfolio stress tests should combine rates, credit, FX, commodities and liquidity in one coherent scenario and test losses under margin and redemption constraints; single-factor shocks do not represent a crisis.

The table for "Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks" recomputes teaching assumptions in portfolio-resilience index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Running only single-asset drawdown tests while ignoring funding and collateral links, or treating a passed stress test as proof of crisis safety.

Results should become position limits, hedge ratios, cash buffers and contingency plans, with assumptions reviewed regularly; regulatory stress tests offer a reference, but a portfolio’s own liabilities, currencies and investor behaviour drive calibration. [4][5]

## Related

- Prerequisite: INV-001 (Writing Investment Goals and Constraints); related reading: INV-020 (Hedging: Purpose and Cost); INV-032 (Hedging and Stress Testing: The Cost of Protection).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks"; figures 2 and 3 use one set of teaching assumptions in portfolio-resilience index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-090-en-1-title inv-090-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-090-en-1-title">Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks Figure 1</title>
    <desc id="inv-090-en-1-desc">Figure 1 shows the mechanism chain in &quot;Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks&quot;: Rates &amp; credit shock, FX &amp; commodity spillover, Liquidity &amp; redemptions, Portfolio loss; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Rates &amp;</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">credit shock</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">FX &amp;</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">commodity</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Liquidity &amp;</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">redemptions</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Portfolio</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">loss</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Rates &amp; → FX &amp; → Liquidity &amp; → Portfolio</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Rates &amp; credit shock&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-090-en-2-title inv-090-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-090-en-2-title">Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks Figure 2</title>
    <desc id="inv-090-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks&quot;: Single-factor stress 82, Baseline 70, Joint stress 100, Margin call 48, in portfolio-resilience index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Single-factor stress</text>
    <rect x="180" y="68" width="139" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="325" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">82</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="119" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="305" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">70</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Joint stress</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Margin call</text>
    <rect x="180" y="200" width="82" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="268" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (82 / 70 / 100 / 48). Unit: portfolio-resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-090-en-3-title inv-090-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-090-en-3-title">Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks Figure 3</title>
    <desc id="inv-090-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks&quot;: Single-factor stress 82, Baseline 70, Joint stress 100, Margin call 48, baseline 70, in portfolio-resilience index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="102" width="56" height="118" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="95" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">82</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Single-factor</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">stress</text>
    <rect x="145" y="129" width="56" height="91" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="122" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">70</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Joint</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">stress</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Margin</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">call</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 70; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 70). Unit: portfolio-resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Rates & credit shock" to "Portfolio loss" as a conditional chain. If someone sees improvement in "Rates & credit shock" and concludes that "Portfolio loss" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Single-factor stress" with "Joint stress": how do FX & commodity spillover and Liquidity & redemptions change, and how do those changes push Portfolio loss to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Joint stress).** The worked example gives Single-factor stress 82, Baseline 70, Joint stress 100 and Margin call 48 (unit: portfolio-resilience index points). Compute the gap and percentage change of Joint stress versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Margin call).** Compute the gap and ratio between Margin call 48 and Single-factor stress 82 (ratio to two decimals), then compute the percentage change of Margin call versus baseline 70 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "2026 Stress Test Scenarios" (Board of Governors of the Federal Reserve System). What kind of claim about "Rates & credit shock" or "FX & commodity spillover" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 82, 70, 100 and 48 (Single-factor stress, Baseline, Joint stress, Margin call; unit: portfolio-resilience index points). What type of evidence are these numbers? If a report says the Margin call scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Portfolio stress tests should combine rates, credit, FX, commodities and liquidity in one coherent scenario and test losses under margin and redemption constraints; single-factor shocks do not represent a crisis." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-020 ("Hedging: Purpose and Cost"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "FX & commodity spillover → Liquidity & redemptions" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Portfolio loss" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Portfolio stress tests should combine rates, credit, FX, commodities and liquidity in one coherent scenario and test losses under margin and redemption constraints; single-factor shocks do not represent a crisis." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Margin call (48 portfolio-resilience index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Rates & credit shock" → "FX & commodity spillover" → "Liquidity & redemptions" → "Portfolio loss"; unless "FX & commodity spillover" or "Liquidity & redemptions" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Single-factor stress", the combination of FX & commodity spillover and Liquidity & redemptions leaves Portfolio loss at 82 (portfolio-resilience index points); under "Joint stress" both improve and Portfolio loss reaches 100. The chain breaks if FX & commodity spillover is offset by an external institutional or price shock, or if Liquidity & redemptions cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 100 − 70 = +30 (portfolio-resilience index points); percentage change (+30 ÷ 70) × 100% = 42.9%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 82 = -34 (portfolio-resilience index points); ratio 48 ÷ 82 ≈ 0.59; versus baseline (48 − 70) ÷ 70 × 100% = -31.4%. Margin call (48) is above the lowest Single-factor stress (82); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Rates & credit shock" and "FX & commodity spillover". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Liquidity & redemptions" to "Portfolio loss", and the teaching value 70 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 70. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in portfolio-resilience index points with Margin call set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Portfolio loss; (ii) the unit (portfolio-resilience index points) and baseline scenario (Baseline, baseline value 70); (iii) the four scenario labels and values (Single-factor stress, Baseline, Joint stress, Margin call); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Rates & credit shock" that moves both "FX & commodity spillover" and "Portfolio loss", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Liquidity & redemptions". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Portfolio loss should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "FX & commodity spillover" and "Liquidity & redemptions" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the portfolio-resilience index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "FX & commodity spillover" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Liquidity & redemptions" are comparable; and (iii) whether the measurement convention and baseline (70) for portfolio-resilience index points are consistent. Conditional hypothesis: if these three conditions hold, then "Portfolio stress tests should combine rates, credit, FX, commodities and liquidity in one coherent scenario and test losses under margin and redemption constraints; single-factor shocks do not represent a crisis."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (portfolio-resilience index points), baseline (Baseline, baseline value 70) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 100 − 70 = +30, 42.9%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] 2026 Stress Test Scenarios (Board of Governors of the Federal Reserve System) | checks definitions, conventions or institutional background for "Rates & credit shock" and "FX & commodity spillover"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing (U.S. Securities and Exchange Commission) | checks institutional facts and measurement conventions behind "FX & commodity spillover" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Asset Allocation and Diversification (FINRA) | checks evidence or measurement conventions linking "Liquidity & redemptions" to "Portfolio loss"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] BIS statistics (BIS) | offers alternative explanations, cross-case context or background for "Portfolio loss"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] World Economic Outlook (WEO) Database: Assumptions and Data Conventions (International Monetary Fund) | adds research background and further-reading leads on "Rates & credit shock"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Portfolio Stress Testing: Joint Liquidity, Rate, Credit and FX Shocks", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-INV-032-01"></div>

## Sources

1. Board of Governors of the Federal Reserve System. *2026 Stress Test Scenarios*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/publications/2026-stress-test-scenarios.htm> (accessed 2026-12-22)
2. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm> (accessed 2026-12-22)
3. FINRA. *Asset Allocation and Diversification*. FINRA. <https://www.finra.org/investors/investing/investing-basics/asset-allocation-diversification> (accessed 2026-12-22)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
5. International Monetary Fund. *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions> (accessed 2026-12-22)
