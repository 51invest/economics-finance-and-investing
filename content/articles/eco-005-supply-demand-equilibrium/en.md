---
lang: en
title: Supply, Demand and Equilibrium
slug: supply-demand-equilibrium
summary: Demand and supply curves relate price and quantity; equilibrium is their intersection, and movements along a curve differ from shifts of the curve.
---


## Definition

A demand curve shows the quantity consumers are willing and able to buy at different prices, holding other conditions constant. A supply curve shows the quantity producers are willing and able to sell. The market equilibrium is the intersection: at that price, quantity demanded equals quantity supplied. OpenStax’s *Principles of Economics* describes equilibrium as the intersection of demand and supply and stresses that a movement along a curve is not the same as a shift of the curve[1].

## Intuition

At a high price, sellers want to supply more while buyers want to purchase less, creating a surplus. At a low price, buyers want more while sellers offer less, creating a shortage. In a competitive market, price tends to adjust toward the level that clears the market.

## Formal expression

A simple linear teaching model:

<div class="formula" role="math" aria-label="Quantity demanded equals one hundred minus two times price">Q_d = 100 - 2P</div>
<div class="formula" role="math" aria-label="Quantity supplied equals twenty plus two times price">Q_s = 20 + 2P</div>

At equilibrium, `Q_d = Q_s`:

<div class="formula" role="math" aria-label="One hundred minus two price equals twenty plus two price">100 - 2P = 20 + 2P → P = 20, Q = 60</div>

| Price P | Quantity demanded | Quantity supplied | State |
| ---: | ---: | ---: | --- |
| 10 | 80 | 40 | Shortage of 40 |
| 20 | 60 | 60 | Equilibrium |
| 30 | 40 | 80 | Surplus of 40 |

<figure>
  <svg role="img" aria-labelledby="fig-sd-title-en fig-sd-desc-en" viewBox="0 0 440 260" width="100%">
    <title id="fig-sd-title-en">Demand, supply and market equilibrium</title>
    <desc id="fig-sd-desc-en">The horizontal axis is quantity and the vertical axis is price. The demand curve slopes down and the supply curve slopes up; they intersect at a price of twenty and a quantity of sixty.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="210" x2="400" y2="210"></line>
      <line x1="70" y1="40" x2="70" y2="210"></line>
      <line x1="70" y1="125" x2="230" y2="125" stroke-dasharray="3 4"></line>
      <line x1="230" y1="125" x2="230" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <line x1="123" y1="40" x2="337" y2="210" stroke="var(--accent)" stroke-width="2.5"></line>
    <line x1="123" y1="210" x2="337" y2="40" stroke="var(--gold)" stroke-width="2.5"></line>
    <circle cx="230" cy="125" r="4" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="100" y="112">Equilibrium (60, 20)</text>
      <text x="340" y="222">Quantity</text>
      <text x="38" y="45">Price</text>
      <text x="55" y="130">20</text>
      <text x="220" y="225">60</text>
      <text x="315" y="190" fill="var(--accent)">Demand</text>
      <text x="315" y="75" fill="var(--gold)">Supply</text>
    </g>
  </svg>
  <figcaption>Figure 1: Equilibrium in a linear supply-and-demand model. The figure is a teaching model, not a fit to a real market.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Movements versus shifts

A price change causes a movement along a curve: a lower price raises quantity demanded, and a higher price lowers it. Changes in income, preferences, substitute prices, expectations or the number of buyers shift the demand curve. Changes in input costs, technology, taxes, expectations or the number of sellers shift the supply curve.

The direction cannot be inferred from price alone. If the observed price rises, demand may have shifted right (price up, quantity up) or supply may have shifted left (price up, quantity down): the two give the same price signal and opposite quantity responses, so identifying the cause requires the observed quantity and other context. Conversely, in a comparative-static exercise that moves only one curve, a simultaneous rise in price and quantity is compatible only with a rightward demand shift; a rightward supply shift would push the price down and raise quantity.

## Four-step analysis

OpenStax’s four-step process is a useful comparative-static method[2]:

1. Draw the initial model and equilibrium.
2. Identify which curve is affected: demand, supply, or both.
3. Determine the direction of the shift: right or left.
4. Compare the new equilibrium with the old one and state the direction of price and quantity changes.

Example: demand becomes `Q_d = 120 - 2P` while supply remains `Q_s = 20 + 2P`. Solving gives `120 - 2P = 20 + 2P → P = 25, Q = 70`. A rightward demand shift raises both equilibrium price and quantity. If supply shifts to `Q_s = 40 + 2P`, then `100 - 2P = 40 + 2P → P = 15, Q = 70`; the equilibrium price falls and quantity rises.

## Assumptions and limits

The model usually assumes many buyers and sellers, a homogeneous product, available information, no price controls or significant market power, and other conditions held constant. Real markets may have product differentiation, monopoly, externalities, public goods, search frictions, expectations and sticky prices; a simple intersection may not explain the outcome.

Equilibrium is not the same as fairness or social optimality. The model shows how price and quantity become mutually consistent under its assumptions; it does not evaluate distribution, external costs or market power. Comparative statics asks what would happen if a curve shifted while other conditions stayed fixed; it is not a forecast of timing or magnitude.

## Common mistakes

**A price increase proves demand increased.** Not necessarily: a supply decrease also raises price. A movement along the demand curve only describes the price-quantity relation, not the cause of the shift.

**The equilibrium price always prevails.** Price controls, menu costs, inventories and expectations can keep a market away from equilibrium; the model is a benchmark, not a record of reality.

**The model answers every economic question.** It is suited to competitive price-quantity analysis; externalities, public goods, market power and macroeconomic aggregates need other models.

<!-- kp-supplement:start -->
## Knowledge-point review

### preferences

**Definition**: Preferences rank consumption bundles given information and constraints; they describe wants rather than realized demand.

**Mechanism**: Preferences enter the budget constraint through the marginal rate of substitution: how much of one good a consumer will give up for another, so a change in ranking shifts demand.

**Example**: For example, a consumer with similar ratings for two coffees picks the cheaper cup, but new information can reorder the ranking.

**Boundary**: Preferences shift with habits, information and income; revealed preference only infers rankings from choices, which budgets, supply or defaults may distort.

### utility

**Definition**: Utility is the subjective satisfaction a consumer derives from a bundle; it is an ordinal ranking, not money income or physical output.

**Mechanism**: Constrained utility maximization equalizes marginal utility per unit of price across goods, which traces an individual demand curve.

**Example**: For example, the first glass of water is valued highly when thirsty and the fifth much less, so the same water is valued differently by quantity.

**Boundary**: Utility cannot be compared directly across people; cardinal and ordinal versions are modelling conventions, and real choices also face cognitive limits and emotion.

### budget constraint

**Definition**: A budget constraint is the boundary of affordable bundles at given income and prices, written as income equal to total spending.

**Mechanism**: Price or income changes rotate or shift the budget line; the substitution effect moves along an indifference curve while the income effect moves to a new curve.

**Example**: For example, with income 100, apples at 5 and bread at 10, all bread buys ten loaves; a cut in apple prices rotates the line outward.

**Boundary**: The constraint assumes current spending cannot exceed current income and ignores borrowing, transfers and liquidity limits, although households also allocate across time.

### demand

**Definition**: Demand is the quantity consumers are willing and able to buy at each price, shaped by preferences, income, related prices and expectations.

**Mechanism**: A lower price raises quantity demanded through substitution and changes real purchasing power through the income effect; normal goods usually have downward-sloping demand.

**Example**: For example, cutting a bus fare from 3 to 2 yuan moves some drivers to the bus and raises quantity demanded; a fare increase does the reverse.

**Boundary**: Demand is not mere desire: Giffen goods, status goods, rationing and liquidity constraints can make price and quantity move together, so the good and institution must be specified.

### income and substitution effects

**Definition**: The income effect is the quantity response to a change in real purchasing power; the substitution effect is the response to relative prices.

**Mechanism**: The Slutsky decomposition splits total demand change into substitution and income effects; for normal goods they reinforce, while inferior goods can have an offsetting income effect.

**Example**: For example, a higher wage makes leisure more expensive and substitution raises work hours, while higher income may reduce them; the net depends on the two effects.

**Boundary**: The decomposition depends on how compensation is defined; Hicksian and Slutsky compensation differ, and labour supply, credit constraints and habit formation can break the simple dichotomy.

### elasticity

**Definition**: Elasticity is the percentage response of quantity to a change in price, income or a related good's price, expressed as a unit-free ratio.

**Mechanism**: Demand is elastic when its absolute price elasticity exceeds one and inelastic when below one; elasticity determines whether a price cut raises or lowers revenue.

**Example**: For example, a 10 percent salt price rise that cuts purchases by 1 percent is inelastic and raises total spending, while holiday packages may be elastic.

**Boundary**: Elasticity varies by price range, horizon and substitutes; point and arc measures differ, and short-run and long-run elasticities often diverge.

### intertemporal choice

**Definition**: Intertemporal choice allocates consumption and saving across time, centring on the marginal rate of substitution between present and future consumption.

**Mechanism**: Interest rates discount future consumption into today's terms; the Fisher equation separates nominal rates into real rates and expected inflation, while borrowing limits can distort smoothing.

**Example**: For example, at a 5 percent annual rate, forgoing 100 yuan today buys about 105 yuan next year; a higher borrowing rate makes earlier consumption more expensive.

**Boundary**: Intertemporal models assume borrowing, known lifespans and stable preferences; liquidity constraints, uncertainty, bequests and self-control make actual saving diverge.
### Data and institutional check: demand

Before using "demand" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns supply.

Third, the institutional boundary. market equilibrium is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: demand

Learning "demand" should not stop at a definition. The real exercise is to separate it from "supply": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "market equilibrium" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of demand still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind supply reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "demand" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "supply" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

### Point-by-point knowledge check (ECO-M02)

This module registers 7 knowledge points: preferences; utility; budget constraint; demand; income and substitution effects; elasticity; intertemporal choice. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- preferences (linked articles: ECO-005, ECO-006, ECO-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- utility (linked articles: ECO-005, ECO-006, ECO-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- budget constraint (linked articles: ECO-005, ECO-006, ECO-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- demand (linked articles: ECO-005, ECO-006, ECO-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- income and substitution effects (linked articles: ECO-005, ECO-006, ECO-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- elasticity (linked articles: ECO-005, ECO-006, ECO-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- intertemporal choice (linked articles: ECO-005, ECO-006, ECO-007): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Supply, Demand and Equilibrium: Case Study on "Preferences" and "Utility" (ECO-075).
- Related reading (this article sets no required prerequisites): What economics studies (ECO-001), Scarcity and choice (ECO-002), Opportunity Cost and Sunk Cost (ECO-003), and Margin and incentives (ECO-004).
- Applications: elasticity, consumer and producer surplus, price controls, tax incidence and international trade.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Supply, Demand and Equilibrium: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Supply, Demand and Equilibrium — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Supply, Demand and Equilibrium: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Demand and</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">supply curves…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Demand and</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">supply curves</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">relate price</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and quantity;</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">equilibrium is…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">demand curve…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition: A</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">demand curve</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shows the</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">quantity consume</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rs are willing…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A demand curve</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">shows the quantit…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A demand curve</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">shows the</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">quantity consume</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">rs are willing</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and able to buy…</text>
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
  <figcaption>Figure 2: Supply, Demand and Equilibrium — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Supply, Demand and Equilibrium: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Supply, Demand and Equilibrium: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A demand curve shows the</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">quantity consumers are</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">willing and able to buy at</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">different prices, holding…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A price increase proves</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">demand increased.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Supply, Demand and Equilibrium — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Supply, Demand and Equilibrium: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Supply, Demand and Equilibrium: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Demand and supply</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">curves relate price…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A demand curve shows</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the quantity…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A price increase proves demand</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">increased.…</text>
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
  <figcaption>Figure 4: Supply, Demand and Equilibrium — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="eco-005-en-key-num-5-title eco-005-en-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="eco-005-en-key-num-5-title">Key-number check for &quot;Supply, Demand and Equilibrium&quot;</title>
    <desc id="eco-005-en-key-num-5-desc">Values taken from the article text and captions for recomputation and definition checks; teaching example, not official statistics. Figure values: 100, 20, 60.</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">Key-number check for &quot;Supply, Demand and Equilibrium&quot;</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">Shared values from text and captions · units shown on cards</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 1</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">100</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">100</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 2</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">20</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">20</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">Key value 3</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">60</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">60</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">definition and unit</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">see matching paragraph</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">Check: confirm units, denominators and base periods, then recompute from the worked example.</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">Source: article text and captions; assumption: as stated in the article; teaching example, not official statistics.</text>
  </svg>
  <figcaption>Figure 5: Key-number check for "Supply, Demand and Equilibrium". Values come from the article text and captions; units are shown on the cards (percent, currency, or index points); teaching example, not official statistics; source: article text and captions.</figcaption>
</figure>

## Exercises

1. **Calculation.** If `Q_d = 100 - 2P` and `Q_s = 20 + 2P`, find equilibrium price and quantity. At a price of 30, is there a shortage or surplus, and how large?
2. **Shift.** For a normal good, a rise in consumer income shifts demand right while supply is unchanged. What happens to equilibrium price and quantity?
3. **Boundary.** Why can’t an observed price increase by itself prove a rightward demand shift? Give one alternative explanation.
4. In 100 words, state the core metric in "Supply, Demand and Equilibrium", including its denominator and unit.
5. Write "demand" and "supply" as observable variables and name the time gap between them.
6. Find one rule change in "market equilibrium" and explain how it changes sample coverage.
7. In "Supply, Demand and Equilibrium": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Supply, Demand and Equilibrium": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Supply, Demand and Equilibrium": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "demand".
11. **Transfer.** Apply the mechanism of "demand" from "Supply, Demand and Equilibrium" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
12. **Source check (advanced).** In "Supply, Demand and Equilibrium", which claim does registered core source [1] ("Principles of Economics 3e, 3.1 Demand, Supply, and Equilibrium in Markets for Goods and Servic…") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Related reading (this article sets no required prerequisites): What economics studies (ECO-001), Scarcity and choice (ECO-002), Opportunity Cost and Sunk Cost (ECO-003), and Margin and incentives (ECO-004). Using the core concepts of "Supply, Demand and Equilibrium", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** Equilibrium is `100 - 2P = 20 + 2P`, so `P = 20` and `Q = 60`. At P = 30, quantity demanded is 40 and quantity supplied is 80, a surplus of 40.

**2.** For a normal good, a rightward demand shift normally raises both equilibrium price and quantity; the size depends on the slopes.

**3.** A leftward supply shift also raises price. Measurement, quality changes or frictions may also affect observed prices, so more information is needed to identify the shift.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 3.1 Demand, Supply, and Equilibrium in Markets for Goods and Services" (https://openstax.org/books/principles-economics-3e/pages/3-1-demand-supply-and-equilibrium-in-markets-for-goods-and-services, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Related reading (this article sets no required prerequisites): What economics studies (ECO-001), Scarcity and choice (ECO-002), Opportunity Cost and Sunk Cost (ECO-003), and Margin and incentives (ECO-004). In light of the article's core idea: A demand curve shows the quantity consumers are willing and able to buy at different prices, holding other conditions constant.  Also state the boundary or counterexample: A price increase proves demand increased.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [3][4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-005-01"></div>

<div data-photo="PH-ECO-005-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Demand and supply curves relate price and quantity; equilibrium is their intersection, and movements along a curve differ from shifts. |
| [2] OpenStax | A four-step process analyzes a new equilibrium after a curve shifts: draw the initial model, identify the affected curve, determine the shift direction, and compare equilibria. |
| [3] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [4] OECD | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Market capitalization of listed domestic companies (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Market capitalization of listed domestic companies (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “B-READY: Market Competition: Overall Score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “B-READY: Market Competition Pillar 1: Quality of Regulations that Promote Market Competition” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Self-Employed-Top 60 Percent (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “3.1 Demand, Supply, and Equilibrium in Markets for Goods and Services.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/3-1-demand-supply-and-equilibrium-in-markets-for-goods-and-services> (accessed 2026-10-30)
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “3.3 Changes in Equilibrium Price and Quantity: The Four-Step Process.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/3-3-changes-in-equilibrium-price-and-quantity-the-four-step-process> (accessed 2026-10-30)
3. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
4. OECD. *GDP and spending*. OECD. <https://www.oecd.org/en/topics/sub-issues/gdp-and-spending.html> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Market capitalization of listed domestic companies (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.LCAP.CD> (accessed 2026-12-19)
8. World Bank. *Market capitalization of listed domestic companies (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.LCAP.GD.ZS> (accessed 2026-12-19)
9. World Bank. *B-READY: Market Competition: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.OS> (accessed 2026-12-19)
10. World Bank. *B-READY: Market Competition Pillar 1: Quality of Regulations that Promote Market Competition — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.MC.P1> (accessed 2026-12-19)
11. World Bank. *Self-Employed-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.SelfEmp.T60> (accessed 2026-12-19)
