---
lang: zh-CN
title: 单利与复利
slug: simple-and-compound-interest
summary: 单利只按本金计息，复利把利息并入本金继续计息；同样的利率和期限，计息方式与复利频率不同，终值和有效年利率就会不同。
---

## 定义

单利（simple interest）只按原始本金计息，利息不并入本金。复利（compound interest）每期把利息并入本金，下一期按“本金 + 已计利息”计息，即“利息的利息”。单利增长是线性的，复利增长会随时间加速。

## 直觉

1,000 元、年利率 5%、三年。单利每年利息 50 元，终值 1,150 元。复利第一年 50 元，第二年按 1,050 元计息得 52.50 元，第三年按 1,102.50 元计息得 55.13 元，终值 1,157.63 元；多出的 7.63 元来自利息继续计息。

## 正式表达

单利利息与终值：

<div class="formula" role="math" aria-label="单利利息等于现值乘利率乘时间">I = PV × r × t</div>

<div class="formula" role="math" aria-label="单利终值等于现值乘一加利率乘时间">FV = PV × (1 + r × t)</div>

复利终值：

<div class="formula" role="math" aria-label="复利终值等于现值乘一加利率的n次方">FV = PV × (1 + r)^n</div>

每年复利 `m` 次时：

<div class="formula" role="math" aria-label="复利终值等于现值乘一加利率除以m的m乘n次方">FV = PV × (1 + r/m)^(m×n)</div>

有效年利率：

<div class="formula" role="math" aria-label="有效年利率等于一加名义利率除以m的m次方减一">EAR = (1 + r/m)^m - 1</div>

连续复利：

<div class="formula" role="math" aria-label="连续复利终值等于现值乘e的利率乘时间次方">FV = PV × e^(r×t)</div>

`PV` 是本金（即期初现值，单位为货币），`e ≈ 2.71828`，利率一律用小数表示。符号含义随公式变化，不能混用：

- `I = PV × r × t` 与 `FV = PV × (1 + r × t)`：`r` 为年名义利率，`t` 为年数；
- `FV = PV × (1 + r)^n`：`r` 为**每期**利率，`n` 为**期数**，两者时点单位必须一致（年利率配年数、月利率配月数）；
- `FV = PV × (1 + r/m)^(m×n)` 与 `EAR = (1 + r/m)^m - 1`：`r` 为年名义利率，`m` 为每年复利次数，`n` 为年数（`m×n` 才是总期数，每期利率是 `r/m`）；
- `FV = PV × e^(r×t)`：`r` 为按连续复利报价的年名义利率，`t` 为年数。

本文金额均为教学假设；用于真实产品时必须写明币种、利率口径与计息频率。

复利按 OpenStax 的定义是后续期间以前期已赚利息为基础继续计息，即“利息的利息”，终值公式为 FV = PV × (1 + r)^n[1]。

## 适用条件与边界

1. **单利假设利息不再投资。** 教材的对照原话是第一年按单利计、第二年才是"利息的利息"[1]。哪些产品实际用单利，本文不下断言：本站未取回各法域与各类合约的计息规则，"短期货币市场工具、部分贷款与司法利息"只是本文举例。可核实的是口径确随工具而变——官方利率统计对短期利率分别加注"Annualized using a 360-day year or bank interest."与"On a discount basis."[3]。
2. **复利假设利息按同一利率再投资。** 提前支取、浮动利率、税费会改变结果。
3. **名义利率必须与频率一起读。** 12% 按年复利与 12% 按月复利不同[2]，比较时应换算为有效年利率。
4. **负利率下公式仍成立。** 但终值低于现值，“钱一定变多”不成立。
5. **通胀、税收和信用风险不在公式内。** 名义金额不等于购买力。
6. **连续复利是理论极限。** 它不等于所有产品的实际计息方式。

## 例子与计算

以下均为教学假设。

**单笔。** `PV = 1,000` 元，年名义利率 `r = 5%`，`t = 3` 年：

- 单利：`FV = 1,000 × (1 + 0.05 × 3) = 1,000 × 1.15 = 1,150` 元。
- 复利：`FV = 1,000 × 1.05³ = 1,157.63` 元（`1.05³ = 1.157625`）。
- 差额：`1,157.63 - 1,150 = 7.63` 元，即第二、三年对已计利息再计息的部分（第二年 2.50 元、第三年 5.13 元）。

**频率。** 名义年利率必须与复利频率一起读：同为 12%，按年复利时 EAR 就是 12%，按月复利（每期利率 `0.12/12 = 1%`）时 EAR 高于 12%，约 12.68%。不同频率的逐期对照与完整算例见利率种类与口径主文（FIN-012），本文不重复展开。同一个“12%”因频率不同而含义不同。

**长期。** 1,000 元、5%、30 年：单利终值 `2,500` 元，复利终值 `4,321.94` 元；期限越长，差额越大。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-interest-title fig-interest-desc" viewBox="0 0 520 220" width="100%">
    <title id="fig-interest-title">单利与复利三年增长比较</title>
    <desc id="fig-interest-desc">在百分之五利率下，一千元按单利增长为每年增加五十元，按复利三年后达到一千一百五十七点六三元。</desc>
    <line x1="70" y1="180" x2="480" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="70" y1="30" x2="70" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="60" y="196">0</text>
      <text x="160" y="196">1</text>
      <text x="260" y="196">2</text>
      <text x="360" y="196">3 年</text>
      <text x="30" y="184">1,000</text>
      <text x="30" y="124">1,100</text>
      <text x="30" y="64">1,200</text>
    </g>
    <polyline points="70,180 170,150 270,120 370,90" fill="none" stroke="var(--muted)" stroke-width="2"></polyline>
    <polyline points="70,180 170,150 270,118.5 370,85.4" fill="none" stroke="var(--accent)" stroke-width="2"></polyline>
    <g fill="var(--muted)" font-size="10" font-family="inherit">
      <text x="380" y="104">单利</text>
      <text x="380" y="78" fill="var(--accent)">复利</text>
    </g>
  </svg>
  <figcaption>图 1：1,000 元按 5% 单利与复利三年的增长路径（教学假设，不表示真实产品收益）。</figcaption>
</figure>

表 1：单利与复利终值（单位：元，教学假设）

| 年末 | 单利终值 | 复利终值 |
| ---: | ---: | ---: |
| 0 | 1,000.00 | 1,000.00 |
| 1 | 1,050.00 | 1,050.00 |
| 2 | 1,100.00 | 1,102.50 |
| 3 | 1,150.00 | 1,157.63 |



## 常见误解

- **复利保证高收益。** 错，收益率可为负，费用与税也会侵蚀收益。
- **名义利率相同，收益就相同。** 错，复利频率不同，有效年利率不同。
- **单利总是低于复利。** 错，正利率且期限超过一个计息期时通常如此；期限不足一期或负利率时不能机械套用。
- **年利率就是实际年成本。** 错：名义利率必须与复利频率一起读[2]；**以美国披露规则为例**，12 CFR §1026.4 逐字为 "The finance charge is the cost of consumer credit as a dollar amount. It includes any charge payable directly or indirectly by the consumer and imposed directly or indirectly by the creditor as an incident to or a condition of the extension of credit"[4]，即作为授信条件向消费者收取的应付费用属于 finance charge，年化成本再由它推得——本站未取回中国或欧盟的同类披露条文，故这一项只是美国法域下的例子，不代表各法域口径一致；短期利率还按 360 天或贴现基础报价[3]。三项各自改变"同一个百分数"的实际成本。

名义利率必须结合复利频率解读：1.5% 的月利率按 (1+0.015)^12−1 折算，有效年利率为 19.56%，这是 OpenStax 例算给出的口径[2]。

## 对账单：把利率、频率、费用、期限分开

先拆四栏：年利率、计息频率、费用、期限。1,000 元、5%、三年：按年复利 1,157.63 元，按月 1,161.47 元，频率只多 3.84 元；同样 5%，30 年按月 4,467.74 元，时间把 3.84 元放大成 145.80 元。

再把费用放进同一张对账单：每年 1% 费用，净利率 4%，三年 1,124.86 元，比无费用少 32.77 元；这 32.77 元已经大于“按月 vs 按年”的 3.84 元。短期小额账户，费用比频率更重要；长期账户，两者共同放大。

负利率要单独一行：年利率 -5%、三年，单利 850.00 元，复利 857.38 元。复利终值更高，是因为每期在缩小的基数上计息，不是收益改善。看到“复利”宣传，先问利率符号、费用和期限。

反证条件：若产品在同一期限、同一频率、同一费用口径下仍高出 30 个基点以上，才值得进一步比较流动性；若只换频率、不说费用，比较不成立。残余风险是提前支取罚息和税费，对账单上未必写。

税费会改变排序：若利息每年按 20% 征税，5% 税前变 4% 税后，三年终值 1,124.86 元，与 1% 费用情形接近；税和费用同时存在时，实际收益率要按 (1+r×(1-t)-f) 逐年重算，不能把两个百分比直接相减。

流动性也要进对账单：定期存款提前支取可能按活期计息，货币基金赎回有到账时间，理财产品的“业绩比较基准”不是保证收益。比较产品时把期限、费用、税、流动性四行写全，再谈复利。

若把 1% 费用改成按年从账户余额扣除，实际收益率不再是简单的 4%，而是逐年按 5% 计息后再扣 1% 资产；三年终值约 1,121.68 元，比按净利率 4% 计算的 1,124.86 元更低。费用按资产还是按收益收取，对账单要写清楚。

还要把“名义利率”与“有效年利率”分开。按月计息时，有效年利率高于名义利率；若产品只报月利率，必须按复利折算后再比较。对账单上写清计息基数、闰年处理和起息日，短期产品的差异常来自这些细节，而不是来自复利公式本身。

## 边界算例：频率、费用与负利率

以 1,000 元、三年、年利率 5% 为例。按年复利，终值为 1,000 × 1.05³ = 1,157.63 元；按月复利，月利率为 5%/12，终值为 1,000 × (1 + 0.05/12)³⁶ = 1,161.47 元。频率只多出 3.84 元，因为期限短、利率低；把期限拉到 30 年，按年复利为 4,321.94 元，按月复利为 4,467.74 元，差距扩大到 145.80 元。

费用会把复利优势反过来用。若每年收 1% 费用，净年利率变为 4%，三年终值为 1,124.86 元；与无费用的 1,157.63 元相比少 32.77 元。这个差距大于“按月 vs 按年”的 3.84 元。也就是说，对短期小额账户，费用往往比复利频率更重要；对长期账户，两者都会放大。

负利率下，复利也不是“越多越好”。年利率 -5%、三年：单利为 1,000 × (1 - 0.05 × 3) = 850.00 元；复利为 1,000 × 0.95³ = 857.38 元。复利终值反而高 7.38 元，因为每一期都在缩小的基数上计息；但这不意味着负利率是好事，只说明“复利方向随利率符号改变”。

| 情景 | 计算 | 终值（元） |
| --- | --- | ---: |
| 5%，按年，3 年 | 1,000 × 1.05³ | 1,157.63 |
| 5%，按月，3 年 | 1,000 × (1 + 0.05/12)³⁶ | 1,161.47 |
| 5%，按月，30 年 | 1,000 × (1 + 0.05/12)³⁶⁰ | 4,467.74 |
| 5%，扣 1% 年费，3 年 | 1,000 × 1.04³ | 1,124.86 |
| -5%，单利，3 年 | 1,000 × (1 - 0.15) | 850.00 |
| -5%，复利，3 年 | 1,000 × 0.95³ | 857.38 |

边界条件很清楚：比较产品时，先统一期限、频率和费用口径；短期看费用，长期看频率与费用共同作用；负利率下“复利终值更高”只说明基数递减，不是收益改善。若产品宣传“复利让你多赚”，却不说费用和期限，这个比较不成立。表中 1,124.86 元的差额来自费用复利，不是本金变化。

## 关联



- 先修：货币的时间价值（FIN-009）。
- 后续：现值与现金流贴现（FIN-011）、利率种类与口径（FIN-012）、债券的权利与现金流（MKT-004）、实际收益与购买力（INV-003）。
- 应用：存款、贷款、信用卡，以及现金与货币市场工具（MKT-002）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

单利只对本金计息，复利对本金和已计利息计息；计息频率越高，有效年利率越高。名义年利率 5%、按月复利，有效年利率约为 5.12%；连续复利则约为 5.13%。比较产品时，不能只看“年利率”，要问计息频率、费用扣除时点和提前还款规则。长期资金的差异会被时间放大：30 年后，1% 的费用差可能吃掉相当一部分终值。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">单利与复利：机制链</title>
    <desc id="fig-batch-chain-desc">单利与复利 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单利与复利：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单利只按本金计息，复</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">利把利息并入本金继续…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单利只按本金计息，</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">复利把利息并入本金</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">继续计息；同样的利</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率和期限，计息方式</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与复利频率不同，终…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：单利（simple</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">interest）只按原始…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：单利（simple</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> interest）只按原</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">始本金计息，利息不</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">并入本金。复利（co</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">mpound interest）…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">以下均为教学假设。</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">以下均为教学假设。</text>
    </g>
    <line x1="108" y1="144" x2="123" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M120 140 L125 144 L120 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="217" y1="144" x2="232" y2="144" stroke="var(--border)" stroke-width="1.1"/>
    <path d="M229 140 L234 144 L229 148" fill="none" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="14" y1="250" x2="326" y2="250" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="266" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">读法：先看问题能否成立，再看机制能否连通，最后看判断会不会越界。</text>
    <text x="14" y="280" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">若中间一步缺证据，后面的结论只能当假设，不能当事实。</text>
    <text x="14" y="294" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为结构示意，不是新的数据图；样本为本文论证。</text>
  </svg>
  <figcaption>图 2：单利与复利的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">单利与复利：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单利与复利：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单利假设利息不再投资。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">复利保证高收益。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：单利与复利的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">单利与复利：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">单利与复利：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单利只按本金计息，复利把</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">利息并入本金继续计息；同…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单利假设利息不再投资。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">复利保证高收益。</text>
    </g>
    <g>
      <rect x="14" y="168" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="188" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">检查</text>
      <text x="82" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先定义，再比较；不能只看</text>
      <text x="82" y="204" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">名称</text>
      <text x="200" y="188" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关不等于因果，局部不等于普遍</text>
    </g>
    <text x="14" y="244" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为比较示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：单利与复利的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-fin-010-title p7-fin-010-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-fin-010-title">1,000 元在不同频率与期限下的终值</title>
    <desc id="p7-fin-010-desc">5% 按年、按月与扣 1% 费用后的三年终值，以及 30 年按月终值；教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">元终值</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">3年按年</text>
      <rect x="180.0" y="60" width="54.4" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="242.4" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,157.63</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">3年按月</text>
      <rect x="180.0" y="114" width="54.6" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="242.6" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,161.47</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">扣1%费用</text>
      <rect x="180.0" y="168" width="52.9" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="240.9" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">1,124.86</text>
    </g>
    <g>
      <text x="18" y="238" fill="var(--text)" font-size="11.5" font-family="inherit">30年按月</text>
      <rect x="180.0" y="222" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="238" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">4,467.74</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：1,000 元在不同频率与期限下的终值。5% 按年、按月、扣 1% 费用与 30 年按月；教学算例。</figcaption>
</figure>



## 练习

1. **概念辨别。** 哪种计息方式每期只按原始本金计息？A. 复利；B. 单利；C. 连续复利；D. 有效年利率。
2. **计算。** 2,000 元、6%、4 年，单利与复利终值各是多少？差额多少？
3. **适用条件。** A 产品名义年利率 12%、按月复利；B 产品有效年利率 12.2%。哪个实际年利率更高？为什么不能直接比较两个“12%”？
4. 用本文的框架说明「单利」与「复利」之间的因果链，并给出一个可观察指标。
5. 结合《单利与复利》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **概念迁移。** 把《单利与复利》中“单利”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
7. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“单利”的常见误读，用一个反例或数量级估算说明它为什么不成立。
8. **来源复核（高阶）。** 在《单利与复利》中，核心来源[1]《Principles of Finance 2e, 7.2 Time Value of Money (TVM) Basics》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：货币的时间价值（FIN-009）。请结合《单利与复利》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《单利与复利》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《单利与复利》的图 1：单利与复利三年增长比较。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** B。 依据：单利（simple interest）只按原始本金计息，利息不并入本金。

**2.** 单利 `2,000 × (1 + 0.06 × 4) = 2,480` 元；复利 `2,000 × 1.06⁴ = 2,524.95` 元；差额 `44.95` 元。

**3.** A 更高：用本文公式 `EAR = (1 + r/m)^m - 1`，取 `r = 0.12`、`m = 12`，得约 12.68%，高于 B 的 12.2%；名义利率没有说明复利频率，不能直接比较。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 7.2 Time Value of Money (TVM) Basics》（https://openstax.org/books/principles-finance-2e/pages/7-2-time-value-of-money-tvm-basics，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：货币的时间价值（FIN-009）。结合本文的核心内容：单利（simple interest）只按原始本金计息，利息不并入本金。 作答时还应写出边界或反例：单利假设利息不再投资。 教材的对照原话是第一年按单利计、第二年才是"利息的利息"[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：单利（simple interest）只按原始本金计息，利息不并入本金。 边界或前提：单利假设利息不再投资。 教材的对照原话是第一年按单利计、第二年才是"利息的利息"[1]。

**11.** 参考答案：图 1「单利与复利三年增长比较」。图注：图 1：1,000 元按 5% 单利与复利三年的增长路径（教学假设，不表示真实产品收益）。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-010-01"></div>

<div data-photo="PH-FIN-010-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 复利是后续期间以前期已赚利息为基础继续计息，即“利息的利息”；终值公式为 FV = PV × (1 + r)^n。同页逐字对比单利与复利："Simple interest applies to year 1 while compound interest or “interest on interest” applies to year 2." |
| [2] OpenStax | 名义利率必须结合复利频率解读；1.5% 的月利率按 (1+0.015)^12−1 计算，有效年利率为 19.56%。 |
| [3] Board of Governors of the Federal Reserve System | 短期利率的计息与报价口径由脚注逐项标注，逐字为"Annualized using a 360-day year or bank interest."与"On a discount basis."；同一发布还把联邦基金有效利率追溯到 Report of Selected Money Market Rates (FR 2420)，说明这些口径用于货币市场类利率。 |
| [4] eCFR (Electronic Code of Federal Regulations) | 年化成本里是否含费用的定义逐字为"The finance charge is the cost of consumer credit as a dollar amount. It includes any charge payable directly or indirectly by the consumer and imposed directly or indirectly by the creditor as an incident to or a condition of the extension of credit"，即作为授信条件向消费者收取的应付费用属于 finance charge（该节另列除外项）。 本节是美国披露规则（Regulation Z 的一部分）；本站未取回中国或欧盟的同类条文，因此它不支撑任何跨法域的成本口径断言。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Insurance and financial services (% of service imports, BoP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Logistics performance index: Frequency with which shipments reach consignee within scheduled or expected time (1=low to 5=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Tariff rate, applied, simple mean, manufactured products (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Tariff rate, most favored nation, simple mean, manufactured products (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Tariff rate, applied, simple mean, all products (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Tariff rate, applied, simple mean, primary products (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “7.2 Time Value of Money (TVM) Basics.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/7-2-time-value-of-money-tvm-basics>（访问日期：2026-10-30）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “8.4 Stated versus Effective Rates.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/8-4-stated-versus-effective-rates>（访问日期：2026-10-30）
3. Board of Governors of the Federal Reserve System. “H.15 Selected Interest Rates.” 美国政府作品，17 U.S.C. §105（页内嵌入的第三方图表不在此范围内）。 <https://www.federalreserve.gov/releases/h15/default.htm>（访问日期：2026-11-03）
4. Consumer Financial Protection Bureau. “12 CFR §1026.4 Finance charge.” eCFR. 美国政府作品，17 U.S.C. §105；eCFR 自述非正式法律版本。 <https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-A/section-1026.4>（访问日期：2026-11-03）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Insurance and financial services (% of service imports, BoP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/BM.GSR.INSF.ZS>（访问日期：2026-12-19）
8. World Bank. *Logistics performance index: Frequency with which shipments reach consignee within scheduled or expected time (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.TIME.XQ>（访问日期：2026-12-19）
9. World Bank. *Tariff rate, applied, simple mean, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.SM.AR.ZS>（访问日期：2026-12-19）
10. World Bank. *Tariff rate, most favored nation, simple mean, manufactured products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MANF.SM.FN.ZS>（访问日期：2026-12-19）
11. World Bank. *Tariff rate, applied, simple mean, all products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.MRCH.SM.AR.ZS>（访问日期：2026-12-19）
12. World Bank. *Tariff rate, applied, simple mean, primary products (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.TAX.TCOM.SM.AR.ZS>（访问日期：2026-12-19）
