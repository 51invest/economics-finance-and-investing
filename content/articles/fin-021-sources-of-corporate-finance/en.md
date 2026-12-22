---
lang: en
title: Sources of Corporate Finance
slug: sources-of-corporate-finance
summary: >-
  Companies fund assets with internal retained earnings or external debt and
  equity; the sources differ in claims, cost, control and maturity, and the
  choice should fit the target capital structure.
---

## Definition

Sources of corporate finance are all the channels through which a company obtains money to pay for its assets. They divide into internal financing (retained earnings) and external financing (debt, common stock, preferred stock, convertible debt and similar instruments). The right-hand side of the balance sheet is the list of sources: assets = liabilities + equity.[1]

## Intuition

Every equipment purchase forces the question "where does the money come from?" The easiest answer is to keep some profit. If that is not enough, the company borrows or issues shares. Retained earnings require no negotiation, but shareholders give up a dividend; debt requires scheduled interest; new shares hand over part of the ownership. Each source carries a different price, risk and control consequence.

## Formal expression

Let ΔA be new investment, RE the retained earnings available, ΔD new debt and ΔE newly issued equity:

<div class="formula" role="math" aria-label="new assets equal new debt plus retained earnings plus newly issued equity">ΔA = ΔD + RE + ΔE</div>

If the company keeps a target debt weight wD, then ΔD = wD × ΔA. The equity requirement is (1 - wD) × ΔA; whatever remains after RE must be raised by issuing shares. This is the symbolic form of what that page works through numerically, verbatim: "If the company has a capital structure of 25% debt and 75% equity and wants to maintain that capital structure, it must increase its debt by $250,000 to balance the increase in equity." [2], together with the balancing requirement, verbatim: "Also, note that the weights for debt, preferred stock, and common stock in the capital structure sum to 100%. The company must finance 100% of its assets." [2]. The formula itself is our restatement of that example.

## Conditions and limits

1. Retained earnings are not free money: shareholders require a return on them, and that opportunity cost belongs in the cost of equity.[2]
2. Debt carries fixed interest and a prior claim; weak cash flow raises default risk.
3. New shares dilute existing owners and can involve issuance costs.[2]
4. Internal funds are limited by net income and payout policy; a loss-making company cannot rely on retained earnings.
5. External channels depend on firm size, disclosure and market access. Not every company can make a public offering; exempt offerings (such as Regulation D, Regulation A and crowdfunding) and registered public offerings are different routes.[3]
6. The choice also changes control, maturity and tax treatment, so the nominal interest rate alone is a poor guide.

## Worked example

A hypothetical company (not a real business) plans 500 million yuan of new investment with a 40% target debt weight.

| Item | Value (millions of yuan) |
| --- | ---: |
| New investment ΔA | 500 |
| Target debt weight wD | 40% |
| New debt ΔD | 200 |
| Equity requirement | 300 |
| Retained earnings available RE | 180 |
| New equity to issue ΔE | 120 |

ΔD = 40% × 500 = 200; equity requirement = 60% × 500 = 300; 300 - 180 = 120. The three pieces sum to 200 + 180 + 120 = 500, so the debt weight stays at 40%. If all of the new financing were debt, the debt weight of the increment would be 100%, moving the company away from its target.

<figure>
  <svg role="img" aria-labelledby="fig-fund-title fig-fund-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-fund-title">Three funding sources for one increment of investment</title>
    <desc id="fig-fund-desc">Four zero-based bars at 0.28 pixels per million: new investment 500 (140 pixels), new debt 200 (56), retained earnings used 180 (50.4) and new shares issued 120 (33.6). The last three add up to the first.</desc>
    <line x1="60" y1="180" x2="400" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="40" width="52" height="140" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="160" y="124" width="52" height="56" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="240" y="129.6" width="52" height="50.4" fill="var(--gold)" opacity="0.8"></rect>
    <rect x="320" y="146.4" width="52" height="33.6" fill="var(--accent)" opacity="0.65"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Million yuan (zero baseline, 0.28 px per million yuan)</text>
      <text x="86" y="36">500</text>
      <text x="166" y="120">200</text>
      <text x="246" y="126">180</text>
      <text x="326" y="142">120</text>
      <text x="70" y="200">investment</text>
      <text x="152" y="200">new debt</text>
      <text x="232" y="200">retained</text>
      <text x="316" y="200">new shares</text>
      <text x="60" y="212" font-size="10">200 + 180 + 120 = 500; debt weight 40% gives 500 × 40% = 200</text>
    </g>
  </svg>
  <figcaption>Figure 1: funding sources for one increment of investment (millions of yuan; teaching assumptions): new investment of 500, debt of 200 at the 40% target weight, an equity need of 300 met first from 180 of retained earnings and only then by issuing 120 of new shares. Bars start at zero at 0.28 pixels per million and the three sources sum exactly to the investment.</figcaption>
</figure>

## Common mistakes

**Retained earnings are free.** They are not. The money could have been paid out as dividends, so shareholders give up current cash and must be compensated.[2]

**Equity has no cost because it never has to be repaid.** Equity holders hold the residual claim and normally demand a higher return than lenders - the page states the ordering verbatim: "Preferred shareholders will require a higher rate of return than debt holders, 9.17%, because they are later in the order of claimants. Common shareholders are the residual claimants, standing at the end of the line to receive payment." and "Thus, common shareholders have the greatest amount of risk and require the highest rate of return." [2]. (The 9.17% inside that quotation is the preferred-stock figure from the page's own worked example, not a number used in this article.)

**Sources and capital structure are the same decision.** The source is the instrument used; capital structure is the debt-and-equity mix that results, covered in FIN-022.

### Decision sheet: sources of corporate finance, internal financing and retained earnings and debt and equity financing on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “sources of corporate finance” and “internal financing and retained earnings” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is sources of corporate finance: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “Retained earnings are free.” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from internal financing and retained earnings to debt and equity financing: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-021: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-021: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-021: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-021: If only one line can survive, keep the date and amount of the debt and equity financing cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-021: This sheet is not a one-off exercise. Whenever a new number appears, return to the sources of corporate finance or debt and equity financing cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-021: When archiving the sheet for “Sources of Corporate Finance”, write the sources of corporate finance and debt and equity financing headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-021: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: A 40% target debt weight can still be funded mostly from retained earnings

A company plans 500 million of new investment with a 40% target debt weight, requiring 200 of debt and 300 of equity. Retained earnings provide 180, so 120 of new equity is needed; the three sources sum to 500. If retained earnings are 300, the firm uses 200 debt, 300 retained earnings and no new equity, while the debt weight stays at 40%. If the target falls to 20%, it needs 100 debt and 400 equity; after 180 of retained earnings, it still needs 220 of new equity, increasing dilution. If it actually borrows 300, uses 180 retained and issues 20, the new financing is 60% debt and drifts from the target.

The conclusion reverses when issuance costs or control matter more than the weight: with a 5% equity issuance cost and family owners unwilling to dilute, the firm may temporarily borrow more and accept the deviation. The boundary is that financing choice jointly optimises claims, cost, maturity and control. Looking only at the debt weight mistakes a source mix for a capital-structure target.

All numbers are teaching assumptions, not a financing plan.

The financing sequence is also shaped by information and signalling. An equity issue may be read as a sign that shares are overvalued, while debt may signal management confidence; the same money sends different messages depending on source. Choosing a instrument requires weighing issuance cost, dilution, covenants and market reaction together.

## Related

Prerequisite: The accounting equation (FIN-017). Follow-ups: Capital structure (FIN-022), Dividends and buybacks (FIN-023) and The cash-flow statement (FIN-019). See also: The Income Statement (FIN-018).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Corporate financing is not a matter of choosing whichever source looks cheapest; cash flow, asset form and control rights set the order. Retained earnings are cheapest because they avoid issuance costs and new disclosure; debt brings a tax shield but adds fixed claims and financial distress cost; equity dilutes control but absorbs losses. Asset-light firms with stable cash flow lean on internal funds and debt; asset-heavy firms with uncertain growth rely more on equity. Judge capital structure by collateral, cash-flow predictability and the urgency of growth options, not tax rates alone. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Sources of Corporate Finance: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Sources of Corporate Finance — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sources of Corporate Finance: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Companies fund</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">assets with…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Companies fund</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets with</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">internal retaine</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">d earnings or</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">external debt…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sources of…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Sources of</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">corporate</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">finance are all</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the channels…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real business)</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">plans 500</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">million yuan of…</text>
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
  <figcaption>Figure 2: Sources of Corporate Finance — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Sources of Corporate Finance: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sources of Corporate Finance: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Retained earnings are not</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">free money: shareholders</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">require a return on them,</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and that opportunity cost…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Retained earnings are free.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Sources of Corporate Finance — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Sources of Corporate Finance: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Sources of Corporate Finance: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Companies fund</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assets with internal…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Retained earnings</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">are not free money…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Retained earnings are free.</text>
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
  <figcaption>Figure 4: Sources of Corporate Finance — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-021-stocks-traded-5-en-t wbf-fin-021-stocks-traded-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-021-stocks-traded-5-en-t">Stocks traded, total value (% of GDP): five countries (2000–2025)</title>
<desc id="wbf-fin-021-stocks-traded-5-en-d">World Bank total value of domestic shares traded as a share of GDP; complete annual observations for five countries from 2000 to 2025 (26 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,194.0 57.2,207.1 72.4,212.6 87.6,212.4 102.8,211.1 118.0,215.3 133.2,203.6 148.4,139.7 163.6,183.4 178.8,151.2 194.0,159.6 209.2,181.8 224.4,195.7 239.6,185.6 254.8,169.8 270.0,56.7 285.2,147.0 300.4,157.7 315.6,179.2 330.8,163.5 346.0,122.7 361.2,117.4 376.4,138.6 391.6,145.4 406.8,134.4 422.0,78.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,84.5 57.2,129.0 72.4,148.8 87.6,156.4 102.8,148.6 118.0,128.8 133.2,117.5 148.4,81.8 163.6,70.4 178.8,110.1 194.0,108.9 209.2,97.6 224.4,128.2 239.6,129.2 254.8,117.5 270.0,115.2 285.2,116.4 300.4,126.4 315.6,109.8 330.8,142.7 346.0,131.5 361.2,130.9 376.4,142.1 391.6,159.3 406.8,153.9 422.0,137.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,199.9 57.2,205.1 72.4,203.9 87.6,199.1 102.8,189.9 118.0,180.9 133.2,166.8 148.4,155.3 163.6,165.9 178.8,188.7 194.0,188.3 209.2,190.6 224.4,198.1 239.6,168.2 254.8,176.9 270.0,164.6 285.2,174.5 300.4,168.6 315.6,164.9 330.8,176.9 346.0,165.0 361.2,165.4 376.4,160.4 391.6,153.9 406.8,139.1 422.0,133.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,179.0 57.2,191.8 72.4,203.6 87.6,204.2 102.8,203.6 118.0,202.1 133.2,192.8 148.4,178.7 163.6,170.8 178.8,198.8 194.0,202.8 209.2,203.7 224.4,206.8 239.6,206.9 254.8,208.1 270.0,203.3 285.2,208.3 300.4,203.7 315.6,204.3 330.8,207.0 346.0,201.3 361.2,206.8 376.4,208.8 391.6,212.6 406.8,214.1 422.0,209.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,171.0 57.2,199.0 72.4,205.1 87.6,201.2 102.8,198.0 118.0,195.8 133.2,191.0 148.4,180.5 163.6,182.0 178.8,186.0 194.0,193.1 209.2,204.0 224.4,206.7 239.6,208.7 254.8,205.5 270.0,205.2 285.2,206.6 300.4,201.7 315.6,201.1 330.8,203.0 346.0,190.5 361.2,188.7 376.4,198.6 391.6,196.9 406.8,180.8 422.0,188.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">375.1 % of GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-9.6 % of GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Stocks traded, total value (% of GDP): five countries (2000–2025). Unit: % of GDP; sample: 5 countries, complete annual series from 2000 to 2025, 26 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (CM.MKT.TRAD.GD.ZS), see source [12]; reproducible data table: docs/data-verification/wb-fin-021-stocks-traded.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** A company buys equipment with undistributed profit. Is this internal or external financing?
2. **Calculation.** New investment is 300 million yuan, the target debt weight is 30%, and retained earnings available are 150 million yuan. How much new equity must be issued?
3. **Conditions.** Why is it hard for a loss-making start-up to expand using retained earnings?
4. Explain the causal chain between “sources of corporate finance” and “internal financing and retained earnings” with the article's framework, and name one observable indicator.
5. In "Sources of Corporate Finance": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Three-sentence explanation.** Explain the central conclusion of "Sources of Corporate Finance" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
7. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Sources of Corporate Finance". Explain what evidence each type of claim would need to stand.
8. **Source check (advanced).** In "Sources of Corporate Finance", which claim does registered core source [1] ("Principles of Finance 2e, 17.1 The Concept of Capital Structure") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: The accounting equation (FIN-017). Follow-ups: Capital structure (FIN-022), Dividends and buybacks (FIN-023) and The cash-flow statement (FIN-019). See also: The Income Statement (FIN-018). Using the core concepts of "Sources of Corporate Finance", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Sources of Corporate Finance" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Sources of Corporate Finance": Three funding sources for one increment of investment. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** Internal financing. The funds come from retained earnings, with no new debt or shares.

**2.** New debt = 30% × 300 = 90; equity requirement = 210; new equity = 210 - 150 = 60.

**3.** Retained earnings come from net income, and a company with continuing losses has none to retain. It must use external debt or equity, and outside investors will usually demand a higher return or stricter terms.

**8.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 17.1 The Concept of Capital Structure" (https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisite: The accounting equation (FIN-017). Follow-ups: Capital structure (FIN-022), Dividends and buybacks (FIN-023) and The cash-flow statement (FIN-019). See also: The Income Statement (FIN-018). In light of the article's core idea: Sources of corporate finance are all the channels through which a company obtains money to pay for its assets.  Also state the boundary or counterexample: Retained earnings are free.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Sources of corporate finance are all the channels through which a company obtains money to pay for its assets.  Boundary or assumption: Retained earnings are free. 

**11.** Reference answer — Figure 1, "Three funding sources for one increment of investment". Caption: Figure 1: funding sources for one increment of investment (millions of yuan; teaching assumptions): new investment of 500, debt of 200 at the 40% target weight, an equity need of 300 met first from 180 of retained earnings and only then by issuing 120 of new shares. Bars start at zero at 0.28 pixels per million and the three sources sum exactly to the investment.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-021-01"></div>

<div data-photo="PH-FIN-021-02"></div>

<div data-photo="PH-FIN-021-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Corporate financing has two broad types, debt and equity; the right-hand side of the balance sheet lists the sources, assets equal liabilities plus equity, and investors face an opportunity cost. |
| [2] OpenStax | A company can obtain equity capital through retained earnings or new share issues; retained earnings are not costless; preferred stock, convertible debt and flotation costs are among other sources and costs. Re-read 2026-11-03 (curl 200) with four verbatim sentences: the matching debt increase when a structure is maintained (If the company has a capital structure of 25% debt and 75% equity and wants to maintain that capital structure, it must increase its debt by $250,000 to balance the increase in equity.), the weights must add to 100% (Also, note that the weights for debt, preferred stock, and common stock in the capital structure sum to 100%. The company must finance 100% of its assets.), the order of claims (Preferred shareholders will require a higher rate of return than debt holders, 9.17%, because they are later in the order of claimants. Common shareholders are the residual claimants, standing at the end of the line to receive payment.), and the residual-claimant conclusion (Thus, common shareholders have the greatest amount of risk and require the highest rate of return.). The body's ΔD = wD × ΔA formula and the "equity demands a higher return than debt" point are now carried by this page, with the formula itself labelled our symbolic restatement of the page's numerical example. |
| [3] U.S. Securities and Exchange Commission | External equity financing includes exempt offerings such as Regulation D, Regulation A and crowdfunding, as well as registered public offerings. |
| [4] OpenStax | Used to check the public definition or institutional background for “sources of corporate finance” and “internal financing and retained earnings”; all worked numbers remain teaching assumptions. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “External debt stocks (% of GNI)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Short-term debt (% of total reserves)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Short-term debt (% of exports of goods, services and primary income)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Net flows on external debt, private nonguaranteed (PNG) (NFL, current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Electricity production from coal sources (% of total)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show long-run equity-market trading activity; turnover includes secondary trading and is not the new capital raised by firms through share issuance. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.1 The Concept of Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure> (accessed 2026-11-03)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.6 Alternative Sources of Funds.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-6-alternative-sources-of-funds> (accessed 2026-11-03)
3. U.S. Securities and Exchange Commission. “Small Business Capital Raising.” <https://www.sec.gov/education/capitalraising> (accessed 2026-11-22)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)

6. U.S. Securities and Exchange Commission. “Investor.gov: investor education.” <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *External debt stocks (% of GNI) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DECT.GN.ZS> (accessed 2026-12-19)
8. World Bank. *Short-term debt (% of total reserves) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DSTC.IR.ZS> (accessed 2026-12-19)
9. World Bank. *Short-term debt (% of exports of goods, services and primary income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DSTC.XP.ZS> (accessed 2026-12-19)
10. World Bank. *Net flows on external debt, private nonguaranteed (PNG) (NFL, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.DPNG.CD> (accessed 2026-12-19)
11. World Bank. *Electricity production from coal sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.COAL.ZS> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator CM.MKT.TRAD.GD.ZS: Stocks traded, total value (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.TRAD.GD.ZS> (accessed 2026-12-21)
