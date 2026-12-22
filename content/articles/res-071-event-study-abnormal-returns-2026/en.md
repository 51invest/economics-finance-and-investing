---
lang: en
title: "Event Studies: Abnormal Returns, Estimation Windows and Leakage"
slug: event-study-abnormal-returns-2026
summary: "Explain normal-return models, estimation and event windows, inference and overlapping events in event studies, and announcement leakage."
---

## Definition

Event studies measure the abnormal price impact of an announcement such as a merger, earnings release or regulatory penalty. A normal-return model (market model or constant mean) is estimated first; actual returns in the event window minus predicted returns give abnormal returns, and cumulative abnormal returns show repricing.

The estimation window is usually before the event, while the event window covers days around the announcement; daily data often use market models, Fama–French factors or market-adjusted returns. If the event is announced after the close, shift to the next trading day; pre-event price and volume anomalies suggest leakage or anticipation. [1][2]

## Intuition

Think of an event study as asking what the stock would have done without the news: use past regularity to predict normal return, then treat the gap from actual as the news shock; if the prediction window includes pre-event rumours, the shock is under- or over-stated. [2][3]

## Formal expression

Inference must handle cross-sectional correlation (many firms on the same day), event-induced variance and long-window bias; overlapping events need clustering or portfolio methods, and long-horizon studies are sensitive to model choice. Insider trading or selective disclosure can create pre-event drift, so check pre-announcement windows and volume. [3][4]

Write the core relationship as a conditional expression: $R = B(1+r)$, where $B$ is the base state, $r$ the relative change and $R$ the resulting value. In the teaching example, the low scenario is 88, the base is 100, the high scenario is 112 and the stress scenario is 76, all in index points. The numbers only show how to substitute, compare and recompute; they are not measured data.

## When it applies

Common mistakes are equating abnormal returns with causal effects while ignoring market, industry and macro shocks; a market model removes only systematic components, so simultaneous industry shocks remain in residuals. Use control firms, industry adjustment and placebo events. [4][5]

The expression holds only when definitions agree, units agree and the sample covers the target population. If coverage, base period or institutional constraints change, direct comparison mistakes a definitional difference for behavioural change. When conditions fail, downgrade the claim to a conditional statement saying for which definition, period and population it holds, add a comparison or robustness check, and label inferences beyond registered sources as hypotheses to test.

Note also that policy or market changes usually move several variables at once: treating other simultaneous shocks as the result of the mechanism here overstates the estimate, while selecting only samples or periods that support a conclusion can make it fail to replicate. A robust approach reports the baseline, alternative specifications and failure conditions together, so readers can retrace sources, definitions, data and calculations rather than remembering one precise-looking conclusion.

## Worked example

Use the same teaching assumptions: base 100, low 88, high 112 and stress 76, in index points. Check that these numbers match figures 1, 2 and 3, then recompute: high minus base is 112 − 100 = 12 index points, and the percentage change is (12 ÷ 100) × 100% ≈ 12.0%; stress minus base is 76 − 100 = -24 index points, about -24.0%.

| Scenario | Value (index points) | Difference vs base | Percent vs base |
| --- | --- | --- | --- |
| Low | 88 | -12 | -12.0% |
| Base | 100 | 0 | 0.0% |
| High | 112 | 12 | 12.0% |
| Stress | 76 | -24 | -24.0% |

The point is not memorising four results but seeing why each step is set up: $B$ is the base, $r$ the relative change and $R$ the result. When one condition changes, say whether it is a definition, sample or institutional change before comparing numbers.

## Common mistakes

Common mistakes are treating correlation as causation, nominal changes as real changes, teaching examples as measured data, or ignoring that a source supports only what it explicitly states. [1][5]

The fix is not more assertions but separating layers of evidence: what the source directly states, what the formula assumes, what the teaching example shows, and what the author infers. For "Abnormal Return", "Event Window" and "Announcement Leakage", if these layers are mixed, separate them first; if sources cover definitions but not current data, add verifiable material instead of hiding the gap in complex wording.

When reviewing "Event Studies: Abnormal Returns, Estimation Windows and Leakage", turn each step into a checkable question: does the definition match a registered source? What are the unit, base period and denominator? Which link in the mechanism is only the author's inference? Would the conclusion hold under another sample, period or institutional setting? Registered sources can be updated or revised, so keep access dates and versions; judgements beyond the five registered sources should be stated as hypotheses rather than hidden behind "research shows".

## Related

- Suggested reading: RES-010 (Covariance and Correlation).

## Figures

The three figures check the mechanism, comparison and numeric review of Event Studies: Abnormal Returns, Estimation Windows and Leakage; all numbers are one set of teaching assumptions, not measured data.

<figure>
  <svg role="img" aria-labelledby="res-071-en-1-title res-071-en-1-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-071-en-1-title">Event Studies: Abnormal Returns, Estimation Windows and Leakage Figure 1</title>
    <desc id="res-071-en-1-desc">Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <rect x="24" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.25"/><text x="67" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Start</text><text x="67" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text><line x1="110" y1="125" x2="146" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="146" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.42"/><text x="189" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Mechanism</text><text x="189" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><line x1="232" y1="125" x2="268" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="268" y="96" width="86" height="58" rx="8" fill="var(--accent)" opacity="0.6"/><text x="311" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Transmission</text><text x="311" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text><line x1="354" y1="125" x2="390" y2="125" stroke="var(--muted)" stroke-width="2"/><rect x="390" y="96" width="50" height="58" rx="8" fill="var(--border)" opacity="0.5"/><text x="415" y="118" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">Outcome</text><text x="415" y="138" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">76</text><text x="230" y="188" font-size="10" text-anchor="middle" fill="var(--muted)" font-family="inherit">Start 88 → Mechanism 100 → Transmission 112 → Outcome 76</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain (start–mechanism–transmission–outcome). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-071-en-2-title res-071-en-2-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-071-en-2-title">Event Studies: Abnormal Returns, Estimation Windows and Leakage Figure 2</title>
    <desc id="res-071-en-2-desc">Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <text x="26" y="84" font-size="10" fill="var(--text)" font-family="inherit">Scenario 1 88</text><rect x="150" y="72" width="171" height="18" rx="4" fill="var(--accent)" opacity="0.35"/><text x="325" y="86" font-size="10" fill="var(--muted)" font-family="inherit">88 index points</text><text x="26" y="128" font-size="10" fill="var(--text)" font-family="inherit">Base 100</text><rect x="150" y="116" width="195" height="18" rx="4" fill="var(--accent)" opacity="0.50"/><text x="349" y="130" font-size="10" fill="var(--muted)" font-family="inherit">100 index points</text><text x="26" y="172" font-size="10" fill="var(--text)" font-family="inherit">Scenario 2 112</text><rect x="150" y="160" width="218" height="18" rx="4" fill="var(--accent)" opacity="0.65"/><text x="372" y="174" font-size="10" fill="var(--muted)" font-family="inherit">112 index points</text><text x="26" y="216" font-size="10" fill="var(--text)" font-family="inherit">Stress 76</text><rect x="150" y="204" width="148" height="18" rx="4" fill="var(--accent)" opacity="0.80"/><text x="302" y="218" font-size="10" fill="var(--muted)" font-family="inherit">76 index points</text><text x="230" y="264" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Read base first, then deviations and stress</text>
  </svg>
  <figcaption>Figure 2: Scenario comparison (low, base, high and stress). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-071-en-3-title res-071-en-3-desc" viewBox="0 0 460 280" width="100%">
    <title id="res-071-en-3-title">Event Studies: Abnormal Returns, Estimation Windows and Leakage Figure 3</title>
    <desc id="res-071-en-3-desc">Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</desc>
    <line x1="36" y1="220" x2="424" y2="220" stroke="var(--border)" stroke-width="1"/><rect x="60" y="113" width="50" height="107" rx="4" fill="var(--accent)" opacity="0.72"/><text x="85" y="105" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">88</text><text x="85" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 1 88</text><rect x="152" y="98" width="50" height="122" rx="4" fill="var(--accent)" opacity="0.72"/><text x="177" y="90" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">100</text><text x="177" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Base 100</text><rect x="244" y="84" width="50" height="136" rx="4" fill="var(--accent)" opacity="0.72"/><text x="269" y="76" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">112</text><text x="269" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Scenario 2 112</text><rect x="336" y="127" width="50" height="93" rx="4" fill="var(--accent)" opacity="0.72"/><text x="361" y="119" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">76</text><text x="361" y="240" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Stress 76</text><text x="230" y="268" font-size="9" text-anchor="middle" fill="var(--muted)" font-family="inherit">Check order: definition → unit → scenario → source</text>
  </svg>
  <figcaption>Figure 3: Numeric review of the teaching example (four scenarios). Unit: index points; sample: teaching example; source: article example and source list; values are teaching assumptions, not official statistics.</figcaption>
</figure>

## Exercises

1. **Concept check.** Define "Abnormal Return" and "Event Window" in two sentences each, and explain why "Announcement Leakage" is introduced as a boundary condition.
2. **Mechanism chain.** Using condition–mechanism–outcome–boundary, trace "Abnormal Return" through "Event Window" to "Announcement Leakage", and add one counterexample that could break the chain.
3. **Calculation (high scenario).** The teaching example uses base 100, low 88, high 112 and stress 76 (unit: index points). Compute the high-versus-base difference and percentage change (one decimal), and explain why it is not measured growth.
4. **Calculation (stress scenario).** Compute stress 76 minus low 88 and the stress-to-low ratio (two decimals), then the stress-versus-base percentage change (one decimal).
5. **Role of sources.** What function does source [1], "S&P 500 (SP500)", serve in this article? Can it alone prove every causal or historical claim?
6. **Chart check.** Figures 2 and 3 show 88, 100, 112 and 76. What type of evidence are these numbers, and how would you correct a claim that the stress scenario is a forecast?
7. **Definition checklist.** To verify any key number in this article, which four definition items must be recorded? State one evidence limit made explicit here.
8. **Alternative explanations.** Around "Event Window", give two alternative explanations that could make the observed relationship vanish or reverse, each with a testable implication.
9. **Related reading.** When comparing this article with related article RES-010, if one discusses nominal values and the other real values, what conversion is needed before comparison and why?
10. **Transfer boundary.** Before moving the conclusion about "Announcement Leakage" to another institutional setting, which three conditions must be checked? Rewrite the conclusion as a conditional hypothesis.
11. **Verification workflow.** Design a minimal four-step workflow from primary material to chart, and identify where a teaching example is most likely to be miswritten as measured data.

## Answers and scoring guide

1. **Reference answer:** "Abnormal Return" fixes the object and definition, "Event Window" links conditions to outcomes, and "Announcement Leakage" bounds applicability; they are not interchangeable (4 points). Common mistake: treating the first two as synonyms. **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
2. **Reference answer:** Condition change → "Event Window" alters incentives, prices or information → directional outcome → "Announcement Leakage" bounds the range; the counterexample must name a specific failing link (5 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
3. **Reference answer:** Difference 112 − 100 = 12 index points; percentage (12 ÷ 100) × 100% ≈ 12.0%. These are teaching assumptions, not measured growth (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
4. **Reference answer:** Difference 76 − 88 = -12 index points; ratio 76 ÷ 88 ≈ 0.86; versus base (76 − 100) ÷ 100 × 100% ≈ -24.0% (4 points). **Scoring:** complete points, separating source facts from teaching assumptions. **Common mistake:** presenting teaching examples as measured data, or ignoring definitions and boundaries.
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
| [1] S&P 500 (SP500) (FRED) | Checks definitions, measurement conventions or background for Abnormal Return; not an endorsement of every conclusion. |
| [2] Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10) (FRED) | Checks definitions, measurement conventions or background for Event Window; not an endorsement of every conclusion. |
| [3] EDGAR Full-Text Search (SEC) | Checks definitions, measurement conventions or background for Announcement Leakage; not an endorsement of every conclusion. |
| [4] Introductory Statistics 2e (OpenStax, Rice University) | Checks definitions, measurement conventions or background for Abnormal Return; not an endorsement of every conclusion. |
| [5] NBER Working Papers and History (NBER) | Checks definitions, measurement conventions or background for Event Window; not an endorsement of every conclusion. |

Each source is used only for the definitions, measures and background it covers; teaching examples and inferences are labelled in the text and not attributed to any source.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-037-02"></div>

## Sources

1. Federal Reserve Bank of St. Louis. *S&P 500 (SP500)*. FRED. <https://fred.stlouisfed.org/series/SP500> (accessed 2026-12-22)
2. Federal Reserve Bank of St. Louis. *Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity (DGS10)*. FRED. <https://fred.stlouisfed.org/series/DGS10> (accessed 2026-12-22)
3. U.S. Securities and Exchange Commission. *EDGAR Full-Text Search*. SEC. <https://www.sec.gov/edgar/search/> (accessed 2026-12-22)
4. Barbara Illowsky; Susan Dean. *Introductory Statistics 2e*. OpenStax, Rice University. <https://openstax.org/books/introductory-statistics-2e/pages/1-introduction> (accessed 2026-12-22)
5. National Bureau of Economic Research. *NBER Working Papers and History*. NBER. <https://www.nber.org/> (accessed 2026-12-22)
