---
lang: en
title: "Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices"
slug: art-collectibles-auction-records-transaction-costs-2026
summary: "Art and collectibles are heterogeneous, illiquid and information-asymmetric, so one headline auction price does not represent the market."
---

## Definition

Art and collectibles are heterogeneous, illiquid and information-asymmetric, so one headline auction price does not represent the market. This article explains repeat-sales regressions, hedonic models and buyer commissions, and how they affect measured returns and survivorship bias.

The analysis connects Collectibles Pricing, Auction Repeat Sales and Transaction Costs. Repeat-sales methods track the same work at different sale dates and control for heterogeneity, but selection bias remains: only works re-auctioned and sold enter the sample, while unsold and long-held works are omitted. [1][2]

## Intuition

Every artwork is unique, and auction sales are skewed toward attention-grabbing pieces, so a simple average overstates returns. Many lots fail to sell and low-end works are rarely recorded, creating survivorship bias; when the same work reappears, buyer commissions and mean reversion also move the price. Art indices must account for sample selection, transaction costs and repeat-sales methods rather than naive averages.

## Formal expression

Writing the relation as a conditional function gives Price index = F(Heterogeneous works, Auction selection, Transaction costs; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (High survivorship bias/Baseline/Repeat-sales regression/Higher buyer premium: 60/72/92/64 realisable-return index points) only illustrate this relation and are not measured data.

## Conditions

Art-market data are largely private auction records with limited coverage; tax, estate planning and cross-border shipping rules change holding costs and returns, so headline auction prices are insufficient.

Auction returns must deduct buyer and seller commissions, insurance, shipping and restoration; bid-ask spreads can be large, and sales across houses, cities and periods cannot be combined mechanically into one index. [2][3]

## Worked example

Art and collectibles are highly heterogeneous, and only works that resell and sell enter repeat-sales samples. Looking only at top auction prices and successful sales gives a realisable-return index of 60; the baseline is 72; repeat-sales or hedonic models that control for work characteristics and deduct commissions and insurance reach 92; higher buyer premiums and more unsold lots cut it to 64. Ignoring unsold and long-held works systematically overstates returns.

| Scenario | Value (realisable-return index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| High survivorship bias | 60 | -12 | -16.7% |
| Baseline | 72 | 0 | 0.0% |
| Repeat-sales regression | 92 | +20 | 27.8% |
| Higher buyer premium | 64 | -8 | -11.1% |

Taking Baseline (72 realisable-return index points) as the baseline, Repeat-sales regression is 92: the difference is 92 − 72 = +20 (realisable-return index points), or (+20 ÷ 72) × 100% = 27.8%; Higher buyer premium is 64, a difference of 64 − 72 = -8 (realisable-return index points), or (-8 ÷ 72) × 100% = -11.1%. Collectible return estimates must state sample selection, commission and insurance deductions, and how unsold lots are treated; auction records are evidence of a sale, not the realisable return of an asset class.

The table for "Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices" recomputes teaching assumptions in realisable-return index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Using one sale total as a market index, or ignoring unsold lots and commissions when estimating returns.

Collectible returns show high volatility, low liquidity and sentiment premia; using art as a diversifier requires estimates of correlation, transaction costs and holding periods, not just stories of star lots. [4][5]

## Related

- Prerequisite: MKT-001 (Assets and Instruments); related reading: MKT-028 (Collectibles and Other Alternatives); MKT-030 (Collectibles: Valuation, Authenticity and Liquidity).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices"; figures 2 and 3 use one set of teaching assumptions in realisable-return index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-097-en-1-title mkt-097-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-097-en-1-title">Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices Figure 1</title>
    <desc id="mkt-097-en-1-desc">Figure 1 shows the mechanism chain in &quot;Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices&quot;: Heterogeneous works, Auction selection, Transaction costs, Price index; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Heterogeneous</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">works</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Auction</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">selection</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Transaction</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">costs</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Price index</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Heterogeneous → Auction → Transaction → Price index</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Heterogeneous works&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-097-en-2-title mkt-097-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-097-en-2-title">Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices Figure 2</title>
    <desc id="mkt-097-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices&quot;: High survivorship bias 60, Baseline 72, Repeat-sales regression 92, Higher buyer premium 64, in realisable-return index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">High survivorship</text>
    <rect x="180" y="68" width="111" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="297" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">60</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="133" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="319" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">72</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Repeat-sales</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">92</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Higher buyer premium</text>
    <rect x="180" y="200" width="118" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="304" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (60 / 72 / 92 / 64). Unit: realisable-return index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-097-en-3-title mkt-097-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-097-en-3-title">Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices Figure 3</title>
    <desc id="mkt-097-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices&quot;: High survivorship bias 60, Baseline 72, Repeat-sales regression 92, Higher buyer premium 64, baseline 72, in realisable-return index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">60</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">High</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">survivorship</text>
    <rect x="145" y="135" width="56" height="85" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="128" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">72</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">92</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Repeat-sales</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">regression</text>
    <rect x="355" y="165" width="56" height="55" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="158" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Higher</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">buyer</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 72; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 72). Unit: realisable-return index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Heterogeneous works" to "Price index" as a conditional chain. If someone sees improvement in "Heterogeneous works" and concludes that "Price index" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "High survivorship bias" with "Repeat-sales regression": how do Auction selection and Transaction costs change, and how do those changes push Price index to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Repeat-sales regression).** The worked example gives High survivorship bias 60, Baseline 72, Repeat-sales regression 92 and Higher buyer premium 64 (unit: realisable-return index points). Compute the gap and percentage change of Repeat-sales regression versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Higher buyer premium).** Compute the gap and ratio between Higher buyer premium 64 and High survivorship bias 60 (ratio to two decimals), then compute the percentage change of Higher buyer premium versus baseline 72 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "NBER Working Papers and History" (NBER). What kind of claim about "Heterogeneous works" or "Auction selection" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 60, 72, 92 and 64 (High survivorship bias, Baseline, Repeat-sales regression, Higher buyer premium; unit: realisable-return index points). What type of evidence are these numbers? If a report says the Higher buyer premium scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Collectible return estimates must state sample selection, commission and insurance deductions, and how unsold lots are treated; auction records are evidence of a sale, not the realisable return of an asset class." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-028 ("Collectibles and Other Alternatives"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Auction selection → Transaction costs" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Price index" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Collectible return estimates must state sample selection, commission and insurance deductions, and how unsold lots are treated; auction records are evidence of a sale, not the realisable return of an asset class." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Higher buyer premium (64 realisable-return index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Heterogeneous works" → "Auction selection" → "Transaction costs" → "Price index"; unless "Auction selection" or "Transaction costs" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "High survivorship bias", the combination of Auction selection and Transaction costs leaves Price index at 60 (realisable-return index points); under "Repeat-sales regression" both improve and Price index reaches 92. The chain breaks if Auction selection is offset by an external institutional or price shock, or if Transaction costs cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 92 − 72 = +20 (realisable-return index points); percentage change (+20 ÷ 72) × 100% = 27.8%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 64 − 60 = +4 (realisable-return index points); ratio 64 ÷ 60 ≈ 1.07; versus baseline (64 − 72) ÷ 72 × 100% = -11.1%. Higher buyer premium (64) is above the lowest High survivorship bias (60); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Heterogeneous works" and "Auction selection". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Transaction costs" to "Price index", and the teaching value 72 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 72. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in realisable-return index points with Higher buyer premium set to 64, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Price index; (ii) the unit (realisable-return index points) and baseline scenario (Baseline, baseline value 72); (iii) the four scenario labels and values (High survivorship bias, Baseline, Repeat-sales regression, Higher buyer premium); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Heterogeneous works" that moves both "Auction selection" and "Price index", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Transaction costs". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Price index should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Auction selection" and "Transaction costs" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the realisable-return index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Auction selection" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Transaction costs" are comparable; and (iii) whether the measurement convention and baseline (72) for realisable-return index points are consistent. Conditional hypothesis: if these three conditions hold, then "Collectible return estimates must state sample selection, commission and insurance deductions, and how unsold lots are treated; auction records are evidence of a sale, not the realisable return of an asset class."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (realisable-return index points), baseline (Baseline, baseline value 72) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 92 − 72 = +20, 27.8%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] NBER Working Papers and History (NBER) | checks definitions, conventions or institutional background for "Heterogeneous works" and "Auction selection"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Net acquisition of financial assets (% of GDP) — World Development Indicators (World Bank) | checks institutional facts and measurement conventions behind "Auction selection" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] OECD data (OECD) | checks evidence or measurement conventions linking "Transaction costs" to "Price index"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Back to Basics: Economic Concepts Explained (IMF) | offers alternative explanations, cross-case context or background for "Price index"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Investor.gov: investor education (SEC) | adds research background and further-reading leads on "Heterogeneous works"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Art and Collectibles Pricing: Auction Records, Transaction Costs and Price Indices", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-MKT-028-01"></div>

## Sources

1. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
2. World Bank. *Net acquisition of financial assets (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.GD.ZS> (accessed 2026-12-22)
3. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
4. International Monetary Fund. *Back to Basics: Economic Concepts Explained*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-12-22)
5. U.S. Securities and Exchange Commission, Investor Education. *Investor.gov: investor education*. SEC. <https://www.investor.gov/> (accessed 2026-12-22)
