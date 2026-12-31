---
lang: en
title: Growth and Productivity
slug: growth-and-productivity
summary: Growth comes from more inputs or more output per input; sustained gains in output per person depend on labor productivity, not longer hours alone.
---


## Definition

**Economic growth** is a sustained increase in real output, usually measured by real GDP. **Labor productivity** is output per unit of labor input, commonly real GDP per hour worked [1]. **Total factor productivity** (TFP) is output growth not explained by measured inputs such as capital and labor; it proxies for technology, organization, and efficiency [2].

## Intuition

An economy can produce more through more hours or more output per hour. The first is limited by population and participation; the second can compound for decades. Two identical machines operated by better-trained workers using better processes produce different amounts, reflecting human capital, technology, and organization [1].

## Formal expression

Let `Y` be real GDP, `H` total hours worked, and `N` population. Then:

`labor productivity = Y ÷ H`;

`GDP per capita = Y ÷ N = (Y ÷ H) × (H ÷ N)`.

Measure `Y` in real terms on a single price base: labor productivity is then in units of constant-price currency per hour and GDP per capita in constant-price currency per person, `H` is in hours and `N` in people. Growth rates are `g_X = (X_t ÷ X_{t-1} - 1) × 100%`. For small changes, `g_GDP per capita ≈ g_Y - g_N` and `g_labor productivity ≈ g_Y - g_H`. If a value compounds each year at a constant rate `g`, then `ending value = starting value × (1 + g)^years` [1]; given the starting value, the ending value, and the number of years, the annual compound rate is `(ending value ÷ starting value)^(1 ÷ years) - 1`. An aggregate production function can be written `Y = A × F(K, H)`, where `K` is capital and `A` is TFP; a rise in `A` means more output from the same inputs [2].

## When it applies

1. **Real, not nominal.** Compare real GDP on a consistent base; nominal growth includes inflation. Published per-capita growth is usually an annual percentage change: the World Bank's "GDP per capita growth (annual %)" series uses constant-price U.S. dollars with base year 2015 [3], so cross-country or cross-period comparisons need a matching price base and currency.
2. **Hours versus workers.** Productivity per hour and per worker differ. When hours fall, output per worker can fall while output per hour rises.
3. **Capital deepening has limits.** Under standard production assumptions, the marginal product of capital declines as capital per worker rises; capital accumulation alone cannot sustain long-run growth.
4. **TFP is a residual.** It captures technology, organization, and reallocation, but also measurement error and omitted inputs.
5. **Growth is not welfare.** GDP excludes distribution, the environment, unpaid work, and leisure; higher GDP per capita does not mean every household is better off.

Scope note: the OpenStax 20.2/20.3 pages registered here do not state the rule of 70, the diminishing marginal product of capital, or the distinction between the two productivity measures. This article presents those three as textbook convention and model assumptions — a methodological statement, not a conclusion quoted from the registered sources.

## Worked example

Suppose an economy's real GDP grows 3.0% a year, total hours grow 1.0%, and population grows 0.5%. Using approximate decomposition:

- Labor productivity growth ≈ `3.0%-1.0% = 2.0%`;
- Hours per capita growth ≈ `1.0%-0.5% = 0.5%`;
- GDP per capita growth ≈ `2.0% + 0.5% = 2.5%`, or `3.0%-0.5% = 2.5%`.

| Item | Assumed annual growth |
| --- | ---: |
| Real GDP | 3.0% |
| Total hours | 1.0% |
| Population | 0.5% |
| Labor productivity (derived) | about 2.0% |
| GDP per capita (derived) | about 2.5% |

All figures are teaching assumptions, not statistics, and both the assumed and the derived rates in the table are expressed in % per year. The additive breakdown ignores compounding cross-terms, so exact values differ slightly.

<figure>
  <svg role="img" aria-labelledby="fig-grw-title fig-grw-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-grw-title">Growth rates of output, labor and population</title>
    <desc id="fig-grw-desc">Three bars on a zero baseline at forty pixels per percentage point: real GDP growth of 3.0 percent is 120 pixels tall, labor-hour growth of 1.0 percent is 40 pixels, population growth of 0.5 percent is 20 pixels. Labor productivity of about 2.0 percent and GDP per capita of about 2.5 percent appear as text rather than bars.</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="60" width="60" height="120" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="190" y="140" width="60" height="40" fill="var(--accent)" opacity="0.6"></rect>
    <rect x="290" y="160" width="60" height="20" fill="var(--accent)" opacity="0.4"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">Annual growth (%; zero baseline, 40 px per point)</text>
      <text x="106" y="55">3.0%</text>
      <text x="206" y="135">1.0%</text>
      <text x="306" y="155">0.5%</text>
      <text x="92" y="200">real GDP</text>
      <text x="196" y="200">labor hours</text>
      <text x="300" y="200">population</text>
      <text x="60" y="38" fill="var(--gold)">derived: productivity ≈ 2.0% (3.0 − 1.0); per capita ≈ 2.5% (3.0 − 0.5)</text>
    </g>
  </svg>
  <figcaption>Figure 1: the assumed aggregate growth rates as zero-based bars (real GDP 3.0%, labor hours 1.0%, population 0.5%, at 40 pixels per percentage point). The derived figures - productivity of 2.0% and GDP per capita of 2.5% - are written as text instead of drawn as bars, because they are differences rather than levels on the same scale. Numbers are teaching assumptions.</figcaption>
</figure>

## Common mistakes

**Growth is the same as productivity growth.** Growth can also come from more labor input; productivity is output per unit of input.

**If GDP grows 3%, GDP per capita also grows 3%.** Population growth dilutes per capita growth; here it is about 2.5%.

**More capital always means faster growth.** Capital deepening runs into the diminishing marginal product of capital; sustained growth also needs human capital, technology, and institutional improvement.

**Higher productivity means workers work harder.** Technology, organization, education, and economies of scale can raise productivity without longer hours.

<!-- kp-supplement:start -->
## Knowledge-point review

### capital accumulation

**Definition**: Capital accumulation converts saving into productive assets such as machines, buildings, infrastructure and software, raising future output.

**Mechanism**: Additional capital faces diminishing returns; saving rates, investment efficiency, depreciation and finance determine the capital stock.

**Example**: For example, saving more and investing in ports and grids lowers transport and transaction costs, making private investment easier.

**Boundary**: Capital accumulation is not an unlimited growth engine; low-return projects, poor maintenance and capital flight reduce returns, and marginal gains fall without technical progress.

### population

**Definition**: Population affects the economy through labour supply, demand scale, saving and innovation; size, age structure and quality all matter.

**Mechanism**: Growth expands labour and markets but raises dependency and infrastructure needs; fertility, longevity and migration shape the structure.

**Example**: For example, a young population supplies labour, but without education the demographic dividend can become job pressure.

**Boundary**: More people are not automatically better; resources, jobs, female participation and pension burdens determine whether a dividend materialises, and forecasts depend on migration and fertility.

### technology

**Definition**: Technology is the knowledge, processes and organisation used to produce goods and services; technical progress raises total factor productivity.

**Mechanism**: Innovation improves efficiency through R&D, learning, diffusion and competition, while adoption depends on skills, capital, infrastructure and institutions.

**Example**: For example, automated scheduling cuts downtime and inventory, raising output from the same labour and equipment.

**Boundary**: New technology does not automatically become productivity; failed pilots, skill gaps, data quality and organisational resistance can produce a productivity paradox.

### human capital

**Definition**: Human capital is the productive and problem-solving capacity formed by education, training, health and experience.

**Mechanism**: Education and skills raise marginal labour output, and health reduces absence and cognitive loss; returns depend on quality, matching and labour demand.

**Example**: For example, nurses trained in emergency care handle more patients per hour with fewer errors.

**Boundary**: Years of schooling are not ability; school quality, field mismatch, skill obsolescence and health inequality make returns highly uneven.

### productivity

**Definition**: Productivity is output per unit of input, measured as labour, capital or total factor productivity.

**Mechanism**: It depends on technology, capital deepening, skills, management and resource allocation; misallocation across firms drags down the aggregate.

**Example**: For example, two workers assembling 20 devices instead of 10 doubles labour productivity, though costlier equipment may not raise capital returns.

**Boundary**: Productivity is not a moral grade; measurement depends on hours, quality, intangibles and sectors, and layoffs can lift output per worker while destroying capability.

### growth accounting and endogenous growth

**Definition**: Growth accounting decomposes output growth into capital, labour and total factor productivity; endogenous growth brings the sources of technology into the model.

**Mechanism**: It weights input growth by factor shares, leaving TFP as the residual; endogenous models stress R&D, human capital, knowledge and increasing returns.

**Example**: For example, with capital growing 5 percent and labour 2 percent, weighted contributions may explain 3.5 points and the rest reflects efficiency.

**Boundary**: The residual is an unknown, not pure technology; measurement error, changing factor shares and institutions confound it, and endogenous models rest on testable assumptions.
### Data and institutional check: economic growth

Before using "economic growth" on real data, check four things. First, the unit: is the source reporting a level, a growth rate, an index or a share, and is the denominator output, population, labour force or financial assets? A sentence that changes its denominator can reverse its conclusion. Second, the time convention: nominal and real values, seasonally adjusted and unadjusted series, and fiscal versus calendar years cannot be spliced without a stated base period and conversion method. This matters most when the claim concerns labor productivity.

Third, the institutional boundary. total factor productivity is defined by a particular legal, supervisory and accounting regime; another regime may not cover the same entities, so a cross-country comparison must first show that one rule binds the same sample. Fourth, run a reverse check: recompute the key ratio from an independent source and confirm at least the order of magnitude, direction and unit before discussing causation.

### Boundary conditions and transfer exercises: economic growth

Learning "economic growth" should not stop at a definition. The real exercise is to separate it from "labor productivity": the first answers which variable is moving, the second answers through which channel it affects the outcome. They often appear together, but one describes a state and the other a transmission; writing transmission as a state turns correlation into causation. The difference from "total factor productivity" is one of level: the first can be observed in a single entity, the latter requires a common rule binding the same sample. Mix the three layers and an article can appear comprehensive while testing nothing.

Transfer practice changes three dimensions, one at a time. Change the entity: from firm to household, from bank to fund; do the numerator and denominator of economic growth still hold? Change the time: from quarterly to annual, from normal to crisis; are the parameters stable? Change the institution: under another regime, does the incentive behind labor productivity reverse? If the same mechanism survives all three, the concept is learned; if it collapses on the first change, what was remembered is a case, not a concept.

End with a self-test: explain "economic growth" in 100 words, including one unit, one time convention and one counterexample; then explain in 100 words when "labor productivity" fails. If either is missing, return to the module parent and the sibling main article and align definitions and conventions first. Module depth is not word count; it is the ability to give a checkable judgement after changing entity, time and institution.

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### Decision table: capital accumulation, population, technology

| Check | Question | Failure signal |
| --- | --- | --- |
| capital accumulation | Can the concept be tied to an observable proxy rather than a label? | The proxy tracks the name, not behaviour |
| population | Can the mechanism be tested independently, with a counterexample? | Only a story remains, with nothing that could refute it |
| technology | Does the boundary state sample, period, institution and scale? | It reverses in another setting without explanation |

### Point-by-point knowledge check (ECO-M09)

This module registers 6 knowledge points: capital accumulation; population; technology; human capital; productivity; growth accounting and endogenous growth. The checklist below gathers the review requirement for each point so readers and editors can match it to the text, figures and sources; it reorganises existing register information and adds no new factual claims or data.

- capital accumulation (linked articles: ECO-017, ECO-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- population (linked articles: ECO-017, ECO-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- technology (linked articles: ECO-017, ECO-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- human capital (linked articles: ECO-017, ECO-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- productivity (linked articles: ECO-017, ECO-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.
- growth accounting and endogenous growth (linked articles: ECO-017, ECO-037): check that the definition, mechanism, scope conditions and a reproducible example are all present, and that wording is consistent across linked articles; add or narrow the relevant paragraph if anything is missing.

## Related

- Continue with: Total Factor Productivity and Growth Accounting: Solow Residual, Capital Deepening and Technology Diffusion (ECO-083), Demographic Transition, Savings and Potential Growth (ECO-098).
- Required prerequisites: GDP and National Accounts (ECO-011), Investment and Capital Formation (ECO-016).
- Related reading: The Business Cycle (ECO-018), Price Indices and Inflation (ECO-013).
- Investment analysis: Real Returns and Purchasing Power (INV-003).
- Background entry points: [5][6]; for finding official data and rules on the topic, not a substitute for evidence in the body.

## Figures in plain language

The three figures below check the mechanism, boundary and comparison in this article; labels come from its own sections, not new data.

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">Growth and Productivity: mechanism chain</title>
    <desc id="fig-batch-chain-desc">Growth and Productivity — three-step structure: problem, mechanism, judgment. Labels come from the article's sections, not new data.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Growth and Productivity: mechanism chain</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Labels come from the article's sections; all three steps matter.</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Problem</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Growth comes</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">from more inputs…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Growth comes</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">from more</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">inputs or more</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">output per</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">input; sustained…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Definition</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Economic growth…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Definition:</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Economic growth</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">is a sustained</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">increase in</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real output…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">Worked example</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">economy's real…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Suppose an</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economy's real</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">GDP grows 3.0%</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">a year, total</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">hours grow…</text>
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
  <figcaption>Figure 2: Growth and Productivity — mechanism chain: problem, mechanism, judgment. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">Growth and Productivity: boundary</title>
    <desc id="fig-batch-boundary-desc">Separates conditions where the claim holds from those where it fails; a local example is not universal.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Growth and Productivity: when does it hold?</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">Check the conditions before the conclusion</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">If conditions, definitions or samples change, recompute the conclusion</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Holds</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Economic growth is a</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sustained increase in real</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">output, usually measured by</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">real GDP.…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Fails / rewrite</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Growth is the same as</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">productivity growth.</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">Boundary illustration; sample is the article's own argument; units as stated in the text.</text>
  </svg>
  <figcaption>Figure 3: Growth and Productivity — boundary: when the claim holds, and when it fails. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">Growth and Productivity: object, conditions and common mistakes</title>
    <desc id="fig-batch-compare-desc">Three rows compare the concept, its conditions and common mistakes; comparison is not equivalence and does not replace a definition.</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Growth and Productivity: object, conditions and common mistakes at a glance</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">This article</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">Commonly confused</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Object</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Growth comes from</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">more inputs or more…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Adjacent concepts / common claims</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">Conditions</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Economic growth is a</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">sustained increase…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">Growth is the same as</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">productivity growth.…</text>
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
  <figcaption>Figure 4: Growth and Productivity — comparison of object, conditions and common mistakes. Sample: the article's own argument; units as stated in the text.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-017-gdppc-5-en-t wbf-eco-017-gdppc-5-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-017-gdppc-5-en-t">GDP per capita (2015 constant US$): five economies (1990–2024)</title>
<desc id="wbf-eco-017-gdppc-5-en-d">World Bank GDP per capita in constant 2015 US dollars, converted to thousands; complete annual observations for five economies from 1990 to 2024 (35 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.4 53.2,214.2 64.4,213.9 75.5,213.6 86.7,213.2 97.9,212.9 109.1,212.6 120.2,212.2 131.4,211.9 142.6,211.6 153.8,211.2 164.9,210.8 176.1,210.3 187.3,209.7 198.5,209.1 209.6,208.3 220.8,207.3 232.0,206.0 243.2,205.1 254.4,204.1 265.5,202.8 276.7,201.6 287.9,200.5 299.1,199.4 310.2,198.2 321.4,197.0 332.6,195.8 343.8,194.5 354.9,193.1 366.1,191.8 377.3,191.3 388.5,189.2 399.6,188.3 410.8,186.7 422.0,185.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,122.8 53.2,124.2 64.4,122.2 75.5,120.9 86.7,118.3 97.9,116.8 109.1,114.3 120.2,111.0 131.4,107.5 142.6,103.6 153.8,100.3 164.9,100.4 176.1,99.5 187.3,97.2 198.5,93.8 209.6,90.7 220.8,88.4 232.0,87.1 243.2,88.1 254.4,92.5 265.5,90.3 276.7,89.3 287.9,87.4 299.1,85.7 310.2,83.5 321.4,80.6 332.6,79.2 343.8,76.8 354.9,73.5 366.1,70.6 377.3,74.2 388.5,65.7 399.6,62.8 410.8,59.5 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,147.5 53.2,145.4 64.4,145.0 75.5,145.6 86.7,145.1 97.9,143.6 109.1,141.6 120.2,140.7 131.4,142.3 142.6,142.7 153.8,140.6 164.9,140.5 176.1,140.7 187.3,139.8 198.5,138.2 209.6,136.7 220.8,135.6 232.0,134.2 243.2,135.2 254.4,140.1 265.5,136.9 276.7,136.9 287.9,135.5 299.1,133.7 310.2,132.9 321.4,131.3 332.6,130.6 343.8,129.2 354.9,128.3 366.1,128.5 377.3,132.0 388.5,128.6 399.6,127.0 410.8,125.9 422.0,125.8"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,145.4 53.2,142.4 64.4,141.4 75.5,142.7 86.7,141.0 97.9,140.1 109.1,139.5 120.2,138.2 131.4,136.6 142.6,134.9 153.8,132.7 164.9,131.4 176.1,131.8 187.3,132.3 198.5,131.3 209.6,130.5 220.8,127.1 232.0,124.3 243.2,123.3 254.4,128.3 265.5,124.5 276.7,119.2 287.9,118.9 299.1,118.7 310.2,117.0 321.4,116.1 332.6,114.6 343.8,112.0 354.9,111.1 366.1,110.2 377.3,114.5 388.5,110.5 399.6,108.5 410.8,109.8 422.0,110.1"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.3 53.2,215.3 64.4,215.3 75.5,215.2 86.7,215.2 97.9,215.1 109.1,215.0 120.2,215.0 131.4,214.9 142.6,214.8 153.8,214.8 164.9,214.7 176.1,214.7 187.3,214.6 198.5,214.4 209.6,214.3 220.8,214.2 232.0,214.0 243.2,214.0 254.4,213.8 265.5,213.6 276.7,213.5 287.9,213.4 299.1,213.2 310.2,213.0 321.4,212.8 332.6,212.5 343.8,212.3 354.9,212.1 366.1,212.0 377.3,212.3 388.5,211.9 399.6,211.6 410.8,211.2 422.0,210.9"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">72.2 thousand USD (2015 constant)</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-4.8 thousand USD (2015 constant)</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 5: GDP per capita (2015 constant US$): five economies (1990–2024). Unit: thousand USD (2015 constant); sample: 5 countries, complete annual series from 1990 to 2024, 35 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GDP.PCAP.KD), see source [3]; reproducible data table: docs/data-verification/wb-eco-017-gdppc.csv.</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-017-gdp-per-capita-ppp-6-en-t wbf-eco-017-gdp-per-capita-ppp-6-en-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-017-gdp-per-capita-ppp-6-en-t">GDP per capita, PPP (constant 2021 international $): five countries (1990–2025)</title>
<desc id="wbf-eco-017-gdp-per-capita-ppp-6-en-d">World Bank GDP per capita at purchasing power parity in constant 2021 international dollars; complete annual observations for five countries from 1990 to 2025 (36 years).</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,215.3 52.9,215.0 63.7,214.5 74.6,214.0 85.4,213.4 96.3,212.9 107.1,212.4 118.0,211.9 128.9,211.4 139.7,210.9 150.6,210.3 161.4,209.6 172.3,208.8 183.1,207.9 194.0,206.8 204.9,205.5 215.7,204.0 226.6,201.9 237.4,200.4 248.3,198.8 259.1,196.7 270.0,194.8 280.9,193.1 291.7,191.3 302.6,189.4 313.4,187.5 324.3,185.6 335.1,183.5 346.0,181.3 356.9,179.2 367.7,178.3 378.6,174.9 389.4,173.5 400.3,171.0 411.1,168.6 422.0,166.0"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,125.3 52.9,126.6 63.7,124.7 74.6,123.4 85.4,120.7 96.3,119.3 107.1,116.7 118.0,113.5 128.9,110.0 139.7,106.1 150.6,102.8 161.4,102.9 172.3,102.0 183.1,99.7 194.0,96.3 204.9,93.2 215.7,90.9 226.6,89.6 237.4,90.7 248.3,95.1 259.1,92.8 270.0,91.8 280.9,90.0 291.7,88.2 302.6,86.0 313.4,83.2 324.3,81.8 335.1,79.4 346.0,76.1 356.9,73.1 367.7,76.8 378.6,68.3 389.4,65.3 400.3,62.1 411.1,59.3 422.0,56.7"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,142.7 52.9,140.4 63.7,140.0 74.6,140.7 85.4,140.1 96.3,138.4 107.1,136.2 118.0,135.2 128.9,136.9 139.7,137.4 150.6,135.1 161.4,135.1 172.3,135.2 183.1,134.2 194.0,132.4 204.9,130.9 215.7,129.6 226.6,128.1 237.4,129.2 248.3,134.5 259.1,131.1 270.0,131.1 280.9,129.5 291.7,127.6 302.6,126.6 313.4,124.9 324.3,124.1 335.1,122.5 346.0,121.6 356.9,121.8 367.7,125.6 378.6,121.9 389.4,120.2 400.3,119.0 411.1,118.8 422.0,117.1"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,129.5 52.9,125.7 63.7,124.5 74.6,126.0 85.4,124.0 96.3,122.8 107.1,122.1 118.0,120.4 128.9,118.4 139.7,116.3 150.6,113.5 161.4,112.0 172.3,112.4 183.1,113.0 194.0,111.8 204.9,110.8 215.7,106.5 226.6,103.1 237.4,101.8 248.3,108.0 259.1,103.3 270.0,96.6 280.9,96.3 291.7,96.0 302.6,93.8 313.4,92.7 324.3,90.8 335.1,87.6 346.0,86.4 356.9,85.3 367.7,90.7 378.6,85.7 389.4,83.2 400.3,84.8 411.1,85.1 422.0,84.8"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.3 52.9,214.4 63.7,214.2 74.6,214.1 85.4,213.9 96.3,213.6 107.1,213.3 118.0,213.2 128.9,213.0 139.7,212.6 150.6,212.5 161.4,212.3 172.3,212.2 183.1,211.8 194.0,211.3 204.9,210.9 215.7,210.4 226.6,209.9 237.4,209.7 248.3,209.1 259.1,208.5 270.0,208.1 280.9,207.6 291.7,207.1 302.6,206.4 313.4,205.5 324.3,204.6 335.1,203.8 346.0,203.0 356.9,202.6 367.7,203.7 378.6,202.3 389.4,201.2 400.3,200.1 411.1,198.9 422.0,197.5"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">82952 constant 2021 international $</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-4354 constant 2021 international $</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">China</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">United States</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">Japan</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">Germany</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">India</text>
</svg>
  <figcaption>Figure 6: GDP per capita, PPP (constant 2021 international $): five countries (1990–2025). Unit: constant 2021 international $; sample: 5 countries, complete annual series from 1990 to 2025, 36 annual observations (China, United States, Japan, Germany, India); Source: World Bank Open Data (NY.GDP.PCAP.PP.KD), see source [12]; reproducible data table: docs/data-verification/wb-eco-017-gdp-per-capita-ppp.csv.</figcaption>
</figure>

## Exercises

1. **Concept check.** Real GDP grows 4.0% and total hours grow 2.0%. What is approximate labor productivity growth?
2. **Calculation.** Real GDP per capita, a teaching assumption stated in constant prices and in yuan, rises from 20,000 to 24,000 over 10 years. Find the annual compound growth rate and the approximate doubling time using the rule of 70 (doubling years ≈ `70 ÷ annual growth rate in percent`).
3. **Conditions.** Why is capital accumulation alone unlikely to sustain rapid growth in output per person?
4. In 100 words, state the core metric in "Growth and Productivity", including its denominator and unit.
5. Write "economic growth" and "labor productivity" as observable variables and name the time gap between them.
6. Find one rule change in "total factor productivity" and explain how it changes sample coverage.
7. In "Growth and Productivity": Run a counterfactual with this article's method: change one variable and hold the rest fixed.
8. In "Growth and Productivity": If you switched to an independent source, which order of magnitude would move most, and why?
9. In "Growth and Productivity": Write one falsifiable claim with an observable signal, a waiting period and a review metric.
10. **Transfer.** Apply the mechanism of "economic growth" from "Growth and Productivity" to a new situation you know well. State its preconditions, transmission steps and one counterexample that would make the mechanism fail.
11. **Evidence grades.** Identify one factual statement, one teaching inference and one counterfactual in "Growth and Productivity". Explain what evidence each type of claim would need to stand.
12. **Source check (advanced).** In "Growth and Productivity", which claim does registered core source [1] ("Principles of Economics 3e, 20.2 Labor Productivity and Economic Growth") support? State the claim and give two checks for the source's currency and definition.
13. **Cross-article synthesis (advanced).** The Related section notes: Required prerequisites: GDP and National Accounts (ECO-011), Investment and Capital Formation (ECO-016). Using the core concepts of "Growth and Productivity", explain this connection and state one difference in question, evidence or boundary between this article and one of the related articles.

<details>
<summary>Suggested answers</summary>

**1.** About `4.0%-2.0% = 2.0%`. The exact value is `1.04 ÷ 1.02 - 1 ≈ 1.96%`.

**2.** `(24,000 ÷ 20,000)^(1/10) - 1 ≈ 1.84%`; doubling takes about `70 ÷ 1.84 ≈ 38` years.

**3.** Capital per worker faces diminishing marginal product; sustained growth requires technology, human capital, and institutional improvement, and must cover population growth and depreciation.

**12.** Reference answer: source [1] is OpenStax, "Principles of Economics 3e, 20.2 Labor Productivity and Economic Growth" (https://openstax.org/books/principles-economics-3e/pages/20-2-labor-productivity-and-economic-growth, accessed 2026-10-30), registered as a core source; its supported claim is row [1] of the source-to-claim map — answers should state that claim in their own words and say whether it is a definition, statistical measure or institutional background. Currency and definition checks: (1) compare the access date with the reference period or clause version cited in the article; (2) re-open the source page to confirm the indicator code, units or clause wording have not changed, and if they have, re-check the claim against the source-to-claim map.

**13.** Reference answer: Required prerequisites: GDP and National Accounts (ECO-011), Investment and Capital Formation (ECO-016). In light of the article's core idea: Economic growth is a sustained increase in real output, usually measured by real GDP.  Also state the boundary or counterexample: Real, not nominal.  The difference from a related article can lie in the object of study, data or sample definition, or the conditions under which the conclusion travels; credit any answer consistent with the texts.

</details>

## Statistical and institutional background

The official statistical definitions and institutional background for this topic are available in [4]. These pages are used to check concept boundaries and data entry points; they do not replace the dated figures in the main text.

## Archival and documentary photographs

These photographs supplement the objects, institutions or historical background discussed above. They come from open-licence sources that permit commercial reuse and adaptation; they support the text and do not replace its explanatory or data figures.

<div data-photo="PH-ECO-017-01"></div>

<div data-photo="PH-ECO-017-02"></div>

## Source-to-claim map

This table maps each registered source to the claim it supports, so readers can check each item in order. Numbering matches the source list below; it adds no new sources and does not use one source to support claims it does not cover.

| Source | Claim supported |
| --- | --- |
| [1] OpenStax | Labor productivity is the value each employed person creates per unit of input; human capital, technological change, and economies of scale are its determinants; sustained GDP-per-capita growth depends on productivity or complementary capital; compound growth follows GDP start × (1 + growth rate)^years. |
| [2] OpenStax | Physical capital, human capital, and technology are components of economic growth; capital deepening is a rise in capital per person; growth accounting decomposes the contributions of inputs and productivity; a per-capita production function relates output to capital, human capital, and technology per person. |
| [3] World Bank | The indicator is the percentage change over the previous year in constant-price (base year 2015) GDP per capita in U.S. dollars, drawn from official national statistics, OECD data, and World Bank staff estimates. |
| [4] IMF | The page provides an official statistical, institutional or data entry point for background reading; specific figures in the article remain supported by the existing sources. |
| [5] FRED | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [6] World Bank | Official data and institutional entry point for further reading only; specific numbers and judgements in the body still follow the original sources. |
| [7] World Bank | The World Bank Open Data indicator “Households and NPISHs Final consumption expenditure per capita growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [8] World Bank | The World Bank Open Data indicator “Adjusted net national income per capita (annual % growth)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [9] World Bank | The World Bank Open Data indicator “GNI per capita growth (annual %)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [10] World Bank | The World Bank Open Data indicator “Renewable electricity (% in total electricity output)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [11] World Bank | The World Bank Open Data indicator “Net ODA received per capita (current US$)” provides a cross-country statistical definition and data entry point for background checking; dated figures and judgements in the article remain attributed to its existing sources. |
| [12] World Bank | Used to show long-run GDP per capita at constant 2021 international dollars in five countries; output per person is not the same as productivity growth or welfare. |

## Sources

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "20.2 Labor Productivity and Economic Growth." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/20-2-labor-productivity-and-economic-growth> (accessed 2026-10-30)
2. Same book, "20.3 Components of Economic Growth." <https://openstax.org/books/principles-economics-3e/pages/20-3-components-of-economic-growth> (accessed 2026-10-30)
3. World Bank. "GDP per capita growth (annual %)." CC BY-4.0. <https://data.worldbank.org/indicator/NY.GDP.PCAP.KD.ZG> (accessed 2026-10-30)
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm> (accessed 2026-11-25)
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/> (accessed 2026-11-25)
7. World Bank. *Households and NPISHs Final consumption expenditure per capita growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NE.CON.PRVT.PC.KD.ZG> (accessed 2026-12-19)
8. World Bank. *Adjusted net national income per capita (annual % growth) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.ADJ.NNTY.PC.KD.ZG> (accessed 2026-12-19)
9. World Bank. *GNI per capita growth (annual %) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/NY.GNP.PCAP.KD.ZG> (accessed 2026-12-19)
10. World Bank. *Renewable electricity (% in total electricity output) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/4.1_SHARE.RE.IN.ELECTRICITY> (accessed 2026-12-19)
11. World Bank. *Net ODA received per capita (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.ODA.ODAT.PC.ZS> (accessed 2026-12-19)
12. World Bank. *World Bank Open Data indicator NY.GDP.PCAP.PP.KD: GDP per capita, PPP (constant 2021 international $)*. World Bank. <https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.KD> (accessed 2026-12-21)
