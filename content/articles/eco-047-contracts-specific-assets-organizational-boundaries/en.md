---
lang: en
title: >-
  Contracts, Specific Assets and Organizational Boundaries: A Transaction-Cost
  Ledger
slug: contracts-specific-assets-organizational-boundaries
summary: >-
  Markets, long-term contracts and internal organization are not three
  ideologies; they are three ways of handling transaction costs. The more
  specific the asset, the easier each party is locked in, and the more a sunk
  investment can be eroded by later renegotiation. Put contracting, monitoring,
  enforcement and bureaucratic costs on one ledger to decide whether a
  transaction belongs in the market, in a contract or inside a firm.
---


## Definition

A **transaction cost** is the cost of finding a counterparty, negotiating terms, monitoring performance and resolving disputes. **Asset specificity** is the degree to which an investment is worth much in one relationship and little elsewhere: a mould built for one carmaker, software customized for one client, or a rail link serving one mine. **Quasi-rent** is the difference between an asset's value in the current relationship and its value in the next-best use; it measures how much the investor would lose if the relationship ended. The **organizational boundary** decides whether a transaction is governed by spot markets, long-term contracts, alliances or a firm's internal hierarchy[1].

This article does not argue that "bigger firms are better" or "freer markets are better". It turns organizational choice into a cost comparison: when the market is cheap, when a contract saves trouble, when internalization is cheaper, and under what conditions those answers fail.

## Intuition

Imagine a parts supplier building a dedicated mould for a carmaker. Once the mould is installed, it can serve only that carmaker; switching customers requires costly re-tooling and the resale value is low. The carmaker now has bargaining power at renewal: the supplier has already sunk the investment and would lose heavily by exiting, so the carmaker can demand a lower price, longer payment terms or extra services. Anticipating this, the supplier may under-invest, delay investment or demand a higher contract price to cover the risk.

If the parties could write a contract covering every future contingency, the problem would be small. But future demand, technical specifications and quality disputes are hard to foresee completely. The choice becomes: use spot markets (flexible but easy to terminate), use a long-term contract (stable but requiring monitoring and remedies), or buy the supplier (replace negotiation with internal commands, at the cost of bureaucracy and management layers). The boundary is not about who is more virtuous; it is about which governance mode keeps contracting, monitoring, enforcement and residual control costs lower.

## Formal expression

Let the asset's value in the current relationship be \(V_s\) and its value in the next-best use be \(V_a\). The quasi-rent is:

\[
Q=V_s-V_a
\]

If the probability of opportunistic renegotiation is \(p\), the investor's expected loss of quasi-rent is:

\[
H=pQ
\]

Market governance cost can be written as "contracting and monitoring cost plus expected hold-up loss":

\[
M(k)=m_0+h k
\]

where \(k\) is asset specificity, \(m_0\) is the base contracting cost and \(h\) is the bargaining and hold-up cost per unit of specificity. Internal hierarchy cost is:

\[
G(k)=f+v k
\]

where \(f\) is the fixed cost of building a hierarchy, budget, personnel and internal coordination, and \(v\) is the internal coordination cost per unit of specificity. Setting the two equal gives the organizational boundary:

\[
k^*=\frac{f-m_0}{h-v}
\]

When \(k<k^*\), market governance is cheaper; when \(k>k^*\), hierarchy is cheaper. If \(h\le v\), market cost does not rise faster with specificity, so no boundary exists and the market is always cheaper (this article's derivation).

Contract enforcement also depends on whether remedies can actually be delivered. Let damages be \(D\), the probability of winning and enforcing be \(\pi\), and litigation cost be \(C_L\). The injured party's expected net recovery is:

\[
E=\pi D-C_L
\]

Suing is worthwhile only if \(E>0\). If enforcement probability is low or litigation cost is high, a damages clause is only a number on paper. This condition separates "law on the books" from "law in practice": formal rights are not the same as enforceable rights[2].

## Conditions

1. Asset specificity must be observable and measurable; if it is only a subjective feeling, the comparison lacks a reliable scale (this article's judgment).
2. Contracts cannot foresee everything; when technology and demand change quickly, contract gaps widen and relational governance or internalization becomes relatively more attractive[1].
3. Courts, arbitration and industry norms determine whether contracts can be enforced; when enforcement is costly, written damages have less deterrent force[2].
4. Asymmetric bargaining power changes how quasi-rent is split; the same specific investment produces different outcomes when the parties are evenly matched and when one is highly dependent[2].
5. Reputation, repeated dealing and community norms can substitute for some formal contracts, but only when relationships persist and information travels[1].
6. Cooperatives, mutual organizations and non-profits do not pursue profit alone; they may replace capital control with member control, but that brings its own governance and financing costs[3].

## Example and calculation

Suppose a parts supplier invests CNY 1 million in a dedicated mould. The mould is worth CNY 1.4 million in the current relationship and CNY 0.9 million in the next-best use. The quasi-rent is:

\[
Q=140-90=50\text{ ten-thousand CNY}
\]

If the probability of later renegotiation is 40%, the expected hold-up loss is:

\[
H=0.4\times50=20\text{ ten-thousand CNY}
\]

For governance costs, let market governance be \(M(k)=8+0.6k\) and hierarchy governance be \(G(k)=38+0.2k\), both in ten-thousand CNY, with \(k\) an index from 0 to 100. Setting them equal:

\[
k^*=\frac{38-8}{0.6-0.2}=75
\]

| Specificity index | Market governance cost (CNY) | Hierarchy governance cost (CNY) | Lower-cost mode |
| ---: | ---: | ---: | --- |
| 50 | 380,000 | 480,000 | Market |
| 90 | 620,000 | 560,000 | Internal hierarchy |

At \(k=50\), market governance costs CNY 380,000 and hierarchy costs CNY 480,000; at \(k=90\), market costs CNY 620,000 and hierarchy costs CNY 560,000. The threshold is near 75. These numbers are teaching assumptions, not the financial statements of a particular firm.

For contract remedies, let damages be CNY 300,000, enforcement probability 60% and litigation cost CNY 80,000:

\[
E=0.6×30-8=10\text{ ten-thousand CNY}
\]

Expected net recovery is CNY 100,000, so suing is worthwhile. If enforcement probability falls to 20%, \(E=0.2×30-8=-2\) ten-thousand CNY and litigation is not worthwhile; the contract then needs guarantees, arbitration or relational governance to supplement enforcement.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-contract-mech-title fig-contract-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-contract-mech-title">Mechanism chain from specific assets to governance mode</title>
    <desc id="fig-contract-mech-desc">Specific investment creates quasi-rent, quasi-rent creates hold-up risk, and hold-up risk raises market governance cost; beyond the threshold, internal hierarchy is cheaper. Teaching mechanism.</desc>
    <rect x="14" y="44" width="132" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Specific investment</text>
    <text x="26" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Serves one relationship</text>
    <text x="26" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Low value elsewhere</text>
    <rect x="164" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Quasi-rent</text>
    <text x="176" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Value here 140</text>
    <text x="176" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Next best 90</text>
    <rect x="314" y="44" width="132" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="326" y="68" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Hold-up risk</text>
    <text x="326" y="90" font-size="10" fill="var(--muted)" font-family="inherit">Probability 40%</text>
    <text x="326" y="108" font-size="10" fill="var(--muted)" font-family="inherit">Expected loss 20</text>
    <line x1="146" y1="83" x2="164" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="83" x2="314" y2="83" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Market governance cost rises: contracting, monitoring and hold-up</text>
    <text x="28" y="192" font-size="10" fill="var(--muted)" font-family="inherit">M(k)=8+0.6k; higher specificity makes market cooperation harder to lock in.</text>
    <rect x="14" y="220" width="432" height="54" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="244" font-size="10.5" fill="var(--text)" font-family="inherit">Beyond the threshold, hierarchy: G(k)=38+0.2k</text>
    <text x="28" y="264" font-size="10" fill="var(--muted)" font-family="inherit">Threshold k*=75; internal command replaces repeated bargaining but adds bureaucracy.</text>
  </svg>
  <figcaption>Figure 1: Mechanism chain from specific assets to governance mode. Specific investment creates quasi-rent and hold-up risk; higher specificity raises market governance cost, and beyond the threshold internal hierarchy is cheaper. Teaching mechanism, with assumed numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-contract-example-title fig-contract-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-contract-example-title">Market versus hierarchy cost example</title>
    <desc id="fig-contract-example-desc">At specificity index 50, market cost is CNY 380,000 and hierarchy cost is CNY 480,000; at index 90, market cost is CNY 620,000 and hierarchy cost is CNY 560,000; the threshold is near 75. Units: CNY; teaching example.</desc>
    <rect x="14" y="40" width="432" height="42" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="66" font-size="10.5" fill="var(--text)" font-family="inherit">Cost functions: M(k)=8+0.6k; G(k)=38+0.2k; units: CNY</text>
    <rect x="14" y="96" width="204" height="122" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Specificity index 50</text>
    <text x="28" y="144" font-size="10" fill="var(--muted)" font-family="inherit">Market: CNY 380,000</text>
    <text x="28" y="164" font-size="10" fill="var(--muted)" font-family="inherit">Hierarchy: CNY 480,000</text>
    <text x="28" y="184" font-size="10" fill="var(--text)" font-family="inherit">Market is lower; choose market</text>
    <rect x="242" y="96" width="204" height="122" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Specificity index 90</text>
    <text x="256" y="144" font-size="10" fill="var(--muted)" font-family="inherit">Market: CNY 620,000</text>
    <text x="256" y="164" font-size="10" fill="var(--muted)" font-family="inherit">Hierarchy: CNY 560,000</text>
    <text x="256" y="184" font-size="10" fill="var(--text)" font-family="inherit">Hierarchy is lower; internalize</text>
    <text x="60" y="250" font-size="10" fill="var(--muted)" font-family="inherit">The two cost lines meet near specificity 75; below 75 use the market, above 75 use hierarchy.</text>
    <text x="60" y="274" font-size="10" fill="var(--muted)" font-family="inherit">Units: CNY and an index; teaching assumptions, not firm accounts.</text>
  </svg>
  <figcaption>Figure 2: Market versus hierarchy cost example. At specificity 50, market costs CNY 380,000 and hierarchy CNY 480,000; at specificity 90, market costs CNY 620,000 and hierarchy CNY 560,000; the threshold is near 75. Units: CNY; numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-contract-compare-title fig-contract-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-contract-compare-title">Organizational comparison under low and high specificity</title>
    <desc id="fig-contract-compare-desc">Low-specificity transactions suit spot markets and short contracts, with low bargaining cost and easy exit; high-specificity transactions suit long contracts or internalization to reduce hold-up and renegotiation. Teaching comparison.</desc>
    <rect x="14" y="38" width="204" height="160" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Low specificity</text>
    <text x="28" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">Standard parts, generic software, short services</text>
    <rect x="32" y="104" width="168" height="34" rx="5" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="44" y="126" font-size="9.8" fill="var(--text)" font-family="inherit">Spot market: flexible, low bargaining cost</text>
    <rect x="32" y="146" width="168" height="34" rx="5" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="44" y="168" font-size="9.8" fill="var(--text)" font-family="inherit">Short contract: renew by batch</text>
    <text x="28" y="192" font-size="9.6" fill="var(--muted)" font-family="inherit">Low hold-up risk, easy exit.</text>
    <rect x="242" y="38" width="204" height="160" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="62" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">High specificity</text>
    <text x="256" y="84" font-size="9.6" fill="var(--muted)" font-family="inherit">Custom moulds, dedicated pipelines, specialized skills</text>
    <rect x="260" y="104" width="168" height="34" rx="5" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="272" y="126" font-size="9.8" fill="var(--text)" font-family="inherit">Long contract: guarantees, arbitration, relational governance</text>
    <rect x="260" y="146" width="168" height="34" rx="5" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="272" y="168" font-size="9.8" fill="var(--text)" font-family="inherit">Internalization: command, budget, unified ownership</text>
    <text x="256" y="192" font-size="9.6" fill="var(--muted)" font-family="inherit">High hold-up risk, stronger governance needed.</text>
    <rect x="14" y="238" width="432" height="58" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="262" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Comparison dimensions: specificity, contract gaps, enforcement cost, bargaining power</text>
    <text x="28" y="282" font-size="10" fill="var(--muted)" font-family="inherit">No organizational form is cheapest for every transaction; the threshold moves with transaction characteristics.</text>
  </svg>
  <figcaption>Figure 3: Organizational comparison under low and high specificity. Low specificity suits spot markets and short contracts; high specificity suits long contracts, guarantees and arbitration, or internalization. Teaching comparison, not advice for a specific firm.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-contract-boundary-title fig-contract-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-contract-boundary-title">Six conditions for the organizational boundary</title>
    <desc id="fig-contract-boundary-desc">Check whether specificity is measurable, how large contract gaps are, whether courts enforce remedies, whether bargaining power is symmetric, whether reputation can substitute for contracts and whether the organization has goals beyond profit; changing any one alters the market-versus-hierarchy comparison. Teaching boundary list.</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. Is specificity measurable? Subjective specificity lacks a reliable scale</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. How large are contract gaps? Fast technology and demand shifts widen them</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. Can remedies be enforced? Enforcement probability and litigation cost matter</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. Is bargaining power symmetric? Dependence changes the split of quasi-rent</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. Can reputation replace contracts? Only with durable relationships and information</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. Is profit the only goal? Cooperatives and non-profits carry other governance costs</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">All six change the conclusion; the boundary is not a one-time choice and moves with technology and relationships.</text>
  </svg>
  <figcaption>Figure 4: Six conditions for the organizational boundary. Specificity measurement, contract gaps, remedy enforcement, bargaining power, reputation and organizational goals change the market-versus-hierarchy comparison. Teaching boundary list, not legal advice.</figcaption>
</figure>

## Common mistakes

**"Internalization always saves transaction costs."** Internalization turns external bargaining into internal command but adds budgeting, personnel, coordination and agency costs. It is cheaper only when specificity is high enough that market hold-up losses exceed bureaucratic costs[1].

**"A damages clause is enforceable because it is written."** A damages clause is only a paper right; when enforcement probability is low, litigation is costly or the counterparty has no attachable assets, expected recovery can be negative[2].

**"Cooperatives have no transaction costs."** Cooperatives replace capital control with member control and may reduce some hold-up, but member heterogeneity, decision procedures and financing constraints create another set of governance costs[3].

### Decision sheet: Transaction costs and asset specificity, Quasi-rent, hold-up and contract remedies and Organizational boundaries among market, contract and hierarchy on one table

This sheet does not repeat the definition of “>-”. It puts “Transaction costs and asset specificity”, “Quasi-rent, hold-up and contract remedies” and “Organizational boundaries among market, contract and hierarchy” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Transaction costs and asset specificity would move Organizational boundaries among market, contract and hierarchy? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Transaction costs and asset specificity first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Transaction costs and asset specificity and Quasi-rent, hold-up and contract remedies? “"Internalization always saves transaction costs."” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Quasi-rent, hold-up and contract remedies to Organizational boundaries among market, contract and hierarchy. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-047: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-047: Write the refutation. If Transaction costs and asset specificity rises and Organizational boundaries among market, contract and hierarchy does not move as expected, Quasi-rent, hold-up and contract remedies may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-047: Bring the institution back. Transaction costs and asset specificity is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-047: If only one line can survive, keep the threshold for Organizational boundaries among market, contract and hierarchy: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-047: This sheet is not a one-off exercise. Whenever a new number appears, return to the Transaction costs and asset specificity or Organizational boundaries among market, contract and hierarchy cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-047: When archiving the sheet for “>-”, write the Transaction costs and asset specificity and Organizational boundaries among market, contract and hierarchy headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-047: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-031 Law, Organizations and Comparative Economies**: the parent article provides the overall framework of legal incentives, organizations and institutional comparison; this article turns specific assets, quasi-rent, contract remedies and organizational boundaries into a calculable ledger.
- **ECO-034 Information Asymmetry, Signaling and Mechanism Design**: part of the hold-up problem comes from asymmetric information and unobservable investment; mechanism design can supply signals, collateral and staged contracts.
- **ECO-041 Tariffs, Quotas and Trade Agreements**: cross-border contracts and trade agreements also face commitment and enforcement problems, but states have no higher court with unified jurisdiction, so remedies differ.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: what is the difference between quasi-rent and profit? Why does a specific asset expose the investor to hold-up?
2. Calculation: a specific investment is worth CNY 1.8 million in the current relationship and CNY 1.2 million in the next-best use, with a 30% renegotiation probability. What are the quasi-rent and expected hold-up loss? If the probability falls to 15%, what is the loss?
3. Conditions: a firm plans to internalize a supplier. List three conditions to check first and explain why "high transaction cost" alone does not prove that internalization is better.
4. In 100 words, state the core metric in "Contracts, Specific Assets, and Organizational Boundaries: A Price Account of Transaction Costs", including its denominator and unit.
5. Write "Transaction costs and asset specificity" and "Quasi-rent, hold-up and contract remedies" as observable variables and name the time gap between them.
6. Find one rule change in "Organizational boundaries among market, contract and hierarchy" and explain how it changes sample coverage.
7. In "Contracts, Specific Assets and Organizational Boundaries: A Transaction-Cost Ledger": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Contracts, Specific Assets and Organizational Boundaries: A Transaction-Cost Ledger": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Contracts, Specific Assets and Organizational Boundaries: A Transaction-Cost Ledger": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Source comparison.** Compare source [1], Transaction-Cost Economics: The Governance of Contractual Relations, with source [2] on the same event: how do their definitions, periods or emphases differ, and which difference would change your judgment?
11. **Transfer.** Apply the mechanism of "Transaction costs and asset specificity" from "Contracts, Specific Assets and Organizational Boundaries: A Transaction-Cost Ledger" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
12. **Source check (advanced).** In "Contracts, Specific Assets and Organizational Boundaries: A Transaction-Cost Ledger", which claim does registered core source [1] ("Transaction-Cost Economics: The Governance of Contractual Relations") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-031 Law, Organizations and Comparative Economies: the parent article provides the overall framework of legal incentives, organizations and institutional comparison; this article turns specific assets, quasi-rent, co…. Using the core concepts of "Contracts, Specific Assets and Organizational Boundaries: A Transaction-Cost Ledger", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is Journal of Law and Economics 22(2), University of Chicago Press, "Transaction-Cost Economics: The Governance of Contractual Relations" (https://doi.org/10.1086/466942, accessed 2026-11-24), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-031 Law, Organizations and Comparative Economies: the parent article provides the overall framework of legal incentives, organizations and institutional comparison; this article turns specific assets, quasi-rent, contract remedies and…. In light of the article's core idea: A transaction cost is the cost of finding a counterparty, negotiating terms, monitoring performance and resolving disputes.  Also state the boundary or counterexample: "Internalization always saves transaction costs." Internalization turns external bargaining into internal command but adds budgeting, personnel, coordination and agency costs.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-047-01"></div>

<div data-photo="PH-ECO-047-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] Journal of Law and Economics 22(2), University of Chicago Press | Used to check that transaction-cost economics places asset specificity, opportunism and governance structures in one framework, and distinguishes market, hybrid and hierarchy governance; the quasi-rent, hold-up probability and cost functions are this article’s teaching exposition. |
| [2] World Bank | Used to check that effective governance requires credible commitment, coordination and cooperation, and that the role of law depends on power relations, enforcement capacity and social norms; no country’s judicial efficiency is presented as a statistic. |
| [3] International Cooperative Alliance | Used to check that a cooperative is a voluntarily united, jointly owned and democratically controlled enterprise, and that member control differs from capital control; the text does not present cooperatives as having no governance costs. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Net foreign assets (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Net investment in nonfinancial assets (current LCU)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Net investment in nonfinancial assets (% of GDP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Prevalence of anemia among women of reproductive age (% of women ages 15-49)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Prevalence of anemia among children (% of children ages 6-59 months)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. Oliver E. Williamson, *Transaction-Cost Economics: The Governance of Contractual Relations*, *Journal of Law and Economics* 22(2), 1979. https://doi.org/10.1086/466942
2. World Bank, *World Development Report 2017: Governance and the Law*. https://www.worldbank.org/en/publication/wdr2017
3. International Cooperative Alliance, *Cooperative Identity, Values & Principles*. https://www.ica.coop/en/cooperatives/cooperative-identity
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Net foreign assets (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/FM.AST.NFRG.CN> (accessed 2026-12-19)
8. World Bank. *Net investment in nonfinancial assets (current LCU) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.NFN.TOTL.CN> (accessed 2026-12-19)
9. World Bank. *Net investment in nonfinancial assets (% of GDP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GC.NFN.TOTL.GD.ZS> (accessed 2026-12-19)
10. World Bank. *Prevalence of anemia among women of reproductive age (% of women ages 15-49) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.ANM.ALLW.ZS> (accessed 2026-12-19)
11. World Bank. *Prevalence of anemia among children (% of children ages 6-59 months) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.ANM.CHLD.ZS> (accessed 2026-12-19)
