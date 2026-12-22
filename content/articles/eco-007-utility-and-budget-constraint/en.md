---
lang: en
title: Utility and the Budget Constraint
slug: utility-and-budget-constraint
summary: >-
  Utility measures the satisfaction a consumer gets from a bundle, while the
  budget constraint marks what is affordable; the best bundle equalizes marginal
  utility per yuan.
---

## Definition

**Utility** is the satisfaction a consumer derives from a bundle of goods. The **budget constraint** is the condition that spending does not exceed income at given prices; the budget line shows bundles that spend all income. Together they determine the best affordable bundle. OpenStax's *Principles of Economics 3e* defines the budget constraint as the combinations of two goods that are affordable [2] and states the utility-maximizing rule as equal marginal utility per dollar across goods [1].

## Intuition

Suppose a consumer has 120 yuan a month for meals at 10 yuan and books at 20 yuan. One more book costs two meals [2]. A book costs twice as much as a meal, so even if the last book adds more satisfaction than the last meal, the book is not automatically the better buy: compare satisfaction per yuan. Spending shifts toward the good with higher marginal utility per yuan until the last yuan on each delivers the same satisfaction. No small reallocation can then raise total utility.

## Formal expression

The budget constraint is `10X + 20Y ≤ 120`; spending all income makes it hold with equality, giving the budget line
`10X + 20Y = 120`,
where X is meals and Y is books. The intercepts are 12 and 6, and the slope is `-10/20 = -0.5`: one more book requires giving up two meals.

Assume the utility function `U = √(X·Y)` (a teaching assumption, measured in "utils"). Marginal utilities are
`MU_X = ΔU/ΔX = 0.5·√(Y/X)`,
`MU_Y = ΔU/ΔY = 0.5·√(X/Y)`.
The optimum satisfies `MU_X / P_X = MU_Y / P_Y`, equivalently `MU_X / MU_Y = P_X / P_Y`. At X = 6 and Y = 3, `MU_X ≈ 0.354` and `MU_Y ≈ 0.707`; utility per yuan is `0.0354` for both. Spending is 60 + 60 = 120 yuan and `U = √18 ≈ 4.24`.

## When it applies

1. **Income and prices are given.** The consumer neither borrows nor saves within the period, so the budget is a one-period spending limit.
2. **Goods are divisible.** The equality holds for an interior solution with small adjustments. For whole books or minimum purchase quantities, compare total utility of feasible bundles instead.
3. **Preferences are stable and rankable.** Utility is ordinal: only the ranking matters, and utility units are not comparable across people.
4. **No uncertainty or strategic interaction.** Prices and quality are known, and one person's choice does not depend on others' actions.
5. **Corner solutions need a separate test.** When only one good is consumed, the condition becomes an inequality; the equality should not be applied mechanically.

Scope note: “utility is ordinal” is a textbook modeling convention used here. OpenStax 6.1 states clearly that different people's utils cannot be compared and that one person's utils are subjective, but it does not use the term “ordinal utility.” This article presents the full sentence as a methodological statement, not a quotation from the registered sources.

## Worked example

With the 120 yuan budget, 10 yuan meals, 20 yuan books, and `U = √(X·Y)`:

| Bundle | Meals X | Books Y | Spending | Utility |
| --- | ---: | ---: | ---: | ---: |
| A | 12 | 0 | 120 | 0 |
| B | 8 | 2 | 120 | 4.00 |
| C | 6 | 3 | 120 | 4.24 |
| D | 4 | 4 | 120 | 4.00 |
| E | 0 | 6 | 120 | 0 |

Bundle C has the highest utility. Moving from B to C gives up two meals and adds one book; spending stays at 120 yuan and utility rises from 4.00 to 4.24. At C the last yuan spent on each good yields the same marginal utility, so further swapping lowers utility. All figures are teaching assumptions, not a real household.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-budget-title fig-budget-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-budget-title">Budget line and the optimal consumption bundle</title>
    <desc id="fig-budget-desc">The horizontal axis is meals and the vertical axis is books. The budget line runs from 12 meals and 0 books to 0 meals and 6 books; the optimal bundle C is 6 meals and 3 books. Every point on the line is affordable.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="210" x2="60" y2="45"></line>
    </g>
    <line x1="360" y1="210" x2="60" y2="60" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="210" cy="135" r="4.5" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="352" y="226">12</text>
      <text x="44" y="64">6</text>
      <text x="40" y="226">0</text>
      <text x="312" y="245">meals X</text>
      <text x="12" y="38">books Y</text>
      <text x="245" y="192" fill="var(--accent)">10X + 20Y = 120</text>
      <text x="218" y="128" fill="var(--gold)">C (6, 3)</text>
    </g>
  </svg>
  <figcaption>Figure 1: the budget line 10X+20Y=120 and the optimal bundle C (6 meals, 3 books). Every bundle on the line is affordable; C delivers the highest utility in the table. A teaching model, not real consumption data.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**Utility means usefulness or moral worth.** Utility only ranks a consumer's own preferences; a "useful" good may be disliked.

**The budget constraint requires spending all income.** The constraint is "no more than"; saving is also a use of income.

**Diminishing marginal utility means total utility falls.** Total utility keeps rising while marginal utility is positive, only more slowly.

**The equal-marginal rule compares average utility.** It compares the marginal utility of the last unit per yuan, not an average.

**Utility can be compared across people.** Consumer theory needs only a personal ranking; utility numbers do not show who is happier.

### Decision sheet: utility, budget constraint and marginal utility on one table

This sheet does not repeat the definition of “Utility and the Budget Constraint”. It puts “utility”, “budget constraint” and “marginal utility” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in utility would move marginal utility? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of utility first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between utility and budget constraint? “Utility means usefulness or moral worth.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from budget constraint to marginal utility. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-007: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-007: Write the refutation. If utility rises and marginal utility does not move as expected, budget constraint may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-007: Bring the institution back. utility is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-007: If only one line can survive, keep the threshold for marginal utility: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-007: This sheet is not a one-off exercise. Whenever a new number appears, return to the utility or marginal utility cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-007: When archiving the sheet for “Utility and the Budget Constraint”, write the utility and marginal utility headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-007: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Boundary case: price, income, and compensation are not the same thing

Take a budget of 120, a price of 10 for x and 20 for y, and utility U = √(xy). The optimum satisfies MUx/MUy = p_x/p_y, so y/x = 10/20 = 0.5. Substituting into the budget gives x = 6, y = 3, and U = √18 ≈ 4.24.

Now raise the price of y to 30 while keeping the nominal budget at 120. The optimum becomes y/x = 10/30, i.e. 1/3, so x = 6, y = 2, and U = √12 ≈ 3.46. A 50% price increase cuts consumption from 3 to 2 and utility by about 18.4%. A constant nominal budget does not mean constant purchasing power; the relative price changed, and the budget line's slope moved from -0.5 to -0.33.

How much income restores U = 4.24? At p_y = 30, maximum utility is m/(2√(p_x p_y)) = m/(2√300) ≈ m/34.64. Setting this equal to 4.24 gives m ≈ 147. Buying the old basket (6x, 3y) would cost 150, but Hicksian compensation is about 147 because the consumer substitutes the cheaper x for some y. Paying 150 would overshoot the original utility.

| Case | Prices (p_x, p_y) | Budget m | Optimum (x, y) | Utility U |
| --- | --- | ---: | --- | ---: |
| Initial | 10, 20 | 120 | 6, 3 | 4.24 |
| y price +50% | 10, 30 | 120 | 6, 2 | 3.46 |
| Old-basket compensation | 10, 30 | 150 | 7.5, 2.5 | 4.33 |
| Utility compensation | 10, 30 | 147 | 7.35, 2.45 | 4.24 |

Three boundaries follow. First, separate price changes from income changes. Second, compensate utility, not the old basket. Third, utility is ordinal: the gap between 4.24 and 3.46 is comparable only inside this setup, not between people. If observed consumption does not respond to relative prices, check rationing, habit, or non-substitutability before declaring that demand has failed.

## Related

- Prerequisites: scarcity and choice (ECO-002), margin and incentives (ECO-004).
- Related: elasticity of demand (ECO-006), production and cost (ECO-008), competition and monopoly (ECO-009).
- See also: Supply, Demand and Equilibrium (ECO-005).
- Background: [5] Stanford Encyclopedia of Philosophy; used only to check the concept and institutional convention, not to replace numbers in the body.
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Utility and the budget constraint must be read together; “what people like” alone has no economic content. The budget set limits affordable bundles, the utility function ranks them, and diminishing marginal utility explains why spending does not concentrate on one good. The optimum equalises marginal utility per unit of price; otherwise a dollar moved from low to high marginal utility improves the outcome. Utility is an ordinal ranking, not an observable cardinal quantity; interpersonal comparison needs extra assumptions. Public references for the institutional definitions are cited [3][4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Utility and the Budget Constraint: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Utility and the Budget Constraint — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Utility and the Budget Constraint: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Utility measures</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">the satisfaction…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Utility measures</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> the satisfactio</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">n a consumer</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">gets from a</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bundle, while…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Utility is the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Utility is the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">satisfaction a</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">consumer derives</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> from a bundle…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">With the 120</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">yuan budget, 10…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">With the 120</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan budget, 10</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan meals, 20</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan books, and</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">U = √(X·Y): |…</text>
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
  <figcaption>Figure 2: Utility and the Budget Constraint — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Utility and the Budget Constraint: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Utility and the Budget Constraint: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Utility is the satisfaction</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a consumer derives from a</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">bundle of goods.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Utility means usefulness or</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">moral worth.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Utility and the Budget Constraint — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Utility and the Budget Constraint: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Utility and the Budget Constraint: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Utility measures the</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">satisfaction a…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Utility is the</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">satisfaction a…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Utility means usefulness or</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">moral worth.…</text>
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
  <figcaption>Figure 4: Utility and the Budget Constraint — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** Which is the budget line (the budget constraint holding with equality)? A. `10X + 20Y = 120`; B. `U = √(X·Y)`; C. `MU_X/P_X = MU_Y/P_Y`; D. `P = MC`.
2. **Calculation.** Income rises to 180 yuan while prices and the utility function stay the same. What are the optimal bundle and utility?
3. **Conditions.** Why can the equal-marginal rule not be used directly when books can only be bought whole?
4. Explain the causal chain between “utility” and “budget constraint” with the article's framework, and name one observable indicator.
5. In "Utility and the Budget Constraint": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
7. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Utility and the Budget Constraint". Explain what evidence each type of claim would need to stand.
8. **Source check (advanced).** In "Utility and the Budget Constraint", which claim does registered core source [1] ("Principles of Economics 3e, 6.1 Consumption Choices") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: scarcity and choice (ECO-002), margin and incentives (ECO-004). Using the core concepts of "Utility and the Budget Constraint", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Utility and the Budget Constraint" and state one assumption or boundary.
11. **Condition check.** Condition 1 in the "when it applies" section of "Utility and the Budget Constraint" is: Income and prices are given. The consumer neither borrows nor saves within the period, so the budget is a one-period spending limit. Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** A. B is the utility function, C is the optimum condition, and D is a competitive firm's pricing rule.

**2.** The optimum requires `Y = 0.5X`; the budget `10X + 20Y = 180` becomes `20X = 180`, so X = 9, Y = 4.5, and `U = √40.5 ≈ 6.36`.

**3.** The equality assumes small adjustments. Whole books change quantity in lumps, so compare the total utility of adjacent feasible bundles or use a discrete marginal-utility table.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 6.1 Consumption Choices" (https://openstax.org/books/principles-economics-3e/pages/6-1-consumption-choices, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisites: scarcity and choice (ECO-002), margin and incentives (ECO-004). In light of the article's core idea: Utility is the satisfaction a consumer derives from a bundle of goods.  Also state the boundary or counterexample: Income and prices are given.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Utility is the satisfaction a consumer derives from a bundle of goods.  Boundary or assumption: Income and prices are given. 

**11.** Reference answer: Income and prices are given. The consumer neither borrows nor saves within the period, so the budget is a one-period spending limit. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-007-01"></div>

<div data-photo="PH-ECO-007-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Utility is the satisfaction from a consumption bundle; the utils of different people cannot be compared; the budget constraint lists affordable combinations; the optimum equalizes marginal utility per dollar across goods. |
| [2] OpenStax | The budget constraint can be written as Budget = P1Q1 + P2Q2; moving along it means giving up one good for another, and the forgone amount is the opportunity cost. |
| [3] OpenStax | Used to check the public definition or institutional background for “utility” and “budget constraint”; all worked numbers remain teaching assumptions. |
| [4] OpenStax | Used to check the public definition or institutional background for “utility” and “budget constraint”; all worked numbers remain teaching assumptions. |
| [5] Stanford Encyclopedia of Philosophy | Background and institutional entry point only; used to check the historical origin or official convention behind the concept. Numbers in the body still follow the original sources. |
| [6] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank World Development Indicators series “Central government debt, total (current LCU)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Poverty Gap ($2.50 a day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Poverty Gap ($4 a day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Poverty Severity ($1.90 a day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Poverty Severity ($2.50 a day)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | The World Bank Open Data indicator “Unemployed (%)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "6.1 Consumption Choices." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/6-1-consumption-choices> (accessed 2026-10-30)
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "2.1 How Individuals Make Choices Based on Their Budget Constraint." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-1-how-individuals-make-choices-based-on-their-budget-constraint> (accessed 2026-10-30)
3. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
5. Stanford Encyclopedia of Philosophy. *Normative Theories of Rational Choice: Expected Utility*. Stanford Encyclopedia of Philosophy. <https://plato.stanford.edu/archives/spr2026/entries/rationality-normative-utility/> (accessed 2026-11-25)
6. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
8. World Bank. *Central government debt, total (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.DOD.TOTL.CN> (accessed 2026-12-19)
9. World Bank. *Poverty Gap ($2.50 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PGap.2.5usd> (accessed 2026-12-19)
10. World Bank. *Poverty Gap ($4 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PGap.Poor4uds> (accessed 2026-12-19)
11. World Bank. *Poverty Severity ($1.90 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PSev.1.90usd> (accessed 2026-12-19)
12. World Bank. *Poverty Severity ($2.50 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PSev.2.5usd> (accessed 2026-12-19)
13. World Bank. *Unemployed (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unemp.All> (accessed 2026-12-19)
