---
lang: en
title: "Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers"
slug: crypto-market-structure-custody-stablecoin-liquidity-2026
summary: "Crypto assets lack unified central clearing or a single trading calendar, with trading, custody and settlement spread across entities."
---

## Definition

Crypto assets lack unified central clearing or a single trading calendar, with trading, custody and settlement spread across entities. This article explains liquidity tiers among exchanges and market makers, the credit risk of stablecoin settlement, and how key custody and bridges create operational risk.

The analysis connects Crypto Custody, Stablecoin Settlement and Liquidity Tiers. Price discovery and liquidity shift among centralised order books, OTC desks and derivatives venues, while funding rates, collateral haircuts and liquidation engines amplify moves; market depth falls quickly in stress. [1][2]

## Intuition

Crypto market depth relies increasingly on custody and stablecoin settlement. When exchanges hold private keys themselves and stablecoin reserves are concentrated, one hack or a discount on reserves can freeze trading; with dispersed custody and transparent, redeemable reserves, shocks are easier to absorb. On-chain liquidity does not appear from nowhere: it rests on custody security and confidence in settlement assets.

## Formal expression

Writing the relation as a conditional function gives Market depth = F(Custody & keys, Stablecoin settlement, Exchange liquidity; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Self-custody/Baseline/Segregated custody/Stablecoin discount: 82/70/100/48 market-resilience index points) only illustrate this relation and are not measured data.

## Conditions

Securities law, derivatives rules and insolvency regimes differ sharply across jurisdictions; on-chain data verify transfers but not real reserves, so exchange disclosures alone do not establish solvency.

Stablecoins serve as on-chain unit and settlement asset, yet reserve transparency, redemption speed and licences determine whether they hold their peg under pressure; stablecoin flows between venues create implicit credit chains. [2][3]

## Worked example

Crypto markets lack a single central clearer, spreading trading, custody and settlement across venues. Self-custody with liquidity concentrated on one exchange scores 82 on a resilience index, the baseline 70, segregated custody with diverse market makers and transparent stablecoin reserves reaches 100, and a stablecoin discount plus bridge congestion cuts it to 48. Stablecoin settlement risk travels down the trading chain into collateral valuation.

| Scenario | Value (market-resilience index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Self-custody | 82 | +12 | 17.1% |
| Baseline | 70 | 0 | 0.0% |
| Segregated custody | 100 | +30 | 42.9% |
| Stablecoin discount | 48 | -22 | -31.4% |

Taking Baseline (70 market-resilience index points) as the baseline, Segregated custody is 100: the difference is 100 − 70 = +30 (market-resilience index points), or (+30 ÷ 70) × 100% = 42.9%; Stablecoin discount is 48, a difference of 48 − 70 = -22 (market-resilience index points), or (-22 ÷ 70) × 100% = -31.4%. Assess crypto market structure by separating custody, settlement assets and depth; reported volume is not stressed liquidity, and key management and stablecoin reserves are infrastructure risks too.

The table for "Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers" recomputes teaching assumptions in market-resilience index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Treating on-chain transfer speed as settlement finality, or treating par-traded stablecoins as free of credit risk.

Custody ranges from self-custody to third-party providers: lost keys, permissioning, hot and cold wallets and bridge contracts all carry operational risk, while bankruptcy remoteness and client-asset segregation decide whether users recover assets after a platform failure. [4][5]

## Related

- Prerequisite: MKT-001 (Assets and Instruments); related reading: MKT-024 (Digital Assets and Digital Finance); MKT-039 (Stablecoins, Custody and On-Chain Settlement Risk).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers"; figures 2 and 3 use one set of teaching assumptions in market-resilience index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-095-en-1-title mkt-095-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-095-en-1-title">Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers Figure 1</title>
    <desc id="mkt-095-en-1-desc">Figure 1 shows the mechanism chain in &quot;Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers&quot;: Custody &amp; keys, Stablecoin settlement, Exchange liquidity, Market depth; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Custody &amp;</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">keys</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Stablecoin</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">settlement</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Exchange</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">liquidity</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Market depth</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Custody &amp; → Stablecoin → Exchange → Market depth</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Custody &amp; keys&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-095-en-2-title mkt-095-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-095-en-2-title">Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers Figure 2</title>
    <desc id="mkt-095-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers&quot;: Self-custody 82, Baseline 70, Segregated custody 100, Stablecoin discount 48, in market-resilience index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Self-custody</text>
    <rect x="180" y="68" width="139" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="325" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">82</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="119" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="305" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">70</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Segregated custody</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Stablecoin discount</text>
    <rect x="180" y="200" width="82" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="268" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (82 / 70 / 100 / 48). Unit: market-resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-095-en-3-title mkt-095-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-095-en-3-title">Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers Figure 3</title>
    <desc id="mkt-095-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers&quot;: Self-custody 82, Baseline 70, Segregated custody 100, Stablecoin discount 48, baseline 70, in market-resilience index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="102" width="56" height="118" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="95" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">82</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Self-cust</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">ody</text>
    <rect x="145" y="129" width="56" height="91" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="122" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">70</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Segregated</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">custody</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stablecoin</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">discount</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 70; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 70). Unit: market-resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Custody & keys" to "Market depth" as a conditional chain. If someone sees improvement in "Custody & keys" and concludes that "Market depth" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Self-custody" with "Segregated custody": how do Stablecoin settlement and Exchange liquidity change, and how do those changes push Market depth to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Segregated custody).** The worked example gives Self-custody 82, Baseline 70, Segregated custody 100 and Stablecoin discount 48 (unit: market-resilience index points). Compute the gap and percentage change of Segregated custody versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Stablecoin discount).** Compute the gap and ratio between Stablecoin discount 48 and Self-custody 82 (ratio to two decimals), then compute the percentage change of Stablecoin discount versus baseline 70 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "BIS statistics" (BIS). What kind of claim about "Custody & keys" or "Stablecoin settlement" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 82, 70, 100 and 48 (Self-custody, Baseline, Segregated custody, Stablecoin discount; unit: market-resilience index points). What type of evidence are these numbers? If a report says the Stablecoin discount scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Assess crypto market structure by separating custody, settlement assets and depth; reported volume is not stressed liquidity, and key management and stablecoin reserves are infrastructure risks too." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-024 ("Digital Assets and Digital Finance"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Stablecoin settlement → Exchange liquidity" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Market depth" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Assess crypto market structure by separating custody, settlement assets and depth; reported volume is not stressed liquidity, and key management and stablecoin reserves are infrastructure risks too." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Stablecoin discount (48 market-resilience index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Custody & keys" → "Stablecoin settlement" → "Exchange liquidity" → "Market depth"; unless "Stablecoin settlement" or "Exchange liquidity" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Self-custody", the combination of Stablecoin settlement and Exchange liquidity leaves Market depth at 82 (market-resilience index points); under "Segregated custody" both improve and Market depth reaches 100. The chain breaks if Stablecoin settlement is offset by an external institutional or price shock, or if Exchange liquidity cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 100 − 70 = +30 (market-resilience index points); percentage change (+30 ÷ 70) × 100% = 42.9%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 82 = -34 (market-resilience index points); ratio 48 ÷ 82 ≈ 0.59; versus baseline (48 − 70) ÷ 70 × 100% = -31.4%. Stablecoin discount (48) is above the lowest Self-custody (82); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Custody & keys" and "Stablecoin settlement". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Exchange liquidity" to "Market depth", and the teaching value 70 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 70. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in market-resilience index points with Stablecoin discount set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Market depth; (ii) the unit (market-resilience index points) and baseline scenario (Baseline, baseline value 70); (iii) the four scenario labels and values (Self-custody, Baseline, Segregated custody, Stablecoin discount); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Custody & keys" that moves both "Stablecoin settlement" and "Market depth", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Exchange liquidity". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Market depth should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Stablecoin settlement" and "Exchange liquidity" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the market-resilience index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Stablecoin settlement" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Exchange liquidity" are comparable; and (iii) whether the measurement convention and baseline (70) for market-resilience index points are consistent. Conditional hypothesis: if these three conditions hold, then "Assess crypto market structure by separating custody, settlement assets and depth; reported volume is not stressed liquidity, and key management and stablecoin reserves are infrastructure risks too."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (market-resilience index points), baseline (Baseline, baseline value 70) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 100 − 70 = +30, 42.9%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] BIS statistics (BIS) | checks definitions, conventions or institutional background for "Custody & keys" and "Stablecoin settlement"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] World Economic Outlook (WEO) Database: Assumptions and Data Conventions (International Monetary Fund) | checks institutional facts and measurement conventions behind "Stablecoin settlement" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] SEC investor education (SEC) | checks evidence or measurement conventions linking "Exchange liquidity" to "Market depth"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Basics of Futures Trading (CFTC) | offers alternative explanations, cross-case context or background for "Market depth"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Federal Reserve data (Federal Reserve) | adds research background and further-reading leads on "Custody & keys"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Crypto Market Structure: Custody, Stablecoin Settlement and Liquidity Tiers", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-MKT-046-03"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. International Monetary Fund. *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions> (accessed 2026-12-22)
3. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/> (accessed 2026-12-22)
4. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-12-22)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-12-22)
