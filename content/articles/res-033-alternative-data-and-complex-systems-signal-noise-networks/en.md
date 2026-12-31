---
lang: en
title: 'Alternative Data and Complex Systems: Signal, Noise and Networks'
slug: alternative-data-and-complex-systems-signal-noise-networks
summary: >-
  Alternative data is not “more data” but data from a different generating
  process: satellite images, card transactions, job postings, shipping and
  social text. Complex systems remind us that variables have feedback,
  thresholds and network contagion, so linear extrapolation often fails.
---

## Research question

Can alternative data provide signals that traditional data miss? The answer depends on three questions: whom the data cover, what behaviour generates them, and how much noise they contain. Complex systems add that signals can be amplified or lost through thresholds, feedback and networks, so linear extrapolation fails[1].

## Data

Satellite images, card transactions, job postings, ship tracking, social text, sensors and so on. Record coverage, time span, sampling frequency, missing mechanism and licence terms. Coverage bias can be more dangerous than noise: seeing only big cities or active users biases the conclusion[2].

## Method

Signal-to-noise can be written:

$$
SNR = \frac{Signal}{Noise}
$$

If signal mean is 60 and noise standard deviation 40, SNR is 1.5. Complex-system analysis also examines degree distribution, clustering, thresholds and feedback loops; these structures make the same shock produce different outcomes at different nodes[3].

## Results

Suppose a job-postings dataset predicts industry employment two weeks ahead but covers only cities where listed companies are headquartered. In-sample correlation is 0.6; extended nationwide it falls to 0.2, showing coverage bias. In another network model, a few highly connected nodes failing triggers cascading defaults; a linear model underestimates tail risk.

## Robustness

Change coverage, time windows, frequency and network construction; check whether conclusions hold. Alternative data carry “data mining” risk: many signals tried before one significant result, requiring multiple-testing correction and out-of-sample validation[4].

## Limitations

First, coverage bias; second, changed generating mechanism; third, licence and privacy limits; fourth, noise and missingness; fifth, unstable network structure; sixth, overfitting. Under these conditions, alternative data may be “old noise in a new bottle”.

## Reproduction

Record source, coverage, cleaning and feature construction; report in-sample and out-of-sample results; check multiple comparisons; disclose network and threshold assumptions. Reproduction is not repeating a correlation but letting readers judge the conditions under which the signal holds.

## Reading and review

The first question about alternative data is not how big it is, but who is covered and who is missing. Using food-delivery data from tier-one cities to infer national consumption treats urban white-collar rhythms as the national rhythm; using app downloads to forecast revenue mixes channel stuffing with organic demand. Run a coverage audit first: source, time span, missingness and selection. Then a signal-to-noise audit: can a change be separated from noise, and is the threshold stable? Finally a network audit: can one node's anomaly amplify through supply chains or social ties? Only when all three pass is a forecast worth discussing; one pass buys a hypothesis at most.


## Figures

<figure>
  <svg role="img" aria-labelledby="fig-res-033-1-title fig-res-033-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-1-title">From alternative data to signal</title>
    <desc id="fig-res-033-1-desc">Data generation coverage, Cleaning signal-to-noise, Network and threshold contagion. With signal 60 and noise 40, SNR is 1.5; with noise 60, SNR is 1.0. Units: values; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">SNR=Signal/Noise；60/40=1.5</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Data generation</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">coverage</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">users</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">places</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Cleaning</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">signal-to-noise</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">missing</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">bias</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Network and threshold</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">contagion</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">nodes</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">feedback</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">The first question for new data is “who is seen”</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With signal 60 and noise 40, SNR is 1.5; with noise 60, SNR is 1.0. Units: values; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Data generation coverage, Cleaning signal-to-noise, Network and threshold contagion. With signal 60 and noise 40, SNR is 1.5; with noise 60, SNR is 1.0. Units: values; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-033-2-title fig-res-033-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-2-title">Coverage-bias example</title>
    <desc id="fig-res-033-2-desc">Coverage-bias example. In sample: Coverage tier-1 cities, Correlation 0.6, Verdict overstated; Extended: Coverage nationwide, Correlation 0.2, Verdict weaker. Correlation falls sharply after extending coverage, showing selection bias in-sample. Units: correlation; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">0.6→0.2</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">In sample</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Coverage</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">tier-1 cities</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Correlation</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.6</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Verdict</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">overstated</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Extended</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Coverage</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">nationwide</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Correlation</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.2</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Verdict</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">weaker</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Correlation falls sharply after extending coverage, showing selection bias in-sample. Units: correlation; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Coverage-bias example. In sample: Coverage tier-1 cities, Correlation 0.6, Verdict overstated; Extended: Coverage nationwide, Correlation 0.2, Verdict weaker. Correlation falls sharply after extending coverage, showing selection bias in-sample. Units: correlation; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-033-3-title fig-res-033-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-3-title">Linear versus network model</title>
    <desc id="fig-res-033-3-desc">Linear versus network model. Linear: Shock proportional, Spread smooth, Tail understated; Network: Shock threshold, Spread chain reaction, Tail amplified. Network structure lets small shocks amplify through hubs; linear models understate tails. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Linear</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Shock</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">proportional</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Spread</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">smooth</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Tail</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">understated</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Network</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Shock</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">threshold</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Spread</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">chain reaction</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Tail</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">amplified</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Network structure lets small shocks amplify through hubs; linear models understate tails. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Linear versus network model. Linear: Shock proportional, Spread smooth, Tail understated; Network: Shock threshold, Spread chain reaction, Tail amplified. Network structure lets small shocks amplify through hubs; linear models understate tails. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-033-4-title fig-res-033-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-033-4-title">6 conditions for alternative-data research</title>
    <desc id="fig-res-033-4-desc">6 conditions for alternative-data research. Representative coverage; Stable mechanism; Licence compliant; Controllable noise; Known network; Out-of-sample. If one of the 6 conditions fails, new data may be new noise; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check coverage, mechanism, licence and validation</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Representative coverage</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">sample bias</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Stable mechanism</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">generating process</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Licence compliant</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">privacy/terms</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Controllable noise</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">SNR</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Known network</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">nodes/thresholds</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Out-of-sample</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">multiple testing</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, new data may be new noise; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for alternative-data research. Representative coverage; Stable mechanism; Licence compliant; Controllable noise; Known network; Out-of-sample. If one of the 6 conditions fails, new data may be new noise; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Reading checklist

Alternative data also needs an interpretability check: if a variable correlates with the target without a mechanism, it may fail in another city or period. Draw the data-generating process and mark who records it, why, and where it is missing. When coverage and mechanism are unclear, the safest conclusion is that the data cannot support causal inference.

## Further check

Before applying “Alternative Data and Complex Systems: Signal, Noise and Networks”, test the weakest link between “Coverage and generating mechanism” and “Signal-to-noise and nonlinearity”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.

## One last check

Finally, record the data’s collection boundary and refresh lag. A signal that arrives after the decision window has already closed is a historical description, not a forecast.


### Decision sheet: Coverage and generating mechanism, Signal-to-noise and nonlinearity and Networks, thresholds and contagion on one table

This research sheet starts with whether the question can be falsified. For “Alternative Data and Complex Systems: Signal, Noise and Networks”, write “Coverage and generating mechanism”, “Signal-to-noise and nonlinearity” and “Networks, thresholds and contagion” as question, identification strategy and observable result; if the three do not close, do not start collecting data. This is a research article: separate the question, the identification strategy and the reproducible result.

First, the definition and measurement of Coverage and generating mechanism: unit, sample, window, and how missing values are handled. “treating correlation as causation” often turns correlation into causation. Ask whether the indicator can be measured independently, and whether it and Signal-to-noise and nonlinearity sit at the same level.

Next, the scope relationship between Signal-to-noise and nonlinearity and Networks, thresholds and contagion: are they at the same level, in the same unit and at the same point in time? Then ask about the sample, the control group and confounders. Without an identification strategy, a regression coefficient is a description, not a causal effect.

RES-033: Then, the example or reproduction: copy the original values, units, sample and steps into one table, recompute once, then change one parameter. If the result holds only under one coding choice, the measurement is more important than the conclusion; keep the data version, code and filter rules.

RES-033: Finally, the refutation: if Networks, thresholds and contagion disappears under another sample, period or measure, what remains of the mechanism? Write the failure condition into the sheet so readers know where the conclusion can travel.

RES-033: Bring sample selection back. Survivorship bias, missing values, definition changes and multiple comparisons can inflate significance. Write how the data entered, then how the model was chosen, and only then the coefficient and interval.

RES-033: If only one line can survive, keep the reproduction condition for Networks, thresholds and contagion: which data, which steps, which magnitude. Compress the rest, but not this line; it decides whether a reader can independently redo the study.

RES-033: This sheet is not a one-off exercise. Whenever a new number appears, return to the Coverage and generating mechanism or Networks, thresholds and contagion cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

RES-033: When archiving the sheet for “Alternative Data and Complex Systems: Signal, Noise and Networks”, write the Coverage and generating mechanism and Networks, thresholds and contagion headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

RES-033: How to use the source: see the full citation at the end of the article. It supports the method or definition, not your identification or reproduction. Cite author, title, year and access date in full, and do not treat a secondary review as raw data.

## Boundary case: A signal with SNR 1.5 after three network layers: how much remains?

A signal has a mean of 60 and noise standard deviation of 40, for a signal-to-noise ratio of 1.5. If cleaning cuts noise to 30, SNR rises to 2.0. If network propagation amplifies the shock 1.5 times while adding 20 of noise, SNR becomes 90 ÷ 50 = 1.8. If one of three nodes fails, the clustering coefficient falls from 0.6 to 0.4, the shock no longer cascades, but the local signal is also weaker.

The conclusion reverses when feedback and thresholds break linear extrapolation: near a threshold, a small shock can be amplified; in a sparse network, the same shock stays local. The boundary is that alternative data come from a different generating process, not simply “more data”; complex systems require network, threshold and feedback analysis, not only linear regression.

All numbers are teaching assumptions, not a data product.

## Related

- Continue with: Alternative-Data Provenance, Entity Linking and Survivorship Bias (RES-075), Network Spillovers and Systemic Risk Measurement: Connections, Centrality and Contagion (RES-076).
- Relationship to **RES-027 Alternative Data and Complex Systems**:The parent article gives the module's overall frame; this article isolates “representativeness, signal-to-noise and network contagion in new data” and turns it into a worked example and explicit conditions.
- Relationship to **RES-031 Regression and Econometrics: Coefficients, Standard Errors and Causality**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “representativeness, signal-to-noise and network contagion in new data”.
- Relationship to **RES-032 Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “representativeness, signal-to-noise and network contagion in new data”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Signal-noise question: signal mean 60, noise standard deviation 40. What is SNR? What if noise rises to 60?
2. Coverage question: data cover only major cities and correlation falls nationwide. What is the likely cause?
3. Conditions question: list three failure conditions for alternative-data research and explain how each affects the conclusion.
4. Explain the causal chain between “Coverage and generating mechanism” and “Signal-to-noise and nonlinearity” with the article's framework, and name one observable indicator.
5. In "Alternative Data and Complex Systems: Signal, Noise and Networks": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "Alternative Data and Complex Systems: Signal, Noise and Networks": List at least three boundary conditions and say which one is most often ignored.
7. In "Alternative Data and Complex Systems: Signal, Noise and Networks": Construct a counterexample in which the article's conclusion fails; state the conditions it needs.
8. In "Alternative Data and Complex Systems: Signal, Noise and Networks": If you could keep only one check, which would it be, and how does it prevent the worst error?
9. **Counterfactual arithmetic.** Choose one key parameter in "Alternative Data and Complex Systems: Signal, Noise and Networks", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
10. **Three-sentence explanation.** Explain the central conclusion of "Alternative Data and Complex Systems: Signal, Noise and Networks" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Source check (advanced).** In "Alternative Data and Complex Systems: Signal, Noise and Networks", which claim does registered core source [1] ("NIST Research Data Framework (RDaF), NIST SP 1500-18r2") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: Relationship to RES-027 Alternative Data and Complex Systems:The parent article gives the module's overall frame; this article isolates “representativeness, signal-to-noise and network contagion in new data” and turns i…. Using the core concepts of "Alternative Data and Complex Systems: Signal, Noise and Networks", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is National Institute of Standards and Technology, "NIST Research Data Framework (RDaF), NIST SP 1500-18r2" (https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: Relationship to RES-027 Alternative Data and Complex Systems:The parent article gives the module's overall frame; this article isolates “representativeness, signal-to-noise and network contagion in new data” and turns it into a worked exam…. In light of the article's core idea: Alternative data is not “more data” but data from a different generating process: satellite images, card transactions, job postings, shipping and social text.  Also state the boundary or counterexample: Alternative data is not “more data” but data from a different generating process: satellite images, card transactions, job postings, shipping and social text.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-033-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | Used to check the public concept, institutional or historical background for “alternative data and complex systems”; numerical examples are teaching assumptions, not statistics. |
| [2] OECD Publishing, 2015 | Used to check the public concept, institutional or historical background for “alternative data and complex systems”; numerical examples are teaching assumptions, not statistics. |
| [3] Cambridge University Press, 2016 | Used to check the public concept, institutional or historical background for “alternative data and complex systems”; numerical examples are teaching assumptions, not statistics. |
| [4] European Journal for Philosophy of Science 3, 2013 | Used to check the public concept, institutional or historical background for “alternative data and complex systems”; numerical examples are teaching assumptions, not statistics. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Child employment in services (% of economically active children ages 7-14)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Coverage of social safety net programs in poorest quintile (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Coverage of social safety net programs in 2nd quintile (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Coverage of social safety net programs in 3rd quintile (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Coverage of social safety net programs in 4th quintile (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. National Institute of Standards and Technology, *NIST Research Data Framework (RDaF), NIST SP 1500-18r2*, National Institute of Standards and Technology. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html
2. OECD, *Data-Driven Innovation: Big Data for Growth and Well-Being*, OECD Publishing, 2015. https://www.oecd-ilibrary.org/content/dam/oecd/en/publications/reports/2015/10/data-driven-innovation_g1g503d8/9789264229358-en.pdf
3. Albert-László Barabási, *Network Science*, Cambridge University Press, 2016. https://networksciencebook.com/
4. James Ladyman, James Lambert and Karoline Wiesner, *What is a Complex System?*, European Journal for Philosophy of Science 3, 2013. https://doi.org/10.1007/s13194-012-0056-8
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Child employment in services (% of economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.SRV.0714.ZS> (accessed 2026-12-19)
8. World Bank. *Coverage of social safety net programs in poorest quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q1_tot> (accessed 2026-12-19)
9. World Bank. *Coverage of social safety net programs in 2nd quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q2_tot> (accessed 2026-12-19)
10. World Bank. *Coverage of social safety net programs in 3rd quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q3_tot> (accessed 2026-12-19)
11. World Bank. *Coverage of social safety net programs in 4th quintile (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_sa_allsa.cov_q4_tot> (accessed 2026-12-19)
