---
lang: en
title: "Trend, Price and Volume: Case Study on \"Candlesticks\" and \"Trend\""
slug: inv-m07-case-2026
summary: "This case explains the behavioural meaning of candlesticks, trends, volume and support-resistance, while showing how sample selection, hindsight labelling and false precision overstate technical analysis."
---

## Definition

Technical analysis reads supply and demand through price, volume and time structure; a candlestick records open, close, high and low over a period, a trend is a persistent shift in the centre of price, and support or resistance are zones where buying and selling clustered. It assumes prices incorporate public information and trading behaviour reveals short-term supply-demand clues. [1][2]

## Intuition

Many traders were trapped or took profits at a price, so when the market returns they sell or take gains, creating resistance; that is only a probabilistic supply-demand clue. If failed patterns are ignored after the fact and only successes reviewed, any chart looks accurate; real testing records entry rules in advance and measures hit rate, payoff and costs. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Price and volume records → Trends and key levels → Trader behaviour and liquidity → Signal hit rate and risk management. Across the four teaching scenarios (Frequent pattern failure, Trend-signal baseline, Multi-timeframe confirmation with risk control, Low-volume false breakout), Signal hit rate and risk management takes 64 / 100 / 108 / 48 (technical-signal robustness index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Technical analysis suits liquid, continuously traded markets where short-run supply-demand shifts matter; in illiquid single stocks, long-horizon fundamental investing or around major announcements, gaps and noise break signals. It cannot replace valuation and risk management and serves only as an execution and risk-control aid. [3][4]

## Worked example

Suppose a stock repeatedly stalls at 50 yuan; when it breaks above 50 on volume twice the 20-day average and holds for 3 days, history shows a 55% chance of gains over 20 days with average odds of 1.2. Chasing without volume raises false-breakout odds, and trading costs can erase the edge. [4][5]

| Scenario | Value (technical-signal robustness index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Frequent pattern failure | 64 | -36 | -36.0% |
| Trend-signal baseline | 100 | 0 | 0.0% |
| Multi-timeframe confirmation with risk control | 108 | +8 | 8.0% |
| Low-volume false breakout | 48 | -52 | -52.0% |

Taking Trend-signal baseline (100 technical-signal robustness index points) as the baseline, Multi-timeframe confirmation with risk control is 108: the difference is 108 − 100 = +8 (technical-signal robustness index points), or (+8 ÷ 100) × 100% = 8.0%; Low-volume false breakout is 48, a difference of 48 − 100 = -52 (technical-signal robustness index points), or (-52 ÷ 100) × 100% = -52.0%. Technical analysis can be a tool for reading supply-demand and enforcing discipline, but it must be tested with pre-set rules, out-of-sample statistics and risk controls; chart targets are not precise forecasts.

The table for "Trend, Price and Volume: Case Study on "Candlesticks" and "Trend"" recomputes teaching assumptions in technical-signal robustness index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading treats chart patterns as causal laws or precise forecasts, such as a head-and-shoulders neckline guaranteeing a target price. Patterns are probability distributions, not guarantees; without stops, position sizing and out-of-sample validation even clean charts can fail repeatedly. [1][5]

## Related

- Prerequisite: INV-013 (Trend, Price and Volume); related reading: INV-013 (Trend, Price and Volume); INV-014 (Common Technical Indicators: Calculation and Limits).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Trend, Price and Volume: Case Study on "Candlesticks" and "Trend""; figures 2 and 3 use one set of teaching assumptions in technical-signal robustness index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-058-en-1-title inv-058-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-en-1-title">Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot; Figure 1</title>
    <desc id="inv-058-en-1-desc">Figure 1 shows the mechanism chain in &quot;Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot;&quot;: Price and volume records, Trends and key levels, Trader behaviour and liquidity, Signal hit rate and risk management; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Price and</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">volume</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Trends and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">key levels</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Trader</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">behaviour and</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Signal hit</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">rate and risk</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Price and → Trends and → Trader → Signal hit</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Price and volume records&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-058-en-2-title inv-058-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-en-2-title">Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot; Figure 2</title>
    <desc id="inv-058-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot;&quot;: Frequent pattern failure 64, Trend-signal baseline 100, Multi-timeframe confirmation with risk control 108, Low-volume false breakout 48, in technical-signal robustness index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Frequent pattern</text>
    <rect x="180" y="68" width="101" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="287" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Trend-signal</text>
    <rect x="180" y="112" width="157" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="343" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Multi-timeframe</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">108</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Low-volume false</text>
    <rect x="180" y="200" width="76" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="262" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 108 / 48). Unit: technical-signal robustness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-058-en-3-title inv-058-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-en-3-title">Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot; Figure 3</title>
    <desc id="inv-058-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot;&quot;: Frequent pattern failure 64, Trend-signal baseline 100, Multi-timeframe confirmation with risk control 108, Low-volume false breakout 48, baseline 100, in technical-signal robustness index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="148" width="56" height="72" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="141" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Frequent</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">pattern</text>
    <rect x="145" y="76" width="56" height="144" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="69" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Trend-signal</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">108</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Multi-timeframe</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">confirmation</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low-volume</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">false</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: technical-signal robustness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-058-en-4-title inv-058-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-058-en-4-title">Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot; Figure 4</title>
    <desc id="inv-058-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Trend, Price and Volume: Case Study on &quot;Candlesticks&quot; and &quot;Trend&quot;&quot; in two columns: the left covers &quot;Price and volume records&quot;, &quot;Trends and key levels&quot;, &quot;Trader behaviour and liquidity&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Price and volume records&quot;</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">is observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Trends and</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">key levels&quot; to &quot;Trader</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Technical analysis can be a</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">tool for reading supply-demand</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Signal hit rate and risk</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Trends and key levels&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Price and volume records&quot; → &quot;Signal hit rate and risk management&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Price and volume records" to "Signal hit rate and risk management" as a conditional chain. If someone sees improvement in "Price and volume records" and concludes that "Signal hit rate and risk management" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Frequent pattern failure" with "Multi-timeframe confirmation with risk control": how do Trends and key levels and Trader behaviour and liquidity change, and how do those changes push Signal hit rate and risk management to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Multi-timeframe confirmation with risk control).** The worked example gives Frequent pattern failure 64, Trend-signal baseline 100, Multi-timeframe confirmation with risk control 108 and Low-volume false breakout 48 (unit: technical-signal robustness index points). Compute the gap and percentage change of Multi-timeframe confirmation with risk control versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Low-volume false breakout).** Compute the gap and ratio between Low-volume false breakout 48 and Frequent pattern failure 64 (ratio to two decimals), then compute the percentage change of Low-volume false breakout versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Technical Indicator Guide: Simple Moving Average (SMA)" (Fidelity Investments). What kind of claim about "Price and volume records" or "Trends and key levels" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 108 and 48 (Frequent pattern failure, Trend-signal baseline, Multi-timeframe confirmation with risk control, Low-volume false breakout; unit: technical-signal robustness index points). What type of evidence are these numbers? If a report says the Low-volume false breakout scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Technical analysis can be a tool for reading supply-demand and enforcing discipline, but it must be tested with pre-set rules, out-of-sample statistics and risk controls; chart targets are not precise forecasts." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-013 ("Trend, Price and Volume"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Trends and key levels → Trader behaviour and liquidity" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Signal hit rate and risk management" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Technical analysis can be a tool for reading supply-demand and enforcing discipline, but it must be tested with pre-set rules, out-of-sample statistics and risk controls; chart targets are not precise forecasts." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Low-volume false breakout (48 technical-signal robustness index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Frequent pattern failure, Trend-signal baseline, Multi-timeframe confirmation with risk control and Low-volume false breakout at 64 / 100 / 108 / 48 (technical-signal robustness index points). If a report cites only Multi-timeframe confirmation with risk control (108) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Signal hit rate and risk management", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Price and volume records → Trends and key levels → Trader behaviour and liquidity → Signal hit rate and risk management" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Price and volume records" → "Trends and key levels" → "Trader behaviour and liquidity" → "Signal hit rate and risk management"; unless "Trends and key levels" or "Trader behaviour and liquidity" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Frequent pattern failure", the combination of Trends and key levels and Trader behaviour and liquidity leaves Signal hit rate and risk management at 64 (technical-signal robustness index points); under "Multi-timeframe confirmation with risk control" both improve and Signal hit rate and risk management reaches 108. The chain breaks if Trends and key levels is offset by an external institutional or price shock, or if Trader behaviour and liquidity cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 108 − 100 = +8 (technical-signal robustness index points); percentage change (+8 ÷ 100) × 100% = 8.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (technical-signal robustness index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Low-volume false breakout (48) is above the lowest Frequent pattern failure (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Price and volume records" and "Trends and key levels". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Trader behaviour and liquidity" to "Signal hit rate and risk management", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in technical-signal robustness index points with Low-volume false breakout set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Signal hit rate and risk management; (ii) the unit (technical-signal robustness index points) and baseline scenario (Trend-signal baseline, baseline value 100); (iii) the four scenario labels and values (Frequent pattern failure, Trend-signal baseline, Multi-timeframe confirmation with risk control, Low-volume false breakout); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Price and volume records" that moves both "Trends and key levels" and "Signal hit rate and risk management", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Trader behaviour and liquidity". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Signal hit rate and risk management should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Trends and key levels" and "Trader behaviour and liquidity" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the technical-signal robustness index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Trends and key levels" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Trader behaviour and liquidity" are comparable; and (iii) whether the measurement convention and baseline (100) for technical-signal robustness index points are consistent. Conditional hypothesis: if these three conditions hold, then "Technical analysis can be a tool for reading supply-demand and enforcing discipline, but it must be tested with pre-set rules, out-of-sample statistics and risk controls; chart targets are not precise forecasts."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (technical-signal robustness index points), baseline (Trend-signal baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 108 − 100 = +8, 8.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Trend-signal baseline (100) and the other scenarios Frequent pattern failure and Low-volume false breakout. Accurate version: under teaching assumptions in technical-signal robustness index points, Multi-timeframe confirmation with risk control is 108, used to show the "Trends and key levels → Trader behaviour and liquidity" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Trader behaviour and liquidity and Signal hit rate and risk management rules out the misreading that a change in "Price and volume records" alone implies the outcome. Second, comparative or counterfactual evidence where "Trends and key levels" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Trend-signal baseline" as the baseline, observe (1) a change indicator for "Price and volume records"; (2) intermediate indicators for "Trends and key levels" and "Trader behaviour and liquidity"; and (3) an outcome indicator for "Signal hit rate and risk management" measured in technical-signal robustness index points or a compatible convention. Boundary: Technical analysis can be a tool for reading supply-demand and enforcing discipline, but it must be tested with pre-set rules, out-of-sample statistics and risk controls; chart targets are not precise forecasts.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Technical Indicator Guide: Simple Moving Average (SMA) (Fidelity Investments) | checks definitions, conventions or institutional background for "Price and volume records" and "Trends and key levels"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Technical Indicator Guide: Average Volume (Fidelity Investments) | checks institutional facts and measurement conventions behind "Trends and key levels" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract) (Elsevier; abstract hosted by RePEc IDEAS) | checks evidence or measurement conventions linking "Trader behaviour and liquidity" to "Signal hit rate and risk management"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Investor.gov (SEC) | offers alternative explanations, cross-case context or background for "Signal hit rate and risk management"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Refresher readings (CFA Institute) | adds research background and further-reading leads on "Price and volume records"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] FINRA investor education (FINRA) | checks definitions, conventions or institutional background for "Price and volume records" and "Trends and key levels"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important? (OpenStax) | checks institutional facts and measurement conventions behind "Trends and key levels" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] Beginners' Guide to Asset Allocation, Diversification, and Rebalancing (U.S. Securities and Exchange Commission) | checks evidence or measurement conventions linking "Trader behaviour and liquidity" to "Signal hit rate and risk management"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Arms imports (SIPRI trend indicator values) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Signal hit rate and risk management"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] Import volume index (2015 = 100) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Price and volume records"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] Export volume index (2015 = 100) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Price and volume records" and "Trends and key levels"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] International aid to total education executed by WFP in Madagascar (USD million) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Trends and key levels" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] International aid disbursed to total education, Germany (GIZ and KfW) to Mozambique (USD million) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Trader behaviour and liquidity" to "Signal hit rate and risk management"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Trend, Price and Volume: Case Study on "Candlesticks" and "Trend"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-INV-013-01"></div>

## Sources

1. Fidelity Investments. *Technical Indicator Guide: Simple Moving Average (SMA)*. Fidelity Investments. <https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/sma> (accessed: 2026-10-30)
2. Fidelity Investments. *Technical Indicator Guide: Average Volume*. Fidelity Investments. <https://www.fidelity.com/learning-center/trading-investing/technical-analysis/technical-indicator-guide/average-volume> (accessed: 2026-10-30)
3. Tobias J. Moskowitz; Yao Hua Ooi; Lasse Heje Pedersen. *Time series momentum (Journal of Financial Economics 104(2), 228-250; abstract)*. Elsevier; abstract hosted by RePEc IDEAS. <https://ideas.repec.org/a/eee/jfinec/v104y2012i2p228-250.html> (accessed: 2026-10-30)
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed: 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed: 2026-11-25)
7. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important> (accessed: 2026-11-25)
8. U.S. Securities and Exchange Commission. *Beginners' Guide to Asset Allocation, Diversification, and Rebalancing*. U.S. Securities and Exchange Commission. <https://www.sec.gov/investor/pubs/assetallocation.htm> (accessed: 2026-10-30)
9. World Bank. *Arms imports (SIPRI trend indicator values) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/MS.MIL.MPRT.KD> (accessed 2026-12-19)
10. World Bank. *Import volume index (2015 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.QTY.MRCH.XD.WD> (accessed 2026-12-19)
11. World Bank. *Export volume index (2015 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.QTY.MRCH.XD.WD> (accessed 2026-12-19)
12. World Bank. *International aid to total education executed by WFP in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_MDG.TOTA.AID.WFP> (accessed 2026-12-19)
13. World Bank. *International aid disbursed to total education, Germany (GIZ and KfW) to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.6_MOZ.TOTA.AID.DEU> (accessed 2026-12-19)
