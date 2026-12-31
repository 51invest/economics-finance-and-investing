---
lang: en
title: Causality and Identification
slug: causality-and-identification
summary: >-
  Causal identification is not a significant regression; it maps observed data
  to a counterfactual through design or assumptions. Random experiments provide
  a benchmark, while observational methods each carry their own conditions.
---


## Research question

A hypothetical 12-month experiment with 100 teams: 50 randomly assigned to a research checklist, 50 working as usual. Does the checklist raise monthly excess return? Why does randomization support causation, and why is a comparison by adoption insufficient? Numbers are hypothetical.

## Data

| Item | Value |
| --- | ---: |
| Teams | 100 (50/50) |
| Unit of analysis | team-months: 100 × 12 = 1,200 observations |
| Clustering level | team (100 clusters) |
| Treatment mean | 1.30% per month |
| Control mean | 0.80% per month |
| Difference (ITT) | 0.50 percentage points |
| Conventional SE | 0.20 |
| Cluster-robust SE | 0.28 |
| Treatment teams not using checklist | 8 / 50 |
| Control teams adopting | 5 / 50 |
| Adopter mean | 1.26% per month (47 teams) |
| Non-adopter mean | 0.86% per month (53 teams) |
| Observational (adopters - non-adopters) | 0.40 → adjusted 0.10 (SE 0.25) |

Data are hypothetical; the outcome is monthly excess return in percentage points. The figures fit together: adopters are the 42 treated teams that used the checklist plus the 5 control teams that adopted it, i.e. 47 teams, against 53 non-adopters. With adopter and non-adopter means of 1.262% and 0.862% (shown rounded in the table), the weighted overall mean is `(47×1.262 + 53×0.862)/100 = 1.05%`, the same as the `(50×1.30 + 50×0.80)/100 = 1.05%` implied by the two arms. The unit of analysis is the team-month, and the 12 months within a team are correlated, so the estimates are clustered by team rather than treated as 1,200 independent observations.

## Method and assumptions

Each team has two potential outcomes: Y(1) with the checklist and Y(0) without it. Only one of Y(1) and Y(0) is observed—the fundamental problem. Random assignment makes treatment independent of potential outcomes, so the mean difference identifies the average treatment effect (ATE). Assumptions: random assignment, no interference (SUTVA) and no differential attrition. With noncompliance, ITT identifies the effect of assignment; LATE also requires monotonicity and exclusion. Grouping by adoption creates selection bias; adjustment identifies only a conditional association without ignorability. Experiments change factors and observe responses to study cause and effect (NIST 5.1.1); randomization determines run order (NIST 5.3.3.1) and balances potential differences (OpenStax 1.4).

## Results

ITT = 1.30 - 0.80 = 0.50 percentage points. Treating the 1,200 team-month observations as independent gives SE 0.20, t = 2.50 (df = 1,198), p ≈ 0.012 and a 95% interval of 0.11 to 0.89. Clustering by team (100 clusters, df = 99) gives SE 0.28, t = 1.79, p ≈ 0.08 and an interval of -0.06 to 1.06. The point estimate is unchanged, but outcomes in different months of the same team are correlated, so the independent-observation assumption understates the uncertainty and the conventional significance is not robust.

<figure>
  <svg role="img" aria-labelledby="fig-causal-title fig-causal-desc" viewBox="0 0 440 230" width="100%">
    <title id="fig-causal-title">Three estimates with 95% intervals</title>
    <desc id="fig-causal-desc">Horizontal interval plot. ITT with conventional SE: estimate 0.50, interval 0.11 to 0.89. ITT with cluster-robust SE: estimate 0.50, interval minus 0.06 to 1.06. Observational estimate after adjustment: 0.10, interval minus 0.39 to 0.59. A vertical dashed line marks a zero effect.</desc>
    <line x1="240" y1="40" x2="240" y2="188" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="150" y1="195" x2="420" y2="195" stroke="var(--border)" stroke-width="2"></line>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="255" y1="60" x2="365" y2="60"></line>
      <line x1="255" y1="54" x2="255" y2="66"></line>
      <line x1="365" y1="54" x2="365" y2="66"></line>
      <line x1="232" y1="110" x2="388" y2="110"></line>
      <line x1="232" y1="104" x2="232" y2="116"></line>
      <line x1="388" y1="104" x2="388" y2="116"></line>
      <line x1="185" y1="160" x2="323" y2="160" opacity="0.7"></line>
      <line x1="185" y1="154" x2="185" y2="166" opacity="0.7"></line>
      <line x1="323" y1="154" x2="323" y2="166" opacity="0.7"></line>
    </g>
    <g fill="var(--gold)">
      <circle cx="310" cy="60" r="5"></circle>
      <circle cx="310" cy="110" r="5"></circle>
      <circle cx="254" cy="160" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="8" y="64">ITT, conventional SE</text>
      <text x="8" y="114">ITT, cluster SE</text>
      <text x="8" y="164">Adjusted observational</text>
      <text x="184" y="215">-0.4</text>
      <text x="236" y="215">0</text>
      <text x="296" y="215">0.4</text>
      <text x="352" y="215">0.8</text>
      <text x="408" y="215">1.2</text>
      <text x="205" y="226">Monthly excess return (pp)</text>
    </g>
  </svg>
  <figcaption>Figure 1： the three estimates and their 95% intervals, in monthly excess return percentage points, for the hypothetical sample of 100 teams over 12 months. The two ITT rows share a point estimate and differ only in how the standard error is computed; the observational estimate is a different quantity. The dashed line marks zero, and the figure does not represent a real experiment.</figcaption>
</figure>

Noncompliance: 8/50 treatment teams did not use the checklist; 5/50 control teams adopted it; the compliance difference is 0.84 - 0.10 = 0.74, so LATE ≈ 0.50 / 0.74 = 0.68 percentage points, under monotonicity and exclusion.

Observational comparison: adopters 1.26%, non-adopters 0.86%, naive difference 0.40; that difference mixes in the selection of who was willing to adopt the checklist and is not the same quantity as the ITT of 0.50. After adjustment it is 0.10 (SE 0.25, interval -0.39 to 0.59). Selection bias can be large and adjustment is not causation.

## Robustness

The figures below are also hypothetical; they show which checks to run and cannot be derived from the setting above.

- Baseline balance: standardized differences in size and past returns are below 0.1; a single randomization need not deliver exact balance.
- Cluster SE of 0.28 across 100 team clusters; treating team-months as independent overstates precision.
- Attrition: 6 treatment and 3 control teams are missing during the window; the available-case ITT is 0.46 (SE 0.22); outcome-related attrition still biases.
- Placebo: the pre-period 12-month return difference is 0.05 (SE 0.18), near zero.
- A Sharpe-ratio outcome has the same direction; external validity is limited to one institution and a 12-month window.

## Limitations

Randomized experiments face small samples, within-team correlation, incomplete compliance, attrition, Hawthorne effects and external validity. Difference-in-differences, instrumental variables and regression discontinuity have their own assumptions and identification is not automatic: difference-in-differences needs the two groups to have moved alike before treatment in the absence of it, so any concurrent change at the treatment date contaminates the difference; an instrument must correlate with the treatment and affect the outcome only through it, and a weak instrument or a breach of the exclusion restriction invalidates the estimate; regression discontinuity identifies only a local effect at the threshold, and it fails if units can manipulate the assignment variable so that the two sides are not comparable. These three summaries are this article's own methodological statement; the three registered sources do not cover them. Significance is not causation; causal claims rest on design assumptions, not p-values. The charts and data snapshots on this site show co-movement and correlation: they are associational evidence and do not by themselves constitute causal evidence. Numbers are hypothetical and cannot be used as strategy advice.

## Reproduction

1. Define treatment, control, outcome and time window.
2. Check randomization balance and compliance rates.
3. Compute ITT with standard errors clustered by the assignment unit.
4. Report noncompliance and attrition; compute LATE where needed and state its assumptions.
5. Run placebo and subsample checks.
6. Distinguish ITT, LATE and the observational association.

```text
ITT = mean(Y | assigned=1) - mean(Y | assigned=0)
LATE = ITT / (compliance_treated - compliance_control)
```

## Strength of conclusions

Random assignment supports a causal reading of the 0.50 point ITT, but the clustered interval crosses zero; LATE ≈ 0.68 depends on compliance assumptions. The observational 0.40 falls to 0.10 after adjustment, showing large selection bias. This is ITT evidence for a finite population and a single window, not a universal law.

<figure>
  <svg role="img" aria-labelledby="res-015-en-fig5-title res-015-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-015-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="res-015-en-fig5-desc">Four teaching scenarios for causality: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">One model, four assumptions</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Base</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Haircut +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Cost +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">Lag +2q</text>
  </svg>
  <figcaption>Figure 2： Sensitivity to parameter changes。 Four scenarios share one teaching model; bar heights show direction and scale, not statistical estimates.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-015-en-fig6-title res-015-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-015-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="res-015-en-fig6-desc">Four boundary conditions: Write correlation as causation: No matter how many…; Ignoring SUTVA: When one person's treatment affect…; Replace "important" with "significant": even small…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">Boundaries before conclusions</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">Mostly holds</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Extend, record version</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">One key gap</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Downgrade to scenario</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Definitions differ</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Recalculate first</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">Mechanism reverses</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">Conclusion unusable</div></foreignObject>
  </svg>
  <figcaption>Figure 3： Usability matrix for the conclusion。 The matrix is a decision tool, not a probability estimate; any cell in the right or bottom row sends you back to the data check.</figcaption>
</figure>

## Put the model into real judgment

Turn "RES-015" into a judgment table, first fix the subject, period, unit and control group, and then list the intermediate quantities in separate columns. Don’t just keep the final value; the multiplier, discount rate and timing of each step must be traceable back to the source [5][6].

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "causality", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

For replication, give one person the raw numbers and assumptions and ask them to reach the same order of magnitude. If they cannot, the article is missing a step, not the reader.

<!-- flagship-topup-2026-11-25 -->
## Timeline and actors: a traceable chain

<!-- flagship-topup-2026-11-25 -->
## Orders of magnitude: rule out arithmetic error first

Before the mechanism, run three checks. First, convert ratios into absolute amounts: 5% of 1,000 and 5% of a trillion are different objects. Second, convert annualised figures into period values: multiplying a quarterly number by four amplifies seasonality and one-offs. Third, convert nominal into real: high inflation can hide a real contraction behind nominal growth.

None of these needs a complex model, only paper and a calculator. They block the common failure of a plausible story with a wrong order of magnitude. Teaching numbers in the article are labelled assumptions; formal citation follows the date, unit and footnote of the source.

<!-- flagship-topup-2026-11-25 -->
## Compress the conclusion into three lines

Line one is the conclusion: one sentence with the entity, direction and condition. Line two is the condition: which assumption must hold. Line three is the counterevidence: what data would make you abandon it.

If the three lines cannot be written, the article is still wrapped in background, significance and implications rather than a testable judgement. Hand it to a reader who disagrees and ask them to attack only lines two and three; that is more useful than asking them to repeat the whole text.

This is the house style: checkable facts first, conditional judgement second, and the unknown left on the table rather than covered by a longer explanation.

<!-- flagship-topup-2026-11-25 -->
## Counterfactual ledger: write at least two alternatives

A counterfactual is not "the world would be better without this event". It is a computable alternative path. First, time: if the shock had arrived two quarters later, would the balance sheet have repaired itself? Second, scale: if the haircut had been half as large, would the institution still have sold assets? Third, institutions: if deposit insurance had covered all liabilities, would the run have been slower?

Each alternative needs its key parameters, not only its conclusion. Parameters can come from the source, a historical range or a clearly labelled teaching assumption; the three must not be mixed. Put the alternative and the actual path side by side and the reader can see which difference actually changed the outcome.

Ask finally whether the counterfactual is observable. An unobservable counterfactual is a thought experiment, not a benchmark for policy evaluation.

<!-- flagship-topup-2026-11-25 -->
## Institutional timing: when a rule changes the incentive

The same number implies a different incentive under a different rule. Deposit-insurance limits, capital definitions, pension discount rates and futures margin rules all change the optimal action under stress. Before comparing two countries or two periods, build a rule-timing table: when the rule took effect, whom it covered, who enforced it and what followed a breach.

The table also explains why the same policy has different effects in different places. People are not different; constraints are. Write the constraint, then test with data whether behaviour changed, instead of relabelling an institutional difference as a cultural one.

The article covers one institutional side. Mark the uncovered part as "to check" rather than pretending completeness.

<!-- flagship-topup-2026-11-25 -->
## Reader replication: three independent recalculations

First, recompute the core ratio: turn percentages back into absolute amounts and check the denominator. Second, recompute the time window: annual to quarterly, nominal to real, and see whether the direction survives. Third, recompute the source: take another publisher's version of the same indicator and record the difference and its reason.

The three do not require agreeing with the conclusion, only a comparable order of magnitude. If all three agree, the arithmetic is at least sound; if one differs, the problem may be definition, sample or timing rather than opinion.

Write the three results into a three-line table: indicator, source, difference. It is the minimum replication record and the starting point for the next update.

## Related

- Continue with: Identification strategy comparison: DID, IV and breakpoints (RES-040), Control Variables and Confounding: Advanced Topic on "Causal Diagrams" and "Confounding" (RES-055), External Validity and Transportability: From Experimental Samples to Target Populations (RES-057).
- Required prerequisite: Control Variables and Confounding (RES-014).
- Related reading: Introduction to Linear Regression (RES-013), Control Variables and Confounding (RES-014), Trends, Nonstationarity and Spurious Regression (RES-016).

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Causality and Identification: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Causality and Identification — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Causality and Identification: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Causal identifica</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">tion is not a…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Causal identific</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ation is not a</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">significant</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">regression; it</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">maps observed…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: 1.</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: 1.</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| Item | Value |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| Item | Value</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | --- | ---:</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | Teams | 100</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">(50/50) | |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Unit of analysis…</text>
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
  <figcaption>Figure 4： Causality and Identification — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Causality and Identification: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Causality and Identification: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Randomized experiments face</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">small samples, within-team</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">correlation, incomplete</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">compliance, attrition…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical 12-month</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">experiment with 100 teams:</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">50 randomly assigned to a</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">research checklist, 50…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 5： Causality and Identification — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Causality and Identification: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Causality and Identification: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Causal identification</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> is not a significant…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Randomized experiment</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">s face small…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical 12-month</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">experiment with 100 teams: 50…</text>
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
  <figcaption>Figure 6： Causality and Identification — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. Why does random assignment support causal identification?
2. What is the difference between ITT and LATE?
3. What does a larger cluster-robust SE imply?
4. **Convention stress test.** Replace "causality" with another source's definition, list two differences and say whether the conclusion still holds.
5. **Counterfactual.** If identification moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
6. In "Causality and Identification": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
7. In "Causality and Identification": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
8. **Source check (advanced).** In "Causality and Identification", which claim does registered core source [1] ("e-Handbook of Statistical Methods, 5.1.1 What is experimental design?") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Control Variables and Confounding (RES-014). Using the core concepts of "Causality and Identification", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Causality and Identification" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Causality and Identification": Three estimates with 95% intervals. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** Random assignment makes treatment independent of potential outcomes, so group differences cannot reflect pre-treatment selection.

**2.** ITT is the assignment effect and includes noncompliance; LATE is the complier effect and requires monotonicity and exclusion.

**3.** Outcomes are correlated within teams; ignoring this understates the SE and overstates significance.

**8.** Reference answer: source [1] is National Institute of Standards and Technology, "e-Handbook of Statistical Methods, 5.1.1 What is experimental design?" (https://www.itl.nist.gov/div898/handbook/pri/section1/pri11.htm, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Required prerequisite: Control Variables and Confounding (RES-014). In light of the article's core idea: Causal identification is not a significant regression; it maps observed data to a counterfactual through design or assumptions.  Also state the boundary or counterexample: Causal identification is not a significant regression; it maps observed data to a counterfactual through design or assumptions.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Causal identification is not a significant regression; it maps observed data to a counterfactual through design or assumptions. 

**11.** Reference answer — Figure 1, "Three estimates with 95% intervals". Caption: Figure 1： the three estimates and their 95% intervals, in monthly excess return percentage points, for the hypothetical sample of 100 teams over 12 months. The two ITT rows share a point estimate and differ only in how the standard error is computed; the observational estimate is a different quantity. The dashed line marks zero, and the figure does not represent a real experiment.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-015-01"></div>

<div data-photo="PH-RES-015-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] National Institute of Standards and Technology | Experiments study factor effects by changing process factors and observing responses, with the goal of establishing cause-and-effect relationships; models can include main effects and interactions. |
| [2] National Institute of Standards and Technology | In a completely randomized design the run sequence is determined randomly; balance requires the same number of replications at each factor level to maximize sensitivity. |
| [3] OpenStax | Random assignment spreads potential differences roughly equally across groups; a control group and placebo help isolate a treatment effect; an experiment can support a cause-and-effect conclusion. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST Physical Measurement Laboratory | Background check for "causality"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] Office for National Statistics (UK) | Background check for "causality"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Moldova, grade 4, mean competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CP, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes (SNERS) in Senegal, CE2, Mathematics, minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Zambia, grade 5, Reading (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “5.1.1 What is experimental design?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pri/section1/pri11.htm> (accessed 2026-10-30)
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “5.3.3.1 Completely randomized designs.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pri/section3/pri331.htm> (accessed 2026-10-30)
3. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.4 Experimental Design and Ethics.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-4-experimental-design-and-ethics> (accessed 2026-10-30)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. <https://www.nist.gov/pml/owm/metric-si/si-units> (accessed 2026-11-25)
6. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed 2026-11-25)
7. World Bank. *National assessment for learning outcomes in Moldova, grade 4, mean competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_MDA.LEAR.TEST.4.MEAN> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Niger, CP, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_NER.LEAR.TEST.CP.FR.MEAN> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes (SNERS) in Senegal, CE2, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_SEN.LEAR.TEST.CE2.MATH.MIN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Zambia, grade 5, Reading (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_ZMB.LEAR.TEST.5.READ> (accessed 2026-12-19)
