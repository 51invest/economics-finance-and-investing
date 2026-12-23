---
lang: en
title: "Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch"
slug: tokenized-funds-real-assets-redemption-valuation-2026
summary: "Representing fund units, real estate or bonds on a blockchain ledger can shorten settlement without solving the valuation and liquidity of the underlying asset."
---

## Definition

Representing fund units, real estate or bonds on a blockchain ledger can shorten settlement without solving the valuation and liquidity of the underlying asset. This article analyses redemption windows, proof of reserves, transfer restrictions and arbitrage in tokenised products.

The analysis connects Asset Tokenisation, Redemption Mechanism and Valuation Frequency. Tokenisation brings atomic settlement and programmable ledgers, but whether investors can redeem at net asset value depends on underlying trading days, valuation frequency and cash settlement; slowly valued assets such as real estate or private credit make on-chain prices diverge from NAV. [1][2]

## Intuition

Moving fund shares onto a chain looks like added liquidity, but the underlying assets may be valued infrequently and redeemed slowly. If the assets are property or private debt valued monthly, token prices can diverge from net asset value; concentrated redemption windows then force on-chain selling that feeds back into the NAV. Liquidity matching requires valuation frequency and redemption terms to stay aligned.

## Formal expression

Writing the relation as a conditional function gives On-chain liquidity = F(Underlying assets, Valuation frequency, Redemption window; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Infrequent valuation/Baseline/Daily transparent NAV/Redemption surge: 62/74/96/44 liquidity-matching index points) only illustrate this relation and are not measured data.

## Conditions

Rules on security tokens and issuance differ by jurisdiction; permissioned and public ledgers differ in transparency, participation and settlement finality, so one tokenisation model does not generalise.

Market makers and arbitrageurs narrow discounts and premia through primary redemption or secondary trading, but need stablecoin liquidity, custody and compliant rails; if redemptions pause or transfers are restricted, discounts can persist and widen in stress. [2][3]

## Worked example

Tokenising private-credit or property fund units speeds transfers but does not turn illiquid loans into cash. When assets are valued quarterly and tokens trade daily, prices can deviate from NAV and the liquidity-matching index is 62; the baseline is 74; aligned valuation frequency, redemption windows and underlying cash flows reach 96; a redemption surge before assets mature cuts it to 44. Tokenisation improves settlement and record-keeping, not the underlying maturity mismatch.

| Scenario | Value (liquidity-matching index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Infrequent valuation | 62 | -12 | -16.2% |
| Baseline | 74 | 0 | 0.0% |
| Daily transparent NAV | 96 | +22 | 29.7% |
| Redemption surge | 44 | -30 | -40.5% |

Taking Baseline (74 liquidity-matching index points) as the baseline, Daily transparent NAV is 96: the difference is 96 − 74 = +22 (liquidity-matching index points), or (+22 ÷ 74) × 100% = 29.7%; Redemption surge is 44, a difference of 44 − 74 = -30 (liquidity-matching index points), or (-30 ÷ 74) × 100% = -40.5%. For tokenised products, the test is whether redemption rights, valuation frequency, proof of reserves and arbitrage are truly executable; atomic settlement cannot substitute for underlying valuation and liquidity.

The table for "Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch" recomputes teaching assumptions in liquidity-matching index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Treating tokenisation as automatic liquidity, or treating white-paper reserve figures as audited facts.

Regulation focuses on asset segregation, custody verification, transfer restrictions and investor suitability; technology audits and reserve audits answer different questions, and smart-contract safety does not replace legal title and cash-flow checks on the underlying asset. [4][5]

## Related

- Prerequisite: MKT-001 (Assets and Instruments); related reading: MKT-024 (Digital Assets and Digital Finance); MKT-039 (Stablecoins, Custody and On-Chain Settlement Risk).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch"; figures 2 and 3 use one set of teaching assumptions in liquidity-matching index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-096-en-1-title mkt-096-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-096-en-1-title">Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch Figure 1</title>
    <desc id="mkt-096-en-1-desc">Figure 1 shows the mechanism chain in &quot;Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch&quot;: Underlying assets, Valuation frequency, Redemption window, On-chain liquidity; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Underlying</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">assets</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Valuation</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">frequency</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Redemption</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">window</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">On-chain</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">liquidity</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Underlying → Valuation → Redemption → On-chain</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Underlying assets&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-096-en-2-title mkt-096-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-096-en-2-title">Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch Figure 2</title>
    <desc id="mkt-096-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch&quot;: Infrequent valuation 62, Baseline 74, Daily transparent NAV 96, Redemption surge 44, in liquidity-matching index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Infrequent valuation</text>
    <rect x="180" y="68" width="110" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="296" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="131" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="317" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">74</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Daily transparent</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Redemption surge</text>
    <rect x="180" y="200" width="78" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="264" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">44</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 74 / 96 / 44). Unit: liquidity-matching index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-096-en-3-title mkt-096-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-096-en-3-title">Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch Figure 3</title>
    <desc id="mkt-096-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch&quot;: Infrequent valuation 62, Baseline 74, Daily transparent NAV 96, Redemption surge 44, baseline 74, in liquidity-matching index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="138" width="56" height="82" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="131" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Infrequent</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">valuation</text>
    <rect x="145" y="111" width="56" height="109" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="104" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Daily</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">transparent</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">44</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Redemption</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">surge</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 74; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 74). Unit: liquidity-matching index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Underlying assets" to "On-chain liquidity" as a conditional chain. If someone sees improvement in "Underlying assets" and concludes that "On-chain liquidity" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Infrequent valuation" with "Daily transparent NAV": how do Valuation frequency and Redemption window change, and how do those changes push On-chain liquidity to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Daily transparent NAV).** The worked example gives Infrequent valuation 62, Baseline 74, Daily transparent NAV 96 and Redemption surge 44 (unit: liquidity-matching index points). Compute the gap and percentage change of Daily transparent NAV versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Redemption surge).** Compute the gap and ratio between Redemption surge 44 and Infrequent valuation 62 (ratio to two decimals), then compute the percentage change of Redemption surge versus baseline 74 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "BIS statistics" (BIS). What kind of claim about "Underlying assets" or "Valuation frequency" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 74, 96 and 44 (Infrequent valuation, Baseline, Daily transparent NAV, Redemption surge; unit: liquidity-matching index points). What type of evidence are these numbers? If a report says the Redemption surge scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "For tokenised products, the test is whether redemption rights, valuation frequency, proof of reserves and arbitrage are truly executable; atomic settlement cannot substitute for underlying valuation and liquidity." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-024 ("Digital Assets and Digital Finance"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Valuation frequency → Redemption window" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "On-chain liquidity" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "For tokenised products, the test is whether redemption rights, valuation frequency, proof of reserves and arbitrage are truly executable; atomic settlement cannot substitute for underlying valuation and liquidity." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Redemption surge (44 liquidity-matching index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Underlying assets" → "Valuation frequency" → "Redemption window" → "On-chain liquidity"; unless "Valuation frequency" or "Redemption window" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Infrequent valuation", the combination of Valuation frequency and Redemption window leaves On-chain liquidity at 62 (liquidity-matching index points); under "Daily transparent NAV" both improve and On-chain liquidity reaches 96. The chain breaks if Valuation frequency is offset by an external institutional or price shock, or if Redemption window cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 96 − 74 = +22 (liquidity-matching index points); percentage change (+22 ÷ 74) × 100% = 29.7%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 44 − 62 = -18 (liquidity-matching index points); ratio 44 ÷ 62 ≈ 0.71; versus baseline (44 − 74) ÷ 74 × 100% = -40.5%. Redemption surge (44) is above the lowest Infrequent valuation (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Underlying assets" and "Valuation frequency". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Redemption window" to "On-chain liquidity", and the teaching value 74 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 74. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in liquidity-matching index points with Redemption surge set to 44, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of On-chain liquidity; (ii) the unit (liquidity-matching index points) and baseline scenario (Baseline, baseline value 74); (iii) the four scenario labels and values (Infrequent valuation, Baseline, Daily transparent NAV, Redemption surge); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Underlying assets" that moves both "Valuation frequency" and "On-chain liquidity", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Redemption window". Testable implications: after controlling for the external shock or using a consistent definition, the difference in On-chain liquidity should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Valuation frequency" and "Redemption window" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the liquidity-matching index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Valuation frequency" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Redemption window" are comparable; and (iii) whether the measurement convention and baseline (74) for liquidity-matching index points are consistent. Conditional hypothesis: if these three conditions hold, then "For tokenised products, the test is whether redemption rights, valuation frequency, proof of reserves and arbitrage are truly executable; atomic settlement cannot substitute for underlying valuation and liquidity."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (liquidity-matching index points), baseline (Baseline, baseline value 74) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 96 − 74 = +22, 29.7%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] BIS statistics (BIS) | checks definitions, conventions or institutional background for "Underlying assets" and "Valuation frequency"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] SEC investor education (SEC) | checks institutional facts and measurement conventions behind "Valuation frequency" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Back to Basics: Economic Concepts Explained (IMF) | checks evidence or measurement conventions linking "Redemption window" to "On-chain liquidity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Net acquisition of financial assets (% of GDP) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "On-chain liquidity"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] OECD data (OECD) | adds research background and further-reading leads on "Underlying assets"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Tokenisation of Funds and Real Assets: Redemptions, Valuation and Liquidity Mismatch", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-MKT-063-03"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.sec.gov/> (accessed 2026-12-22)
3. International Monetary Fund. *Back to Basics: Economic Concepts Explained*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-12-22)
4. World Bank. *Net acquisition of financial assets (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.GD.ZS> (accessed 2026-12-22)
5. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
