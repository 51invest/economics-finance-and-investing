---
lang: en
title: "Indices and Investment Benchmarks: Case Study on \"Broad-Market Indices\" and \"Sector Indices\""
slug: mkt-m03-case-2026
summary: "This case compares the selection, weighting and rebalancing rules of broad-market, sector and style indices, and explains overlaps, concentration and sources of tracking error."
---

## Definition

An index is a rules-based basket of securities with a weighting scheme. Broad-market indices span sectors to represent the market, sector indices concentrate on one industry, and style indices select by size, value, growth or dividend factors; weighting can be market-cap, equal, free-float or fundamental, and rebalancing frequency and buffers determine turnover. [1][2]

## Intuition

A broad-market index is not the average stock: under cap weighting a few mega-caps dominate and can drive performance, while a sector index of dozens of stocks still concentrates in one industry. Indices with different names can overlap heavily, so holding two does not necessarily diversify. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Index methodology → Selection and weighting → Rebalancing and turnover → Concentration and relative performance. Across the four teaching scenarios (Concentrated cap index, Broad-market baseline, Free float with buffers, Sector additions at peak), Concentration and relative performance takes 68 / 100 / 114 / 56 (index-representativeness index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Index comparison fits public indices with transparent methodology and tradable constituents. Leveraged, synthetic, opaque OTC-priced or rule-changing indices diverge from nominal risk; cross-border indices also face currency, withholding tax and time-zone effects. [3][4]

## Worked example

Suppose the top five constituents make up 40% of a cap-weighted broad index but only 22% under free-float weighting. When technology rallies, the cap-weighted index gains more but carries higher concentration; adding a 20% sector index whose holdings overlap heavily adds little real diversification. [4][5]

| Scenario | Value (index-representativeness index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Concentrated cap index | 68 | -32 | -32.0% |
| Broad-market baseline | 100 | 0 | 0.0% |
| Free float with buffers | 114 | +14 | 14.0% |
| Sector additions at peak | 56 | -44 | -44.0% |

Taking Broad-market baseline (100 index-representativeness index points) as the baseline, Free float with buffers is 114: the difference is 114 − 100 = +14 (index-representativeness index points), or (+14 ÷ 100) × 100% = 14.0%; Sector additions at peak is 56, a difference of 56 − 100 = -44 (index-representativeness index points), or (-44 ÷ 100) × 100% = -44.0%. Comparing indices starts with methodology: universe, weighting, rebalancing and taxes determine risk and return; broad market is not risk-free, and sector or style indices need separate concentration checks.

The table for "Indices and Investment Benchmarks: Case Study on "Broad-Market Indices" and "Sector Indices"" recomputes teaching assumptions in index-representativeness index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading treats historical index returns as achievable or ignores overlap and concentration. Backtests without costs and taxes overstate returns; sector indices may add high-valuation firms near peaks, and rebalancing can buy into momentum. [1][5]

## Related

- Prerequisite: MKT-005 (Indices and Investment Benchmarks); related reading: MKT-005 (Indices and Investment Benchmarks); MKT-035 (Index Construction: Free Float and Benchmark Selection).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Indices and Investment Benchmarks: Case Study on "Broad-Market Indices" and "Sector Indices""; figures 2 and 3 use one set of teaching assumptions in index-representativeness index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="mkt-074-en-1-title mkt-074-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-074-en-1-title">Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot; Figure 1</title>
    <desc id="mkt-074-en-1-desc">Figure 1 shows the mechanism chain in &quot;Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot;&quot;: Index methodology, Selection and weighting, Rebalancing and turnover, Concentration and relative performance; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Index</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">methodology</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Selection and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">weighting</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Rebalancing</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and turnover</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Concentration</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">and relative</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Index → Selection and → Rebalancing → Concentration</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Index methodology&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-074-en-2-title mkt-074-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-074-en-2-title">Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot; Figure 2</title>
    <desc id="mkt-074-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot;&quot;: Concentrated cap index 68, Broad-market baseline 100, Free float with buffers 114, Sector additions at peak 56, in index-representativeness index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Concentrated cap</text>
    <rect x="180" y="68" width="101" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="287" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Broad-market</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Free float with</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Sector additions at</text>
    <rect x="180" y="200" width="84" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="270" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">56</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (68 / 100 / 114 / 56). Unit: index-representativeness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-074-en-3-title mkt-074-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-074-en-3-title">Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot; Figure 3</title>
    <desc id="mkt-074-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot;&quot;: Concentrated cap index 68, Broad-market baseline 100, Free float with buffers 114, Sector additions at peak 56, baseline 100, in index-representativeness index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Concentrated</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">cap index</text>
    <rect x="145" y="89" width="56" height="131" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="82" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Broad-market</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Free</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">float</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">56</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Sector</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">additions</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: index-representativeness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-074-en-4-title mkt-074-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-074-en-4-title">Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot; Figure 4</title>
    <desc id="mkt-074-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Indices and Investment Benchmarks: Case Study on &quot;Broad-Market Indices&quot; and &quot;Sector Indices&quot;&quot; in two columns: the left covers &quot;Index methodology&quot;, &quot;Selection and weighting&quot;, &quot;Rebalancing and turnover&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Index methodology&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Selection</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">and weighting&quot; to &quot;Rebalancing</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Comparing indices starts</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">with methodology: universe,</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Concentration and relative</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Selection and weighting&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Index methodology&quot; → &quot;Concentration and relative performance&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Index methodology" to "Concentration and relative performance" as a conditional chain. If someone sees improvement in "Index methodology" and concludes that "Concentration and relative performance" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Concentrated cap index" with "Free float with buffers": how do Selection and weighting and Rebalancing and turnover change, and how do those changes push Concentration and relative performance to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Free float with buffers).** The worked example gives Concentrated cap index 68, Broad-market baseline 100, Free float with buffers 114 and Sector additions at peak 56 (unit: index-representativeness index points). Compute the gap and percentage change of Free float with buffers versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Sector additions at peak).** Compute the gap and ratio between Sector additions at peak 56 and Concentrated cap index 68 (ratio to two decimals), then compute the percentage change of Sector additions at peak versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Index Funds" (Investor.gov). What kind of claim about "Index methodology" or "Selection and weighting" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 68, 100, 114 and 56 (Concentrated cap index, Broad-market baseline, Free float with buffers, Sector additions at peak; unit: index-representativeness index points). What type of evidence are these numbers? If a report says the Sector additions at peak scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Comparing indices starts with methodology: universe, weighting, rebalancing and taxes determine risk and return; broad market is not risk-free, and sector or style indices need separate concentration checks." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes MKT-005 ("Indices and Investment Benchmarks"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Selection and weighting → Rebalancing and turnover" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Concentration and relative performance" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Comparing indices starts with methodology: universe, weighting, rebalancing and taxes determine risk and return; broad market is not risk-free, and sector or style indices need separate concentration checks." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Sector additions at peak (56 index-representativeness index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Concentrated cap index, Broad-market baseline, Free float with buffers and Sector additions at peak at 68 / 100 / 114 / 56 (index-representativeness index points). If a report cites only Free float with buffers (114) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Concentration and relative performance", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Index methodology → Selection and weighting → Rebalancing and turnover → Concentration and relative performance" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Index methodology" → "Selection and weighting" → "Rebalancing and turnover" → "Concentration and relative performance"; unless "Selection and weighting" or "Rebalancing and turnover" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Concentrated cap index", the combination of Selection and weighting and Rebalancing and turnover leaves Concentration and relative performance at 68 (index-representativeness index points); under "Free float with buffers" both improve and Concentration and relative performance reaches 114. The chain breaks if Selection and weighting is offset by an external institutional or price shock, or if Rebalancing and turnover cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (index-representativeness index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 56 − 68 = -12 (index-representativeness index points); ratio 56 ÷ 68 ≈ 0.82; versus baseline (56 − 100) ÷ 100 × 100% = -44.0%. Sector additions at peak (56) is above the lowest Concentrated cap index (68); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Index methodology" and "Selection and weighting". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Rebalancing and turnover" to "Concentration and relative performance", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in index-representativeness index points with Sector additions at peak set to 56, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Concentration and relative performance; (ii) the unit (index-representativeness index points) and baseline scenario (Broad-market baseline, baseline value 100); (iii) the four scenario labels and values (Concentrated cap index, Broad-market baseline, Free float with buffers, Sector additions at peak); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Index methodology" that moves both "Selection and weighting" and "Concentration and relative performance", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Rebalancing and turnover". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Concentration and relative performance should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Selection and weighting" and "Rebalancing and turnover" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the index-representativeness index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Selection and weighting" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Rebalancing and turnover" are comparable; and (iii) whether the measurement convention and baseline (100) for index-representativeness index points are consistent. Conditional hypothesis: if these three conditions hold, then "Comparing indices starts with methodology: universe, weighting, rebalancing and taxes determine risk and return; broad market is not risk-free, and sector or style indices need separate concentration checks."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (index-representativeness index points), baseline (Broad-market baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Broad-market baseline (100) and the other scenarios Concentrated cap index and Sector additions at peak. Accurate version: under teaching assumptions in index-representativeness index points, Free float with buffers is 114, used to show the "Selection and weighting → Rebalancing and turnover" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Rebalancing and turnover and Concentration and relative performance rules out the misreading that a change in "Index methodology" alone implies the outcome. Second, comparative or counterfactual evidence where "Selection and weighting" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Broad-market baseline" as the baseline, observe (1) a change indicator for "Index methodology"; (2) intermediate indicators for "Selection and weighting" and "Rebalancing and turnover"; and (3) an outcome indicator for "Concentration and relative performance" measured in index-representativeness index points or a compatible convention. Boundary: Comparing indices starts with methodology: universe, weighting, rebalancing and taxes determine risk and return; broad market is not risk-free, and sector or style indices need separate concentration checks.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Index Funds (Investor.gov) | checks definitions, conventions or institutional background for "Index methodology" and "Selection and weighting"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] MSCI Global Investable Market Indexes Methodology (October 2026) (MSCI) | checks institutional facts and measurement conventions behind "Selection and weighting" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Nasdaq-100 Index Methodology (Nasdaq) | checks evidence or measurement conventions linking "Rebalancing and turnover" to "Concentration and relative performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] MSCI Mexico ESG Select Focus Index Methodology (November 2024) (MSCI) | offers alternative explanations, cross-case context or background for "Concentration and relative performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Investor Bulletin: Exchange-Traded Funds (ETFs) (U.S. Securities and Exchange Commission) | adds research background and further-reading leads on "Index methodology"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] MSCI Equity Indexes August 2026 Index Review (MSCI Inc.) | checks definitions, conventions or institutional background for "Index methodology" and "Selection and weighting"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Mark-to-Market (CME Group) | checks institutional facts and measurement conventions behind "Selection and weighting" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] Learn about Basis: Grains (CME Group) | checks evidence or measurement conventions linking "Rebalancing and turnover" to "Concentration and relative performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] B-READY: Market Competition Pillar 2: Public Services that Promote Market Competition — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Concentration and relative performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] Endorsement of Education Sector Plan (year) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Index methodology"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] International aid disbursed to basic education, Sweden to Cambodia (USD million) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Index methodology" and "Selection and weighting"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] International aid disbursed to basic education, JICA to Laos (USD million) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Selection and weighting" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] International aid to basic education executed by WFP in Madagascar (USD million) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Rebalancing and turnover" to "Concentration and relative performance"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Indices and Investment Benchmarks: Case Study on "Broad-Market Indices" and "Sector Indices"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-MKT-005-01"></div>

<div data-photo="PH-MKT-074-01"></div>

## Sources

1. U.S. Securities and Exchange Commission, Investor.gov. *Index Funds*. Investor.gov. <https://www.investor.gov/introduction-investing/investing-basics/investment-products/mutual-funds-and-exchange-traded-4> (accessed: 2026-10-30)
2. MSCI. *MSCI Global Investable Market Indexes Methodology (October 2026)*. MSCI. <https://www.msci.com/index/methodology/latest/GIMI> (accessed: 2026-10-30)
3. Nasdaq. *Nasdaq-100 Index Methodology*. Nasdaq. <https://indexes.nasdaqomx.com/docs/Methodology_NDX.pdf> (accessed: 2026-11-05)
4. MSCI. *MSCI Mexico ESG Select Focus Index Methodology (November 2024)*. MSCI. <https://www.msci.com/documents/10199/8fc10905-d2e0-ccf7-f1fc-f024120e1951> (accessed: 2026-11-05)
5. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy. *Investor Bulletin: Exchange-Traded Funds (ETFs)*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/alerts/etfs.pdf> (accessed: 2026-11-21)
6. MSCI Inc.. *MSCI Equity Indexes August 2026 Index Review*. MSCI Inc.. <https://ir.msci.com/news-releases/news-release-details/msci-equity-indexes-august-2026-index-review> (accessed: 2026-11-21)
7. CME Group. *Mark-to-Market*. CME Group. <https://www.cmegroup.com/education/courses/introduction-to-futures/mark-to-market.html> (accessed: 2026-11-21)
8. CME Group. *Learn about Basis: Grains*. CME Group. <https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains.html> (accessed: 2026-11-25)
9. World Bank. *B-READY: Market Competition Pillar 2: Public Services that Promote Market Competition — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.P2> (accessed 2026-12-19)
10. World Bank. *Endorsement of Education Sector Plan (year) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/7.2_ESP.ENDORSEMENT> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to basic education, Sweden to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_KHM.BAS.AID.SWE> (accessed 2026-12-19)
12. World Bank. *International aid disbursed to basic education, JICA to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_LAO.BAS.AID.JICA> (accessed 2026-12-19)
13. World Bank. *International aid to basic education executed by WFP in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.6_MDG.BAS.AID.WFP> (accessed 2026-12-19)
