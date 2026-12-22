---
lang: en
title: >-
  Defaults, Nudges and Public Services: Effects and Limits of Behavioral
  Interventions
slug: defaults-nudges-public-services
summary: >-
  Defaults and reminders can raise participation in public services, but effects
  found in a trial are not the effects that survive scale-up. Put average
  treatment effect, unit cost, sample size, persistence and spillovers on one
  ledger to judge whether an intervention is worth scaling or only works in a
  small setting.
---


## Definition

**Choice architecture** is how options are presented: defaults, ordering, wording, deadlines and administrative steps all shape choices even when the options themselves are unchanged. A **default** is the option that applies when a user does not actively choose; a **nudge** changes behavior at low cost without restricting choice[1][2]. A **randomized controlled trial (RCT)** assigns subjects randomly to treatment and control groups to estimate a causal effect; the **average treatment effect (ATE)** is the difference in mean outcomes between treated and control units; a **conditional average treatment effect (CATE)** splits that effect by group, place or context[1][3].

Evaluating a behavioral intervention is not just about "how much did participation rise". It also asks who the additional participants are, the cost per additional participant, whether the effect persists, whether it crowds out other behavior, and whether it replicates elsewhere.

## Intuition

People do not calculate every decision. Faced with forms, queues and complex options, many follow the preset, postpone, or simply do nothing. A default changes the consequence of inaction from "not enrolled" to "enrolled", so participation can rise quickly. A reminder letter brings the task back into attention, so it can help with procrastination.

But defaults and reminders are not magic. A default may enroll people who are not well served by the program; a reminder may work mainly on those already inclined to act. Small trials often have more motivated staff, more homogeneous subjects and less contamination, so effects frequently shrink at scale. More importantly, participation is an intermediate outcome: public services ultimately care about actual treatment, error rates and cost, not form submissions.

## Formal expression

Let \(Y_i(1)\) and \(Y_i(0)\) be the outcomes for unit \(i\) under treatment and control. The average treatment effect is:

\[
ATE=E[Y_i(1)-Y_i(0)]
\]

In a randomized trial, it can be estimated by the difference in group means:

\[
\widehat{ATE}=\bar Y_T-\bar Y_C
\]

If the outcome is a participation rate \(p\), with treated rate \(p_1\) and control rate \(p_0\), the participation gain is:

\[
\Delta p=p_1-p_0
\]

Cost per additional participant is:

\[
\text{Cost per extra participant}=\frac{C}{N\Delta p}
\]

where \(C\) is total intervention cost and \(N\) is the number of eligible units. This is closer to the decision-maker's question than "cost per household": how many additional participants did the spending buy?

For a two-arm RCT, to detect an effect \(\delta\) when the outcome standard deviation is \(\sigma\), the approximate sample size per arm at conventional significance and power is:

\[
n_{\text{per arm}}\approx\frac{16\sigma^2}{\delta^2}
\]

The 16 comes from the approximation \(2(1.96+0.84)^2\approx15.7\). It is a planning starting point; attrition, clustering and multiple comparisons must be handled separately (author's assessment).

## Conditions

1. Randomization must be credible. If subjects can select treatment, or staff know assignment and treat groups differently, estimates are biased[1].
2. Outcome measures must be pre-specified. Choosing a favorable metric after the fact is not evidence; participation, completion, actual treatment and error rates can point in different directions[1][3].
3. Scale changes implementation quality, subject composition and cost. A trial effect is not automatically the effect after rollout[2].
4. Default effects may decay over time and may reverse if the default is removed; persistence needs a separate test[2][3].
5. Interventions can spill over: a reminder may mobilize family members, or consume staff time. The unit of analysis must match the spillover range[3].
6. Ethics and consent matter. Automatic enrollment, exploiting cognitive biases and targeting vulnerable groups require transparency and an exit option[1][2].

## Example and calculation

Suppose a public service has 10,000 eligible residents. Under opt-in, participation is 40%, or 4,000 people. Under an opt-out default, participation is 80%, or 8,000 people. The additional participants are:

\[
8{,}000-4{,}000=4{,}000\text{ people}
\]

If redesign and operating cost is 200,000 CNY, cost per additional participant is:

\[
\frac{200{,}000}{4{,}000}=50\text{ CNY per person}
\]

With a reminder letter instead: cost is 5 CNY per household, participation rises 4 percentage points, or \(10{,}000\times0.04=400\) people. Total cost is 50,000 CNY, and cost per additional participant is \(50{,}000\div400=125\) CNY per person. These are teaching assumptions, not actual program data.

For an RCT, baseline participation is 40%, the target effect is 4 percentage points (\(\delta=0.04\)), and the outcome standard deviation is \(\sigma=0.5\). Each arm needs about:

\[
n\approx\frac{16\times0.5^2}{0.04^2}=\frac{4}{0.0016}=2{,}500\text{ people}
\]

or about 5,000 people across both arms. If a cluster trial runs in 20 service sites with 5,000 households each, total sample size is 100,000 households, but effective sample size falls with intra-cluster correlation; power cannot be read directly from 100,000 (author's assessment).

For persistence, suppose the default raises participation from 40% to 80% in year one, a gain of 40 percentage points; three years later it is only 20 percentage points above control, so the effect has halved. For heterogeneity, suppose two equally sized groups show +8 percentage points and 0 points; the average effect is +4 points. Neither number means every group receives the average.

## Figures

<figure>
  <svg role="img" aria-labelledby="fig-nudge-mech-title fig-nudge-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-nudge-mech-title">Mechanism of a default option</title>
    <desc id="fig-nudge-mech-desc">A default sets the consequence of inaction to enrollment and lowers form and decision costs; attention and procrastination shape action; higher participation is then constrained by actual treatment and persistence. Teaching mechanism figure.</desc>
    <rect x="14" y="46" width="128" height="82" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Default setting</text>
    <text x="26" y="92" font-size="10" fill="var(--muted)" font-family="inherit">Inaction = enrolled</text>
    <text x="26" y="110" font-size="10" fill="var(--muted)" font-family="inherit">Simpler forms and steps</text>
    <rect x="166" y="46" width="128" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="178" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Lower decision cost</text>
    <text x="178" y="92" font-size="10" fill="var(--muted)" font-family="inherit">One less choice</text>
    <text x="178" y="110" font-size="10" fill="var(--muted)" font-family="inherit">One less confirmation</text>
    <rect x="318" y="46" width="128" height="82" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="330" y="70" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Participation rises</text>
    <text x="330" y="92" font-size="10" fill="var(--muted)" font-family="inherit">40% → 80%</text>
    <text x="330" y="110" font-size="10" fill="var(--muted)" font-family="inherit">4,000 additional people</text>
    <line x1="142" y1="87" x2="166" y2="87" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="294" y1="87" x2="318" y2="87" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="156" width="432" height="52" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="180" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">But participation is only an intermediate outcome</text>
    <text x="28" y="199" font-size="10" fill="var(--muted)" font-family="inherit">Also check actual treatment, error rates, who is enrolled, and reversal after the default is removed.</text>
    <rect x="14" y="226" width="432" height="50" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="28" y="249" font-size="10.5" fill="var(--text)" font-family="inherit">Mechanism chain: the default changes inaction, then participation</text>
    <text x="28" y="267" font-size="10" fill="var(--muted)" font-family="inherit">It does not persuade everyone; it makes the default path easier to follow.</text>
  </svg>
  <figcaption>Figure 1: Mechanism of a default option. The default changes the consequence of inaction from "not enrolled" to "enrolled", lowering decision cost and raising participation from 40% to 80%; participation is still only an intermediate outcome, so treatment, errors and persistence also matter. Teaching mechanism, with assumed numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-nudge-example-title fig-nudge-example-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-nudge-example-title">Worked example: opt-out default and reminder letters</title>
    <desc id="fig-nudge-example-desc">Among 10,000 residents, opt-in enrolls 4,000 and opt-out 8,000, a gain of 4,000; redesign costs 200,000 CNY, or 50 CNY per extra participant; reminder letters cost 5 CNY per household, raise participation 4 points or 400 people, and cost 125 CNY per extra participant. Units: households, people, CNY; teaching example.</desc>
    <rect x="14" y="34" width="432" height="46" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="53" font-size="10.2" fill="var(--text)" font-family="inherit">Start: 10,000 eligible residents</text>
    <text x="28" y="70" font-size="9.8" fill="var(--muted)" font-family="inherit">opt-in 40% = 4,000; opt-out 80% = 8,000</text>
    <rect x="14" y="96" width="204" height="126" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Opt-out default</text>
    <text x="28" y="144" font-size="10" fill="var(--muted)" font-family="inherit">8,000 enrolled (80%)</text>
    <text x="28" y="166" font-size="10" fill="var(--muted)" font-family="inherit">4,000 additional people</text>
    <text x="28" y="188" font-size="10" fill="var(--muted)" font-family="inherit">Cost 200,000 CNY</text>
    <text x="28" y="208" font-size="10" fill="var(--muted)" font-family="inherit">50 CNY per extra participant</text>
    <rect x="242" y="96" width="204" height="126" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="120" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Reminder letters</text>
    <text x="256" y="144" font-size="10" fill="var(--muted)" font-family="inherit">Participation +4 percentage points</text>
    <text x="256" y="166" font-size="10" fill="var(--muted)" font-family="inherit">400 additional people</text>
    <text x="256" y="188" font-size="10" fill="var(--muted)" font-family="inherit">5 CNY per household, 50,000 CNY total</text>
    <text x="256" y="208" font-size="10" fill="var(--muted)" font-family="inherit">125 CNY per extra participant</text>
    <text x="72" y="252" font-size="10" fill="var(--muted)" font-family="inherit">For the same 10,000 people, cost per extra participant is 50 and 125 CNY respectively.</text>
    <text x="72" y="276" font-size="10" fill="var(--muted)" font-family="inherit">Units: households, people, CNY; teaching assumptions, not program data.</text>
  </svg>
  <figcaption>Figure 2: Worked example of an opt-out default and reminder letters. Among 10,000 residents, opt-in enrolls 4,000 and opt-out 8,000, a gain of 4,000; redesign costs 200,000 CNY, or 50 CNY per extra participant; reminder letters cost 5 CNY per household, raise participation 4 points or 400 people, and cost 125 CNY per extra participant. Units: households, people and CNY; numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-nudge-compare-title fig-nudge-compare-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-nudge-compare-title">Trial, scale-up and three-year effects compared</title>
    <desc id="fig-nudge-compare-desc">A default effect of +40 percentage points in a small RCT may be +30 after scale-up and +20 after three years. Teaching comparison showing decay with scale and time.</desc>
    <rect x="14" y="38" width="432" height="48" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="67" font-size="10.5" fill="var(--text)" font-family="inherit">The same default has different effects at different stages</text>
    <rect x="48" y="118" width="72" height="112" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="184" y="146" width="72" height="84" fill="var(--accent)" opacity="0.55"></rect>
    <rect x="320" y="174" width="72" height="56" fill="var(--accent)" opacity="0.35"></rect>
    <line x1="40" y1="230" x2="420" y2="230" stroke="var(--border)" stroke-width="1"></line>
    <text x="84" y="109" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">+40pp</text>
    <text x="220" y="137" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">+30pp</text>
    <text x="356" y="165" font-size="10" text-anchor="middle" fill="var(--text)" font-family="inherit">+20pp</text>
    <text x="84" y="250" font-size="9.6" text-anchor="middle" fill="var(--muted)" font-family="inherit">Small RCT</text>
    <text x="220" y="250" font-size="9.6" text-anchor="middle" fill="var(--muted)" font-family="inherit">After scale-up</text>
    <text x="356" y="250" font-size="9.6" text-anchor="middle" fill="var(--muted)" font-family="inherit">After three years</text>
    <rect x="14" y="272" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="296" font-size="10" fill="var(--muted)" font-family="inherit">Decay is not automatically failure; separate implementation quality, subject composition and true persistence.</text>
  </svg>
  <figcaption>Figure 3: Trial, scale-up and three-year effects compared. The default effect is +40 percentage points in a small RCT, about +30 after scale-up and +20 after three years; effects decay with scale and time. Teaching comparison, with assumed numbers, not a specific program.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-nudge-boundary-title fig-nudge-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-nudge-boundary-title">Six boundaries of behavioral interventions</title>
    <desc id="fig-nudge-boundary-desc">Check external validity, implementation fidelity, outcome measurement, persistence and spillovers, publication bias, and ethics and consent; any change alters trial effects and scalability. Teaching boundary list.</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. External validity: different subjects, places and service processes may not replicate</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. Implementation fidelity: can staff, training and supervision keep up at scale?</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. Outcome measurement: more enrollment is not better treatment or fewer errors</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. Persistence and spillovers: does the effect decay, crowd out time or mobilize families?</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. Publication bias: publishing only significant results inflates the average effect</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. Ethics and consent: automatic enrollment, bias exploitation and vulnerable groups</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">All six change the conclusion; statistical significance is not grounds for scale-up.</text>
  </svg>
  <figcaption>Figure 4: Six boundaries of behavioral interventions. External validity, implementation fidelity, outcome measurement, persistence and spillovers, publication bias, and ethics and consent change trial effects and scalability; teaching boundary list, not an ethics review or policy template.</figcaption>
</figure>

## Common mistakes

**"Stronger defaults are always better."** Defaults can raise participation, but they can also enroll people poorly served by the program, raise exit costs and undermine autonomy. Legitimacy depends on transparency, an exit option and actual service quality[1][2].

**"A significant RCT means it is ready to scale."** Significance means the effect is unlikely to be zero in this sample and implementation setting. Subject composition, implementation quality and cost change at scale; external validity needs a separate test[2][3].

**"Higher participation is success."** Participation is an intermediate outcome. If participants do not receive treatment, error rates rise, or costs shift to frontline staff, higher enrollment may only move the workload from the form to the counter (author's assessment).

**"The published average effect is the true effect."** Journals are more likely to publish significant results; unpublished null trials bias the visible average upward. Assess publication bias and pre-registration[3].

### Decision sheet: Defaults and choice architecture, RCTs, cost-effectiveness and sample size and Persistence, heterogeneity and scale-up boundaries on one table

This sheet does not repeat the definition of “>-”. It puts “Defaults and choice architecture”, “RCTs, cost-effectiveness and sample size” and “Persistence, heterogeneity and scale-up boundaries” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in Defaults and choice architecture would move Persistence, heterogeneity and scale-up boundaries? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of Defaults and choice architecture first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between Defaults and choice architecture and RCTs, cost-effectiveness and sample size? “"Stronger defaults are always better."” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from RCTs, cost-effectiveness and sample size to Persistence, heterogeneity and scale-up boundaries. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-046: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-046: Write the refutation. If Defaults and choice architecture rises and Persistence, heterogeneity and scale-up boundaries does not move as expected, RCTs, cost-effectiveness and sample size may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-046: Bring the institution back. Defaults and choice architecture is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-046: If only one line can survive, keep the threshold for Persistence, heterogeneity and scale-up boundaries: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-046: This sheet is not a one-off exercise. Whenever a new number appears, return to the Defaults and choice architecture or Persistence, heterogeneity and scale-up boundaries cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-046: When archiving the sheet for “>-”, write the Defaults and choice architecture and Persistence, heterogeneity and scale-up boundaries headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-046: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-030 Behavior, Experiments and Public Services** provides the framework of behavioral economics, experimental methods and service design; this article turns default effects, cost-effectiveness and scale-up limits into an evaluable ledger.
- **RES-015 Research Design and Causal Identification** covers the identification logic, sample size and multiple comparisons that RCTs require.
- **RES-023 External Validity and Replication** explains why trial results travel only when subjects, implementation and context are accounted for, not merely when they are significant.
- **ECO-038 Externalities, Pigouvian Taxes and Cap-and-Trade** reminds us that behavioral interventions can spill over and crowd out, so evaluation should look at net social effects, not only the participant gain.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: which part of choice architecture do defaults, reminder letters and conventional advertising change? Why does higher participation alone not prove success?
2. Calculation: a program has 20,000 eligible people; opt-in participation is 30% and opt-out 55%; redesign costs 500,000 CNY. What is the additional participation and cost per extra participant? If reminder letters raise participation 3 percentage points at 4 CNY per household, what is cost per extra participant?
3. Conditions: an RCT shows reminder letters raise participation 5 percentage points, but the pilot has only 3 service sites and staff are trained directly by the research team. Name three conditions to test before scale-up and explain how each could change the effect.
4. In 100 words, state the core metric in "Default options, nudges, and public services: The effects and boundaries of behavioral interventions", including its denominator and unit.
5. Write "Defaults and choice architecture" and "RCTs, cost-effectiveness and sample size" as observable variables and name the time gap between them.
6. Find one rule change in "Persistence, heterogeneity and scale-up boundaries" and explain how it changes sample coverage.
7. In "Defaults, Nudges and Public Services: Effects and Limits of Behavioral Interventions": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Defaults, Nudges and Public Services: Effects and Limits of Behavioral Interventions": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Defaults, Nudges and Public Services: Effects and Limits of Behavioral Interventions": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Counterfactual arithmetic.** Choose one key parameter in "Defaults, Nudges and Public Services: Effects and Limits of Behavioral Interventions", raise or lower it, rewrite the associated number chain or outcome, and say which registered source justifies the replacement.
11. **Figure reading.** Examine Figure 1, "Mechanism of a default option": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
12. **Source check (advanced).** In "Defaults, Nudges and Public Services: Effects and Limits of Behavioral Interventions", which claim does registered core source [1] ("World Development Report 2015: Mind, Society, and Behavior") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-030 Behavior, Experiments and Public Services provides the framework of behavioral economics, experimental methods and service design; this article turns default effects, cost-effectiveness and scale-up limits into…. Using the core concepts of "Defaults, Nudges and Public Services: Effects and Limits of Behavioral Interventions", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is World Bank, "World Development Report 2015: Mind, Society, and Behavior" (https://www.worldbank.org/en/publication/wdr2015, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-030 Behavior, Experiments and Public Services provides the framework of behavioral economics, experimental methods and service design; this article turns default effects, cost-effectiveness and scale-up limits into an evaluable ledger. In light of the article's core idea: Choice architecture is how options are presented: defaults, ordering, wording, deadlines and administrative steps all shape choices even when the options themselves are unchanged.  Also state the boundary or counterexample: "Stronger defaults are always better." Defaults can raise participation, but they can also enroll people poorly served by the program, raise exit costs and undermine autonomy.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-046-01"></div>

<div data-photo="PH-ECO-046-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] World Bank | Used to check that behavioral economics brings psychological, social and contextual factors into development policy, that defaults, reminders and social norms can change choices, and that effects depend on context and implementation; participation rates, costs and sample sizes are teaching assumptions. |
| [2] OECD Publishing | Used to check that behavioral insights in public services require experimental evidence, implementation capacity and ethical review, and that scale-up changes effects and costs; the text cites no specific national program data. |
| [3] Behavioural Insights Team | Used to check that the EAST framework groups behavioral interventions into Easy, Attractive, Social and Timely, that defaults and reduced steps belong to Easy, and that reminders and timing belong to Timely; the framework is not presented as a universal checklist. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Access to clean fuels and technologies for cooking (% of population)” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “HOI: Mathematics Proficiency Level 2, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “HOI: Mathematics Proficiency Level 3, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “HOI: Reading Proficiency Level 2, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “HOI: Reading Proficiency Level 3, Public schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “Travel services (% of service exports, BoP)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |

## Sources

1. World Bank, *World Development Report 2015: Mind, Society, and Behavior*. https://www.worldbank.org/en/publication/wdr2015
2. OECD, *Behavioural Insights and Public Policy: Lessons from Around the World*. https://doi.org/10.1787/9789264270480-en
3. Behavioural Insights Team, *EAST: Four Simple Ways to Apply Behavioural Insights*. https://www.bi.team/publications/east-four-simple-ways-to-apply-behavioural-insights/
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Access to clean fuels and technologies for cooking (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/EG.CFT.ACCS.ZS> (accessed 2026-12-19)
8. World Bank. *HOI: Mathematics Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_2.pub> (accessed 2026-12-19)
9. World Bank. *HOI: Mathematics Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Math.pl_3.pub> (accessed 2026-12-19)
10. World Bank. *HOI: Reading Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Read.pl_2.pub> (accessed 2026-12-19)
11. World Bank. *HOI: Reading Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.hoi.Read.pl_3.pub> (accessed 2026-12-19)
12. World Bank. *Travel services (% of service exports, BoP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BX.GSR.TRVL.ZS> (accessed 2026-12-19)
