---
lang: zh-CN
title: 资产配置与风险预算
slug: asset-allocation-and-risk-budgeting
summary: 用两资产假设例子说明资本权重与风险贡献的差别，给出波动率、边际风险贡献和风险预算的计算步骤，并说明杠杆、相关性与估计误差的边界。
---

## 问题与输出

资产配置决定资本在股票、债券、现金等之间的比例；风险预算决定总风险如何分配到各资产。输出是目标权重、风险贡献、约束和监控规则，而不是收益最高的组合；它回答“谁在占用风险”，而不是“谁看起来权重最大”。

相关性之所以是必需输入，是因为 OpenStax 指出分散化只能降低公司特有风险、不消除系统风险，组合波动率也不是各资产波动率的简单平均，而由波动率与相关性共同决定，相关性越低分散效果越强[2]。

## 输入与数据要求

需要各资产波动率、相关系数与协方差矩阵、投资期限、流动性、杠杆和集中度限制；预期收益可选，但风险预算不以它为核心。估计要写明频率、窗口、币种和缺失处理，缺失值不得用前向填充掩盖。示例为假设的股票与债券：波动率 16% 与 6%，相关系数 0.20，初始权重 60/40。

把组合分散到股票、债券与现金等类别、按投资期限与风险承受能力确定配置，是 SEC 投资者指南对资产配置的定义；该指南同时提醒，再平衡把组合带回原配置时必须计入交易费用与税务后果[1]。

## 假设

二阶矩在样本内稳定；无交易成本；可按规则再平衡；只做多时不允许杠杆，使用杠杆需另行说明；风险用波动率度量。以下数字均为教学假设。

## 步骤

1. 组合方差：`σ² = 0.6²×0.16² + 0.4²×0.06² + 2×0.6×0.4×0.20×0.16×0.06 = 0.010714`，`σ = 10.35%`。
2. 边际风险贡献：`MRC_i = (Σw)_i/σ`。股票 0.1558，债券 0.0250。
3. 风险贡献：`RC_i = w_i×MRC_i`。股票 9.35 个百分点，债券 1.00 个百分点，合计 10.35。
4. 风险占比：股票 90.3%，债券 9.7%。60% 的资本承担约 90% 的风险。
5. 若目标风险预算为 70/30，仅做多解约为股票 38.5%、债券 61.5%，总波动降至 7.78%。
6. 要把总波动恢复到 10.35%，需约 1.33 倍杠杆，权重变为 51.1%/81.9%，合计 133.0%。
7. 记录约束、再平衡阈值和风险贡献的监控口径。

“风险预算”的正式定义取自 arXiv 论文：它是预先设定每种资产对组合总风险贡献数量的组合策略，并用收益模拟来估计风险预算组合[3]。

## 结果解读

60/40 是资本比例，不是风险比例。低波动、低相关资产要获得更大资本权重，才能贡献同样的风险；纯风险预算不以预期收益为输入，因此不能保证收益或跑赢 60/40。协方差随环境和样本变化，风险贡献只是估计值；杠杆方案还会引入融资成本和追加保证金风险。风险预算的比例本身是治理选择，应写明分配理由、批准人和复核时间。

## 失败条件

- 用历史协方差直接外推未来；
- 压力期相关性往往会上升，分散效果可能明显减弱。这是本文的条件性提醒：所引三条来源（SEC、OpenStax 15.2 与 arXiv 摘要）都没有给出该实证结论，本文也不据此断言相关性一定趋近 1；
- 波动率估计窗口过短或混用频率；
- 忽略尾部、非正态和流动性；
- 把风险预算当成收益预测；
- 约束不允许理论权重；
- 预算比例与投资目标或负债期限脱节；
- 杠杆放大亏损和强平风险。

## 验证

使用滚动窗口和不同频率；在压力情景下重算风险贡献；与等权、60/40 和目标日期基金比较；检查样本外风险占比；报告估计误差、换手和约束影响，并检查结论是否依赖波动率这一风险度量。

## 复现

`σ = √(wᵀΣw)`；`MRC_i = (Σw)_i/σ`；`RC_i = w_i×MRC_i`；`ΣRC_i = σ`。示例：`0.0935 + 0.0100 = 0.1035`。

## 延伸判读

资产配置不是把资金平均分给几类资产，而是按风险贡献分配。股票波动高、债券波动低，等金额配置往往让股票贡献绝大部分风险；按风险预算配置，则低波动资产需要更大权重才能贡献相同风险。协方差决定分散效果：相关性上升时，组合风险不会按权重线性相加。杠杆可以放大收益，也放大相关性和流动性风险；再平衡规则要把漂移、成本和税收一起考虑。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-asset-allocation-and-risk-budgeting-title fig-asset-allocation-and-risk-budgeting-desc" viewBox="0 0 470 302" width="100%">
<title id="fig-asset-allocation-and-risk-budgeting-title">资产配置与风险预算：权重与风险贡献</title>
<desc id="fig-asset-allocation-and-risk-budgeting-desc">60/40 资本: 60%, 40%; 风险贡献: 90.3%, 9.7%; 70/30 风险预算: 38.5%, 61.5%</desc>
<rect x="0.5" y="0.5" width="469" height="301" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="20" y="14" width="9" height="9" rx="2" fill="var(--accent)"/>
    <text x="35" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">股票</text>
    <rect x="95" y="14" width="9" height="9" rx="2" fill="var(--gold)"/>
    <text x="110" y="22" font-size="10" fill="var(--secondary)" font-family="inherit">债券</text>
    <line x1="162" y1="34" x2="162" y2="284" stroke="var(--border)" stroke-width="1"/>
  <text x="20" y="68" font-size="10.4" font-weight="500" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="20" dy="0">60/40 资本</tspan></text>
        <rect x="162" y="60" width="138" height="15" rx="2" fill="var(--accent)"/>
        <text x="306" y="72" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">60%</text>
        <rect x="162" y="82" width="92" height="15" rx="2" fill="var(--gold)"/>
        <text x="260" y="94" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">40%</text>
      <text x="20" y="144" font-size="10.4" font-weight="500" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="20" dy="0">风险贡献</tspan></text>
        <rect x="162" y="136" width="207.69" height="15" rx="2" fill="var(--accent)"/>
        <text x="375.69" y="148" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">90.3%</text>
        <rect x="162" y="158" width="22.31" height="15" rx="2" fill="var(--gold)"/>
        <text x="190.31" y="170" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">9.7%</text>
      <text x="20" y="220" font-size="10.4" font-weight="500" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="20" dy="0">70/30 风险预算</tspan></text>
        <rect x="162" y="212" width="88.55" height="15" rx="2" fill="var(--accent)"/>
        <text x="256.55" y="224" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">38.5%</text>
        <rect x="162" y="234" width="141.45" height="15" rx="2" fill="var(--gold)"/>
        <text x="309.45" y="246" font-size="9.6" font-weight="600" fill="var(--text)" font-family="inherit">61.5%</text>
</svg>
  <figcaption>图 1：60/40 组合的资本权重与风险贡献，以及 70/30 风险预算下的仅做多解。柱从零起算，数值取自正文的假设例；图不另作推断。</figcaption>
</figure>

### 决策单：资产配置、风险预算、风险贡献 怎么放进同一张表

这张组合单先写约束，不写观点。读《资产配置与风险预算》时先问：组合的负债、期限、税基和可交易范围是什么？“资产配置”和“风险预算”在哪个账户、哪一段期限里比较？这是方法文，先把输入、步骤和失败条件写全。

先写资产配置的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写风险预算与风险贡献的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-018｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-018｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，资产配置的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-018｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-018｜如果只能保留一行，就保留风险贡献的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-018｜这张单子不是一次性作业。每读到一个新数字，就回到“资产配置”或“风险贡献”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-018｜存档时把《资产配置与风险预算》的“资产配置”与“风险贡献”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-018｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 边界算例：相关性上升时，风险预算会怎样失效

用文中假设：股票波动率 16%、债券 6%、资本权重 60/40。相关系数 0.20 时，组合方差为 0.010714，总波动 10.35%；股票风险贡献 9.35 个百分点、债券 1.00 个百分点，风险占比约 90.3%/9.7%。

把相关系数改为 0.80，资本权重仍是 60/40。组合方差变为 0.013478，总波动 11.61%；股票风险贡献约 9.52 个百分点、债券 2.08 个百分点，风险占比约 82%/18%。资本权重没有变，风险占比却从 90/10 移向 82/18；这说明“60/40”是一个资本配方，不是风险配方。

| 相关系数 | 总波动 | 股票风险占比 | 债券风险占比 |
| ---: | ---: | ---: | ---: |
| 0.20 | 10.35% | 90.3% | 9.7% |
| 0.80 | 11.61% | 82% | 18% |

如果按 70/30 风险预算做仅做多配置，相关性 0.20 时约需股票 38.5%、债券 61.5%；相关性升到 0.80 后，同样的风险预算需要重新求解，不能沿用原权重。更关键的是，协方差是用历史窗口估的：危机期相关性上升，平静期下降；用平静期估计去加杠杆，会在压力期低估风险。

边界条件是：相关性不是常数，风险贡献不是资本权重，杠杆不能替代分散化。若相关性估计在滚动窗口中大幅跳动，先把风险预算降级为区间，并写清再平衡规则；不要用一个点估计宣称“风险已分配完毕”。

## 关联

- 必需先修：分散化与共同风险（INV-017）。
- 相关与推荐阅读：分散化与共同风险（INV-017）、仓位与再平衡（INV-019）、风险溢价（FIN-013）、协方差与相关性（RES-010）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">资产配置与风险预算：机制链</title>
    <desc id="fig-batch-chain-desc">资产配置与风险预算 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产配置与风险预算：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用两资产假设例子说明</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资本权重与风险贡献的…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用两资产假设例子说</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">明资本权重与风险贡</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">献的差别，给出波动</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率、边际风险贡献和</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险预算的计算步骤…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题与输出</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：资产配置</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">决定资本在股票、债券…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">问题与输出：资产配</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">置决定资本在股票、</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债券、现金等之间的</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">比例；风险预算决定</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">总风险如何分配到各…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">输入与数据要求</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">需要各资产波动率、相</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">关系数与协方差矩阵、…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">需要各资产波动率、</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关系数与协方差矩</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">阵、投资期限、流动</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">性、杠杆和集中度限</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">制；预期收益可选…</text>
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
  <figcaption>图 2：资产配置与风险预算的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">资产配置与风险预算：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产配置与风险预算：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用历史协方差直接外推未来；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">压力期相关性往往会上升，分散效果</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可能明显减弱。这是本文的条件性提</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">醒：所引三条来源（SEC、OpenStax…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：分散化与共同风险（INV-0</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">17）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：资产配置与风险预算的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">资产配置与风险预算：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产配置与风险预算：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用两资产假设例子说明资本</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">权重与风险贡献的差别，给…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">用历史协方差直接外推未来</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">； 压力期相关性往往会上…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：分散化与共同风险（INV-017）</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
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
  <figcaption>图 4：资产配置与风险预算的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **计算。** 60/40 组合中债券的风险占比是多少？
2. **推理。** 为什么 70/30 风险预算下股票权重低于 50%？
3. **条件。** 相关系数升到 0.80 时，总波动率和债券风险占比会怎样变化？
4. 用本文的框架说明「资产配置」与「风险预算」之间的因果链，并给出一个可观察指标。
5. 结合《资产配置与风险预算》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《资产配置与风险预算》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
7. **图表解读。** 观察图 1“资产配置与风险预算：权重与风险贡献”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
8. **来源复核（高阶）。** 在《资产配置与风险预算》中，核心来源[1]《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：分散化与共同风险（INV-017）。请结合《资产配置与风险预算》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《资产配置与风险预算》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《资产配置与风险预算》的图 1：资产配置与风险预算：权重与风险贡献。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 约 9.7%。 依据：用两资产假设例子说明资本权重与风险贡献的差别，给出波动率、边际风险贡献和风险预算的计算步骤，并说明杠杆、相关性与估计误差的边界。

**2.** 债券波动低，要贡献 30% 风险需要更高资本权重；股票波动高，较少资本即可贡献大部分风险。

**3.** 总波动率从 10.35% 升至 11.61%，债券风险占比从 9.7% 升至约 17.9%（股票降至约 82.1%）。

**8.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Asset Allocation, Diversification, and Rebalancing》（https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：分散化与共同风险（INV-017）。结合本文的核心内容：用两资产假设例子说明资本权重与风险贡献的差别，给出波动率、边际风险贡献和风险预算的计算步骤，并说明杠杆、相关性与估计误差的边界。 作答时还应写出边界或反例：用文中假设：股票波动率 16%、债券 6%、资本权重 60/40。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：用两资产假设例子说明资本权重与风险贡献的差别，给出波动率、边际风险贡献和风险预算的计算步骤，并说明杠杆、相关性与估计误差的边界。 边界或前提：用文中假设：股票波动率 16%、债券 6%、资本权重 60/40。

**11.** 参考答案：图 1「资产配置与风险预算：权重与风险贡献」。图注：图 1：60/40 组合的资本权重与风险贡献，以及 70/30 风险预算下的仅做多解。柱从零起算，数值取自正文的假设例；图不另作推断。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-018-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 该指南说明资产配置是把组合分散到股票、债券和现金等类别，取决于投资期限与风险承受能力；再平衡是把组合带回原配置，并需考虑交易费用和税务后果。 |
| [2] OpenStax, Rice University | 该节说明分散化降低公司特有风险但不消除系统风险；组合波动率不是各资产波动率的简单平均，而取决于各资产波动率与相关性，相关性越低，分散效果越强。 |
| [3] arXiv | 摘要把风险预算定义为每种资产对组合总风险贡献预先设定数量的组合策略，并用收益模拟估计风险预算组合。 |
| [4] OpenStax | 用于核对本文关于「资产配置」与「风险预算」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Investor.gov | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“IDA resource allocation index (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Mozambique (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, USAID to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, WFP to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Asset Allocation, Diversification, and Rebalancing.” <https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm>（访问日期：2026-10-30）
2. Julie Dahlquist and Rainford Knight. “Principles of Finance, 15.2 Risk and Return to Multiple Assets.” OpenStax. <https://openstax.org/books/principles-finance/pages/15-2-risk-and-return-to-multiple-assets>（访问日期：2026-10-30）
3. Bernardo Freitas Paulo da Costa, Silvana M. Pesenti and Rodrigo S. Targino. “Risk Budgeting Portfolios from Simulations.” arXiv. <https://arxiv.org/abs/2302.01196>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. U.S. Securities and Exchange Commission. *Investor.gov*. Investor.gov. <https://www.investor.gov/>（访问日期：2026-11-25）
6. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
7. World Bank. *IDA resource allocation index (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.IRAI.XQ>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, USAID to Mozambique (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.15_MOZ.TOTA.AID.USAID>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, USAID to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.16_ETH.TOTA.AID.USAID>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, WFP to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.17_ETH.TOTA.AID.WFP>（访问日期：2026-12-19）
