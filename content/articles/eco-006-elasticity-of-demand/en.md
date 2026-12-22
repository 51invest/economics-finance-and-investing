---
lang: en
title: Elasticity of Demand
slug: elasticity-of-demand
summary: >-
  Price elasticity of demand measures how responsive quantity demanded is to
  price, and so how revenue moves when a price changes.
---

## Definition

**Price elasticity of demand** measures how responsive quantity demanded is to price: the percentage change in quantity demanded divided by the percentage change in price, as defined in OpenStax's *Principles of Economics 3e* [1].

## Intuition

A 10% rise in the price of insulin barely changes prescriptions. A 10% rise for one coffee brand sends customers elsewhere. The same increase produces very different changes in quantity, and so in revenue: one seller collects more, the other less. Elasticity puts a scale on responsiveness. (Both cases are scenarios this article constructs; the numbers for insulin and branded coffee are not taken from any source registered here - USDA ERS reports estimated agricultural demand elasticities, not these two examples.)

## Formal expression

<div class="formula" role="math" aria-label="Price elasticity of demand equals percentage change in quantity demanded divided by percentage change in price">E_d = % change in quantity demanded ÷ % change in price</div>

Starting-point measures depend on direction, so the **midpoint method** averages the two points in each denominator [1]:

<div class="formula" role="math" aria-label="Midpoint formula">E_d = [ΔQ ÷ ((Q₁ + Q₂) ÷ 2)] ÷ [ΔP ÷ ((P₁ + P₂) ÷ 2)]</div>

| Absolute value | Name | Meaning |
| --- | --- | --- |
| Above 1 | elastic | Responds more than proportionally |
| Equal to 1 | unitary | Both changes equal |
| Below 1 | inelastic | Responds less than proportionally |

Demand slopes down, so E_d is usually negative and absolute values are compared. Total revenue is `TR = P × Q`: with elastic demand a price rise cuts quantity proportionally more, so revenue falls; with inelastic demand revenue rises [2].

## When it applies

1. **Along a given demand curve.** Income, substitute prices or preferences shift the curve, not move along it.
2. **Over a stated horizon.** Demand is usually more elastic in the long run, when habits and substitutes can adjust. This is the article's own general framing: the two OpenStax pages fetched this round contain no readable sentence on the horizon in their static HTML (the phrase "time horizon" appears 0 times in the stripped text), so no citation marker is attached.
3. **What makes demand elastic.** Close substitutes, luxury status, a large budget share and many uses raise elasticity. This four-part rule of thumb is the article's own summary; none of it is covered by this article's registered supports, so it carries no citation marker.
4. **Elasticity is not slope.** On one straight line the high-price range is elastic and the low-price range inelastic; only constant-elasticity demand is the same everywhere.
5. **Estimates have boundaries.** The USDA Economic Research Service database collects US academic and government estimates and states that it is no longer updated [3]; one figure cannot be carried to another market or period.

## Worked example

A café sells 100 cups a day at ¥10 (Chinese yuan) and 80 cups at ¥12 (teaching assumptions).

| Item | Original | New | Midpoint |
| --- | ---: | ---: | ---: |
| Price (¥) | 10 | 12 | 11 |
| Quantity (cups/day) | 100 | 80 | 90 |

Quantity changes by 20 ÷ 90 = 22.22% and price by 2 ÷ 11 = 18.18%, so `E_d = -22.22% ÷ 18.18% = -1.22`. The absolute value, 1.22, is above 1, so demand is elastic here.

Revenue moves from 10 × 100 = ¥1,000 to 12 × 80 = ¥960, a fall of ¥40 (-4%). A 20% price rise measured from the starting point, with falling revenue, matches the elastic case. Another price range gives a different elasticity.

## Reading and review

Demand elasticity measures the relative response of quantity to price; the “relative” matters more than the absolute. The midpoint formula avoids getting different elasticities for a price rise and fall. Above 1, a price cut raises total revenue; below 1, it lowers revenue; at 1, revenue is unchanged. Substitutes, budget share, time horizon and necessity shift elasticity, and the same good can have different elasticity in different price ranges. Policy evaluation must not assume a constant elasticity or tax incidence and subsidy effects will be misstated. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figure

<figure>
  <svg role="img" aria-labelledby="fig-ed-title fig-ed-desc" viewBox="0 0 440 260" width="100%">
    <title id="fig-ed-title">Two price and quantity points on a demand curve</title>
    <desc id="fig-ed-desc">The horizontal axis is cups per day and the vertical axis is price in yuan. The demand curve slopes down, with point A at 100 cups and 10 yuan and point B at 80 cups and 12 yuan. Between the points price rises and quantity falls.</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="70" y1="210" x2="400" y2="210"></line>
      <line x1="70" y1="40" x2="70" y2="210"></line>
      <line x1="70" y1="130" x2="330" y2="130" stroke-dasharray="3 4"></line>
      <line x1="330" y1="130" x2="330" y2="210" stroke-dasharray="3 4"></line>
      <line x1="70" y1="114" x2="280" y2="114" stroke-dasharray="3 4"></line>
      <line x1="280" y1="114" x2="280" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <line x1="80" y1="50" x2="380" y2="146" stroke="var(--accent)" stroke-width="2.5"></line>
    <circle cx="330" cy="130" r="4" fill="var(--text)"></circle>
    <circle cx="280" cy="114" r="4" fill="var(--text)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="46" y="134">10</text>
      <text x="46" y="118">12</text>
      <text x="272" y="226">80</text>
      <text x="322" y="226">100</text>
      <text x="382" y="226">cups/day</text>
      <text x="46" y="54">¥</text>
      <text x="338" y="126">A</text>
      <text x="266" y="108">B</text>
      <text x="300" y="166" fill="var(--accent)">demand</text>
    </g>
  </svg>
  <figcaption>Figure 1: The demand curve between two points. A teaching model, not store data; values are in the table above.; sample: the article’s own argument; units as stated in the text.</figcaption>
</figure>

## Common mistakes

**Elasticity equals slope.** Slope carries units, and elasticity differs along one straight line; elasticity compares percentages.

**More elastic is better.** Elasticity only describes responsiveness: elastic demand makes a price rise cut revenue, inelastic demand the opposite; neither is good or bad.

**A price rise always raises revenue.** Only with inelastic demand; with elastic demand a price rise reduces total revenue.

**Elasticity is a fixed constant.** Except for constant-elasticity demand it changes with price and range, so estimates travel badly across markets.

## Reading checklist

A final caution is that elasticity changes with the time horizon. Short-run demand is often inelastic because habits and contracts adjust slowly; long-run demand is more elastic as substitutes and capital adapt. Policy evaluated on a short window can therefore miss the larger long-run response.

## Further check

Before applying “Elasticity of Demand”, test the weakest link between “price elasticity of demand” and “midpoint method”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


## Decision sheet: check revenue before trusting the elasticity

Write three lines first: price, quantity and revenue. At 10 yuan, 100 cups and 1,000 yuan revenue; after raising the price to 12 yuan, 80 cups and 960 yuan revenue. The midpoint own-price elasticity is about -1.22. Revenue fell by 40 yuan, so the price rise failed the revenue test.

Then put substitutes on the same sheet. If a competitor cuts its price by 5% and this shop loses another 4 cups, booking the change as this shop's demand response to the competitor's price gives a cross elasticity of about +0.44. If members give up only 1 cup, the cross elasticity falls to about +0.11. A high own elasticity does not prove substitutes are strong; channels and membership structure change the transmission.

The decision is not 'raise price whenever elasticity is below one'. It is whether revenue and gross profit improve together. If gross profit rises while revenue falls, the move may still be worth it; if both fall, the shop is simply handing customers to substitutes. Put marginal cost, member retention and competitor response on the same sheet.

Refutation: if revenue rises after the price increase, demand is stickier than measured; if the sales loss after a competitor's cut is close to the loss from the own-price rise, cross elasticity was underestimated. The residual risk is income elasticity and long-run member migration, which a single price experiment cannot measure.

Recompute gross profit. If marginal cost is 4 yuan per cup, gross profit before the price rise is 600 yuan; after the rise, 80 cups at 8 yuan margin give 640 yuan. Revenue falls 40 yuan while gross profit rises 40 yuan. When revenue and gross profit move in opposite directions, the decision depends on the objective and constraints, not on one metric.

Put fixed cost on the same sheet. If the shop carries 30,000 yuan of monthly fixed cost, 100 cups at 6 yuan margin cover only 600 yuan; after the rise, 80 cups at 8 yuan cover 640 yuan. The higher the fixed cost, the harder a sales drop is to absorb: two shops with the same revenue elasticity can end with opposite profit outcomes.

Over time, member loss and substitute response matter more. A price rise that drives away 20 members, each buying 30 cups a year, costs far more than the 40 yuan lost on the day. Estimate this long-run elasticity from member and repeat-purchase data, not from a single sales experiment.

Over time, member loss and substitute response matter more. A member buys 30 cups a year; at 8 yuan gross profit per cup, annual gross profit is 240 yuan. Driving away 20 members therefore costs 4,800 yuan a year, far more than the 40 yuan gained on the day. Estimate this long-run elasticity from member and repeat-purchase data, not from a single sales experiment.

## Boundary case: Do cross- and income elasticities change the pricing conclusion?

A café raises its own price from 10 to 12 yuan and sales fall from 100 to 80 cups. Using the midpoint method, own-price elasticity is about -1.22, and revenue drops from 1,000 to 960 yuan. Add a competitor: when the competitor cuts price by 5%, the café loses another 4 cups. With the same midpoint convention, cross-price elasticity is about +0.44 (teaching assumption: the café's demand falls when the substitute's price falls). If loyal members leave only one cup behind, cross elasticity falls to about 0.11; own elasticity may still exceed one, but the revenue loss from the increase is smaller.

The conclusion reverses when consumers have no substitute and the horizon is short: own elasticity may be below one, so a price increase raises revenue. The boundary is that own, cross and income elasticities are different tables. Using own elasticity to explain member churn, or cross elasticity to replace a pricing test, confuses price sensitivity with competitive diversion.

All numbers are teaching assumptions, not store data.

## Related

- Prerequisite: Supply, Demand and Equilibrium (ECO-005).
- Related: Margin and incentives (ECO-004), What economics studies (ECO-001).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Elasticity of Demand: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Elasticity of Demand — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Elasticity of Demand: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Price elasticity</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">of demand measure…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Price elasticity</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> of demand</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measures how</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">responsive</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">quantity demande…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Price elasticity…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Price elasticity</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> of demand</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measures how</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">responsive…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A café sells 100</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">cups a day at…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A café sells</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 cups a day</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">at ¥10 (Chinese</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">yuan) and 80</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">cups at ¥12…</text>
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
  <figcaption>Figure 2: Elasticity of Demand — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Elasticity of Demand: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Elasticity of Demand: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Price elasticity of demand</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">measures how responsive</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">quantity demanded is to</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">price: the percentage…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Elasticity equals slope.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Elasticity of Demand — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Elasticity of Demand: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Elasticity of Demand: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Price elasticity of</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">demand measures how…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Price elasticity of</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">demand measures how…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Elasticity equals slope.</text>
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
  <figcaption>Figure 4: Elasticity of Demand — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-eco-006-title p7-eco-006-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-eco-006-title">Revenue under a price rise and a substitute shock</title>
    <desc id="p7-eco-006-desc">10 to 12 yuan, 100 to 80 cups, plus substitute and member-buffer cases; teaching assumptions.</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">Revenue, CNY</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">Before</text>
      <rect x="180.0" y="60" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,000</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">After</text>
      <rect x="180.0" y="114" width="201.6" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="389.6" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">960</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">Substitute cut</text>
      <rect x="180.0" y="168" width="191.5" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="379.5" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">912</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">Member buffer</text>
      <rect x="180.0" y="222" width="199.1" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="387.1" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">948</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>Figure 5: revenue under a price rise and a substitute shock. Price 10 to 12 yuan, sales 100 to 80 cups; substitute and member cases are teaching assumptions, not shop data.</figcaption>
</figure>



## Exercises

1. **Concept check.** Which demand is most likely inelastic? A. One brand of bottled water; B. A city bus fare; C. A holiday cruise; D. A new phone.
2. **Calculation.** Price falls from ¥20 to ¥18 and sales rise from 50 to 60. Find the midpoint elasticity and the change in revenue.
3. **Conditions.** Why can the elasticity on one demand curve not predict sales after consumer income rises?
4. Explain the causal chain between “price elasticity of demand” and “midpoint method” with the article's framework, and name one observable indicator.
5. In "Elasticity of Demand": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Counterfactual arithmetic.** Choose one key parameter in "Elasticity of Demand", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
7. **Source check.** Return to source [1], Principles of Economics 3e, 5.1 Price Elasticity of Demand and Price Elasticity of Supply, and locate one checkable fact about "price elasticity of demand" used in "Elasticity of Demand". Record its publication date and definition; if the figure were later revised, identify which conclusion in the article would need rewriting.
8. **Source check (advanced).** In "Elasticity of Demand", which claim does registered core source [1] ("Principles of Economics 3e, 5.1 Price Elasticity of Demand and Price Elasticity of Supply") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: Supply, Demand and Equilibrium (ECO-005). Using the core concepts of "Elasticity of Demand", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Elasticity of Demand" and state one assumption or boundary.
11. **Condition check.** Condition 1 in the "when it applies" section of "Elasticity of Demand" is: Along a given demand curve. Income, substitute prices or preferences shift the curve, not move along it. Explain why it is necessary and give a counterexample or consequence when it fails.

<details>
<summary>Suggested answers</summary>

**1.** B. Commuters have few short-run alternatives, so a fare rise affects ridership little; the other three have more substitutes.

**2.** Quantity changes by 10 ÷ 55 = 18.18% and price by -2 ÷ 19 = -10.53%, so `E_d = -1.73`, elastic. Revenue moves from 20 × 50 = ¥1,000 to 18 × 60 = ¥1,080, up ¥80 (+8%).

**3.** Higher income shifts the curve rather than moving along it. Elasticity describes the price-quantity relationship; an income change needs an income elasticity or a new estimate.

**8.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 5.1 Price Elasticity of Demand and Price Elasticity of Supply" (https://openstax.org/books/principles-economics-3e/pages/5-1-price-elasticity-of-demand-and-price-elasticity-of-supply, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisite: Supply, Demand and Equilibrium (ECO-005). In light of the article's core idea: Price elasticity of demand measures how responsive quantity demanded is to price: the percentage change in quantity demanded divided by the percentage change in price, as defined in OpenSta… Also state the boundary or counterexample: Along a given demand curve.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Price elasticity of demand measures how responsive quantity demanded is to price: the percentage change in quantity demanded divided by the percentage change in price, as defined in OpenSta… Boundary or assumption: Along a given demand curve. 

**11.** Reference answer: Along a given demand curve. Income, substitute prices or preferences shift the curve, not move along it. Explain further that when this condition fails the conclusion's scope narrows or must be restated; support it with the article's boundary example or counterexample.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-006-01"></div>

<div data-photo="PH-ECO-006-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Price elasticity of demand is the percentage change in quantity demanded divided by the percentage change in price; the midpoint method uses averages, with values above 1 elastic, equal to 1 unitary and below 1 inelastic. |
| [2] OpenStax | With elastic demand a price rise is more than offset by a larger fall in quantity so total revenue falls; with inelastic demand total revenue rises. |
| [3] USDA Economic Research Service | The data product collects price and income elasticities from US academic and government research and states that it is no longer updated. |
| [4] OpenStax | Used to check the public definition or institutional background for “price elasticity of demand” and “midpoint method”; all worked numbers remain teaching assumptions. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Central government debt, total (% of GDP)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Producer Price for Barley (per tonne, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Producer Price for Barley (per tonne, current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Producer Price for Fonio (per tonne, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Producer Price for Fonio (per tonne, current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “GNI, Atlas method (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "5.1 Price Elasticity of Demand and Price Elasticity of Supply." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/5-1-price-elasticity-of-demand-and-price-elasticity-of-supply> (accessed 2026-10-30)
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "5.3 Elasticity and Pricing." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/5-3-elasticity-and-pricing> (accessed 2026-10-30)
3. USDA Economic Research Service. "Commodity and Food Elasticities." License: Public domain. <https://www.ers.usda.gov/data-products/commodity-and-food-elasticities> (accessed 2026-10-30)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Central government debt, total (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.DOD.TOTL.GD.ZS> (accessed 2026-12-19)
8. World Bank. *Producer Price for Barley (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.BLY.CD> (accessed 2026-12-19)
9. World Bank. *Producer Price for Barley (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.BLY.CN> (accessed 2026-12-19)
10. World Bank. *Producer Price for Fonio (per tonne, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.FNO.CD> (accessed 2026-12-19)
11. World Bank. *Producer Price for Fonio (per tonne, current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.CRP.FNO.CN> (accessed 2026-12-19)
12. World Bank. *GNI, Atlas method (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.ATLS.CD> (accessed 2026-12-19)
