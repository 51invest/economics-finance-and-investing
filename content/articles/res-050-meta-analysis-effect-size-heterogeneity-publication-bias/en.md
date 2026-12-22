---
lang: en
title: 'Meta-Analysis and Research Synthesis: Effect Size, Heterogeneity and Publication Bias'
slug: meta-analysis-effect-size-heterogeneity-publication-bias
summary: Meta-analysis does not count papers; it weights comparable effect sizes by precision and reports heterogeneity, bias and certainty of evidence.
---

## The question and its scope

**Meta-analysis** converts the results of several studies into a common effect size, weights them by precision, and estimates whether the differences among studies exceed random error. It answers not "how many papers support this claim" but "given comparable conditions, how large is the effect, how certain is it, and where does it change?"

This article covers five steps: effect size, weights, heterogeneity, publication bias and certainty of evidence. It does not replace a design review of each study, and it does not merge observational studies and randomised trials into one evidence tier. The numbers below are teaching examples, not a re-computation of any particular review.

## Intuition: five papers are not five verdicts

Suppose five studies ask whether a training programme raises earnings, with samples ranging from 120 to 2,000 people. A small sample gives a noisy estimate; a large sample gives a more precise one. Averaging the five effect sizes directly would give a 120-person study the same voice as a 2,000-person study. The first lesson of meta-analysis is to **weight by precision**, not by the number of papers.

The second lesson is to separate "the same question" from "the same label". All five studies may say "training", but one is a six-week skills course, one a two-year apprenticeship, and one a job-search subsidy. Forcing them into one number produces a precise-looking average of different mechanisms. Before pooling, judge **comparability**: outcome, comparator, time window and population.

The third lesson is to admit differences. Even if every study is unbiased, the true effect may vary with institutions, dose and implementation quality. Meta-analysis therefore reports both an average effect and how much studies differ. An average without a measure of dispersion hides heterogeneity inside a tidy decimal.

## Formal expression: from effect size to pooled estimate

For continuous outcomes, the usual measure is the **standardised mean difference** (SMD):

\[
\begin{aligned}
d&=\frac{\bar{Y}_{t}-\bar{Y}_{c}}{s_{p}},\\
s_{p}&=\sqrt{\frac{(n_t-1)s_t^2+(n_c-1)s_c^2}{n_t+n_c-2}}
\end{aligned}
\]

where \(\bar{Y}_{t}\) and \(\bar{Y}_{c}\) are treatment and control means and \(s_p\) is the pooled standard deviation. Binary outcomes use risk ratios, odds ratios or risk differences; the choice depends on whether readers need relative change or absolute numbers.

A fixed-effect model gives each study the weight \(w_i=1/se_i^2\) and pools as:

\[
\hat{\theta}_{F}=\frac{\sum_i w_i\theta_i}{\sum_i w_i}
\]

A random-effects model adds the between-study variance \(\tau^2\) to each weight:

\[
w_i^{*}=\frac{1}{se_i^2+\tau^2},\qquad
\hat{\theta}_{R}=\frac{\sum_i w_i^{*}\theta_i}{\sum_i w_i^{*}}
\]

When \(\tau^2\) is large, small studies lose weight and the pooled estimate moves toward the larger studies. This is why fixed and random effects often disagree. Heterogeneity is often summarised by \(I^2\), the share of total variation attributed to between-study variance. An \(I^2\) above 50% deserves explanation, not just a footnote.

Publication bias is usually inspected with a funnel plot: effect size on the horizontal axis, standard error on the vertical. Studies should be roughly symmetric. Egger's test regresses asymmetry, but it flags possible bias rather than proving it. Trim-and-fill adds hypothetical symmetric studies to estimate a bias-adjusted effect; the filled studies are not observations and cannot be treated as new evidence.

## When pooling is legitimate

First, **construct comparability**. All studies measure the same outcome in the same direction. Pooling "income" with "employment" is substitution, not synthesis.

Second, **comparator comparability**. The treatment-control contrast must map to the same mechanism. Mixing "no training" with "another training" changes what the effect means.

Third, **independent studies**. Two papers from the same sample are not two independent pieces of evidence. Treating them as independent double-counts a large sample and distorts weights.

Fourth, **enough reporting**. Each study needs an effect size and standard error, or statistics that can be converted. "Significant" without a point estimate cannot enter a pool.

Fifth, **bias assessment**. At least check publication bias, selective outcome reporting and small-study effects. A symmetric funnel plot is not proof of no bias.

Sixth, **no causal leap**. Meta-analysis pools estimates from existing designs. If the primary studies are mostly correlational, the pooled result remains correlational; a larger sample does not create identification.

## A numerical example: fixed and random pooling

Five studies report the same training effect on earnings, with these standard errors:

| Study | Sample | Effect \(d_i\) | Standard error \(se_i\) | Fixed weight \(1/se_i^2\) |
| --- | ---: | ---: | ---: | ---: |
| A | 2,000 | 0.15 | 0.045 | 494 |
| B | 1,000 | 0.20 | 0.063 | 252 |
| C | 500 | 0.35 | 0.090 | 123 |
| D | 250 | 0.50 | 0.128 | 61 |
| E | 120 | 0.80 | 0.183 | 30 |

The fixed weights sum to about 960. The weighted sum is \(494\times0.15+252\times0.20+123\times0.35+61\times0.50+30\times0.80=74.1+50.4+43.1+30.5+24.0=222.1\), so the fixed pooled estimate is \(222.1/960\approx0.231\).

If the between-study variance is \(\tau^2=0.04\), the random weights become \(1/(se_i^2+0.04)\): about 22.8 for A, 20.8 for B, 17.8 for C, 13.6 for D and 23.8 for E. Their sum is about 98.7 and the pooled estimate is about 0.356. The small study E gains relative weight, pulling the average up. This is not because random effects are "more conservative"; it is a different treatment of between-study differences.

Removing E lowers the fixed estimate to about 0.20 and the random estimate to about 0.28. A 120-person study can move the average by 0.08 to 0.15, which is why small-study effects are a sensitivity issue. If the funnel plot puts small studies on the right, publication bias belongs in the conclusion boundary, not in a footnote.

## Choosing between the two models

A fixed-effect model assumes that every study estimates the same parameter; a random-effects model assumes real differences among studies. When studies are close to homogeneous and the goal is to describe this set, fixed effects can be appropriate. When studies come from different populations, doses or institutions and the conclusion is meant to travel, random effects are usually more defensible. The safest practice is to report both and explain whether the difference comes from weights or from \(\tau^2\). If the two models point in opposite directions, do not pick the more attractive one; write the disagreement into the conclusion boundary.

## Common misreadings

**Misreading one: meta-analysis is a vote count.** Five papers in favour and two against do not imply an effect of five-sevenths; precision and design differ, and bias must be assessed.

**Misreading two: \(I^2=0\) means no problem.** \(I^2\) is a ratio of variances and can be underestimated when samples or events are few. Low heterogeneity does not make every study unbiased.

**Misreading three: the pooled estimate is the "true effect".** It is a weighted average of a particular set of studies. A different set, outcome or time window will produce a different number.

**Misreading four: observational studies and trials can be pooled freely.** They answer different questions under different identification assumptions. Report them side by side; do not hide the design difference inside one average.

**Misreading five: trim-and-fill "corrects" publication bias.** It fills hypothetical studies under a symmetry assumption. It is a sensitivity analysis, not recovered data.

**Misreading six: a large effect size means a good policy.** SMD is unit-free and relative. A 0.2 versus 0.5 difference must be interpreted against the outcome and the cost; statistical significance is not practical importance.

## Three sources of heterogeneity

The first is **clinical or policy heterogeneity**: populations, doses and implementation differ, so the true effects differ. The second is **method heterogeneity**: different comparators, outcome measures and follow-up lengths estimate different parameters. The third is **reporting heterogeneity**: only favourable or significant results are visible, so the observed set of studies is selected.

Heterogeneity is not removed by ignoring it. Start with prespecified subgroup analysis by population, dose or institution; then use meta-regression with study-level covariates; finally run sensitivity analyses that drop high-risk studies one at a time. Subgroups must be pre-specified. Choosing groups after seeing the result is data snooping.

## Certainty of evidence: five downgrades in GRADE

GRADE rates certainty as high, moderate, low or very low. Randomised trials start high and observational studies start low. Five factors downgrade: risk of bias, inconsistency, indirectness, imprecision and publication bias. Large effects, dose-response, opposing confounding and residual confounding can upgrade.

The point is not to score papers but to state how certain the answer is. A pooled estimate can be precise while certainty is low; a single trial can be imprecise but well designed. Readers need the point estimate, the interval and the certainty together, not a row of stars.

## A six-field check before pooling

| Field | This example | Review question |
| --- | --- | --- |
| Effect size | SMD | Mean difference, risk ratio or risk difference? Is direction aligned? |
| Standard error | Each \(se_i\) | Converted correctly from sample size and variance? |
| Model | Fixed and random side by side | Was the model chosen before seeing the result? |
| Heterogeneity | \(\tau^2\), \(I^2\) | Are confidence intervals and subgroup results reported? |
| Bias | Funnel plot, Egger | Is symmetry being treated as proof of no bias? |
| Certainty | GRADE | Is each downgrade justified in writing? |

The table prevents "putting different conventions into one formula". If one study reports an odds ratio and another a risk difference, convert them or pool them separately; do not add them directly.

## Boundaries and rechecking

Four boundaries constrain the conclusion. The **study-set boundary**: only published, language-specific, time-specific literature is included, so the result cannot be extrapolated to unrepresented populations. The **construct boundary**: SMD is unit-free and cannot be converted directly into "how much money people earn". The **design boundary**: pooling observational studies does not create causal identification. The **time boundary**: after the policy environment changes, an old average may no longer apply.

When rechecking, read the forest plot first, then the funnel plot, then sensitivity analyses, then GRADE. The order matters: a pooled diamond can look convincing before you see what it is made of. Start with the individual studies and bias, then decide whether the summary is usable.

## Related

- Prerequisite: RES-034 Research reading and writing: question, evidence and reproduction
- Extension: RES-024 Evidence tiers and research reports
- Extension: RES-022 Out-of-sample testing and overfitting
- Extension: RES-023 Multiple testing and data snooping

## Figures: forest, funnel, weights and certainty

The four figures check the pooled estimate, publication bias, weight changes and certainty. The numbers come from the teaching example above.

<figure>
  <svg role="img" aria-labelledby="fig-res-050-en-1-title fig-res-050-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-en-1-title">Forest plot of five studies</title>
    <desc id="fig-res-050-en-1-desc">Horizontal axis is effect size, vertical axis studies A to E; box size is the fixed-effect weight, lines are 95% intervals and the diamond is the pooled estimate 0.23. Teaching example.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Forest plot of five studies</text>
    <line x1="70" y1="250" x2="420" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <line x1="245" y1="50" x2="245" y2="250" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 4"></line>
    <text x="245" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">0</text>
    <text x="420" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">effect</text>
    <text x="52" y="70" font-size="10" fill="var(--text)" font-family="inherit">A</text>
    <text x="52" y="105" font-size="10" fill="var(--text)" font-family="inherit">B</text>
    <text x="52" y="140" font-size="10" fill="var(--text)" font-family="inherit">C</text>
    <text x="52" y="175" font-size="10" fill="var(--text)" font-family="inherit">D</text>
    <text x="52" y="210" font-size="10" fill="var(--text)" font-family="inherit">E</text>
    <line x1="210" y1="66" x2="330" y2="66" stroke="var(--text)" stroke-width="1"></line>
    <rect x="251" y="60" width="20" height="12" fill="var(--accent)"></rect>
    <line x1="200" y1="101" x2="360" y2="101" stroke="var(--text)" stroke-width="1"></line>
    <rect x="285" y="95" width="16" height="12" fill="var(--accent)"></rect>
    <line x1="185" y1="136" x2="390" y2="136" stroke="var(--text)" stroke-width="1"></line>
    <rect x="315" y="130" width="12" height="12" fill="var(--accent)"></rect>
    <line x1="155" y1="171" x2="420" y2="171" stroke="var(--text)" stroke-width="1"></line>
    <rect x="350" y="165" width="9" height="12" fill="var(--accent)"></rect>
    <line x1="120" y1="206" x2="440" y2="206" stroke="var(--text)" stroke-width="1"></line>
    <rect x="395" y="200" width="6" height="12" fill="var(--accent)"></rect>
    <polygon points="245,235 285,228 285,242 245,235" fill="var(--accent)"></polygon>
    <text x="230" y="292" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">fixed pooled 0.23; random pooled 0.36; bars are 95% intervals</text>
  </svg>
  <figcaption>Figure 1: forest plot of five studies. Box size is the fixed-effect weight; A and E carry more weight because their samples are larger. The diamond is the fixed pooled estimate 0.23; the random pooled estimate is 0.36. Teaching example, not a published review.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-050-en-2-title fig-res-050-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-en-2-title">Funnel plot of publication bias</title>
    <desc id="fig-res-050-en-2-desc">Horizontal axis effect size, vertical axis standard error; large studies at the top, small studies at the bottom, with more small studies on the right. Teaching illustration.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Funnel plot of publication bias</text>
    <line x1="70" y1="250" x2="420" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <line x1="245" y1="45" x2="245" y2="250" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 4"></line>
    <line x1="245" y1="70" x2="120" y2="230" stroke="var(--border)" stroke-width="1"></line>
    <line x1="245" y1="70" x2="370" y2="230" stroke="var(--border)" stroke-width="1"></line>
    <circle cx="250" cy="88" r="6" fill="var(--accent)"></circle>
    <circle cx="232" cy="105" r="6" fill="var(--accent)"></circle>
    <circle cx="265" cy="122" r="5" fill="var(--accent)"></circle>
    <circle cx="220" cy="140" r="5" fill="var(--accent)"></circle>
    <circle cx="290" cy="155" r="5" fill="var(--accent)"></circle>
    <circle cx="315" cy="172" r="4" fill="var(--accent)"></circle>
    <circle cx="335" cy="190" r="4" fill="var(--accent)"></circle>
    <circle cx="350" cy="208" r="3.5" fill="var(--accent)"></circle>
    <text x="80" y="70" font-size="9.5" fill="var(--muted)" font-family="inherit">small SE</text>
    <text x="80" y="235" font-size="9.5" fill="var(--muted)" font-family="inherit">large SE</text>
    <text x="230" y="278" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">more small studies on the right suggests possible publication bias</text>
  </svg>
  <figcaption>Figure 2: funnel plot of publication bias. Large studies sit near the top and the pooled value; small studies spread downward. A denser right side should trigger a sensitivity analysis. Teaching illustration, not a real literature distribution.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-050-en-3-title fig-res-050-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-en-3-title">Fixed and random weights</title>
    <desc id="fig-res-050-en-3-desc">Bars compare fixed and random weights for five studies; study E has the highest fixed weight and becomes closer to the others under random effects. Teaching example.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Fixed and random weights</text>
    <line x1="60" y1="240" x2="430" y2="240" stroke="var(--border)" stroke-width="1"></line>
    <text x="60" y="260" font-size="9.5" fill="var(--muted)" font-family="inherit">0</text>
    <text x="420" y="260" font-size="9.5" fill="var(--muted)" font-family="inherit">weight</text>
    <rect x="80" y="150" width="24" height="90" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="110" y="190" width="24" height="50" fill="var(--text)" opacity="0.35"></rect>
    <rect x="155" y="180" width="24" height="60" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="185" y="195" width="24" height="45" fill="var(--text)" opacity="0.35"></rect>
    <rect x="230" y="205" width="24" height="35" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="260" y="198" width="24" height="42" fill="var(--text)" opacity="0.35"></rect>
    <rect x="305" y="212" width="24" height="28" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="335" y="205" width="24" height="35" fill="var(--text)" opacity="0.35"></rect>
    <rect x="380" y="160" width="24" height="80" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="410" y="192" width="24" height="48" fill="var(--text)" opacity="0.35"></rect>
    <text x="92" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">A</text>
    <text x="167" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">B</text>
    <text x="242" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">C</text>
    <text x="317" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">D</text>
    <text x="392" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">E</text>
    <text x="130" y="140" font-size="9" fill="var(--muted)" font-family="inherit">light bars are random weights</text>
  </svg>
  <figcaption>Figure 3: fixed and random weights. Fixed effects give the large A and E studies more weight; adding \(\tau^2=0.04\) raises the relative weight of the small D and E studies. Teaching example.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-050-en-4-title fig-res-050-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-en-4-title">Five downgrade gates in GRADE certainty</title>
    <desc id="fig-res-050-en-4-desc">Ladder from high to very low certainty, marking risk of bias, inconsistency, indirectness, imprecision and publication bias as the five downgrade reasons.</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Five downgrade gates in GRADE certainty</text>
    <rect x="70" y="55" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.3"></rect>
    <text x="230" y="77" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">High: randomised evidence, no concerns</text>
    <rect x="70" y="100" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.2"></rect>
    <text x="230" y="122" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">Moderate: one downgrade</text>
    <rect x="70" y="145" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.12"></rect>
    <text x="230" y="167" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">Low: two downgrades</text>
    <rect x="70" y="190" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.06"></rect>
    <text x="230" y="212" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">Very low: three or more downgrades</text>
    <text x="70" y="250" font-size="9.5" fill="var(--muted)" font-family="inherit">Gates: risk of bias · inconsistency · indirectness · imprecision · publication bias</text>
    <text x="70" y="270" font-size="9" fill="var(--muted)" font-family="inherit">Observational evidence starts low; upgrades must be stated item by item</text>
  </svg>
  <figcaption>Figure 4: the four GRADE certainty levels and five downgrade gates. A pooled estimate can be precise while certainty remains low; read the point estimate, interval and certainty together. Teaching framework.</figcaption>
</figure>

## Exercises

1. Using the fixed weights above, recompute the pooled estimate. What happens if E's standard error is changed to 0.25?
2. If \(\tau^2=0.02\), recompute the random weights and pooled estimate, then compare with 0.04.
3. Explain why an \(I^2\) of 70% cannot be reported as an average alone. Name at least two additional analyses.
4. A funnel plot has more small studies on the right. Name three possible biases and one testable consequence of each.
5. A study reports only "p<0.05" without an effect size or standard error. Can it enter the pool? Describe two remedies.
6. What do readers most often misread when an observational study and a randomised trial appear in the same forest plot?
7. Use the five GRADE gates to write a "low certainty" chain for the teaching example.
8. If one study reports an odds ratio and another a risk difference, what two steps are needed before pooling?
9. Design a sensitivity analysis: over what range of pooled estimates would you change the conclusion?
10. Write a policy summary that includes the pooled estimate, interval, heterogeneity and publication-bias assessment.
11. **Three-sentence explanation.** Explain the central conclusion of "Meta-Analysis and Research Synthesis: Effect Size, Heterogeneity and Publication Bias" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Meta-Analysis and Research Synthesis: Effect Size, Heterogeneity and Publication Bias". Explain what evidence each type of claim would need to stand.
13. **Source check (advanced).** In "Meta-Analysis and Research Synthesis: Effect Size, Heterogeneity and Publication Bias", which claim does registered core source [1] ("Cochrane Handbook for Systematic Reviews of Interventions") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: RES-034 Research reading and writing: question, evidence and reproduction. Using the core concepts of "Meta-Analysis and Research Synthesis: Effect Size, Heterogeneity and Publication Bias", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is Cochrane, "Cochrane Handbook for Systematic Reviews of Interventions" (https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current, accessed 2026-11-26), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Prerequisite: RES-034 Research reading and writing: question, evidence and reproduction. In light of the article's core idea: Suppose five studies ask whether a training programme raises earnings, with samples ranging from 120 to 2,000 people.  Also state the boundary or counterexample: Suppose five studies ask whether a training programme raises earnings, with samples ranging from 120 to 2,000 people.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Cochrane | Used to check the method definitions of effect size, fixed and random effects, heterogeneity and bias assessment. |
| [2] PRISMA | Used to check the search, screening, risk-of-bias and reporting checklist for systematic reviews. |
| [3] GRADE Working Group | Used to check the four certainty levels and five downgrade factors in GRADE. |
| [4] Campbell Collaboration | Used to check registration, methods and evidence-synthesis practice in social-science systematic reviews. |
| [5] PLOS Medicine | Used to check the discussion of small samples, publication bias and the credibility of research conclusions. |
| [6] International Monetary Fund | Background further-reading source from the same module (RES-M14) for comparing institutions, measurement conventions or terminology; it is not used to support new figures or causal claims in this article. |
| [7] World Bank | The World Bank World Development Indicators series “Employment in industry (% of total employment) (modeled ILO estimate)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Ghana, P3, Mathematics, students above minimal competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “PASEC in Guinea, CP2, French and Mathematics, mean score at the end of year (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “PISA in Kyrgyzstan, grades 8-9, Reading - mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Laos, grade 5, world around us (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-050-01"></div>

## Sources

1. Cochrane. *Cochrane Handbook for Systematic Reviews of Interventions*. <https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current> (accessed 2026-11-26)
2. PRISMA. *PRISMA 2020 Statement*. <https://www.prisma-statement.org/prisma-2020-statement> (accessed 2026-11-26)
3. GRADE Working Group. *GRADE: Grading of Recommendations, Assessment, Development and Evaluations*. <https://www.gradeworkinggroup.org/> (accessed 2026-11-26)
4. Campbell Collaboration. *Campbell Systematic Reviews*. <https://www.campbellcollaboration.org/> (accessed 2026-11-26)
5. Ioannidis, J. P. A. *Why Most Published Research Findings Are False*. PLOS Medicine, 2005. <https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.0020124> (accessed 2026-11-26)
6. International Monetary Fund. *Fifth Review of the Fund's Data Standards Initiatives*. International Monetary Fund. <https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm> (accessed: 2026-11-03)
7. World Bank. *Employment in industry (% of total employment) (modeled ILO estimate) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.IND.EMPL.ZS> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Ghana, P3, Mathematics, students above minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_GHA.LEAR.TEST.P3.MAT.ABOV.MIN> (accessed 2026-12-19)
9. World Bank. *PASEC in Guinea, CP2, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_GIN.PASEC.CP2.FR.MATH.MEAN.END> (accessed 2026-12-19)
10. World Bank. *PISA in Kyrgyzstan, grades 8-9, Reading - mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_KGZ.PISA.89.READ7> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Laos, grade 5, world around us (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_LAO.LEAR.TEST.5.WORLD.MEAN> (accessed 2026-12-19)
