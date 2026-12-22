---
lang: zh-CN
title: 相对估值的可比性
slug: comparability-in-relative-valuation
summary: 相对估值先看可比性，再看倍数：先定义问题与同业，统一日期、资本结构与会计口径，再解释差异；示例数字均为假设。
---

## 问题与输出

相对估值用可比公司的定价来推断目标公司值多少。它回答“相对于谁、贵多少”，输出是可辩护的同业集合、统一口径的倍数、差异调整和区间，而不是“便宜”或“贵”的结论。倍数只是标准化价格的工具；没有可比性，倍数越精确越误导。

## 输入与数据要求

目标与候选同业的 3–5 年报表、分部收入、地区、客户、会计政策、股数、债务与现金；同一日期的股价；历史或前瞻的盈利口径。先写筛选标准，再看倍数，避免事后挑选样本。数据应来自申报文件与附注，记录财年、币种和调整项。若同业跨行业经营，按分部拆分或剔除不可比部分；不要为了凑样本而放宽标准。


SEC 的投资者指南提醒，任何一张报表都讲不完整的故事：利润表、资产负债表与现金流量表要一起读，比较不同公司时还得先核对各自的报表口径，不能只看一个数字[1]。倍数的定义与算法（P/E、P/B、P/S、P/CF），以及“单个倍数本身信息有限，只有与同业或自身历史比较才有意义”，取自 OpenStax 的商业金融章节[2]。

## 假设

示例均为教学假设，金额均为同一示例币种、比率无单位：目标公司股价 30，EPS 2.0，P/E 15.0；100 股，市值 3,000；债务 1,000、现金 200，净债务 800，EV 3,800；EBITDA 475，EV/EBITDA 8.0，净债务/EBITDA 1.7。同业中位数 P/E 18.0、EV/EBITDA 7.0、净债务/EBITDA 0.5；目标增速 6%，同业 10%。

## 步骤

1. 定义问题：比较估值、增长还是资本结构？不同问题用不同倍数。
2. 筛同业：业务模式、客户、地区、规模、增长、利润率、资本强度与会计政策相近；记录纳入与排除理由。
3. 对齐日期、币种、财年与股数；把非经常项目按同一规则调整。
4. 搭 EV 桥：`EV = 市值 + 债务 + 优先股 + 少数股东权益 - 现金`；分母用与 EV 匹配的 EBITDA 或 EBIT。
5. 计算倍数分布，用中位数与区间；样本少时不要做回归或假装精确。
6. 用企业价值口径与股权口径交叉检查，两种结果应能互相解释。
7. 解释差异：增长、利润率、再投资、风险与杠杆各占多少。
8. 反事实：若净债务从 800 降到 200，EV 为 3,200，EV/EBITDA 约 6.7，排序反转。 这里的机制与边界要说清：净债务下降 600 需要有具体的资金来源（例如以自由现金流全额偿债），而股价在对照时刻保持不变是本文的静态假设，不是可实现性证明；同时利息支出会随债务下降而减少，税前利润与 EPS 因此上升，所以 P/E 与 EV/EBITDA 不会同步变化。利息节省等于偿还额乘以平均借款利率，本文不另设利率与税率，读者需代入公司自己的平均借款利率与边际税率重算——这一步是本文 2026-11-03 的编辑判断与教学限定。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-010-chain-title fig-inv-010-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-010-chain-title">相对估值的可比性：三段判断链</title>
    <desc id="fig-inv-010-chain-desc">定问题：估值、增长还是资本结构；对齐口径：日期、币种与 EV 桥；解释差异：增长、利润率与风险</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">定问题</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">估值、增长还是资本结构</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">对齐口径</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">日期、币种与 EV 桥</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">解释差异</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">增长、利润率与风险</text>
  </svg>
  <figcaption>图 1：相对估值的可比性的三段判断链——定问题 → 对齐口径 → 解释差异。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

P/E 15.0 对 18.0 显示约 17% 折价；EV/EBITDA 8.0 对 7.0 显示约 14% 溢价。差异主要来自杠杆：目标净债务/EBITDA 为 1.7，同业为 0.5；同时目标增速更低。两个倍数都不“错”，但回答的问题不同。把 P/E 折价直接当成便宜，会把资本结构与增长差异误读为错误定价。若目标增速也是 10%，折价可能只是增长差异的补偿；若杠杆降到同业水平，EV/EBITDA 溢价也会收窄。


把价值写成“可比资产的定价除以一个共同变量”，要求可比对象在现金流、风险与增长上相似，并要求解释不同倍数给出冲突结果的原因——这一框架来自 Damodaran 的 NYU Stern 讲义[3]。

## 失败条件

- 先看倍数再挑同业，或只留下支持结论的公司；
- 混用历史与前瞻、不同财年、币种或股数；
- 会计政策不同（租赁、资本化、存货、非 GAAP）却不调整；
- 分母为负或接近零；
- 样本过小，用均值掩盖异常值；
- 忽略杠杆，拿 P/E 比较不同资本结构；
- 把同业倍数当成内在价值。

## 验证

从年报重算每个倍数；换 EBIT、P/B 或 P/S 复核；做分部加总；把目标与同业按增长和利润率分组；只有在样本足够时才用回归或 PEG；最后做纳入与排除同业的敏感性，观察结论是否稳定。

## 复现

表格列：公司、日期、价格、股数、市值、净债务、EV、分母、倍数、调整项、纳入理由。公式：`P/E = 股价/EPS`；`EV/EBITDA = (市值+净债务)/EBITDA`（示例假设无优先股与少数股东权益，存在时改用步骤 4 的完整 EV 桥）；`净债务/EBITDA = (债务 - 现金)/EBITDA`。所有数据注明期间、币种与来源。

### 决策单：可比公司、估值倍数、企业价值 怎么放进同一张表

这张组合单先写约束，不写观点。读《相对估值的可比性》时先问：组合的负债、期限、税基和可交易范围是什么？“可比公司”和“估值倍数”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写可比公司的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写估值倍数与企业价值的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-010｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-010｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，可比公司的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-010｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-010｜如果只能保留一行，就保留企业价值的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-010｜这张单子不是一次性作业。每读到一个新数字，就回到“可比公司”或“企业价值”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-010｜存档时把《相对估值的可比性》的“可比公司”与“企业价值”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-010｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：净债务从 800 降到 200，EV/EBITDA 排序反转

设市值 2,400、净债务 800，企业价值 3,200；EBITDA 400，EV/EBITDA=8.0。同业 EBITDA 400、企业价值 4,000，倍数 10.0，目标看似便宜 20%。若净债务降到 200，企业价值 2,600，倍数 6.5；若同业净债务 1,200、企业价值 4,400，倍数 11.0；排序变化来自资本结构，不是经营质量。若两家公司税率和资本开支不同，EBITDA 也不可直接比。

反转条件是“净债务变化有真实资金来源”：用自由现金流还债 600，利息费用下降，净利润上升，P/E 与 EV/EBITDA 不会同步变化。边界在于，相对估值先看可比性，再看倍数；净债务、股数、日期和会计口径不统一，倍数排序就是假的。

以上数字均为教学假设，不是公司估值。

## 关联

- 必需先修：现金流估值的研究流程（INV-009）。
- 相关与推荐阅读：现金流估值的研究流程（INV-009）、资产负债权益等式（FIN-017）、指数与投资基准（MKT-005）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">相对估值的可比性：机制链</title>
    <desc id="fig-batch-chain-desc">相对估值的可比性 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">相对估值的可比性：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">相对估值先看可比性，</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">再看倍数：先定义问题…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相对估值先看可比性</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，再看倍数：先定义</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与同业，统一阶</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">段、资本结构与会计</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">口径，再解释区分…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：相对估值</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用可比公司的定价来推…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：相对估</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值用可比公司的定价</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">来推断目标公司值多</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">少。它回答“相对于</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">谁、贵多少”，输出…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">目标与候选同业的</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">3–5 年报表、分部收…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">目标与候选同业的</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">3–5 年报表、分部</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收入、地区、客户、</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会计政策、股数、债</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">务与现金；同一阶段…</text>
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
  <figcaption>图 2：相对估值的可比性的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">相对估值的可比性：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">相对估值的可比性：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先看倍数再挑同业，或只留下支持结</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">论的公司； 混用历史与前瞻、不同</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">财年、币种或股数； 会计政策不同（</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">租赁、资本化、存货、非…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：现金流估值的研究流程（I</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">NV-009）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：相对估值的可比性的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">相对估值的可比性：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">相对估值的可比性：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相对估值先看可比性，再看</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">倍数：先定义问题与同业…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先看倍数再挑同业，或只留</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">下支持结论的公司…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：现金流估值的研究流程（INV-0</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">09）。</text>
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
  <figcaption>图 4：相对估值的可比性的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念。** 为什么同一对公司用 P/E 和 EV/EBITDA 可能得出相反排序？
2. **计算。** 按示例，目标的 P/E、EV/EBITDA、净债务/EBITDA 各是多少？
3. **适用条件。** 同业把租赁负债放在表外，应如何调整？
4. 用 100 字说明《相对估值的可比性》里的核心指标，必须写出分母和单位。
5. 把“可比公司”与“估值倍数”各写成一个可观察变量，并指出二者的时间差。
6. 给“企业价值”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《相对估值的可比性》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《相对估值的可比性》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《相对估值的可比性》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **证据分级。** 从《相对估值的可比性》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
11. 结合《相对估值的可比性》：**来源对比。** 比较来源[1]《Beginners' Guide to Financial Statement》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
12. **来源复核（高阶）。** 在《相对估值的可比性》中，核心来源[1]《Beginners' Guide to Financial Statement》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：现金流估值的研究流程（INV-009）。请结合《相对估值的可比性》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** P/E 只看股权价值与净利润，受杠杆影响；EV/EBITDA 把债务和现金纳入 EV，分母由全体资本提供者共享，杠杆差异会改变排序。

**2.** 15.0；8.0；1.7。

**3.** 把租赁负债资本化，同时调整 EV 与 EBITDA（或统一用 EBITDAR），并对所有公司使用同一规则。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Financial Statement》（https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：现金流估值的研究流程（INV-009）。结合本文的核心内容：相对估值先看可比性，再看倍数：先定义问题与同业，统一日期、资本结构与会计口径，再解释差异；示例数字均为假设。 作答时还应写出边界或反例：设市值 2,400、净债务 800，企业价值 3,200；EBITDA 400，EV/EBITDA=8.0。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-010-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 指南强调没有一张财务报表能讲完整故事，利润表、资产负债表与现金流量表需要一起阅读；比较公司时必须核对报表口径，而不能只看一个数字。 |
| [2] OpenStax | 该节定义 P/E、P/B、P/S、P/CF 等倍数并说明其算法，指出单独看一个倍数信息有限，只有与同行业公司或历史倍数比较时才有用；倍数的作用是把不同股价与盈利水平标准化。 |
| [3] Aswath Damodaran, NYU Stern School of Business | 该页说明相对估值用可比资产的定价除以共同变量来标准化价值；可比对象应在现金流、风险和增长上相似，实践中常用同业公司，并需处理公司差异与不同倍数给出冲突结果的问题。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“International aid disbursed to total education, Netherlands to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, KfW to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, Portugal to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statement.” <https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide>（访问日期：2026-10-30）
2. OpenStax. “Principles of Finance 2e, 11.1 Multiple Approaches to Stock Valuation.” <https://openstax.org/books/principles-finance-2e/pages/11-1-multiple-approaches-to-stock-valuation>（访问日期：2026-10-30）
3. Aswath Damodaran. “Intrinsic vs Relative Value.” <https://pages.stern.nyu.edu/~adamodar/New_Home_Page/littlebook/intrinsicvsrelative.htm>（访问日期：2026-10-30）
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *International aid disbursed to total education, Netherlands to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_MOZ.TOTA.AID.NLD>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, USAID to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.12_AFG.TOTA.AID.USAID>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, KfW to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.12_ETH.TOTA.AID.KFW>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, Portugal to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.12_MOZ.TOTA.AID.PRT>（访问日期：2026-12-19）
