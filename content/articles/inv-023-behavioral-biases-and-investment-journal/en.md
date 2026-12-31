---
lang: en
title: "Behavioral Biases and an Investment Journal"
slug: behavioral-biases-and-investment-journal
summary: "Use a hypothetical journal of 30 decisions to record ex ante reasons, invalidation conditions and bias tags, then review adherence, holding-period gaps and outcome gaps instead of judging decision quality by profit alone."
---


## Problem and output

Behavioral biases are systematic errors of judgement or preference; an investment journal fixes the information, reasons and expectations at the moment of a decision so they can be checked later. The outputs are a searchable record, bias tags and process measures such as adherence rate, holding-period gap and breach share, not a psychological diagnosis, and not a guarantee of returns.

## Inputs and data requirements

Inputs include trade records, decision time, price, position size, ex ante rationale, expected return and horizon, invalidation condition, confidence score, information sources, emotional state and rule checks. The example is a hypothetical 12-month journal of 30 closed decisions: 21 complied with pre-set rules (70% adherence), while 9 breached the single-position limit or added to a position ad hoc; winners were held 21 days on average and losers 56 days; rule-compliant trades averaged `+1.8%`, breaches `-4.2%`.

## Assumptions

Rationales are self-reported and may be incomplete; keeping a journal changes behaviour; the sample only demonstrates the measurement convention; biases are not assumed to disappear; all numbers are teaching assumptions. Of the bias labels used here, the disposition effect and loss aversion are supported by the sources listed, while anchoring, confirmation, herding and fear of missing out in the pre-trade checklist are only common labels without individual sources.

## Steps

1. Before trading, record date, asset, side, quantity, decision price, rationale, expected return and horizon, invalidation condition, confidence 1–5, and a bias checklist (anchoring, confirmation, loss aversion, herding, fear of missing out).
2. Run a pre-trade rule check: single-position limit, sector limit, cash buffer, cooling-off period; if failed, write down the exception.
3. After execution, add fill price, slippage and costs.
4. After closing, review at a fixed interval: outcome, whether the process followed the rules, what was knowable at the time, and bias tags; separate "good luck with a bad process" from "good process with a bad outcome".
5. Aggregate: adherence `21/30 = 70%`; holding gap `56-21 = 35` days; outcome gap `1.8%-(-4.2%) = 6.0` percentage points; breach share `9/30 = 30%`.
6. Turn frequent biases into rules: for example, a 24-hour cooling-off period for news-driven trades and a written invalidation condition for adding to losers.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-inv-023-chain-title fig-inv-023-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-023-chain-title">INV-023: three-stage chain</title>
    <desc id="fig-inv-023-chain-desc">Before the trade: Thesis, falsifiers, confidence; Review regularly: Separate process from outcome; Turn into rules: Convert recurring biases into constraints</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Before the trade</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Thesis, falsifiers, confidence</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Review regularly</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Separate process from outcome</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Turn into rules</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Convert recurring biases into constraints</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in INV-023 — Before the trade → Review regularly → Turn into rules. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Interpreting the result

The 35-day holding gap is consistent with the disposition effect: winners sold too early and losers held too long; the 6.0 percentage point outcome gap is descriptive, not causal, because breaches may cluster in more volatile assets. The journal's value is preserving what was thought at the time and reducing hindsight bias, the tendency of outcome knowledge to make events look more predictable in advance than they were; that definition and its research background are covered in the Historical Analogies and Hindsight Bias article (HIS-002) and are not repeated here. The journal cannot prove a rule works unless the sample is adequate, the rule is fixed in advance and it is tested out of sample.

The Nobel lecture separates the normative from the descriptive model and sets out loss aversion, reference dependence and framing effects in prospect theory [2].

## Failure conditions

- writing rationales afterwards and rewriting memory to fit outcomes
- too many fields to sustain
- recording only profit and loss, not reasons and invalidation conditions
- crediting success to skill and failure to luck
- using 30 observations to prove a bias or a rule
- storing sensitive account information without protection
- logging trades without a scheduled review
- changing the evaluation standard during review

## Verification

Reconcile dates, prices and quantities with broker statements; have a second person audit 10 entries against the same coding sheet; compare entries with the rules set at the start of the year; recompute adherence and holding gaps each quarter; score decision quality separately from outcome; test a rule prospectively on a small scale.

## Reproduction

`adherence=compliant trades/total trades`; `holding gap=average days held for losers-average days held for winners`; `outcome gap=average return of compliant trades-average return of breaches`. Example: `21/30=70%`; `56-21=35` days; `1.8%-(-4.2%)=6.0` percentage points.

<!-- kp-supplement:start -->
## Knowledge-point review

### overconfidence

**Definition**: Overconfidence overestimates the accuracy of one's judgment, knowledge or control, leading to overtrading, concentration and underestimated risk.

**Mechanism**: It comes from self-attribution, information overload and culture; in investing it raises costs, reduces diversification and ignores contrary evidence.

**Example**: For example, after several wins an investor adds leverage and concentrates in one stock, underrating drawdown odds.

**Boundary**: Confidence is not competence; overconfidence is hard to self-detect, success can be luck, feedback lags, and correction needs process and records rather than willpower.

### loss aversion

**Definition**: Loss aversion means losses hurt more than equal gains please, causing reluctance to realize losses, premature profit-taking and risk-preference reversals.

**Mechanism**: It depends on reference points, framing and emotion; in investing it holds losers, chases break-even and avoids reasonable risk.

**Example**: For example, after a stock falls below purchase price an investor refuses to sell, hoping to break even and deepening the loss.

**Boundary**: Loss aversion is not simple cowardice; it drives disposition effects and distorted risk decisions, reference points shift, and over-stopping can sell at lows.

### herding

**Definition**: Herding is following the crowd, driven by social proof, information asymmetry, career pressure and fear of missing out.

**Mechanism**: It amplifies flows, trends and bubbles and accelerates selling in crises; institutions and individuals both herd.

**Example**: For example, social-media buzz on an asset induces FOMO buying and short-term mispricing.

**Boundary**: Herding is not always wrong; crowds can inform, but homogeneity and echo chambers hide risk, and followers often enter at peak crowding.

### narratives

**Definition**: Narratives are stories, causality and identities explaining prices and markets, shaping expectations, attention and flows.

**Mechanism**: They spread by simplifying complexity, offering belonging and emotion; strong narratives can diverge from fundamentals for long.

**Example**: For example, “this time is different” or “new economy” stories make investors ignore profit and valuation.

**Boundary**: Narratives are not evidence; stories select data, ignore counterexamples and self-reinforce, reverse sharply when broken, and can be interrupted by policy or reality.

### checklists

**Definition**: A checklist fixes key steps, risks and questions into a repeatable list, reducing omissions and emotional interference.

**Mechanism**: Investment checklists cover thesis, valuation, risk, liquidity, conflicts and exit; simplicity, actionability and updates matter.

**Example**: For example, before buying: does cash flow support it, what is the worst case, what size, and what is the exit.

**Boundary**: Checklists are not magic; long ones become ritual, stale items miss new risks, ticking can replace thinking, and training and review are needed.

### journaling and review

**Definition**: A journal records investment reasons, assumptions, emotions and outcomes, and review compares expectations with results to extract better rules.

**Mechanism**: Journals include timing, information, sizing and exit conditions; review separates process quality from outcome and avoids hindsight.

**Example**: For example, record “buying on cash-flow improvement” and review after three months whether cash flow delivered, not just price.

**Boundary**: Journaling is not a ritual; selective records, outcome focus and defensive attribution defeat learning, and review needs honesty and outside feedback.
### Data and institutional check: behavioral bias

Before using "behavioral bias" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns disposition effect.

Third, the institutional boundary. overconfidence is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: behavioral bias

Learning "behavioral bias" should not stop at a definition. The real exercise is to separate it from "disposition effect": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "overconfidence" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of behavioral bias still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind disposition effect reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "behavioral bias" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "disposition effect" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: overconfidence, loss aversion, herding

| Check | Question | Failure signal |
| --- | --- | --- |
| overconfidence | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| loss aversion | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| herding | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (INV-M14)

This module registers 6 knowledge points: overconfidence; loss aversion; herding; narratives; checklists; journaling and review. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- overconfidence (linked articles: INV-023, INV-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- loss aversion (linked articles: INV-023, INV-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- herding (linked articles: INV-023, INV-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- narratives (linked articles: INV-023, INV-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- checklists (linked articles: INV-023, INV-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- journaling and review (linked articles: INV-023, INV-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Empirical evidence from investment logs: recording, review and decision-making improvement (INV-048), Loss Aversion and the Disposition Effect: Why Investors Sell Winners and Hold Losers (INV-076), Behavioral Pre-Mortem and Investment Journals: Designing Bias Out of the Process (INV-087).
- Required prerequisite: Writing Investment Goals and Constraints (INV-001).
- Related reading: Writing Investment Goals and Constraints (INV-001), Real Returns and Purchasing Power (INV-003), Performance Evaluation and Attribution (INV-021), Historical Analogies and Hindsight Bias (HIS-002).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Behavioral Biases and an Investment Journal: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Behavioral Biases and an Investment Journal — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral Biases and an Investment Journal: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetica</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">l journal of 30…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetic</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">al journal of</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">30 risks to</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">record ex ante</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">reasons, invalid…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Reproduction</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">adherence=complia…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Reproduction:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">adherence=compli</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ant trades/total</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> trades; holding</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> gap=average…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Inputs and data requirements</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">trade records…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Inputs include</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">trade records,</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">risk time,</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price, position</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">size, ex ante…</text>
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
  <figcaption>Figure 2: Behavioral Biases and an Investment Journal — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Behavioral Biases and an Investment Journal: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral Biases and an Investment Journal: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">writing rationales</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">afterwards and rewriting</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">memory to fit outcomes too</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">many fields to sustain…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral biases are</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">systematic errors of</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">judgement or preference; an</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">investment journal fixes…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Behavioral Biases and an Investment Journal — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Behavioral Biases and an Investment Journal: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral Biases and an Investment Journal: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Use a hypothetical</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">journal of 30 risks…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">writing rationales</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">afterwards and…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Behavioral biases are</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">systematic errors of judgement…</text>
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
  <figcaption>Figure 4: Behavioral Biases and an Investment Journal — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Calculation.** What are the adherence rate and breach share?
2. **Interpretation.** What bias might the 35-day holding gap reflect?
3. **Judgement.** Does the 6.0 percentage point outcome gap prove that rule compliance earns more?
4. In 100 words, state the core metric in "Behavioral Biases and an Investment Journal", including its denominator and unit.
5. Write "behavioral bias" and "disposition effect" as observable variables and name the time gap between them.
6. Find one rule change in "overconfidence" and explain how it changes sample coverage.
7. In "Behavioral Biases and an Investment Journal": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Behavioral Biases and an Investment Journal": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Behavioral Biases and an Investment Journal": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Three-sentence explanation.** Explain the central conclusion of "Behavioral Biases and an Investment Journal" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
11. **Counterfactual arithmetic.** Choose one key parameter in "Behavioral Biases and an Investment Journal", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
12. **Source check (advanced).** In "Behavioral Biases and an Investment Journal", which claim does registered core source [1] ("The Behavior of Individual Investors") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisite: Writing Investment Goals and Constraints (INV-001). Using the core concepts of "Behavioral Biases and an Investment Journal", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** `70%` and `30%`.

**2.** The disposition effect: selling winners too early and holding losers too long; differences in asset risk may also contribute [1].

**3.** No; the sample is small and non-random, and asset and market conditions are uncontrolled.

**12.** Reference answer: source [1] is Handbook of the Economics of Finance, Elsevier, "The Behavior of Individual Investors" (https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisite: Writing Investment Goals and Constraints (INV-001). In light of the article's core idea: Example: For example, after several wins an investor adds leverage and concentrates in one stock, underrating drawdown odds. Also state the boundary or counterexample: Example: For example, after several wins an investor adds leverage and concentrates in one stock, underrating drawdown odds. The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [3][4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-INV-023-01"></div>

<div data-photo="PH-INV-023-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Handbook of the Economics of Finance, Elsevier | The chapter reviews evidence that overconfidence is associated with excessive trading, that trading costs reduce net returns, and that investors exhibit the disposition effect (selling winners early and holding losers) and attention-driven buying. |
| [2] Nobel Prize Outreach | The lecture distinguishes normative from descriptive models and explains loss aversion, reference dependence and framing effects in prospect theory. |
| [3] SEC | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [4] CFA Institute | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] CFA Institute | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] FINRA | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, ADPP (Humana People to People) to Guinea Bissau (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, GIZ to Kyrgyzstan (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, Belgium to Cambodia (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to total education, AusAID to Laos (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Brad M. Barber and Terrance Odean. “The Behavior of Individual Investors.” Handbook of the Economics of Finance. <https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/behavior%20of%20individual%20investors.pdf> (accessed 2026-10-30)
2. Daniel Kahneman. “Maps of Bounded Rationality.” Nobel Prize Lecture, 2002. <https://www.nobelprize.org/prizes/economic-sciences/2002/kahneman/lecture/> (accessed 2026-10-30)
3. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
4. CFA Institute. *Research and standards*. CFA Institute. <https://www.cfainstitute.org/> (accessed 2026-11-25)
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings> (accessed 2026-11-25)
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors> (accessed 2026-11-25)
7. World Bank. *International aid disbursed to total education, ADPP (Humana People to People) to Guinea Bissau (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_GNB.TOTA.AID.ADPP.HUM> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to total education, GIZ to Kyrgyzstan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_KGZ.TOTA.AID.ADPP.GIZ> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to total education, Belgium to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_KHM.TOTA.AID.BEL> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to total education, AusAID to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.2_LAO.TOTA.AID.AUS> (accessed 2026-12-19)
