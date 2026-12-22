---
lang: en
title: "Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers"
slug: bank-alm-interest-rate-risk-2026
summary: "Explain bank ALM rate-repricing gaps, economic-value sensitivity, liquidity coverage and stress testing, and the role of deposit behaviour."
---

## Definition

Bank asset–liability management (ALM) coordinates asset and liability maturity, rate and liquidity profiles to control net interest margin volatility and net worth risk. The repricing gap compares assets and liabilities repricing within a period; the duration gap measures differences in duration, with rate moves magnified through the economic value of equity.

Deposit behaviour is central: core deposits are stable and reprice slowly, while demand and time deposits differ in maturity; if deposits leave or costs rise, banks turn to wholesale funding or asset sales. The liquidity coverage ratio (LCR) requires enough high-quality liquid assets for a 30-day stress, and the net stable funding ratio (NSFR) constrains long-term funding match. [1][2]

## Intuition

Think of bank ALM as a household with a fixed-rate mortgage and floating deposits: long fixed assets and short floating liabilities mean funding costs rise faster than asset yields when rates rise, compressing margins; if depositors also withdraw, assets must be sold, so duration gap and liquidity risk erupt together. [2][3]

## Formal expression

Stress tests should cover large rate moves, deposit outflows, asset discounts, frozen wholesale funding and credit losses; models need prepayment, deposit repricing and behavioural assumptions. Higher rates do not always help banks—it depends on repricing speed and market pricing; unrealised losses on held-to-maturity bonds can hit capital and confidence. [3][4]

Write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 84, the base is 100, the high scenario is 116 and the stress scenario is 70, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

## When it applies

Common mistakes are assuming banks benefit from every rate rise or treating held-to-maturity book values as risk-free. Margin effects depend on the repricing gap, capital effects on AOCI and duration; liquidity risk can erupt while capital ratios still look adequate. [4][5]

The expression holds only when definitions agree, units agree and the sample covers the target population. If coverage, base period or institutional constraints change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade the claim to a conditional statement saying for which definition, period and population it holds, add a comparison or robustness check, and label inferences beyond registered sources as hypotheses to test.

Note also that policy or market changes usually move several variables at once: treating other simultaneous shocks as the result of the mechanism here overstates the estimate, while selecting only samples or periods that support a conclusion can make it fail to replicate. A robust approach reports the baseline, alternative specifications and failure conditions together, so readers can retrace sources, definitions, data and calculations rather than remembering one precise-looking conclusion.

## Worked example

Use the same teaching assumptions: base 100, low 84, high 116 and stress 70, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: high minus base is 116 − 100 = 16 index points, and the percentage change is (16 ÷ 100) × 100% ≈ 16.0%; stress minus base is 70 − 100 = -30 index points, about -30.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 84 | -16 | -16.0% |
| Base | 100 | 0 | 0.0% |
| High | 116 | 16 | 16.0% |
| Stress | 70 | -30 | -30.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. When one condition changes, say whether it is a definition, sample or institutional change before comparing numbers.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Asset–Liability Management", "Repricing Gap" and "Liquidity Buffer", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing "Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers", turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author's inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind "research shows".

## Related

- Suggested reading: FIN-030 (Financial Stability).

## Figures

The three figures check the mechanism, comparison and numeric review of Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="mkt-089-en-1-title mkt-089-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-en-1-title">Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers Figure 1</title>
    <desc id="mkt-089-en-1-desc">Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Start</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">116</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">70</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Start 84 → Mechanism 100 → Transmission 116 → Outcome 70</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-en-2-title mkt-089-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-en-2-title">Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers Figure 2</title>
    <desc id="mkt-089-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">Scenario 1 84</text><rect x="150" y="72" width="158" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="312" y="86" font-size="10" fill="var(--muted)" font-family="inherit">84 index points</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="150" y="116" width="188" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="342" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">Scenario 2 116</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">116 index points</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">Stress 70</text><rect x="150" y="204" width="132" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="286" y="218" font-size="10" fill="var(--muted)" font-family="inherit">70 index points</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Read base first, then deviations and stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="mkt-089-en-3-title mkt-089-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="mkt-089-en-3-title">Bank Asset–Liability Management: Interest-Rate Risk, Duration Gaps and Liquidity Buffers Figure 3</title>
    <desc id="mkt-089-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="121" width="50" height="99" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="113" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">84</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 1 84</text><rect x="152" y="102" width="50" height="118" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="94" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">116</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 2 116</text><rect x="336" y="138" width="50" height="82" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="130" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">70</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 70</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define "Asset–Liability Management" and "Repricing Gap" in two sentences each, and explain why "Liquidity Buffer" is introduced as a boundary condition.
2. **Mechanism chain.** Using condition–mechanism–outcome–boundary, trace "Asset–Liability Management" through "Repricing Gap" to "Liquidity Buffer", and add one counterexample that could break the chain.
3. **Calculation (high scenario).** The teaching example uses base 100, low 84, high 116 and stress 70 (unit: index points). Compute the high-versus-base difference and percentage change (one decimal), and explain why it is not measured growth.
4. **Calculation (stress scenario).** Compute stress 70 minus low 84 and the stress-to-low ratio (two decimals), then the stress-versus-base percentage change (one decimal).
5. **Role of sources.** What function does source [1], "BIS statistics", serve in this article? Can it alone prove every causal or historical claim?
6. **Chart check.** Figures 2 and 3 show 84, 100, 116 and 70. What type of evidence are these numbers, and how would you correct a claim that the stress scenario is a forecast?
7. **Definition checklist.** To verify any key number in this article, which four definition items must be recorded? State one evidence limit made explicit here.
8. **Alternative explanations.** Around "Repricing Gap", give two alternative explanations that could make the observed relationship vanish or reverse, each with a testable implication.
9. **Related reading.** When comparing this article with related article FIN-030, if one discusses nominal values and the other real values, what conversion is needed before comparison and why?
10. **Transfer boundary.** Before moving the conclusion about "Liquidity Buffer" to another institutional setting, which three conditions must be checked? Rewrite the conclusion as a conditional hypothesis.
11. **Verification workflow.** Design a minimal four-step workflow from primary material to chart, and identify where a teaching example is most likely to be miswritten as measured data.

## Answers and scoring guide

1. **Reference answer:** "Asset–Liability Management" fixes the object and definition, "Repricing Gap" links conditions to outcomes, and "Liquidity Buffer" bounds applicability; they are not interchangeable (4 points). Common mistake: treating the first two as synonyms. **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
2. **Reference answer:** Condition change → "Repricing Gap" alters incentives, prices or information → directional outcome → "Liquidity Buffer" bounds the range; the counterexample must name a specific failing link (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
3. **Reference answer:** Difference 116 − 100 = 16 index points; percentage (16 ÷ 100) × 100% ≈ 16.0%. These are teaching assumptions, not measured growth (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
4. **Reference answer:** Difference 70 − 84 = -14 index points; ratio 70 ÷ 84 ≈ 0.83; versus base (70 − 100) ÷ 100 × 100% ≈ -30.0% (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
5. **Reference answer:** Source [1] checks definitions, measurement or institutional background; it cannot alone prove every causal or historical claim and needs primary data, counterfactuals and cross-sources (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
6. **Reference answer:** The figures are one set of teaching assumptions (unit: index points), not official statistics or forecasts; rewrite as a stress-scenario teaching assumption with unit and base stated (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
7. **Reference answer:** Four definition items: unit (index points), denominator or base (100), time range and frequency, and coverage; the stated limit is that figures are teaching assumptions (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
8. **Reference answer:** Alternatives can be definition change or sample selection/reverse causality, each with a testable implication such as a smaller gap after unifying definitions or instability after an external shock (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
9. **Reference answer:** Convert nominal values to real values with the same price index or to one base period, and state the index and base; direct comparison mistakes price change for volume change (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
10. **Reference answer:** Check information availability, comparable incentives and rule enforcement/institutional setting, then rewrite as "under conditions X, Y may follow" (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
11. **Reference answer:** Workflow: source and claim → definition/unit/denominator → recompute four scenarios → compare caption and source table → record version; caption/text labelling is most error-prone (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.

## Source-to-claim map

| Source | Main claim supported |
| --- | --- |
| [1] BIS statistics (BIS) | Checks definitions, measurement conventions or background for Asset–Liability Management; not an endorsement of every conclusion. |
| [2] FDIC: Historical Timeline (FDIC) | Checks definitions, measurement conventions or background for Repricing Gap; not an endorsement of every conclusion. |
| [3] History of the Federal Reserve System (Federal Reserve Board) | Checks definitions, measurement conventions or background for Liquidity Buffer; not an endorsement of every conclusion. |
| [4] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | Checks definitions, measurement conventions or background for Asset–Liability Management; not an endorsement of every conclusion. |
| [5] European Central Bank (ECB) | Checks definitions, measurement conventions or background for Repricing Gap; not an endorsement of every conclusion. |

Each source is used only for the definitions, measures and background it covers; teaching examples and inferences are labelled in the text and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-006-02"></div>

## Sources

1. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-12-22)
2. Federal Deposit Insurance Corporation. *FDIC: Historical Timeline*. FDIC. <https://www.fdic.gov/about/history/> (accessed 2026-12-22)
3. Board of Governors of the Federal Reserve System. *History of the Federal Reserve System*. Federal Reserve Board. <https://www.federalreserve.gov/aboutthefed/history.htm> (accessed 2026-12-22)
4. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
5. European Central Bank. *European Central Bank*. ECB. <https://www.ecb.europa.eu/home/html/index.en.html> (accessed 2026-12-22)
