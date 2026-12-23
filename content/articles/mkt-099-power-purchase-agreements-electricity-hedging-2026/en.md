---
lang: en
title: "Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables"
slug: power-purchase-agreements-electricity-hedging-2026
summary: "Electricity is hard to store cheaply, so prices reflect instantaneous supply, demand and grid constraints, allowing peak–off-peak spreads and curtailment at the same time."
---

## Definition

Electricity is hard to store cheaply, so prices reflect instantaneous supply, demand and grid constraints, allowing peak–off-peak spreads and curtailment at the same time. This article explains fixed-price PPAs, contracts for difference and renewable structures, and their effects on cash flow and basis risk.

The analysis connects Power Purchase Agreement, Electricity Hedging and Peak–Off-Peak Spread. Wholesale power prices reflect marginal plant cost, fuel prices, load and transmission congestion; renewables have low marginal cost and can depress spot prices when wind and solar are strong, creating price cannibalisation that weakens investment payback. [1][2]

## Intuition

Electricity cannot be stockpiled like coal; once generated it must be used immediately, so spot prices vary sharply by hour. Solar and wind push daytime prices down while evening peaks push them up, which creates the peak-valley spread. Retailers lock prices through long-term power-purchase agreements, but if customers concentrate their use in cheap hours the contract carries basis risk.

## Formal expression

Writing the relation as a conditional function gives Basis risk = F(Power spot price, Peak-valley spread, PPA structure; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Baseload fixed price/Baseline/Contract for difference/High curtailment: 74/68/92/48 power-sales revenue index points) only illustrate this relation and are not measured data.

## Conditions

Electricity market design, subsidies and grid rules vary by region; dispatch priorities for hydro, gas and coal differ, so one market’s peak–off-peak structure does not transfer directly.

PPAs allocate long-term price risk between developers and offtakers: fixed-price contracts transfer spot risk but leave volume, availability and settlement basis; contracts for difference settle against a reference price, and term, settlement point and credit support determine real protection. [2][3]

## Worked example

Electricity is costly to store, so prices reflect instantaneous supply, demand and network constraints. A fixed-price baseload PPA scores 74 on a power-sales revenue index, the baseline 68, a contract for difference hedges part of spot volatility and scores 92, and high wind and solar output with curtailment lowers captured prices and cuts the index to 48. PPAs reduce price risk but leave basis, shape and settlement risk.

| Scenario | Value (power-sales revenue index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Baseload fixed price | 74 | +6 | 8.8% |
| Baseline | 68 | 0 | 0.0% |
| Contract for difference | 92 | +24 | 35.3% |
| High curtailment | 48 | -20 | -29.4% |

Taking Baseline (68 power-sales revenue index points) as the baseline, Contract for difference is 92: the difference is 92 − 68 = +24 (power-sales revenue index points), or (+24 ÷ 68) × 100% = 35.3%; High curtailment is 48, a difference of 48 − 68 = -20 (power-sales revenue index points), or (-20 ÷ 68) × 100% = -29.4%. Analyse PPAs through baseload, peak-valley shape and renewable capture prices; a fixed price does not remove all risk, and settlement rules determine who bears the remaining basis risk.

The table for "Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables" recomputes teaching assumptions in power-sales revenue index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Treating the annual average power price as the whole revenue story, or assuming a fixed-price PPA removes all market risk.

Storage and flexible demand can capture peak–off-peak spreads but face round-trip efficiency, lifetime and capacity degradation; grid connection, ancillary services and capacity payments change project returns, so hedging must use hourly profiles rather than annual averages. [4][5]

## Related

- Prerequisite: MKT-001 (Assets and Instruments); related reading: MKT-013 (Crude Oil and Refined Products); MKT-014 (Natural Gas and Electricity Markets).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables"; figures 2 and 3 use one set of teaching assumptions in power-sales revenue index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-099-en-1-title mkt-099-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-099-en-1-title">Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables Figure 1</title>
    <desc id="mkt-099-en-1-desc">Figure 1 shows the mechanism chain in &quot;Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables&quot;: Power spot price, Peak-valley spread, PPA structure, Basis risk; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Power spot</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">price</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Peak-valley</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">spread</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">PPA structure</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Basis risk</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Power spot → Peak-valley → PPA structure → Basis risk</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Power spot price&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-099-en-2-title mkt-099-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-099-en-2-title">Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables Figure 2</title>
    <desc id="mkt-099-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables&quot;: Baseload fixed price 74, Baseline 68, Contract for difference 92, High curtailment 48, in power-sales revenue index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Baseload fixed price</text>
    <rect x="180" y="68" width="137" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="323" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">74</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="126" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="312" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Contract for</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">92</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">High curtailment</text>
    <rect x="180" y="200" width="89" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="275" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (74 / 68 / 92 / 48). Unit: power-sales revenue index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-099-en-3-title mkt-099-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-099-en-3-title">Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables Figure 3</title>
    <desc id="mkt-099-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables&quot;: Baseload fixed price 74, Baseline 68, Contract for difference 92, High curtailment 48, baseline 68, in power-sales revenue index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="109" width="56" height="111" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="102" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseload</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">fixed</text>
    <rect x="145" y="125" width="56" height="95" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="118" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">92</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Contract</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">for</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">High</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">curtailment</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 68; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 68). Unit: power-sales revenue index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Power spot price" to "Basis risk" as a conditional chain. If someone sees improvement in "Power spot price" and concludes that "Basis risk" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Baseload fixed price" with "Contract for difference": how do Peak-valley spread and PPA structure change, and how do those changes push Basis risk to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Contract for difference).** The worked example gives Baseload fixed price 74, Baseline 68, Contract for difference 92 and High curtailment 48 (unit: power-sales revenue index points). Compute the gap and percentage change of Contract for difference versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (High curtailment).** Compute the gap and ratio between High curtailment 48 and Baseload fixed price 74 (ratio to two decimals), then compute the percentage change of High curtailment versus baseline 68 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "EIA energy data" (EIA). What kind of claim about "Power spot price" or "Peak-valley spread" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 74, 68, 92 and 48 (Baseload fixed price, Baseline, Contract for difference, High curtailment; unit: power-sales revenue index points). What type of evidence are these numbers? If a report says the High curtailment scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Analyse PPAs through baseload, peak-valley shape and renewable capture prices; a fixed price does not remove all risk, and settlement rules determine who bears the remaining basis risk." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-013 ("Crude Oil and Refined Products"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Peak-valley spread → PPA structure" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Basis risk" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Analyse PPAs through baseload, peak-valley shape and renewable capture prices; a fixed price does not remove all risk, and settlement rules determine who bears the remaining basis risk." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario High curtailment (48 power-sales revenue index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Power spot price" → "Peak-valley spread" → "PPA structure" → "Basis risk"; unless "Peak-valley spread" or "PPA structure" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Baseload fixed price", the combination of Peak-valley spread and PPA structure leaves Basis risk at 74 (power-sales revenue index points); under "Contract for difference" both improve and Basis risk reaches 92. The chain breaks if Peak-valley spread is offset by an external institutional or price shock, or if PPA structure cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 92 − 68 = +24 (power-sales revenue index points); percentage change (+24 ÷ 68) × 100% = 35.3%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 74 = -26 (power-sales revenue index points); ratio 48 ÷ 74 ≈ 0.65; versus baseline (48 − 68) ÷ 68 × 100% = -29.4%. High curtailment (48) is above the lowest Baseload fixed price (74); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Power spot price" and "Peak-valley spread". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "PPA structure" to "Basis risk", and the teaching value 68 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 68. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in power-sales revenue index points with High curtailment set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Basis risk; (ii) the unit (power-sales revenue index points) and baseline scenario (Baseline, baseline value 68); (iii) the four scenario labels and values (Baseload fixed price, Baseline, Contract for difference, High curtailment); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Power spot price" that moves both "Peak-valley spread" and "Basis risk", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "PPA structure". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Basis risk should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Peak-valley spread" and "PPA structure" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the power-sales revenue index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Peak-valley spread" operates in the same way in the target setting; (ii) whether the constraints or costs behind "PPA structure" are comparable; and (iii) whether the measurement convention and baseline (68) for power-sales revenue index points are consistent. Conditional hypothesis: if these three conditions hold, then "Analyse PPAs through baseload, peak-valley shape and renewable capture prices; a fixed price does not remove all risk, and settlement rules determine who bears the remaining basis risk."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (power-sales revenue index points), baseline (Baseline, baseline value 68) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 92 − 68 = +24, 35.3%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] EIA energy data (EIA) | checks definitions, conventions or institutional background for "Power spot price" and "Peak-valley spread"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Basics of Futures Trading (CFTC) | checks institutional facts and measurement conventions behind "Peak-valley spread" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] OECD data (OECD) | checks evidence or measurement conventions linking "PPA structure" to "Basis risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Carbon dioxide (CO2) emissions from Power Industry (Energy) (Mt CO2e) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Basis risk"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Back to Basics: Economic Concepts Explained (IMF) | adds research background and further-reading leads on "Power spot price"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Power Purchase Agreements and Electricity Hedging: Baseload, Peak and Renewables", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-MKT-013-01"></div>

## Sources

1. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/> (accessed 2026-12-22)
2. U.S. Commodity Futures Trading Commission. *Basics of Futures Trading*. CFTC. <https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm> (accessed 2026-12-22)
3. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-12-22)
4. World Bank. *Carbon dioxide (CO2) emissions from Power Industry (Energy) (Mt CO2e) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EN.GHG.CO2.PI.MT.CE.AR5> (accessed 2026-12-22)
5. International Monetary Fund. *Back to Basics: Economic Concepts Explained*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-12-22)
