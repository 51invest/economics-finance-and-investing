---
lang: en
title: 'Information Asymmetry, Signaling and Mechanism Design'
slug: information-asymmetry-signaling-and-mechanism-design
summary: >-
  When one side knows more, prices and contracts distort; signaling, screening
  and incentives try to reveal information through verifiable costs.
---


## Definition

**Information asymmetry** means one party knows more than the other. **Adverse selection** occurs before a transaction: high-risk parties are more willing to buy insurance or sell bad assets, low-risk parties exit and prices rise. **Moral hazard** occurs after: one party changes behaviour because the cost falls on the other. A **signal** is an action by the high-quality party to reveal information; **screening** is a contract designed by the less-informed party so different types self-select. **Mechanism design** sets rules, payments and constraints so participants' incentives align with the objective.

## Intuition

Information asymmetry is a used-car deal: the seller knows the condition, the buyer only knows the average. The buyer bids for the average car, good-car sellers exit because the price is too low, only problem cars remain, the average falls and the price falls again — adverse selection. A signal is a costly action that proves quality: degrees, warranties, collateral and brands are signals because low-quality sellers find them hard to imitate. Mechanism design sets rules that give participants incentives to tell the truth or act as agreed, such as auctions, insurance deductibles and performance contracts.

## Mechanism

Insurance uses deductibles, co-payment and health questionnaires to screen risk; credit uses collateral, guarantees and records; labour markets use credentials, probation and referrals; second-hand markets use warranties, inspections and reputation. A signal is credible only if it costs the high-quality party less than the low-quality party, such as a verified track record versus a verbal promise. Auctions use reserve prices, ascending or sealed-bid rules and winner-payment rules to handle information and strategy; antitrust and disclosure rules reduce collusion and misrepresentation [1][2][3].

## Worked example

Suppose an insurer expects 20 of 100 people to claim CNY 5,000 a year and 80 to claim CNY 1,000, for an average CNY 1,800. At a flat premium of CNY 1,800, low-risk people find it expensive and exit; the remaining high-risk group averages CNY 5,000, so the premium must rise to CNY 5,000, pushing more low-risk people out in a spiral. With a CNY 2,000 deductible, low-risk people bear less and the premium falls, while high-risk people still buy, stabilising the pool. If the deductible is too high, low-income people may not buy at all and adverse selection worsens. These are teaching assumptions and exclude administrative cost.

## Second worked example: adverse selection in an insurance pool

Suppose 100 people buy insurance: 20 are high-risk with expected annual claims of CNY 10,000, and 80 are low-risk with expected claims of CNY 2,000. If the insurer cannot tell them apart, it prices the average: expected claims = (20 × 10,000 + 80 × 2,000)/100 = CNY 3,600; adding CNY 500 of operating cost gives a premium of CNY 4,100. Low-risk buyers see a premium above their CNY 2,000 expected loss and may exit. If 60 low-risk buyers leave, 20 high-risk and 20 low-risk remain; average claims = (20 × 10,000 + 20 × 2,000)/40 = CNY 6,000, and the premium rises to CNY 6,500.  Deductibles, underwriting, group cover and mandates can mitigate it, but all have costs. These are teaching assumptions.

## Formal expression

Expected value under information asymmetry can be written as `V = p_H × V_H + (1 − p_H) × V_L`, where `p_H` is the buyer’s probability of “high quality” and `V_H` and `V_L` are the values in the high- and low-quality states. A signal is credible only when the separation condition holds: the high-quality party’s signal cost `C_H` is low enough and the low-quality party’s imitation cost `C_L` is high enough, so `C_H < S < C_L`.

## Boundary and common mistakes

First, information asymmetry is not fraud; many transactions work through contracts and reputation. Second, a costly signal is not automatically credible; the cost may be subsidised or forgeable. Third, mandatory disclosure and standardisation reduce gaps but can raise compliance cost. Fourth, moral hazard cannot be solved by raising deductibles alone; excessive cost-sharing can drive out those who most need cover. Fifth, mechanism design in real markets faces bounded rationality, strategic behaviour and regulation, so fully rational participants cannot be assumed.

## Failure modes

The first failure is ignoring signal cost: if certificates, warranties or collateral are easy to fake, the signal loses credibility; it must be more costly for low-quality parties. The second is conflating adverse selection with moral hazard: adverse selection happens before the transaction (who enters), moral hazard after (behaviour changes), and deductibles affect them differently. The third is assuming a mechanism designer acts in a vacuum: regulation, competition, politics and player strategies make the theoretical optimum hard to implement. The fourth is ignoring market power: platforms can reduce information asymmetry with data, brands and ranking, or exploit it. The fifth is treating 'transparency' as a cure-all: even with full information, differences in comprehension, time and trust lead to different choices.

## Three checks

First, who holds the information and who bears the consequences: does the informed party have an incentive to hide or change behaviour? Second, is the signal credible: does it cost something, can it be verified, and how expensive is imitation for low-quality parties? Third, is the mechanism implementable: does it account for regulation, competition, player strategies and exit options? Beyond these, ask who is excluded: those who cannot insure, certify or afford the signal may be left out of the market.

## Adjacent concepts and a counterexample

Information asymmetry is easily confused with adverse selection, moral hazard and signalling. Adverse selection happens before the transaction, when the less-informed party cannot distinguish quality and high-quality parties exit; moral hazard happens after, when the informed party changes behaviour; a signal is a costly disclosure or pledge by the informed party to prove quality. They often coexist but call for different tools. A counterexample is 'more transparency solves everything': if information is hard to verify, participants lack comprehension, or platforms have incentives to manipulate ranking, disclosure can become a formality. Another is 'the more expensive the signal, the more credible': a costly signal can deter low-quality imitation, but it can also exclude capable people who cannot afford it; design must consider verifiability and fairness. Compare mechanisms on information structure, incentives, verification cost and exit options.

## Scope and limits

This information-asymmetry framework applies to markets where types, actions and outcomes are observable and contracts and regulation can be described. If information is completely unverifiable, participants cannot be identified, or trade happens in relational networks, standard signalling and screening models fail. It does not apply to treating adverse selection as the explanation for every market problem, nor to mechanism design that ignores fairness and privacy. Map information structure, incentives and verification cost, then test separating, pooling and exit options; an effective mechanism is not necessarily fair.

### Decision sheet: Adverse selection and moral hazard, Signals and screening and Incentives and auctions on one table

This sheet does not repeat the definition of “Information Asymmetry, Signaling and Mechanism Design”. It puts “Adverse selection and moral hazard”, “Signals and screening” and “Incentives and auctions” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Adverse selection and moral hazard would move Incentives and auctions? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Adverse selection and moral hazard first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Adverse selection and moral hazard and Signals and screening? “treating correlation as causation” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Signals and screening to Incentives and auctions. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-034: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-034: Write the refutation. If Adverse selection and moral hazard rises and Incentives and auctions does not move as expected, Signals and screening may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-034: Bring the institution back. Adverse selection and moral hazard is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-034: If only one line can survive, keep the threshold for Incentives and auctions: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-034: This sheet is not a one-off exercise. Whenever a new number appears, return to the Adverse selection and moral hazard or Incentives and auctions cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-034: When archiving the sheet for “Information Asymmetry, Signaling and Mechanism Design”, write the Adverse selection and moral hazard and Incentives and auctions headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-034: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- ECO-025 Games and Information: adjacent main article; read it before this supplement.
- ECO-005 Supply, Demand and Equilibrium: adjacent main article; read it before this supplement.
- ECO-009 Competition and Monopoly: adjacent main article; read it before this supplement.
- ECO-023 Comparative Advantage and Trade: adjacent main article; read it before this supplement.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Source note

This article uses OpenStax, OpenStax, Federal Trade Commission to check definitions, institutions or measurement conventions; the exact terms, numbers and dates follow the sources [1][2][3].

The first mistake is treating “a signal exists” as “the signal is credible”: advertising, certification and warranties separate types only when imitation is costly. The second is ignoring signal cost and assuming more disclosure always helps; if disclosure can be selectively manipulated, more information is not necessarily clearer. The third is confusing adverse selection with moral hazard: the former happens before contracting, the latter after.

## Figures in plain language

The four figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Information Asymmetry, Signaling and Mechanism Design: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Information Asymmetry, Signaling and Mechanism Design — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Information Asymmetry, Signaling and Mechanism Design: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">When one side</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">knows more…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">When one side</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">knows more,</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prices and</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">contracts</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">distort; signali…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Information…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Information</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asymmetry means</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">one party knows</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">more than the…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">insurer expects…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">insurer expects</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">20 of 100</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">people to claim</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">CNY 5,000 a…</text>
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
  <figcaption>Figure 1: Information Asymmetry, Signaling and Mechanism Design — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Information Asymmetry, Signaling and Mechanism Design: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Information Asymmetry, Signaling and Mechanism Design: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, information</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asymmetry is not fraud;</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">many transactions work</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">through contracts and…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, information</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asymmetry is not fraud;</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">many transactions work</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">through contracts and…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 2: Information Asymmetry, Signaling and Mechanism Design — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Information Asymmetry, Signaling and Mechanism Design: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Information Asymmetry, Signaling and Mechanism Design: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">When one side knows</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">more, prices and…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, information</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">asymmetry is not…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">First, information asymmetry is</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">not fraud; many transactions…</text>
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
  <figcaption>Figure 3: Information Asymmetry, Signaling and Mechanism Design — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-034-information-asymmetry-signaling-and-mechanism-design-example-title fig-034-information-asymmetry-signaling-and-mechanism-design-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-034-information-asymmetry-signaling-and-mechanism-design-example-title">Three-row worked example: Insurance pool: average claim and adverse selection</title>
    <desc id="fig-034-information-asymmetry-signaling-and-mechanism-design-example-desc">Reading path: three rows give the key number, unit and worked-example condition; not market data.</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Three-row worked example</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Units as labelled; sample is the article’s teaching assumption</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Initial average claim</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">3,600 CNY/person</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">20 high-risk and 80 low-risk people</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Initial premium</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">4,100 CNY/person</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Average claim plus 500 operating cost</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Premium after low-risk exit</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">6,500 CNY/person</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">Repricing when the pool shrinks to 40</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">A relationship illustration only; not a forecast or investment advice</text>
  </svg>
  <figcaption>Figure 4：Low-risk exits push the premium higher。Units as labelled; sample is the article’s teaching assumption, not market or statistical data; it only illustrates the quantitative relationship.</figcaption>
</figure>

## Exercises

1. **Concept check:** Concept check: do adverse selection and moral hazard occur before or after a transaction?
2. **Calculation:** Calculation: 20 people claim 5,000 and 80 claim 1,000. What is the average claim?
3. **Boundary:** Boundary: why must a signal cost the high-quality party less to be credible?
4. In 100 words, state the core metric in "Information asymmetry, signals and mechanism design", including its denominator and unit.
5. Write "Adverse selection and moral hazard" and "Signals and screening" as observable variables and name the time gap between them.
6. Find one rule change in "Incentives and auctions" and explain how it changes sample coverage.
7. In "Information Asymmetry, Signaling and Mechanism Design": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Information Asymmetry, Signaling and Mechanism Design": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Information Asymmetry, Signaling and Mechanism Design": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Adverse selection and moral hazard" from "Information Asymmetry, Signaling and Mechanism Design" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Adverse selection and moral hazard" really supports the sentence, and one checks whether a counterfactual is falsifiable.
12. **Source check (advanced).** In "Information Asymmetry, Signaling and Mechanism Design", which claim does registered core source [1] ("Principles of Economics 3e, 16.2 Insurance and Imperfect Information") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-025 Games and Information: adjacent main article; read it before this supplement. Using the core concepts of "Information Asymmetry, Signaling and Mechanism Design", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Adverse selection is before the transaction, as high-risk parties are more likely to enter; moral hazard is after, as behaviour changes when costs are shifted.

**2.** (20×5,000 + 80×1,000)/100 = CNY 1,800.

**3.** If the low-quality party can send the same signal at the same low cost, the signal cannot separate types; only a lower cost for the high-quality party gives it information content.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 16.2 Insurance and Imperfect Information" (https://openstax.org/books/principles-economics-3e/pages/16-2-insurance-and-imperfect-information, accessed 2026-11-21), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-025 Games and Information: adjacent main article; read it before this supplement. In light of the article's core idea: Information asymmetry means one party knows more than the other.  Also state the boundary or counterexample: Information asymmetry means one party knows more than the other.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-034-01"></div>

<div data-photo="PH-ECO-034-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Information Asymmetry, Signaling and Mechanism Design"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] OpenStax | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Information Asymmetry, Signaling and Mechanism Design"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] Federal Trade Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Information Asymmetry, Signaling and Mechanism Design"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Industrial design applications, nonresident, by count” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Industrial design applications, resident, by count” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Poverty Headcount ($2.50 a day)-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Middle Class ($10-50 a day) Headcount-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Employees-Bottom 40 Percent (%), Male” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 16.2 Insurance and Imperfect Information*. OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/16-2-insurance-and-imperfect-information> (accessed 2026-11-21)
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 10.2 Oligopoly*. OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/10-2-oligopoly> (accessed 2026-11-21)
3. Federal Trade Commission. *The Antitrust Laws*. Federal Trade Commission. U.S. Government work: public domain, not subject to copyright restrictions (17 U.S.C. 105); attribution requested. <https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws> (accessed 2026-11-03)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Industrial design applications, nonresident, by count — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IP.IDS.NRCT> (accessed 2026-12-19)
8. World Bank. *Industrial design applications, resident, by count — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IP.IDS.RSCT> (accessed 2026-12-19)
9. World Bank. *Poverty Headcount ($2.50 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.2.5usd> (accessed 2026-12-19)
10. World Bank. *Middle Class ($10-50 a day) Headcount-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.Mid10to50> (accessed 2026-12-19)
11. World Bank. *Employees-Bottom 40 Percent (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employee.B40> (accessed 2026-12-19)
