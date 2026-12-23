---
lang: en
title: "Risk Premium: Advanced Topic on \"No Arbitrage\" and \"Law of One Price\""
slug: fin-m09-advanced-2026
summary: "Based on no-arbitrage and the law of one price, this advanced case explains cross-market pricing, replicating portfolios, limits to arbitrage and risk-neutral pricing, and why frictions cause deviations."
---

## Definition

The law of one price says identical assets should trade at one price in frictionless markets, otherwise buying cheap and selling dear yields riskless profit. No-arbitrage pricing replicates a target asset's future cash flows with traded assets and argues its price must equal the replication cost; otherwise arbitrageurs trade until the gap closes. [1][2]

## Intuition

A forward contract and a portfolio of borrowed money plus spot asset have identical future cash flows; if the forward price departs from cost-of-carry, investors can lock in riskless profit. In practice short-sale limits, margin, taxes and credit risk make arbitrage costly, so deviations can persist for a while but not indefinitely without attracting capital. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Future cash flows → Replicating portfolio → No-arbitrage price relation → Frictions and deviations. Across the four teaching scenarios (Arbitrage-constrained market, No-arbitrage baseline, Low-friction arbitrage, Funding constraint shock), Frictions and deviations takes 64 / 100 / 112 / 48 (pricing-consistency index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

No-arbitrage pricing fits markets with free shorting, low transaction costs and traded replicating assets. When the underlying is untradable, short sales are restricted, counterparties can default, funding is constrained or liquidity evaporates, arbitrage relations can deviate for long periods and models need funding spreads and risk premia. [3][4]

## Worked example

Suppose a stock trades at 100 yuan with a 5% risk-free rate, implying a one-year forward of 105; if the market quotes 110, an investor can sell the forward, borrow and buy the stock to lock in 5 yuan riskless profit. If short selling is unavailable or margin costs 3 yuan, the profit shrinks and the mispricing persists longer. [4][5]

| Scenario | Value (pricing-consistency index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Arbitrage-constrained market | 64 | -36 | -36.0% |
| No-arbitrage baseline | 100 | 0 | 0.0% |
| Low-friction arbitrage | 112 | +12 | 12.0% |
| Funding constraint shock | 48 | -52 | -52.0% |

Taking No-arbitrage baseline (100 pricing-consistency index points) as the baseline, Low-friction arbitrage is 112: the difference is 112 − 100 = +12 (pricing-consistency index points), or (+12 ÷ 100) × 100% = 12.0%; Funding constraint shock is 48, a difference of 48 − 100 = -52 (pricing-consistency index points), or (-52 ÷ 100) × 100% = -52.0%. The law of one price and no-arbitrage are benchmarks rather than descriptions of reality; before calling a spread arbitrage, ask whether it can be replicated, shorted and funded, and at what margin cost.

The table for "Risk Premium: Advanced Topic on "No Arbitrage" and "Law of One Price"" recomputes teaching assumptions in pricing-consistency index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

A common misreading treats no-arbitrage as proof that market prices are correct or as a short-run price forecast. No-arbitrage only imposes relative pricing constraints and says nothing about whether an asset is attractive; arbitrage is not riskless because basis, margin and liquidity risk can generate losses. [1][5]

## Related

- Prerequisite: FIN-013 (Risk Premium); related reading: FIN-013 (Risk Premium); FIN-014 (The Law of One Price and No-Arbitrage).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Risk Premium: Advanced Topic on "No Arbitrage" and "Law of One Price""; figures 2 and 3 use one set of teaching assumptions in pricing-consistency index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="fin-067-en-1-title fin-067-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-067-en-1-title">Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot; Figure 1</title>
    <desc id="fin-067-en-1-desc">Figure 1 shows the mechanism chain in &quot;Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot;&quot;: Future cash flows, Replicating portfolio, No-arbitrage price relation, Frictions and deviations; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Future cash</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">flows</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Replicating</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">portfolio</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">No-arbitrage</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">price</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Frictions and</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">deviations</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Future cash → Replicating → No-arbitrage → Frictions and</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Future cash flows&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-067-en-2-title fin-067-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-067-en-2-title">Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot; Figure 2</title>
    <desc id="fin-067-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot;&quot;: Arbitrage-constrained market 64, No-arbitrage baseline 100, Low-friction arbitrage 112, Funding constraint shock 48, in pricing-consistency index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Arbitrage-constrained</text>
    <rect x="180" y="68" width="97" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="283" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">64</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">No-arbitrage</text>
    <rect x="180" y="112" width="152" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="338" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Low-friction</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">112</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Funding constraint</text>
    <rect x="180" y="200" width="73" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="259" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (64 / 100 / 112 / 48). Unit: pricing-consistency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-067-en-3-title fin-067-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-067-en-3-title">Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot; Figure 3</title>
    <desc id="fin-067-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot;&quot;: Arbitrage-constrained market 64, No-arbitrage baseline 100, Low-friction arbitrage 112, Funding constraint shock 48, baseline 100, in pricing-consistency index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="150" width="56" height="70" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="143" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">64</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Arbitrage-constrained</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">market</text>
    <rect x="145" y="82" width="56" height="138" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="75" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">No-arbitrage</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Low-friction</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">arbitrage</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Funding</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">constraint</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: pricing-consistency index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-067-en-4-title fin-067-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-067-en-4-title">Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot; Figure 4</title>
    <desc id="fin-067-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Risk Premium: Advanced Topic on &quot;No Arbitrage&quot; and &quot;Law of One Price&quot;&quot; in two columns: the left covers &quot;Future cash flows&quot;, &quot;Replicating portfolio&quot;, &quot;No-arbitrage price relation&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Future cash flows&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Replicating</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">portfolio&quot; to &quot;No-arbitrage</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. The law of one price and</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">no-arbitrage are benchmarks</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Frictions and deviations&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Replicating portfolio&quot;, so</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Future cash flows&quot; → &quot;Frictions and deviations&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Future cash flows" to "Frictions and deviations" as a conditional chain. If someone sees improvement in "Future cash flows" and concludes that "Frictions and deviations" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Arbitrage-constrained market" with "Low-friction arbitrage": how do Replicating portfolio and No-arbitrage price relation change, and how do those changes push Frictions and deviations to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Low-friction arbitrage).** The worked example gives Arbitrage-constrained market 64, No-arbitrage baseline 100, Low-friction arbitrage 112 and Funding constraint shock 48 (unit: pricing-consistency index points). Compute the gap and percentage change of Low-friction arbitrage versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Funding constraint shock).** Compute the gap and ratio between Funding constraint shock 48 and Arbitrage-constrained market 64 (ratio to two decimals), then compute the percentage change of Funding constraint shock versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Principles of Finance 2e, 3.4 Interest Rates" (OpenStax). What kind of claim about "Future cash flows" or "Replicating portfolio" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 64, 100, 112 and 48 (Arbitrage-constrained market, No-arbitrage baseline, Low-friction arbitrage, Funding constraint shock; unit: pricing-consistency index points). What type of evidence are these numbers? If a report says the Funding constraint shock scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "The law of one price and no-arbitrage are benchmarks rather than descriptions of reality; before calling a spread arbitrage, ask whether it can be replicated, shorted and funded, and at what margin cost." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes FIN-013 ("Risk Premium"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Replicating portfolio → No-arbitrage price relation" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Frictions and deviations" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "The law of one price and no-arbitrage are benchmarks rather than descriptions of reality; before calling a spread arbitrage, ask whether it can be replicated, shorted and funded, and at what margin cost." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Funding constraint shock (48 pricing-consistency index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Arbitrage-constrained market, No-arbitrage baseline, Low-friction arbitrage and Funding constraint shock at 64 / 100 / 112 / 48 (pricing-consistency index points). If a report cites only Low-friction arbitrage (112) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Frictions and deviations", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Future cash flows → Replicating portfolio → No-arbitrage price relation → Frictions and deviations" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Future cash flows" → "Replicating portfolio" → "No-arbitrage price relation" → "Frictions and deviations"; unless "Replicating portfolio" or "No-arbitrage price relation" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Arbitrage-constrained market", the combination of Replicating portfolio and No-arbitrage price relation leaves Frictions and deviations at 64 (pricing-consistency index points); under "Low-friction arbitrage" both improve and Frictions and deviations reaches 112. The chain breaks if Replicating portfolio is offset by an external institutional or price shock, or if No-arbitrage price relation cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 112 − 100 = +12 (pricing-consistency index points); percentage change (+12 ÷ 100) × 100% = 12.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 64 = -16 (pricing-consistency index points); ratio 48 ÷ 64 ≈ 0.75; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Funding constraint shock (48) is above the lowest Arbitrage-constrained market (64); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Future cash flows" and "Replicating portfolio". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "No-arbitrage price relation" to "Frictions and deviations", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in pricing-consistency index points with Funding constraint shock set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Frictions and deviations; (ii) the unit (pricing-consistency index points) and baseline scenario (No-arbitrage baseline, baseline value 100); (iii) the four scenario labels and values (Arbitrage-constrained market, No-arbitrage baseline, Low-friction arbitrage, Funding constraint shock); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Future cash flows" that moves both "Replicating portfolio" and "Frictions and deviations", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "No-arbitrage price relation". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Frictions and deviations should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Replicating portfolio" and "No-arbitrage price relation" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the pricing-consistency index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Replicating portfolio" operates in the same way in the target setting; (ii) whether the constraints or costs behind "No-arbitrage price relation" are comparable; and (iii) whether the measurement convention and baseline (100) for pricing-consistency index points are consistent. Conditional hypothesis: if these three conditions hold, then "The law of one price and no-arbitrage are benchmarks rather than descriptions of reality; before calling a spread arbitrage, ask whether it can be replicated, shorted and funded, and at what margin cost."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (pricing-consistency index points), baseline (No-arbitrage baseline, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 112 − 100 = +12, 12.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline No-arbitrage baseline (100) and the other scenarios Arbitrage-constrained market and Funding constraint shock. Accurate version: under teaching assumptions in pricing-consistency index points, Low-friction arbitrage is 112, used to show the "Replicating portfolio → No-arbitrage price relation" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on No-arbitrage price relation and Frictions and deviations rules out the misreading that a change in "Future cash flows" alone implies the outcome. Second, comparative or counterfactual evidence where "Replicating portfolio" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "No-arbitrage baseline" as the baseline, observe (1) a change indicator for "Future cash flows"; (2) intermediate indicators for "Replicating portfolio" and "No-arbitrage price relation"; and (3) an outcome indicator for "Frictions and deviations" measured in pricing-consistency index points or a compatible convention. Boundary: The law of one price and no-arbitrage are benchmarks rather than descriptions of reality; before calling a spread arbitrage, ask whether it can be replicated, shorted and funded, and at what margin cost.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Principles of Finance 2e, 3.4 Interest Rates (OpenStax) | checks definitions, conventions or institutional background for "Future cash flows" and "Replicating portfolio"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Principles of Finance 2e, 10.4 Risks of Interest Rates and Default (OpenStax) | checks institutional facts and measurement conventions behind "Replicating portfolio" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Principles of Finance 2e, 15.3 The Capital Asset Pricing Model (CAPM) (OpenStax) | checks evidence or measurement conventions linking "No-arbitrage price relation" to "Frictions and deviations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] BIS statistics (BIS) | offers alternative explanations, cross-case context or background for "Frictions and deviations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Federal Reserve data (Federal Reserve) | adds research background and further-reading leads on "Future cash flows"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] Investor.gov: investor education (SEC) | checks definitions, conventions or institutional background for "Future cash flows" and "Replicating portfolio"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Testimony on Market Micro-Structure: An Examination of ETFs (U.S. Securities and Exchange Commission) | checks institutional facts and measurement conventions behind "Replicating portfolio" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] Common Risk Factors in the Returns on Stocks and Bonds (NBER Working Paper 4022) | checks evidence or measurement conventions linking "No-arbitrage price relation" to "Frictions and deviations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Net financial flows, RDB nonconcessional (NFL, current US$) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Frictions and deviations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] Price level index (Households and NPISHs Final consumption expenditure) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Future cash flows"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] Immunization, HepB3 (% of one-year-old children) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Future cash flows" and "Replicating portfolio"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] Unemployment with advanced education, female (% of female labor force with advanced education) — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Replicating portfolio" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] Unemployment with advanced education, male (% of male labor force with advanced education) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "No-arbitrage price relation" to "Frictions and deviations"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Risk Premium: Advanced Topic on "No Arbitrage" and "Law of One Price"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-FIN-013-01"></div>

<div data-photo="PH-FIN-067-01"></div>

## Sources

1. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 3.4 Interest Rates*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/3-4-interest-rates> (accessed: 2026-10-30)
2. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 10.4 Risks of Interest Rates and Default*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default> (accessed: 2026-10-30)
3. Julie Dahlquist; Rainford Knight. *Principles of Finance 2e, 15.3 The Capital Asset Pricing Model (CAPM)*. OpenStax. <https://openstax.org/books/principles-finance-2e/pages/15-3-the-capital-asset-pricing-model-capm> (accessed: 2026-10-30)
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed: 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed: 2026-11-25)
6. U.S. Securities and Exchange Commission, Investor Education. *Investor.gov: investor education*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
7. Eileen Rominger; U.S. Securities and Exchange Commission. *Testimony on Market Micro-Structure: An Examination of ETFs*. U.S. Securities and Exchange Commission. <https://www.sec.gov/news/testimony/2011/ts101911er.htm> (accessed: 2026-11-04)
8. Eugene F. Fama and Kenneth R. French. *Common Risk Factors in the Returns on Stocks and Bonds*. NBER Working Paper 4022. <https://www.nber.org/papers/w4022> (accessed: 2026-11-25)
9. World Bank. *Net financial flows, RDB nonconcessional (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.RDBN.CD> (accessed 2026-12-19)
10. World Bank. *Price level index (Households and NPISHs Final consumption expenditure) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/PA.NUS.PRVT.PLI> (accessed 2026-12-19)
11. World Bank. *Immunization, HepB3 (% of one-year-old children) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.IMM.HEPB> (accessed 2026-12-19)
12. World Bank. *Unemployment with advanced education, female (% of female labor force with advanced education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.UEM.ADVN.FE.ZS> (accessed 2026-12-19)
13. World Bank. *Unemployment with advanced education, male (% of male labor force with advanced education) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.UEM.ADVN.MA.ZS> (accessed 2026-12-19)
