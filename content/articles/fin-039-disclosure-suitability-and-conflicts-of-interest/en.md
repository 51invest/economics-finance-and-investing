---
lang: en
title: 'Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers'
slug: disclosure-suitability-and-conflicts-of-interest
summary: >-
  Financial regulation is not just more forms. Disclosure addresses information
  asymmetry, suitability addresses the fit between product and client, and
  conflicts rules address who decides for whom. The three ledgers cover
  different gaps and cannot substitute for one another. Put client assets,
  market integrity and firm incentives on one table to judge whether a rule
  actually protects investors.
---

## Definition

**Disclosure** requires issuers or intermediaries to give investors the information needed to decide. **Suitability** requires a recommendation to match the client’s financial goals, risk tolerance and experience. A **conflict of interest** exists when the interests of a firm, employee or affiliate diverge from the client’s[2].

**Client-asset protection** requires client securities or funds to be segregated from the firm’s own assets, safeguarded and reconciled. **Market integrity** requires trading, quotes and disclosure to avoid manipulation, misstatement and misuse of information[1].

## Intuition

Regulation is three separate accounting houses. The first asks “can you understand it?”, the second asks “is it suitable for you?”, and the third asks “did the seller put its own interest into your decision?”. They cannot be merged: clear disclosure does not make a high-risk product suitable for a retiree; a suitable product does not let a firm move client assets into proprietary trading.

Mixing the three produces “compliance formalism”: forms are filled but risk is not understood; a risk questionnaire is completed but sales incentives still push high-commission products; client assets are custodied but valuation and reconciliation are nobody’s job.

## Formal expression

Expected misconduct cost:

$$
E[\text{cost}]=p\,F+R
$$

\(p\) is the probability of detection and penalty, \(F\) is the fine and \(R\) is restitution and remediation. With reputational loss \(S\):

$$
E[\text{cost}]=p\,(F+R+S)
$$

Suitability can be written as a three-dimensional match:

$$
\text{fit}=f(\text{risk tolerance},\ \text{horizon},\ \text{liquidity need})
$$

| Ledger | Problem | Typical tool |
|---|---|---|
| Disclosure | Information asymmetry | Prospectus, risk warning, fee table |
| Suitability | Product-client mismatch | Risk assessment, cooling-off, sales limits |
| Conflicts | Misaligned incentives | Information barriers, proprietary-trading limits, affiliate disclosure |
| Client assets | Misuse and commingling | Custody, reconciliation, audit |

## When it applies

- Disclosure must be readable, comparable and timely; legal jargon is not investor understanding.
- Suitability assessment must be independent of sales incentives; if commission decides “fit”, the assessment fails.
- Conflicts must be identified by person, product and affiliate; “a conflict may exist” is not governance.
- The custodian must be independent of the investment manager and reconcile regularly; custody does not remove valuation risk.
- Penalties must be large and enforceable; a high maximum fine with low detection probability can still produce a small expected cost.
- Cross-border business must satisfy local licensing, disclosure and custody rules; home-country compliance does not replace host-country requirements.

## Example and calculation

A firm sells a high-commission product with 20% violation probability, a 100-unit fine, 20 units of restitution and 30 units of reputational loss. Expected cost is \(20\%×(100+20+30)=30\) units. If the maximum fine rises to 200 but detection probability falls to 5%, expected cost is \(5\%×(200+20+30)=12.5\) units, which is lower.

| Item | Value | Note |
|---|---|---|
| Violation probability | 20% | Detected and penalised |
| Fine | 100 | Regulatory penalty |
| Restitution | 20 | Client loss |
| Reputational loss | 30 | Business and trust |
| Expected cost | 30 | 20%×150 |

If client assets are commingled, a 40 proprietary loss leaves only 80 of 100 client assets traceable, a 20 gap. Custody and reconciliation do not raise return; they separate “firm failure” from “client-asset loss”.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-1-title fig-fin-039-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-1-title">The three ledgers of disclosure, suitability and conflicts</title>
    <desc id="fig-fin-039-1-desc">Disclose information 3 items, Assess suitability 3 dimensions, Manage conflicts 1 framework. Disclosure addresses information, suitability addresses fit, conflicts rules address incentives; client-asset custody is a fourth line. Units: qualitative mechanism; numbers are teaching assumptions. Teaching mechanism figure.</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">E[cost]=p×(F+R+S)；fit=f(risk,horizon,liquidity)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Disclose information</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">3 items</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">risk, fees, terms</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Assess suitability</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">3 dimensions</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">risk, horizon, liquidity</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Manage conflicts</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1 framework</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">barriers, bans, disclosure</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit"></text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">Each ledger covers a different gap</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">Disclosure addresses information, suitability addresses fit, conflicts rules address incentives; client-asset custody is a fourth line. Units: qualitative mechanism; numbers are teaching assumptions.</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 1:Disclose information 3 items, Assess suitability 3 dimensions, Manage conflicts 1 framework. Disclosure addresses information, suitability addresses fit, conflicts rules address incentives; client-asset custody is a fourth line. Units: qualitative mechanism; numbers are teaching assumptions. Teaching mechanism figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-2-title fig-fin-039-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-2-title">Expected misconduct cost example</title>
    <desc id="fig-fin-039-2-desc">Expected misconduct cost example. Base case: Probability 20%, Fine 100, Total cost 30; Low-detection case: Probability 5%, Fine 200, Total cost 12.5. A higher maximum fine with lower detection cuts expected cost from 30 to 12.5. Units: funding units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">E[cost]=20%×(100+20+30)=30</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Base case</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Probability</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">20%</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Fine</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">100</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Total cost</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">30</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Low-detection case</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">Probability</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">5%</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">Fine</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">200</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">Total cost</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">12.5</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">A higher maximum fine with lower detection cuts expected cost from 30 to 12.5. Units: funding units and percent; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 2:Expected misconduct cost example. Base case: Probability 20%, Fine 100, Total cost 30; Low-detection case: Probability 5%, Fine 200, Total cost 12.5. A higher maximum fine with lower detection cuts expected cost from 30 to 12.5. Units: funding units and percent; numbers are teaching assumptions. Numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-3-title fig-fin-039-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-3-title">Disclosure versus suitability</title>
    <desc id="fig-fin-039-3-desc">Disclosure versus suitability. Disclosure: Solves information asymmetry, Timing pre-trade, Precondition information overload; Suitability: Solves product fit, Timing at recommendation, Precondition incentive contamination. Disclosure makes information available; suitability decides whether to sell; neither replaces the other. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Disclosure</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Solves</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">information asymmetry</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Timing</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">pre-trade</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Precondition</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">information overload</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">Suitability</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">Solves</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">product fit</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">Timing</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">at recommendation</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">Precondition</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">incentive contamination</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">Disclosure makes information available; suitability decides whether to sell; neither replaces the other. Units: qualitative comparison; numbers are teaching assumptions.</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 3:Disclosure versus suitability. Disclosure: Solves information asymmetry, Timing pre-trade, Precondition information overload; Suitability: Solves product fit, Timing at recommendation, Precondition incentive contamination. Disclosure makes information available; suitability decides whether to sell; neither replaces the other. Units: qualitative comparison; numbers are teaching assumptions. Teaching comparison figure.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-039-4-title fig-fin-039-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-039-4-title">6 conditions for the three ledgers to work</title>
    <desc id="fig-fin-039-4-desc">6 conditions for the three ledgers to work. Readable disclosure; Independent assessment; Conflicts identifiable; Assets segregated; Enforceable penalties; Cross-border coordination. If one condition fails, rules may stay on paper; real investor protection depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Check information, incentives, custody and enforcement</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Readable disclosure</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">key risks prominent</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Independent assessment</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">free of commissions</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Conflicts identifiable</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">people, products, affiliates</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Assets segregated</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">custody and reconciliation</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Enforceable penalties</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">detection and restitution</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">Cross-border coordination</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">licensing and local rules</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">If one condition fails, rules may stay on paper; real investor protection depends on these conditions. Units: condition checklist; numbers are teaching assumptions.</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit"></text>
  </svg>
  <figcaption>Figure 4:6 conditions for the three ledgers to work. Readable disclosure; Independent assessment; Conflicts identifiable; Assets segregated; Enforceable penalties; Cross-border coordination. If one condition fails, rules may stay on paper; real investor protection depends on these conditions. Units: condition checklist; numbers are teaching assumptions. These conditions decide whether the method applies.</figcaption>
</figure>

## Common mistakes

**“More disclosure makes investors safer.”** Disclosure improves information availability, not comprehension, suitability or incentives; overload can hide key risks[3].

**“A signed risk warning ends the firm’s duty.”** A signature does not replace suitability; a clearly unsuitable product can still be misleading despite forms.

**“Custody removes client-asset risk.”** Custody reduces misuse risk, but valuation, reconciliation, sub-custody and cross-border law can still fail[1].

## Reading checklist

A final check is the difference between accounting profit and economic profit. A firm can report positive net income while destroying value if its return on capital is below the cost of capital. Add an economic-profit line: invested capital times (ROIC minus WACC). If it stays negative across the cycle, accounting profit is not enough to justify the capital employed.

## Further check

Before applying “Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers”, test the weakest link between “Disclosure and information asymmetry” and “Suitability and investor protection”. Write down the observable proxy, the direction of the causal link and the condition under which the link reverses. Then ask whether the data are measured at the same frequency and definition as the decision, and whether a cost or lag sits between the signal and the outcome. If the chain cannot be stated without hand-waving, the result is a description, not a usable claim. Run one counterexample and one stress case before extending the conclusion to another market, period or population.


### Decision sheet: Disclosure and information asymmetry, Suitability and investor protection and Conflicts of interest and client assets on one table

This reconciliation sheet does not start with “worth it” or “not worth it”. Ask when the cash flows occur, who bears which risk, and whether “Disclosure and information asymmetry” and “Suitability and investor protection” share the same scope. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion.

The first line is Disclosure and information asymmetry: nominal or real, before or after tax, annualised or period value? Is the denominator principal, assets or income? ““More disclosure makes investors safer.”” often comes from mixing two denominators. Write the interest basis, the fee convention and the start date before comparing yields.

The second line is the transmission from Suitability and investor protection to Conflicts of interest and client assets: fees, tenor, liquidity or credit conditions change one cash flow first, then the result. Order the statement by date, not by percentage; cash arriving today and cash arriving in two days can be two different trades.

FIN-039: The third line is the worked example: copy the dates, amounts, interest basis and fee convention into one cash-flow table and recompute, then change one parameter to see whether the terminal value flips. If a cent is missing, find the date it belongs to; if the fee is charged on the gross balance rather than deducted from the net rate, the terminal value will be lower still.

FIN-039: The fourth line is the refutation: if the fee is charged on assets, the tenor is shortened, the credit spread widens or the liquidity discount grows, does the conclusion reverse? The switch point is the product boundary, not a slogan about the long run.

FIN-039: Put taxes and rights back in. Tax changes the ranking, fees change the terminal value, and early redemption, penalties and guarantees change executability. On one statement, nominal yield, after-tax yield and redemption value must be separate lines.

FIN-039: If only one line can survive, keep the date and amount of the Conflicts of interest and client assets cash flow: when it comes in, when it goes out, and who bears the loss first. Compress the rest, but not this line; it decides whether the trade can actually be executed.

FIN-039: This sheet is not a one-off exercise. Whenever a new number appears, return to the Disclosure and information asymmetry or Conflicts of interest and client assets cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

FIN-039: When archiving the sheet for “Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers”, write the Disclosure and information asymmetry and Conflicts of interest and client assets headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

FIN-039: How to use the source: see the full citation at the end of the article. It supports the product definition or calculation convention, not a return promise. Cite author, title, year and access date in full, and do not treat an example number as a market quote.

## Related

- Continue with: Capital Regulation, Risk-Weighted Assets and Loss-Absorbing Capacity (FIN-087).
- Relationship to **FIN-031 Regulation, Law and Ethics**:The parent article gives the module's overall frame; this article isolates “what each regulatory ledger solves and when it fails” and turns it into a worked example and explicit conditions.
- Relationship to **FIN-030 Financial Stability**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “what each regulatory ledger solves and when it fails”.
- Relationship to **FIN-029 Foundations of Digital Finance**:An adjacent topic in the same station provides background or contrast; this article does not repeat its focus and concentrates on “what each regulatory ledger solves and when it fails”.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Ledger question: a firm sells a high-risk product to a retiree with complete disclosure and a signed form. Which of the three ledgers failed, and why?
2. Cost question: violation probability 10%, fine 200, restitution 50, reputational loss 50. What is expected misconduct cost? What if probability falls to 4%?
3. Conditions question: list three key controls for client-asset protection, and explain why the custodian should not be the investment manager itself.
4. In 100 words, state the core metric in "Disclosure, appropriateness and conflicts of interest: Three accounts of regulation", including its denominator and unit.
5. Write "Disclosure and information asymmetry" and "Suitability and investor protection" as observable variables and name the time gap between them.
6. Find one rule change in "Conflicts of interest and client assets" and explain how it changes sample coverage.
7. In "Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "Disclosure and information asymmetry" from "Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers", which claim does registered core source [1] ("Staff Responses to Questions About the Custody Rule") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Relationship to FIN-031 Regulation, Law and Ethics:The parent article gives the module's overall frame; this article isolates “what each regulatory ledger solves and when it fails” and turns it into a worked example and…. Using the core concepts of "Disclosure, Suitability and Conflicts of Interest: Three Regulatory Ledgers", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is U.S. Securities and Exchange Commission, "Staff Responses to Questions About the Custody Rule" (https://www.sec.gov/divisions/investment/custody_faq_030510.htm, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Relationship to FIN-031 Regulation, Law and Ethics:The parent article gives the module's overall frame; this article isolates “what each regulatory ledger solves and when it fails” and turns it into a worked example and explicit conditions. In light of the article's core idea: Disclosure requires issuers or intermediaries to give investors the information needed to decide.  Also state the boundary or counterexample: Disclosure must be readable, comparable and timely; legal jargon is not investor understanding.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-FIN-039-01"></div>

<div data-photo="PH-FIN-039-02"></div>

<div data-photo="PH-FIN-039-03"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | Used to check the public concept, institutional or historical background for “disclosure, suitability and conflicts of interest”; numerical examples are teaching assumptions, not statistics. |
| [2] IOSCO | Used to check the public concept, institutional or historical background for “disclosure, suitability and conflicts of interest”; numerical examples are teaching assumptions, not statistics. |
| [3] CFA Institute | Used to check the public concept, institutional or historical background for “disclosure, suitability and conflicts of interest”; numerical examples are teaching assumptions, not statistics. |
| [4] BIS | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] Federal Reserve | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] SEC | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Interest payments (% of revenue)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “B-READY: Pillar 1: Regulatory Framework” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “CPIA business regulatory environment rating (1=low to 6=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “CPIA social protection rating (1=low to 6=high)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Coverage of social protection and labor programs (% of population)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Securities and Exchange Commission, Division of Investment Management, *Staff Responses to Questions About the Custody Rule*, U.S. Securities and Exchange Commission. https://www.sec.gov/divisions/investment/custody_faq_030510.htm
2. International Organization of Securities Commissions, *Objectives and Principles of Securities Regulation*, IOSCO. https://www.iosco.org/library/pubdocs/pdf/IOSCOPD561.pdf
3. CFA Institute, *Code of Ethics and Standards of Professional Conduct*, CFA Institute. https://www.cfainstitute.org/-/media/documents/ethics-in-practice/code_of_ethics_and_standards_of_professional_conduct_2024.pdf
4. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/> (accessed 2026-11-25)
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm> (accessed 2026-11-25)
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/> (accessed 2026-11-25)
7. World Bank. *Interest payments (% of revenue) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.XPN.INTP.RV.ZS> (accessed 2026-12-19)
8. World Bank. *B-READY: Pillar 1: Regulatory Framework — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.P1.RF> (accessed 2026-12-19)
9. World Bank. *CPIA business regulatory environment rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.BREG.XQ> (accessed 2026-12-19)
10. World Bank. *CPIA social protection rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.PROT.XQ> (accessed 2026-12-19)
11. World Bank. *Coverage of social protection and labor programs (% of population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/per_allsp.cov_pop_tot> (accessed 2026-12-19)
