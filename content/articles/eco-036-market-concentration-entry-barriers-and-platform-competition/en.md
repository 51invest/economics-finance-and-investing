---
lang: en
title: 'Market Concentration, Entry Barriers and Platform Competition'
slug: market-concentration-entry-barriers-and-platform-competition
summary: >-
  Market concentration describes how shares are distributed, entry barriers
  describe why new rivals struggle to enter, and platform competition adds
  network effects, multi-homing and switching costs to the same picture. High
  concentration does not automatically mean high prices, and low concentration
  does not automatically mean effective competition; market boundaries, entry
  conditions and actual conduct matter.
---


> By the end of this article, you can calculate HHI, explain how a merger changes concentration, and judge why a high share is not the same as market power.

## Definition

**Market concentration** measures how much of a market a few firms hold, often with the **HHI** (Herfindahl-Hirschman Index) or **CR4** (combined share of the top four). **Barriers to entry** are the cost, legal or network obstacles that a new firm faces [2]. **Market power** is the ability to keep prices above competitive levels without losing too many customers.

Platform competition also depends on **network effects**, **multi-homing** and **switching costs**. More users can make a platform more valuable to users on the other side; merchants can join several platforms; moving social connections, reviews and historical data can change how hard entry is.

## Intuition

Suppose four firms have shares of 40%, 30%, 20% and 10%. HHI is the sum of squared percentage shares: `1600 + 900 + 400 + 100 = 3000`. If four firms each held 25%, HHI would be `4 × 625 = 2500`. The more uneven the shares, the higher the HHI.

But a high HHI does not prove high prices. If new entrants appear every year, customers can switch cheaply and import capacity is ample, incumbents may still be afraid to raise prices. Conversely, a low HHI does not rule out market power: firms may coordinate through transparent pricing, common channels or tacit understandings. HHI is a screen, not a conclusion [1].

## Formal expression

HHI is the sum of squared percentage market shares:

`HHI = Σ s_i²`, where `s_i` is firm i's percentage share and the index runs from 0 to 10,000.

The change from a merger is:

`ΔHHI = (s_a + s_b)² − s_a² − s_b² = 2 s_a s_b`

where `s_a` and `s_b` are the merging firms' shares. The U.S. Department of Justice and Federal Trade Commission Horizontal Merger Guidelines treat HHI below 1,500 as unconcentrated, 1,500–2,500 as moderately concentrated and above 2,500 as highly concentrated; these thresholds are screening points, not legal conclusions [1].

Market power is often summarized by the Lerner index:

`L = (P − MC) / P`

A larger `L` means a higher price relative to marginal cost. But `L` depends on estimating marginal cost; accounting cost, capital cost and risk adjustments can change the result.

Entry can be written as:

`entry return = sustainable profit after entry − sunk entry cost − competitive loss after entry`

Entry occurs only when the entrant expects a positive return and can overcome legal, capital, technical and network barriers.

## When it applies

1. **Define the relevant market first.** Product substitutability, geography and customer group change HHI completely; a whole-industry share is not a relevant-market share [1].
2. **Shares must reflect competitive constraints.** A high share with thin margins, excess capacity or open imports may not imply matching market power.
3. **Separate structure from conduct.** HHI is a structural measure; price coordination, exclusivity and predatory pricing need separate evidence.
4. **Analyze platforms as multi-sided markets.** Counting users on one side only ignores merchants, advertisers and developers; network effects can raise efficiency and exclusion at the same time.
5. **Merger thresholds are not verdicts.** Low-HHI mergers usually raise fewer concerns, while high-HHI mergers need more review, but neither is automatically unlawful [1].

## Worked example

Suppose five firms have shares of 35%, 25%, 20%, 12% and 8% (teaching assumptions):

`HHI = 35² + 25² + 20² + 12² + 8² = 1225 + 625 + 400 + 144 + 64 = 2458`

That is moderately concentrated. If the second and fourth firms merge, the combined share is 37%, and the new HHI is:

`2458 + 2 × 25 × 12 = 2458 + 600 = 3058`

The increase of 600 points moves the market into the highly concentrated range. If prices do not change after the merger, switching costs are low and capacity is ample, regulators may still see enough competitive constraint. If the merger removes the only price challenger, deeper review is warranted.

Now consider a platform. It has 60% of users, but 70% of merchants also use a second platform and 40% of users multi-home. The user share is high, yet merchant-side multi-homing limits the platform's ability to raise merchant fees. If an exclusivity clause cuts merchant multi-homing to 15%, the same user share may support stronger market power.

All numbers are teaching assumptions, not real market data.

## Figure

<figure>
  <svg role="img" aria-labelledby="fig-conc-mech-title-en fig-conc-mech-desc-en" viewBox="0 0 440 280" width="100%">
    <title id="fig-conc-mech-title-en">The transmission chain from concentration to market power, and its breaks</title>
    <desc id="fig-conc-mech-desc-en">Shares feed into HHI, then pass through market scope, entry difficulty and conduct evidence before market power may appear. Arrows show the order of analysis, not automatic causation. The illustrative numbers are 40%, 30%, 20% and 10%, giving HHI 3000.</desc>
    <rect x="22" y="48" width="96" height="54" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="152" y="48" width="96" height="54" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="282" y="48" width="130" height="54" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="70" font-size="11" fill="var(--text)" font-family="inherit">share distribution</text>
    <text x="40" y="88" font-size="10" fill="var(--muted)" font-family="inherit">40/30/20/10%</text>
    <text x="170" y="70" font-size="11" fill="var(--text)" font-family="inherit">HHI</text>
    <text x="170" y="88" font-size="10" fill="var(--muted)" font-family="inherit">3000 points</text>
    <text x="186" y="112" font-size="10" fill="var(--accent)" font-family="inherit" text-anchor="middle">transmission</text>
    <text x="300" y="70" font-size="11" fill="var(--text)" font-family="inherit">market power?</text>
    <text x="300" y="88" font-size="10" fill="var(--muted)" font-family="inherit">depends on constraints</text>
    <g stroke="var(--accent)" stroke-width="1.8" fill="none">
      <line x1="118" y1="75" x2="152" y2="75"></line>
      <line x1="248" y1="75" x2="282" y2="75"></line>
      <path d="M 264 75 l 8 -8 M 264 75 l 8 8"></path>
    </g>
    <rect x="22" y="134" width="390" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="158" font-size="11" fill="var(--text)" font-family="inherit">Break 1: is the relevant market defined too broadly or narrowly?</text>
    <rect x="22" y="184" width="390" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="208" font-size="11" fill="var(--text)" font-family="inherit">Break 2: do entry, imports or multi-homing constrain the firms?</text>
    <rect x="22" y="234" width="390" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="258" font-size="11" fill="var(--text)" font-family="inherit">Break 3: is there evidence of coordination, exclusivity or predation?</text>
  </svg>
  <figcaption>Figure 1: the mechanism chain from concentration to market power: shares → HHI → market scope → entry difficulty → conduct evidence. Arrows show the order of analysis, not automatic causation; HHI 3000 is illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-hhi-title-en fig-hhi-desc-en" viewBox="0 0 440 280" width="100%">
    <title id="fig-hhi-title-en">HHI worked example: five shares and a merger</title>
    <desc id="fig-hhi-desc-en">Five firms have shares of 35%, 25%, 20%, 12% and 8%, giving HHI 2458. If the second and fourth firms merge, the combined share is 37%, HHI rises to 3058, an increase of 600 points. Bar height follows the shares; values are teaching assumptions.</desc>
    <line x1="70" y1="210" x2="410" y2="210" stroke="var(--border)" stroke-width="1.5"></line>
    <g fill="var(--accent)" opacity="0.82">
      <rect x="84" y="76" width="42" height="134" rx="3"></rect>
      <rect x="146" y="114" width="42" height="96" rx="3"></rect>
      <rect x="208" y="134" width="42" height="76" rx="3"></rect>
      <rect x="270" y="164" width="42" height="46" rx="3"></rect>
      <rect x="332" y="180" width="42" height="30" rx="3"></rect>
    </g>
    <g fill="var(--text)" font-size="10.5" font-family="inherit" text-anchor="middle">
      <text x="105" y="68">35%</text>
      <text x="167" y="106">25%</text>
      <text x="229" y="126">20%</text>
      <text x="291" y="156">12%</text>
      <text x="353" y="172">8%</text>
      <text x="105" y="228">A</text>
      <text x="167" y="228">B</text>
      <text x="229" y="228">C</text>
      <text x="291" y="228">D</text>
      <text x="353" y="228">E</text>
    </g>
    <text x="20" y="26" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">HHI = 1225 + 625 + 400 + 144 + 64 = 2458</text>
    <text x="20" y="48" font-size="11" fill="var(--gold)" font-family="inherit">B + D merger: 2458 + 2 × 25 × 12 = 3058 (+600)</text>
    <text x="70" y="252" font-size="10" fill="var(--muted)" font-family="inherit">share (%); bar height in percentage points; teaching assumptions</text>
  </svg>
  <figcaption>Figure 2: HHI worked example. Shares of 35/25/20/12/8% give HHI 2458; merging B and D raises it to 3058, a gain of 600 points. Teaching assumptions, not real market data.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-conc-compare-title-en fig-conc-compare-desc-en" viewBox="0 0 440 300" width="100%">
    <title id="fig-conc-compare-title-en">Four comparisons of concentration and market power</title>
    <desc id="fig-conc-compare-desc-en">Four combinations: high HHI with high prices, high HHI with low prices, low HHI with high prices, and low HHI with low prices. Concentration is only a structural screen; prices, entry and switching costs determine the actual constraint. The table is illustrative.</desc>
    <rect x="22" y="44" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="70" font-size="11" fill="var(--text)" font-family="inherit">High HHI + high prices: possible market power; check entry and conduct</text>
    <rect x="22" y="96" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="122" font-size="11" fill="var(--text)" font-family="inherit">High HHI + low prices: possible excess capacity, open imports or rivalry</text>
    <rect x="22" y="148" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="174" font-size="11" fill="var(--text)" font-family="inherit">Low HHI + high prices: possible coordination, channel control or narrow market</text>
    <rect x="22" y="200" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="226" font-size="11" fill="var(--text)" font-family="inherit">Low HHI + low prices: competitive, but check quality and innovation</text>
    <text x="22" y="274" font-size="10.5" fill="var(--muted)" font-family="inherit">The four cells are illustrative; HHI is not a direct measure of prices or welfare.</text>
  </svg>
  <figcaption>Figure 3: comparison of concentration and market power in four cases. High HHI can coexist with low prices, and low HHI with high prices; the four combinations are illustrative.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-platform-boundary-title-en fig-platform-boundary-desc-en" viewBox="0 0 440 310" width="100%">
    <title id="fig-platform-boundary-title-en">Boundary conditions for platform competition analysis</title>
    <desc id="fig-platform-boundary-desc-en">Four questions come first: is the market multi-sided, can users and merchants multi-home, can network effects be bypassed, and are switching costs high? Counting only one side or ignoring multi-homing can make HHI overstate or understate market power. Illustrative teaching model, not a legal judgment.</desc>
    <rect x="20" y="42" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="70" font-size="11" fill="var(--text)" font-family="inherit">1. Is the market single-sided or multi-sided?</text>
    <rect x="20" y="98" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="126" font-size="11" fill="var(--text)" font-family="inherit">2. Can users and merchants multi-home?</text>
    <rect x="20" y="154" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="182" font-size="11" fill="var(--text)" font-family="inherit">3. Can compatibility or interoperability bypass network effects?</text>
    <rect x="20" y="210" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="238" font-size="11" fill="var(--text)" font-family="inherit">4. Do switching costs lock in users and data?</text>
    <text x="20" y="286" font-size="10.5" fill="var(--muted)" font-family="inherit">Shares translate into durable market power only when all four point the same way.</text>
  </svg>
  <figcaption>Figure 4: boundary conditions for platform analysis: multi-sidedness, multi-homing, bypassable network effects and switching costs. Illustrative four-point check, not legal or investment advice.</figcaption>
</figure>

## Common mistakes

**“An HHI above 2,500 means monopoly.”** 2,500 is a review screen, not a legal verdict; market definition, entry, conduct and efficiencies still matter [1].

**“A high share is market power.”** A high share can come from lower prices or a better product. If margins are thin, customers switch easily and imports are open, the ability to raise price is limited.

**“A bigger platform has stronger network effects, so it is always anticompetitive.”** Network effects can improve matching and can also create entry barriers. Multi-homing, interoperability and exclusivity determine the outcome.

**“A merger is only about the post-merger HHI.”** Also examine the HHI increase, the competitive constraint removed, entry difficulty and efficiency offsets; a move from 2,400 to 2,600 can matter even when the level looks familiar [1].

### Decision sheet: Market concentration and HHI, Barriers to entry and Platform competition and network effects on one table

This sheet does not repeat the definition of “Market Concentration, Entry Barriers and Platform Competition”. It puts “Market concentration and HHI”, “Barriers to entry” and “Platform competition and network effects” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Market concentration and HHI would move Platform competition and network effects? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Market concentration and HHI first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Market concentration and HHI and Barriers to entry? ““An HHI above 2,500 means monopoly.”” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Barriers to entry to Platform competition and network effects. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-036: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-036: Write the refutation. If Market concentration and HHI rises and Platform competition and network effects does not move as expected, Barriers to entry may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-036: Bring the institution back. Market concentration and HHI is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-036: If only one line can survive, keep the threshold for Platform competition and network effects: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-036: This sheet is not a one-off exercise. Whenever a new number appears, return to the Market concentration and HHI or Platform competition and network effects cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-036: When archiving the sheet for “Market Concentration, Entry Barriers and Platform Competition”, write the Market concentration and HHI and Platform competition and network effects headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-036: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Boundary case: Why can a high-share platform still face competitive constraints?

Five firms hold shares of 35%, 25%, 20%, 12% and 8%, giving an HHI of 2,458. If the second and fourth merge into a 37% share, the HHI becomes 2,458 + 2 × 25 × 12 = 3,058, a 600-point increase. Suppose a platform has a 60% user share, but 70% of merchants also sell on a second platform; merchant multi-homing limits the platform's ability to raise merchant fees. If exclusivity clauses cut multi-homing to 15%, the same user share may support greater market power. Conversely, if prices fall 3% after a merger, switching costs are low and capacity is ample, a higher HHI does not prove harm.

The conclusion reverses when share and behaviour diverge: a high share with low-cost multi-homing, or a new entrant reaching 10% within a year, means concentration alone cannot decide the case. The boundary is that HHI describes the distribution of shares, entry barriers describe whether rivals can enter, and platform competition also depends on multi-homing, switching costs and exclusivity. The three are not substitutes.

All numbers are teaching assumptions, not market data.

## Related

- **ECO-009 Competition and Monopoly** covers four market structures and pricing conduct; this article separates concentration, entry barriers and platform factors.
- **MKT-005 Market Microstructure** shows that market share is not liquidity or trading cost; order-book structure changes actual competition.
- **RES-013 Regression and Econometrics** explains why estimating the effect of HHI on prices requires handling market definition, endogenous entry and simultaneity.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Four firms have shares of 40%, 30%, 20% and 10%. Calculate HHI. If the last two merge, calculate the new HHI and ΔHHI.
2. A market has HHI 2,800, but imports are 35% of consumption and average switching cost is zero. Explain why high prices cannot be inferred directly.
3. A platform has 55% of users and an 80% merchant multi-homing rate. If an exclusivity clause cuts multi-homing to 20%, analyze how market power could change.
4. In 100 words, state the core metric in "Market concentration, entry barriers and platform competition", including its denominator and unit.
5. Write "Market concentration and HHI" and "Barriers to entry" as observable variables and name the time gap between them.
6. Find one rule change in "Platform competition and network effects" and explain how it changes sample coverage.
7. In "Market Concentration, Entry Barriers and Platform Competition": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Market Concentration, Entry Barriers and Platform Competition": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Market Concentration, Entry Barriers and Platform Competition": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Review checklist.** Design a three-item review checklist for this article: one item checks a date or unit, one checks whether the source on "Market concentration and HHI" really supports the sentence, and one checks whether a counterfactual is falsifiable.
11. **Misreading repair.** Choose one common misreading about "Market concentration and HHI" from the boundaries section, and show with a counterexample or an order-of-magnitude estimate why it fails.
12. **Source check (advanced).** In "Market Concentration, Entry Barriers and Platform Competition", which claim does registered core source [1] ("Horizontal Merger Guidelines, Appendix A: Herfindahl-Hirschman Index") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-009 Competition and Monopoly covers four market structures and pricing conduct; this article separates concentration, entry barriers and platform factors. Using the core concepts of "Market Concentration, Entry Barriers and Platform Competition", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is U.S. Department of Justice; Federal Trade Commission, "Horizontal Merger Guidelines, Appendix A: Herfindahl-Hirschman Index" (https://www.justice.gov/atr/horizontal-merger-guidelines-08192010, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-009 Competition and Monopoly covers four market structures and pricing conduct; this article separates concentration, entry barriers and platform factors. In light of the article's core idea: Market concentration measures how much of a market a few firms hold, often with the HHI (Herfindahl-Hirschman Index) or CR4 (combined share of the top four).  Also state the boundary or counterexample: Define the relevant market first.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-036-01"></div>

<div data-photo="PH-ECO-036-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] U.S. Department of Justice; Federal Trade Commission | Used to check the HHI formula, the change in HHI from a merger and the 1,500/2,500 screening ranges; the text states that these thresholds are not legal conclusions. |
| [2] OpenStax | Used to check the main types of entry barriers, including legal, resource, technical, scale and network obstacles; a high share is not written as monopoly. |
| [3] Federal Trade Commission | Used to check the framework for network effects, multi-homing, switching costs, exclusivity and acquisitions of nascent competitors in digital platform competition; platform size alone is not written as unlawful. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Air transport, passengers carried” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “B-READY: Business Entry: Overall Score” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “B-READY: Business Entry Pillar 1: Quality of Regulations for Business Entry” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “B-READY: Business Entry Pillar 3: Operational Efficiency of Business Entry” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Official Moderate Poverty Rate- Rural” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Employees-Top 60 Percent (%), Male” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. U.S. Department of Justice and Federal Trade Commission, *Horizontal Merger Guidelines*, Appendix A: Herfindahl-Hirschman Index. https://www.justice.gov/atr/horizontal-merger-guidelines-08192010
2. OpenStax, *Principles of Economics 3e*, 9.1 How Monopolies Form: Barriers to Entry. https://openstax.org/books/principles-economics-3e/pages/9-1-how-monopolies-form-barriers-to-entry
3. Federal Trade Commission, *Competition in Digital Technology Markets: Examining Acquisitions of Nascent or Potential Competitors by Digital Platforms*. https://search.ftc.gov/system/files/documents/public_statements/1545208/p180101_testimony_-_acquisitions_of_nascent_or_potential_competitors_by_digital_platforms.pdf
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Air transport, passengers carried — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IS.AIR.PSGR> (accessed 2026-12-19)
8. World Bank. *B-READY: Business Entry: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.OS> (accessed 2026-12-19)
9. World Bank. *B-READY: Business Entry Pillar 1: Quality of Regulations for Business Entry — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.P1> (accessed 2026-12-19)
10. World Bank. *B-READY: Business Entry Pillar 3: Operational Efficiency of Business Entry — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.P3> (accessed 2026-12-19)
11. World Bank. *Official Moderate Poverty Rate- Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.Ofcl> (accessed 2026-12-19)
12. World Bank. *Employees-Top 60 Percent (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employee.T60> (accessed 2026-12-19)
