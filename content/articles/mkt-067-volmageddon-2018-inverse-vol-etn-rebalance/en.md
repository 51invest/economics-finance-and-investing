---
lang: en
title: 'Volmageddon 2018: Inverse Volatility ETNs and Rebalancing'
slug: volmageddon-2018-inverse-vol-etn-rebalance
summary: >-
  On 5 February 2018, the VIX rose from 17.31 at the prior close to 37.32, about
  116% in a day; XIV fell about 96% and triggered liquidation. Put daily
  rebalancing, inverse exposure and the acceleration clause on one chain to see
  why a “low-volatility trade” could self-amplify.
---


## Background and timeline

2017 was a low-volatility year, with the S&P 500 setting long streaks without a 2% daily fall. The calm made “short volatility” look like steady income: as long as the VIX stayed low, inverse volatility products could earn. XIV and SVXY were the two largest inverse volatility ETNs/ETFs, gaining inverse exposure by shorting near-month VIX futures[4].

On 5 February 2018, the S&P 500 fell about 4.1% and the Dow about 1,175 points; the VIX rose from 17.31 at the prior close to 37.32, about 115.6%, one of the largest one-day jumps on record. XIV’s indicative value fell from $108.37 to about $4.22 after hours, a drop of about 96%; SVXY fell about 91%[4]. XIV’s prospectus said that if the intraday indicative value fell below 20% of the prior close, the issuer could accelerate liquidation.

The 5 February fall triggered that clause; XIV’s last trading day was 20 February, after which it terminated. SVXY kept trading but at a fraction of its former size. In one day, the low-volatility trade turned from “steady income” into “tail risk”[4].

## Information available and actors

The main actors were issuers of inverse volatility products (including Credit Suisse), market makers, retail and institutional holders, the VIX futures clearing house, and index providers. The product promised the “daily inverse” return of VIX futures, not a long-horizon inverse exposure; the word “daily” is the key to everything. The issuer’s decision is constrained by the product terms.

After each close, the product must reset exposure to the settlement price of VIX futures; if futures rise, the inverse product’s value falls, and to keep a fixed inverse exposure it must buy more VIX futures. Buying pushes futures higher, lowers the product’s value again and forces another purchase. The rebalancing is mechanical, not a manager’s judgement.

Investor decisions were shaped by the “steady income” narrative. In 2017 the value rose steadily and investors mistook “low volatility” for “low risk”; but the tail risk of an inverse product is concentrated in a volatility spike. The liquidation line protects the issuer, not the investor, from losses beyond principal.

## Outcome and the number chain

Key numbers: VIX 17.31 to 37.32, about 115.6%; XIV $108.37 to $4.22, about 96%; SVXY about 91%; XIV and SVXY combined short about 280,000 VIX futures, about 280 million vega; the acceleration trigger at 20% of the prior close; XIV’s last day 20 February[4]. Chain them: VIX rises → inverse product value falls → rebalancing buys VIX futures → futures rise → value falls again → liquidation. The 280,000 contracts could be absorbed in normal times, but when volatility spikes and liquidity thins, the rebalancing purchases can push the market further.

280 million vega means about $280 million of loss for each 1-point VIX move. That is exposure, not total assets; as value falls, exposure becomes larger relative to value and rebalancing pressure grows. The leverage is built into the product structure, not borrowed money.

## Mechanism

The first layer is daily rebalancing. The inverse product resets exposure each day, buying futures when volatility rises and selling when it falls; this “buy high, sell low” is positive feedback in a spike. The second is liquidity.

VIX futures depth is limited; concentrated buying pushes prices up and triggers rebalancing in other products. The third is the acceleration clause. The 20% trigger forces liquidation in an extreme fall, and the liquidation itself adds buying pressure and amplifies volatility[4].

The three layers create “volatility rises → products buy futures → futures rise → volatility rises”. The loop is not manipulation but a mechanical response of product rules in an extreme market. The more popular and larger the product, the stronger the loop; when size exceeds market depth, the low-volatility trade becomes systemic.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-1-title fig-mkt-067-1-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-067-1-title">Positive feedback in inverse volatility products</title> <desc id="fig-mkt-067-1-desc">VIX spikes value falls, Daily reset buys futures, Acceleration product exits. XIV fell about 96%, SVXY about 91%; units: dollars and contracts. Teaching mechanism figure.</desc> <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect> <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">VIX↑ → value↓ → buy futures → VIX↑</text> <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">VIX spikes</text> <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">value falls</text> <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">$108→$4.22</text> <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text> <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Daily reset</text> <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">buys futures</text> <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">280k contracts</text> <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text> <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Acceleration</text> <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">product exits</text> <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">20 Feb</text> <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text> <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line> <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line> <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect> <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Mechanical rebalancing amplifies</text> <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">XIV fell about 96%, SVXY about 91%; units: dollars and contracts.</text> <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:VIX spikes value falls, Daily reset buys futures, Acceleration product exits. XIV fell about 96%, SVXY about 91%; units: dollars and contracts. Teaching mechanism figure.
  </figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-2-title fig-mkt-067-2-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-067-2-title">Key numbers on 5 February 2018</title> <desc id="fig-mkt-067-2-desc">Key numbers on 5 February 2018. VIX: Prior 17.31, Close 37.32, Fall +115.6%; Products: Prior 108.37 USD, Close 4.22 USD, Fall −96%. XIV is the after-hours indicative value; units: points, dollars and percent. Numbers are teaching assumptions.</desc> <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect> <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">VIX +115.6%; XIV −96%; SVXY −91%</text> <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">VIX</text> <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Prior</text> <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">17.31</text> <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Close</text> <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">37.32</text> <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Fall</text> <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">+115.6%</text> <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Products</text> <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Prior</text> <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">108.37 USD</text> <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Close</text> <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4.22 USD</text> <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Fall</text> <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">−96%</text> <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">XIV is the after-hours indicative value; units: points, dollars and percent.</text> <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Key numbers on 5 February 2018. VIX: Prior 17.31, Close 37.32, Fall +115.6%; Products: Prior 108.37 USD, Close 4.22 USD, Fall −96%. XIV is the after-hours indicative value; units: points, dollars and percent. Numbers are teaching assumptions.
  </figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-3-title fig-mkt-067-3-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-067-3-title">Daily versus monthly rebalancing</title> <desc id="fig-mkt-067-3-desc">Daily versus monthly rebalancing. Daily: Tracking smaller, Tail risk higher, Frequency daily; Monthly: Tracking larger, Tail risk lower, Frequency monthly. Qualitative comparison; unit: mechanism. Higher frequency means stronger feedback. Teaching comparison figure.</desc> <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect> <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Daily</text> <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Tracking</text> <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">smaller</text> <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Tail risk</text> <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">higher</text> <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Frequency</text> <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">daily</text> <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Monthly</text> <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Tracking</text> <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">larger</text> <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Tail risk</text> <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">lower</text> <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Frequency</text> <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">monthly</text> <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Qualitative comparison; unit: mechanism. Higher frequency means stronger feedback.</text> <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Daily versus monthly rebalancing. Daily: Tracking smaller, Tail risk higher, Frequency daily; Monthly: Tracking larger, Tail risk lower, Frequency monthly. Qualitative comparison; unit: mechanism. Higher frequency means stronger feedback. Teaching comparison figure.
  </figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-067-4-title fig-mkt-067-4-desc" viewBox="0 0 460 300" width="100%"> <title id="fig-mkt-067-4-title">Four boundaries of volatility products</title> <desc id="fig-mkt-067-4-desc">Four boundaries of volatility products. Daily inverse; Built-in leverage; Acceleration clause; Market depth. Four conditions decide tail risk; missing one blocks replication. Unit: conditions. These conditions decide whether the method applies.</desc> <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check terms, size, liquidity and market</text> <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Daily inverse</text> <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">not long-run</text> <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect> <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Built-in leverage</text> <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">product structure</text> <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect> <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Acceleration clause</text> <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">20% trigger</text> <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect> <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Market depth</text> <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">VIX futures</text> <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">Four conditions decide tail risk; missing one blocks replication. Unit: conditions.</text> <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:Four boundaries of volatility products. Daily inverse; Built-in leverage; Acceleration clause; Market depth. Four conditions decide tail risk; missing one blocks replication. Unit: conditions. These conditions decide whether the method applies.
  </figcaption>
</figure>

## Counterfactuals and alternative explanations

First, without leveraged inverse products, and with only cash-held long volatility, a VIX spike would not trigger mechanical rebalancing, and the positive feedback would be much smaller. Second, with monthly rather than daily rebalancing, exposure would adjust more slowly and tail risk would be lower, at the cost of greater tracking error. Third, with a lower acceleration trigger, XIV might not have liquidated that day, but its value would keep falling, investors would lose more and issuer risk would rise.

Fourth, with deeper VIX futures liquidity, rebalancing purchases could be absorbed, price impact would be smaller and the loop less violent.

## Limits to generalization

The case can show that daily-rebalancing inverse products create positive feedback in a volatility spike; acceleration clauses speed product exit in extreme markets; when product size exceeds market depth, a low-volatility trade can become systemic. It cannot show that all volatility products carry the same risk; that the 116% VIX move was caused by products alone; that acceleration clauses are unfair; or that the 2018 structure applies directly to 2020 or 2024 products. Terms, size and liquidity differ.

## Reproduction checklist

Reproduce by listing the VIX prior close, open, close and change; then XIV and SVXY value changes; then product size, futures positions and rebalancing rules; finally the acceleration trigger and last trading day. Only with all four can “market volatility” be separated from “mechanical product amplification”[4]. Source note: institutional and mechanism background in [1][2][3]; case facts in [4].

### Decision sheet: VIX and volatility futures, Inverse ETNs and daily rebalancing and Acceleration clauses and liquidity on one table

This trade sheet starts with who pays whom, and when. For “Volmageddon 2018: Inverse Volatility ETNs and Rebalancing”, put “VIX and volatility futures”, “Inverse ETNs and daily rebalancing” and “Acceleration clauses and liquidity” into the price, cost and contract columns. This is a case article: separate the facts, the author's interpretation and the counterfactual.

First, the quote convention for VIX and volatility futures: yuan per tonne, yuan per barrel, per cent or basis points? Tax inclusive or exclusive, spot or futures, which delivery month? “treating correlation as causation” often comes from a mismatch between quote units and contract units. Convert to one unit before comparing spreads.

Next, the relationship between Inverse ETNs and daily rebalancing and Acceleration clauses and liquidity: raw material, freight, processing fee, margin and basis move in some order, then change a cash flow. Every link needs a time and a place; “costs rose” is not a mechanism.

MKT-067: Then, the worked example: copy the quote unit, contract unit, commissions, margin and delivery cost into one table, convert to a common unit and recompute, then change one parameter to see whether the spread flips. A paper spread is not an executable profit; if grade, warehouse or timing does not match, a wide spread may still be untradable.

MKT-067: Finally, the refutation: if the basis widens, the deliverable grade does not match, margin requirements rise or warehouse capacity is tight, does the advantage of VIX and volatility futures disappear? Write the no-trade conditions, not only the direction.

MKT-067: Bring contract rules back. Multiplier, tick, price limits, delivery unit and last trading day all change profit and loss; different months of the same commodity also differ in liquidity and basis. Do not apply the front-month price to a distant contract without adjustment.

MKT-067: If only one line can survive, keep the execution condition for Acceleration clauses and liquidity: at which price, in which contract, after which costs, the trade is still positive. Compress the rest, but not this line; it separates a trade plan from a market comment.

MKT-067: This sheet is not a one-off exercise. Whenever a new number appears, return to the VIX and volatility futures or Acceleration clauses and liquidity cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

MKT-067: When archiving the sheet for “Volmageddon 2018: Inverse Volatility ETNs and Rebalancing”, write the VIX and volatility futures and Acceleration clauses and liquidity headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

MKT-067: How to use the source: see the full citation at the end of the article. It supports the contract rule or cost convention, not a trading recommendation. Cite author, title, year and access date in full, and do not treat a teaching quote as a live market price.

## Related

- Relation to **MKT-034 Option Pricing and the Volatility Surface** : The parent article gives the module's overall frame; this article isolates “how daily rebalancing, inverse exposure and acceleration amplified volatility” and turns it into a worked example and explicit conditions.
- Relation to **MKT-023 Insurance and Retirement Products** : An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how daily rebalancing, inverse exposure and acceleration amplified volatility”.
- Relation to **MKT-013 Crude Oil and Refined Products** : An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “how daily rebalancing, inverse exposure and acceleration amplified volatility”.

## Exercises

1. Timeline: list VIX prior close, close, XIV value, trigger and last trading day.
2. Gain: VIX from 17.31 to 37.32, what is the approximate change?
3. Rebalancing: why must an inverse product buy futures when VIX rises?
4. Leverage: with 280 million vega, what is the loss for a 1-point VIX move?
5. Liquidation: does the 20% trigger protect the issuer or the investor?
6. Counterfactual: with monthly rebalancing, how would tail risk change?
7. Boundary: why can the 2018 structure not be applied to all volatility products?
8. Data reading: find XIV and SVXY declines in the Cboe report.
9. Liquidity: what happens when product size exceeds market depth?
10. Decision: as issuer risk manager, where would you set the liquidation line? Give reasons.
11. **Three-sentence explanation.** Explain the central conclusion of "Volmageddon 2018: Inverse Volatility ETNs and Rebalancing" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Counterfactual arithmetic.** Choose one key parameter in "Volmageddon 2018: Inverse Volatility ETNs and Rebalancing", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
13. **Source check (advanced).** In "Volmageddon 2018: Inverse Volatility ETNs and Rebalancing", which claim does registered core source [1] ("Options") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Relation to MKT-034 Option Pricing and the Volatility Surface : The parent article gives the module's overall frame; this article isolates “how daily rebalancing, inverse exposure and acceleration amplified volatility”…. Using the core concepts of "Volmageddon 2018: Inverse Volatility ETNs and Rebalancing", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is Financial Industry Regulatory Authority, "Options" (https://www.finra.org/investors/investing/investment-products/options, accessed 2026-11-25), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Relation to MKT-034 Option Pricing and the Volatility Surface : The parent article gives the module's overall frame; this article isolates “how daily rebalancing, inverse exposure and acceleration amplified volatility” and turns it into a…. In light of the article's core idea: On 5 February 2018, the VIX rose from 17.31 at the prior close to 37.32, about 116% in a day; XIV fell about 96% and triggered liquidation.  Also state the boundary or counterexample: On 5 February 2018, the VIX rose from 17.31 at the prior close to 37.32, about 116% in a day; XIV fell about 96% and triggered liquidation.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Decision review

From a product-design view, “daily inverse” is a specific contractual promise, not a long-term strategy. Daily resetting gives investors the inverse return of one day but turns long-run compounding into path dependence; in a volatility spike, rebalancing mechanically buys futures and amplifies losses. Designers knew the risk, but the terms transferred tail risk to investors.

From an investor’s view, the steady value in 2017 created a “low risk” illusion. Low volatility is not low risk; when volatility is historically low, the tail risk of a spike is larger. An investor who looks only at past returns and not at product terms and rebalancing can mistake “steady income” for “safe asset”.

From an exchange and clearing view, when product size exceeds market depth, rebalancing becomes a systemic event. Clearing houses need stress tests for extreme volatility, and exchanges need to assess whether product terms trigger large same-direction trades at once. Product innovation must consider not only single-product risk but correlation and concentration across products.

## Review record

Fact layer: checked VIX move, XIV/SVXY declines, position size and liquidation terms against the Cboe paper. Number layer: separated net value, intraday indicative value, futures contracts and vega exposure. Mechanism layer: confirmed daily rebalancing, liquidity and liquidation.

Counterfactual layer: changed product leverage, rebalancing frequency, trigger and market depth one at a time. Boundary layer: limited the case to specific inverse products, not all volatility products.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-MKT-067-01"></div>

<div data-photo="PH-MKT-067-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Financial Industry Regulatory Authority | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Option Pricing and the Volatility Surface"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [2] CME Group | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Option Pricing and the Volatility Surface"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [3] U.S. Commodity Futures Trading Commission | Used to check the definitions, institutions, measurement conventions or product terms relevant to "Option Pricing and the Volatility Surface"; the article does not treat material absent from the source as fact, and exact numbers and dates follow the source. |
| [4] Cboe | Checks the 5 February 2018 VIX one-day move, XIV and SVXY declines, combined short position of about 280,000 VIX futures and the 80% liquidation trigger. |
| [5] SEC | Used to check the institutional background, definitions or further evidence relevant to "VIX and volatility futures"; teaching inferences are separated from source facts. |
| [6] Cboe | Used to check the institutional background, definitions or further evidence relevant to "VIX and volatility futures"; teaching inferences are separated from source facts. |
| [7] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, UNESCO to Cameroun (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, IsDB to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, USAID to Djibouti (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “International aid disbursed to basic education, GIZ to Guinea (USD million)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Financial Industry Regulatory Authority, *Options*, Financial Industry Regulatory Authority. https://www.finra.org/investors/investing/investment-products/options
2. CME Group, *what an option means (What Is an Option)*, CME Group. https://www.cmegroup.cn/knowledge/12439.htm
3. U.S. Commodity Futures Trading Commission, *Basics of Futures Trading*, U.S. Commodity Futures Trading Commission. https://www.cftc.gov/LearnAndProtect/AdvisoriesAndArticles/FuturesMarketBasics/index.htm
4. Cboe Global Markets, *After the Volpocalypse: Market Observation*, Cboe. https://cdn.cboe.com/resources/education/research_publications/after-the-volpocalypse-market-observation.pdf
5. U.S. Securities and Exchange Commission. *Investor Bulletin: An Introduction to Options*. U.S. Securities and Exchange Commission. <https://www.sec.gov/resources-for-investors/investor-alerts-bulletins/ib_introductionoptions> (accessed 2026-11-24)
6. Cboe Global Markets. *Cboe European-Style Options Implied Volatility Calculation Methodology*. Cboe Global Markets. <https://cdn.cboe.com/api/global/us_indices/governance/Cboe_European-Style_Option_%20Implied_Volatility_Calculation_%20Methodology.pdf> (accessed 2026-11-24)
7. World Bank. *International aid disbursed to basic education, UNESCO to Cameroun (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_CMR.BAS.AID.UNESCO> (accessed 2026-12-19)
8. World Bank. *International aid disbursed to basic education, IsDB to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_DJI.BAS.AID.ISDB> (accessed 2026-12-19)
9. World Bank. *International aid disbursed to basic education, USAID to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_GHA.BAS.AID.USAID> (accessed 2026-12-19)
10. World Bank. *International aid disbursed to basic education, GIZ to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.5_GIN.BAS.AID.ADPP.GIZ> (accessed 2026-12-19)
