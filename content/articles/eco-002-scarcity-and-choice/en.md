---
lang: en
title: Scarcity and Choice
slug: scarcity-and-choice
summary: >-
  Scarcity means wants exceed what is available, so choice is unavoidable; the
  production possibilities frontier turns that trade-off into a boundary that
  can be calculated and compared.
---


## Definition

**Scarcity** is the condition in which wants for goods, services and resources exceed what is available.[1] It is not temporary unavailability, and it is not the same as poverty: it is a condition every society faces at all times, because time, land, labor, capital and technical knowledge are all limited.

Because of scarcity, choice cannot be avoided. Every choice forgoes other options, and the value of the best forgone option is the **opportunity cost**, treated fully in ECO-003.

## Intuition

A farmer has one field: more wheat means less corn. A student has one evening: mathematics or English. A country has limited doctors and beds: spare capacity is comfortable in a pandemic but costly in ordinary times.

Scarcity is not “things are few.” Air is usually not scarce, because at a zero price the amount available exceeds what people want; once maintaining clean air costs something, air becomes economically scarce.

## Formal expression

The **production possibilities frontier** (PPF) shows the combinations of two outputs an economy can produce with given resources, technology and time: points on the frontier use resources fully and efficiently, points inside it leave room for improvement, and points outside it cannot be reached under current conditions.[2]

Let the outputs be x and y, each measured in units of 10,000 items. One hypothetical frontier is:

<div class="formula" role="math" aria-label="y equals one hundred minus zero point zero one times x squared">y = 100 - 0.01x², 0 ≤ x ≤ 100</div>

Distinguish two ways to compute the cost of one more unit of x. The discrete difference is y(x) - y(x+1) = 0.02x + 0.01 units of y - 0.41 at x = 20 - while the derivative approximation dy/dx = 0.02x gives 0.40 at the same point. Both rise with x, which is **increasing opportunity cost**: resources are not perfectly interchangeable, so shifting more into x uses resources better suited to y[2]. The table below averages over segments of 20 units, (y(a) - y(b))/(b - a), giving 0.2, 0.6, 1.0, 1.4 and 1.8 - a different convention from the per-unit figures, and not to be mixed with them.

For a household this article writes the budget constraint in standard notation as p_x·x + p_y·y <= m, where x and y are quantities of two goods, p_x and p_y their prices, and m the budget available to those two. That is this article's own notation: none of the three registered sources states the inequality, so it is not offered as a cited claim. The slope of the boundary, -p_x/p_y, is then the opportunity cost of one unit of x in terms of y; changes in relative prices rotate the boundary, and income changes shift it (also the article's own framing).

## When it applies

1. **Scarcity differs from shortage.** A shortage is a market phenomenon at a given price, possibly caused by price controls or a temporary supply interruption; scarcity is the general relation between resources and wants.
2. **The frontier depends on assumptions.** Change resources, technology or the period and the frontier moves; it is a model, not a statistical estimate. Official estimates of potential output are the same kind of object: FRED notes that real potential GDP is the CBO's estimate of output with a high rate of use of capital and labor.[3]
3. **Two outputs are treated as homogeneous.** Real economies produce many goods; the two-good model keeps only the trade-off mechanism.
4. **Efficiency is not fairness.** Every point on the frontier is productively efficient, but which point is chosen involves distribution and value judgments.
5. **Scarcity does not dictate an allocation method.** Prices, queues, rationing, lotteries and custom can all allocate scarce resources.

## Worked example

At x = 20, y = 96; at x = 40, y = 84: 20 more units of x cost 12 units of y, or 0.6 units of y per unit of x on average. From x = 80 to 100, the average cost is 1.8 units of y per unit of x, three times as much.

In Figure 1, A (20, 96) and B (40, 84) lie on the frontier, C (40, 60) lies inside it and D (80, 60) lies outside. C means resources are not fully or efficiently used; D becomes feasible only with better technology or more resources.

## Reading and review

Scarcity and choice are two sides of one coin: limited resources create choice, and choice creates opportunity cost. The production possibility frontier draws what can be produced; inside the frontier is underuse, on it is the current technical limit; more guns mean less butter. The frontier moves with technology and resources and is also shaped by institutions. When using it, say whether the constraint is technical, temporal or institutional; do not attribute every “cannot” to scarcity. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-ppf-title fig-ppf-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-ppf-title">A hypothetical production possibilities frontier</title>
    <desc id="fig-ppf-desc">The horizontal axis is output x and the vertical axis is output y, each running from zero to one hundred in units of 10,000 items. A curve bowing outward runs from one hundred on the vertical axis to one hundred on the horizontal axis. Point A is (20, 96) and point B is (40, 84), both on the curve; point C is (40, 60), inside the curve; point D is (80, 60), outside the curve.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="30" x2="60" y2="210"></line>
      <line x1="60" y1="165" x2="380" y2="165" stroke-dasharray="3 4"></line>
      <line x1="60" y1="120" x2="380" y2="120" stroke-dasharray="3 4"></line>
      <line x1="60" y1="75" x2="380" y2="75" stroke-dasharray="3 4"></line>
      <line x1="140" y1="30" x2="140" y2="210" stroke-dasharray="3 4"></line>
      <line x1="220" y1="30" x2="220" y2="210" stroke-dasharray="3 4"></line>
      <line x1="300" y1="30" x2="300" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <path d="M60,30 Q220,30 380,210" fill="none" stroke="var(--accent)" stroke-width="2.5"></path>
    <circle cx="124" cy="37" r="4" fill="var(--accent)"></circle>
    <circle cx="188" cy="59" r="4" fill="var(--accent)"></circle>
    <circle cx="188" cy="102" r="4" fill="var(--gold)"></circle>
    <circle cx="316" cy="102" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="52" y="225">0</text>
      <text x="132" y="225">25</text>
      <text x="212" y="225">50</text>
      <text x="292" y="225">75</text>
      <text x="372" y="225">100</text>
      <text x="150" y="245">Output x (×10,000 items)</text>
      <text x="18" y="125" transform="rotate(-90 18 125)">Output y (×10,000 items)</text>
      <text x="132" y="52">A (20, 96)</text>
      <text x="194" y="74">B (40, 84)</text>
      <text x="194" y="118">C (40, 60)</text>
      <text x="292" y="92">D (80, 60)</text>
    </g>
  </svg>
  <figcaption>Figure 1: A hypothetical production possibilities frontier, y = 100 - 0.01x². A and B lie on the frontier, C inside it and D outside it. The curve is a teaching model, not statistics for any country.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

Data table (each column compares with the previous one, 20 more units of x):

| x (×10,000 items) | 0 | 20 | 40 | 60 | 80 | 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| y (×10,000 items) | 100 | 96 | 84 | 64 | 36 | 0 |
| Average opportunity cost in the segment (units of y) | — | 0.2 | 0.6 | 1.0 | 1.4 | 1.8 |

## Common mistakes

**Scarcity means shortage or poverty.** A shortage is a short-run price or supply phenomenon; poverty is a level of income; rich societies face scarcity too.

**Free goods are not scarce.** Goods that are free but rationed by queues or quantity limits are still scarce; they are allocated with time rather than price.

**A point inside the frontier means resources are unused.** It may also mean misallocation or inefficient use of technology; the frontier itself depends on assumptions.

**Opportunity cost is the money spent.** Opportunity cost is valued by the next-best use forgone; see ECO-003.

### Decision sheet: scarcity, choice and production possibilities frontier on one table

This sheet does not repeat the definition of “Scarcity and Choice”. It puts “scarcity”, “choice” and “production possibilities frontier” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in scarcity would move production possibilities frontier? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of scarcity first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between scarcity and choice? “Scarcity means shortage or poverty.” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from choice to production possibilities frontier. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-002: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-002: Write the refutation. If scarcity rises and production possibilities frontier does not move as expected, choice may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-002: Bring the institution back. scarcity is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-002: If only one line can survive, keep the threshold for production possibilities frontier: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-002: This sheet is not a one-off exercise. Whenever a new number appears, return to the scarcity or production possibilities frontier cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-002: When archiving the sheet for “Scarcity and Choice”, write the scarcity and production possibilities frontier headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-002: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Boundary case: a point inside the frontier is not always waste

Use y = 100 - 0.01x². At x = 40 the frontier gives y = 84. An actual bundle of (40, 60) is 24 units of y inside the frontier. The gap can come from three different causes: unused resources, inefficient allocation, or weak demand that keeps producers from running at capacity. A point inside the frontier alone does not tell which.

Check employment first. If only 90% of labour is used, moving to full employment might raise y from 60 toward 84; the gap is mainly unused resources. If labour is fully employed but firms idle capacity because orders are weak, the gap is a demand problem, not technical inefficiency. Pushing the point to the frontier would only produce y that cannot be sold.

Now change technology. If innovation moves the frontier to y = 110 - 0.01x², the frontier at x = 40 rises from 84 to 94, adding 10 units of y from the same inputs. The old point (40, 84) is now inside the frontier, but the old production was not waste; the frontier moved. Judging new output against the old frontier misreads innovation as inefficiency.

| Case | Frontier y at x = 40 | Actual y | Reading |
| --- | ---: | ---: | --- |
| Initial frontier | 84 | 60 | Unused resources, poor allocation, or weak demand; check further |
| Employment 90% → 100% | 84 | Near 84 | Gap mainly from unused resources |
| Technology shifts frontier | 94 | 84 | Old point is inside because the frontier moved, not because of waste |

The boundaries: inside is not automatically inefficient, outside is not automatically impossible, and a moving frontier is not a behavioural change. Check input utilisation, demand, and technology together; do not replace all three with one “efficiency” label. Calling every inside point “waste” turns a demand recession into a supply failure.

## Related

- Prerequisite: What economics studies (ECO-001).
- Continue with: Opportunity cost and sunk cost (ECO-003), Margin and incentives (ECO-004), Supply, Demand and Equilibrium (ECO-005).
- Economics station: [back to the station](../../)
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Scarcity and Choice: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Scarcity and Choice — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity and Choice: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity means</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">wants exceed…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity means</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">wants exceed</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">what is availabl</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e, so choice is</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">unavoidable…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity is the…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity is the</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">prerequisite in</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">which wants for</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">goods, services…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">At x = 20, y =</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">96; at x = 40, y…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">At x = 20, y =</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">96; at x = 40,</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">y = 84: 20 more</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">units of x cost</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">12 units of y…</text>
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
  <figcaption>Figure 2: Scarcity and Choice — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Scarcity and Choice: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity and Choice: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity is the condition</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">in which wants for goods,</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">services and resources</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exceed what is available.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity means shortage or</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">poverty.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Scarcity and Choice — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Scarcity and Choice: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity and Choice: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity means wants</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">exceed what is…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity is the</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">condition in which…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Scarcity means shortage or</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">poverty.…</text>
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
  <figcaption>Figure 4: Scarcity and Choice — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** Are these mainly scarcity or shortage? A. Leafy vegetables run out for two weeks after a typhoon; B. A day has only 24 hours whatever the income.
2. **Calculation.** With y = 100 - 0.01x², find y at x = 50 and the average opportunity cost from x = 40 to 50.
3. **Conditions.** Why are all points on the frontier efficient without all of them being worth choosing?
4. Explain the causal chain between “scarcity” and “choice” with the article's framework, and name one observable indicator.
5. In "Scarcity and Choice": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Transfer.** Apply the mechanism of "scarcity" from "Scarcity and Choice" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
7. **Source comparison.** Compare source [1], Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
8. **Source check (advanced).** In "Scarcity and Choice", which claim does registered core source [1] ("Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: What economics studies (ECO-001). Using the core concepts of "Scarcity and Choice", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Scarcity and Choice" and state one assumption or boundary.
11. **Condition check.** Condition 1 in the "when it applies" section of "Scarcity and Choice" is: Scarcity differs from shortage. A shortage is a market phenomenon at a given price, possibly caused by price controls or a temporary supply interrupti Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** A is a shortage: a temporary supply interruption with price adjustment; B is scarcity: the total amount of time is fixed.

**2.** y = 100 - 0.01 × 2,500 = 75; from x = 40 to 50, y falls from 84 to 75, so 9 units of y are forgone, or 0.9 units of y per unit of x on average.

**3.** Efficiency only means one output cannot rise without the other falling; which point to choose depends on how the two outputs and their distribution are valued, a value judgment.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?" (https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisite: What economics studies (ECO-001). In light of the article's core idea: Scarcity is the condition in which wants for goods, services and resources exceed what is available.[1] It is not temporary unavailability, and it is not the same as poverty: it is a condit… Also state the boundary or counterexample: Scarcity differs from shortage.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Scarcity is the condition in which wants for goods, services and resources exceed what is available.[1] It is not temporary unavailability, and it is not the same as poverty: it is a condit… Boundary or assumption: Scarcity differs from shortage. 

**11.** Reference answer: Scarcity differs from shortage. A shortage is a market phenomenon at a given price, possibly caused by price controls or a temporary supply interruption; scarcity is the general relation between resources and wants. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-002-01"></div>

<div data-photo="PH-ECO-002-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Scarcity means wants for goods, services and resources exceed what is available, so choices must be made. |
| [2] OpenStax | The production possibilities frontier shows trade-offs, its slope is opportunity cost, marginal opportunity cost rises with output, points on the frontier are productively efficient, inside points are inefficient and outside points are unattainable. |
| [3] Federal Reserve Bank of St. Louis (FRED) | The output limit at high resource use can be represented by an official estimate: real potential GDP is the CBO's estimate of output with a high rate of use of capital and labor resources, a model-based estimate rather than a direct observation. |
| [4] OpenStax | Used to check the public definition or institutional background for “scarcity” and “choice”; all worked numbers remain teaching assumptions. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Wood charcoal production quantity (tonnes)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Wood fuel production quantity (CUM, solid volume units)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Land under barley production (hectares)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Land under cereal production (hectares)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Agriculture production index (1999-2001 = 100)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. OpenStax. *Principles of Economics 3e*, “1.1 What Is Economics, and Why Is It Important?” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important> (accessed 2026-10-30)
2. OpenStax. *Principles of Economics 3e*, “2.2 The Production Possibilities Frontier and Social Choices.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/2-2-the-production-possibilities-frontier-and-social-choices> (accessed 2026-10-30)
3. Federal Reserve Bank of St. Louis. “Real Potential Gross Domestic Product (GDPPOT).” FRED series notes. License: FRED terms (cite-only, no republication). <https://fred.stlouisfed.org/series/GDPPOT> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.2 Microeconomics and Macroeconomics*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-2-microeconomics-and-macroeconomics
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Wood charcoal production quantity (tonnes) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.FRST.PROD.CHAR> (accessed 2026-12-19)
8. World Bank. *Wood fuel production quantity (CUM, solid volume units) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.FRST.PROD.WOOD> (accessed 2026-12-19)
9. World Bank. *Land under barley production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.BLY.HA> (accessed 2026-12-19)
10. World Bank. *Land under cereal production (hectares) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.LND.CREL.HA> (accessed 2026-12-19)
11. World Bank. *Agriculture production index (1999-2001 = 100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.PRD.AGRI.XD> (accessed 2026-12-19)
