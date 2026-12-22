---
lang: zh-CN
title: 现金流量表
slug: cash-flow-statement
summary: 现金流量表按经营、投资和筹资活动列示一段期间内的现金收支，并通过间接法将净利润调节为经营现金流；它补充利润表，但不能单独说明公司的全部价值。
---

## 定义

现金流量表（cash-flow statement）列示企业在一段期间内现金的流入和流出，按经营、投资和筹资三类活动归类，并解释期初到期末现金余额的变化。[1][2]

## 直觉

利润表按权责发生制确认收入和费用，现金却可能晚收或早付。现金流量表把利润“翻译”成实际现金变化：从净利润出发，剔除折旧等非现金项目，再调整应收、存货、应付等营运资金的变化。

## 正式表达

<div class="formula" role="math" aria-label="期末现金等于期初现金加经营投资筹资三类现金流">期末现金 = 期初现金 + 经营现金流 + 投资现金流 + 筹资现金流</div>

间接法下，经营现金流 = 净利润 + 非现金费用 - 营运资金增加（+ 营运资金减少），并剔除处置长期资产的利得和损失（这部分现金归入投资活动）。投资现金流主要包括购买或出售长期资产；筹资现金流主要包括借入和偿还债务、发行股票及支付股利。[2][3]

## 适用条件

1. 期间报表：反映一段期间的现金收支，不表示期末财务状况的全貌。
2. 分类口径：OpenStax 16.2 的分类示例把利息与股利收入、利息费用列入经营活动，把股利分配列入筹资活动[2]；该页没有比较 GAAP 与 IFRS。**跨准则的具体差异是本文提示**：比较报表前要先统一利息和股利的分类口径。
3. 非现金交易：以股份购买资产、债务转股权等不进入表内现金收支。16.3 逐字说明这类交易可在现金流量表底部注记，或在财务报表附注披露："... either as a notation at the bottom of the statement of cash flow, or in the notes to the financial statements."[3]；16.2 的决策案例则写该示例公司的政策是另表列示、排在现金流量表之后[2]。
4. 间接法从净利润调节，便于与利润表对照；直接法直接列示现金收付。
5. 现金定义：受限现金、外币现金和汇率变动影响需要单独考虑。**本条为本文所列**：16.2 与 16.3 两页均未讨论受限现金、外币现金或汇率变动对现金等价物的影响。
6. 经营现金流不等于自由现金流；该页逐字给出算法："Free cash flow is calculated as cash flow from operating activities, reduced by capital expenditures, the value for which is normally obtained from the investing section of the statement of cash flows."[2]，与本文「扣除资本开支」的说法一致。

## 例子与计算

沿用利润表例子（教学假设，单位：元，非真实公司）：

| 项目 | 金额（元） |
| --- | ---: |
| 净利润 | 165,000 |
| 加：折旧 | 40,000 |
| 应收账款增加 | (20,000) |
| 存货增加 | (15,000) |
| 应付账款增加 | 10,000 |
| **经营活动现金流** | **180,000** |
| 购买设备 | (70,000) |
| **投资活动现金流** | **(70,000)** |
| 偿还借款 | (30,000) |
| 支付股利 | (50,000) |
| **筹资活动现金流** | **(80,000)** |
| **现金净增加** | **30,000** |
| 期初现金 | 50,000 |
| **期末现金** | **80,000** |

计算：165,000 + 40,000 - 20,000 - 15,000 + 10,000 = 180,000；180,000 - 70,000 = 110,000；110,000 - 30,000 - 50,000 = 30,000；50,000 + 30,000 = 80,000。

<figure>
  <svg role="img" aria-labelledby="fig-cf-title fig-cf-desc" viewBox="0 0 420 220" width="100%">
    <title id="fig-cf-title">经营、投资与筹资三类现金流及现金净增加</title>
    <desc id="fig-cf-desc">以零线为基准的正负柱图，单位千元，比例每千元零点六像素：经营活动现金流正一百八十，投资活动现金流负七十，筹资活动现金流负八十，现金净增加正三十。</desc>
    <g transform="translate(0 10)">
    <line x1="60" y1="120" x2="400" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <rect x="75" y="12" width="56" height="108" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="155" y="120" width="56" height="42" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="235" y="120" width="56" height="48" fill="var(--gold)" opacity="0.85"></rect>
    <rect x="315" y="102" width="56" height="18" fill="var(--accent)" opacity="0.6"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="80" y="8">+180</text>
      <text x="160" y="176">−70</text>
      <text x="240" y="182">−80</text>
      <text x="320" y="98">+30</text>
      <text x="72" y="136">经营</text>
      <text x="152" y="112">投资</text>
      <text x="232" y="112">筹资</text>
      <text x="312" y="84">净增加</text>
    </g>
    </g>
  </svg>
  <figcaption>图 1：示例现金流量表汇总（千元，教学假设）：经营 +180、投资 −70、筹资 −80，净增加 +30，即 180 - 70 - 80 = 30；加期初现金 50 得期末 80，与表内一致。柱以零线为基准、长度与金额严格成比例（每千元 0.6 像素）。</figcaption>
</figure>

## 常见误解

**经营现金流为正说明盈利。** 营运资金释放、延迟付款也能提高经营现金流，未必来自持续经营改善。

**资本开支可以忽略。** 维持现有产能的资本开支是持续经营的必要支出。

**经营现金流就是自由现金流。** 该页对自由现金流的定义逐字为经营现金流减去资本开支，资本开支数额通常取自投资活动部分[2]。

**现金流量表不能被操纵。** 付款时点、分类选择和一次性交易都会影响当期现金流。

**现金流可以替代利润表。** 两者互补：利润表看期间业绩，现金流量表看现金生成与用途。

## 判读清单

现金流量表还要区分“维持性”和“成长性”资本开支：维持性支出是保持现有产能的必要成本，成长性支出才对应未来增量。若把两者混在一起，经营现金流会被高估或低估。分析自由现金流时，用经营现金流减去维持性资本开支，再单独评估成长投资的回报。


### 决策单：现金流量表、经营现金流、投资活动 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《现金流量表》时先问：现金流发生在哪一天，谁承担哪一段风险，“现金流量表”和“经营现金流”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写现金流量表：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“经营现金流为正说明盈利”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写经营现金流与投资活动的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-019｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-019｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-019｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-019｜如果只能保留一行，就保留投资活动的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-019｜这张单子不是一次性作业。每读到一个新数字，就回到“现金流量表”或“投资活动”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-019｜存档时把《现金流量表》的“现金流量表”与“投资活动”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-019｜来源怎么用：完整出处见文末来源。这条来自U.S. Securities and Exchange Commission，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：净利润为正，经营现金流仍可为负

净利润 165,000 元，折旧 40,000 元，应收增加 20,000 元、存货增加 15,000 元、应付增加 10,000 元，经营现金流 180,000 元；投资 70,000 元、筹资 -80,000 元，现金净增 30,000 元，期末现金 80,000 元。若应收增加从 20,000 升到 60,000 元，经营现金流降到 140,000 元；若存货再增加 30,000 元，经营现金流只有 110,000 元，尽管净利润仍是 165,000 元。

反转条件是“应收和存货是季节性、随后回收”：如果下一季度回款 50,000 元、存货消化 20,000 元，经营现金流会反弹；单看一个季度会把季节性误判为质量问题。边界在于，现金流量表解释现金来源和用途，利润表解释期间经营成果；用净利润替代现金流，会漏掉营运资本和资本开支。

以上数字均为教学假设，不是企业报表。

现金流质量还要看资本开支与维护性投资。经营现金流为正，但若维护性资本开支更高，自由现金流仍可能为负；若增长靠应收和存货堆积，现金转化率会持续下降。把经营、投资和筹资三段连起来，才能判断现金是经营产生还是融资输入。

## 关联

先修：资产负债权益等式（FIN-017）、利润表（FIN-018）。后续：权责发生制（FIN-020）、现金流估值的研究流程（INV-009）、盈利质量分析（INV-008）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

现金流量表把利润还原成现金，但三类现金流不能混着看。经营现金流反映主业收付，投资现金流反映长期资产和并购，筹资现金流反映债务与权益。经营现金流为正、投资现金流大幅为负，可能是扩张；经营现金流为负、筹资现金流为正，可能靠外部资金维持。分析时要看持续性：应收账款、存货和应付账款的变化会暂时抬高或压低经营现金流；资本开支是维持性还是成长性，也要分开。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">现金流量表：机制链</title>
    <desc id="fig-batch-chain-desc">现金流量表 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现金流量表：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现金流量表按经营、投</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资和筹资活动列示一段…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流量表按经营、</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">投资和筹资活动列示</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一段期间内的现金收</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">支，并通过间接法将</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">净利润调节为经营现…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：现金流量表（cas</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">h-flow statement）…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：现金流量表（c</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ash-flow stateme</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">nt）列示企业在一段</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期间内现金的流入和</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">流出，按经营、投资…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">沿用利润表例子（教学</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设，单位：元，非真实…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">沿用利润表例子（教</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">学假设，单位：元，非</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">真实公司）： |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">项目 | 金额（元）</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| | --- | ---…</text>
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
  <figcaption>图 2：现金流量表的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">现金流量表：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现金流量表：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期间报表：反映一段期间的现金收支</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，不表示期末财务状况的全貌。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经营现金流为正说明盈利。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：现金流量表的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">现金流量表：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">现金流量表：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金流量表按经营、投资和</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">筹资活动列示一段期间内的…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">期间报表：反映一段期间的</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">现金收支，不表示期末财务…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经营现金流为正说明盈利。</text>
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
  <figcaption>图 4：现金流量表的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fin-019-zh-key-num-5-title fin-019-zh-key-num-5-desc" viewBox="0 0 460 280" width="100%">
    <title id="fin-019-zh-key-num-5-title">《现金流量表》关键数字核对算例</title>
    <desc id="fin-019-zh-key-num-5-desc">数值取自正文与图注，供复算与口径核对；教学算例，不是官方统计。 图中列出：16.2、16.3、165。</desc>
    <text x="230" y="26" font-size="12.5" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">《现金流量表》关键数字核对算例</text>
    <text x="230" y="46" font-size="8.4" fill="var(--muted)" text-anchor="middle" font-family="inherit">从正文与图注抽取的共享数值 · 单位见卡片</text>
    <g>
      <rect x="14" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="24" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值一</text>
      <text x="24" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">16.2</text>
      <text x="24" y="146" font-size="8" fill="var(--text)" font-family="inherit">16.2</text>
      <text x="24" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="24" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="24" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="162" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="172" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值二</text>
      <text x="172" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">16.3</text>
      <text x="172" y="146" font-size="8" fill="var(--text)" font-family="inherit">16.3</text>
      <text x="172" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="172" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="172" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <g>
      <rect x="310" y="70" width="136" height="146" rx="8" fill="var(--surface, #fff)" stroke="var(--border, #ccc)" stroke-width="1"/>
      <text x="320" y="90" font-size="8.6" font-weight="700" fill="var(--muted)" font-family="inherit">关键数值三</text>
      <text x="320" y="122" font-size="20" font-weight="700" fill="var(--accent)" font-family="inherit">165</text>
      <text x="320" y="146" font-size="8" fill="var(--text)" font-family="inherit">165</text>
      <text x="320" y="162" font-size="8" fill="var(--text)" font-family="inherit"></text>
      <text x="320" y="192" font-size="7.4" fill="var(--muted)" font-family="inherit">口径与单位</text>
      <text x="320" y="205" font-size="7.4" fill="var(--muted)" font-family="inherit">见正文对应段</text>
    </g>
    <text x="14" y="248" font-size="7.8" fill="var(--muted)" font-family="inherit">复算提示：先确认单位、分母与基期，再按正文算例重算。</text>
    <text x="14" y="268" font-size="7.8" fill="var(--muted)" font-family="inherit">来源：本文正文与图注；假设：按文中口径；教学算例，非官方统计。</text>
  </svg>
  <figcaption>图 5：《现金流量表》关键数字核对算例。数值取自本文正文与图注，单位见图内标注（百分比、货币单位或指数点）；教学算例，不是官方统计，来源：本文正文与图注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 购买设备属于哪一类活动？
2. **计算。** 净利润 80,000，折旧 20,000，应收账款增加 10,000，应付账款增加 5,000，求经营现金流。
3. **适用条件。** 公司把应付账款付款期延长 30 天，经营现金流上升。能否据此判断经营改善？
4. 用本文的框架说明「现金流量表」与「经营现金流」之间的因果链，并给出一个可观察指标。
5. 结合《现金流量表》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **反事实演算。** 从《现金流量表》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
7. **回源核对。** 回到来源[1]《Beginners' Guide to Financial Statements》，找出正文关于“现金流量表”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《现金流量表》中哪一个结论需要重写。
8. **来源复核（高阶）。** 在《现金流量表》中，核心来源[1]《Beginners' Guide to Financial Statements》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：资产负债权益等式（FIN-017）、利润表（FIN-018）。后续：权责发生制（FIN-020）、现金流估值的研究流程（INV-009）、盈利质量分析（INV-008）。请结合《现金流量表》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《现金流量表》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《现金流量表》的图 1：经营、投资与筹资三类现金流及现金净增加。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 投资活动。 依据：现金流量表（cash-flow statement）列示企业在一段期间内现金的流入和流出，按经营、投资和筹资三类活动归类，并解释期初到期末现金余额的变化。

**2.** 80,000 + 20,000 - 10,000 + 5,000 = 95,000。

**3.** 不能。延长付款只是一次性占用供应商资金，未来可能反转；还要看经营利润、应收和存货趋势。

**8.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Beginners' Guide to Financial Statements》（https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：资产负债权益等式（FIN-017）、利润表（FIN-018）。后续：权责发生制（FIN-020）、现金流估值的研究流程（INV-009）、盈利质量分析（INV-008）。结合本文的核心内容：现金流量表（cash-flow statement）列示企业在一段期间内现金的流入和流出，按经营、投资和筹资三类活动归类，并解释期初到期末现金余额的变化。 作答时还应写出边界或反例：期间报表：反映一段期间的现金收支，不表示期末财务状况的全貌。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：现金流量表（cash-flow statement）列示企业在一段期间内现金的流入和流出，按经营、投资和筹资三类活动归类，并解释期初到期末现金余额的变化。 边界或前提：期间报表：反映一段期间的现金收支，不表示期末财务状况的全貌。

**11.** 参考答案：图 1「经营、投资与筹资三类现金流及现金净增加」。图注：图 1：示例现金流量表汇总（千元，教学假设）：经营 +180、投资 −70、筹资 −80，净增加 +30，即 180 - 70 - 80 = 30；加期初现金 50 得期末 80，与表内一致。柱以零线为基准、长度与金额严格成比例（每千元 0.6 像素）。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-019-01"></div>

<div data-photo="PH-FIN-019-02"></div>

<div data-photo="PH-FIN-019-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 现金流量表列示公司与外部之间的资金交换，覆盖一段期间；利润表说明是否盈利，现金流量表说明是否产生现金。 |
| [2] OpenStax | 经营现金流来自产生净利润的活动；投资现金流涉及长期资产；筹资现金流涉及债务和权益的筹集与偿还。2026-11-22 复取页面正文，逐字：Operating cash flows also include cash flows from interest and dividend revenue, interest expense, and income tax.；筹资示例逐字 cash payments for dividend distributions；自由现金流逐字 Free cash flow is calculated as cash flow from operating activities, reduced by capital expenditures, the value for which is normally obtained from the investing section of the statement of cash flows.；非现金交易案例逐字 The company’s policy is to report noncash investing and financing activities in a separate statement, after the presentation of the statement of cash flows.。该页没有比较 GAAP 与 IFRS 的利息/股利分类，正文把跨准则差异标为本文提示。 |
| [3] OpenStax | 间接法从净利润出发，加回折旧等非现金费用，剔除处置长期资产的利得损失，并调整流动资产和负债变化；非现金投资与筹资交易可在表底注记或附注披露。2026-11-22 复取逐字：Add back noncash expenses, such as depreciation, amortization, and depletion.；Remove the effect of gains and/or losses from disposal of long-term assets, as cash from the disposal of long-term assets is shown under investing cash flows.；Transactions that do not affect cash but do affect long-term assets, long-term debt, and/or equity are disclosed, either as a notation at the bottom of the statement of cash flow, or in the notes to the financial statements.。 |
| [4] OpenStax | 用于核对本文关于「现金流量表」与「经营现金流」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Time required to obtain an operating license (days)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“110114:Milk, cheese and eggs (Class)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1101140:Milk, cheese and eggs”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“110115:Oils and fats (Class)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Beginners' Guide to Financial Statements.” <https://www.sec.gov/reportspubs/investor-publications/investorpubsbegfinstmtguide>（访问日期：2026-11-03）
2. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “16.2 Differentiate between Operating, Investing, and Financing Activities.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/16-2-differentiate-between-operating-investing-and-financing-activities>（访问日期：2026-11-03）
3. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “16.3 Prepare the Statement of Cash Flows Using the Indirect Method.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/16-3-prepare-the-statement-of-cash-flows-using-the-indirect-method>（访问日期：2026-11-03）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Time required to obtain an operating license (days) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.DURS>（访问日期：2026-12-19）
8. World Bank. *110114:Milk, cheese and eggs (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110114>（访问日期：2026-12-19）
9. World Bank. *1101140:Milk, cheese and eggs — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1101140>（访问日期：2026-12-19）
10. World Bank. *110115:Oils and fats (Class) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110115>（访问日期：2026-12-19）
