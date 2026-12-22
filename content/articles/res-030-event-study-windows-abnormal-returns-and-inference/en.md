---
lang: en
title: 'Event Studies: Windows, Abnormal Returns and Inference'
slug: event-study-windows-abnormal-returns-and-inference
summary: >-
  An event study subtracts model-expected return from realised return in an
  event window to obtain abnormal return; window choice and inference determine
  credibility.
---


## Definition

An **event study** measures the effect of an event on firm value. The **estimation window** uses pre-event dates unaffected by the event to estimate a normal-return model; the **event window** covers dates around the event used to calculate abnormal returns. **Abnormal return (AR)** is realised return minus model-expected return; **cumulative abnormal return (CAR)** sums AR over the window. The market model is commonly R_i = α + β R_m + ε, with α and β estimated in the estimation window [1].

## Intuition

An event study is like comparing medical tests before and after surgery: to judge whether a treatment worked, you need the pre-period trend, changes in other patients over the same period and measurement error. Abnormal return is the return in the event window after subtracting normal market-related movement. The estimation window is the pre-period baseline, the event window is the post-period observation, and the test statistic asks whether the abnormal return is a real effect or noise. A wider window captures more but also admits other news; a narrower window may miss delayed reactions.

## Mechanism

The steps are: define the event and event date, choose estimation and event windows, estimate the normal-return model, compute AR and CAR, then run cross-sectional or time-series tests. The event date must come from a public, verifiable timestamp or the study looks ahead. A longer window captures delayed reaction but also absorbs other news. Thin trading makes closing prices stale and smooths AR; overlapping events make firm ARs correlated, so a plain t-test understates standard errors. Model misspecification, non-normal returns and volatility shifts also need treatment [2][3].

## Worked example

Suppose the estimation window gives α = 0.0 and β = 1.2, the market return on the event day is 1.0%, and the firm returns 3.2%. Expected return is 1.2%, so AR = 3.2% − 1.2% = 2.0%. If the next two days' AR are 1.5% and −0.5%, the three-day CAR is 2.0% + 1.5% − 0.5% = 3.0%. If the estimation residual standard deviation is 1.5%, the t-statistic for a 2.0% one-day AR is about 1.33, not significant at conventional thresholds; CAR significance must also account for event-window correlation. These are teaching assumptions and exclude trading costs and cross-sectional correlation.

## Second worked example: market model and significance

Suppose a 120-day estimation window gives a market model with α = 0.001 and β = 1.2. On the event day the market returns 2.0% and the stock returns 3.0%; expected return = 0.001 + 1.2 × 0.02 = 0.025, so abnormal return = 0.03 − 0.025 = 0.005, or 0.5%. If the standard deviation of abnormal returns is 1.5%, the one-day t-statistic is 0.5%/1.5% = 0.33, far below the usual 1.96 threshold, so 'no abnormal return' cannot be rejected. If the three-day cumulative abnormal return is 1.5% and the standard deviation scales by √3 to 2.6%, the t-statistic is about 0.58, still insignificant. Only by combining residual volatility, event clustering and cross-sectional correlation can you judge whether 0.5% is economically meaningful or statistically noise. These are teaching assumptions.

## Boundary and common mistakes

First, an event date that is not the announcement date can look ahead; after-close announcements should shift to the next trading day. Second, abnormal return is not causal proof; the event may coincide with other news. Third, CAR cannot be tested with a one-day t-test after simply summing daily AR; event-window correlation and volatility changes matter. Fourth, thin trading and suspensions prevent prices from reflecting information promptly. Fifth, with small samples or highly overlapping events, use robust standard errors or permutation tests.

## Failure modes

The first failure is event-date misalignment: an announcement after the close is counted on the same day; the first tradable reaction day should be day 0. The second is confounding events: earnings, M&A or industry policy inside the same window make the abnormal return unattributable to one event. The third is thin trading and suspensions: prices do not update continuously, distorting beta and abnormal returns. The fourth is event clustering: several firms in one industry have events on the same day, and cross-sectional correlation inflates t-statistics; use clustered standard errors or a portfolio method. The fifth is multiple testing: trying many windows and models and reporting only the most significant one is data mining.

## Three checks

First, is the event date defined by the first tradable reaction, and is the estimation window clean of event-period contamination? Second, what is the abnormal-return model, are alpha, beta, residual volatility and benchmark stated, and has thin trading been checked? Third, are statistical significance and economic meaning separated, and are clustering, multiple testing and cross-sectional correlation handled? Only then does a 0.5% abnormal return become interpretable.

## Adjacent concepts and a counterexample

Event studies are easily confused with case studies and natural experiments. A case study describes the mechanism and context of one event without estimating an average effect; a natural experiment uses an exogenous shock with treatment and control groups to identify causality; an event study estimates abnormal returns in an event window, focusing on the expected-return model and inference. Identification assumptions differ. A counterexample is 'a significant abnormal return means the event worked': if the event date overlaps earnings, policy or industry news, the return cannot be attributed to one event; with a single firm, significance can be noise. Another is 'a longer window is more comprehensive': a longer window admits more confounding news and lowers precision; pre-register the window and model to avoid post-hoc selection. Compare event studies on event-date definition, estimation window, benchmark model and robustness.

## Scope and limits

This event-study framework applies to public-market research with precisely identifiable event dates, estimable expected-return models and sufficient cross-sectional samples. If the event date is ambiguous, the sample is one firm, or the event overlaps industry shocks, attribution and significance weaken. It does not apply to treating short-window abnormal returns as long-run causality, nor to ignoring trading costs and liquidity. Define the event date, estimation window and benchmark model, then run placebo, subsample and cost adjustments; significance is not economic magnitude.

Finally, if the event window spans several trading days, treat weekend, holiday and suspension drift separately; cross-market samples must also align time zones and currencies, or summed abnormal returns are not comparable.

If sample firms span industries, neutralise by industry; events close in calendar time should be clustered, or standard errors are understated, and report economic magnitude, not only t-statistics.

Also keep reproducible intermediate records and scripts.

### Decision sheet: Estimation and event windows, Abnormal and cumulative returns and Inference, contamination and overlapping events on one table

This research sheet starts with whether the question can be falsified. For “Event Studies: Windows, Abnormal Returns and Inference”, write “Estimation and event windows”, “Abnormal and cumulative returns” and “Inference, contamination and overlapping events” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of Estimation and event windows: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and Abnormal and cumulative returns sit at the same level.

Next, the scope relationship between Abnormal and cumulative returns and Inference, contamination and overlapping events: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-030: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-030: Finally, the refutation: if Inference, contamination and overlapping events disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-030: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-030: If only one line can survive, keep the reproduction condition for Inference, contamination and overlapping events: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-030: This sheet is not a one-off exercise. Whenever a new number appears, return to the Estimation and event windows or Inference, contamination and overlapping events cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-030: When archiving the sheet for “Event Studies: Windows, Abnormal Returns and Inference”, write the Estimation and event windows and Inference, contamination and overlapping events headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-030: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Related

- RES-019 Event-Study Basics: adjacent main article; read it before this supplement.
- RES-010 Covariance and Correlation: adjacent main article; read it before this supplement.
- RES-013 Introduction to Linear Regression: adjacent main article; read it before this supplement.
- RES-008 A Reproducible Research Workflow: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses Journal of Economic Literature, 35(1), 13-39, OpenStax, Rice University, National Institute of Standards and Technology to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## Research question

An event study asks whether abnormal returns around an event differ significantly from normal returns. The normal-return model, event window, estimation window and inference method must be fixed in advance.

## Data

Event dates, announcement times, prices and returns, benchmark or market factors, suspensions and missing records, and sample filters. Distinguish announcement date, effective date and first tradable time.

## Method

Estimate normal returns with a market or factor model, subtract them from actual returns in the event window to get abnormal returns, aggregate across events, and report statistical and economic significance.

## Results

Report abnormal return, cumulative abnormal return, cross-sectional distribution, sample size and confidence intervals together. Significance is not causation; other news in the window may explain the result.

## Robustness and limitations

Change estimation windows, benchmarks, event-date definitions, exclude overlapping events and outliers, and check stability. If the result holds only in one window, state a conditional finding.

## Reproduction checklist

Keep the event list, date sources, return data, model parameters, window definitions and inference code; rerun on another sample or market.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Event Studies: Windows, Abnormal Returns and Inference: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Event Studies: Windows, Abnormal Returns and Inference — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Event Studies: Windows, Abnormal Returns and Inference: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">An event study</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">subtracts model-e…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An event study</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">subtracts</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">model-expected</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">return from</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">realised return…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">event study…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: An</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">event study</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measures the</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">effect of an</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">event on firm…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose the</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">estimation…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose the</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">estimation</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">window gives α</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">= 0.0 and β =</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1.2, the market…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
  </svg>
  <figcaption>Figure 1: Event Studies: Windows, Abnormal Returns and Inference — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Event Studies: Windows, Abnormal Returns and Inference: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Event Studies: Windows, Abnormal Returns and Inference: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an event date that</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is not the announcement</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">date can look ahead;</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">after-close announcements…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an event date that</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is not the announcement</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">date can look ahead;</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">after-close announcements…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Event Studies: Windows, Abnormal Returns and Inference — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Event Studies: Windows, Abnormal Returns and Inference: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Event Studies: Windows, Abnormal Returns and Inference: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">An event study</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">subtracts model-expec…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an event date</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">that is not the…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, an event date that is</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not the announcement date can…</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Check</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Define first, then compare; never judge</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">labels only</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Correlation is not causation; a local case is not universal</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Comparison illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Event Studies: Windows, Abnormal Returns and Inference — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-030-event-study-windows-abnormal-returns-and-inference-example-title fig-030-event-study-windows-abnormal-returns-and-inference-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-030-event-study-windows-abnormal-returns-and-inference-example-title">Three-row worked example: Event study: abnormal return and significance</title>
    <desc id="fig-030-event-study-windows-abnormal-returns-and-inference-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">One-day abnormal return</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.5%</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Actual 3.0% − expected 2.5%</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">One-day t-statistic</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.33</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">0.5% / 1.5% standard deviation</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Three-day CAR</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">1.5%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">t-statistic about 0.58</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：An abnormal return can look meaningful yet be statistically noise。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: what different roles do the estimation and event windows play?
2. **Calculation:** Calculation: β=1.2, market return 1.0%, firm return 3.2%. What is the one-day AR?
3. **Boundary:** Boundary: why can't CARs for firms sharing an event date use a plain t-test?
4. In 100 words, state the core metric in "Event study: windows, abnormal returns and inference", including its denominator and unit.
5. Write "Estimation and event windows" and "Abnormal and cumulative returns" as observable variables and name the time gap between them.
6. Find one rule change in "Inference, contamination and overlapping events" and explain how it changes sample coverage.
7. In "Event Studies: Windows, Abnormal Returns and Inference": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Event Studies: Windows, Abnormal Returns and Inference": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Event Studies: Windows, Abnormal Returns and Inference": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Estimation and event windows".
11. **Source check.** Return to source [1], Event Studies in Economics and Finance, and locate one checkable fact about "Estimation and event windows" used in "Event Studies: Windows, Abnormal Returns and Inference". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
12. **Source check (advanced).** In "Event Studies: Windows, Abnormal Returns and Inference", which claim does registered core source [1] ("Event Studies in Economics and Finance") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: RES-019 Event-Study Basics: adjacent main article; read it before this supplement. Using the core concepts of "Event Studies: Windows, Abnormal Returns and Inference", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** The estimation window estimates normal-return model parameters; the event window calculates abnormal returns. They must not be mixed.

**2.** Expected return is 1.2%, so AR = 3.2% − 1.2% = 2.0%.

**3.** The common event makes firm returns correlated, and a plain t-test understates standard errors; use clustering, robust standard errors or a cross-sectional test.

**12.** Reference answer: source [1] is Journal of Economic Literature, 35(1), 13-39, "Event Studies in Economics and Finance" (https://ideas.repec.org/a/aea/jeclit/v35y1997i1p13-39.html, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: RES-019 Event-Study Basics: adjacent main article; read it before this supplement. In light of the article's core idea: An event study measures the effect of an event on firm value.  Also state the boundary or counterexample: An event study measures the effect of an event on firm value.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-030-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Journal of Economic Literature, 35(1), 13-39 | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Event Studies: Windows, Abnormal Returns and Inference"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] OpenStax, Rice University | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Event Studies: Windows, Abnormal Returns and Inference"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] National Institute of Standards and Technology | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Event Studies: Windows, Abnormal Returns and Inference"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Educational attainment, at least completed lower secondary, population 25+, male (%) (cumulative)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Educational attainment, at least completed lower secondary, population 25+, total (%) (cumulative)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Educational attainment, at least completed post-secondary, population 25+, female (%) (cumulative)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Educational attainment, at least completed post-secondary, population 25+, male (%) (cumulative)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. A. Craig MacKinlay. *Event Studies in Economics and Finance*. Journal of Economic Literature, 35(1), 13-39. RePEc index record; cite the indexed item and link, no reproduction. <https://ideas.repec.org/a/aea/jeclit/v35y1997i1p13-39.html> (accessed 2026-11-03)
2. OpenStax. *Introductory Statistics 2e, 12.3 The Regression Equation*. OpenStax, Rice University. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation> (accessed 2026-10-30)
3. NIST/SEMATECH. *e-Handbook of Statistical Methods, 4.4.4 How can I tell if a model fits my data?*. National Institute of Standards and Technology. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Educational attainment, at least completed lower secondary, population 25+, male (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.LO.MA.ZS> (accessed 2026-12-19)
8. World Bank. *Educational attainment, at least completed lower secondary, population 25+, total (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.LO.ZS> (accessed 2026-12-19)
9. World Bank. *Educational attainment, at least completed post-secondary, population 25+, female (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.PO.FE.ZS> (accessed 2026-12-19)
10. World Bank. *Educational attainment, at least completed post-secondary, population 25+, male (%) (cumulative) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.CUAT.PO.MA.ZS> (accessed 2026-12-19)
