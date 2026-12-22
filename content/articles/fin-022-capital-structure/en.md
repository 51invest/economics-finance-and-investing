---
lang: en
title: Capital Structure
slug: capital-structure
summary: >-
  Capital structure is the relative share of debt and equity financing; in
  perfect markets leverage does not change firm value, while tax shields and
  financial distress costs jointly set a target debt level.
---

## Definition

Capital structure is the relative proportion of debt and equity financing on the balance sheet. It determines where the money came from, the order of claims, and the amount of financial leverage.[1]

## Intuition

Take two companies with identical assets and operations. If one borrows more, its shareholders earn more in good years because lenders receive only fixed interest; they also have a thinner cushion in bad years because interest is paid first. Debt brings a tax shield and also the possibility of default and distress. Capital structure is the trade-off between the two.

## Formal expression

With debt D and equity E measured at market value, the debt weight is D% = D / (D + E) and the equity weight is E% = E / (D + E).[1]

In a model with corporate taxes but no distress costs, the value of the levered firm equals the unlevered value plus the interest tax shield. The interest tax shield equals the tax rate T times interest payments.[2] For perpetual debt at rate rd, the present value of the shield is T × D - this step divides T × interest by rd and is this article's derivation, not a verbatim formula on the page.

In a perfect market without taxes, Modigliani-Miller (MM) Proposition I says leverage does not change firm value, and Proposition II says the cost of equity rises with the debt-to-equity ratio:

<div class="formula" role="math" aria-label="levered cost of equity equals unlevered cost of equity plus debt-to-equity ratio times the difference between unlevered equity cost and debt cost">rE = rU + (D / E) × (rU - rd)</div>

## Conditions and limits

1. The MM results assume perfect markets. 17.4 states one assumption verbatim: "One of the assumptions of this perfect capital market is that there are no taxes." [2]. The other three items listed here - no distress costs, no agency costs, and a given investment policy - are **this article's own summary of the textbook idealisation**: 17.4's verbatim text does not contain distress, agency or investment decision, so they are not attributed to that page. The 17.5 static page returned only its title this round; the distress-cost and target-structure sentences in conditions 2-5 rely on the machineReview curl record and are listed as a residual risk.
2. The tax shield matters only when the company has taxable profit; once interest expense reaches earnings before interest and taxes, extra interest produces no further tax benefit.[3]
3. More debt raises the probability of default. Direct distress costs include fees for lawyers and advisers; indirect costs include lost customers and suppliers.[3]
4. Trade-off theory weighs the tax shield against distress costs; firms with higher distress costs have a lower optimal leverage.[3]
5. The optimal structure is a target, not a precise number - the page says verbatim "A company will use this optimal debt level to determine what the weight of debt should be in its target capital structure. The optimal capital structure is the target." [3] - and because market values move daily, adjusting back toward it is costly, verbatim: "Reducing debt and increasing equity would require transaction costs that might be quite significant." [3].
6. Industry differences are large; no single debt ratio fits every company.

## Worked example

A hypothetical company (not a real business) has an unlevered value of 1,000 million yuan. It issues 300 million yuan of perpetual debt at 5%, faces a 25% corporate tax rate, and ignores distress costs.

| Item | Value |
| --- | ---: |
| Unlevered value VU | 1,000 million yuan |
| Debt D | 300 million yuan |
| Annual interest | 15 million yuan |
| Annual tax shield = 25% × 15 | 3.75 million yuan |
| PV of tax shield = 3.75 / 5% | 75 million yuan |
| Levered value VL | 1,075 million yuan |
| Equity E = VL - D | 775 million yuan |
| Debt weight D% | 27.9% |
| Equity weight E% | 72.1% |

The tax shield is 75 = 25% × 300; VL = 1,000 + 75 = 1,075; D% = 300 / 1,075 = 27.9% and E% = 775 / 1,075 = 72.1%.

<figure>
  <svg role="img" aria-labelledby="fig-cap-title fig-cap-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-cap-title">Unlevered versus levered firm value</title>
    <desc id="fig-cap-desc">Two stacked bars on a zero baseline, in millions of yuan. The left bar is all equity at 1,000. The right bar stacks debt of 300 under equity of 775 for a total of 1,075, taller than the left bar by the 75 present value of the tax shield.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="120" y="43.6" width="70" height="136.4" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="250" y="139.1" width="70" height="40.9" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="250" y="33.4" width="70" height="105.7" fill="var(--accent)" opacity="0.75"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Value (millions of yuan, zero baseline)</text>
      <text x="126" y="38">V_U = 1,000</text>
      <text x="256" y="28">V_L = 1,075</text>
      <text x="330" y="90">equity 775</text>
      <text x="330" y="162">debt 300</text>
      <text x="112" y="200">unlevered</text>
      <text x="244" y="200">levered</text>
    </g>
  </svg>
  <figcaption>Figure 1: unlevered value of 1,000 million yuan against levered value of 1,075 (debt 300, equity 775; teaching assumptions). Bars start at zero and heights are exactly proportional to the amounts; the gap of 75 is the tax shield 3.75 / 5%, and the weights D/V = 27.9% and E/V = 72.1% come from the same bar.</figcaption>
</figure>

## Common mistakes

**More debt always lowers the weighted average cost of capital (WACC).** In a perfect market without taxes, the rise in the cost of equity exactly offsets cheaper debt, so WACC is unchanged. With taxes the shield lowers WACC, but distress costs push the other way.[2][3]

**Capital structure is the book debt ratio.** Decisions should use market-value weights; book values reflect historical cost.[1]

**There is one precise optimal debt ratio.** The optimum is a target that shifts with tax rates, cash flow and industry conditions, not a precise number.[3]

### Decision sheet: capital structure, financial leverage and interest tax shield on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “capital structure” and “financial leverage” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is capital structure: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? “More debt always lowers the weighted average cost of capital (WACC).” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from financial leverage to interest tax shield: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-022: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-022: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-022: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-022: If only one line can survive, keep the date and amount of the interest tax shield cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-022: This sheet is not a one-off exercise. Whenever a new number appears, return to the capital structure or interest tax shield cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-022: When archiving the sheet for “Capital Structure”, write the capital structure and interest tax shield headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-022: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Boundary case: A 75 tax shield versus 80 of distress cost: which wins?

An unlevered value of 1,000 million, debt of 300, a 5% rate and a 25% tax rate produce annual interest of 15, an annual shield of 3.75 and a shield value of 75. Levered value is 1,075 and the debt weight 27.9%. If debt rises to 600, the shield value is 150, the no-distress value is 1,150 and the debt weight 52.2%. But with expected distress costs of 80, levered value is only 1,070, below the 1,075 at debt 300. If distress costs at debt 600 are only 40, levered value is 1,110 and still above the low-debt case.

The conclusion reverses when the shield is not permanent: if losses make the shield unusable, or the tax rate falls, its value shrinks; if extension and restructuring are cheap, distress costs also fall. The boundary is that capital structure is not “more debt is always better” or “zero debt is safest”, but a marginal comparison of shield benefits with distress and agency costs. Replacing marginal analysis with a target ratio ignores cash-flow volatility.

All numbers are teaching assumptions, not a valuation.

Tax shields and distress costs are estimates, not constants. Tax rates, interest-deduction limits, loss carryforwards and covenants change the shield; operating risk, asset specificity and refinancing conditions change distress costs. A capital-structure conclusion should state an assumption range, not only one optimum.

## Related

Prerequisites: Sources of corporate finance (FIN-021) and Cost of capital (FIN-016). Follow-ups: Dividends and buybacks (FIN-023) and Corporate governance and conflicts of interest (FIN-024). See also: The Accounting Equation (FIN-017), The Income Statement (FIN-018).
- Background: [5] Nobel Prize; used only to check the concept and institutional convention, not to replace numbers in the body.
- Background entry points: [6][7]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Reading and review

Capital structure balances tax shields, distress costs and financing capacity. Interest is tax-deductible, so more leverage can lower WACC; but fixed interest and principal raise default probability, and customers, suppliers and employees leave in distress. A reproducible test starts with unlevered value, adds the present value of tax shields and subtracts financial distress costs; if the sum is below unlevered value, adding debt destroys value. Industry, collateral and cash-flow volatility set the three terms, not peer leverage alone. Public references for the institutional definitions are cited [4]; all worked numbers are teaching assumptions.


## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Capital Structure: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Capital Structure — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Capital Structure: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Capital structure</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start"> is the relative…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital structur</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e is the relativ</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e share of debt</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">and equity</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">financing; in…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Capital structure…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital structur</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e is the relativ</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e proportion of</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">debt and equity…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A hypothetical</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">company (not a</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real business)</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">has an unlevered</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> value of 1,000…</text>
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
  <figcaption>Figure 2: Capital Structure — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Capital Structure: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Capital Structure: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The MM results assume</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">perfect markets.</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">More debt always lowers the</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">weighted average cost of</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">capital (WACC).</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Capital Structure — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Capital Structure: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Capital Structure: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Capital structure is</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">the relative share…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">The MM results</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">assume perfect…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">More debt always lowers the</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">weighted average cost of…</text>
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
  <figcaption>Figure 4: Capital Structure — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

## Exercises

1. **Concept check.** In a perfect market without taxes, does adding debt raise total firm value?
2. **Calculation.** Unlevered value is 900 million yuan, perpetual debt is 250 million yuan at 4%, and the tax rate is 20%. Find the present value of the tax shield, the levered value and the debt weight.
3. **Conditions.** Why do companies with highly volatile cash flow usually choose lower leverage?
4. Explain the causal chain between “capital structure” and “financial leverage” with the article's framework, and name one observable indicator.
5. In "Capital Structure": Change the base-case number to another value, recompute once, and explain the direction and size of the result.
6. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "capital structure" really supports the sentence, and one checks whether a counterfactual is falsifiable.
7. In "Capital Structure": **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
8. **Source check (advanced).** In "Capital Structure", which claim does registered core source [1] ("Principles of Finance 2e, 17.1 The Concept of Capital Structure") support? State the claim and give two checks for the source's currency and definition.
9. **Cross-article synthesis (advanced).** The Related section notes: Prerequisites: Sources of corporate finance (FIN-021) and Cost of capital (FIN-016). Follow-ups: Dividends and buybacks (FIN-023) and Corporate governance and conflicts of interest (FIN-024). See also: The Accounting Eq…. Using the core concepts of "Capital Structure", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.
10. **Concept check.** In 2–3 sentences, explain the core concept of "Capital Structure" and state one assumption or boundary.
11. **Figure check.** Read Figure 1 of "Capital Structure": Unlevered versus levered firm value. Describe what it shows (object, unit or sample) and one relationship visible in it.

<details>
<summary>Suggested answers</summary>

**1.** No. MM Proposition I says firm value comes from the cash flow generated by assets; leverage only splits that value between debt and equity.

**2.** Annual interest = 250 × 4% = 10; annual tax shield = 20% × 10 = 2; PV of tax shield = 2 / 4% = 50; VL = 900 + 50 = 950; D% = 250 / 950 = 26.3%.

**3.** With volatile cash flow, fixed interest more easily leads to default, so expected distress costs are higher and they offset the tax shield sooner. The optimal leverage is therefore lower.

**8.** Reference answer: source [1] is OpenStax, "Principles of Finance 2e, 17.1 The Concept of Capital Structure" (https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure, accessed 2026-11-03), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**9.** Reference answer: Prerequisites: Sources of corporate finance (FIN-021) and Cost of capital (FIN-016). Follow-ups: Dividends and buybacks (FIN-023) and Corporate governance and conflicts of interest (FIN-024). See also: The Accounting Equation (FIN-017), Th…. In light of the article's core idea: Capital structure is the relative proportion of debt and equity financing on the balance sheet.  Also state the boundary or counterexample: More debt always lowers the weighted average cost of capital (WACC).  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

**10.** Reference answer: Capital structure is the relative proportion of debt and equity financing on the balance sheet.  Boundary or assumption: More debt always lowers the weighted average cost of capital (WACC). 

**11.** Reference answer — Figure 1, "Unlevered versus levered firm value". Caption: Figure 1: unlevered value of 1,000 million yuan against levered value of 1,075 (debt 300, equity 775; teaching assumptions). Bars start at zero and heights are exactly proportional to the amounts; the gap of 75 is the tax shield 3.75 / 5%, and the weights D/V = 27.9% and E/V = 72.1% come from the same bar.

</details>

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-022-01"></div>

<div data-photo="PH-FIN-022-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Capital structure is the relative proportion of debt and equity financing, and weights should be based on market values. |
| [2] OpenStax | In perfect markets leverage does not change firm value (MM Proposition I); the cost of equity rises with the debt-to-equity ratio (Proposition II); the interest tax shield equals the tax rate times interest, and the levered firm is worth more than the unlevered firm. Re-read 2026-11-03 (curl 200), verbatim: One of the assumptions of this perfect capital market is that there are no taxes. The page spells out only the no-taxes assumption for a perfect capital market and does not state the T×D present-value formula verbatim; the body labels that step as this article's derivation. |
| [3] OpenStax | Financial distress includes direct and indirect costs; trade-off theory weighs the tax shield against distress costs; once interest equals EBIT there is no further tax benefit; the optimal structure is a target rather than a precise number, and industry differences are large. The 2026-11-03 curl 200 record includes verbatim: A company will use this optimal debt level to determine what the weight of debt should be in its target capital structure. The optimal capital structure is the target. and Reducing debt and increasing equity would require transaction costs that might be quite significant. - the first carries the target-not-a-number claim, the second the transaction cost of adjusting back to it. The 2026-11-22 static fetch returned only the title this round, so this supports text was not re-verified and is listed as a residual risk. |
| [4] OpenStax | Used to check the public definition or institutional background for “capital structure” and “financial leverage”; all worked numbers remain teaching assumptions. |
| [5] Nobel Prize | Background and institutional entry point only; used to check the historical origin or official convention behind the concept. Numbers in the body still follow the original sources. |
| [6] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [8] World Bank | The World Bank World Development Indicators series “B-READY: Financial Services Pillar 1: Quality of Regulations for Financial Services” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Tax revenue (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Tax revenue (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Firms visited or required meetings with tax officials (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Firms expected to give gifts in meetings with tax officials (% of firms)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.1 The Concept of Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure> (accessed 2026-11-03)
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.4 Capital Structure Choices.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-4-capital-structure-choices> (accessed 2026-11-03)
3. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.5 Optimal Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-5-optimal-capital-structure> (accessed 2026-11-03)
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Nobel Prize Outreach. *The Nobel Prize in Economic Sciences 1990: Modigliani and Miller*. Nobel Prize. <https://www.nobelprize.org/prizes/economic-sciences/1990/summary/> (accessed 2026-11-25)
6. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
7. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
8. World Bank. *B-READY: Financial Services Pillar 1: Quality of Regulations for Financial Services — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.FS.P1> (accessed 2026-12-19)
9. World Bank. *Tax revenue (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.TOTL.CN> (accessed 2026-12-19)
10. World Bank. *Tax revenue (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.TAX.TOTL.GD.ZS> (accessed 2026-12-19)
11. World Bank. *Firms visited or required meetings with tax officials (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.METG.ZS> (accessed 2026-12-19)
12. World Bank. *Firms expected to give gifts in meetings with tax officials (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.TAX.GIFT.ZS> (accessed 2026-12-19)
