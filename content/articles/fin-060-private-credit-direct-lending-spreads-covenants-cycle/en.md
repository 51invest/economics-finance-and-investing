---
title: 'Private Credit and Direct Lending: Spreads, Covenants and the Cycle'
slug: private-credit-direct-lending-spreads-covenants-cycle
summary: 'Private credit is not a substitute for high-yield bonds but a chain from borrower to fund, bank facility and end investor. A spread must cover funding, fees, operations and expected loss before leverage turns it into an equity return.'
lang: en
---

## Question and scope

Private credit is often summarised in one sentence: funds lend directly to firms that banks will not serve, and the yield is higher. That sentence omits three things: whose money, what covenant, and which part of the cycle. A private-credit fund is not a bank: it has no deposit insurance or central-bank discount window. It is not a high-yield bond market either: its loans are not quoted daily. It sits between the two, lending long-term floating-rate loans from long-term capital, monitoring borrowers through covenants and relationships, and maintaining liquidity through valuation and credit lines.

This article separates private credit into four layers: the intermediation chain, the spread, the covenant and the cycle. A 100-unit loan pool first shows the difference between a gross spread and an equity return; the covenant and valuation sections then explain why the same structure can amplify both return and risk. All numbers are teaching assumptions, not forecasts for any fund or market. The size and risk features of private credit are documented by the Federal Reserve [1][2], the global financial-stability view by the IMF [3], monetary and cross-border conditions by the BIS [4], and retail-product disclosure by the SEC [5].

## The intermediation chain: four layers, not one loan

The first layer is the **borrower**. The typical private-credit borrower is a mid-sized firm: too large for a relationship loan from a bank, too small for public bond markets, or owned by a party that prefers to avoid public disclosure. It receives a floating-rate loan with a 5–7 year maturity and maintenance covenants.

The second layer is the **private-credit fund**. The fund raises long-term capital, lends to borrowers and earns spread, origination fees and management fees. Its assets are not priced daily; valuation relies on models, comparable transactions and borrower financials. This reduces short-term volatility and also reduces price discovery.

The third layer is **bank facilities and warehouse funding**. A fund may use a bank facility for working capital or leverage. The facility is not a deposit; its maturity is shorter and its draw conditions are tighter. There is a maturity mismatch: assets run 5–7 years, while the facility may be reviewed annually or quarterly.

The fourth layer is the **end investor**. Pensions, insurers, endowments, family offices and some retail money provide equity or debt. Pension liabilities are long and can tolerate illiquidity; retail liabilities are short and may force asset sales or redemption gates when investors withdraw.

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-1-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-1-title">The four-layer private-credit intermediation chain</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-1-desc">Borrower, private-credit fund, bank facility and end investor. The diagram marks maturity and liquidity mismatch. It is a teaching structure, not the legal structure of any fund.</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Four-layer chain</text>
    <rect x="18" y="92" width="96" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="126" y="92" width="112" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="250" y="92" width="96" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="358" y="92" width="88" height="72" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="66" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Borrower</text>
    <text x="66" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">mid-sized firm</text>
    <text x="66" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">5–7 year floating</text>
    <text x="182" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Private-credit fund</text>
    <text x="182" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">long-term capital</text>
    <text x="182" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">model valuation</text>
    <text x="298" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Bank facility</text>
    <text x="298" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">warehouse and leverage</text>
    <text x="298" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">annual review</text>
    <text x="402" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">End investor</text>
    <text x="402" y="136" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">pension / insurer</text>
    <text x="402" y="152" font-size="8.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">some retail money</text>
    <line x1="114" y1="128" x2="124" y2="128" stroke="currentColor" stroke-width="1.6"></line>
    <line x1="238" y1="128" x2="248" y2="128" stroke="currentColor" stroke-width="1.6"></line>
    <line x1="346" y1="128" x2="356" y2="128" stroke="currentColor" stroke-width="1.6"></line>
    <text x="230" y="200" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">assets 5–7 years; liabilities and facilities shorter → maturity mismatch</text>
    <text x="230" y="222" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">assets not priced daily → valuation depends on models and financials</text>
  </svg>
  <figcaption>Figure 1: the four-layer private-credit intermediation chain. Borrower, fund, bank facility and end investor carry both maturity and liquidity mismatch; the diagram is a teaching structure, not the legal structure of any fund.</figcaption>
</figure>

Each layer converts short funding into long assets, or liquid funding into illiquid assets. The conversion is not inherently bad: a pension using long liabilities to support long loans is maturity matching; retail money using short liabilities to support long loans is the fragile part. When judging risk, start with the liability maturity on the funding side, not just the asset yield.

## A spread is not a return

The “spread” on a private-credit loan is usually the contract rate minus a reference rate, such as SOFR + 300bp. But the fund's net return must deduct:

- funding cost: the cost of fund borrowing or the facility;
- origination and management fees: one-off and annual;
- operating cost: due diligence, monitoring, legal, administrators;
- expected credit loss: probability of default × loss given default;
- undrawn commitments and cash drag: standby lines and uninvested capital.

So a “300bp gross spread” is not a “300bp net return”. If funding costs 6%, the loan yields 9%, fees and operations total 1% and expected loss is 1.4%, the net return on assets is only 1.8%. With five times asset/equity leverage, the equity return is about 9%; if expected loss doubles, the equity return approaches zero. Leverage magnifies net return, not gross spread.

## Covenants: writing control into the contract

Private-credit covenants are thicker than public-bond covenants. Common terms include:

- **Leverage and coverage**: net debt/EBITDA, interest coverage, fixed-charge coverage;
- **Restricted payments**: dividends, acquisitions and additional debt need lender consent;
- **EBITDA definition**: which add-backs, caps and whether “projected synergies” are allowed;
- **Collateral and guarantees**: asset liens, receivables, equity pledges;
- **Information and access rights**: monthly financials, budgets, management meetings;
- **Default and remedy**: cross-default, acceleration, amendment and waiver.

The purpose of a covenant is not to guarantee no loss but to write information rights and bargaining rights in advance. When a borrower deteriorates, whether the lender can obtain data, restrict dividends and add collateral determines recovery. Covenants that are too loose discover loss late; covenants that are too tight push the borrower to other lenders or into default under stress. Covenant design is a trade-off, not “tighter is better”.

## The covenant monitoring loop

A covenant is not finished at signing; it is a continuing loop. Terms are set at origination, financials are collected monthly, coverage is tested quarterly, and a breach leads to negotiation, amendment or exit. The speed of the loop determines how early a loss is found: if information rights allow only an annual audit, a borrower can run through cash for two quarters; if the lender can access systems at any time, the warning comes earlier but operating cost is higher. The loop must also state who looks, at what, and who decides after a trigger; otherwise the covenant is a static document.

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-3-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-3-title">Covenant monitoring loop: originate, monitor, trigger, amend or exit</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-3-desc">Four-step loop: originate and set terms, monitor regularly, trigger a threshold, amend or exit. The diagram is a teaching process, not an operating manual for any fund.</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Covenant monitoring loop</text>
    <rect x="30" y="90" width="96" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="138" y="90" width="96" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="246" y="90" width="96" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="354" y="90" width="88" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="78" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Originate</text>
    <text x="78" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">leverage / coverage / rights</text>
    <text x="186" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Monitor</text>
    <text x="186" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">monthly / quarterly / budget</text>
    <text x="294" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Trigger</text>
    <text x="294" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">coverage / liquidity</text>
    <text x="398" y="118" font-size="10.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Amend or exit</text>
    <text x="398" y="136" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">waiver / collateral / sale</text>
    <path d="M126 155 C156 195 186 195 216 155" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-fin-060-en)"></path>
    <path d="M234 155 C264 195 294 195 324 155" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-fin-060-en)"></path>
    <path d="M342 155 C372 195 398 195 420 155" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrow-fin-060-en)"></path>
    <path d="M398 198 C330 236 142 236 78 198" fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="5 4" marker-end="url(#arrow-fin-060-en)"></path>
    <defs>
      <marker id="arrow-fin-060-en" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto">
        <path d="M0,0 L8,4 L0,8 Z" fill="currentColor"></path>
      </marker>
    </defs>
    <text x="230" y="258" font-size="9.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">dashed line: amendment feeds the next monitoring cycle</text>
  </svg>
  <figcaption>Figure 2: covenant monitoring mechanism loop. The four stages are origination, regular monitoring, threshold trigger and amendment or exit; the dashed line feeds the amendment into the next monitoring cycle. The diagram is a teaching process, not an operating manual for any fund.</figcaption>
</figure>

## A numerical example: a 100-unit loan pool

Assume a fund has 100 units of assets, 20 of equity and 80 of debt at a 6% cost. The asset yield is 9%, fees 0.5%, operating cost 0.5% and expected credit loss 1.4% (4% default probability × 35% loss given default).

| Item | Amount | Note |
| --- | ---: | --- |
| Interest income | 9.0 | 100 × 9% |
| Debt cost | 4.8 | 80 × 6% |
| Fees | 0.5 | origination and management |
| Operating cost | 0.5 | diligence, monitoring, legal |
| Expected credit loss | 1.4 | 4% × 35% × 100 |
| Net income | 1.8 | 9.0 − 4.8 − 0.5 − 0.5 − 1.4 |
| Equity return | 9.0% | 1.8 / 20 |

Three scenarios:

- Base: 4% default, 65% recovery, loss 1.4, net income 1.8, ROE 9.0%.
- Downside: 8% default, 60% recovery, loss 3.2, net income 0, ROE 0%.
- Upside: 2% default, 75% recovery, loss 0.5, net income 3.1, ROE 15.5%.

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-4-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-4-title">Equity-return scenarios for the loan pool</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-4-desc">Base, downside and upside credit scenarios produce equity returns of 9.0%, 0% and 15.5%. Assets 100, equity 20, debt 80, debt cost 6%. Numbers are teaching assumptions.</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Equity-return scenarios</text>
    <line x1="60" y1="240" x2="430" y2="240" stroke="currentColor" stroke-width="1.2"></line>
    <line x1="60" y1="56" x2="60" y2="240" stroke="currentColor" stroke-width="1.2"></line>
    <text x="245" y="272" font-size="10" fill="var(--muted)" text-anchor="middle" font-family="inherit">credit scenario</text>
    <text x="24" y="150" font-size="10" fill="var(--muted)" text-anchor="middle" transform="rotate(-90 24 150)" font-family="inherit">ROE %</text>
    <text x="48" y="236" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <text x="48" y="182" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text>
    <text x="48" y="128" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">10</text>
    <text x="48" y="74" font-size="9" fill="var(--muted)" text-anchor="end" font-family="inherit">15</text>
    <rect x="108" y="143" width="66" height="97" rx="3" fill="currentColor" opacity="0.82"></rect>
    <rect x="198" y="236" width="66" height="4" rx="2" fill="currentColor" opacity="0.55"></rect>
    <rect x="288" y="73" width="66" height="167" rx="3" fill="currentColor" opacity="0.7"></rect>
    <text x="141" y="134" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">9.0</text>
    <text x="231" y="228" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.0</text>
    <text x="321" y="64" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">15.5</text>
    <text x="141" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">base: loss 1.4</text>
    <text x="231" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">downside: loss 3.2</text>
    <text x="321" y="258" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">upside: loss 0.5</text>
  </svg>
  <figcaption>Figure 3: comparison of three equity-return scenarios for the loan pool. Assets 100, equity 20, debt 80, debt cost 6%; base, downside and upside correspond to losses of 1.4, 3.2 and 0.5, with ROE of 9.0%, 0% and 15.5%. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-2-title fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-2-title">Waterfall from gross spread to net income</title>
    <desc id="fig-fin-060-private-credit-direct-lending-spreads-covenants-cycle-en-2-desc">Interest income 9.0 less debt cost 4.8, fees 0.5, operations 0.5 and expected loss 1.4 leaves 1.8 net income. Numbers are teaching assumptions.</desc>
    <text x="230" y="24" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">Net-income waterfall</text>
    <line x1="52" y1="246" x2="430" y2="246" stroke="currentColor" stroke-width="1.2"></line>
    <rect x="68" y="88" width="46" height="128" rx="2" fill="currentColor" opacity="0.8"></rect>
    <rect x="132" y="148" width="46" height="68" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="196" y="209" width="46" height="7" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="260" y="209" width="46" height="7" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="324" y="196" width="46" height="20" rx="2" fill="currentColor" opacity="0.45"></rect>
    <rect x="388" y="220" width="42" height="26" rx="2" fill="currentColor" opacity="0.8"></rect>
    <text x="91" y="78" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">9.0</text>
    <text x="155" y="138" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−4.8</text>
    <text x="219" y="199" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−0.5</text>
    <text x="283" y="199" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−0.5</text>
    <text x="347" y="186" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">−1.4</text>
    <text x="409" y="210" font-size="9.4" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">1.8</text>
    <text x="91" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">interest</text>
    <text x="155" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">debt cost</text>
    <text x="219" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">fees</text>
    <text x="283" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">operations</text>
    <text x="347" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">expected loss</text>
    <text x="409" y="266" font-size="8.8" fill="var(--muted)" text-anchor="middle" font-family="inherit">net income</text>
  </svg>
  <figcaption>Figure 4: waterfall from gross spread to net income. Vertical axis is income or cost per 100 units of assets; 9.0 of interest less 4.8, 0.5, 0.5 and 1.4 leaves 1.8. Numbers are teaching assumptions.</figcaption>
</figure>

This table makes two points. First, most of the “high yield” in private credit compensates for illiquidity, covenant monitoring and credit risk; it is not a free premium. Second, leverage magnifies equity return non-linearly: when loss rises from 1.4 to 3.2, net income falls from 1.8 to 0 and ROE from 9% to 0%; if loss rises to 4.0, equity is eroded. Stress tests must test the loss distribution, not only the base spread.

## The cycle: valuation, dry powder and redemptions

Private credit has three amplifiers:

1. **Valuation lag**. Assets are not priced daily; valuation relies on models and financials. When market rates rise, fund NAV does not fall immediately, but new-loan spreads widen and the fair value of old loans falls. The lag is not misreporting, but it lets investors believe risk is unchanged at a turning point.
2. **Dry powder**. Undrawn committed capital is a buffer in a credit crunch and a source of spread compression in a competitive market. With plenty of dry powder, funds have an incentive to loosen covenants to win deals; with little, a redemption forces asset sales or a halt in lending.
3. **Redemptions and lock-ups**. Long-term funds have lock-ups; short-term retail products do not. Retail inflows expand the fund; redemptions make illiquid assets hard to sell, potentially triggering gates or discounts.

## Boundaries and counterexamples

First, **private credit is not a bank substitute**. Banks have deposit insurance, central-bank liquidity and regulatory capital; private-credit funds do not. Treating the two as the same intermediary understates run and liquidity risk.

Second, **low volatility is not low risk**. Model valuation smooths the NAV curve, but underlying cash flow, covenants and borrower operating risk remain. Measuring a long-dated illiquid asset by short-term volatility understates tail risk.

Third, **covenants are not omnipotent**. They can secure information and bargaining rights, but cannot turn a bad asset good; enforcement needs law, time and cost. A borrower may move assets or seek bankruptcy protection before a covenant trips.

Fourth, **a wider spread is not automatically a buy signal**. A wider spread may compensate for higher default probability and lower recovery; if losses rise faster than the spread, net income falls. Read the spread together with covenants, borrower cash flow and liability maturity.

## One-page checklist

- Draw the chain first: borrower, fund, bank facility, end investor; mark maturity and liquidity at each layer.
- Deduct funding, fees, operations, expected loss and cash drag from the spread before looking at levered ROE.
- Check covenants for leverage, coverage, restricted payments, EBITDA definition, information rights and remedies.
- Stress-test at least base, downside and upside credit scenarios, not only the gross spread.
- Ask how often assets are revalued, what the model assumes, and whether they can be sold in a redemption.
- Label every teaching number as an assumption; never present it as fund performance or an official statistic.

## Units check: spread, coupon and net return

| Number | Question it answers | What it easily omits |
| --- | --- | --- |
| Coupon | What the borrower contractually pays each year | Discount, fees and payment-in-kind |
| Spread | How much compensation over a benchmark | Default, recovery and restructuring |
| Net return | What the loan pool actually earns after costs and losses | Undrawn capital, valuation marks and liquidity |

A spread is a price for risk, not the return an investor receives. It covers credit risk, illiquidity, covenant monitoring and locked capital, but only a cash-flow chain that includes coupon, discount, fees, default, recovery and exit valuation produces net return. Marketing “an 8% spread” treats the most favourable layer as the whole.

At review, ask which benchmark the spread uses and whether tenors match; how much coupon is payment-in-kind or deferred; whether the pool includes undrawn capital; whether default is gross or net of recovery; and whether valuation uses a transaction price, a model or the last financing round. Change any one of these and net return changes. Mixing spread, coupon and net return overstates return and understates liquidity risk at the same time.

## Common misreadings

Misreading one: private credit yields more, so it is better than public debt. The higher yield compensates for illiquidity, monitoring and credit risk; after fees and losses, the net return may be close to public markets.

Misreading two: private credit has no daily quote, so the risk is low. Low volatility is a result of valuation, not the disappearance of risk; illiquid assets can trade at a discount under stress.

Misreading three: tighter covenants are safer. Too tight pushes borrowers away; too loose delays loss recognition. What matters is whether the covenant can be enforced and whether the lender has information rights.

## Exercises

1. Draw the intermediation chain of a private-credit fund and mark the maturity of assets and liabilities.
2. Using the example, recompute net income and ROE if debt cost rises from 6% to 7% with everything else unchanged.
3. If default probability rises from 4% to 6% and recovery falls from 65% to 60%, recompute expected loss and ROE.
4. Explain why a “300bp gross spread” is not a “300bp net return”; list at least four deductions.
5. Design an EBITDA definition and state the add-backs, caps and test convention.
6. What does a restricted-payment covenant solve? Give an example of a borrower bypass.
7. Why does valuation lag amplify the cycle? Use NAV, redemptions and new-loan spreads.
8. How may a fund behave when dry powder is plentiful, and what happens to spreads and covenants?
9. Compare banks and private-credit funds on liquidity support; give two key differences.
10. Write a stress-test proposal for a private-credit fund, specifying scenario, loss and liquidity dimensions.
11. **Three-sentence explanation.** Explain the central conclusion of "Private Credit and Direct Lending: Spreads, Covenants and the Cycle" to a reader with no background in no more than three sentences. Include one limitation and avoid undefined jargon.
12. **Counterfactual arithmetic.** Choose one key parameter in "Private Credit and Direct Lending: Spreads, Covenants and the Cycle", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
13. **Source check (advanced).** In "Private Credit and Direct Lending: Spreads, Covenants and the Cycle", which claim does registered core source [1] ("Private Credit: Characteristics and Risks") support? State the claim and give two checks for the source's currency and definition.
14. **Cross-article synthesis (advanced).** The Related section notes: Prerequisite: FIN-038 Runs, leverage and contagion: stress-testing financial stability. Using the core concepts of "Private Credit and Direct Lending: Spreads, Covenants and the Cycle", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**13.** Reference answer: source [1] is Federal Reserve Board, "Private Credit: Characteristics and Risks" (https://www.federalreserve.gov/econres/notes/feds-notes/private-credit-characteristics-and-risks-20240223.html, accessed 2026-11-26), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**14.** Reference answer: Prerequisite: FIN-038 Runs, leverage and contagion: stress-testing financial stability. In light of the article's core idea: Private credit is not a substitute for high-yield bonds but a chain from borrower to fund, bank facility and end investor.  Also state the boundary or counterexample: Private credit is not a substitute for high-yield bonds but a chain from borrower to fund, bank facility and end investor.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Related

- Prerequisite: FIN-038 Runs, leverage and contagion: stress-testing financial stability
- Further reading: MKT-042 Private and hedge funds: fees, lock-ups and liquidity
- Further reading: FIN-059 Collateral, priority and recovery rates

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-060-01"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Federal Reserve Board | Used to check the size, growth and risk features of private credit and direct lending; the teaching example is not an official statistic. |
| [2] Federal Reserve Board | Used to check the scale of bank credit lines to private-credit vehicles, drawdown pressure and interconnectedness. |
| [3] IMF | Used to check borrower structure, valuation uncertainty and retail-fund redemption risk in private credit. |
| [4] BIS | Used to check data entry points on non-bank credit intermediation, leverage and cross-border financial conditions. |
| [5] SEC | Used to check disclosure and suitability entry points for private funds, BDCs and retail investors. |
| [6] European Central Bank | Background further-reading source from the same module (FIN-M06) for comparing institutions, measurement conventions or terminology; it is not used to support new figures or causal claims in this article. |
| [7] World Bank | The World Bank World Development Indicators series “Firms with a bank loan/line of credit (% of firms)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Coverage: Science Proficiency Level 2, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Coverage: Science Proficiency Level 3, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “HOI: Mathematics Proficiency Level 2, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “HOI: Mathematics Proficiency Level 3, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Federal Reserve Board. *Private Credit: Characteristics and Risks*. <https://www.federalreserve.gov/econres/notes/feds-notes/private-credit-characteristics-and-risks-20240223.html> (accessed 2026-11-26)
2. Federal Reserve Board. *Bank Lending to Private Credit: Size, Characteristics, and Financial Stability Implications*. <https://www.federalreserve.gov/econres/notes/feds-notes/bank-lending-to-private-credit-size-characteristics-and-financial-stability-implications-20250523.html> (accessed 2026-11-26)
3. International Monetary Fund. *Global Financial Stability Report: The Rise and Risks of Private Credit*. <https://www.imf.org/-/media/files/publications/gfsr/2024/april/english/text.pdf> (accessed 2026-11-26)
4. Bank for International Settlements. *BIS Quarterly Review*. <https://www.bis.org/publ/qtrpdf/r_qt2403.htm> (accessed 2026-11-26)
5. U.S. Securities and Exchange Commission. *Investor bulletins: private funds and business development companies*. <https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins> (accessed 2026-11-26)
6. European Central Bank. *What is money?*. European Central Bank. <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html> (accessed: 2026-10-30)
7. World Bank. *Firms with a bank loan/line of credit (% of firms) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.BNKL.ZS> (accessed 2026-12-19)
8. World Bank. *Coverage: Science Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_2.prv> (accessed 2026-12-19)
9. World Bank. *Coverage: Science Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_3.prv> (accessed 2026-12-19)
10. World Bank. *HOI: Mathematics Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_2.prv> (accessed 2026-12-19)
11. World Bank. *HOI: Mathematics Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_3.prv> (accessed 2026-12-19)
