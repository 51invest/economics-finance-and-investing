---
lang: en
title: "Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management"
slug: momentum-crash-risk-2026
summary: "Explain momentum’s behavioural and risk-premium sources, conditions for momentum crashes, and volatility scaling and diversification."
---

## Definition

Momentum buys past winners and sells past losers, showing medium-term trend persistence across markets and asset classes. Explanations include underreaction, herding and risk transfer; but momentum also carries crash risk: when a falling market rebounds sharply, shorted high-beta stocks surge and momentum portfolios can suffer large drawdowns.

Momentum crashes often follow high volatility and crisis rebounds; the short leg’s beta and convexity magnify losses, and high turnover adds costs and crowding risk. Management includes volatility scaling, industry neutrality, blending with other factors, stops and tail hedges, all of which give up some return. [1][2]

## Intuition

Think of momentum as a rolling snowball: it grows while the trend lasts, but on a sudden steep turn it hits rocks; momentum trades a small probability of large drawdowns for trend returns most of the time. [2][3]

## Formal expression

Evaluate momentum across historical samples and markets, decompose long and short legs, turnover and costs, and crisis-month performance; momentum often correlates negatively with value, so combining can diversify but not guarantee. Evidence on factor timing (by volatility or macro state) is mixed and prone to overfitting. [3][4]

Mapped onto this article's chain, the relation runs "Past returns → Trend following and crowding → Market reversal → Momentum crash tail". The teaching example takes "Momentum baseline" as the reference point and lists four scenarios (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal: 74/100/114/44 momentum risk-adjusted return index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Past returns → Trend following and crowding → Market reversal → Momentum crash tail". The teaching example takes "Momentum baseline" as the reference point and lists four scenarios (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal: 74/100/114/44 momentum risk-adjusted return index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Past returns → Trend following and crowding → Market reversal → Momentum crash tail". The teaching example takes "Momentum baseline" as the reference point and lists four scenarios (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal: 74/100/114/44 momentum risk-adjusted return index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Past returns → Trend following and crowding → Market reversal → Momentum crash tail". The teaching example takes "Momentum baseline" as the reference point and lists four scenarios (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal: 74/100/114/44 momentum risk-adjusted return index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Past returns → Trend following and crowding → Market reversal → Momentum crash tail". The teaching example takes "Momentum baseline" as the reference point and lists four scenarios (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal: 74/100/114/44 momentum risk-adjusted return index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Past returns → Trend following and crowding → Market reversal → Momentum crash tail". The teaching example takes "Momentum baseline" as the reference point and lists four scenarios (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal: 74/100/114/44 momentum risk-adjusted return index points); the values only show how conditions pass through each link, not measured data.

Mapped onto this article's chain, the relation runs "Past returns → Trend following and crowding → Market reversal → Momentum crash tail". The teaching example takes "Momentum baseline" as the reference point and lists four scenarios (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal: 74/100/114/44 momentum risk-adjusted return index points); the values only show how conditions pass through each link, not measured data.

## When it applies

Common mistakes are looking at high long-run backtest returns while ignoring tail risk or equating momentum with chasing rallies. Momentum is a systematic factor requiring rules, risk budgeting and crash-scenario stress tests. [4][5]

## Worked example

Suppose a momentum portfolio beat the market by 15% over a year but is crowded, with shorts concentrated in volatile small caps. A sharp rebound from a sell-off sends shorts soaring and longs falling, and the portfolio can lose 30% in weeks; volatility targeting and stops reduce the tail at the cost of some trend return.

| Scenario | Value (momentum risk-adjusted return index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Low-volatility trend | 74 | -26 | -26.0% |
| Momentum baseline | 100 | 0 | 0.0% |
| Stops and volatility targeting | 114 | +14 | 14.0% |
| Sharp reversal | 44 | -56 | -56.0% |

Taking Momentum baseline (100 momentum risk-adjusted return index points) as the baseline, Stops and volatility targeting is 114: the difference is 114 − 100 = +14 (momentum risk-adjusted return index points), or (+14 ÷ 100) × 100% = 14.0%; Sharp reversal is 44, a difference of 44 − 100 = -56 (momentum risk-adjusted return index points), or (-56 ÷ 100) × 100% = -56.0%. Momentum returns partly compensate for crowding and crash risk; managing the tail requires controlling short-leg volatility, stops and position size rather than levering up on historical Sharpe.

The table for "Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management" recomputes teaching assumptions in momentum risk-adjusted return index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Momentum Factor", "Momentum Crash" and "Tail Management", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

## Related

- Prerequisite: INV-040 (Factor Crowding: When the Same Alpha Becomes Collective Risk); related reading: INV-015 (Economic Interpretation of Factor Strategies); INV-016 (Interpreting Backtest Results).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management"; figures 2 and 3 use one set of teaching assumptions in momentum risk-adjusted return index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="inv-070-en-1-title inv-070-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-070-en-1-title">Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management Figure 1</title>
    <desc id="inv-070-en-1-desc">Figure 1 shows the mechanism chain in &quot;Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management&quot;: Past returns, Trend following and crowding, Market reversal, Momentum crash tail; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Past returns</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Trend</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">following and</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Market</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">reversal</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Momentum</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">crash tail</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Past returns → Trend → Market → Momentum</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Past returns&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-070-en-2-title inv-070-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-070-en-2-title">Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management Figure 2</title>
    <desc id="inv-070-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management&quot;: Low-volatility trend 74, Momentum baseline 100, Stops and volatility targeting 114, Sharp reversal 44, in momentum risk-adjusted return index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Low-volatility trend</text>
    <rect x="180" y="68" width="110" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="296" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">74</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Momentum baseline</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Stops and volatility</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Sharp reversal</text>
    <rect x="180" y="200" width="66" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="252" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">44</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (74 / 100 / 114 / 44). Unit: momentum risk-adjusted return index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-070-en-3-title inv-070-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-070-en-3-title">Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management Figure 3</title>
    <desc id="inv-070-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management&quot;: Low-volatility trend 74, Momentum baseline 100, Stops and volatility targeting 114, Sharp reversal 44, baseline 100, in momentum risk-adjusted return index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="129" width="56" height="91" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="122" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">74</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low-volatility</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">trend</text>
    <rect x="145" y="84" width="56" height="136" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="77" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Momentum</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stops and</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">volatility</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">44</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Sharp</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">reversal</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: momentum risk-adjusted return index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="inv-070-en-4-title inv-070-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="inv-070-en-4-title">Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management Figure 4</title>
    <desc id="inv-070-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management&quot; in two columns: the left covers &quot;Past returns&quot;, &quot;Trend following and crowding&quot;, &quot;Market reversal&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Past returns&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Trend</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">following and crowding&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Momentum returns partly</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">compensate for crowding and</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Momentum crash tail&quot; changes</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Trend following and</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Past returns&quot; → &quot;Momentum crash tail&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Past returns" to "Momentum crash tail" as a conditional chain. If someone sees improvement in "Past returns" and concludes that "Momentum crash tail" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Low-volatility trend" with "Stops and volatility targeting": how do Trend following and crowding and Market reversal change, and how do those changes push Momentum crash tail to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Stops and volatility targeting).** The worked example gives Low-volatility trend 74, Momentum baseline 100, Stops and volatility targeting 114 and Sharp reversal 44 (unit: momentum risk-adjusted return index points). Compute the gap and percentage change of Stops and volatility targeting versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Sharp reversal).** Compute the gap and ratio between Sharp reversal 44 and Low-volatility trend 74 (ratio to two decimals), then compute the percentage change of Sharp reversal versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "S&P 500 (SP500)" (FRED). What kind of claim about "Past returns" or "Trend following and crowding" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 74, 100, 114 and 44 (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal; unit: momentum risk-adjusted return index points). What type of evidence are these numbers? If a report says the Sharp reversal scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Momentum returns partly compensate for crowding and crash risk; managing the tail requires controlling short-leg volatility, stops and position size rather than levering up on historical Sharpe." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes INV-015 ("Economic Interpretation of Factor Strategies"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Trend following and crowding → Market reversal" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Momentum crash tail" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Momentum returns partly compensate for crowding and crash risk; managing the tail requires controlling short-leg volatility, stops and position size rather than levering up on historical Sharpe." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Sharp reversal (44 momentum risk-adjusted return index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Past returns" → "Trend following and crowding" → "Market reversal" → "Momentum crash tail"; unless "Trend following and crowding" or "Market reversal" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Low-volatility trend", the combination of Trend following and crowding and Market reversal leaves Momentum crash tail at 74 (momentum risk-adjusted return index points); under "Stops and volatility targeting" both improve and Momentum crash tail reaches 114. The chain breaks if Trend following and crowding is offset by an external institutional or price shock, or if Market reversal cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (momentum risk-adjusted return index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 44 − 74 = -30 (momentum risk-adjusted return index points); ratio 44 ÷ 74 ≈ 0.59; versus baseline (44 − 100) ÷ 100 × 100% = -56.0%. Sharp reversal (44) is above the lowest Low-volatility trend (74); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Past returns" and "Trend following and crowding". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Market reversal" to "Momentum crash tail", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in momentum risk-adjusted return index points with Sharp reversal set to 44, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Momentum crash tail; (ii) the unit (momentum risk-adjusted return index points) and baseline scenario (Momentum baseline, baseline value 100); (iii) the four scenario labels and values (Low-volatility trend, Momentum baseline, Stops and volatility targeting, Sharp reversal); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Past returns" that moves both "Trend following and crowding" and "Momentum crash tail", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Market reversal". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Momentum crash tail should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Trend following and crowding" and "Market reversal" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the momentum risk-adjusted return index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Trend following and crowding" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Market reversal" are comparable; and (iii) whether the measurement convention and baseline (100) for momentum risk-adjusted return index points are consistent. Conditional hypothesis: if these three conditions hold, then "Momentum returns partly compensate for crowding and crash risk; managing the tail requires controlling short-leg volatility, stops and position size rather than levering up on historical Sharpe."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (momentum risk-adjusted return index points), baseline (Momentum baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] S&P 500 (SP500) (FRED) | checks definitions, conventions or institutional background for "Past returns" and "Trend following and crowding"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] NBER Working Papers and History (NBER) | checks institutional facts and measurement conventions behind "Trend following and crowding" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] EDGAR Full-Text Search (SEC) | checks evidence or measurement conventions linking "Market reversal" to "Momentum crash tail"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Principles of Finance (OpenStax, Rice University) | offers alternative explanations, cross-case context or background for "Momentum crash tail"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | adds research background and further-reading leads on "Past returns"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Momentum and Crash Risk: Trend Persistence, Reversals and Tail Management", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-009-02"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
2. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
3. U.S. Securities and Exchange Commission. *EDGAR Full-Text Search*. SEC. <https://www.sec.gov/edgar/search/> (accessed 2026-12-22)
4. Dahlquist, Julie; Knight, Rainford; Cooper, E. Bracy; et al.. *Principles of Finance*. OpenStax, Rice University. <https://openstax.org/books/principles-finance/pages/1-why-it-matters> (accessed 2026-12-22)
5. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
