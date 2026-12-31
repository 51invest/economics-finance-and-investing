---
lang: en
title: 'Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines'
slug: forecasting-and-machine-learning-out-of-sample-overfitting
summary: >-
  A forecasting model is judged out of sample, not on the training set.
  Baselines, rolling windows, overfitting and multiple comparisons determine
  whether it is useful; if a complex model loses to a simple baseline,
  complexity is a cost rather than an advantage.
---

## Research question

If a forecasting model fits the training set well, does it predict the future? Usually not. This article discusses three tests: whether out-of-sample error beats a baseline, whether the model overfits, and whether comparisons are corrected for multiple testing[1].

## Data

Time-series or panel data, forecast target, feature set, train/validation/test split, rolling-window length and missing-value treatment. Time series must not be randomly shuffled, or future information leaks into training; cross-sectional data must also prevent the same entity crossing splits[2].

## Method

Forecast error is often measured by RMSE:

$$
RMSE = \sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}
$$

A baseline can be the naive forecast (last value, mean or random walk). A complex model is valuable only if out-of-sample RMSE is consistently below the baseline. Training fits, validation tunes, test reports; the three must not be mixed[3][4].

## Results

Suppose baseline RMSE is 10, the complex model has training RMSE 6 and test RMSE 12. Training looks better but out-of-sample is worse, indicating overfitting. If test RMSE is 8, the improvement is 20% versus baseline, but check stability across windows and multiple-testing correction.

## Robustness

Change rolling windows, forecast horizons, feature sets and random seeds; check whether the RMSE ranking is stable. A model that wins only in one window may be data mining. Report mean, distribution and worst window, not only average improvement.

## Limitations

First, data leakage; second, too-short out-of-sample; third, structural change; fourth, multiple comparisons; fifth, too-weak baseline; sixth, metric not aligned with the decision. Under these conditions, rankings can distort.

## Reproduction

Fix data splits and random seeds; report baseline, validation and test RMSE; provide feature lists and tuning ranges; check leakage and multiple comparisons; report worst windows and confidence intervals. The goal is to let readers judge whether the model truly beats the baseline.

## Reading and review

An out-of-sample comparison starts by freezing the baseline before discussing model complexity. Set three cases: a last-month mean, a two-variable linear model and a ten-feature model, all trained on the same window, tested on the same holdout and scored with the same loss. If the complex model lowers test RMSE by 5% but lowers training RMSE by 40%, the gap looks more like overfitting than predictive skill. Report a rolling interval: across ten windows, the model should beat the baseline in eight; one win may be a split artefact. Put costs in the decision too: cleaning, monitoring and retraining can cost more than the error reduction is worth.


## Figures

<figure>
  <svg role="img" aria-labelledby="fig-res-032-1-title fig-res-032-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-1-title">From baseline to out-of-sample forecast</title>
    <desc id="fig-res-032-1-desc">Baseline 10 10, Train 6 6, Test 12 12. With baseline 10, train 6 and test 12, the model is worse out of sample. Units: error units; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">RMSE=√(Σ(y-ŷ)²/n)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Baseline 10</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">10</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">naive</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">mean</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Train 6</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">6</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">fit</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">tune</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Test 12</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">12</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">out-of-sample</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">overfit</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">A good training fit does not mean useful forecasts</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With baseline 10, train 6 and test 12, the model is worse out of sample. Units: error units; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Baseline 10, Train 6, Test 12. With baseline 10, train 6 and test 12, the model is worse out of sample. Units: error units; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-032-2-title fig-res-032-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-2-title">Out-of-sample RMSE example</title>
    <desc id="fig-res-032-2-desc">Out-of-sample RMSE example. Simple baseline: Train 10, Test 10, Verdict stability; Complex model: Train 6, Test 8, Verdict improvement 20%. Only when test RMSE is consistently below baseline is complexity valuable; otherwise it is cost. Units: error units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">baseline 10; model 8; improvement 20%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Simple baseline</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Train</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Test</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Verdict</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">stability</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Complex model</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Train</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Test</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Verdict</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">improvement 20%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Only when test RMSE is consistently below baseline is complexity valuable; otherwise it is cost. Units: error units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Out-of-sample RMSE example. Simple baseline: Train 10, Test 10, Verdict stability; Complex model: Train 6, Test 8, Verdict improvement 20%. Only when test RMSE is consistently below baseline is complexity valuable; otherwise it is cost. Units: error units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-032-3-title fig-res-032-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-3-title">Training versus test evaluation</title>
    <desc id="fig-res-032-3-desc">Training versus test evaluation. Training: Use fit, Bias optimistic, Conclusion not reportable; Test: Use final evaluation, Bias smaller, Conclusion reportable. Training learns, test judges; mixing overstates the model. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Training</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Use</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">fit</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Bias</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">optimistic</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Conclusion</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">not reportable</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Test</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Use</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">final evaluation</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Bias</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">smaller</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Conclusion</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">reportable</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Training learns, test judges; mixing overstates the model. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Training versus test evaluation. Training: Use fit, Bias optimistic, Conclusion not reportable; Test: Use final evaluation, Bias smaller, Conclusion reportable. Training learns, test judges; mixing overstates the model. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-032-4-title fig-res-032-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-4-title">6 conditions for a useful forecasting model</title>
    <desc id="fig-res-032-4-desc">6 conditions for a useful forecasting model. No leakage; Reasonable baseline; Enough out-of-sample; Metric matches; Multiple testing; Stable structure. If one of the 6 conditions fails, model rankings may distort; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check splits, baseline, leakage and stability</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">No leakage</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">time order</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Reasonable baseline</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">naive forecast</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Enough out-of-sample</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">multiple windows</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Metric matches</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">decision goal</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Multiple testing</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">data mining</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Stable structure</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">institutions/tech</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, model rankings may distort; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for a useful forecasting model. No leakage; Reasonable baseline; Enough out-of-sample; Metric matches; Multiple testing; Stable structure. If one of the 6 conditions fails, model rankings may distort; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-res-032-title p7-res-032-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-res-032-title">Baseline, training and test RMSE</title>
    <desc id="p7-res-032-desc">Baseline 10, training 6 and test 12; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">RMSE</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">Baseline</text>
      <rect x="180.0" y="60" width="175.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="363.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">10</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">Training</text>
      <rect x="180.0" y="114" width="105.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="293.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">6</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">Test</text>
      <rect x="180.0" y="168" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">12</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: baseline, training and test RMSE. Baseline 10, training 6 and test 12; teaching example, not measured model output.</figcaption>
</figure>



## Reading checklist

One more boundary is easy to miss: the holdout can be reused. If the same test set is used to choose models, tune thresholds and write conclusions, it is no longer a true holdout. Keep a final test set that is opened once, or use rolling windows and log every attempt. Report failed models too; otherwise readers see only survivors.

## Further check

Before applying “Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines”, test the weakest link between “Baselines, RMSE and out-of-sample” and “Train/validation/test and overfitting”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.

## One last check

Finally, keep a model log: date, data version, features, validation split and decision. A result that cannot be reproduced six months later is an anecdote, not evidence.


## Model statement: train, test, baseline

Write three numbers first: baseline RMSE 10, complex-model training RMSE 6 and test RMSE 12. Training looks 40% better, but the test is 20% worse; that is overfitting. The test set is not an appendix to training; it is a separate exam.

Add rolling windows: three windows of 7, 9 and 13 average 9.67, only a 3.3% improvement over the baseline, and the result is unstable. A single good test set does not prove out-of-sample stability; change the window and the conclusion can reverse.

The statement needs four lines: baseline, training, test and rolling windows, each with sample, period and preprocessing. With data leakage, a test RMSE of 6 can also be fake. Check whether features use future information before judging the model.

Refutation: keep the model only if the test improvement persists across rolling windows and no leakage exists. If training is good and testing is bad, return to the baseline or simplify. The residual risk is regime change, which can invalidate historical windows.

Check three kinds of leakage: whether features use future information, whether preprocessing was fitted outside the training set, and whether samples were split randomly across time. A test RMSE of 6 can be fake if future returns are used as features. Split by time before judging the model.

Rolling windows also need regime context. Three windows of 7, 9 and 13 average 9.67, but if the third window hits a structural break, model failure is not a parameter issue. Record the macro state, volatility and sample size of each window to explain the instability.

Record model complexity together with sample size. More parameters make it easier to fit noise in training; if parameters double while the sample stays fixed, test error usually rises. Report the number of features, sample size and train/test ratio so the reader can tell whether the gap between 6 and 12 is overfitting or too little data.

Run a no-feature baseline first: predict with the historical mean and get RMSE 10. Add features; if test RMSE does not fall below 10, the complex model adds no value. The baseline is not a formality; it is the minimum threshold for deciding whether a model is worth deploying.

Split overfitting into three types: too many parameters, too many features and too short a window. Too many parameters pushes training error to 6 and test error to 12; too many features let the model memorise noise; a short window lets one structural break dominate. Record parameter count, feature count, window length and sample size separately to identify which type is present.

If test error first falls and then rises as parameters increase, only the complexity before the turning point is worth keeping; if adding features leaves test error unchanged, the features add no information. Use the no-feature baseline of 10 as the threshold: only a test RMSE below 10 with stable rolling windows justifies deployment.

## Boundary case: Training RMSE 6, test RMSE 12: the complex model loses to a baseline of 10

A baseline has RMSE 10; a complex model has training RMSE 6 and test RMSE 12. It looks 40% better in training but 20% worse in test, a sign of overfitting. If test RMSE were 8, it would improve 20% on the baseline, but rolling windows still matter: three windows of 7, 9 and 13 average 9.67, only a 3.3% improvement, and unstable. With data leakage, even a test RMSE of 6 can be fake.

The conclusion reverses when out-of-sample improvement is stable and cost is manageable: if the complex model beats the baseline across several holdouts and inference cost is acceptable, it is worth deploying. The boundary is that training error is not model value and the baseline is a gate that must be crossed. Multiple comparisons and leakage turn “improvement” into an illusion.

All numbers are teaching assumptions, not model results.

## Related

- Continue with: Rolling windows and structural mutations: when does a model fail? (RES-041), Forecasting and Machine Learning: Advanced Topic on "Forecasting Tasks" and "Baselines" (RES-056), Forecast Evaluation: Proper Scoring Rules, Baselines and Probability Calibration (RES-058).
- Relationship to **RES-026 Forecasting and Machine Learning**:The parent article gives the module's overall frame; this article isolates “how out-of-sample error, baselines and overfitting determine model value” and turns it into a worked example and explicit conditions.
- Relationship to **RES-031 Regression and Econometrics: Coefficients, Standard Errors and Causality**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how out-of-sample error, baselines and overfitting determine model value”.
- Relationship to **RES-033 Alternative Data and Complex Systems: Signal, Noise and Networks**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how out-of-sample error, baselines and overfitting determine model value”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. RMSE question: baseline 10, model test 8. What is the improvement? What if test is 12?
2. Overfitting question: training RMSE 6, test 12, baseline 10. Is the model worth using, and why?
3. Conditions question: list three failure conditions for forecasting models and explain how each affects out-of-sample performance.
4. Explain the causal chain between “Baselines, RMSE and out-of-sample” and “Train/validation/test and overfitting” with the article's framework, and name one observable indicator.
5. In "Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines": List at least three boundary conditions and say which one is most often ignored.
7. In "Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines": Construct a counterexample in which the article's conclusion fails; state the conditions it needs.
8. In "Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines": If you could keep only one check, which would it be, and how does it prevent the worst error?
9. **Counterfactual arithmetic.** Choose one key parameter in "Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "Baselines, RMSE and out-of-sample".
11. **Source check (advanced).** In "Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines", which claim does registered core source [1] ("Introductory Statistics 2e, 12.5 Prediction") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: Relationship to RES-026 Forecasting and Machine Learning:The parent article gives the module's overall frame; this article isolates “how out-of-sample error, baselines and overfitting determine model value” and turns it…. Using the core concepts of "Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 12.5 Prediction" (https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: Relationship to RES-026 Forecasting and Machine Learning:The parent article gives the module's overall frame; this article isolates “how out-of-sample error, baselines and overfitting determine model value” and turns it into a worked examp…. In light of the article's core idea: A forecasting model is judged out of sample, not on the training set.  Also state the boundary or counterexample: A forecasting model is judged out of sample, not on the training set.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-032-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the public concept, institutional or historical background for “forecasting and machine learning”; numerical examples are teaching assumptions, not statistics. |
| [2] Frontiers in Big Data, 5, 979465 | Used to check the public concept, institutional or historical background for “forecasting and machine learning”; numerical examples are teaching assumptions, not statistics. |
| [3] OTexts, 2021 | Used to check the public concept, institutional or historical background for “forecasting and machine learning”; numerical examples are teaching assumptions, not statistics. |
| [4] scikit-learn documentation | Used to check the public concept, institutional or historical background for “forecasting and machine learning”; numerical examples are teaching assumptions, not statistics. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Adolescents out of school (% of lower secondary school age)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Zambia, grade 5, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CE2, Mathematics, minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CM2, Mathematics, minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CP, Mathematics, under minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.5 Prediction*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction
2. Davide Chicco; Giuseppe Jurman, *The ABC recommendations for validation of supervised machine learning results in biomedical sciences*, Frontiers in Big Data, 5, 979465. https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full
3. Rob J. Hyndman and George Athanasopoulos, *Forecasting: Principles and Practice, 3rd edition*, OTexts, 2021. https://otexts.com/fpp3/
4. scikit-learn developers, *Common pitfalls and recommended practices*, scikit-learn documentation. https://scikit-learn.org/stable/common_pitfalls.html
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Adolescents out of school (% of lower secondary school age) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.UNER.LO.ZS> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Zambia, grade 5, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_ZMB.LEAR.TEST.5.MAT> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.20_NER.LEAR.TEST.CE2.MATH.MIN> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.21_NER.LEAR.TEST.CM2.MATH.MIN> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.22_NER.LEAR.TEST.CP.MATH.UNDERMIN> (accessed 2026-12-19)
