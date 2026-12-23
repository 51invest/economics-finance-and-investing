---
lang: en
title: "Bank Balance Sheets: Case Study on \"Bank Balance Sheets\" and \"Deposits and Loans\""
slug: fin-m03-case-2026
summary: "From bank balance sheets and deposit-lending dynamics, this case explains reserves, capital, liquidity and credit creation, and why bank runs occur."
---

## Definition

A bank's assets are cash, reserves, securities and loans; liabilities and equity are deposits, wholesale funding, bonds and shareholder capital. Lending creates deposits, but banks must hold reserves for payments and settlement, capital to absorb losses and liquid assets to meet withdrawals. [1][2]

## Intuition

Banks do not keep depositors' money idle in a vault; they lend most of it out to earn a spread and hold only a fraction for daily withdrawals. In good times this maturity transformation improves efficiency; when depositors arrive together the bank must sell assets and loans that would have been repaid can turn into large losses. [2][3]

## Formal expression

Written as a conditional chain, the mechanism runs Deposits and reserves → Loan and securities allocation → Credit creation and maturity transformation → Bank liquidity and solvency. Across the four teaching scenarios (Deposit run, Baseline deposits and loans, Adequate reserves and capital, Wholesale funding freeze), Bank liquidity and solvency takes 62 / 100 / 114 / 48 (bank-soundness index points); the chain shows how conditions pass through intermediate links, and the values are teaching demonstrations rather than measured data. [1][4]

## When it applies

Deposit-lending and reserve analysis fits fractional-reserve banking and must distinguish central-bank reserves, vault cash and eligible liquid assets. When banks rely on wholesale funding, shadow banking or foreign-currency liabilities, deposit analysis alone is insufficient and must add repo collateral, FX mismatch and market liquidity. [3][4]

## Worked example

Suppose a bank takes 10 billion yuan of deposits, holds 1.2 billion in required and prudential reserves and 1 billion of capital, and invests the rest in loans and securities. If 20% of depositors withdraw at once the bank must liquidate assets; sufficient high-quality liquid assets cover it, while absence forces fire sales that can consume capital. [4][5]

| Scenario | Value (bank-soundness index points) | Difference vs baseline | Percent vs baseline |
| --- | --- | --- | --- |
| Deposit run | 62 | -38 | -38.0% |
| Baseline deposits and loans | 100 | 0 | 0.0% |
| Adequate reserves and capital | 114 | +14 | 14.0% |
| Wholesale funding freeze | 48 | -52 | -52.0% |

Taking Baseline deposits and loans (100 bank-soundness index points) as the baseline, Adequate reserves and capital is 114: the difference is 114 − 100 = +14 (bank-soundness index points), or (+14 ÷ 100) × 100% = 14.0%; Wholesale funding freeze is 48, a difference of 48 − 100 = -52 (bank-soundness index points), or (-52 ÷ 100) × 100% = -52.0%. Banks serve the economy through maturity transformation and credit creation, but reserves, capital and liquidity buffers are all necessary; bank risk analysis must cover asset quality, funding stability and off-balance-sheet exposure.

The table for "Bank Balance Sheets: Case Study on "Bank Balance Sheets" and "Deposits and Loans"" recomputes teaching assumptions in bank-soundness index points to show how definitions, units and the baseline shape comparisons; the values are not measured data, official statistics or forecasts.

## Common mistakes

Two common misreadings: one assumes banks lend all deposits and can create infinite money at zero reserves, ignoring settlement and capital constraints; the other treats deposit insurance as eliminating all risk, ignoring coverage limits, moral hazard and asset quality. [1][5]

## Related

- Prerequisite: FIN-003 (Bank Balance Sheets); related reading: FIN-003 (Bank Balance Sheets); FIN-004 (Deposits, Lending and Credit Creation).

## Figures

The four figures show the mechanism chain, scenario comparison, numeric review and boundary check for "Bank Balance Sheets: Case Study on "Bank Balance Sheets" and "Deposits and Loans""; figures 2 and 3 use one set of teaching assumptions in bank-soundness index points, not empirical data.

<figure>
  <svg role="img" aria-labelledby="fin-063-en-1-title fin-063-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-en-1-title">Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot; Figure 1</title>
    <desc id="fin-063-en-1-desc">Figure 1 shows the mechanism chain in &quot;Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot;&quot;: Deposits and reserves, Loan and securities allocation, Credit creation and maturity transformation, Bank liquidity and solvency; conceptual only, with no numeric values.</desc>
    <rect x="8" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.23"/>
    <text x="58" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Deposits and</text>
    <text x="58" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">reserves</text>
    <text x="58" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Input</text>
    <line x1="108" y1="123" x2="120" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="120" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.40"/>
    <text x="170" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Loan and</text>
    <text x="170" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">securities</text>
    <text x="170" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Link</text>
    <line x1="220" y1="123" x2="232" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="232" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.58"/>
    <text x="282" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Credit</text>
    <text x="282" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">creation and</text>
    <text x="282" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Constraint</text>
    <line x1="332" y1="123" x2="344" y2="123" stroke="var(--muted)" stroke-width="2"/>
    <rect x="344" y="92" width="100" height="62" rx="8" fill="var(--accent)" opacity="0.55"/>
    <text x="394" y="113" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">Bank</text>
    <text x="394" y="125" font-size="8.6" text-anchor="middle" fill="var(--text)" font-family="inherit">liquidity and</text>
    <text x="394" y="141" font-size="8.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Outcome</text>
    <text x="230" y="198" font-size="9.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">Deposits and → Loan and → Credit → Bank</text>
    <text x="230" y="232" font-size="9.2" text-anchor="middle" fill="var(--muted)" font-family="inherit">Schematic: mechanism analysis; no empirical values</text>
  </svg>
  <figcaption>Figure 1: Mechanism-chain schematic starting from &quot;Deposits and reserves&quot;. Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-063-en-2-title fin-063-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-en-2-title">Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot; Figure 2</title>
    <desc id="fin-063-en-2-desc">Figure 2 compares teaching-example scenarios for &quot;Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot;&quot;: Deposit run 62, Baseline deposits and loans 100, Adequate reserves and capital 114, Wholesale funding freeze 48, in bank-soundness index points; values are teaching assumptions.</desc>
    <text x="12" y="81" font-size="8.2" fill="var(--text)" font-family="inherit">Deposit run</text>
    <rect x="180" y="68" width="92" height="18" rx="4" fill="var(--accent)" opacity="0.35"/>
    <text x="278" y="81" font-size="8.5" fill="var(--muted)" font-family="inherit">62</text>
    <text x="12" y="125" font-size="8.2" fill="var(--text)" font-family="inherit">Baseline deposits</text>
    <rect x="180" y="112" width="149" height="18" rx="4" fill="var(--accent)" opacity="0.49"/>
    <text x="335" y="125" font-size="8.5" fill="var(--muted)" font-family="inherit">100</text>
    <text x="12" y="169" font-size="8.2" fill="var(--text)" font-family="inherit">Adequate reserves</text>
    <rect x="180" y="156" width="170" height="18" rx="4" fill="var(--accent)" opacity="0.63"/>
    <text x="356" y="169" font-size="8.5" fill="var(--muted)" font-family="inherit">114</text>
    <text x="12" y="213" font-size="8.2" fill="var(--text)" font-family="inherit">Wholesale funding</text>
    <rect x="180" y="200" width="72" height="18" rx="4" fill="var(--accent)" opacity="0.77"/>
    <text x="258" y="213" font-size="8.5" fill="var(--muted)" font-family="inherit">48</text>
    <text x="230" y="258" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Reading order: baseline, deviations, then stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison for the teaching example (62 / 100 / 114 / 48). Unit: bank-soundness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-063-en-3-title fin-063-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-en-3-title">Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot; Figure 3</title>
    <desc id="fin-063-en-3-desc">Figure 3 reviews four teaching-example scenarios for &quot;Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot;&quot;: Deposit run 62, Baseline deposits and loans 100, Adequate reserves and capital 114, Wholesale funding freeze 48, baseline 100, in bank-soundness index points.</desc>
    <line x1="28" y1="220" x2="438" y2="220" stroke="var(--border)" stroke-width="1"/>
    <rect x="40" y="155" width="56" height="65" rx="4" fill="var(--accent)" opacity="0.5"/>
    <text x="68" y="148" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">62</text>
    <text x="68" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Deposit</text>
    <text x="68" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">run</text>
    <rect x="145" y="85" width="56" height="135" rx="4" fill="var(--accent)" opacity="0.62"/>
    <text x="173" y="78" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text>
    <text x="173" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline</text>
    <text x="173" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">deposits</text>
    <rect x="250" y="60" width="56" height="160" rx="4" fill="var(--accent)" opacity="0.74"/>
    <text x="278" y="53" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">114</text>
    <text x="278" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Adequate</text>
    <text x="278" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">reserves</text>
    <rect x="355" y="180" width="56" height="40" rx="4" fill="var(--accent)" opacity="0.86"/>
    <text x="383" y="173" font-size="8.8" text-anchor="middle" fill="var(--text)" font-family="inherit">48</text>
    <text x="383" y="238" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Wholesale</text>
    <text x="383" y="248" font-size="8" text-anchor="middle" fill="var(--muted)" font-family="inherit">funding</text>
    <text x="230" y="270" font-size="8.8" text-anchor="middle" fill="var(--muted)" font-family="inherit">Baseline 100; verification only, not a forecast</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (baseline 100). Unit: bank-soundness index points; Sample: teaching assumptions, not empirical data; Source: this article's worked example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-063-en-4-title fin-063-en-4-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-063-en-4-title">Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot; Figure 4</title>
    <desc id="fin-063-en-4-desc">Figure 4 lists the conditions and failure boundaries for &quot;Bank Balance Sheets: Case Study on &quot;Bank Balance Sheets&quot; and &quot;Deposits and Loans&quot;&quot; in two columns: the left covers &quot;Deposits and reserves&quot;, &quot;Loan and securities allocation&quot;, &quot;Credit creation and maturity transformation&quot; and the core judgement; the right covers changed measures, external shocks and treating teaching scenarios as measured data.</desc>
    <rect x="18" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.10" stroke="var(--border)" stroke-width="1"/>
    <rect x="238" y="20" width="204" height="238" rx="10" fill="var(--accent)" opacity="0.04" stroke="var(--border)" stroke-width="1"/>
    <text x="120" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Holds under these conditions</text>
    <text x="340" y="44" font-size="10.5" text-anchor="middle" fill="var(--text)" font-family="inherit">Recheck in these cases</text>
    <text x="28" y="70" font-size="8.4" fill="var(--text)" font-family="inherit">1. &quot;Deposits and reserves&quot; is</text>
    <text x="28" y="81" font-size="8.4" fill="var(--text)" font-family="inherit">observable and consistently</text>
    <text x="28" y="132" font-size="8.4" fill="var(--text)" font-family="inherit">2. The link from &quot;Loan and</text>
    <text x="28" y="143" font-size="8.4" fill="var(--text)" font-family="inherit">securities allocation&quot; to</text>
    <text x="28" y="194" font-size="8.4" fill="var(--text)" font-family="inherit">3. Banks serve the economy</text>
    <text x="28" y="205" font-size="8.4" fill="var(--text)" font-family="inherit">through maturity</text>
    <text x="248" y="70" font-size="8.4" fill="var(--muted)" font-family="inherit">1. The measure or sample for</text>
    <text x="248" y="81" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Bank liquidity and solvency&quot;</text>
    <text x="248" y="132" font-size="8.4" fill="var(--muted)" font-family="inherit">2. External shocks override</text>
    <text x="248" y="143" font-size="8.4" fill="var(--muted)" font-family="inherit">&quot;Loan and securities</text>
    <text x="248" y="194" font-size="8.4" fill="var(--muted)" font-family="inherit">3. Teaching scenarios are</text>
    <text x="248" y="205" font-size="8.4" fill="var(--muted)" font-family="inherit">treated as measured data or</text>

  </svg>
  <figcaption>Figure 4: Conditions for applying the mechanism and failure boundaries (&quot;Deposits and reserves&quot; → &quot;Bank liquidity and solvency&quot;). Unit: conceptual schematic; Sample: mechanism analysis in this article; Source: registered source list; no empirical values.</figcaption>
</figure>

## Exercises

1. **Condition versus conclusion.** The article writes the link from "Deposits and reserves" to "Bank liquidity and solvency" as a conditional chain. If someone sees improvement in "Deposits and reserves" and concludes that "Bank liquidity and solvency" must rise, which two intermediate links are being ignored? Explain using the article's definitions.
2. **Mechanism chain across scenarios.** Compare "Deposit run" with "Adequate reserves and capital": how do Loan and securities allocation and Credit creation and maturity transformation change, and how do those changes push Bank liquidity and solvency to different levels? Answer in four steps and give one condition that would break the chain.
3. **Numeric recomputation (Adequate reserves and capital).** The worked example gives Deposit run 62, Baseline deposits and loans 100, Adequate reserves and capital 114 and Wholesale funding freeze 48 (unit: bank-soundness index points). Compute the gap and percentage change of Adequate reserves and capital versus the baseline to one decimal place, and state the evidential status of these numbers.
4. **Numeric recomputation (Wholesale funding freeze).** Compute the gap and ratio between Wholesale funding freeze 48 and Deposit run 62 (ratio to two decimals), then compute the percentage change of Wholesale funding freeze versus baseline 100 (one decimal place). Identify the lowest and highest scenarios among the four, and explain why scenario names and numerical ranking must not be conflated.
5. **Role of source [1].** Source [1] is "Principles of Economics 3e, 27.3 The Role of Banks" (OpenStax). What kind of claim about "Deposits and reserves" or "Loan and securities allocation" can it help verify, and why can it not establish the whole causal chain by itself?
6. **Figure check.** Figures 2 and 3 both display 62, 100, 114 and 48 (Deposit run, Baseline deposits and loans, Adequate reserves and capital, Wholesale funding freeze; unit: bank-soundness index points). What type of evidence are these numbers? If a report says the Wholesale funding freeze scenario is a forecast, how should it be corrected?
7. **Measurement checklist.** If someone wants to reproduce table 1's four scenarios with new data, which four pieces of measurement information must be recorded? State one evidential limitation the article already makes explicit.
8. **Alternative explanations.** The article's core judgement is: "Banks serve the economy through maturity transformation and credit creation, but reserves, capital and liquidity buffers are all necessary; bank risk analysis must cover asset quality, funding stability and off-balance-sheet exposure." Propose two alternative explanations that could weaken or reverse this judgement, each with one testable implication.
9. **Paired reading.** This article's related reading includes FIN-003 ("Bank Balance Sheets"). Which two measurement conventions must be aligned before comparing the two pieces, and which link of the "Loan and securities allocation → Credit creation and maturity transformation" chain may be missing in the other topic?
10. **Transfer boundary.** Before moving the conclusion about "Bank liquidity and solvency" to another country, industry or period, which three conditions should be checked? Rewrite the core judgement "Banks serve the economy through maturity transformation and credit creation, but reserves, capital and liquidity buffers are all necessary; bank risk analysis must cover asset quality, funding stability and off-balance-sheet exposure." as one conditional, testable hypothesis.
11. **Review workflow.** A colleague wants to cite the numbers in figure 2 and table 1 in a research memo. Design a four-step review workflow and identify where the teaching scenario Wholesale funding freeze (48 bank-soundness index points) is most likely to be mislabelled as measured data.
12. **Evidence location.** Figures 2 and 3 show Deposit run, Baseline deposits and loans, Adequate reserves and capital and Wholesale funding freeze at 62 / 100 / 114 / 48 (bank-soundness index points). If a report cites only Adequate reserves and capital (114) as a "forecast", identify two errors and rewrite the statement accurately.
13. **Test design.** To test the article's core judgement about "Bank liquidity and solvency", which two types of evidence should be collected, and which rival explanation does each rule out?
14. **Applied case.** Choose a real object (household, firm, market or policy), apply the chain "Deposits and reserves → Loan and securities allocation → Credit creation and maturity transformation → Bank liquidity and solvency" and propose three observable indicators plus one boundary condition.

## Answers and scoring guide

1. **Model answer:** That conclusion does not follow directly. The chain is "Deposits and reserves" → "Loan and securities allocation" → "Credit creation and maturity transformation" → "Bank liquidity and solvency"; unless "Loan and securities allocation" or "Credit creation and maturity transformation" also changes, improvement at the start does not pass through to the outcome. **Scoring guide:** Accurate concept and complete chain (2 points); names the missing links (1 point); precise, non-absolute wording (1 point). **Common mistake:** Treating improvement in the first indicator as proof of the final outcome while skipping the intermediate links.
2. **Model answer:** Under "Deposit run", the combination of Loan and securities allocation and Credit creation and maturity transformation leaves Bank liquidity and solvency at 62 (bank-soundness index points); under "Adequate reserves and capital" both improve and Bank liquidity and solvency reaches 114. The chain breaks if Loan and securities allocation is offset by an external institutional or price shock, or if Credit creation and maturity transformation cannot adjust. **Scoring guide:** Complete four-link transmission (2 points); compares the two scenarios (1 point); gives a plausible break condition (1 point). **Common mistake:** Writing only that one scenario is worse and the other better, without explaining how the effect travels.
3. **Model answer:** Gap 114 − 100 = +14 (bank-soundness index points); percentage change (+14 ÷ 100) × 100% = 14.0%. This is a recomputation under teaching assumptions, not measured growth or a forecast. **Scoring guide:** Correct gap (1 point); correct percentage and denominator (1 point); identifies teaching-assumption status (1 point); unit and baseline clear (1 point). **Common mistake:** Using the wrong denominator for percentage change, or presenting the teaching value as measured data.
4. **Model answer:** Gap 48 − 62 = -14 (bank-soundness index points); ratio 48 ÷ 62 ≈ 0.77; versus baseline (48 − 100) ÷ 100 × 100% = -52.0%. Wholesale funding freeze (48) is above the lowest Deposit run (62); "stress" describes the shock direction, not a guaranteed lowest rank. **Scoring guide:** Correct gap and ratio (2 points); correct percentage versus baseline (1 point); explains label-versus-value distinction (1 point). **Common mistake:** Assuming the stress scenario must have the lowest number, or confusing a ratio with a percentage.
5. **Model answer:** Source [1] can check definitions, measurement conventions or institutional background tied to "Deposits and reserves" and "Loan and securities allocation". As a registered source it does not warrant every inference in the article: it cannot alone establish the causal chain from "Credit creation and maturity transformation" to "Bank liquidity and solvency", and the teaching value 100 is not attributed to it. **Scoring guide:** Specific verification role (2 points); notes limits for the causal chain (1 point); separates source from teaching example (1 point). **Common mistake:** Treating the source as backing every conclusion, or attributing the teaching numbers to it.
6. **Model answer:** They are a numeric recomputation under one set of teaching assumptions: figure 2 compares scenarios and figure 3 checks deviations around baseline 100. They are not official statistics or forecasts. Rewrite the claim as a teaching scenario in bank-soundness index points with Wholesale funding freeze set to 48, and note that it is not measured data. **Scoring guide:** Identifies teaching-assumption status (2 points); corrects the forecast claim (1 point); gives unit or baseline (1 point). **Common mistake:** Describing the numbers in figures 2 and 3 as official statistics or future forecasts.
7. **Model answer:** Record: (i) the definition of Bank liquidity and solvency; (ii) the unit (bank-soundness index points) and baseline scenario (Baseline deposits and loans, baseline value 100); (iii) the four scenario labels and values (Deposit run, Baseline deposits and loans, Adequate reserves and capital, Wholesale funding freeze); and (iv) the status of the data as teaching assumptions, not measured or official statistics. The article states these values only illustrate definitions, units and comparisons, not real outcomes. **Scoring guide:** Four items including unit and baseline (3 points); accurate statement of the evidential limitation (1 point). **Common mistake:** Copying the four numbers without recording the unit, baseline and scenario definitions.
8. **Model answer:** One rival explanation is an external shock outside "Deposits and reserves" that moves both "Loan and securities allocation" and "Bank liquidity and solvency", making correlation look like causation; another is a change in sample coverage or measurement conventions that distorts "Credit creation and maturity transformation". Testable implications: after controlling for the external shock or using a consistent definition, the difference in Bank liquidity and solvency should shrink; a replication on independent data should show the same sign. **Scoring guide:** Two specific alternative explanations (2 points); one testable implication for each (2 points). **Common mistake:** Repeating the article conclusion without offering a rival mechanism that data could refute.
9. **Model answer:** Align conceptual definitions and measurement conventions first, then the time period (including nominal versus real terms, currency and units). Check whether the other topic actually contains the "Loan and securities allocation" and "Credit creation and maturity transformation" transmission links; if a link is missing or defined differently, compare the two only side by side and do not transfer the bank-soundness index points numbers directly. **Scoring guide:** Names two measurement conventions (2 points); identifies the missing link or mechanism difference (2 points). **Common mistake:** Comparing the two articles’ numbers directly without checking definitions, periods and units.
10. **Model answer:** Check (i) whether "Loan and securities allocation" operates in the same way in the target setting; (ii) whether the constraints or costs behind "Credit creation and maturity transformation" are comparable; and (iii) whether the measurement convention and baseline (100) for bank-soundness index points are consistent. Conditional hypothesis: if these three conditions hold, then "Banks serve the economy through maturity transformation and credit creation, but reserves, capital and liquidity buffers are all necessary; bank risk analysis must cover asset quality, funding stability and off-balance-sheet exposure."; if any fails, the conclusion must be retested. **Scoring guide:** Three specific conditions (2 points); correct conditional hypothesis (2 points). **Common mistake:** Presenting the conclusion as an unconditional law, or saying only that the setting differs without naming the link.
11. **Model answer:** Steps: (i) match sources [1]–[5] to the claims they support; (ii) confirm the unit (bank-soundness index points), baseline (Baseline deposits and loans, baseline value 100) and four scenario labels; (iii) independently recompute gaps and percentages (e.g. 114 − 100 = +14, 14.0%); (iv) check captions, summary and source-limit notes, and record the version. The final step is most error-prone: diagrams and teaching examples get rewritten as measured data or forecasts. **Scoring guide:** Complete four-step workflow (3 points); identifies the error-prone step and why (1 point). **Common mistake:** Skipping recomputation or adding captions and source limits last, letting teaching numbers pass as measured data.
12. **Model answer:** Error one: treating teaching assumptions as measured data or a forecast; error two: ignoring the baseline Baseline deposits and loans (100) and the other scenarios Deposit run and Wholesale funding freeze. Accurate version: under teaching assumptions in bank-soundness index points, Adequate reserves and capital is 114, used to show the "Loan and securities allocation → Credit creation and maturity transformation" transmission; it is not a real outcome or forecast. **Scoring guide:** Identifies the evidence-type error (1 point); notes the missing baseline and scenarios (1 point); gives an accurate statement with unit and teaching status (2 points). **Common mistake:** Describing the illustrative numbers in figures 2 and 3 as forecasts or official statistics.
13. **Model answer:** First, direct measurement evidence on Credit creation and maturity transformation and Bank liquidity and solvency rules out the misreading that a change in "Deposits and reserves" alone implies the outcome. Second, comparative or counterfactual evidence where "Loan and securities allocation" changes while other conditions stay similar rules out simultaneous shocks and reverse causation. If the two conflict, downgrade the conclusion to a conditional claim. **Scoring guide:** Two specific types of evidence (2 points); clear link to rival explanations (2 points). **Common mistake:** Repeating the article conclusion without evidence that distinguishes its mechanism from alternatives.
14. **Model answer:** Example: with "Baseline deposits and loans" as the baseline, observe (1) a change indicator for "Deposits and reserves"; (2) intermediate indicators for "Loan and securities allocation" and "Credit creation and maturity transformation"; and (3) an outcome indicator for "Bank liquidity and solvency" measured in bank-soundness index points or a compatible convention. Boundary: Banks serve the economy through maturity transformation and credit creation, but reserves, capital and liquidity buffers are all necessary; bank risk analysis must cover asset quality, funding stability and off-balance-sheet exposure.; if a middle link is missing or definitions differ, the article's numbers cannot be transferred directly. **Scoring guide:** Three indicators match the chain (2 points); boundary condition is specific (2 points). **Common mistake:** Choosing only an outcome indicator, skipping intermediate links, or ignoring definitions and scope.

## Source-to-claim map

| Source | Main claims it supports |
| --- | --- |
| [1] Principles of Economics 3e, 27.3 The Role of Banks (OpenStax) | checks definitions, conventions or institutional background for "Deposits and reserves" and "Loan and securities allocation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [2] Assets and Liabilities of Commercial Banks in the United States (H.8) (Board of Governors of the Federal Reserve System) | checks institutional facts and measurement conventions behind "Loan and securities allocation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [3] Basel III: international regulatory framework for banks (Bank for International Settlements) | checks evidence or measurement conventions linking "Credit creation and maturity transformation" to "Bank liquidity and solvency"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [4] Principles of Accounting, Volume 1: Financial Accounting, 3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements (OpenStax) | offers alternative explanations, cross-case context or background for "Bank liquidity and solvency"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [5] Federal Reserve data (Federal Reserve) | adds research background and further-reading leads on "Deposits and reserves"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [6] Investor.gov (SEC) | checks definitions, conventions or institutional background for "Deposits and reserves" and "Loan and securities allocation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [7] Bank Lending Survey (European Central Bank) | checks institutional facts and measurement conventions behind "Loan and securities allocation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [8] What is money? (European Central Bank) | checks evidence or measurement conventions linking "Credit creation and maturity transformation" to "Bank liquidity and solvency"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [9] Bank nonperforming loans to total gross loans (%) — World Development Indicators (World Bank) | offers alternative explanations, cross-case context or background for "Bank liquidity and solvency"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [10] IBRD loans and IDA credits (DOD, current US$) — World Bank Open Data indicator (World Bank) | adds research background and further-reading leads on "Deposits and reserves"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [11] Multidimensional poverty headcount ratio (World Bank) (% of population) — World Bank Open Data indicator (World Bank) | checks definitions, conventions or institutional background for "Deposits and reserves" and "Loan and securities allocation"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [12] 150300:OTHER PRODUCTS — World Bank Open Data indicator (World Bank) | checks institutional facts and measurement conventions behind "Loan and securities allocation" that bound the mechanism; support is limited to what the source itself covers and is not an endorsement of every conclusion. |
| [13] 1503000:ACQUISITIONS LESS DISPOSALS OF VALUABLES (Category) — World Bank Open Data indicator (World Bank) | checks evidence or measurement conventions linking "Credit creation and maturity transformation" to "Bank liquidity and solvency"; support is limited to what the source itself covers and is not an endorsement of every conclusion. |

For "Bank Balance Sheets: Case Study on "Bank Balance Sheets" and "Deposits and Loans"", the sources are used only for the definitions, conventions and background they cover; teaching examples and author inference are labelled separately and not attributed to any source.

## Archival and documentary photographs

<div data-photo="PH-FIN-003-01"></div>

<div data-photo="PH-FIN-063-01"></div>

## Sources

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 27.3 The Role of Banks*. OpenStax. <https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks> (accessed: 2026-10-30)
2. Board of Governors of the Federal Reserve System. *Assets and Liabilities of Commercial Banks in the United States (H.8)*. Board of Governors of the Federal Reserve System. <https://www.federalreserve.gov/releases/h8/current/default.htm> (accessed: 2026-10-30)
3. Basel Committee on Banking Supervision, Bank for International Settlements. *Basel III: international regulatory framework for banks*. Bank for International Settlements. <https://www.bis.org/bcbs/basel3.htm> (accessed: 2026-10-30)
4. Mitchell Franklin; Patty Graybeal; Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting, 3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements*. OpenStax. <https://openstax.org/books/principles-financial-accounting/pages/3-1-describe-principles-assumptions-and-concepts-of-accounting-and-their-relationship-to-financial-statements> (accessed: 2026-11-03)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed: 2026-11-25)
6. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed: 2026-11-25)
7. European Central Bank. *Bank Lending Survey*. European Central Bank. <https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/index.en.html> (accessed: 2026-10-30)
8. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed: 2026-10-30)
9. World Bank. *Bank nonperforming loans to total gross loans (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FB.AST.NPER.ZS> (accessed 2026-12-19)
10. World Bank. *IBRD loans and IDA credits (DOD, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.MWBG.CD> (accessed 2026-12-19)
11. World Bank. *Multidimensional poverty headcount ratio (World Bank) (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SI.POV.MPWB> (accessed 2026-12-19)
12. World Bank. *150300:OTHER PRODUCTS — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/150300> (accessed 2026-12-19)
13. World Bank. *1503000:ACQUISITIONS LESS DISPOSALS OF VALUABLES (Category) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1503000> (accessed 2026-12-19)
