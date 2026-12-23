---
lang: en
title: "Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support"
slug: bank-liquidity-risk-deposit-runs-2026
summary: "Banks fund long-lived assets with short-term deposits, so ordinary maturity transformation rests on confidence and liquidity buffers."
---

## Definition

Banks fund long-lived assets with short-term deposits, so ordinary maturity transformation rests on confidence and liquidity buffers. This article separates insolvency from liquidity mismatch, explains why runs can be self-fulfilling, how digital banking accelerates withdrawals, and where public liquidity and deposit insurance stop.

The analysis connects Liquidity Risk, Deposit Runs and Fire-Sale Discount. Demand deposits withdrawable at par and illiquid long-term loans create structural mismatch; when enough depositors withdraw at once, even a bank with adequate long-run asset value may be forced to sell assets or fail to pay immediately. [1][2]

## Intuition

Banks fund long-term loans with short-term deposits; in normal times only a few depositors withdraw each day, so the mismatch is manageable. Once a rumour triggers a confidence shock, everyone arrives at once and the bank must sell assets at fire-sale prices, so even a solvent institution can fail. Deposit insurance and high-quality liquidity buffers exist to stop this self-fulfilling spiral.

## Formal expression

Writing the relation as a conditional function gives Fire-sale discount = F(Maturity mismatch, Confidence shock, Deposit run; other conditions). Comparative statics depend on the marginal response at each link; the teaching scenarios in the worked example (Normal withdrawals/Baseline/Insurance + liquidity buffer/Digital bank run: 82/68/96/44 liquidity-resilience index points) only illustrate this relation and are not measured data.

## Conditions

Balance-sheet structure, deposit-insurance limits and collateral rules differ; banks reliant on wholesale funding are more sensitive to interbank markets, so retail-deposit ratios alone do not measure resilience.

Runs can be self-fulfilling: if each depositor believes others will stay, staying is preferable, but once expectations shift, running first becomes individually rational, and digital banking and social media speed coordination. [2][3]

## Worked example

A bank funds long-term loans with short-term deposits. Its liquidity-resilience index is 82 under normal withdrawals, 68 in the baseline, 96 when deposit insurance and sufficient high-quality liquid assets cover stressed outflows, and 44 when mobile banking concentrates withdrawals within hours and marketable assets run short. A liquidity failure differs from insolvency: long-run asset value can be sound while immediate cash is unavailable.

| Scenario | Value (liquidity-resilience index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Normal withdrawals | 82 | +14 | 20.6% |
| Baseline | 68 | 0 | 0.0% |
| Insurance + liquidity buffer | 96 | +28 | 41.2% |
| Digital bank run | 44 | -24 | -35.3% |

Taking Baseline (68 liquidity-resilience index points) as the baseline, Insurance + liquidity buffer is 96: the difference is 96 − 68 = +28 (liquidity-resilience index points), or (+28 ÷ 68) × 100% = 41.2%; Digital bank run is 44, a difference of 44 − 68 = -24 (liquidity-resilience index points), or (-24 ÷ 68) × 100% = -35.3%. Runs can be self-fulfilling through confidence; public liquidity and deposit insurance can stop coordination failure, provided solvency and temporary liquidity shortages are separated and collateral and exit conditions are set.

The table for "Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support" recomputes teaching assumptions in liquidity-resilience index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common misreadings

Attributing every liquidity squeeze to insolvency, or assuming deposit insurance removes all run risk.

Liquidity coverage ratios, high-quality liquid assets, stress tests and central-bank collateral arrangements provide buffers, yet emergency lending requires eligible collateral and a solvency assessment; deposit insurance reduces small-depositor runs but leaves wholesale funding and uninsured deposits exposed. [4][5]

## Related

- Prerequisite: FIN-001 (Functions of Money); related reading: FIN-003 (Bank Balance Sheets); FIN-004 (Deposits, Lending and Credit Creation).

## Figures

The three figures show the mechanism chain, scenario comparison and numeric review for "Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support"; figures 2 and 3 use one set of teaching assumptions in liquidity-resilience index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="fin-085-en-1-title fin-085-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-085-en-1-title">Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support Figure 1</title>
    <desc id="fin-085-en-1-desc">Figure 1 shows the mechanism chain in &quot;Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support&quot;: Maturity mismatch, Confidence shock, Deposit run, Fire-sale discount; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Maturity</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">mismatch</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Confidence</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">shock</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="120" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Deposit run</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Fire-sale</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">discount</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Maturity → Confidence → Deposit run → Fire-sale</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Maturity mismatch&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-085-en-2-title fin-085-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-085-en-2-title">Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support Figure 2</title>
    <desc id="fin-085-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support&quot;: Normal withdrawals 82, Baseline 68, Insurance + liquidity buffer 96, Digital bank run 44, in liquidity-resilience index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Normal withdrawals</text>
    <rect x="180" y="68" width="145" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="331" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">82</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline</text>
    <rect x="180" y="112" width="120" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="306" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">68</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Insurance +</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">96</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Digital bank run</text>
    <rect x="180" y="200" width="78" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="264" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">44</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (82 / 68 / 96 / 44). Unit: liquidity-resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-085-en-3-title fin-085-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-085-en-3-title">Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support Figure 3</title>
    <desc id="fin-085-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support&quot;: Normal withdrawals 82, Baseline 68, Insurance + liquidity buffer 96, Digital bank run 44, baseline 68, in liquidity-resilience index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="92" width="56" height="128" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="85" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">82</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Normal</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">withdrawals</text>
    <rect x="145" y="125" width="56" height="95" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="118" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">68</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">96</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Insurance</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">+</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">44</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Digital</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">bank run</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 68; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 68). Unit: liquidity-resilience index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Maturity mismatch" to "Fire-sale discount" as a conditional chain. If someone sees improvement in "Maturity mismatch" and concludes that "Fire-sale discount" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Normal withdrawals" with "Insurance + liquidity buffer": how do Confidence shock and Deposit run change, and how do those changes push Fire-sale discount to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Insurance + liquidity buffer).** The worked example gives Normal withdrawals 82, Baseline 68, Insurance + liquidity buffer 96 and Digital bank run 44 (unit: liquidity-resilience index points). Compute the gap and percentage change of Insurance + liquidity buffer versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Digital bank run).** Compute the gap and ratio between Digital bank run 44 and Normal withdrawals 82 (ratio to two decimals), then compute the percentage change of Digital bank run versus baseline 68 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Assets and Liabilities of Commercial Banks in the United States (H.8)" (Board of Governors of the Federal Reserve System). What kind of claim about "Maturity mismatch" or "Confidence shock" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 82, 68, 96 and 44 (Normal withdrawals, Baseline, Insurance + liquidity buffer, Digital bank run; unit: liquidity-resilience index points). What type of evidence are these numbers? If a report says the Digital bank run scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Runs can be self-fulfilling through confidence; public liquidity and deposit insurance can stop coordination failure, provided solvency and temporary liquidity shortages are separated and collateral and exit conditions are set." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes FIN-003 ("Bank Balance Sheets"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Confidence shock → Deposit run" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Fire-sale discount" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Runs can be self-fulfilling through confidence; public liquidity and deposit insurance can stop coordination failure, provided solvency and temporary liquidity shortages are separated and collateral and exit conditions are set." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Digital bank run (44 liquidity-resilience index points) is most likely to be mislabelled as measured data.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Maturity mismatch" → "Confidence shock" → "Deposit run" → "Fire-sale discount"; unless "Confidence shock" or "Deposit run" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Normal withdrawals", the combination of Confidence shock and Deposit run leaves Fire-sale discount at 82 (liquidity-resilience index points); under "Insurance + liquidity buffer" both improve and Fire-sale discount reaches 96. The chain breaks if Confidence shock is offset by an external institutional or price shock, or if Deposit run cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 96 − 68 = +28 (liquidity-resilience index points); percentage change (+28 ÷ 68) × 100% = 41.2%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 44 − 82 = -38 (liquidity-resilience index points); ratio 44 ÷ 82 ≈ 0.54; versus baseline (44 − 68) ÷ 68 × 100% = -35.3%. Digital bank run (44) is above the lowest Normal withdrawals (82); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Maturity mismatch" and "Confidence shock". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Deposit run" to "Fire-sale discount", and the teaching value 68 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 68. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in liquidity-resilience index points with Digital bank run set to 44, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Fire-sale discount; (ii) the unit (liquidity-resilience index points) and baseline scenario (Baseline, baseline value 68); (iii) the four scenario labels and values (Normal withdrawals, Baseline, Insurance + liquidity buffer, Digital bank run); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Maturity mismatch" that moves both "Confidence shock" and "Fire-sale discount", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Deposit run". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Fire-sale discount should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Confidence shock" and "Deposit run" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the liquidity-resilience index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Confidence shock" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Deposit run" are comparable; and (iii) whether the measurement convention and baseline (68) for liquidity-resilience index points are consistent. Conditional hypothesis: if these three conditions hold, then "Runs can be self-fulfilling through confidence; public liquidity and deposit insurance can stop coordination failure, provided solvency and temporary liquidity shortages are separated and collateral and exit conditions are set."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (liquidity-resilience index points), baseline (Baseline, baseline value 68) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 96 − 68 = +28, 41.2%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Assets and Liabilities of Commercial Banks in the United States (H.8) (Board of Governors of the Federal Reserve System) | checks definitions, conventions or institutional background for "Maturity mismatch" and "Confidence shock"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] H.4.1 Factors Affecting Reserve Balances (Board of Governors of the Federal Reserve System) | checks institutional facts and measurement conventions behind "Confidence shock" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] What is collateral? (European Central Bank) | checks evidence or measurement conventions linking "Deposit run" to "Fire-sale discount"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Deposit Insurance (FDIC) | offers alternative explanations, cross-case context or background for "Fire-sale discount"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] BIS statistics (BIS) | adds research background and further-reading leads on "Maturity mismatch"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Bank Liquidity Risk and Deposit Runs: Asset Fire Sales, Funding Structure and Lender-of-Last-Resort Support", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

The documentary photograph below supplements the objects, institutions or historical background discussed here; all photographs come from open licences that allow commercial reuse and adaptation, and they support explanation without replacing the text or data figures.

<div data-photo="PH-FIN-027-01"></div>

## Sources

1. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h8/current/default.htm> (accessed 2026-12-22)
2. Board of Governors of the Federal Reserve System. *H.4.1 Factors Affecting Reserve Balances*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h41/current/default.htm> (accessed 2026-12-22)
3. European Central Bank. *What is collateral?*. European Central Bank. <https://www.ecb.europa.eu/ecb-and-you/explainers/tell-me/html/collateral.en.html> (accessed 2026-12-22)
4. Federal Deposit Insurance Corporation. *Deposit Insurance*. FDIC. <https://www.fdic.gov/resources/deposit-insurance/> (accessed 2026-12-22)
5. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
