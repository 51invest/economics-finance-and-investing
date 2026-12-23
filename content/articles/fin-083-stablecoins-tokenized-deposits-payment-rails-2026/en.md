---
lang: en
title: "Stablecoins, Tokenised Deposits and Payment Infrastructure"
slug: stablecoins-tokenized-deposits-payment-rails-2026
summary: "Stablecoins promise par redemption, yet reserve composition and redemption arrangements produce very different risks."
---

## Definition

Stablecoins promise par redemption, yet reserve composition and redemption arrangements produce very different risks. This article distinguishes payment stablecoins, tokenised bank deposits and central-bank digital currency, and analyses effects on clearing efficiency, deposit substitution and monetary transmission.

The analysis connects Stablecoins, Tokenised Deposits and Payment Settlement. Stability rests on reserve liquidity, custody segregation and redemption rules; if reserves include long-duration or credit assets, a concentration of redemptions can force sales at a discount and trigger a discount spiral, with run risk shaped by transparency and lender-of-last-resort access. [1][2]

## Intuition

A stablecoin promises par redemption on demand, yet its reserve assets may not be instantly sellable. Reserves held in cash and short-term government bills can meet a rush; reserves parked in long bonds or credit assets must be sold at a discount, shaking confidence in the peg. Stability depends less on what the token is pegged to than on reserve liquidity and redemption design.

## Formal expression

Writing the relation as a conditional function gives Payment trust = F(Reserve assets, Redemption rules, Liquidity mismatch; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Full cash reserves/Baseline/T-bills plus overnight/Credit assets under run: 96/86/100/62 redemption-stability index points) only illustrate this relation and are not measured data.

## Conditions

Rules on issuers, reserve eligibility and payment licences vary widely; dollarisation pressure in emerging markets and payment-efficiency concerns in advanced economies involve different trade-offs, so one conclusion does not travel.

Tokenised deposits remain bank liabilities and mostly change the ledger and settlement layer, potentially improving delivery-versus-payment for securities and cross-border flows; whether they shift deposits depends on yield, interoperability and interbank clearing. [2][3]

## Worked example

For a payment stablecoin redeemable at par, the redemption-stability index reflects reserve liquidity, custody segregation and redemption rules: full cash and overnight deposits score 96, a baseline mix of T-bills and cash scores 86, a maturity-matched portfolio scores 100, and a portfolio with less liquid credit assets under a run drops to 62. The peg is not a legal guarantee; it is the ability to pay under redemption pressure.

| Scenario | Value (redemption-stability index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Full cash reserves | 96 | +10 | 11.6% |
| Baseline | 86 | 0 | 0.0% |
| T-bills plus overnight | 100 | +14 | 16.3% |
| Credit assets under run | 62 | -24 | -27.9% |

Taking Baseline (86 redemption-stability index points) as the baseline, T-bills plus overnight is 100: the difference is 100 − 86 = +14 (redemption-stability index points), or (+14 ÷ 86) × 100% = 16.3%; Credit assets under run is 62, a difference of 62 − 86 = -24 (redemption-stability index points), or (-24 ÷ 86) × 100% = -27.9%. Distinguish payment stablecoins, tokenised deposits and CBDCs by issuer, reserve assets, redemption rights and who provides settlement finality rather than by the label.

The table for "Stablecoins, Tokenised Deposits and Payment Infrastructure" recomputes teaching assumptions in redemption-stability index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Assuming par redemption means no risk, or treating a ledger upgrade as solving credit and liquidity risk.

Payment tokens bypass some traditional clearing nodes and raise anti-money-laundering, consumer-protection and cross-border arbitrage issues; differences in anonymity, reserves and interest design between central-bank digital currency and private tokens drive their macroeconomic meaning. [4][5]

## Related

- Prerequisite: FIN-001 (Functions of Money); related reading: FIN-029 (Foundations of Digital Finance); FIN-037 (Tokenized Deposits and Stablecoins: The Ledger of Payment Infrastructure).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Stablecoins, Tokenised Deposits and Payment Infrastructure"; figures 2 and 3 use one set of teaching assumptions in redemption-stability index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="fin-083-en-1-title fin-083-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-083-en-1-title">Stablecoins, Tokenised Deposits and Payment Infrastructure Figure 1</title>
    <desc id="fin-083-en-1-desc">Figure 1 shows the mechanism chain in &quot;Stablecoins, Tokenised Deposits and Payment Infrastructure&quot;: Reserve assets, Redemption rules, Liquidity mismatch, Payment trust; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Reserve</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">assets</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Redemption</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">rules</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Liquidity</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">mismatch</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Payment trust</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reserve → Redemption → Liquidity → Payment trust</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Reserve assets&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-083-en-2-title fin-083-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-083-en-2-title">Stablecoins, Tokenised Deposits and Payment Infrastructure Figure 2</title>
    <desc id="fin-083-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Stablecoins, Tokenised Deposits and Payment Infrastructure&quot;: Full cash reserves 96, Baseline 86, T-bills plus overnight 100, Credit assets under run 62, in redemption-stability index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Full cash reserves</text>
    <rect x="180" y="68" width="163" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="349" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="146" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="332" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">86</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">T-bills plus</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Credit assets under</text>
    <rect x="180" y="200" width="105" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="291" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (96 / 86 / 100 / 62). Unit: redemption-stability index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-083-en-3-title fin-083-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-083-en-3-title">Stablecoins, Tokenised Deposits and Payment Infrastructure Figure 3</title>
    <desc id="fin-083-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Stablecoins, Tokenised Deposits and Payment Infrastructure&quot;: Full cash reserves 96, Baseline 86, T-bills plus overnight 100, Credit assets under run 62, baseline 86, in redemption-stability index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="73" width="56" height="147" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="66" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Full cash</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">reserves</text>
    <rect x="145" y="104" width="56" height="116" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="97" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">86</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">T-bills</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">plus</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Credit</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">assets</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 86; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 86). Unit: redemption-stability index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Reserve assets" to "Payment trust" as a conditional chain. If someone sees improvement in "Reserve assets" and concludes that "Payment trust" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Full cash reserves" with "T-bills plus overnight": how do Redemption rules and Liquidity mismatch change, and how do those changes push Payment trust to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (T-bills plus overnight).** The worked example gives Full cash reserves 96, Baseline 86, T-bills plus overnight 100 and Credit assets under run 62 (unit: redemption-stability index points). Compute the gap and percentage change of T-bills plus overnight versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Credit assets under run).** Compute the gap and ratio between Credit assets under run 62 and Full cash reserves 96 (ratio to two decimals), then compute the percentage change of Credit assets under run versus baseline 86 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "BIS statistics" (BIS). What kind of claim about "Reserve assets" or "Redemption rules" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 96, 86, 100 and 62 (Full cash reserves, Baseline, T-bills plus overnight, Credit assets under run; unit: redemption-stability index points). What type of evidence are these numbers? If a report says the Credit assets under run scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Distinguish payment stablecoins, tokenised deposits and CBDCs by issuer, reserve assets, redemption rights and who provides settlement finality rather than by the label." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes FIN-029 ("Foundations of Digital Finance"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Redemption rules → Liquidity mismatch" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Payment trust" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Distinguish payment stablecoins, tokenised deposits and CBDCs by issuer, reserve assets, redemption rights and who provides settlement finality rather than by the label." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Credit assets under run (62 redemption-stability index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Reserve assets" → "Redemption rules" → "Liquidity mismatch" → "Payment trust"; unless "Redemption rules" or "Liquidity mismatch" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Full cash reserves", the combination of Redemption rules and Liquidity mismatch leaves Payment trust at 96 (redemption-stability index points); under "T-bills plus overnight" both improve and Payment trust reaches 100. The chain breaks if Redemption rules is offset by an external institutional or price shock, or if Liquidity mismatch cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 100 − 86 = +14 (redemption-stability index points); percentage change (+14 ÷ 86) × 100% = 16.3%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 62 − 96 = -34 (redemption-stability index points); ratio 62 ÷ 96 ≈ 0.65; versus baseline (62 − 86) ÷ 86 × 100% = -27.9%. Credit assets under run (62) is above the lowest Full cash reserves (96); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Reserve assets" and "Redemption rules". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Liquidity mismatch" to "Payment trust", and the teaching value 86 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 86. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in redemption-stability index points with Credit assets under run set to 62, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Payment trust; (ii) the unit (redemption-stability index points) and baseline scenario (Baseline, baseline value 86); (iii) the four scenario labels and values (Full cash reserves, Baseline, T-bills plus overnight, Credit assets under run); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Reserve assets" that moves both "Redemption rules" and "Payment trust", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Liquidity mismatch". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Payment trust should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Redemption rules" and "Liquidity mismatch" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the redemption-stability index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Redemption rules" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Liquidity mismatch" are comparable; and (iii) whether the measurement convention and baseline (86) for redemption-stability index points are consistent. Conditional hypothesis: if these three conditions hold, then "Distinguish payment stablecoins, tokenised deposits and CBDCs by issuer, reserve assets, redemption rights and who provides settlement finality rather than by the label."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (redemption-stability index points), baseline (Baseline, baseline value 86) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 100 − 86 = +14, 16.3%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] BIS statistics (BIS) | checks definitions, conventions or institutional background for "Reserve assets" and "Redemption rules"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] What is money? (European Central Bank) | checks institutional facts and measurement conventions behind "Redemption rules" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Money Stock Measures (H.6) (Board of Governors of the Federal Reserve System) | checks evidence or measurement conventions linking "Liquidity mismatch" to "Payment trust"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] World Economic Outlook (WEO) Database: Assumptions and Data Conventions (International Monetary Fund) | offers alternative explanations, cross-case context or background for "Payment trust"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Account (% age 15+) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Reserve assets"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Stablecoins, Tokenised Deposits and Payment Infrastructure", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-FIN-056-02"></div>

<div data-photo="PH-FIN-083-02"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed 2026-12-22)
3. Board of Governors of the Federal Reserve System. *Money Stock Measures (H.6)*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h6/current/default.htm> (accessed 2026-12-22)
4. International Monetary Fund. *World Economic Outlook (WEO) Database: Assumptions and Data Conventions*. International Monetary Fund. <https://www.imf.org/en/Publications/WEO/weo-database/assumptions-and-data-conventions> (accessed 2026-12-22)
5. World Bank. *Account (% age 15+) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account_t_d> (accessed 2026-12-22)
