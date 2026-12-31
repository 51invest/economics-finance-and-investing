---
lang: en
title: 'Research Reading and Writing: Question, Evidence and Reproduction'
slug: research-reading-and-writing-question-evidence-reproduction
summary: >-
  Good research is not “opinion plus data” but a question that can be answered,
  evidence that can be checked and a conclusion with boundaries. When reading,
  start with the question and identification, then the conclusion; when writing,
  make data, method, robustness and limits reproducible.
---

## Research question

Is a study worth reading? First check whether the question is answerable, the evidence supports it, identification is credible and the conclusion stays within bounds. This article offers a reading and writing checklist; the point is not “is the conclusion right” but “can readers judge under what conditions it holds”[1].

## Data

When reading, record data source, sample, time, variable definitions and missing-data treatment; when writing, provide the same. Data-quality frameworks (DQAF) stress completeness, accuracy, timeliness and accessibility; these dimensions also apply to research data[2].

## Method

Split a study into four steps: question, evidence, identification, conclusion. Evidence levels can be ranked by design: systematic reviews and randomised trials are stronger, cohorts and cases weaker; but level is not strength, because sample, execution and bias matter. GRADE uses certainty ratings to remind us that high-level evidence can be downgraded for bias[3].

## Results

Suppose a study uses a case to argue that “a policy promoted growth” without a control, time series or exclusion of external shocks. The conclusion can only be “improvement was observed in this case”, not “the policy works generally”. If another study uses a randomised trial replicated across sites, the conclusion is stronger but external validity still needs checking.

## Robustness

When reading, check whether conclusions hold across samples, controls, time windows and identification strategies; when writing, report these tests. Robustness is not an appendix but part of the conclusion. If the author reports only one significant result, readers should ask about other specifications.

## Limitations

First, an unanswerable question; second, unverifiable data; third, invalid identification; fourth, conclusions beyond the sample; fifth, confusion between evidence level and strength; sixth, missing reproduction information. Under these conditions, a study is a clue, not a verdict.

## Reproduction

When writing, provide data, code, variable dictionary, model specification and robustness tables; when reading, check the same list. The goal is not to repeat the author’s conclusion but to let third parties judge the conditions under which it holds.

## Reading and review

Reading research starts by reconstructing the problem, identification, evidence and boundary rather than treating the abstract as the conclusion. Is the question answerable, does the design rule out the main alternatives, does the evidence support magnitude and not only sign, and does the boundary state sample, period and external validity? Writing reverses the order: state the question and testable prediction, then data and identification, then conclusion and failure conditions. Reproduction is not an appendix but part of the argument: data version, code, parameters and seeds belong in the text; without them a reader cannot tell a result from a choice. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures

<figure>
  <svg role="img" aria-labelledby="fig-res-034-1-title fig-res-034-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-1-title">Three steps for reading research</title>
    <desc id="fig-res-034-1-desc">Question answerable, Evidence and ID verifiable, Conclusion scoped. If any of the three steps is missing, the conclusion should be narrowed; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">question → identification → conclusion</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Question</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">answerable</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">scope</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">mechanism</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Evidence and ID</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">verifiable</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">data</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">ID</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Conclusion</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">scoped</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">sample</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">conditions</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Conclusion strength comes from evidence and identification, not tone</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">If any of the three steps is missing, the conclusion should be narrowed; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Question answerable, Evidence and ID verifiable, Conclusion scoped. If any of the three steps is missing, the conclusion should be narrowed; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-034-2-title fig-res-034-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-2-title">Evidence level and strength</title>
    <desc id="fig-res-034-2-desc">Evidence level and strength. High level: Design randomised trial, Strength higher, Use external validity; Low level: Design case study, Strength lower, Use not generalisable. High level does not equal high strength; sample, execution and bias change certainty. Units: qualitative comparison; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">RCT > cohort > case study</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">High level</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Design</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">randomised trial</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Strength</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">higher</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Use</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">external validity</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Low level</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Design</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">case study</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Strength</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">lower</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Use</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">not generalisable</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">High level does not equal high strength; sample, execution and bias change certainty. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Evidence level and strength. High level: Design randomised trial, Strength higher, Use external validity; Low level: Design case study, Strength lower, Use not generalisable. High level does not equal high strength; sample, execution and bias change certainty. Units: qualitative comparison; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-034-3-title fig-res-034-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-3-title">Reading versus writing checks</title>
    <desc id="fig-res-034-3-desc">Reading versus writing checks. Reading: First question, Then identification, Last conclusion; Writing: First question, Then data, Last reproducibility. Reading starts with question and identification; writing with question and data; both return to reproducibility. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Reading</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">First</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">question</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Then</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">identification</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Last</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">conclusion</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Writing</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">First</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">question</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Then</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">data</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Last</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">reproducibility</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Reading starts with question and identification; writing with question and data; both return to reproducibility. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Reading versus writing checks. Reading: First question, Then identification, Last conclusion; Writing: First question, Then data, Last reproducibility. Reading starts with question and identification; writing with question and data; both return to reproducibility. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-034-4-title fig-res-034-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-034-4-title">6 conditions for reproducible research writing</title>
    <desc id="fig-res-034-4-desc">6 conditions for reproducible research writing. Answerable question; Verifiable data; Reproducible method; Credible identification; Complete robustness; Bounded conclusion. If one of the 6 conditions fails, readers cannot judge the boundary; reproducibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check question, data, method and boundaries</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Answerable question</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">scope and mechanism</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Verifiable data</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">source and licence</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Reproducible method</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">code and specification</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Credible identification</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">control/exogenous</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Complete robustness</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">alternatives</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Bounded conclusion</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">sample and conditions</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one of the 6 conditions fails, readers cannot judge the boundary; reproducibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for reproducible research writing. Answerable question; Verifiable data; Reproducible method; Credible identification; Complete robustness; Bounded conclusion. If one of the 6 conditions fails, readers cannot judge the boundary; reproducibility depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-res-034-title p7-res-034-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-res-034-title">Case gain, national trend and replication effect</title>
    <desc id="p7-res-034-desc">10%, 8%, a 2-point gap and an 8% replication average; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">%</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">Case gain</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">10</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">National trend</text>
      <rect x="180.0" y="114" width="168.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="356.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">8</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">Gap</text>
      <rect x="180.0" y="168" width="42.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="230.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">2</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">Replication</text>
      <rect x="180.0" y="222" width="168.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="356.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">8</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: case gain, national trend and replication effect. 10%, 8%, a 2-point gap and an 8% replication average; teaching example, not research results.</figcaption>
</figure>



## Reading checklist

Make failure conditions operational. Do not write “the sample may be small”; write “with fewer than 30 observations the confidence interval exceeds 20% and the result is not used for decisions”. Operational boundaries tell readers when to stop and tell replicators which parameters to record.

## Further check

Before applying “Research Reading and Writing: Question, Evidence and Reproduction”, test the weakest link between “Question and identification” and “Evidence level and strength”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


## Evidence-strength sheet: question, design, control, replication

Separate four things: question, evidence, identification and replication. A local policy moves an indicator from 100 to 110, a 10% gain, while the national indicator moves from 100 to 108 over the same period, a 2-point gap. Without a control and a time series, write only that an improvement was observed in this case.

If the control group changed by only 1%, a 9-point effect is more credible. If a randomised trial replicates at two sites with effects of 10% and 6%, the average is 8%, but external validity still depends on the sample. Design sets the strength of the claim; wording cannot substitute for design.

When writing, downgrade the claim to the level the evidence supports: observation, correlation, causation and generalisation are separate layers. Without a control, do not write 'the policy worked'; without replication, do not write 'it holds generally'; without a mechanism, do not write 'because'.

Refutation: if the effect disappears after adding a control, the claim falls to a common trend; if replication sites point in opposite directions, external validity fails. The residual risk is publication bias and measurement error; unpublished failures are invisible to the reader.

Pre-registration and a pre-analysis plan reduce the risk of choosing results after the fact. If the main outcome, sample and stopping rule are written before data collection, a 10% gain has a defined test. If indicators and samples are switched afterwards, a 2-point gap may be data snooping.

External validity depends on how the sample differs from the target population. A trial in one city, one age group and one implementation intensity will change when replicated nationally. In writing, separate 'in this sample' from 'generalises to'; do not turn a local result into a universal law.

Separate effect size from evidence grade. A 10% case gain is an effect size; having a control and a replication is an evidence grade. A large effect with weak design supports only 'worth further study'; a small effect replicated in a randomised trial may support 'holds in this sample'.

Leave at least three lines in the review: raw data source, control or counterfactual, and replication sites. Without a control, change 'the policy worked' to 'the indicator improved after the policy'; without replication, change 'holds generally' to 'holds in this case'. Downgrading the wording is not conservatism; it aligns the claim with the evidence.

Write the evidence chain in four lines: question, data, identification and replication. The first line asks whether the policy raised the indicator; the second records source and period; the third records the control or counterfactual; the fourth records replication sites and effects. If one line is missing, the conclusion drops a level. With only a before-after comparison, write 'improved after the policy'; with a control but no replication, write 'worked in this case'; with both, write 'holds in this sample'. The grading is not wordplay; it lets the reader see the strength of the evidence at a glance.

When reviewing, check first whether the sample is random, the control is contemporaneous and the indicator was pre-registered. If all three pass, then look at effect size and confidence intervals. If the sample is convenient, the control comes from another region and the indicator was chosen after the fact, a 10% gain is a clue, not a conclusion.

## Boundary case: One case shows improvement: can it prove the policy works?

A locality adopts a policy and its indicator rises from 100 to 110, a 10% gain. If the national indicator rises from 100 to 108 over the same period, the 2-point difference may be a common trend. Without a control, a time series or a check for external shocks, the writer can only say “improvement was observed in this case”. If a randomised trial is replicated at two sites with effects of 10% and 6%, averaging 8%, external validity still needs checking.

The conclusion reverses with a control and pre-registration: if the control group changes only 1%, a 9-point effect is more credible; if the sample covers one city, it still cannot be generalised nationwide. The boundary is that question, evidence, identification and replication are four separate things. The strength of a conclusion is set by design, not by wording.

All numbers are teaching assumptions, not research results.

## Related

- Continue with: Reading Abstracts and a Replication Checklist: Question, Identification, Effect Size and Limits (RES-072), External Validity, Transportability and Heterogeneous Treatment Effects (RES-082).
- Relationship to **RES-024 Evidence Hierarchies and Research Reports**:The parent article gives the module's overall frame; this article isolates “how to judge questions, evidence and boundaries, and make writing reproducible” and turns it into a worked example and explicit conditions.
- Relationship to **RES-031 Regression and Econometrics: Coefficients, Standard Errors and Causality**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how to judge questions, evidence and boundaries, and make writing reproducible”.
- Relationship to **RES-033 Alternative Data and Complex Systems: Signal, Noise and Networks**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how to judge questions, evidence and boundaries, and make writing reproducible”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Reading question: a study has only a case and no control. How far can the conclusion go?
2. Evidence question: randomised trial, cohort study and case report — what evidence levels are they, and how do they rank?
3. Writing question: list three pieces of information needed for reproduction and explain why each is necessary.
4. Explain the causal chain between “Question and identification” and “Evidence level and strength” with the article's framework, and name one observable indicator.
5. In "Research Reading and Writing: Question, Evidence and Reproduction": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. In "Research Reading and Writing: Question, Evidence and Reproduction": List at least three boundary conditions and say which one is most often ignored.
7. In "Research Reading and Writing: Question, Evidence and Reproduction": Construct a counterexample in which the article's conclusion fails; state the conditions it needs.
8. In "Research Reading and Writing: Question, Evidence and Reproduction": If you could keep only one check, which would it be, and how does it prevent the worst error?
9. **Transfer.** Apply the mechanism of "Question and identification" from "Research Reading and Writing: Question, Evidence and Reproduction" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Question and identification" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Source check (advanced).** In "Research Reading and Writing: Question, Evidence and Reproduction", which claim does registered core source [1] ("Fifth Review of the Fund's Data Standards Initiatives") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: Relationship to RES-024 Evidence Hierarchies and Research Reports:The parent article gives the module's overall frame; this article isolates “how to judge questions, evidence and boundaries, and make writing reproducibl…. Using the core concepts of "Research Reading and Writing: Question, Evidence and Reproduction", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is International Monetary Fund, "Fifth Review of the Fund's Data Standards Initiatives" (https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: Relationship to RES-024 Evidence Hierarchies and Research Reports:The parent article gives the module's overall frame; this article isolates “how to judge questions, evidence and boundaries, and make writing reproducible” and turns it into…. In light of the article's core idea: Good research is not “opinion plus data” but a question that can be answered, evidence that can be checked and a conclusion with boundaries.  Also state the boundary or counterexample: Good research is not “opinion plus data” but a question that can be answered, evidence that can be checked and a conclusion with boundaries.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-034-01"></div>

## Advanced review note

As an advanced entry, "Research Reading and Writing: Question, Evidence and Reproduction" should be reviewed by separating mechanism from evidence: confirm the claims and measurement conventions supported by each source (International Monetary Fund; BMJ, 312(7023), 71-72; GRADE Working Group; OpenStax; NIST; OECD), match the figures with the text, and check whether the conclusion exceeds the sample, institutional setting or time window. Record the source version, figure numbers and conditions under which the conclusion could fail so the next editor can reproduce the check. If any source or figure changes, update the corresponding paragraph and refresh the content digest.

## Learning objectives and review path

The registered learning objectives for this entry are collected below so that review can check each one against the text, figures and sources. Every objective should have a corresponding explanation, example or data point in the body rather than a vocabulary definition alone.

- Read a study in four steps: question, evidence, identification and conclusion.
- Distinguish evidence level from evidence strength and avoid treating a case as a general law.
- List 6 conditions for research writing that let readers reproduce and judge boundaries.

For review, tick each objective against its paragraph and supporting figure or source in order; if an objective cannot be matched, tighten the claim or add the missing explanation.

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] International Monetary Fund | Used to check the public concept, institutional or historical background for “research reading and writing”; numerical examples are teaching assumptions, not statistics. |
| [2] BMJ, 312(7023), 71-72 | Used to check the public concept, institutional or historical background for “research reading and writing”; numerical examples are teaching assumptions, not statistics. |
| [3] GRADE Working Group | Used to check the public concept, institutional or historical background for “research reading and writing”; numerical examples are teaching assumptions, not statistics. |
| [4] OpenStax | Used to check the public definition or institutional background for “Question and identification” and “Evidence level and strength”; all worked numbers remain teaching assumptions. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Child employment in services, female (% of female economically active children ages 7-14)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 3, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 4, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 5, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 6, scores in indicated level (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. International Monetary Fund, *Fifth Review of the Fund's Data Standards Initiatives*, International Monetary Fund. https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm
2. David L. Sackett; William M. C. Rosenberg; J. A. Muir Gray; R. Brian Haynes; W. Scott Richardson, *Evidence based medicine: what it is and what it isn't*, BMJ, 312(7023), 71-72. https://pmc.ncbi.nlm.nih.gov/articles/PMC2349778/
3. GRADE Working Group, *GRADE home*, GRADE Working Group. https://www.gradeworkinggroup.org/
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Child employment in services, female (% of female economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.SRV.0714.FE.ZS> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 3, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.3_VNM.LEAR.TEST.5.READ3> (accessed 2026-12-19)
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 4, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.4_VNM.LEAR.TEST.5.READ4> (accessed 2026-12-19)
10. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 5, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.5_VNM.LEAR.TEST.5.READ5> (accessed 2026-12-19)
11. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 6, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_VNM.LEAR.TEST.5.READ6> (accessed 2026-12-19)
