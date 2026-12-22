---
lang: en
title: 'R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy'
slug: rd-diffusion-platforms-innovation-policy
summary: >-
  Social returns to R&D often exceed private returns, so knowledge spillovers
  leave private investment below the social optimum. Patents, subsidies, public
  research and standards are different tools. Platforms and AI add network
  effects, data and scale, changing how innovation gains are distributed; policy
  must weigh incentives, diffusion and entry together.
---


## Definition

**Innovation** is a significantly improved new product or process that has been placed on the market or brought into use; invention without adoption and commercialisation is not innovation[1]. **Research and development** (R&D) converts money and people into new knowledge, products or processes, with highly uncertain outcomes. A **knowledge spillover** occurs when knowledge created by one actor is partly absorbed by others and the creator cannot capture the full social return[1]. **Diffusion** is the process by which adopters put a new technology, process or organisational method into production.

A **platform** connects two or more groups of users; network effects, switching costs and data accumulation shape entry and pricing. **Artificial intelligence** (AI) brings prediction, automation and data dependence into production, and its productivity effect depends on complementary data, skills and organisational change[2][3].

## Intuition

A firm spends CNY 100 million developing a new process. If successful, it earns a private return of about CNY 12 million, while the knowledge spreads through employee mobility, supplier learning and publications and generates about CNY 18 million of social return. The private ledger records 12 million; the social ledger records 18 million; the CNY 6 million difference is the spillover. If the firm can capture only 12%, it will underinvest in projects that are still worth doing for society.

A patent can raise the private recovery rate, but a longer or broader right raises licensing costs for later innovators. A subsidy can lower the upfront cost, but it may fund projects that would have happened anyway. Public research can produce knowledge directly, but diffusion determines whether firms use it. Platforms differ: they build barriers through user scale and network effects rather than patents, so policy must weigh efficiency, entry and data rights together.

## Formal expression

Let an R&D project cost \(K\), with private return rate \(r_p\) and social return rate \(r_s\). The spillover is:

\[
s = r_s - r_p
\]

The private underinvestment gap can be written as:

\[
Gap = (r_s-r_p)K
\]

If the government gives a subsidy \(S\), the private return becomes \(r_p + S/K\). A subsidy rate near \(s\) would align private and social returns, but subsidies also carry administrative cost, rent-seeking and duplication. "Subsidy rate equals spillover rate" is therefore not a unique optimum.

A patent can be represented as an exclusive right of length \(T\): a longer term raises private recovery but also raises licensing costs for later innovators. The optimal term depends on cumulative innovation, licensing markets and substitute technologies; there is no single universal duration (author's assessment, based on the economics of innovation and intellectual property).

Platform average cost falls with users:

\[
AC(N) = \frac{F}{N} + v
\]

where \(F\) is fixed cost, \(v\) is variable cost per user and \(N\) is the number of users. Fixed cost is spread over more users, which is a source of scale economies; network effects can also raise demand as the user base grows. Together they can create entry barriers.

## Conditions

1. Spillovers must be identifiable: basic research and general-purpose technology have larger spillovers than customised applications; not all R&D has the same return[1].
2. Subsidies need additionality: a subsidy for a project that would have happened anyway has near-zero social increment; only a subsidy that changes the investment decision adds R&D (author's assessment).
3. Patent protection must fit the industry: strong protection can block cumulative innovation, while weak protection can reduce upfront investment[1].
4. Diffusion needs complementary assets: missing data, skills, process redesign or management capacity can prevent a technology from raising productivity[2].
5. Platform competition depends on multi-homing, switching costs and data portability; user scale alone does not prove permanent monopoly (author's assessment).
6. Evaluation must separate private and social returns and handle failed projects, selection bias and lags; one year's patent count or R&D spending does not prove innovative success[3].

## Example and calculation

Assume an R&D project costs CNY 100 million and, if successful, yields a private net return of CNY 12 million and a social net return of CNY 18 million. The private return is 12%, the social return is 18%, and the spillover is 6 percentage points.

| Item | Value |
| --- | ---: |
| R&D cost | CNY 100 million |
| Private net return | CNY 12 million |
| Social net return | CNY 18 million |
| Spillover gap | CNY 6 million |
| Subsidy rate aligned with spillover | 6% |

A CNY 6 million subsidy lifts the private return to CNY 18 million and aligns it with the social return. If the subsidy's administrative cost is CNY 1 million, the social net return falls to CNY 17 million. The subsidy is not a simple transfer of CNY 6 million from the government to the firm; it also consumes assessment, application and monitoring resources. These are teaching assumptions, not R&D statistics.

Diffusion example: 100 firms face a one-time adoption cost for a new process. At a cost of CNY 180,000, only 20 firms adopt; at CNY 120,000, 60 adopt; at CNY 80,000, 90 adopt. Each CNY 60,000 fall in adoption cost adds roughly 30–40 adopters. The step shows that diffusion is not automatic: even with the same technology, adoption cost, skills and expected returns determine who adopts first and who waits. The numbers are teaching assumptions.

## Charts

<figure>
  <svg role="img" aria-labelledby="fig-rd-mech-title fig-rd-mech-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-rd-mech-title">How R&D spillovers translate into private underinvestment</title>
    <desc id="fig-rd-mech-desc">A firm invests CNY 100 million in R&D; private return CNY 12 million, social return CNY 18 million; CNY 6 million of spillover cannot be captured, so private investment falls below the social optimum. Teaching mechanism chain.</desc>
    <rect x="14" y="42" width="128" height="78" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">R&D investment</text>
    <text x="26" y="88" font-size="10" fill="var(--muted)" font-family="inherit">CNY 100 million</text>
    <text x="26" y="106" font-size="10" fill="var(--muted)" font-family="inherit">Risky and slow</text>
    <rect x="166" y="42" width="128" height="78" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="178" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Knowledge spillover</text>
    <text x="178" y="88" font-size="10" fill="var(--muted)" font-family="inherit">Staff, suppliers, papers</text>
    <text x="178" y="106" font-size="10" fill="var(--muted)" font-family="inherit">Social +CNY 6m</text>
    <rect x="318" y="42" width="128" height="78" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="330" y="66" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Private underinvestment</text>
    <text x="330" y="88" font-size="10" fill="var(--muted)" font-family="inherit">Private 12% / social 18%</text>
    <text x="330" y="106" font-size="10" fill="var(--muted)" font-family="inherit">Too few projects</text>
    <line x1="142" y1="81" x2="166" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="294" y1="81" x2="318" y2="81" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="148" width="432" height="52" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="172" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Private return &lt; social return → spillover gap → too little R&D</text>
    <text x="28" y="191" font-size="10" fill="var(--muted)" font-family="inherit">Patents, subsidies and public research all try to close the gap.</text>
    <rect x="14" y="216" width="432" height="56" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="240" font-size="10.5" fill="var(--text)" font-family="inherit">Diffusion: knowledge reaches productivity only when adopted</text>
    <text x="28" y="259" font-size="10" fill="var(--muted)" font-family="inherit">Adoption cost, skills and organisational change set the speed.</text>
  </svg>
  <figcaption>Figure 1: The mechanism chain from R&D spillovers to private underinvestment. A CNY 100 million investment yields a private return of CNY 12 million and a social return of CNY 18 million; the uncaptured CNY 6 million gap leaves private R&D below the social optimum. Teaching diagram with hypothetical numbers.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-rd-calc-title fig-rd-calc-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-rd-calc-title">Private return, social return and subsidy in the R&D example</title>
    <desc id="fig-rd-calc-desc">Cost CNY 100 million; private net return CNY 12 million, social net return CNY 18 million, spillover CNY 6 million; a 6% subsidy lifts private return to CNY 18 million, but CNY 1 million administrative cost lowers social net return to CNY 17 million. Unit: CNY million; teaching example.</desc>
    <line x1="70" y1="222" x2="430" y2="222" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="96" y="132" width="64" height="90" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <rect x="200" y="90" width="64" height="132" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="304" y="90" width="64" height="132" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <rect x="408" y="166" width="20" height="56" fill="var(--surface)" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="128" y="124">12</text>
      <text x="232" y="82">18</text>
      <text x="336" y="82">18</text>
      <text x="418" y="158">17</text>
      <text x="128" y="242">Private</text>
      <text x="232" y="242">Social</text>
      <text x="336" y="242">After subsidy</text>
      <text x="418" y="242">After admin cost</text>
    </g>
    <text x="70" y="24" font-size="10.5" fill="var(--muted)" font-family="inherit">CNY million; R&D cost 100m, spillover 6m</text>
    <text x="70" y="286" font-size="10" fill="var(--muted)" font-family="inherit">A 6% subsidy aligns the gap; CNY 1m administrative cost lowers social net return to 17m. Teaching example.</text>
  </svg>
  <figcaption>Figure 2: Private return, social return and subsidy in the R&D example. Private net return is CNY 12 million, social net return CNY 18 million and spillover CNY 6 million; a 6% subsidy aligns private return, but administrative cost absorbs part of the social gain. Unit: CNY million; numbers are teaching assumptions.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-rd-compare-title fig-rd-compare-desc" viewBox="0 0 460 330" width="100%">
    <title id="fig-rd-compare-title">R&D subsidies, patents, public research and platform rules compared</title>
    <desc id="fig-rd-compare-desc">Subsidies lower upfront cost but need additionality checks; patents raise private recovery but raise later licensing costs; public research produces knowledge but depends on diffusion; platform rules focus on network effects, data and entry. Teaching comparison.</desc>
    <rect x="14" y="38" width="104" height="188" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">R&D subsidy</text>
    <text x="26" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">Lower upfront cost</text>
    <text x="26" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">Check additionality</text>
    <text x="26" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">Administrative cost</text>
    <text x="26" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">Risk of duplication</text>
    <text x="26" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">Best for broad spillovers</text>
    <rect x="126" y="38" width="104" height="188" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="138" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Patent</text>
    <text x="138" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">Raise private recovery</text>
    <text x="138" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">Disclosure for protection</text>
    <text x="138" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">Term and breadth</text>
    <text x="138" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">Later licensing cost</text>
    <text x="138" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">Best for codified invention</text>
    <rect x="238" y="38" width="104" height="188" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="250" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Public research</text>
    <text x="250" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">Produces knowledge</text>
    <text x="250" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">Not patent-first</text>
    <text x="250" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">Depends on diffusion</text>
    <text x="250" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">Long-term budget</text>
    <text x="250" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">Best for basic science</text>
    <rect x="350" y="38" width="96" height="188" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="362" y="60" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Platform rules</text>
    <text x="362" y="82" font-size="9.5" fill="var(--muted)" font-family="inherit">Network effects</text>
    <text x="362" y="102" font-size="9.5" fill="var(--muted)" font-family="inherit">Data and switching</text>
    <text x="362" y="122" font-size="9.5" fill="var(--muted)" font-family="inherit">Multi-homing</text>
    <text x="362" y="142" font-size="9.5" fill="var(--muted)" font-family="inherit">Entry and interoperability</text>
    <text x="362" y="162" font-size="9.5" fill="var(--muted)" font-family="inherit">Best for digital ecosystems</text>
    <rect x="14" y="246" width="432" height="54" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="270" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">One goal: bring social return closer to private decisions</text>
    <text x="28" y="289" font-size="10" fill="var(--muted)" font-family="inherit">Tools differ in side effects: fiscal cost, licensing cost, diffusion dependence, enforcement cost.</text>
  </svg>
  <figcaption>Figure 3: R&D subsidies, patents, public research and platform rules compared. Each changes innovation incentives but brings fiscal, licensing, diffusion or enforcement costs; teaching comparison, not a policy ranking.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-rd-boundary-title fig-rd-boundary-desc" viewBox="0 0 460 340" width="100%">
    <title id="fig-rd-boundary-title">Six boundaries of innovation policy</title>
    <desc id="fig-rd-boundary-desc">Check spillover identification, subsidy additionality, IP breadth, platform competition, data and skills, and evaluation lags; a change in any one alters the effect of a subsidy or patent. Teaching boundary checklist.</desc>
    <rect x="14" y="34" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="58" font-size="10.3" fill="var(--text)" font-family="inherit">1. Can spillovers be identified? Basic research differs from custom applications</text>
    <rect x="14" y="80" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="104" font-size="10.3" fill="var(--text)" font-family="inherit">2. Is the subsidy additional? Only a changed decision adds R&D</text>
    <rect x="14" y="126" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="150" font-size="10.3" fill="var(--text)" font-family="inherit">3. Is IP breadth appropriate? Cumulative innovation needs narrower rights</text>
    <rect x="14" y="172" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="196" font-size="10.3" fill="var(--text)" font-family="inherit">4. Can platforms be entered? Multi-homing, switching cost, data portability</text>
    <rect x="14" y="218" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="242" font-size="10.3" fill="var(--text)" font-family="inherit">5. Are data and skills available? Without complements, technology may not raise output</text>
    <rect x="14" y="264" width="432" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="288" font-size="10.3" fill="var(--text)" font-family="inherit">6. Is evaluation lagged? R&D, patents and adoption take years to observe</text>
    <text x="28" y="326" font-size="10" fill="var(--muted)" font-family="inherit">All six change the result; subsidy amounts or patent counts alone mislead.</text>
  </svg>
  <figcaption>Figure 4: Six boundaries of innovation policy. Spillover identification, subsidy additionality, IP breadth, platform competition, data and skills, and evaluation lags change the conclusion; teaching boundary checklist, not a policy recommendation.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-043-patents-residents-5-en-t wbf-eco-043-patents-residents-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-043-patents-residents-5-en-t">Patent applications by residents: five countries (1985–2024)</title>
<desc id="wbf-eco-043-patents-residents-5-en-d">World Bank annual patent applications by residents; complete annual observations for five countries from 1985 to 2024 (40 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.0 51.7,215.1 61.5,215.0 71.2,214.9 81.0,215.0 90.7,214.8 100.5,214.7 110.2,214.5 119.9,214.3 129.7,214.3 139.4,214.5 149.2,214.3 158.9,214.2 168.7,214.1 178.4,213.9 188.2,213.0 197.9,212.6 207.6,211.6 217.4,210.0 227.1,209.2 236.9,206.5 246.6,203.8 256.4,200.9 266.1,196.9 275.8,193.7 285.6,187.6 295.3,175.9 305.1,164.6 314.8,148.5 324.6,139.4 334.3,123.5 344.1,101.0 353.8,97.2 363.5,83.1 373.3,97.4 383.0,87.7 392.8,79.9 402.5,76.4 412.3,70.9 422.0,56.7"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,209.4 51.7,209.2 61.5,208.9 71.2,208.3 81.0,207.6 90.7,206.8 100.5,207.1 110.2,206.6 119.9,205.9 129.7,205.2 139.4,203.6 149.2,205.3 158.9,204.1 168.7,202.6 178.4,201.2 188.2,201.0 197.9,199.9 207.6,199.0 217.4,198.1 227.1,197.5 236.9,196.2 246.6,195.0 256.4,193.3 266.1,194.0 275.8,193.7 285.6,191.9 295.3,191.3 305.1,189.5 314.8,187.7 324.6,187.8 334.3,187.4 344.1,186.6 353.8,186.7 363.5,187.4 373.3,186.6 383.0,188.1 392.8,188.6 402.5,189.4 412.3,189.0 422.0,189.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,189.4 51.7,187.9 61.5,185.9 71.2,186.1 81.0,185.3 90.7,183.8 100.5,183.5 110.2,183.3 119.9,183.9 129.7,185.0 139.4,183.6 149.2,183.1 158.9,182.1 168.7,181.3 178.4,181.2 188.2,178.6 197.9,178.7 207.6,180.3 217.4,181.4 227.1,180.4 236.9,180.5 246.6,182.5 256.4,183.7 266.1,184.1 275.8,187.4 285.6,187.9 295.3,188.1 305.1,188.2 314.8,189.6 324.6,190.2 334.3,190.8 344.1,190.7 353.8,190.7 363.5,191.3 373.3,192.1 383.0,193.8 392.8,194.3 402.5,194.6 412.3,193.7 422.0,192.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,212.3 51.7,212.3 61.5,212.4 71.2,212.4 81.0,212.4 90.7,212.5 100.5,212.3 110.2,212.2 119.9,212.1 129.7,211.9 139.4,211.8 149.2,211.4 158.9,211.2 168.7,211.0 178.4,210.7 188.2,210.5 197.9,210.7 207.6,210.9 217.4,210.9 227.1,210.8 236.9,210.8 246.6,210.8 256.4,210.9 266.1,210.7 275.8,210.9 285.6,210.9 295.3,210.9 305.1,211.0 314.8,210.9 324.6,210.8 334.3,210.9 344.1,210.8 353.8,210.9 363.5,211.0 373.3,211.0 383.0,211.4 392.8,211.6 402.5,211.9 412.3,211.8 422.0,211.6"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.3 71.2,215.3 81.0,215.3 90.7,215.3 100.5,215.3 110.2,215.3 119.9,215.3 129.7,215.3 139.4,215.3 149.2,215.2 158.9,215.2 168.7,215.2 178.4,215.2 188.2,215.2 197.9,215.2 207.6,215.1 217.4,215.1 227.1,215.0 236.9,215.0 246.6,214.9 256.4,214.8 266.1,214.8 275.8,214.7 285.6,214.6 295.3,214.6 305.1,214.5 314.8,214.4 324.6,214.3 334.3,214.2 344.1,214.2 353.8,214.0 363.5,213.9 373.3,213.6 383.0,213.2 392.8,212.9 402.5,211.7 412.3,210.7 422.0,209.4"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">1805683 applications per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-132700 applications per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1985</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: Patent applications by residents: five countries (1985–2024). Unit: applications per year; sample: 5 countries, complete annual series from 1985 to 2024, 40 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (IP.PAT.RESD), see source [13]; reproducible data table: docs/data-verification/wb-eco-043-patents-residents.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-043-researchers-6-en-t wbf-eco-043-researchers-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-043-researchers-6-en-t">Researchers in R&amp;D (per million people): five countries (1996–2022)</title>
<desc id="wbf-eco-043-researchers-6-en-d">World Bank researchers in R&amp;D per million people; complete annual observations for five countries from 1996 to 2022 (27 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,165.9 56.6,164.1 71.2,161.2 85.8,159.9 100.5,159.8 115.1,159.0 129.7,158.2 144.3,154.6 158.9,157.1 173.5,158.4 188.2,157.7 202.8,158.6 217.4,156.4 232.0,154.1 246.6,158.2 261.2,156.3 275.8,156.6 290.5,155.2 305.1,153.5 319.7,152.9 334.3,153.8 348.9,151.6 363.5,146.3 378.2,145.6 392.8,142.0 407.4,136.2 422.0,135.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,173.0 56.6,171.9 71.2,171.6 85.8,167.4 100.5,166.8 115.1,165.5 129.7,165.3 144.3,164.7 158.9,164.4 173.5,164.0 188.2,162.3 202.8,159.5 217.4,156.8 232.0,153.5 246.6,151.0 261.2,148.6 275.8,145.8 290.5,145.3 305.1,146.1 319.7,138.8 334.3,137.3 348.9,133.4 363.5,130.8 378.2,127.5 392.8,127.6 407.4,125.3 422.0,120.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,136.1 56.6,135.2 71.2,131.6 85.8,130.9 100.5,132.7 115.1,132.1 129.7,136.4 144.3,132.5 158.9,132.4 173.5,128.8 188.2,128.3 202.8,128.4 217.4,132.3 232.0,132.5 246.6,132.4 261.2,132.3 275.8,133.6 290.5,131.5 305.1,128.3 319.7,131.0 334.3,130.4 348.9,128.9 363.5,128.5 378.2,127.9 392.8,126.6 407.4,124.1 422.0,123.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,183.8 56.6,182.8 71.2,186.9 85.8,184.2 100.5,181.4 115.1,171.2 129.7,169.4 144.3,166.2 158.9,164.6 173.5,156.1 188.2,149.0 202.8,141.2 217.4,136.3 232.0,133.8 246.6,126.9 261.2,118.5 275.8,110.0 290.5,108.9 305.1,101.7 319.7,99.0 334.3,98.4 348.9,91.4 363.5,83.3 378.2,76.1 392.8,71.0 407.4,63.1 422.0,56.7"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.3 56.6,213.8 71.2,215.3 85.8,214.7 100.5,212.5 115.1,211.9 129.7,211.1 144.3,210.4 158.9,209.6 173.5,207.1 188.2,205.8 202.8,203.3 217.4,201.1 232.0,207.0 246.6,206.4 261.2,205.1 275.8,204.1 290.5,203.2 305.1,202.8 319.7,201.8 334.3,200.9 348.9,200.5 363.5,199.0 378.2,196.1 392.8,194.1 407.4,192.6 422.0,189.7"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">10158 researchers per million people</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-334.0 researchers per million people</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1996</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2022</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">United States</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">Germany</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">South Korea</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">China</text>
</svg>
  <figcaption>Figure 6: Researchers in R&amp;D (per million people): five countries (1996–2022). Unit: researchers per million people; sample: 5 countries, complete annual series from 1996 to 2022, 27 annual observations (United States, Germany, Japan, South Korea, China); Source: World Bank Open Data (SP.POP.SCIE.RD.P6), see source [14]; reproducible data table: docs/data-verification/wb-eco-043-researchers.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-043-patents-nonresidents-7-en-t wbf-eco-043-patents-nonresidents-7-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-043-patents-nonresidents-7-en-t">Patent applications by non-residents: five countries (1985–2024)</title>
<desc id="wbf-eco-043-patents-nonresidents-7-en-d">World Bank annual patent applications by non-residents; complete annual observations for five countries from 1985 to 2024 (40 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.2 51.7,214.2 61.5,214.4 71.2,214.0 81.0,214.0 90.7,214.3 100.5,214.4 110.2,214.2 119.9,212.7 129.7,212.6 139.4,212.2 149.2,211.0 158.9,210.5 168.7,200.2 178.4,199.8 188.2,203.6 197.9,200.3 207.6,197.0 217.4,193.1 227.1,185.4 236.9,178.1 246.6,174.1 256.4,172.2 266.1,170.7 275.8,175.3 285.6,169.3 295.3,163.3 305.1,160.0 314.8,158.7 324.6,155.4 334.3,152.3 344.1,152.3 353.8,151.2 363.5,145.3 373.3,141.0 383.0,143.3 392.8,140.7 402.5,142.2 412.3,141.8 422.0,141.5"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,191.6 51.7,189.6 61.5,185.9 71.2,183.4 81.0,179.7 90.7,177.7 100.5,176.0 110.2,172.7 119.9,176.0 129.7,170.5 139.4,166.4 149.2,166.0 158.9,167.8 168.7,167.3 178.4,160.5 188.2,158.0 197.9,148.7 207.6,145.8 217.4,141.6 227.1,133.9 236.9,125.6 246.6,114.8 256.4,109.0 266.1,105.7 275.8,107.1 285.6,99.8 295.3,96.5 305.1,86.5 314.8,82.4 324.6,78.2 334.3,74.9 344.1,71.0 353.8,70.2 363.5,70.9 373.3,63.5 383.0,67.9 392.8,68.0 402.5,63.5 412.3,63.0 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,202.6 51.7,202.0 61.5,201.9 71.2,201.7 81.0,200.2 90.7,199.9 100.5,200.3 110.2,200.1 119.9,200.0 129.7,200.4 139.4,199.8 149.2,198.8 158.9,196.8 168.7,195.9 178.4,194.5 188.2,192.6 197.9,191.2 207.6,191.6 217.4,190.0 227.1,190.1 236.9,188.0 246.6,186.8 256.4,186.2 266.1,187.1 275.8,190.8 285.6,190.2 295.3,190.0 305.1,189.6 314.8,189.2 324.6,187.6 334.3,187.6 344.1,188.5 353.8,188.4 363.5,187.6 373.3,186.3 383.0,187.0 392.8,184.3 402.5,182.4 412.3,182.2 422.0,182.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,210.5 51.7,211.1 61.5,211.6 71.2,211.9 81.0,212.0 90.7,212.2 100.5,212.6 110.2,212.8 119.9,213.0 129.7,212.9 139.4,212.5 149.2,211.8 158.9,210.9 168.7,211.2 178.4,211.8 188.2,211.4 197.9,211.3 207.6,211.3 217.4,211.2 227.1,211.2 236.9,210.7 246.6,210.3 256.4,210.1 266.1,210.0 275.8,210.7 285.6,210.5 295.3,210.4 305.1,209.3 314.8,208.8 324.6,207.8 334.3,207.0 344.1,207.0 353.8,206.8 363.5,206.1 373.3,206.4 383.0,206.8 392.8,207.4 402.5,206.8 412.3,206.7 422.0,207.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.2 51.7,215.2 61.5,215.1 71.2,215.2 81.0,215.1 90.7,215.1 100.5,215.2 110.2,215.3 119.9,215.1 129.7,214.8 139.4,213.9 149.2,213.0 158.9,212.4 168.7,213.1 178.4,215.1 188.2,213.3 197.9,212.4 207.6,212.1 217.4,211.9 227.1,209.9 236.9,206.9 246.6,205.2 256.4,202.5 266.1,201.8 275.8,203.4 285.6,201.5 295.3,200.3 305.1,199.9 314.8,200.8 324.6,201.6 334.3,200.5 344.1,201.1 353.8,201.2 363.5,200.2 373.3,200.0 383.0,200.2 392.8,199.4 402.5,197.9 412.3,197.0 422.0,196.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">359357 applications per year</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-24282 applications per year</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1985</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 7: Patent applications by non-residents: five countries (1985–2024). Unit: applications per year; sample: 5 countries, complete annual series from 1985 to 2024, 40 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (IP.PAT.NRES), see source [15]; reproducible data table: docs/data-verification/wb-eco-043-patents-nonresidents.csv.</figcaption>
</figure>

## Common mistakes

**"More R&D spending always means more innovation."** Spending is one input; failure rates, spillovers, adoption cost and complementary assets determine output, and spending or patent counts alone do not prove innovative success[1][3].

**"Stronger patents are always better."** Strong protection raises private recovery but also raises licensing costs for later innovators; cumulative industries need narrower rights and smoother licensing[1].

**"A larger platform is a natural monopoly."** Network effects can create barriers, but multi-homing, switching costs and data portability can weaken them; scale alone is not proof of permanent monopoly (author's assessment).

### Decision sheet: R&D spillovers and private underinvestment, Adoption ladder of technology diffusion and Platforms, AI and innovation-policy boundaries on one table

This sheet does not repeat the definition of “R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy”. It puts “R&D spillovers and private underinvestment”, “Adoption ladder of technology diffusion” and “Platforms, AI and innovation-policy boundaries” on one table. This is a concept article: pin down the definition and the boundary before looking for a policy conclusion. Start with a testable question: within one observable quarter to a year, which change in R&D spillovers and private underinvestment would move Platforms, AI and innovation-policy boundaries? Without a constraint, a horizon and an observable result, any ranking is only an opinion.

Pin down the scope of R&D spillovers and private underinvestment first. Is it a level, a ratio, an index or a nominal amount? Is the denominator output, population, assets or turnover; which base year; where is the line between R&D spillovers and private underinvestment and Adoption ladder of technology diffusion? “"More R&D spending always means more innovation."” is usually not a factual error but two scopes compressed into one word. Write the denominator before comparing highs and lows.

Then write the transmission from Adoption ladder of technology diffusion to Platforms, AI and innovation-policy boundaries. A set of decisions comes first, then a price, quantity or institutional channel, and only then the outcome the article cares about. Each step must say who changed what under which constraint and how long it takes to appear; an arrow without nodes is not a mechanism.

ECO-043: Put the worked example back on the sheet: copy the original values, units and base period, recompute once, then change one parameter and see whether the result flips. If the direction contradicts the text, check the denominator and the timing before changing the conclusion; if a different parameter set reverses it, record the switch as the boundary.

ECO-043: Write the refutation. If R&D spillovers and private underinvestment rises and Platforms, AI and innovation-policy boundaries does not move as expected, Adoption ladder of technology diffusion may be blocked by institutions, lags or measurement error; if a key number in the example crosses a threshold, downgrade the ranking to a scenario.

ECO-043: Bring the institution back. R&D spillovers and private underinvestment is not a natural constant: its statistical scope, coverage and enforcement rules change with the regime, and the same number can imply different incentives. Before a cross-market comparison, confirm that numerator, denominator and rules are the same; otherwise present the cases side by side, not as a ranking.

ECO-043: If only one line can survive, keep the threshold for Platforms, AI and innovation-policy boundaries: name an observable number or date and say what result would make you rewrite the judgment. Compress the rest, but not this line; it is what turns the sheet into a decision tool rather than an after-the-fact summary.

ECO-043: This sheet is not a one-off exercise. Whenever a new number appears, return to the R&D spillovers and private underinvestment or Platforms, AI and innovation-policy boundaries cell and ask whether it changes the scope, the mechanism or the boundary; if it changes only the narrative and not an observable result, keep it out of the conclusion.

ECO-043: When archiving the sheet for “R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy”, write the R&D spillovers and private underinvestment and Platforms, AI and innovation-policy boundaries headers in full, with one line each for date, data version and source link; when new data arrives, check the table item by item to see which cell changes first and which sentence is deleted first. Without that line, review becomes retelling; with it, the next judgment has a starting point.

ECO-043: How to use the source: see the full citation at the end of the article. It supports the definition or scope at that point, not the worked example. Cite author, title, year and access date in full, and do not treat a background source as evidence.

## Related

- **ECO-027 Industry innovation and the digital economy** provides the broad framework of innovation, competition policy, intellectual property and platforms; this article separates R&D spillovers, the diffusion ladder and platform cost structure.
- **ECO-017 Growth and productivity** connects because R&D and diffusion enter growth through productivity; R&D spending is not output.
- **ECO-009 Competition and monopoly** connects because platform network effects and patent licensing can create market power; competition policy must examine entry and substitution.
- **FIN-027 Insurance and pension systems** connects because long-term savings can finance R&D, but governance and maturity matching determine whether the money reaches long-term projects.
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Exercises

1. Concept check: What do innovation, R&D and diffusion each mean? Why is a higher invention count not the same as more innovation?
2. Calculation: An R&D project costs CNY 50 million, with a private return of 10% and a social return of 16%. What is the spillover gap? At a 6% subsidy rate, how large is the subsidy?
3. Conditions: A platform builds entry barriers through user scale and data, but users can use several platforms at once. Besides scale, which two conditions should be examined when assessing its market power?
4. In 100 words, state the core metric in "R&D, diffusion and platforms: benefits and boundaries of innovation policy", including its denominator and unit.
5. Write "R&D spillovers and private underinvestment" and "Adoption ladder of technology diffusion" as observable variables and name the time gap between them.
6. Find one rule change in "Platforms, AI and innovation-policy boundaries" and explain how it changes sample coverage.
7. In "R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Figure reading.** Examine Figure 1, "the figure": explain in your own words what the two compared items or variables mean, and identify the detail most likely to be misread as causation.
11. **Actor analysis.** Pick one actor in the text and list its gains, constraints and information set before and after the event. Then explain which constraint is most likely to loosen through institutional change, focusing on "R&D spillovers and private underinvestment".
12. **Source check (advanced).** In "R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy", which claim does registered core source [1] ("Oslo Manual 2018: Guidelines for Collecting, Reporting and Using Data on Innovation, 4th Edition") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: ECO-027 Industry innovation and the digital economy provides the broad framework of innovation, competition policy, intellectual property and platforms; this article separates R&D spillovers, the diffusion ladder and pl…. Using the core concepts of "R&D, Diffusion and Platforms: Returns and Limits of Innovation Policy", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**12.** Reference answer: source [1] is OECD Publishing, "Oslo Manual 2018: Guidelines for Collecting, Reporting and Using Data on Innovation, 4th Edition" (https://www.oecd.org/en/publications/oslo-manual-2018_9789264304604-en.html, accessed 2026-11-23), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: ECO-027 Industry innovation and the digital economy provides the broad framework of innovation, competition policy, intellectual property and platforms; this article separates R&D spillovers, the diffusion ladder and platform cost structure. In light of the article's core idea: Innovation is a significantly improved new product or process that has been placed on the market or brought into use; invention without adoption and commercialisation is not innovation[1].  Also state the boundary or counterexample: "More R&D spending always means more innovation." Spending is one input; failure rates, spillovers, adoption cost and complementary assets determine output, and spending or patent counts al… The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-043-01"></div>

<div data-photo="PH-ECO-043-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OECD Publishing | Used to check that innovation is a new or improved product or process that has been made available or brought into use, that innovation differs from invention, and the measurement framework for innovation activities and diffusion; R&D spending is not equated with innovation output. |
| [2] OECD Publishing | Used to check that AI as a general-purpose technology needs complementary investment in data, skills and digitalised workflows, that productivity gains vary across firms and industries, and that competition, data and skills policy matter; the text cites no unverified statistic. |
| [3] National Science Foundation | Used to check that R&D, invention, knowledge transfer and innovation are separate measurement stages, and that R&D spending or patent counts alone do not represent innovation outcomes; the text cites no specific country statistic. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank World Development Indicators series “Air transport, registered carrier departures worldwide” provides a cross-country statistical definition for this topic as a background data entry point; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Coverage: Mathematics Proficiency Level 2, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “Coverage: Mathematics Proficiency Level 3, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Coverage: Reading Proficiency Level 2, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Coverage: Reading Proficiency Level 3, Private schools” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | The World Bank Open Data indicator “High-technology exports (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [13] World Bank | Used to show the scale of resident innovation output; patent counts reflect the patent regime, subsidies and examination lags and do not equal invention quality or commercial returns. |
| [14] World Bank | Used to show long-run differences in R&D human-resource intensity; researcher counts use full-time-equivalent or headcount definitions that vary across countries and do not measure R&D efficiency. |
| [15] World Bank | Used to show the attractiveness of five markets to foreign patent applicants and cross-border IP filing; non-resident counts depend on national patent rules and international filing routes and are not the same as technology inflows. |

## Sources

1. OECD; Eurostat, *Oslo Manual 2018: Guidelines for Collecting, Reporting and Using Data on Innovation, 4th Edition*. https://www.oecd.org/en/publications/oslo-manual-2018_9789264304604-en.html
2. OECD, *Artificial Intelligence in Society*. https://www.oecd.org/en/publications/artificial-intelligence-in-society_eedfee77-en.html
3. National Science Board; National Center for Science and Engineering Statistics, *The State of U.S. Science and Engineering 2024*. https://ncses.nsf.gov/pubs/nsb20243
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/> (accessed 2026-11-25)
7. World Bank. *Air transport, registered carrier departures worldwide — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IS.AIR.DPRT> (accessed 2026-12-19)
8. World Bank. *Coverage: Mathematics Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_2.prv> (accessed 2026-12-19)
9. World Bank. *Coverage: Mathematics Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Math.pl_3.prv> (accessed 2026-12-19)
10. World Bank. *Coverage: Reading Proficiency Level 2, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_2.prv> (accessed 2026-12-19)
11. World Bank. *Coverage: Reading Proficiency Level 3, Private schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Read.pl_3.prv> (accessed 2026-12-19)
12. World Bank. *High-technology exports (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TX.VAL.TECH.CD> (accessed 2026-12-19)
13. World Bank. *World Bank Open Data indicator IP.PAT.RESD: Patent applications, residents*. World Bank. <https://data.worldbank.org/indicator/IP.PAT.RESD> (accessed 2026-12-21)
14. World Bank. *World Bank Open Data indicator SP.POP.SCIE.RD.P6: Researchers in R&D (per million people)*. World Bank. <https://data.worldbank.org/indicator/SP.POP.SCIE.RD.P6> (accessed 2026-12-21)
15. World Bank. *World Bank Open Data indicator IP.PAT.NRES: Patent applications, nonresidents*. World Bank. <https://data.worldbank.org/indicator/IP.PAT.NRES> (accessed 2026-12-21)
