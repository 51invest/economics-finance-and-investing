---
lang: en
title: A Reproducible Research Workflow
slug: reproducible-research-workflow
summary: Reproducibility is not “the code ran once”; it means another person can take the data version, code, environment and documentation and recompute the same table with one command. It guarantees recomputation, not correctness.
---


## Research question

A monthly analysis has 36 monthly records, one of which has a missing value. The author drops the missing month, keeps 35 rows, and reports a mean of 4.2% and a median of 4.1%. Another analyst handles the same month in a spreadsheet and gets a mean of 4.3%. The gap is 0.1 percentage points, but a reader cannot tell which rule was used. The question is what a minimum reproducible workflow needs, how to verify that someone else can recompute the result, and what reproducibility cannot guarantee.

## Data

Suppose a small monthly project with a read-only raw file and scripted analysis.

| Artifact | Definition | Unit | Frequency | Period | Example (hypothetical) | License |
| --- | --- | --- | --- | --- | --- | --- |
| Raw file | Read-only, with source and hash | Rows | Monthly | 36 months | 36 rows × 3 columns | Not applicable |
| Clean data | Missing values handled per the decision log | Rows | Monthly | Same period | 35 rows | Not applicable |
| Code and environment | Script plus pinned dependencies | Files | Each run | Same period | 1 script + 1 lockfile | Not applicable |
| Results table | Mean, median, sample size | % or rows | Each run | Same period | 4.2 / 4.1 / 35 | Not applicable |

## Method and assumptions

Stages: acquire, clean, analyse, validate, archive. Acquisition saves the raw file, source, date, licence and hash, and never overwrites it. Cleaning scripts handle missing values, outliers and transformations; every deletion, imputation or recode goes into a decision log, and outputs go to a separate directory. Analysis reads only clean data and writes the results table. Validation checks row counts, missingness, summary statistics and expected outputs, with unit and end-to-end tests for key calculations. Archiving pins the code, data version, dependencies and run command. Code and documentation go under version control; data and credentials do not. Record the system, language, package versions and random seeds, run every step with one command, and check before each merge. The key assumptions: raw data were not modified, scripts cover every manual step, dependencies can be rebuilt, and outputs are documented. If any fails, “reproducible” means only “it ran on my machine”. The checklist below is a synthesis of common practice, not a description of this site's pipeline. Our snapshots record input byte size, SHA-256 and retrieval time, and derived output lives under data/snapshots/<date>/; a missing value makes a script fail rather than entering a decision log. The site has no run.sh and no unit or end-to-end tests of the numeric calculations; existing checks cover register consistency and page behaviour. Do not read this checklist as something the site already does.

## Results

The raw file has 36 rows and the clean file 35; the table reports a mean of 4.2%, a median of 4.1% and n = 35. A clean-environment rerun using the README and lockfile reproduces the same table and checksums in about 12 seconds. The spreadsheet gives a mean of 4.3% because it uses a different missing-month rule; the code is not wrong, but the rule is invisible. Reproducibility comes from the chain of data, code, environment, documentation and validation.

<figure>
  <svg role="img" aria-labelledby="fig-pipe-title fig-pipe-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-pipe-title">The reproducibility chain from raw files to result table</title>
    <desc id="fig-pipe-desc">Three boxes joined left to right by arrows. The first holds the raw file, thirty-six rows by three columns with source and hash; the second the cleaned data, thirty-five rows with missing-data decisions logged; the third the result table, 4.2 mean, 4.1 median and n of 35. A note below records that the script and dependency lock are stored with every run.</desc>
    <rect x="60" y="70" width="96" height="52" fill="var(--accent)" opacity="0.35"></rect>
    <rect x="186" y="70" width="96" height="52" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="312" y="70" width="68" height="52" fill="var(--gold)" opacity="0.5"></rect>
    <line x1="156" y1="96" x2="182" y2="96" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="182,89 190,96 182,103" fill="var(--muted)"></polygon>
    <line x1="282" y1="96" x2="304" y2="96" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="304,89 312,96 304,103" fill="var(--muted)"></polygon>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="60" y="20">Reproducibility chain (teaching example)</text>
      <text x="66" y="90">raw file</text>
      <text x="66" y="106">36 × 3</text>
      <text x="192" y="90">cleaned data</text>
      <text x="192" y="106">35 rows</text>
      <text x="318" y="90">results</text>
      <text x="318" y="106">4.2 / 4.1 / 35</text>
      <text x="64" y="140">source + SHA-256</text>
      <text x="188" y="140">rules in decision log</text>
      <text x="316" y="140">mean / median / n</text>
      <text x="60" y="176">alongside: 1 analysis script + 1 dependency lock per run</text>
    </g>
  </svg>
  <figcaption>Figure 1: the teaching chain - a read-only raw file of 36 rows × 3 columns with a hash, 35 rows after logged missing-data decisions, and a result table of mean 4.2, median 4.1 and n = 35, with the script and dependency lock saved at every run. Box sizes show the order of stages only and carry no scale.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Robustness

Rebuild dependencies in a clean environment and rerun; delete an input, rename a column or change a unit (for units and statistical definitions see the main article Data Units and Statistical Definitions, RES-001) to confirm the pipeline fails clearly; compare outputs by checksum; ask someone who did not build the analysis to rerun from the README. If outputs differ, check the data version, missing-data rule, software version and rounding before changing the conclusion. Failure conditions: manual edits, undocumented filters, post-publication revisions, dependency drift and licence limits.

## Limitations

Reproducible is not correct: the same pipeline can reliably reproduce a biased sample, a wrong definition or a wrong model. Confidential data may be rerunnable only by trusted users, and public reproduction may be licence-limited. Software decays, and documentation can omit steps. The numbers are hypothetical and do not describe a real project.

## Reproduction

A suggested layout: `data/raw/`, `data/clean/`, `src/` and `outputs/`, with `README.md`, `environment.lock` and `run.sh` at the root. The README records source, access date, licence, version or hash, run command, expected outputs, runtime and limitations; `run.sh` runs cleaning, analysis, tests and checks with one command; the results table carries a generation time and input hash.

The ONS guidance treats version control, testing, peer review, data management and automation as components of a reproducible pipeline: version control keeps an audit trail of changes, testing checks that the code does what it should and can be run again, peer review checks the analysis is fit for purpose, and automation runs the tests before each merge [1].

The NIST Research Data Framework defines reproducibility as repeating the analysis using the same tools and materials — documented metadata, code and data [2].

## Strength of conclusions

A documented workflow lets another analyst recompute it, but does not prove the sample representative, the method right or the conclusion causal. “Reproducible” answers “can it be recomputed”; “valid” answers “should it be believed”, and the two claims are separate. The 36 rows, 35 rows, 4.2%, 4.1%, 4.3% and about 12 seconds are all hypothetical.

<!-- kp-supplement:start -->
## Knowledge-point review

### application programming interfaces

**Definition**: An API is a programmatic interface to a data service, defining endpoints, parameters, authentication, pagination and rate limits.

**Mechanism**: APIs use keys, quotas and formats; pagination, retries and caching affect completeness and cost, and version changes can break pipelines.

**Example**: For example, a REST API pulls prices by date and ticker with token authentication and paging.

**Boundary**: An API is not a stable database; throttling, field changes, outages and revoked access cause gaps, and real-time and revision conventions differ, so calls and errors must be logged.

### data files

**Definition**: Data files are structured storage such as CSV, JSON, Parquet, Excel and database exports.

**Mechanism**: Format affects types, compression, speed and schema; encoding, delimiters and nesting cause parsing errors.

**Example**: For example, CSV is readable but loses types, Parquet is columnar and compressed for large data, and JSON suits nesting.

**Boundary**: A file is not a neutral container; encoding, formula injection, hidden rows and conversion change data, Excel truncates precision, and schema and encoding checks are needed.

### data cleaning

**Definition**: Cleaning fixes types, duplicates, missing values, formats, units and outliers so data can be analysed.

**Mechanism**: It includes standardising dates and codes, deduplication, missing handling, unit conversion and outlier flags; rules should be reproducible and documented.

**Example**: For example, converting “1,234 yuan” to 1234 and unifying tickers and date formats.

**Boundary**: Cleaning is not arbitrary editing; over-cleaning removes real extremes, imputation invents information, inconsistent rules create incomparable data, and raw data should be preserved.

### data validation

**Definition**: Validation checks whether data satisfy schema, ranges, uniqueness, completeness and cross-source consistency.

**Mechanism**: Rules include types, non-null, primary-key uniqueness, value ranges and reconciliation; failures should block or alert, not pass silently.

**Example**: For example, prices are non-negative, dates unique, and turnover roughly matches volume times price.

**Boundary**: Validation is not one-time; loose rules miss errors, strict rules block valid data, cross-source conflicts need precedence, and validation cannot catch semantic errors.

### data versioning

**Definition**: Versioning records the state of data, code and configuration over time for reproducibility, rollback and audit.

**Mechanism**: Snapshots, hashes, timestamps and repositories can version; point-in-time data also needs revisions and availability timing.

**Example**: For example, saving daily price snapshots with code commits reproduces a backtest.

**Boundary**: Versioning is not simple backup; storage, retention and privacy matter, overwrites lose history, and inconsistent versions cause look-ahead and irreproducibility.

### automated updates

**Definition**: Automated updates pull, clean, validate and load data on schedule or events to keep it current.

**Mechanism**: Updates need incremental logic, idempotency, retries, alerts and backfills; scheduling depends on release calendars and upstream availability.

**Example**: For example, after each close prices load automatically, failures alert and retry, and missing days are backfilled.

**Boundary**: Automation is not unattended; upstream changes, time zones and holidays create gaps, duplicate writes corrupt data, and silent failure is worse than downtime.

### scripts and reproducibility

**Definition**: Scripts encode data acquisition, cleaning, analysis and output as repeatable code with parameters, logging and error handling.

**Mechanism**: Scripts should be idempotent, configurable, log inputs and outputs and set seeds; version control and tests ensure reproducibility.

**Example**: For example, a script pulls a date range, cleans and reports, producing the same result on rerun.

**Boundary**: Scripts are not one-off code; hard-coded paths, hidden state and missing logs break reproducibility, and randomness and external dependencies change output.

### configuration and dependencies

**Definition**: Configuration is external parameters such as paths, dates, API keys and model settings; dependencies are libraries, versions and system environment.

**Mechanism**: Config should be separate from code, secrets stored in environment or managers, dependencies locked, and environments reproduced with containers or virtualenvs.

**Example**: For example, an .env file stores API keys and a lockfile pins pandas.

**Boundary**: Configuration is not minor; hard-coded keys leak, dependency drift changes results, environment differences and unpinned versions cause “works on my machine” failures.
### Data and institutional check: reproducibility

Before using "reproducibility" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns version control.

Third, the institutional boundary. data management is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: reproducibility

Learning "reproducibility" should not stop at a definition. The real exercise is to separate it from "version control": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "data management" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of reproducibility still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind version control reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "reproducibility" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "version control" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (RES-M12)

This module registers 8 knowledge points: application programming interfaces; data files; data cleaning; data validation; data versioning; automated updates; scripts and reproducibility; configuration and dependencies. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- application programming interfaces (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- data files (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- data cleaning (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- data validation (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- data versioning (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- automated updates (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- scripts and reproducibility (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- configuration and dependencies (linked articles: RES-008, RES-029): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Data Lineage: Revisions, Missingness, and Pipeline Audits (RES-043), FRED vintage replication: how revisions change conclusions (RES-048), Missing Data, Revisions and Point-in-Time Data: Missing Mechanisms and Availability Bias (RES-060).
- Required prerequisite: Data Units and Statistical Definitions (RES-001).
- Related reading: Frequency and Time Alignment (RES-003), Seasonal Adjustment and Revisions (RES-004).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 324" width="100%">
    <title id="fig-batch-chain-title">A Reproducible Research Workflow: mechanism chain</title>
    <desc id="fig-batch-chain-desc">A Reproducible Research Workflow — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A Reproducible Research Workflow: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproducibility</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">is not “the code…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproducibility</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is not “the</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">code ran once”;</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">it means another</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> person can…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">suggested layout…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">suggested</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">layout: data/raw</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">/, data/clean/,</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">src/ and outputs…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Data</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a small</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">monthly project…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a small</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">monthly project</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">with a read-only</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> raw file and</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">scripted analysi…</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reading order: test the problem, then the mechanism, then whether the judgment overreaches.</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">If a middle step lacks evidence, later conclusions are hypotheses, not facts.</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Structural illustration, not a new data chart; sample is the article's own argument.</text>
    <text x="14" y="316" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary: 3/4 conditions must hold (illustrative); sample: teaching assumption; units: conditions</text>
</svg>
  <figcaption>Figure 2: A Reproducible Research Workflow — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.; sample: teaching assumption (RES-008); units: as labelled in the figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">A Reproducible Research Workflow: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A Reproducible Research Workflow: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproducible is not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">correct: the same pipeline</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">can reliably reproduce a</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">biased sample, a wrong…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A monthly analysis has 36</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">monthly records, one of</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">which has a missing value.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: A Reproducible Research Workflow — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">A Reproducible Research Workflow: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A Reproducible Research Workflow: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproducibility is</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not “the code ran…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproducible is not</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">correct: the same…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A monthly analysis has 36</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">monthly records, one of which…</text>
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
  <figcaption>Figure 4: A Reproducible Research Workflow — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. A script overwrites `data/raw.csv` on every run. What is wrong, and how should it be changed?
2. What should a README record so someone else can rerun the analysis?
3. A rerun matches the paper's table but uses a different missing-data rule. Is that reproducible? How should it be reported?
4. In 100 words, state the core metric in "A Reproducible Research Workflow", including its denominator and unit.
5. Write "reproducibility" and "version control" as observable variables and name the time gap between them.
6. Find one rule change in "data management" and explain how it changes sample coverage.
7. In "A Reproducible Research Workflow": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "A Reproducible Research Workflow": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "A Reproducible Research Workflow": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. In "A Reproducible Research Workflow": **Source comparison.** Compare source [1], Quality assurance of code for analysis and research, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "A Reproducible Research Workflow". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "A Reproducible Research Workflow", which claim does registered core source [1] ("Quality assurance of code for analysis and research") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Data Units and Statistical Definitions (RES-001). Using the core concepts of "A Reproducible Research Workflow", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Raw data should be read-only; the script should write to a derived directory such as `data/clean/` and keep the raw hash. Overwriting destroys the audit trail and hides which data version produced the result.

**2.** Data source and access date, licence, version or hash, dependency versions, run command, expected outputs, runtime and known limitations.

**3.** It is computationally repeatable but inconsistent with the documented method; record the rule, explain the difference, and recompute the paper's result.

**12.** Reference answer: source [1] is Office for National Statistics (Best Practice and Impact), "Quality assurance of code for analysis and research" (https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Data Units and Statistical Definitions (RES-001). In light of the article's core idea: Example: For example, a REST API pulls prices by date and ticker with token authentication and paging. Also state the boundary or counterexample: Example: For example, a REST API pulls prices by date and ticker with token authentication and paging. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [3][4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-RES-008-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Office for National Statistics (Best Practice and Impact) | The guidance treats version control, testing, peer review, data management and automation as parts of reproducible analytical pipelines; version control keeps an audit trail, tests verify that code works as expected and can be repeated, peer review checks that analysis is fit for purpose, and automation runs tests before every merge. |
| [2] National Institute of Standards and Technology | The NIST Research Data Framework defines reproducibility as the ability to replicate data using the same tools, such as documented metadata, code, methods and instruments, and stresses the role of metadata, data management and sharing across the data lifecycle. |
| [3] NIST | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [4] World Bank | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] NIST | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] OECD | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Child employment in manufacturing (% of economically active children ages 7-14)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Automated teller machines (ATMs) (per 100,000 adults)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Female share of employment in senior and middle management (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Tajikistan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, New Zealand to Timor-Leste (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Office for National Statistics. “Quality assurance of code for analysis and research.” Open Government Licence v3.0. <https://best-practice-and-impact.github.io/qa-of-code-guidance/intro.html> (accessed 2026-10-30)
2. National Institute of Standards and Technology. “NIST Research Data Framework (RDaF), NIST SP 1500-18r2.” License unknown. <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html> (accessed 2026-10-30)
3. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/> (accessed 2026-11-25)
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/> (accessed 2026-11-25)
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/> (accessed 2026-11-25)
6. OECD. *OECD data*. OECD. <https://www.oecd.org/> (accessed 2026-11-25)
7. World Bank. *Child employment in manufacturing (% of economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.MNF.0714.ZS> (accessed 2026-12-19)
8. World Bank. *Automated teller machines (ATMs) (per 100,000 adults) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FB.ATM.TOTL.P5> (accessed 2026-12-19)
9. World Bank. *Female share of employment in senior and middle management (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SL.EMP.SMGT.FE.ZS> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, USAID to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_TJK.BAS.AID.USAID> (accessed 2026-12-19)
11. World Bank. *International aid disbursed to total education, New Zealand to Timor-Leste (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_TLS.TOT.AID.NZL> (accessed 2026-12-19)
