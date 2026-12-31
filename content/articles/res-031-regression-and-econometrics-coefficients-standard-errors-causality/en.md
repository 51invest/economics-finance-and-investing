---
lang: en
title: 'Regression and Econometrics: Coefficients, Standard Errors and Causality'
slug: regression-and-econometrics-coefficients-standard-errors-causality
summary: >-
  Regression gives conditional association, not automatic causation. Coefficient
  size, standard errors, confidence intervals and model specification jointly
  determine the strength of a conclusion; shrinking standard errors or piling on
  controls can manufacture false certainty.
---


## Research question

Given observational data, how strong is the relationship between \(x\) and \(y\)? Can it be interpreted as \(x\) causing \(y\)? Regression answers part of the first question but not automatically the second. This article uses simple regression to explain coefficients, standard errors and causal identification[1].

## Data

Paired \(x\) and \(y\) observations, sample source, time range and missing-value treatment. For causal interpretation, also exogenous shocks, instruments, natural experiments or panel fixed effects. Frequency and definitions must match, or the coefficient may be a statistical artefact[2]; see the prediction entry for out-of-sample checks[3].

## Method

Simple linear regression is:

$$
y = a + b x + e
$$

The slope estimate is:

$$
b = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}
$$

with intercept \(a = \bar{y} - b\bar{x}\). The standard error measures sampling uncertainty in \(b\); a 95% confidence interval is about \(b \pm 1.96 \, SE(b)\). \(R^2\) measures the share of variance explained, not causation.

## Results

With \(x=1,2,3\) and \(y=2,4,6\), slope \(b=2\), intercept \(a=0\), \(R^2=1\). The data are perfectly linear, but only 3 points cannot support a population inference. If the standard error is 0.5, the 95% interval is about 1.0–3.0; if 0.1, it is narrower. Report size and uncertainty together.

## Robustness

Change the sample period, controls, functional form, remove outliers and use clustered standard errors; check whether signs and significance are stable. If coefficients move a lot with controls, omitted variables or collinearity may be severe. Robustness is not “more regressions” but reasoned changes in assumptions.

## Limitations

First, omitted variables; second, reverse causality; third, measurement error; fourth, sample selection; fifth, wrong functional form; sixth, multiple comparisons. Under these conditions, coefficients cannot be read as causal effects. Association in observational data may come from a common cause.

## Reproduction

Report sample, variable definitions, model, standard-error type and confidence intervals; provide data and code; check outliers and collinearity; present main results next to alternative specifications. The goal is not a significant coefficient but a readable boundary for the conclusion.

## Putting the model to work

This section does not repeat the definition. It turns "Regression and Econometrics：coefficient、Standard Error and Causality" into a judgement sheet a colleague can audit. First write the model: what variation each of the dependent variable, core explanatory variables, control variables and fixed effects absorbs.

1. **Fix the object and the convention.** First write the model: what variation each of the dependent variable, core explanatory variables, control variables and fixed effects absorbs. Write the entity, period, unit and control group at the top; every later number must trace back to those four fields.
2. **Keep the middle of the chain.** Let’s look at the standard errors again: clustering level, heteroscedasticity and serial correlation will change the confidence interval, and the conclusion may be reversed if the coefficient remains unchanged. Do not keep only the final value; list each multiplier, haircut and timing separately and cite [5][6] here. List each multiplier, haircut and timing separately so the sensitive step is visible.
3. **Stress the assumptions.** Finally, do robustness: changing samples, changing functional forms, addition/subtraction control, placebo and external verification, recorded item by item. Change at least one price, one time window and one institutional assumption, then record whether the conclusion flips.

## Data and institutional check

Before comparing "Slope, intercept and fit" with "Standard errors and confidence intervals", check four things: whether units and denominators match; whether nominal and real, adjusted and unadjusted series have been reconciled; whether the sample is bound by one legal and accounting regime; and whether an independent source can reproduce the order of magnitude.

## Three counterexamples

1. **Counterexample 1.** Think of a high R² as a correct model: a high goodness of fit could come from a trend, a lag term, or overfitting. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
2. **Counterexample 2.** Wrong selection of the model based on the lowest standard: A small standard error does not mean clean recognition. It may be that the clustering level is selected incorrectly. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.
3. **Counterexample 3.** Interpreting thresholds and interactions with linear regression: when the relationship reverses at both ends of the sample, an average slope obscures the mechanism. Its value is not to reject the whole article but to show where the conclusion starts to need extra evidence.

All three point to the same thing: the model is a conditional statement, not an unconditional forecast. State the conditions and the reader knows when to use it and when to stop.

## Decision checklist

The checklist does not replace judgement, but it stops an abstract conclusion from being pasted into a different setting.

## Interfaces with other articles

- Read in conjunction with RES-013, first understand slope, intercept and residual, and then talk about cause and effect.
- Read in conjunction with RES-015, put regression into the potential results framework, and distinguish between description and identification.
- Read in conjunction with RES-016 to check for non-stationarity and spurious regression, and avoid taking common trends as relationships.

Write these interfaces into your notes. A module's knowledge points should cross-check one another, not each hold in isolation and contradict each other when read together.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-res-031-1-title fig-res-031-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-1-title">From regression coefficient to causal interpretation</title>
    <desc id="fig-res-031-1-desc">Paired data x,y, Coefficient b=2, Causal ID exogenous shock. With x=1,2,3 and y=2,4,6, slope 2, intercept 0, R²=1; only 3 points. Units: values; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">b=Σ(x-x̄)(y-ȳ)/Σ(x-x̄)²</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Paired data</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">x,y</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">sample</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">definitions</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Coefficient</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">b=2</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">standard error</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">interval</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Causal ID</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">exogenous shock</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">omitted</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">reverse</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">A coefficient is a start; identification is the gate to causation</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">With x=1,2,3 and y=2,4,6, slope 2, intercept 0, R²=1; only 3 points. Units: values; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Paired data x,y, Coefficient b=2, Causal ID exogenous shock. With x=1,2,3 and y=2,4,6, slope 2, intercept 0, R²=1; only 3 points. Units: values; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-031-2-title fig-res-031-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-2-title">Simple regression example</title>
    <desc id="fig-res-031-2-desc">Simple regression example. Perfectly linear: Slope 2, Intercept 0, R² 1; With noise: Slope 1.8, Intercept 0.2, R² 0.92. With noise, R² falls and the standard error rises; the coefficient may remain significant but explains less. Units: values; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">b=2；a=0；R²=1</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Perfectly linear</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Slope</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Intercept</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">R²</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">With noise</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Slope</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.8</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Intercept</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.2</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">R²</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.92</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">With noise, R² falls and the standard error rises; the coefficient may remain significant but explains less. Units: values; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Simple regression example. Perfectly linear: Slope 2, Intercept 0, R² 1; With noise: Slope 1.8, Intercept 0.2, R² 0.92. With noise, R² falls and the standard error rises; the coefficient may remain significant but explains less. Units: values; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-031-3-title fig-res-031-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-3-title">Association versus causation</title>
    <desc id="fig-res-031-3-desc">Association versus causation. Association: Evidence regression coefficient, Threat omitted variables/reverse causality, Conclusion conditional; Causation: Evidence experiments/instruments, Threat exogeneity, Conclusion stronger. Association needs data; causation needs identification; they are not substitutes. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Association</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Evidence</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">regression coefficient</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Threat</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">omitted variables/reverse causality</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Conclusion</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">conditional</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Causation</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Evidence</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">experiments/instruments</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Threat</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">exogeneity</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Conclusion</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">stronger</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Association needs data; causation needs identification; they are not substitutes. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Association versus causation. Association: Evidence regression coefficient, Threat omitted variables/reverse causality, Conclusion conditional; Causation: Evidence experiments/instruments, Threat exogeneity, Conclusion stronger. Association needs data; causation needs identification; they are not substitutes. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-031-4-title fig-res-031-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-4-title">6 conditions for causal regression</title>
    <desc id="fig-res-031-4-desc">6 conditions for causal regression. No omitted variables; No reverse causality; Reliable measurement; Representative sample; Correct functional form; Multiple testing. If one of the 6 conditions fails, the coefficient cannot be read as a causal effect; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check identification, sample and model</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">No omitted variables</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">enough controls</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">No reverse causality</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">timing</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Reliable measurement</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">error</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Representative sample</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">selection bias</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Correct functional form</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">nonlinearity</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Multiple testing</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">false positives</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, the coefficient cannot be read as a causal effect; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for causal regression. No omitted variables; No reverse causality; Reliable measurement; Representative sample; Correct functional form; Multiple testing. If one of the 6 conditions fails, the coefficient cannot be read as a causal effect; usability depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Deeper note: regressor choice, functional form and robust standard errors

**Omitted-variable bias** is regression's most common enemy. If the true model is \(y=a+bx+cz+e\) but the researcher regresses \(y\) on \(x\) alone, the coefficient on \(x\) absorbs \(z\): \(b_{\text{short}}=b+c\cdot\frac{\operatorname{Cov}(x,z)}{\operatorname{Var}(x)}\). The short regression is unbiased only when \(z\) is uncorrelated with \(x\). Treating correlation as causation usually means \(z\) was left out.

**Functional form** also changes conclusions. A linear model assumes each extra unit of \(x\) moves \(y\) by the same amount; if the true relation is U-shaped or logarithmic, the linear coefficient is only an average slope and may hide a turning point. Adding squares, interactions or segments requires data distribution and economic meaning, not just \(R^2\).

**Standard errors are easier to get wrong than coefficients.** Classical standard errors assume homoskedastic, independent errors; if variance changes with \(x\) (heteroskedasticity), standard errors are too small and t-statistics inflated; if observations are correlated within industries, regions or time, cluster them. Panel data need individual and serial correlation treatment. Always state the standard-error type and clustering level.

**Multicollinearity** does not bias coefficients but inflates standard errors: two highly correlated regressors may both be insignificant individually while the joint test is significant. Judge it with variance inflation factors and economic overlap, not a single t-statistic.

**\(R^2\) is not the whole of model quality.** Adding variables always raises \(R^2\), so use adjusted \(R^2\), information criteria and out-of-sample prediction. Good in-sample fit with poor out-of-sample performance is overfitting; economic research also asks whether coefficients match theory and survive different samples and specifications[2][3].

**Sample size and statistical power** determine whether a real effect can be detected. If the effect is small and the sample has only dozens of observations, even a real effect may be insignificant; conversely, a large sample turns economically trivial differences into 'significant' ones. Report confidence intervals and economic magnitude alongside p-values. Testing many coefficients also raises the multiple-testing issue[3].

**Outliers and missing values** can dominate small-sample regressions. One extreme point can tilt the slope; dropping it needs an ex ante rule, not 'the result looked bad'. If missingness is not random, complete-case regression introduces selection bias; state the missingness mechanism and treatment.

**Robustness** requires several specifications: different functional forms, sample periods, standard errors, and control sets. A conclusion that holds only under one specification is fragile and should be labelled as such, not treated as fact. A robustness table carries more information than a single regression.

**Reporting standard**: state sample size, coefficients, standard-error type, confidence intervals, functional form and missing-value treatment, so readers can judge the strength of the conclusion rather than a single star. When using clustered standard errors, also report the number of clusters and observations per cluster. This is basic to reproducible research; otherwise readers cannot verify the result.

<figure>
  <svg role="img" aria-labelledby="res-031-en-fig5-title res-031-en-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-031-en-fig5-title">Sensitivity to parameter changes</title>
    <desc id="res-031-en-fig5-desc">Four teaching scenarios for Slope, intercept and fit: base 100, higher haircut, higher cost and longer lag reduce the result to 74, 88 and 61. Numbers are teaching assumptions, not measurements.</desc>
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
  <figcaption>Figure 5：Sensitivity to parameter changes。 Four scenarios share one teaching model; bar heights show direction and scale, not statistical estimates.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-031-en-fig6-title res-031-en-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-031-en-fig6-title">Usability matrix for the conclusion</title>
    <desc id="res-031-en-fig6-desc">Four boundary conditions: Think of a high R² as a correct model: a high good…; Wrong selection of the model based on the lowest s…; Interpreting thresholds and interactions with line…. Extrapolate only when most hold; otherwise downgrade to scenario analysis.</desc>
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
  <figcaption>Figure 6：Usability matrix for the conclusion。 The matrix is a decision tool, not a probability estimate; any cell in the right or bottom row sends you back to the data check.</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## Evidence grades: who can check this claim

For "Slope, intercept and fit", the source can usually support what it is, who publishes it and how it is measured. It cannot automatically support "the same happens in another market". Pull out the third-layer sentences and the reader can see where the risk sits.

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
## Related

- Continue with: Autocorrelation and HAC Inference: Time-Series Standard Errors, Lags and Unit Roots (RES-064), Panel Models: Fixed Effects, Random Effects and Unobserved Heterogeneity (RES-065), Measurement Error, Attenuation Bias and Instrumental Variables (RES-079).
- Relationship to **RES-013 Introduction to Linear Regression**:The parent article gives the module's overall frame; this article isolates “the relationship between coefficients, standard errors and causal identification” and turns it into a worked example and explicit conditions.
- Relationship to **RES-032 Forecasting and Machine Learning: Out-of-Sample, Overfitting and Baselines**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “the relationship between coefficients, standard errors and causal identification”.
- Relationship to **RES-033 Alternative Data and Complex Systems: Signal, Noise and Networks**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “the relationship between coefficients, standard errors and causal identification”.

## Exercises

1. Regression question: x=1,2,3 and y=2,4,6. What are slope, intercept and R²?
2. Uncertainty question: coefficient 2, standard error 0.5. What is the 95% interval? What if the standard error is 0.1?
3. Causality question: list three conditions to check before interpreting a regression coefficient as causal.
4. Omitted-variable question: the true model contains \(z\) but only \(x\) is regressed. Write the short-versus-long coefficient relation and when it is unbiased.
5. Standard-error question: observations are grouped by industry with within-group correlation. Are conventional standard errors too large or too small, and what should be done?
6. **Convention stress test.** Replace "Slope, intercept and fit" with another source's definition, list two differences and say whether the conclusion still holds.
7. **Counterfactual.** If Standard errors and confidence intervals moved in the opposite direction, which intermediate quantity changes first and what happens to the conclusion?
8. In "Regression and Econometrics: Coefficients, Standard Errors and Causality": **Data check.** Take one number, find its denominator and base period; if the source omits them, say how you would handle the gap.
9. In "Regression and Econometrics: Coefficients, Standard Errors and Causality": **Writing exercise.** Explain the conclusion to a non-specialist in three sentences, with one condition and one counterexample.
10. **Source comparison.** Compare source [1], Introductory Statistics 2e, 12.3 The Regression Equation, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Three-sentence explanation.** Explain the central conclusion of "Regression and Econometrics: Coefficients, Standard Errors and Causality" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Source check (advanced).** In "Regression and Econometrics: Coefficients, Standard Errors and Causality", which claim does registered core source [1] ("Introductory Statistics 2e, 12.3 The Regression Equation") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to RES-013 Introduction to Linear Regression:The parent article gives the module's overall frame; this article isolates “the relationship between coefficients, standard errors and causal identification” and…. Using the core concepts of "Regression and Econometrics: Coefficients, Standard Errors and Causality", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is OpenStax, "Introductory Statistics 2e, 12.3 The Regression Equation" (https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to RES-013 Introduction to Linear Regression:The parent article gives the module's overall frame; this article isolates “the relationship between coefficients, standard errors and causal identification” and turns it into a wor…. In light of the article's core idea: Regression gives conditional association, not automatic causation.  Also state the boundary or counterexample: Regression gives conditional association, not automatic causation.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-031-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the public concept, institutional or historical background for “regression and econometrics”; numerical examples are teaching assumptions, not statistics. |
| [2] OpenStax | Used to check the public concept, institutional or historical background for “regression and econometrics”; numerical examples are teaching assumptions, not statistics. |
| [3] OpenStax | Used to check the public concept, institutional or historical background for “regression and econometrics”; numerical examples are teaching assumptions, not statistics. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST Physical Measurement Laboratory | Background check for "Slope, intercept and fit"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [6] Office for National Statistics (UK) | Background check for "Slope, intercept and fit"; the article cites only the definition, institution or data entry point, with exact numbers left to the original. |
| [7] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Niger, CE2, French (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes (SNERS) in Senegal, CE2, French, minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 2, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.3 The Regression Equation*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation
2. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.4 Testing the Significance of the Correlation Coefficient*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient
3. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.5 Prediction*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. <https://www.nist.gov/pml/owm/metric-si/si-units> (accessed 2026-11-25)
6. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment> (accessed 2026-11-25)
7. World Bank. *National assessment for learning outcomes in Niger, CE2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_NER.LEAR.TEST.CE2.FR.MEAN> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes (SNERS) in Senegal, CE2, French, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_SEN.LEAR.TEST.CE2.FR.MIN> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_VNM.LEAR.TEST.5.MAT2> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 2, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_VNM.LEAR.TEST.5.READ2> (accessed 2026-12-19)
