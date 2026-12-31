---
lang: en
title: "Behavior, Experiments and Public Services"
slug: behavior-experiments-and-public-services
summary: "Behavioral economics corrects the standard model with observable biases, while experiments and public services turn those biases into testable, retractable policy tools."
---


## Definition

**Behavioral economics** studies how actual decisions depart from the standard rational model when attention, memory, risk perception and social comparison are limited; **experimental evaluation of public services** uses randomized or quasi-experimental designs to test whether an intervention actually changed outcomes[1][3]. It does not treat “irrationality” as a moral verdict; it writes observable deviations as testable mechanisms.

## Intuition

For the same retirement savings scheme, participation can differ a lot between a form that is automatically ticked “join” and one that requires an active opt-in. People did not suddenly love saving; the default lowered the cost of deciding. Behavioral interventions often draw power from small arrangements rather than larger subsidies.

## Formal expression

### Bounded rationality

**Bounded rationality** means decision-makers cannot exhaust all options because of limited attention, computation, time and information. Common patterns include comparing only salient dimensions, inertia around defaults, confusing nominal with real changes, and asymmetric responses to losses and gains[3].

### Preferences

Preferences are not fixed: the standard consumption model treats preferences as given and maximizes utility subject to a budget constraint[2]; behavioral economics shows that a **reference point** changes gain-loss judgments, **framing** changes the effect of the same information, and **present bias** makes immediate payoffs loom larger[1]. Analysis should state the object, time scale and reference point.

### Experiments

A **randomized controlled trial (RCT)** assigns units randomly to treatment and control and estimates the effect from the difference in outcomes. The following design checklist is this article's methodological summary: pre-specify the sample, randomization unit, primary outcome, statistical power and stopping rules; observational designs must address selection and omitted variables.

### Behavioral interventions

**Behavioral interventions** include defaults, simplification, reminders, social-norm feedback and commitment devices. They change the decision environment rather than issuing commands; effects are context-dependent, and one successful trial cannot be copied directly to another population[3].

### Health and public services

In health and public services, behavioral tools are used to raise enrollment, appointment attendance, medication adherence and screening uptake. Evaluation must look at outcomes, equity—whether only the already-motivated are helped—and persistence[3][4]; these three dimensions are this article's summary, and concrete indicators depend on the program.

## Conditions and limits

1. A behavioral bias must be independently measurable; a story about “why” is not causal evidence.
2. RCT external validity depends on sample, setting and implementation; success in one city does not imply success in another.
3. Interventions can trigger substitution or equity problems; these risks must be specified in advance, not selected after the fact.
4. Public-service ethics and privacy are stricter than in ordinary marketing experiments; randomization and data use need lawful authority.

## Worked example

Suppose a retirement savings scheme is rolled out in two communities: A uses “enrolled by default, may opt out”; B uses “not enrolled by default, must opt in”. Other conditions are similar; the numbers are teaching assumptions.

| Arrangement | Default | Participation |
| --- | --- | ---: |
| Community A | Enrolled | 85% |
| Community B | Not enrolled | 55% |

The gap is 30 percentage points, but it is not yet a causal effect of the default. Population, income and outreach may differ; if they do, selection bias may explain the gap. Even a genuine effect requires checking whether new participants keep contributing, choose suitable products and can exit easily.

## Chart

<figure>
  <svg role="img" aria-labelledby="fig-eco-030-chain-title fig-eco-030-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-eco-030-chain-title">Behavior, Experiments and Public Services: three-stage chain</title>
    <desc id="fig-eco-030-chain-desc">Bounded rationality and preferences: Biases come from attention, defaults and social norms; Experimental identification: Random assignment separates cause from correlation; Intervention and equity: Check coverage, cost and side effects before rollout</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Bounded rationality and preferences</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Biases come from attention, defaults and social norms</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Experimental identification</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Random assignment separates cause from correlation</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Intervention and equity</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Check coverage, cost and side effects before rollout</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Behavior, Experiments and Public Services — Bounded rationality and preferences → Experimental identification → Intervention and equity. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Common mistakes

**Behavioral economics proves everyone is irrational.** It studies systematic deviations under specific conditions, not a blanket label; many decisions remain consistent with the rational model.

**One successful trial justifies national rollout.** External validity, implementation capacity and equity must be retested; replication failures are common in behavioral interventions.

<!-- kp-supplement:start -->
## Knowledge-point review

### bounded rationality

**Definition**: Bounded rationality means decision-makers face limits on information, time, computation and attention and rely on heuristics rather than full optimisation.

**Mechanism**: Heuristics cut cognitive cost but create systematic biases; framing, defaults, availability and emotion shape choices.

**Example**: For example, faced with complex insurance terms, consumers often take the default or compare only premiums and ignore coverage.

**Boundary**: Bounded rationality is not stupidity; heuristics can work in familiar settings, and experimental contexts differ from real high-stakes decisions, limiting extrapolation.

### constructed preferences

**Definition**: In behavioural economics, preferences are not always fixed and revealed, but constructed in elicitation, framing and social context.

**Mechanism**: Loss aversion, reference points, defaults and comparisons change valuations; the same outcome is judged differently under different descriptions.

**Example**: For example, the same surgery framed as 90 percent survival or 10 percent mortality can produce different patient choices.

**Boundary**: Constructed preferences do not deny real needs; instruments, incentives and context create artefactual differences, and policy cannot use nudges to replace informed consent.

### experiments

**Definition**: Experiments identify causal effects by randomly assigning treatment and controlling conditions, in labs, fields or natural settings.

**Mechanism**: Randomisation balances observed and unobserved differences; sample, compliance, attrition and external validity shape conclusions.

**Example**: For example, randomly sending energy-saving tips to some households and comparing usage estimates the tip's causal effect.

**Boundary**: Experiments are not universal; small samples, strategic behaviour, ethics and short windows limit results, and lab behaviour may not transfer to real markets.

### behavioural interventions

**Definition**: Behavioural interventions use defaults, reminders, simplification, social norms or commitments to change choice architecture without large economic incentives.

**Mechanism**: They work by cutting friction and attention costs; effects depend on the behaviour, group and continued exposure, and may decay or backfire.

**Example**: For example, automatic pension enrolment raises participation, but default funds and contribution rates also determine final saving.

**Boundary**: Nudges are not neutral; defaults can be manipulated, effects are heterogeneous, and state capacity, transparency and accountability decide whether to use them.

### health and public services

**Definition**: Health and public services involve asymmetric information, externalities, equity and supply constraints, so ordinary market pricing is insufficient.

**Mechanism**: Insurance pools, physician incentives, waiting times, quality regulation and prevention shape outcomes; payment methods affect over-treatment and selection.

**Example**: For example, fee-for-service may encourage extra tests, while capitation may skimp on needed care without quality safeguards.

**Boundary**: Public services cannot be judged by efficiency alone; access, equity, trust and long-run health matter, and both markets and state provision can fail.
### Data and institutional check: behavioral economics

Before using "behavioral economics" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns bounded rationality.

Third, the institutional boundary. randomized controlled trial is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: behavioral economics

Learning "behavioral economics" should not stop at a definition. The real exercise is to separate it from "bounded rationality": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "randomized controlled trial" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of behavioral economics still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind bounded rationality reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "behavioral economics" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "bounded rationality" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: bounded rationality, constructed preferences, experiments

| Check | Question | Failure signal |
| --- | --- | --- |
| bounded rationality | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| constructed preferences | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| experiments | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (ECO-M20)

This module registers 5 knowledge points: bounded rationality; constructed preferences; experiments; behavioural interventions; health and public services. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- bounded rationality (linked articles: ECO-030, ECO-046, ECO-057): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- constructed preferences (linked articles: ECO-030, ECO-046, ECO-057): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- experiments (linked articles: ECO-030, ECO-046, ECO-057): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- behavioural interventions (linked articles: ECO-030, ECO-046, ECO-057): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- health and public services (linked articles: ECO-030, ECO-046, ECO-057): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

### Knowledge check record (ECO-M20)

For each point below, record the definition source, its link to neighbouring points and one reproducible example, then compare wording across the linked articles (ECO-030, ECO-046, ECO-057, ECO-030, ECO-046, ECO-057). If the wording differs, state whether the gap comes from period, sample or indicator definition before revising the text or narrowing the claim, and keep the record for the next update. Steps: (1) around "bounded rationality", record the definition source, link to adjacent points and a reproducible example; (2) around "constructed preferences", record the definition source, link to adjacent points and a reproducible example; (3) around "experiments", record the definition source, link to adjacent points and a reproducible example; (4) around "behavioural interventions", record the definition source, link to adjacent points and a reproducible example; (5) around "health and public services", record the definition source, link to adjacent points and a reproducible example; cross-check the wording in the linked articles; if definitions differ, state the period, sample or indicator definition causing the gap, then revise or narrow the claim.

## Numerical boundary

In a 10,000-person default experiment, opt-in participation is 72% and opt-out 45%, a 27-point gap, or 2,700 people. At CNY 20 subsidy per person and CNY 200k total cost, each extra participant costs about 74; but the effect may decay to 2 points after 12 months.

The boundary is sample, selection and external validity; defaults are not universal, and a forced default can also harm freedom of choice. These are teaching assumptions.

## Related

- Continue with: Scaling Behavioural Interventions: When Defaults Cross the Line (ECO-057).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| ECO-004 | Margin and Incentives | Prerequisite |
| ECO-013 | Price Indices and Inflation | Recommended |
| ECO-014 | Employment and Unemployment | Recommended |
| ECO-024 | Income Distribution and Inequality | Recommended |
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Behavior, Experiments and Public Services: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Behavior, Experiments and Public Services — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavior, Experiments and Public Services: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">economics correct…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economics</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">corrects the</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">standard model</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">with observable…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economics</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">studies how</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">actual risks…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a retirem</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ent savings…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose a</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">retirement</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">savings scheme</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is rolled out</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in two communiti…</text>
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
  <figcaption>Figure 2: Behavior, Experiments and Public Services — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Behavior, Experiments and Public Services: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavior, Experiments and Public Services: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A behavioral bias must be</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">independently measurable; a</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">story about “why” is not</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">causal evidence.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral economics proves</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">everyone is irrational.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Behavior, Experiments and Public Services — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Behavior, Experiments and Public Services: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavior, Experiments and Public Services: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral economics</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">corrects the…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A behavioral bias</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">must be independently…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral economics proves</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">everyone is irrational.…</text>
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
  <figcaption>Figure 4: Behavior, Experiments and Public Services — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

The next two figures put the article's key numbers on axes to test the boundary; all numbers are teaching assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-eco-030-behavior-experiments-and-public-services-en-5-title fig-eco-030-behavior-experiments-and-public-services-en-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-030-behavior-experiments-and-public-services-en-5-title">Default participation rates (teaching assumption)</title>
    <desc id="fig-eco-030-behavior-experiments-and-public-services-en-5-desc">Default participation rates. Opt-in versus opt-out differs by 27 points; framing is not a rounding error. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Default participation rates</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Opt-in, opt-out, active choice, reminder</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">72</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">48.24</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">24.48</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">72</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Opt-in</text>
<rect x="145.7" y="146.0" width="42.1" height="90.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="141.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">45</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Opt-out</text>
<rect x="220.9" y="160.0" width="42.1" height="76.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="155.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">38</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Active</text>
<rect x="296.1" y="126.0" width="42.1" height="110.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="121.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">55</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Reminder</text>
<rect x="371.3" y="176.0" width="42.1" height="60.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="171.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">30</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">No reminder</text>
  </svg>
  <figcaption>Figure 5: Default participation rates (teaching assumption). Opt-in versus opt-out differs by 27 points; framing is not a rounding error; unit: %. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-eco-030-behavior-experiments-and-public-services-en-6-title fig-eco-030-behavior-experiments-and-public-services-en-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-030-behavior-experiments-and-public-services-en-6-title">Experiment effect decay (teaching assumption)</title>
    <desc id="fig-eco-030-behavior-experiments-and-public-services-en-6-desc">Experiment effect decay. By month 12 the effect falls to 2 points; statistical significance is not long-run effectiveness. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Experiment effect decay</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">0 to 24 months, percentage points</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">pp</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">Effect</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">Sig line</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">8</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5.36</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">2.72</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 92.0 L148.0 126.5 L242.0 161.0 L336.0 195.5 L430.0 212.8" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">8</text>
<circle cx="148.0" cy="126.5" r="3.2" fill="var(--accent)"/><text x="148.0" y="119.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">6</text>
<circle cx="242.0" cy="161.0" r="3.2" fill="var(--accent)"/><text x="242.0" y="154.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">4</text>
<circle cx="336.0" cy="195.5" r="3.2" fill="var(--accent)"/><text x="336.0" y="188.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="430.0" cy="212.8" r="3.2" fill="var(--accent)"/><text x="430.0" y="205.8" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">1</text>
<path d="M54.0 195.5 L148.0 195.5 L242.0 195.5 L336.0 195.5 L430.0 195.5" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="54.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="148.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="148.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="242.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="242.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="336.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="336.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="430.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="430.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">3</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">6</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">12</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">24</text>
  </svg>
  <figcaption>Figure 6: Experiment effect decay (teaching assumption). By month 12 the effect falls to 2 points; statistical significance is not long-run effectiveness; unit: pp. Sample: teaching example in this article.</figcaption>
</figure>

## Exercises

1. Concept check: distinguish defaults, framing and present bias, giving one public-service example for each.
2. Calculation: if participation is 85% in A and 65% in B, what is the gap, and what else is needed to judge causality?
3. Conditions: explain when a behavioral intervention may widen rather than narrow inequality.
4. In "Behavior, Experiments and Public Services": **Boundary test.** List two conditions that would invalidate the article's conclusion and the data you would use to detect them.
5. In "Behavior, Experiments and Public Services": **Comparison.** Against the other main article in this module, what question does this piece answer better, and what does it leave out?
6. In "Behavior, Experiments and Public Services": **Decision case.** Take a real situation you know; list three data checks and one counterexample required before deciding.
7. **Concept check.** Explain "behavioral economics" in no more than three sentences and give a small case where it does not apply.
8. **Mechanism chain.** Write the transmission from "behavioral economics" to "bounded rationality" in three steps and name the step most dependent on an unstated assumption.
9. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
10. **Misreading repair.** Choose one common misreading about "behavioral economics" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
11. **Source check (advanced).** In "Behavior, Experiments and Public Services", which claim does registered core source [1] ("Behavioral Economics") support? State the claim and give two checks for the source's currency and definition.
12. **Cross-article synthesis (advanced).** The Related section notes: | ECO-004 | Margin and Incentives | Prerequisite |. Using the core concepts of "Behavior, Experiments and Public Services", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**11.** Reference answer: source [1] is Econlib, The Concise Encyclopedia of Economics, "Behavioral Economics" (https://www.econlib.org/library/Enc/BehavioralEconomics.html, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**12.** Reference answer: | ECO-004 | Margin and Incentives | Prerequisite |. In light of the article's core idea: Behavioral economics studies how actual decisions depart from the standard rational model when attention, memory, risk perception and social comparison are limited; experimental evaluation… Also state the boundary or counterexample: Behavioral economics proves everyone is irrational.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-030-01"></div>

<div data-photo="PH-ECO-030-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Econlib, The Concise Encyclopedia of Economics | The entry supports the account of Simon's 1955 bounded rationality, Kahneman and Tversky's prospect theory of asymmetric gains and losses and reference dependence, and the behavioural critique of unbounded rationality. |
| [2] OpenStax | Utility is the satisfaction from a consumption bundle; the budget constraint lists affordable combinations; the optimum equalizes marginal utility per dollar across goods. |
| [3] World Bank | People use automatic and deliberative systems of thinking; defaults, framing and social norms can change judgments and behavior; the report discusses the use, evaluation and limits of behavioral insights in public services and development policy. |
| [4] OECD Publishing | The 2017 report collects more than 100 applications of behavioral insights in public policy across consumer protection, education, energy, finance, health, labor markets, public-service delivery, taxes and telecommunications; it stresses experimental evaluation and sustainable use. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “B-READY: International Trade Pillar 2: Quality of Public Services for the Facilitation of International Trade” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “110730:TRANSPORT SERVICES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “1107300:TRANSPORT SERVICES” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Coverage: Science Proficiency Level 2, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Coverage: Science Proficiency Level 3, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Travel services (% of service imports, BoP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Sendhil Mullainathan and Richard H. Thaler. *Behavioral Economics*. Econlib, The Concise Encyclopedia of Economics. https://www.econlib.org/library/Enc/BehavioralEconomics.html (accessed 2026-10-30)
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 6.1 Consumption Choices*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/6-1-consumption-choices (accessed 2026-10-30)
3. World Bank. *World Development Report 2015: Mind, Society, and Behavior*. World Bank. https://documents1.worldbank.org/curated/en/645741468339541646/txt/World-development-report-2015-mind-society-and-behavior.txt (accessed 2026-11-21)
4. OECD. *Behavioural Insights and Public Policy: Lessons from Around the World*. OECD Publishing. https://www.oecd.org/en/publications/behavioural-insights-and-public-policy_9789264270480-en.html (accessed 2026-11-21)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *B-READY: International Trade Pillar 2: Quality of Public Services for the Facilitation of International Trade — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.IT.P2> (accessed 2026-12-19)
8. World Bank. *110730:TRANSPORT SERVICES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110730> (accessed 2026-12-19)
9. World Bank. *1107300:TRANSPORT SERVICES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1107300> (accessed 2026-12-19)
10. World Bank. *Coverage: Science Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_2.pub> (accessed 2026-12-19)
11. World Bank. *Coverage: Science Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_3.pub> (accessed 2026-12-19)
12. World Bank. *Travel services (% of service imports, BoP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BM.GSR.TRVL.ZS> (accessed 2026-12-19)
