---
lang: en
title: "Games and Information"
slug: games-and-information
summary: "When outcomes depend on others' choices and one side knows more than the other, game theory and information economics provide testable equilibrium and contracting benchmarks."
---


## Definition

Economics studies choices under scarcity[1]; **game theory** studies how rational participants act when one person's payoff depends on others' choices[3]; **information economics** studies how asymmetric information changes transactions and contracts, with insurance as the standard example[4]. Together they form the minimum toolkit for auctions, negotiation, platform pricing, credit and insurance—the places where “I know more than you” changes the outcome.

## Intuition

Two airlines on the same route are each considering a fare cut. If only one cuts, it wins passengers; if both cut, the price war hurts both; if neither cuts, both keep higher margins. Neither airline can determine the result alone, so each must guess what the other will do. Game theory writes this “outcome depends on both choices” situation as a payoff table and asks: given the other player's action, is there a better choice for me?

## Formal expression

### Strategies and payoffs

A **strategy** is a rule for choosing an action in a given situation. A **payoff matrix** records each player's payoff for every combination of actions. The first step is to confirm that players, action sets, payoffs and information are defined, not to search for an “optimum”.

### Equilibrium

A **Nash equilibrium** is a profile in which no player can obtain a higher payoff by unilaterally changing action while others stay put (the standard textbook definition used here; the supports of [3] cover payoff matrices, dominant strategies and the prisoner's dilemma, not this sentence). It does not guarantee the best social outcome; it guarantees that, under the stated rules, nobody wants to deviate alone. A **dominant strategy** is better regardless of what others do and is stronger than a Nash equilibrium.

### Repeated games

In a one-shot game, defection may pay. When the same interaction repeats, retaliation and reputation enter the payoff calculation. A **repeated game** analysis must state whether players recognise each other, remember history, how future payoffs are discounted and when the interaction ends.

### Auctions

An auction turns “who is willing to pay how much” into comparable bids. Common forms include ascending, sealed-bid and double auctions; the rules change bidding strategy, winner's curse and seller revenue, not merely “highest bid wins”. Analysing an auction requires the valuation structure (private or common), whether bids are public and whether there is a reserve price.

### Contracts and incentives

A contract ties payment to an observable action or outcome. If the action is hard to observe, payment must be tied to outcomes, and the agent may shift risk to the principal; if outcomes also depend on luck, the incentive design must separate effort from noise. Competition policy against cartels and collusion has a direct legal basis[2]; treating it as an application of game theory in real institutions is our summary.

### Adverse selection and moral hazard

**Adverse selection** occurs before a transaction: the better-informed party is more likely to enter a deal that favors it, so the other party raises the price or exits. **Moral hazard** occurs after a transaction: a party changes behavior because a cost has been shifted or a consequence shared. Both can thin a market, but they occur at different times and call for different tools[4].

## Conditions and limits

1. Players, actions and payoffs must be written down; if payoffs depend on unobservable beliefs or culture, the model yields only conditional conclusions.
2. A Nash equilibrium need not be unique or efficient; with multiple equilibria, state which one is selected and why.
3. Conclusions about asymmetric information depend on who knows what and who can verify it; change the information assumption and the result may reverse.
4. A game model is a simplification, not the whole of real motivation; experimental evidence also has sample and external-validity limits.

Scope note: the formal existence and refinements of Nash equilibrium, the strength relation between dominant strategies and Nash equilibrium, specific repeated-game strategies, auction formats and the winner's curse, contract design, platform pricing, negotiation, credit and insurance applications are outside the supports of the registered sources; this article follows standard textbook treatment, and the payoff matrix is a teaching assumption.

## Worked example

Suppose two airlines on one route face the following payoffs. A fare cut wins passengers but compresses margins. The matrix uses teaching assumptions, not actual financial data:

| A \ B | Hold fare | Cut fare |
| --- | ---: | ---: |
| Hold fare | 10, 10 | 2, 12 |
| Cut fare | 12, 2 | 5, 5 |

If B holds, A gets 12 by cutting versus 10 by holding; if B cuts, A gets 5 by cutting versus 2 by holding. Cutting is therefore A's dominant strategy. B is symmetric and also cuts. The outcome is (5, 5): both do worse than (10, 10), yet neither can improve by acting alone. A Nash equilibrium can be a stable bad outcome; changing the rules or the information players can see is what changes it.

## Chart

<figure>
  <svg role="img" aria-labelledby="fig-eco-025-chain-title fig-eco-025-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-eco-025-chain-title">Games and Information: three-stage chain</title>
    <desc id="fig-eco-025-chain-desc">Define players and payoffs: Write the strategy set and payoff matrix first; Find the equilibrium: Ask who can deviate alone when others stay put; Handle asymmetric information: Repeated games, auctions and contracts each have rules</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">START</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Define players and payoffs</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">Write the strategy set and payoff matrix first</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">MECHANISM</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Find the equilibrium</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">Ask who can deviate alone when others stay put</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">CHECK</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">Handle asymmetric information</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">Repeated games, auctions and contracts each have rules</text>
  </svg>
  <figcaption>Figure 1: a three-stage chain in Games and Information — Define players and payoffs → Find the equilibrium → Handle asymmetric information. The three stages form a judgment chain, not the only path; labels come from the article text and carry no statistics. The sample is the article argument and units are marked in the text.</figcaption>
</figure>

## Common mistakes

**Games are zero-sum.** Many games are positive-sum or variable-sum: cooperation, auctions and contracts can create or divide value; one player's gain is not always the other's loss.

**A Nash equilibrium is the best outcome.** Equilibrium only says nobody wants to deviate alone; it says nothing about maximum social welfare. The fare-war example is stable and low-payoff at the same time.

<!-- kp-supplement:start -->
## Knowledge-point review

### strategy

**Definition**: A strategy is a plan of action chosen in light of others' possible moves, including commitments, threats and forgone options.

**Mechanism**: Strategies influence equilibrium by changing payoffs and expectations; a credible commitment must be observable and enforceable, while verbal threats may fail.

**Example**: For example, a supplier threatens to stop deliveries to late payers, but losing a large order may make the threat non-credible.

**Boundary**: Strategic analysis assumes actors can identify key moves and payoffs; incomplete information, emotion and multiple goals make an optimal strategy ambiguous.

### equilibrium

**Definition**: A game-theoretic equilibrium is a situation where, given others' strategies, no player can raise payoff by unilaterally changing strategy.

**Mechanism**: Nash equilibrium requires each strategy to be a best response; multiple equilibria, mixed strategies and refinements address uncertainty and dynamics.

**Example**: For example, if both shops charge 10 yuan, undercutting to 9 wins customers and raising to 11 loses them, so 10 may be an equilibrium.

**Boundary**: Equilibrium need not be unique or desirable; coordination failure, multiple equilibria and shocks can trap outcomes, so selection criteria matter.

### repeated games

**Definition**: A repeated game has the same players interacting over many periods, with observable history affecting future payoffs.

**Mechanism**: Repetition enables punishments and rewards, so cooperation can emerge without formal contracts; discount factors, monitoring and horizon determine stability.

**Example**: For example, two long-term suppliers may refrain from poaching because retaliation would destroy future profit.

**Boundary**: Finite horizons can invite end-game defection; an infinite horizon is a stand-in for uncertainty, and punishments must be enforceable and understood.

### auctions

**Definition**: An auction allocates a good and sets its price through explicit competitive rules, such as English, Dutch, sealed-bid and double auctions.

**Mechanism**: Outcomes depend on valuation distributions, information and rules; winner's curse, collusion and strategic bidding can move prices away from theory.

**Example**: For example, firms bidding for spectrum may win and later lose money if construction costs were underestimated.

**Boundary**: Auctions do not guarantee efficiency or maximum revenue; reserve prices, entry fees and design change participation, and resale and bid-rigging need oversight.

### contracts

**Definition**: A contract specifies future rights, obligations and payments, using terms to reduce uncertainty and opportunism.

**Mechanism**: Contracts coordinate incentives by allocating control, returns and risk, but anticipating every state is costly, so residual control and renegotiation remain.

**Example**: For example, a construction contract sets deadlines, change pricing and penalties to limit delay and hold-up.

**Boundary**: Contracts cannot remove all risk; vague terms, enforcement costs, asymmetric information and relationship-specific investment create lock-in and disputes.

### adverse selection

**Definition**: Adverse selection occurs under asymmetric information when high-risk or low-quality types are more likely to enter the pool.

**Mechanism**: If buyers cannot distinguish quality and pay only an average price, good sellers exit and average quality falls further in a spiral.

**Example**: For example, used-car buyers paying only an average price drive well-maintained cars out, leaving more problem cars on the market.

**Boundary**: Adverse selection requires asymmetric information and type differences; mandates, certification, warranties and risk classification can ease it but raise privacy and fairness issues.

### moral hazard

**Definition**: Moral hazard is the tendency for one party to change behaviour and take less care after a transaction because someone else bears the risk.

**Mechanism**: Insurance, agency and rescue arrangements weaken behavioural discipline; deductibles, co-payments, monitoring and incentive contracts realign costs.

**Example**: For example, full reimbursement may lead a car owner to lock or maintain the car less because the insurer bears theft or damage costs.

**Boundary**: Moral hazard is not fraud; it requires post-contract discretion and weak observability, and excessive penalties can suppress legitimate activity.
### Data and institutional check: game theory

Before using "game theory" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns Nash equilibrium.

Third, the institutional boundary. adverse selection is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: game theory

Learning "game theory" should not stop at a definition. The real exercise is to separate it from "Nash equilibrium": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "adverse selection" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of game theory still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind Nash equilibrium reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "game theory" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "Nash equilibrium" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (ECO-M05)

This module registers 7 knowledge points: strategy; equilibrium; repeated games; auctions; contracts; adverse selection; moral hazard. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- strategy (linked articles: ECO-025, ECO-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- equilibrium (linked articles: ECO-025, ECO-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- repeated games (linked articles: ECO-025, ECO-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- auctions (linked articles: ECO-025, ECO-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- contracts (linked articles: ECO-025, ECO-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- adverse selection (linked articles: ECO-025, ECO-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- moral hazard (linked articles: ECO-025, ECO-034): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Numerical boundary

A buyer bids 60 for quality 60 and the seller's cost is 60, so trade barely clears; at quality 80 the bid is 70 and cost 75, so no trade. Asymmetric information drives high-quality assets out, producing adverse selection.

The boundary is the quoting rule, information structure and verifiability; a payoff matrix can write an equilibrium but cannot by itself derive a real-world institution. These are teaching assumptions.

## Related

- Continue with: Auctions and Matching: Testable Benefits of Mechanism Design (ECO-062), Games and Information: Case Study on "Strategies" and "Equilibrium" (ECO-077).
| Knowledge ID | Title | Relation |
| --- | --- | --- |
| ECO-004 | Margin and Incentives | Prerequisite |
| ECO-005 | Supply, Demand and Equilibrium | Recommended |
| ECO-009 | Competition and Monopoly | Recommended |
| ECO-023 | Comparative Advantage and Trade | Recommended |
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Games and Information: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Games and Information — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Games and Information: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">When outcomes</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">depend on others'…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">When outcomes</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">depend on</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">others' choices</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and one side</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">knows more than…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Economics studies…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Economics</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">studies choices</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">under scarcity;</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">game theory…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose two</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">airlines on one…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose two</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">airlines on one</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">route face the</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">following</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payoffs.…</text>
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
  <figcaption>Figure 2: Games and Information — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Games and Information: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Games and Information: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Players, actions and</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payoffs must be written</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">down; if payoffs depend on</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">unobservable beliefs or…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Games are zero-sum.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Games and Information — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Games and Information: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Games and Information: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">When outcomes depend</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">on others' choices…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Players, actions and</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">payoffs must be…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Games are zero-sum.</text>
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
  <figcaption>Figure 4: Games and Information — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

The next two figures put the article's key numbers on axes to test the boundary; all numbers are teaching assumptions.

<figure>
  <svg role="img" aria-labelledby="fig-eco-025-games-and-information-en-5-title fig-eco-025-games-and-information-en-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-025-games-and-information-en-5-title">Equilibrium payoffs (teaching assumption)</title>
    <desc id="fig-eco-025-games-and-information-en-5-desc">Equilibrium payoffs. Cooperation pays most, but the temptation to defect keeps Nash at 3. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Equilibrium payoffs</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Nash, cooperate, defect, mixed</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">payoff</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">3.35</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1.7</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="149.6" width="42.1" height="86.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="144.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">3</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Nash</text>
<rect x="145.7" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">5</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Cooperate</text>
<rect x="220.9" y="236.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="231.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Defect</text>
<rect x="296.1" y="207.2" width="42.1" height="28.8" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="202.2" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">Mixed</text>
<rect x="371.3" y="236.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="231.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 5: Equilibrium payoffs (teaching assumption). Cooperation pays most, but the temptation to defect keeps Nash at 3; unit: payoff. Sample: teaching example in this article.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-eco-025-games-and-information-en-6-title fig-eco-025-games-and-information-en-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-025-games-and-information-en-6-title">Bids under asymmetric information (teaching assumption)</title>
    <desc id="fig-eco-025-games-and-information-en-6-desc">Bids under asymmetric information. At quality 80 the bid is 70 and cost 75, so no trade; high quality exits. Numbers are teaching assumptions, not official statistics.</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">Bids under asymmetric information</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">Quality 20 to 100</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">price</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">Buyer bid</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">Seller cost</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">90</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">60.3</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">30.6</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 168.7 L148.0 153.3 L242.0 138.0 L336.0 122.7 L430.0 107.3" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="168.7" r="3.2" fill="var(--accent)"/><text x="54.0" y="161.7" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">40</text>
<circle cx="148.0" cy="153.3" r="3.2" fill="var(--accent)"/><text x="148.0" y="146.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">50</text>
<circle cx="242.0" cy="138.0" r="3.2" fill="var(--accent)"/><text x="242.0" y="131.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">60</text>
<circle cx="336.0" cy="122.7" r="3.2" fill="var(--accent)"/><text x="336.0" y="115.7" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">70</text>
<circle cx="430.0" cy="107.3" r="3.2" fill="var(--accent)"/><text x="430.0" y="100.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">80</text>
<path d="M54.0 184.0 L148.0 161.0 L242.0 138.0 L336.0 115.0 L430.0 92.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="184.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="177.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">30</text>
<circle cx="148.0" cy="161.0" r="3.2" fill="var(--muted)"/><text x="148.0" y="154.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">45</text>
<circle cx="242.0" cy="138.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="131.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">60</text>
<circle cx="336.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="336.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">75</text>
<circle cx="430.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">90</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">20</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">40</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">60</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">80</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
  </svg>
  <figcaption>Figure 6: Bids under asymmetric information (teaching assumption). At quality 80 the bid is 70 and cost 75, so no trade; high quality exits; unit: price. Sample: teaching example in this article.</figcaption>
</figure>

## Exercises

1. Concept check: distinguish a dominant strategy from a Nash equilibrium in one sentence each, and say which is stronger.
2. Calculation: in the matrix above, if (Hold, Hold) paid (12, 12), how would the equilibrium change?
3. Conditions: give an auction example and explain when the winner's curse is more likely under common valuations.
4. **Source check (advanced).** In "Games and Information", which claim does registered core source [1] ("Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?") support? State the claim and give two checks for the source's currency and definition.
5. **Cross-article synthesis (advanced).** The Related section notes: | ECO-004 | Margin and Incentives | Prerequisite |. Using the core concepts of "Games and Information", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
6. **Key-point check.** In "Games and Information", what is the definition of the knowledge point "strategy", and what mechanism does it describe?
7. **Boundary check.** How does "Games and Information" describe the boundary of the knowledge point "strategy"? Give one example or counterexample from the article.
8. **Key-point check.** In "Games and Information", what is the definition of the knowledge point "equilibrium", and what mechanism does it describe?
9. **Boundary check.** How does "Games and Information" describe the boundary of the knowledge point "equilibrium"? Give one example or counterexample from the article.
10. **Key-point check.** In "Games and Information", what is the definition of the knowledge point "repeated games", and what mechanism does it describe?
11. **Boundary check.** How does "Games and Information" describe the boundary of the knowledge point "repeated games"? Give one example or counterexample from the article.

<details>
<summary>Suggested answers</summary>

**1.** A dominant strategy is better against every action the other player can take; a Nash equilibrium is a profile from which no player can improve by deviating alone. Dominance is stronger: any profile of dominant strategies is a Nash equilibrium, but not conversely.

**2.** (Hold, Hold) becomes the new Nash equilibrium; (Cut, Cut) is no longer an equilibrium, because against a rival who cuts, deviating back to Hold yields 12, above 5. Cutting is no longer strictly dominant either: when the rival holds, holding and cutting both pay 12.

**3.** With common valuations (bidders share the same underlying value but cannot observe it precisely), many bidders, and sealed bids, the winner is more likely to be the one who overestimated; the curse is weaker when valuations are private and precisely known.

**4.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?" (https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**5.** Reference answer: | ECO-004 | Margin and Incentives | Prerequisite |. In light of the article's core idea: Economics studies choices under scarcity[1]; game theory studies how rational participants act when one person's payoff depends on others' choices[3]; information economics studies how asym… Also state the boundary or counterexample: Games are zero-sum.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**6.** Reference answer — Definition: A strategy is a plan of action chosen in light of others' possible moves, including commitments, threats and forgone options. Mechanism: Strategies influence equilibrium by changing payoffs and expectations; a credible commitment must be observable and enforceable, while verbal threats may fail.

**7.** Reference answer — Boundary: Strategic analysis assumes actors can identify key moves and payoffs; incomplete information, emotion and multiple goals make an optimal strategy ambiguous. Example: For example, a supplier threatens to stop deliveries to late payers, but losing a large order may make the threat non-credible.

**8.** Reference answer — Definition: A game-theoretic equilibrium is a situation where, given others' strategies, no player can raise payoff by unilaterally changing strategy. Mechanism: Nash equilibrium requires each strategy to be a best response; multiple equilibria, mixed strategies and refinements address uncertainty and dynamics.

**9.** Reference answer — Boundary: Equilibrium need not be unique or desirable; coordination failure, multiple equilibria and shocks can trap outcomes, so selection criteria matter. Example: For example, if both shops charge 10 yuan, undercutting to 9 wins customers and raising to 11 loses them, so 10 may be an equilibrium.

**10.** Reference answer — Definition: A repeated game has the same players interacting over many periods, with observable history affecting future payoffs. Mechanism: Repetition enables punishments and rewards, so cooperation can emerge without formal contracts; discount factors, monitoring and horizon determine stability.

**11.** Reference answer — Boundary: Finite horizons can invite end-game defection; an infinite horizon is a stand-in for uncertainty, and punishments must be enforceable and understood. Example: For example, two long-term suppliers may refrain from poaching because retaliation would destroy future profit.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-025-01"></div>

<div data-photo="PH-ECO-025-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Economics is the study of how humans make decisions in the face of scarcity; scarcity means wants for goods, services and resources exceed what is available. |
| [2] Federal Trade Commission | Scope and purpose of the three core federal antitrust statutes (verbatim from the rendered page, 2026-11-03): The Sherman Act outlaws "every contract, combination, or conspiracy in restraint of trade," and any "monopolization, attempted monopolization, or conspiracy or combination to monopolize." The antitrust laws proscribe unlawful mergers and business practices in general terms, leaving courts to decide which ones are illegal based on the facts of each case. the antitrust laws have had the same basic objective: to protect the process of competition for the benefit of consumers These include plain arrangements among competing individuals or businesses to fix prices, divide markets, or rig bids. These acts are "per se" violations of the Sherman Act The page's body text never uses the word structure and never calls a monopoly structure illegal by itself. |
| [3] OpenStax | Game theory analyses decisions in which players receive payoffs based on others' choices; section 10.2 uses payoff matrices, dominant strategies and the prisoner's dilemma to show that cooperation can yield more than self-interested play. |
| [4] OpenStax | Adverse selection occurs before a transaction: high-risk buyers are more likely to buy insurance and the insurer cannot easily identify them. Moral hazard occurs after: insurance changes the insured party’s behavior. Both can thin a market. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Completeness of death registration with cause-of-death information (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Total final energy consumption (TFEC)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Literacy rate, youth total (% of people ages 15-24)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Poverty Headcount ($1.90 a day)-Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Unpaid Workers-Bottom 40 Percent (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important (accessed 2026-10-30)
2. Federal Trade Commission. *The Antitrust Laws*. Federal Trade Commission. https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws (accessed 2026-11-03)
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 10.2 Oligopoly*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/10-2-oligopoly (accessed 2026-11-21)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 16.2 Insurance and Imperfect Information*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/16-2-insurance-and-imperfect-information (accessed 2026-11-21)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Completeness of death registration with cause-of-death information (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SP.REG.DTHS.ZS> (accessed 2026-12-19)
8. World Bank. *Total final energy consumption (TFEC) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1_TOTAL.FINAL.ENERGY.CONSUM> (accessed 2026-12-19)
9. World Bank. *Literacy rate, youth total (% of people ages 15-24) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1_YOUTH.LITERACY.RATE> (accessed 2026-12-19)
10. World Bank. *Poverty Headcount ($1.90 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.1.90usd> (accessed 2026-12-19)
11. World Bank. *Unpaid Workers-Bottom 40 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unpaid.B40> (accessed 2026-12-19)
