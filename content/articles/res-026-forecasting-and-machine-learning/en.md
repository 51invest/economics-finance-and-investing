---
lang: en
title: "Forecasting and Machine Learning"
slug: forecasting-and-machine-learning
summary: "The core of forecasting and machine learning is not model complexity but time boundaries, baselines, validation and drift monitoring."
---


> By the end of this article, you can split training, validation, and test sets around the forecast origin, read an MAE decline, and use two gates—were the features available at the time, and did the model beat the baseline out of sample—to check leakage and false gains.

## Problem

**Forecasting and machine learning** address whether, given historical data and a time boundary, a testable prediction can be made about a future variable and when the model will fail. The core is not model complexity but task definition, baselines, validation and drift monitoring[1][3][4][5].

## Inputs

**Inputs** include the target, forecast horizon (one-step or multi-step), timestamps of available information, feature definitions and update frequency, and the evaluation metric (error, directional accuracy or economic value). If inputs contain data only known in the future, the model is leaking[4].

## Assumptions

**Assumptions** include that historical patterns remain usable for a period, the sample is representative, feature-target relationships are stable and error distributions support evaluation. Time series also assume order matters and cannot be randomly shuffled; structural breaks invalidate historical relationships.

**Machine learning** additionally assumes train and test are identically distributed; under drift, performance falls. Interpretability methods—feature importance, partial dependence—also carry assumptions and are not causal evidence[2][4].

## Steps

**Steps** fall into four groups: define the task (target, horizon, metric and time boundary); build a naive baseline (last value or historical mean); validate by time (chronological splits, leakage-safe features, model selection and tuning, holdout evaluation); and monitor drift and error after deployment.

Example: train on 2010–2019, validate on 2020–2021, test on 2022–2024; every feature may use only information available at the forecast point. The baseline is “next month's inflation equals this month's”; any model must beat it first[3][4].

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-res-026-chain-title fig-res-026-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-res-026-chain-title">Forecasting and Machine Learning: three-stage chain</title>
    <desc id="fig-res-026-chain-desc">Define the task: Target, horizon and metric; Validate by time: Separate train, validation, test; Monitor drift: Post-launch error and distribution</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Define the task</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Target, horizon and metric</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Validate by time</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Separate train, validation, test</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Monitor drift</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Post-launch error and distribution</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Forecasting and Machine Learning — Define the task → Validate by time → Monitor drift. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

<figure id="figure-time-split">
  <svg role="img" aria-labelledby="fig-time-split-title-en fig-time-split-desc-en" viewBox="0 0 480 200" width="100%">
    <title id="fig-time-split-title-en">Split training, validation and test by time</title>
    <desc id="fig-time-split-desc-en">A left-to-right time axis with 2010–2019 for training, 2020–2021 for validation and 2022–2024 for testing; block widths are proportional to the 10, 2 and 3 years, in chronological order and never shuffled.</desc>
    <line x1="60" y1="120" x2="440" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <rect x="60" y="70" width="253.3" height="30" rx="4" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="313.3" y="70" width="50.7" height="30" rx="4" fill="var(--gold)" opacity="0.6"></rect>
    <rect x="364" y="70" width="76" height="30" rx="4" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <g fill="var(--text)" font-size="10.5" font-family="inherit">
      <text x="62" y="58">train 2010–2019 (10 yrs)</text>
      <text x="338" y="40" text-anchor="middle">validate</text><text x="338" y="88" text-anchor="middle">2020–21</text>
      <text x="368" y="58">test 2022–2024 (3 yrs)</text>
      <text x="60" y="142">past</text><text x="410" y="142">future</text>
      <text x="60" y="170">Time moves forward: train, validate, test; never shuffle or use post-origin data.</text>
    </g>
  </svg>
  <figcaption>Figure 2: This timeline splits training, validation and testing in chronological order; widths are proportional to the 10, 2 and 3 years (25.33 px per year). Random shuffling leaks future information into training; choose blocks around the forecast origin and cross-validate inside the training block. The years are teaching assumptions.</figcaption>
</figure>

A teaching example: realised inflation in the test period is 2.0%, 2.2% and 2.1%. The naive last-value baseline predicts 1.9%, 2.0% and 2.2%, for MAE=(0.1+0.2+0.1)/3≈0.133 percentage points. A model predicts 2.0%, 2.1% and 2.0%, for MAE=(0+0.1+0.1)/3≈0.067 percentage points, roughly halving the error. If the model only cuts MAE to 0.12 percentage points while raising tail risk, maintenance cost or reducing interpretability, it is not worth replacing the baseline. The numbers are teaching assumptions, not any country’s inflation.

## Figures in plain language

The first two figures cover the workflow and the time split; the next two put the test-set error reduction on a number line and use a decision tree to check whether the gain comes from future information or overfitting.

<figure>
  <svg role="img" aria-labelledby="fig-mae-bars-title-en fig-mae-bars-desc-en" viewBox="0 0 440 240" width="100%">
    <title id="fig-mae-bars-title-en">Test-set MAE: baseline 0.133, model 0.067</title>
    <desc id="fig-mae-bars-desc-en">On the 2022–2024 test set, baseline MAE is about 0.133 and model MAE about 0.067, a fall of about 0.066, or about 49.6% relative to the baseline. This is a point estimate without a confidence interval; it does not prove the model is stable in other periods or samples.</desc>
    <text x="20" y="24" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Test MAE falls from 0.133 to 0.067, about −49.6%</text>
    <line x1="70" y1="180" x2="400" y2="180" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="110" y="80" width="80" height="100" fill="var(--muted)" opacity="0.5"/>
    <rect x="250" y="129.6" width="80" height="50.4" fill="var(--accent)" opacity="0.75"/>
    <g font-family="inherit" font-size="10" text-anchor="middle">
      <text x="150" y="70" fill="var(--text)">Baseline 0.133</text><text x="290" y="120" fill="var(--text)">Model 0.067</text>
      <text x="150" y="200" fill="var(--muted)">Historical mean / simple rule</text><text x="290" y="200" fill="var(--muted)">Features and model</text>
      <text x="220" y="222" fill="var(--gold)">Fall of about 0.066 (about −49.6% vs baseline)</text>
    </g>
    <text x="20" y="238" font-size="8.5" fill="var(--muted)" font-family="inherit" text-anchor="start">Unit: mean absolute error in the target's unit; 2022–2024 test set; 0.133 and 0.067 are teaching examples.</text>
  </svg>
  <figcaption>Figure 3: On the 2022–2024 test set, baseline MAE is about 0.133 and model MAE about 0.067, a fall of about 0.066, or about −49.6% relative to the baseline. This is a point estimate without a confidence interval and does not prove stability in other periods or samples. Unit: the target's unit; figures are teaching examples.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-leakage-tree-title-en fig-leakage-tree-desc-en" viewBox="0 0 340 354" width="100%">
    <title id="fig-leakage-tree-title-en">From the forecast origin: leakage, baseline, and deployment</title>
    <desc id="fig-leakage-tree-desc-en">First ask whether every feature was available at the forecast origin; if not, it is leakage and must be removed or replaced with the version available then. If yes, ask whether the model really beat the baseline out of sample; if not, do not deploy. If yes, still monitor drift and retrain. The time split and out-of-sample comparison are two different gates.</desc>
    <text x="16" y="22" font-size="10.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Two gates: no leakage, then real value</text>
    <g font-family="inherit">
      <rect x="14" y="36" width="312" height="72" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="26" y="52" font-size="8.2" fill="var(--muted)" text-anchor="start">Gate 1</text>
      <text x="26" y="70" font-size="9" font-weight="650" fill="var(--text)" text-anchor="start">Was every feature available at the forecast origin?</text>
      <text x="26" y="86" font-size="8.3" fill="var(--text)" text-anchor="start">No → leakage: remove or use the then-available version</text>
      <text x="26" y="100" font-size="8.2" fill="var(--muted)" text-anchor="start">not “available later”</text>
    </g>
    <text x="170" y="122" font-size="8.4" fill="var(--muted)" font-family="inherit" text-anchor="middle">Yes ↓</text>
    <g font-family="inherit">
      <rect x="14" y="126" width="312" height="76" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="26" y="142" font-size="8.2" fill="var(--muted)" text-anchor="start">Gate 2</text>
      <text x="26" y="160" font-size="9" font-weight="650" fill="var(--text)" text-anchor="start">Did it really beat the baseline out of sample?</text>
      <text x="26" y="176" font-size="8.3" fill="var(--text)" text-anchor="start">No → do not deploy: return to baseline or reframe</text>
      <text x="26" y="190" font-size="8.2" fill="var(--muted)" text-anchor="start">same test period, same metric</text>
    </g>
    <text x="170" y="212" font-size="8.4" fill="var(--muted)" font-family="inherit" text-anchor="middle">Yes ↓</text>
    <g font-family="inherit">
      <rect x="14" y="216" width="312" height="58" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
      <text x="26" y="238" font-size="9" font-weight="650" fill="var(--text)" text-anchor="start">May deploy, but monitor drift</text>
      <text x="26" y="254" font-size="8.3" fill="var(--text)" text-anchor="start">retrain and record failure conditions</text>
      <text x="26" y="267" font-size="8.1" fill="var(--muted)" text-anchor="start">both gates passed is still one test-period result</text>
    </g>
    <line x1="16" y1="292" x2="324" y2="292" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="306" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Time split stops peeking; out-of-sample beats prove use.</text>
    <text x="16" y="320" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Drift, sample selection and costs can still fail.</text>
    <text x="16" y="334" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">A check process, not model selection or advice.</text>
  </svg>
  <figcaption>Figure 4: First ask whether every feature was available at the forecast origin; if not, it is leakage and must be removed or replaced with the then-available version. If yes, ask whether the model really beat the baseline out of sample; if not, do not deploy. If yes, still monitor drift and retrain. The time split answers “did it peek at the future”; beating the baseline answers “is it useful.” The two gates cannot replace each other. A check process, not model selection or investment advice.</figcaption>
</figure>

## Interpreting results

**Interpreting results** should report out-of-sample error, its time distribution and directional accuracy, separating statistical significance from economic usefulness. Good test performance does not mean live or policy usefulness; trading costs, decision delays and threshold choices change outcomes[2][3].

## Failure conditions

**Failure conditions** include data leakage (future information in features); random splits of time series; overfitting; repeated use of the test set for tuning; distribution drift and structural breaks; metrics inconsistent with the decision objective. Failure is often a task-definition and validation problem, not an algorithm problem[4][5].

## Reproduction

**Reproduction** requires pinned data versions, feature code, random seeds and hyperparameters; saved train/validation/test splits; baseline comparisons and sensitivity. External validation—different periods or regions—exposes drift better than cross-validation within one sample[1][2][3][5].

<!-- kp-supplement:start -->
## Knowledge-point review

### prediction tasks

**Definition**: A prediction task defines the target, horizon, loss function and acceptable errors, including regression, classification, ranking and probabilistic forecasting.

**Mechanism**: The target drives features, validation and evaluation; regression predicts continuous values, classification categories, probabilistic forecasts distributions, and loss shapes optimisation.

**Example**: For example, predicting next-month return is regression, default is classification, and default probability is probabilistic.

**Boundary**: A task is not model choice; target leakage, horizon and loss mismatch optimise the wrong thing, high accuracy may not be economically useful, and targets must fit decisions.

### baselines

**Definition**: A baseline is a simple, transparent, reproducible reference forecast such as historical mean, naive extrapolation, random guess or linear model.

**Mechanism**: Baselines show whether complex models truly improve; high accuracy without one may reflect an easy task or leakage.

**Example**: For example, predicting tomorrow's price uses today's price as a baseline, and a complex model must beat it clearly.

**Boundary**: Baselines are not a formality; weak baselines overstate models, strong ones hide feasible gains, baselines need the same data and metrics, and time-series baselines are essential.

### training, validation and test sets

**Definition**: Training fits the model, validation tunes and selects, and test evaluates once; time series must split by time.

**Mechanism**: Separation prevents overfitting; cross-validation uses more data, but time series cannot be shuffled randomly or future information leaks.

**Example**: For example, train on 2010-2018, validate 2019 and test 2020-2022 to avoid future information.

**Boundary**: Splitting is not mechanical; time leakage, overlapping samples and repeated testing invalidate the test set, repeated validation overfits, and drift makes historical tests unrepresentative.

### features

**Definition**: Features are model inputs or transformations such as returns, valuations, macro indicators, text and interactions.

**Mechanism**: Feature engineering turns raw data into learnable signals; scaling, encoding, missing handling and selection matter, and features must be available at forecast time.

**Example**: For example, P/E, momentum and volatility are standardised and imputed as stock-selection features.

**Boundary**: More features are not better; leakage, collinearity, noise and curse of dimensionality reduce generalisation, importance can be unstable, and domain knowledge beats automatic generation.

### interpretability

**Definition**: Interpretability explains why a model makes a prediction through feature importance, partial dependence, SHAP, rules and surrogates.

**Mechanism**: Global explanations show overall patterns, local ones single predictions; explanations should be stable, verifiable and consistent with domain mechanisms.

**Example**: For example, SHAP shows a default prediction driven mainly by leverage and past delinquencies.

**Boundary**: Interpretability is not causation; importance reflects correlation and scaling, surrogates can distort, explanations can rationalise, and interactions are hard to fully represent.

### drift and evaluation

**Definition**: Drift is change in data distribution, relationships or targets over time, and evaluation uses accuracy, recall, calibration and economic value.

**Mechanism**: Data, concept and label drift change performance; monitoring, retraining and recalibration sustain it.

**Example**: For example, a rate regime shift breaks historical default models, requiring recalibration and new features.

**Boundary**: Evaluation is not one accuracy score; imbalance, asymmetric costs and time change distort metrics, drift detection lags, and retraining can add instability.
### Data and institutional check: forecasting

Before using "forecasting" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns machine learning.

Third, the institutional boundary. out-of-sample testing is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: forecasting

Learning "forecasting" should not stop at a definition. The real exercise is to separate it from "machine learning": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "out-of-sample testing" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of forecasting still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind machine learning reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "forecasting" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "machine learning" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: prediction tasks, baselines, training, validation and test sets

| Check | Question | Failure signal |
| --- | --- | --- |
| prediction tasks | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| baselines | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| training, validation and test sets | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (RES-M09)

This module registers 6 knowledge points: prediction tasks; baselines; training, validation and test sets; features; interpretability; drift and evaluation. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- prediction tasks (linked articles: RES-026, RES-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- baselines (linked articles: RES-026, RES-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- training, validation and test sets (linked articles: RES-026, RES-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- features (linked articles: RES-026, RES-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- interpretability (linked articles: RES-026, RES-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- drift and evaluation (linked articles: RES-026, RES-032): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Feature Leakage and Cross-Validation: Common Pitfalls in Time-Series Machine Learning (RES-070).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| RES-017 | Leads, Lags and Forecasting | Prerequisite |
| RES-013 | Introduction to Linear Regression | Recommended |
| RES-020 | Backtesting and Look-Ahead Bias | Recommended |
| RES-022 | Out-of-Sample Testing and Overfitting | Recommended |
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: explain why time series cannot be split randomly into train and test.
2. Calculation: state a naive baseline and explain why it must precede a complex model.
3. Conditions: give one data-leakage example and how to avoid it.
4. **Source check (advanced).** In "Forecasting and Machine Learning", which claim does registered core source [1] ("Introductory Statistics 2e, 12.5 Prediction") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: | RES-017 | Leads, Lags and Forecasting | Prerequisite |. Using the core concepts of "Forecasting and Machine Learning", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Forecasting and Machine Learning", what is the definition of the knowledge point "prediction tasks", and what mechanism does it describe?
7. **Boundary check.** How does "Forecasting and Machine Learning" describe the boundary of the knowledge point "prediction tasks"? Give one example or counterexample from the article.
8. **Key-point check.** In "Forecasting and Machine Learning", what is the definition of the knowledge point "baselines", and what mechanism does it describe?
9. **Boundary check.** How does "Forecasting and Machine Learning" describe the boundary of the knowledge point "baselines"? Give one example or counterexample from the article.
10. **Key-point check.** In "Forecasting and Machine Learning", what is the definition of the knowledge point "training, validation and test sets", and what mechanism does it describe?
11. **Boundary check.** How does "Forecasting and Machine Learning" describe the boundary of the knowledge point "training, validation and test sets"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** Adjacent observations in a time series are dependent and future values depend on the past; random splitting lets the model see information from before or after the test period and overstates performance. Use chronological blocks and a buffer.

**2.** The baseline can be “next month equals this month” or a historical mean; it is the minimum reference and shows whether the model learned signal. A complex model that cannot beat it is not useful.

**3.** An example is using revised GDP for the current month to predict the current market reaction when the revision was unavailable at the forecast origin. Avoid it with point-in-time snapshots, availability timestamps on every feature, and a timestamp audit in the pipeline.

**4.** Reference answer: source [1] is OpenStax, Rice University, "Introductory Statistics 2e, 12.5 Prediction" (https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: | RES-017 | Leads, Lags and Forecasting | Prerequisite |. In light of the article's core idea: Example: For example, predicting next-month return is regression, default is classification, and default probability is probabilistic. Also state the boundary or counterexample: Example: For example, predicting next-month return is regression, default is classification, and default probability is probabilistic. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: A prediction task defines the target, horizon, loss function and acceptable errors, including regression, classification, ranking and probabilistic forecasting. Mechanism: The target drives features, validation and evaluation; regression predicts continuous values, classification categories, probabilistic forecasts distributions, and loss shapes optimisation.

**7.** Reference answer — Boundary: A task is not model choice; target leakage, horizon and loss mismatch optimise the wrong thing, high accuracy may not be economically useful, and targets must fit decisions. Example: For example, predicting next-month return is regression, default is classification, and default probability is probabilistic.

**8.** Reference answer — Definition: A baseline is a simple, transparent, reproducible reference forecast such as historical mean, naive extrapolation, random guess or linear model. Mechanism: Baselines show whether complex models truly improve; high accuracy without one may reflect an easy task or leakage.

**9.** Reference answer — Boundary: Baselines are not a formality; weak baselines overstate models, strong ones hide feasible gains, baselines need the same data and metrics, and time-series baselines are essential. Example: For example, predicting tomorrow's price uses today's price as a baseline, and a complex model must beat it clearly.

**10.** Reference answer — Definition: Training fits the model, validation tunes and selects, and test evaluates once; time series must split by time. Mechanism: Separation prevents overfitting; cross-validation uses more data, but time series cannot be shuffled randomly or future information leaks.

**11.** Reference answer — Boundary: Splitting is not mechanical; time leakage, overlapping samples and repeated testing invalidate the test set, repeated validation overfits, and drift makes historical tests unrepresentative. Example: For example, train on 2010-2018, validate 2019 and test 2020-2022 to avoid future information.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-026-01"></div>

<div data-photo="PH-RES-026-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax, Rice University | The section explains prediction from a regression equation, prediction intervals and extrapolation risk; predictions depend on the model and sample range, and extrapolation beyond the sample is unreliable. The article uses it to support forecasting tasks and error interpretation. |
| [2] Frontiers in Big Data 5, 979465 | The article recommends validating supervised-learning results with separate training/validation/test sets, avoiding data leakage, reporting cross-validation and confidence intervals, comparing baselines and not reusing the test set for tuning; it stresses reproducibility and external validation. The article uses it to support validation design and overfitting control. |
| [3] OTexts, 2021 | The book covers time-series exploration, benchmark methods, training/test splits, time-series cross-validation, forecast accuracy and residual diagnostics; it stresses that the test set must not be used for model development and that naive benchmarks come first. The article uses it to support time splits, baselines and forecast evaluation. |
| [4] scikit-learn documentation | The documentation explains data leakage (preprocessing before splitting, using future information in features), random splits of time series, repeated test-set tuning, imbalanced samples and metric choice, with pipeline and time-series split guidance. The article uses it to support leakage prevention and validation design. |
| [5] Google Research, 2014 | The paper identifies hidden dependencies, data dependencies, feedback loops, unstable inputs and a changing external world in ML systems; after deployment, models need monitoring, testing and ownership, and performance falls as distributions drift. The article uses it to support drift monitoring and post-deployment validation. |
| [6] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank World Development Indicators series “Adolescent fertility rate (births per 1,000 women ages 15-19)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in highest level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CP, Mathematics, minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Albania, grade 9, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Côte d'Ivoire, lower secondary (BEPC), mean score of all subjects” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. OpenStax. *Introductory Statistics 2e, 12.5 Prediction*. OpenStax, Rice University. https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction (accessed 2026-10-30)
2. Davide Chicco; Giuseppe Jurman. *The ABC recommendations for validation of supervised machine learning results in biomedical sciences*. Frontiers in Big Data, 5, 979465. https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full (accessed 2026-10-30)
3. Rob J. Hyndman and George Athanasopoulos. *Forecasting: Principles and Practice*, 3rd edition. OTexts, 2021. https://otexts.com/fpp3/ (accessed 2026-11-21)
4. scikit-learn developers. *Common pitfalls and recommended practices*. scikit-learn documentation. https://scikit-learn.org/stable/common_pitfalls.html (accessed 2026-11-21)
5. D. Sculley et al. *Machine Learning: The High-Interest Credit Card of Technical Debt*. Google Research, 2014. https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/ (accessed 2026-11-21)
6. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
7. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
8. World Bank. *Adolescent fertility rate (births per 1,000 women ages 15-19) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SP.ADO.TFRT> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in highest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_GEO.LEAR.TEST.9.MAT.HIGHEST> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_NER.LEAR.TEST.CP.MATH.MIN> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Albania, grade 9, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_ALB.LEAR.TEST.9.MAT.MEAN> (accessed 2026-12-19)
12. World Bank. *National assessment for learning outcomes in Côte d'Ivoire, lower secondary (BEPC), mean score of all subjects — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_CIV.LEAR.TEST.SEC.ALL.MEAN> (accessed 2026-12-19)
