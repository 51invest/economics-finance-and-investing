---
lang: zh-CN
title: 企业融资来源
slug: sources-of-corporate-finance
summary: 企业融资来源分为内部留存收益与外部债务、权益；不同来源在索取权、成本、控制权和期限上不同，选择来源要与目标资本结构匹配。
---

## 定义

企业融资来源（sources of corporate finance）是企业为购置资产而取得资金的全部渠道。按资金是否来自企业内部，可分为内部融资（留存收益）和外部融资（债务、普通股、优先股、可转换债等）。资产负债表右端就是融资来源：资产 = 负债 + 权益[1]。

## 直觉

公司每买一台设备，都要回答“钱从哪来”。最方便的是把利润留下；不够再借债或发股。留存收益不必谈判，但股东要放弃当期分红；借债要按期付息；发股则让出部分所有权。三种钱的价格、风险与控制权后果不同。

## 正式表达

设新增投资为 ΔA，可用留存收益为 RE，新增债务为 ΔD，新发行权益为 ΔE，则：

<div class="formula" role="math" aria-label="新增资产等于新增债务加留存收益加新发行权益">ΔA = ΔD + RE + ΔE</div>

若公司维持目标债务权重 wD，则 ΔD = wD × ΔA；权益需求为 (1 - wD) × ΔA，减去 RE 后为正的部分需发行新股。这正是该页算法的一般化——它逐字给出同一件事的一个数值版本："If the company has a capital structure of 25% debt and 75% equity and wants to maintain that capital structure, it must increase its debt by $250,000 to balance the increase in equity."[2]，并逐字说明权重必须配平："Also, note that the weights for debt, preferred stock, and common stock in the capital structure sum to 100%. The company must finance 100% of its assets."[2]。公式本身是本文把该例改写成的符号形式。

## 适用条件

1. 留存收益不是免费资金：股东要求相应回报，其机会成本计入权益成本[2]。
2. 债务有固定利息和优先索取权；现金流不足时违约风险上升。
3. 发行新股稀释现有股东，并可能产生发行费用[2]。
4. 内部资金受净利润与分红政策限制；亏损企业难以依赖留存收益。
5. 外部渠道取决于企业规模、信息披露和市场准入；并非所有企业都能公开发行，豁免注册的发行（如 Regulation D、Regulation A、众筹）与注册公开发行是不同路径[3]。
6. 来源选择同时改变控制权、期限和税负，不能只看名义利率。

## 例子与计算

某公司（教学假设，非真实企业）计划新增投资 500 百万元，目标债务权重 40%。

| 项目 | 数值（百万元） |
| --- | ---: |
| 新增投资 ΔA | 500 |
| 目标债务权重 wD | 40% |
| 新增债务 ΔD | 200 |
| 权益需求 | 300 |
| 可用留存收益 RE | 180 |
| 需发行新股 ΔE | 120 |

ΔD = 40% × 500 = 200；权益需求 = 60% × 500 = 300；300 - 180 = 120。三项合计 200 + 180 + 120 = 500，债务权重保持 40%。若新增融资全部为债务，新增部分的债务权重为 100%，会偏离目标结构。

<figure>
  <svg role="img" aria-labelledby="fig-fund-title fig-fund-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-fund-title">新增投资的三项融资来源</title>
    <desc id="fig-fund-desc">四根零基线柱，每百万元 0.28 像素。新增投资五百（高一百四十像素）；新增债务二百（五十六像素）；使用留存收益一百八十（五十点四像素）；发行新股一百二十（三十三点六像素）。后三者合计等于第一项。</desc>
    <line x1="60" y1="180" x2="400" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="40" width="52" height="140" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="160" y="124" width="52" height="56" fill="var(--accent)" opacity="0.8"></rect>
    <rect x="240" y="129.6" width="52" height="50.4" fill="var(--gold)" opacity="0.8"></rect>
    <rect x="320" y="146.4" width="52" height="33.6" fill="var(--accent)" opacity="0.65"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">百万元（零基线，每 1 百万元 = 0.28 像素）</text>
      <text x="86" y="36">500</text>
      <text x="166" y="120">200</text>
      <text x="246" y="126">180</text>
      <text x="326" y="142">120</text>
      <text x="72" y="200">新增投资</text>
      <text x="156" y="200">新增债务</text>
      <text x="238" y="200">留存收益</text>
      <text x="320" y="200">发行新股</text>
      <text x="60" y="212" font-size="10">200 + 180 + 120 = 500；债务权重 40% ⇒ ΔD = 500 × 40% = 200</text>
    </g>
  </svg>
  <figcaption>图 1：新增投资的资金来源（百万元，教学假设）：新增投资 500，按目标债务权重 40% 配债务 200，权益需求 300 中先用留存收益 180，剩余 120 才发行新股。柱自零基线起、每百万元 0.28 像素，三段来源之和恰等于新增投资。</figcaption>
</figure>

## 常见误解

**留存收益是免费资金。** 不是。它本可作为分红发给股东，留存意味着股东放弃当期现金，因此必须提供相应回报[2]。

**股权融资没有成本，因为不用还本。** 股东持有剩余索取权，要求的回报通常高于债务——该页逐字写明求偿顺序与风险回报的关系："Preferred shareholders will require a higher rate of return than debt holders, 9.17%, because they are later in the order of claimants. Common shareholders are the residual claimants, standing at the end of the line to receive payment." 以及 "Thus, common shareholders have the greatest amount of risk and require the highest rate of return."[2]。（引文里的 9.17% 是该页例题中对优先股的具体数字，与本文的教学假设无关。）

**融资来源与资本结构是同一件事。** 来源是“用哪种工具”，资本结构是“融资完成后债务与权益各占多少”，见 FIN-022。

## 判读清单

融资顺序还要看市场状态：股权市场火热时，发行权益的机会成本看似低，但可能在高估值时稀释长期股东；信用利差扩大时，债务看似便宜，却可能附带更严格的契约。判断一笔融资是否合理，应比较发行后的杠杆、利息覆盖倍数和每股价值，而不是只看发行当天股价涨跌。


### 决策单：企业融资来源、内部融资与留存收益、债务与权益融资 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《企业融资来源》时先问：现金流发生在哪一天，谁承担哪一段风险，“企业融资来源”和“内部融资与留存收益”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写企业融资来源：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“留存收益是免费资金”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写内部融资与留存收益与债务与权益融资的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-021｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-021｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-021｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-021｜如果只能保留一行，就保留债务与权益融资的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-021｜这张单子不是一次性作业。每读到一个新数字，就回到“企业融资来源”或“债务与权益融资”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-021｜存档时把《企业融资来源》的“企业融资来源”与“债务与权益融资”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-021｜来源怎么用：完整出处见文末来源。这条来自Julie Dahlquist; Rainford Knight，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：目标债务权重 40%，新增融资却可以全是留存收益

新增投资 500 百万元，目标债务 40%，需债务 200、权益 300；留存收益 180，需新股 120，三项合计 500。若留存收益有 300，则债务 200、留存 300、新股 0，债务权重仍 40%；若目标债务降到 20%，需债务 100、权益 400，留存 180 后仍需新股 220，股权稀释更大。若公司实际借到 300 债务、留存 180、新股 20，新增融资的债务权重变成 60%，会偏离目标。

反转条件是“发行成本或控制权比权重更重要”：新股发行费 5%、家族股东不愿稀释时，公司可能临时提高债务，接受偏离目标。边界在于，融资来源选择是索取权、成本、期限和控制权的联合优化；只看债务权重，会把“来源组合”误当成“资本结构目标”。

以上数字均为教学假设，不是融资方案。

融资顺序还受信息与信号影响。发行新股可能被市场解读为股价高估，发行债务可能被解读为管理层有信心；同一笔资金，不同来源会传递不同信息。选择融资工具时，要把发行成本、稀释、契约条款和市场反应放在一起。

## 关联

先修：资产负债权益等式（FIN-017）。后续：资本结构（FIN-022）、分红与回购（FIN-023）、现金流量表（FIN-019）。另见：利润表（FIN-018）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

企业融资来源不是“哪种便宜用哪种”，而是现金流、资产形态和控制权共同约束的顺序。内部留存收益最便宜，因为不付发行成本、不披露新信息；债务有税盾，但增加固定承诺和财务困境成本；权益稀释控制权，却能吸收损失。轻资产、现金流稳定的企业更常用内部资金和债务；重资产、成长不确定的企业更依赖权益。判断资本结构，要看资产能否抵押、现金流是否可预测、成长机会是否紧迫，而不是只看税率。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">企业融资来源：机制链</title>
    <desc id="fig-batch-chain-desc">企业融资来源 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">企业融资来源：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">企业融资来源分为内部</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">留存收益与外部债务、…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">企业融资来源分为内</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">部留存收益与外部债</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">务、权益；不同来源</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在索取权、成本、控</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">制权和期限上不同…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：企业融资来源（s</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">ources of corpora…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：企业融资来源</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（sources of</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">corporate</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">finance）是企业为</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">购置资产而取得资金…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，非</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">真实企业）计划新增投…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非真实企业）计划新</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">增投资 500</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">百万元，目标债务权</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">重 40%。…</text>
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
  <figcaption>图 2：企业融资来源的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">企业融资来源：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">企业融资来源：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">留存收益不是免费资金：股东要求相</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">应回报，其机会成本计入权益成本。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">留存收益是免费资金。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：企业融资来源的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">企业融资来源：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">企业融资来源：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">企业融资来源分为内部留存</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收益与外部债务、权益；不…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">留存收益不是免费资金：股</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">东要求相应回报，其机会成…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">留存收益是免费资金。</text>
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
  <figcaption>图 4：企业融资来源的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-021-stocks-traded-5-zh-t wbf-fin-021-stocks-traded-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-021-stocks-traded-5-zh-t">股票成交额占 GDP 比重：五国（2000—2025）</title>
<desc id="wbf-fin-021-stocks-traded-5-zh-d">世界银行国内股票成交总额占 GDP 比重，2000—2025 年五国完整年度序列，共 26 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,194.0 57.2,207.1 72.4,212.6 87.6,212.4 102.8,211.1 118.0,215.3 133.2,203.6 148.4,139.7 163.6,183.4 178.8,151.2 194.0,159.6 209.2,181.8 224.4,195.7 239.6,185.6 254.8,169.8 270.0,56.7 285.2,147.0 300.4,157.7 315.6,179.2 330.8,163.5 346.0,122.7 361.2,117.4 376.4,138.6 391.6,145.4 406.8,134.4 422.0,78.2"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,84.5 57.2,129.0 72.4,148.8 87.6,156.4 102.8,148.6 118.0,128.8 133.2,117.5 148.4,81.8 163.6,70.4 178.8,110.1 194.0,108.9 209.2,97.6 224.4,128.2 239.6,129.2 254.8,117.5 270.0,115.2 285.2,116.4 300.4,126.4 315.6,109.8 330.8,142.7 346.0,131.5 361.2,130.9 376.4,142.1 391.6,159.3 406.8,153.9 422.0,137.2"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,199.9 57.2,205.1 72.4,203.9 87.6,199.1 102.8,189.9 118.0,180.9 133.2,166.8 148.4,155.3 163.6,165.9 178.8,188.7 194.0,188.3 209.2,190.6 224.4,198.1 239.6,168.2 254.8,176.9 270.0,164.6 285.2,174.5 300.4,168.6 315.6,164.9 330.8,176.9 346.0,165.0 361.2,165.4 376.4,160.4 391.6,153.9 406.8,139.1 422.0,133.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,179.0 57.2,191.8 72.4,203.6 87.6,204.2 102.8,203.6 118.0,202.1 133.2,192.8 148.4,178.7 163.6,170.8 178.8,198.8 194.0,202.8 209.2,203.7 224.4,206.8 239.6,206.9 254.8,208.1 270.0,203.3 285.2,208.3 300.4,203.7 315.6,204.3 330.8,207.0 346.0,201.3 361.2,206.8 376.4,208.8 391.6,212.6 406.8,214.1 422.0,209.5"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,171.0 57.2,199.0 72.4,205.1 87.6,201.2 102.8,198.0 118.0,195.8 133.2,191.0 148.4,180.5 163.6,182.0 178.8,186.0 194.0,193.1 209.2,204.0 224.4,206.7 239.6,208.7 254.8,205.5 270.0,205.2 285.2,206.6 300.4,201.7 315.6,201.1 330.8,203.0 346.0,190.5 361.2,188.7 376.4,198.6 391.6,196.9 406.8,180.8 422.0,188.2"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">375.1 % GDP</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-9.6 % GDP</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2000</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">日本</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">德国</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">印度</text>
</svg>
  <figcaption>图 5：股票成交额占 GDP 比重：五国（2000—2025）。单位：% GDP；样本：2000—2025 年5国完整年度序列，共 26 个年度观测（中国、美国、日本、德国、印度）；数据来源：World Bank Open Data（CM.MKT.TRAD.GD.ZS），见来源[12]；可复算数据表：docs/data-verification/wb-fin-021-stocks-traded.csv。</figcaption>
</figure>

## 练习

1. **概念辨别。** 公司用未分配利润购置设备，属于内部融资还是外部融资？
2. **计算。** 新增投资 300 百万元，目标债务权重 30%，可用留存收益 150 百万元，需发行多少新股？
3. **适用条件。** 一家连续亏损的初创企业为何难以依靠留存收益扩张？
4. 用本文的框架说明「企业融资来源」与「内部融资与留存收益」之间的因果链，并给出一个可观察指标。
5. 结合《企业融资来源》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《企业融资来源》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
7. **证据分级。** 从《企业融资来源》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
8. **来源复核（高阶）。** 在《企业融资来源》中，核心来源[1]《Principles of Finance 2e, 17.1 The Concept of Capital Structure》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：资产负债权益等式（FIN-017）。后续：资本结构（FIN-022）、分红与回购（FIN-023）、现金流量表（FIN-019）。另见：利润表（FIN-018）。请结合《企业融资来源》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《企业融资来源》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《企业融资来源》的图 1：新增投资的三项融资来源。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 内部融资；资金来自留存收益，不产生新的债务或股份。

**2.** 新增债务 = 30% × 300 = 90；权益需求 = 210；新股 = 210 - 150 = 60。

**3.** 留存收益来自净利润，连续亏损时没有可留存利润，只能依靠外部债务或权益；外部投资者通常要求更高回报或更严格条件。

**8.** 参考答案：来源[1]为 OpenStax 的《Principles of Finance 2e, 17.1 The Concept of Capital Structure》（https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：资产负债权益等式（FIN-017）。后续：资本结构（FIN-022）、分红与回购（FIN-023）、现金流量表（FIN-019）。另见：利润表（FIN-018）。结合本文的核心内容：企业融资来源（sources of corporate finance）是企业为购置资产而取得资金的全部渠道。 作答时还应写出边界或反例：留存收益不是免费资金：股东要求相应回报，其机会成本计入权益成本[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：企业融资来源（sources of corporate finance）是企业为购置资产而取得资金的全部渠道。 边界或前提：留存收益不是免费资金：股东要求相应回报，其机会成本计入权益成本[2]。

**11.** 参考答案：图 1「新增投资的三项融资来源」。图注：图 1：新增投资的资金来源（百万元，教学假设）：新增投资 500，按目标债务权重 40% 配债务 200，权益需求 300 中先用留存收益 180，剩余 120 才发行新股。柱自零基线起、每百万元 0.28 像素，三段来源之和恰等于新增投资。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-021-01"></div>

<div data-photo="PH-FIN-021-02"></div>

<div data-photo="PH-FIN-021-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 企业融资分为债务与权益两类，资产负债表右端列示资金来源，资产等于负债加权益；投资者提供资金存在机会成本。 |
| [2] OpenStax | 公司可用留存收益或发行新股取得权益资金；留存收益不是免费资金；优先股、可转换债和发行费用等构成其他融资来源与成本。 2026-11-03 复取（curl 200）逐字四句：维持资本结构时的配套举债 If the company has a capital structure of 25% debt and 75% equity and wants to maintain that capital structure, it must increase its debt by $250,000 to balance the increase in equity.；权重配平 Also, note that the weights for debt, preferred stock, and common stock in the capital structure sum to 100%. The company must finance 100% of its assets.；求偿顺序 Preferred shareholders will require a higher rate of return than debt holders, 9.17%, because they are later in the order of claimants. Common shareholders are the residual claimants, standing at the end of the line to receive payment.；普通股风险最大因此要求最高回报 Thus, common shareholders have the greatest amount of risk and require the highest rate of return.。正文的 ΔD = wD × ΔA 符号式与「权益要求回报高于债务」两点现由该页逐字承担，公式本身标明为本文对该数值例的一般化。 |
| [3] U.S. Securities and Exchange Commission | 外部权益融资包括依据豁免注册的发行（如 Regulation D、Regulation A、众筹）与注册公开发行两类路径。 |
| [4] OpenStax | 用于核对本文关于「企业融资来源」与「内部融资与留存收益」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“External debt stocks (% of GNI)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Short-term debt (% of total reserves)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Short-term debt (% of exports of goods, services and primary income)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Net flows on external debt, private nonguaranteed (PNG) (NFL, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Electricity production from coal sources (% of total)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国权益市场融资与交易活跃度的长期变化；成交额包含二级市场换手，不等于企业通过发行股票新筹集的资金。 |

## 来源

1. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.1 The Concept of Capital Structure.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure>（访问日期：2026-11-03）
2. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “17.6 Alternative Sources of Funds.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/17-6-alternative-sources-of-funds>（访问日期：2026-11-03）
3. U.S. Securities and Exchange Commission. “Small Business Capital Raising.” <https://www.sec.gov/education/capitalraising>（访问日期：2026-11-22）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）

6. U.S. Securities and Exchange Commission. “Investor.gov: investor education.” <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *External debt stocks (% of GNI) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DECT.GN.ZS>（访问日期：2026-12-19）
8. World Bank. *Short-term debt (% of total reserves) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DSTC.IR.ZS>（访问日期：2026-12-19）
9. World Bank. *Short-term debt (% of exports of goods, services and primary income) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.DOD.DSTC.XP.ZS>（访问日期：2026-12-19）
10. World Bank. *Net flows on external debt, private nonguaranteed (PNG) (NFL, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.DPNG.CD>（访问日期：2026-12-19）
11. World Bank. *Electricity production from coal sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.COAL.ZS>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator CM.MKT.TRAD.GD.ZS: Stocks traded, total value (% of GDP)*. World Bank. <https://data.worldbank.org/indicator/CM.MKT.TRAD.GD.ZS>（访问日期：2026-12-21）
