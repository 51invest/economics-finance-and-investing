---
lang: en
title: "Data Versioning, Pipelines and Reproducible Experiments"
slug: data-versioning-pipelines-and-reproducible-experiments
summary: "Reproduction is not rerunning a notebook; it means fixing data, code, environment and random seeds so every step is auditable."
---

## Definition

A **data version** is an immutable identifier for the content and structure of data at a point in time, often a hash, snapshot or repository tag. A **pipeline** is an executable flow linking ingestion, validation, transformation, modelling and output. A **reproducible experiment** uses the same inputs, code, environment and random seed to obtain the same or explainable result. Raw data should be read-only, cleaned and derived data should be rebuildable, and outputs should carry a run record.

## Intuition

Reproducing an experiment is cooking the same dish from a recipe: ingredient lots, heat, pans and order must be recorded, or you cannot explain why the taste changed. Data version is the ingredient lot, the code commit is the heat and steps, the runtime environment is the pan, and the random seed is the order of operations. Saving only the final report, without ingredients and steps, leaves no way to tell whether the recipe worked or the run happened to succeed. Reproducibility is not 'it runs again'; it is 'another person on another machine can reach the same conclusion from the record'.

## Mechanism

A minimal pipeline has five stages: ingestion records source, time and checksum; validation checks schema, missingness, duplicates, ranges and units; transformation writes each step as a function and saves intermediate tables; modelling fixes random seeds and hyperparameters; output saves results, logs and an environment lock file. CI can rerun tests and a small sample on every commit, and data-drift monitoring compares distributions and key statistics. The audit record must answer which data, code version and environment produced the result [1][2].

## Worked example

Suppose a monthly sales table has one million rows and the raw file hash is A; cleaning removes 2% duplicates and fills 0.5% missing values, producing derived hash B; the model output is C. If the supplier reissues the same month's file, the hash becomes A' even though only three rows differ, and the checksum flags the change. If the environment moves from Python 3.11 to 3.12, a floating-point library change can alter the last decimals; a lock file locates the difference. If the random seed is unfixed, cross-validation scores can move 0.3 percentage points, so a model 'improvement' cannot be judged. These are teaching examples.

## Second worked example: data version and metric drift

Suppose a study trains on the September 2026 data version with 1,000 observations and gets AUC 0.80; the October version adds 100 observations, mostly new customers, and AUC falls to 0.78. Looking only at the final report suggests model decay; rerunning with the data version pinned shows AUC 0.80 on the old version, so the difference comes from sample composition, not code. If the default rate in the new sample rises from 5% to 8% while the threshold is unchanged, recall rises and precision falls; the model did not become better or worse, the distribution changed. The record must include the data hash, sample period, preprocessing version, random seed and metric definition; without any one, the 0.80-versus-0.78 gap cannot be explained. These are teaching assumptions.

## Boundary and common mistakes

First, running once is not reproducibility: without fixed data and environment, another machine can differ. Second, hidden notebook state makes 'run all' disagree with current output; execute in order or use scripts. Third, when version control stores code but not large data, record snapshots and checksums separately. Fourth, licences and privacy may block sharing raw data; provide synthetic samples or access controls. Fifth, reproduction proves the result can be recomputed, not that the data are correct or the method valid.

## Failure modes

The first failure is reproducing an old result with the latest data: once data updates, samples, features and labels change, so the result naturally differs. The second is relying on hidden notebook state: cells run in a different order, variables are overwritten, and a restart changes the answer; write the pipeline as a script that runs from scratch. The third is leaving seeds and environment unpinned: the same code can produce different results under different library versions or parallelism. The fourth is data leakage: using future information in preprocessing, or overlapping train and test sets, inflates metrics and cannot be reproduced. The fifth is recording only successes: deleted outliers, temporary parameter changes and abandoned models are part of understanding the result.

## Three checks

First, is the data version uniquely identified by a hash or snapshot, with sample period and preprocessing fixed? Second, can the code rerun from an empty environment in one command, with seeds, dependency versions and parallelism recorded? Third, are metric definitions, test set and benchmark written down, and has leakage been checked? Only after all three can you speak of 'reproduction'; otherwise it is just 'it ran this time'.

## Adjacent concepts and a counterexample

Reproducibility is easily confused with repeatability and replicability. Reproducible means the same team with the same data and code gets the same result; repeatable means another team with new data or a new experiment reaches a consistent conclusion; replicable means an independent study with the same design gets the same result. The evidence strength differs and they are not substitutes. A counterexample is 'the code runs, so it is reproducible': if the data version is unpinned, seeds unrecorded and dependencies drift, another machine gives a different result; running once is not reproducibility. Another is 'the same result means replication succeeded': if two studies share the same biased data, the same result only proves data alignment, not robustness. Distinguish data reproduction, code reproduction and conclusion replication, and record failures and deviations.

## Scope and limits

This data-versioning and reproducibility framework applies to research with snapshotable data, lockable dependencies, recordable seeds and containerisable environments. If data cannot be shared under licence, experiments need specialised hardware, or results depend on live market state, full reproduction may be infeasible. It does not apply to treating a code repository as a data version, nor to proving robustness with one successful run. Pin the data snapshot and dependencies, record seeds and environment, and rerun in an independent directory; reproducibility is not replicability.

Finally, licence-restricted data should at least keep a synthetic sample and checksums so external researchers can reproduce the code path.

Also label the data licence and version.

## Related

- Continue with: Pre-Registration, Replication Packages and Reproducibility Checks (RES-081).
- RES-008 A Reproducible Research Workflow: adjacent main article; read it before this supplement.
- RES-003 Frequency and Time Alignment: adjacent main article; read it before this supplement.
- RES-004 Seasonal Adjustment and Revisions: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses Office for National Statistics (Best Practice and Impact), National Institute of Standards and Technology, NIST Physical Measurement Laboratory to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

## Research question

Data versions, pipelines and reproducible experiments ask “can the same research question produce the same result on another machine or another day?” If not, the conclusion is not stable evidence.

## Data

Record raw data, retrieval time, version, cleaning rules, missing-value handling, sample filters and licence. Source revisions or definition changes must leave a difference record; do not overwrite the old version.

## Method

Split retrieval, cleaning, features, modelling and evaluation into steps with inputs; record parameters, random seeds, dependency versions and output digests at each step. Identify versions by content hash, not filename.

## Results

Report point estimates, intervals, sample sizes and failed runs together; reporting only successful runs hides selection bias. A reproducible experiment should rerun from raw data in a clean environment.

## Robustness and limitations

Change time windows, samples, parameters and random seeds; check whether direction and magnitude hold. If results are sensitive to reasonable changes, state a conditional conclusion.

## Reproduction checklist

Keep the environment lockfile, data version, scripts, parameters, random seeds and output hashes; have another person or machine rerun the checklist at least once.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Data Versioning, Pipelines and Reproducible Experiments: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Data Versioning, Pipelines and Reproducible Experiments — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Data Versioning, Pipelines and Reproducible Experiments: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction is</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">not rerunning a…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction is</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not rerunning a</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">notebook; it</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">means fixing</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">data, code…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">data version is…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">data version is</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">an immutable</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">identifier for</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the content and…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a monthly</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> sales table has…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">monthly sales</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">table has one</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">million rows</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and the raw…</text>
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
  <figcaption>Figure 1: Data Versioning, Pipelines and Reproducible Experiments — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Data Versioning, Pipelines and Reproducible Experiments: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Data Versioning, Pipelines and Reproducible Experiments: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, running once is not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reproducibility: without</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fixed data and environment,</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">another machine can differ.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, running once is not</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reproducibility: without</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">fixed data and environment,</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">another machine can differ.…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Data Versioning, Pipelines and Reproducible Experiments — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Data Versioning, Pipelines and Reproducible Experiments: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Data Versioning, Pipelines and Reproducible Experiments: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction is not</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rerunning a notebook…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, running once</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is not reproducibilit…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, running once is not</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reproducibility: without fixed…</text>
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
  <figcaption>Figure 3: Data Versioning, Pipelines and Reproducible Experiments — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-029-data-versioning-pipelines-and-reproducible-experiments-example-title fig-029-data-versioning-pipelines-and-reproducible-experiments-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-029-data-versioning-pipelines-and-reproducible-experiments-example-title">Three-row worked example: Data version change: AUC and sample mix</title>
    <desc id="fig-029-data-versioning-pipelines-and-reproducible-experiments-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Old-version AUC</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.80</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">2026-09 version, 1,000 rows</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">New-version AUC</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">0.78</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">2026-10 version, 1,100 rows</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Sample default rate</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">5% → 8%</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">New customers changed the distribution</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：A lower AUC is not automatically model decay; check data version and sample mix。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: why does a runnable notebook not prove reproducibility?
2. **Calculation:** Calculation: one million raw rows, remove 2% duplicates and fill 0.5% missing values. About how many rows remain?
3. **Boundary:** Boundary: when licensing limits data sharing, how can reproduction and privacy both be preserved?
4. In 100 words, state the core metric in "Data versions, pipelines, and replication experiments", including its denominator and unit.
5. Write "Raw, cleaned, derived and output" and "Pipelines and validation" as observable variables and name the time gap between them.
6. Find one rule change in "Environment, seeds and audit" and explain how it changes sample coverage.
7. In "Data Versioning, Pipelines and Reproducible Experiments": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Data Versioning, Pipelines and Reproducible Experiments": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Data Versioning, Pipelines and Reproducible Experiments": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Raw, cleaned, derived and output" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. In "Data Versioning, Pipelines and Reproducible Experiments": **Source comparison.** Compare source [1], Quality assurance of code for analysis and research, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
12. **Source check (advanced).** In "Data Versioning, Pipelines and Reproducible Experiments", which claim does registered core source [1] ("Quality assurance of code for analysis and research") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: RES-008 A Reproducible Research Workflow: adjacent main article; read it before this supplement. Using the core concepts of "Data Versioning, Pipelines and Reproducible Experiments", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Because data version, dependencies and random seeds are not fixed; hidden state, library versions and machine differences change results.

**2.** Removing 20,000 leaves 980,000; filling missing values does not change row count, so about 980,000 remain if missing rows are kept.

**3.** Provide synthetic samples, access controls, checksums and a remote execution environment; allow code and results to be checked without exposing raw data.

**12.** Reference answer: source [1] is Office for National Statistics (Best Practice and Impact), "Quality assurance of code for analysis and research" (https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: RES-008 A Reproducible Research Workflow: adjacent main article; read it before this supplement. In light of the article's core idea: A data version is an immutable identifier for the content and structure of data at a point in time, often a hash, snapshot or repository tag.  Also state the boundary or counterexample: A data version is an immutable identifier for the content and structure of data at a point in time, often a hash, snapshot or repository tag.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-029-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Office for National Statistics (Best Practice and Impact) | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Data Versioning, Pipelines and Reproducible Experiments"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] National Institute of Standards and Technology | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Data Versioning, Pipelines and Reproducible Experiments"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] NIST Physical Measurement Laboratory | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Data Versioning, Pipelines and Reproducible Experiments"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Final consumption expenditure (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “National assessment for learning outcomes in Moldova, grade 9, mean competency (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “PASEC in Madagascar, CM2, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “SACMEQ in Mozambique, grade 5, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “PASEC in Mauritania, grade 5, Mathematics (mean score)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Office for National Statistics. *Quality assurance of code for analysis and research*. Office for National Statistics (Best Practice and Impact). Open Government Licence v3.0. <https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html> (accessed 2026-10-30)
2. National Institute of Standards and Technology. *NIST Research Data Framework (RDaF), NIST SP 1500-18r2*. National Institute of Standards and Technology. U.S. Government work (public domain), 17 U.S.C. §105. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html> (accessed 2026-10-30)
3. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. U.S. Government work (public domain), 17 U.S.C. §105. <https://www.nist.gov/pml/owm/metric-si/si-units> (accessed 2026-11-21)
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Final consumption expenditure (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/NE.CON.TOTL.ZS> (accessed 2026-12-19)
8. World Bank. *National assessment for learning outcomes in Moldova, grade 9, mean competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MDA.LEAR.TEST.9.MEAN> (accessed 2026-12-19)
9. World Bank. *PASEC in Madagascar, CM2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MDG.PASEC.CM2.MAT> (accessed 2026-12-19)
10. World Bank. *SACMEQ in Mozambique, grade 5, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MOZ.SACMEQ.TEST.6.MAT> (accessed 2026-12-19)
11. World Bank. *PASEC in Mauritania, grade 5, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_MRT.PASEC.5.MAT> (accessed 2026-12-19)
