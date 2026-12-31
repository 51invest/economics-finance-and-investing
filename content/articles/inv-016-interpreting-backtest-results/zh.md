---
lang: zh-CN
title: 回测结果的投资解读
slug: interpreting-backtest-results
summary: 用一组假设的 60 个月回测数据，说明如何分开检验统计显著性、交易成本、多重尝试和样本外表现，避免把历史拟合当成未来收益。
---

## 问题与输出

回测把事先写好的规则应用到历史数据，输出收益、回撤、换手和统计量。要回答的是：这段表现有多少来自规则，多少来自样本选择、成本假设和运气；它是否值得进入样本外检验，而不是直接当作收益承诺。

## 输入与数据要求

使用时点股票池、复权价格、分红、停牌与退市记录；规则、参数网格和尝试次数在查看结果前登记；成本按成交额与换手计；基准取同期、同币种、相近暴露。示例为 60 个月假设月度收益序列（毛收益）：均值 0.90%，标准差 3.20%，无风险利率 0.20%/月，单边成本 0.10%/月，共尝试 20 组参数。

## 假设

收益已复权；每月调仓；原始序列未扣成本；20 组参数只报告最优一组；样本期内制度环境不变；基准与策略暴露相近。以下数字均为教学假设，不构成策略推介。

年化 Sharpe 的口径按 OpenStax：平均收益不结合风险就没有意义，Sharpe 比率是组合风险溢价除以收益标准差，且 Sharpe 与 Treynor 都是相对指标，需要与基准或同行比较[3]。

## 步骤

1. 先固定规则、样本、成本和基准，再计算收益。
2. 检验均值：`t = 0.90/(3.20/√60) = 2.18`。
3. 年化 Sharpe：`(0.90-0.20)/3.20×√12 = 0.76`。
4. 扣 0.10%/月成本：均值 0.80%，`t = 1.94`。
5. 对 20 次尝试做简单多重检验校正，双侧 5% 门槛约为 3.02；2.18 未通过。
6. 分段：前 36 个月均值 0.70%、标准差 3.00%，t=1.40；后 24 个月均值 1.20%、标准差 3.50%，t=1.68。两段都不显著。
7. 对照基准与因子暴露，检查收益是否只是市场、规模或行业 beta。若更换样本起点后结论改变，应视为不稳健。

把 20 次尝试中最优一组的成果单独端出来，正是回测过拟合与选择偏差的典型情形：Bailey 与 López de Prado 在《投资组合管理》上说明，回测优化器会搜索历史上表现最好的参数组合，只报告正面结果、又不控制尝试次数，会给出过度乐观的业绩预期，而 Deflated Sharpe Ratio 针对多重检验选择偏差与非正态收益作校正[2]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-016-chain-title fig-inv-016-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-inv-016-chain-title">INV-016：三段判断链</title>
    <desc id="fig-inv-016-chain-desc">固定规则：样本、成本与基准；多重检验：20 次尝试后的门槛；样本外：分段与更换起点</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">固定规则</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">样本、成本与基准</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">多重检验</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">20 次尝试后的门槛</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">样本外</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">分段与更换起点</text>
  </svg>
  <figcaption>图 1：INV-016的三段判断链——固定规则 → 多重检验 → 样本外。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 结果解读

0.90%/月简单年化 10.8%，复利约 11.35%；扣成本后 0.80%/月，复利约 10.03%。数字看似可观，但 t=2.18 在 20 次尝试下并不突出，扣成本后低于 2，分段后更低。统计显著看样本内信噪比；经济意义看扣费、容量和风险后是否仍值得承担；可实施性看借券、流动性和交易约束。回测只能提出假设，不能证明未来收益；它缩小候选范围，但不提供置信保证。

回测只能提出假设而不能证明未来收益，还有一层方法上的理由：Bailey 等在《计算金融杂志》指出，留出法等投资回测里常用的防过拟合统计往往不可靠，并 propose 用组合对称交叉验证（CSCV）估计回测过拟合概率 PBO[1]。

## 失败条件

- 前视、幸存者或修订后数据偏差；
- 看到结果后改参数、断点或样本；
- 只报告最优尝试，隐藏失败结果；
- 忽略成本、冲击、换手和容量；
- 样本跨制度变化，或长度不足；
- 基准与暴露不匹配；
- 用同期特征解释同期收益。

## 验证

做样本外与滚动前推；更换参数、分组和加权；扣除成本、换手与容量限制；比较多因子暴露和基准；报告全部尝试及失败结果；用独立数据源复核。

## 复现

`t = 均值/(标准差/√n)`；`年化 Sharpe = (均值-无风险利率)/标准差×√12`；多重检验门槛 `z = Φ⁻¹(1-0.05/(2×20)) ≈ 3.02`。示例：`2.18 = 0.90/(3.20/√60)`；`0.76 = 0.70/3.20×3.464`。记录数据版本、股票池、调仓日、成本与尝试次数。

### 决策单：回测、过拟合、多重检验 怎么放进同一张表

这张组合单先写约束，不写观点。读《回测结果的投资解读》时先问：组合的负债、期限、税基和可交易范围是什么？“回测”和“过拟合”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写回测的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写过拟合与多重检验的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-016｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-016｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，回测的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-016｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-016｜如果只能保留一行，就保留多重检验的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-016｜这张单子不是一次性作业。每读到一个新数字，就回到“回测”或“多重检验”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-016｜存档时把《回测结果的投资解读》的“回测”与“多重检验”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-016｜来源怎么用：完整出处见文末来源。这条来自David H. Bailey; Jonathan M. Borwein; Marcos López de Prado; Qiji Jim Zhu，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：60 个月、20 组参数，样本内 Sharpe 有多少水分

设月度超额收益均值 0.70%、标准差 3.20%，60 个月，Sharpe≈0.70÷3.20×√60=1.69；扣单边成本 0.10% 后均值 0.60%，Sharpe≈1.45。若试了 20 组参数，按独立试验粗略估计，最大样本内 Sharpe 的期望会被抬高；若样本外只有 12 个月，标准误约 1÷√12=0.29，1.45 的 Sharpe 并不稳定。

反转条件是“成本低、策略容量大且样本外同向”：如果换手很低、交易成本 0.02%，净 Sharpe 接近毛值；若样本外继续为正，才谈得上可投资。边界在于，回测是历史拟合，不是未来收益；多重尝试、成本和样本外是三道必须分开的门。

以上数字均为教学假设，不是策略业绩。

回测还要报告交易频率、容量和极端月份。高 Sharpe 可能来自少数月份，也可能来自无法容纳资金的微盘策略；若不公布最大回撤、换手和容量，读者无法判断收益是否可复制。把分布和路径一起展示，比只给一个年化数字更有信息量。

## 关联

- 继续读：因子拥挤、容量与策略衰减（INV-084）。
- 必需先修：因子策略的经济解释（INV-015）。
- 相关与推荐阅读：因子策略的经济解释（INV-015）、分散化与共同风险（INV-017）、假设检验与实际意义（RES-012）、线性回归入门（RES-013）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

回测结果要先问“这个策略在样本内做了多少次选择”。参数、宇宙、入场规则和止损阈值都试过，最终曲线就是多重检验的幸存者。解读时要看：样本外是否仍有效、换手和成本后的净收益、容量是否足够、回撤是否可承受。若策略只在特定年份有效，要找出那时的市场结构，而不是把它当成永久规律。回测是提出假设的工具，不是证明未来的证据。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">回测结果的投资解读：机制链</title>
    <desc id="fig-batch-chain-desc">回测结果的投资解读 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回测结果的投资解读：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用一组假设的 60</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个月回测数据，说明如…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用一组假设的 60</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月回测数据，说明</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">如何分开检验统计显</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">著性、交易成本、多</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">重尝试和样本外表现…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：回测把事</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">先写好的规则应用到历…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：回测把</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事先写好的规则应用</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">到历史数据，输出收</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">益、回撤、换手和统</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">计量。要回答的是…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">使用时点股票池、复权</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">价格、分红、停牌与退…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">使用时点股票池、复</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权价格、分红、停牌</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">与退市记录；规则、</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">参数网格和尝试次数</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在查看结果前登记…</text>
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
  <figcaption>图 2：回测结果的投资解读的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">回测结果的投资解读：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回测结果的投资解读：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前视、幸存者或修订后数据偏差；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">看到结果后改参数、断点或样本；</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只报告最优尝试，隐藏失败结果；</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">忽略成本、冲击、换手和容量…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：因子策略的经济解释（INV</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-015）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：回测结果的投资解读的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">回测结果的投资解读：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">回测结果的投资解读：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用一组假设的 60</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月回测数据，说明如何分…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前视、幸存者或修订后数据</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">偏差； 看到结果后改参数…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：因子策略的经济解释（INV-01</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">5）。</text>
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
  <figcaption>图 4：回测结果的投资解读的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **计算。** 扣 0.10%/月成本后的复利年化收益约为多少？
2. **判断。** 20 次尝试中 t=2.18，能否视为可靠证据？
3. **概念。** 统计显著与经济可行有何区别？
4. 用本文的框架说明「回测」与「过拟合」之间的因果链，并给出一个可观察指标。
5. 结合《回测结果的投资解读》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“回测”的常见误读，用一个反例或数量级估算说明它为什么不成立。
7. **来源对比。** 比较来源[1]《The Probability of Backtest Overfitting》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
8. **来源复核（高阶）。** 在《回测结果的投资解读》中，核心来源[1]《The Probability of Backtest Overfitting》（Journal of Computational Finance; autho…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：因子策略的经济解释（INV-015）。请结合《回测结果的投资解读》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《回测结果的投资解读》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《回测结果的投资解读》的图 1：INV-016：三段判断链。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 0.80%/月，`1.008^12-1≈10.03%`。

**2.** 不能；简单多重检验门槛约 3.02，且未扣成本、未做样本外检验。

**3.** 显著是样本内信噪比；经济可行要求扣成本、容量和风险后仍值得执行。

**8.** 参考答案：来源[1]为 Journal of Computational Finance; author manuscript hosted by David H. Bailey 的《The Probability of Backtest Overfitting》（https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：因子策略的经济解释（INV-015）。结合本文的核心内容：用一组假设的 60 个月回测数据，说明如何分开检验统计显著性、交易成本、多重尝试和样本外表现，避免把历史拟合当成未来收益。 作答时还应写出边界或反例：设月度超额收益均值 0.70%、标准差 3.20%，60 个月，Sharpe≈0.70÷3.20×√60=1.69；扣单边成本 0.10% 后均值 0.60%，Sharpe≈1.45。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：用一组假设的 60 个月回测数据，说明如何分开检验统计显著性、交易成本、多重尝试和样本外表现，避免把历史拟合当成未来收益。 边界或前提：设月度超额收益均值 0.70%、标准差 3.20%，60 个月，Sharpe≈0.70÷3.20×√60=1.69；扣单边成本 0.10% 后均值 0.60%，Sharpe≈1.45。

**11.** 参考答案：图 1「INV-016：三段判断链」。图注：图 1：INV-016的三段判断链——固定规则 → 多重检验 → 样本外。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-016-01"></div>

<div data-photo="PH-INV-016-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Journal of Computational Finance; author manuscript hosted by David H. Bailey | 摘要指出，投资回测中常用的留出法等防过拟合统计方法往往不可靠，并提出用组合对称交叉验证估计回测过拟合概率（PBO）。 |
| [2] Journal of Portfolio Management; author manuscript hosted by David H. Bailey | 摘要指出，回测优化器搜索最大化历史表现的参数组合会造成回测过拟合，只报告正面结果的选择偏差和未控制尝试次数会带来过度乐观的业绩预期；Deflated Sharpe Ratio 校正多重检验选择偏差与非正态收益。 |
| [3] OpenStax, Rice University | 该节指出，平均收益若不结合风险没有意义；Sharpe 比率为组合风险溢价除以收益标准差，且 Sharpe 与 Treynor 是相对指标，需要与基准或同行比较。 |
| [4] OpenStax | 用于核对本文关于「回测」与「过拟合」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Learning poverty: Share of Female Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Learning poverty: Share of Male Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Primary school age children out-of-school (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Female primary school age children out-of-school (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. David H. Bailey, Jonathan M. Borwein, Marcos López de Prado and Qiji Jim Zhu. “The Probability of Backtest Overfitting.” <https://www.davidhbailey.com/dhbpapers/backtest-prob.pdf>（访问日期：2026-10-30）
2. David H. Bailey and Marcos López de Prado. “The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality.” <https://www.davidhbailey.com/dhbpapers/deflated-sharpe.pdf>（访问日期：2026-10-30）
3. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.4 Applications in Performance Measurement.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-4-applications-in-performance-measurement>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *Learning poverty: Share of Female Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.FE>（访问日期：2026-12-19）
8. World Bank. *Learning poverty: Share of Male Children at the End-of-Primary age below minimum reading proficiency adjusted by Out-of-School Children (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.MA>（访问日期：2026-12-19）
9. World Bank. *Primary school age children out-of-school (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.SD>（访问日期：2026-12-19）
10. World Bank. *Female primary school age children out-of-school (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.LPV.PRIM.SD.FE>（访问日期：2026-12-19）
