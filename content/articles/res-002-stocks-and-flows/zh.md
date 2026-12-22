---
lang: zh-CN
title: 存量与流量
slug: stocks-and-flows
summary: 存量是某一时点的余额，流量是一段期间的变动；把赤字当债务、把收入当财富，会混淆会计恒等式与因果解释。
---

## 研究问题

同样说“债务增加”，可能指年末余额高于年初，也可能指当年赤字。两者常被写成同一个金额单位，含义却不同：前者是时点存量，后者是期间流量。本文用国民账户的存量—流量恒等式检查债务与赤字、财富与收入的口径，说明何时可以说两者一致，以及哪些差异不能当作经济结论。范围限于记账规则；文中数字均为教学假设，不是观测数据。

## 数据

存量是某一时点持有或承担的资产与负债；流量是一段期间内经济价值的创造、转换、交换、转移或消失。存量记入资产负债表，通常在期初和期末编制；流量记入其余账户。存量来自过去流量和其他变化的积累，又被本期流量改变。本文示例均以人民币计价，存量记为亿元、流量记为亿元每年，数值都是教学假设。

| 指标 | 定义 | 单位 | 时点或期间 | 示例值（假设） | 许可 |
| --- | --- | --- | --- | --- | --- |
| 政府债务余额 | 期末未偿债务 | 亿元 | 第 t 年末 | 106 | 不适用（教学假设） |
| 财政赤字 | 当年净借款 | 亿元/年 | 第 t 年 | 8 | 不适用（教学假设） |
| 家庭净财富 | 期末资产减负债 | 亿元 | 第 t 年末 | 525 | 不适用（教学假设） |
| 家庭可支配收入 | 当年收入 | 亿元/年 | 第 t 年 | 60 | 不适用（教学假设） |
| 存货 | 期末持有存货 | 亿元 | 第 t 年末 | 48 | 不适用（教学假设） |

国民账户同时记录流量与存量：资产负债表列示资产、负债与净值，期初到期末的变化来自积累账户中的交易——这是 ONS 的说明[2]。

## 方法与假设

基本恒等式是：期初存量 + 本期交易 + 其他物量变化 + 持有损益 = 期末存量。交易包括净借款和投资；其他物量变化包括灾害损毁和资产发现；持有损益来自价格或汇率变化。赤字只是“净借款”这一流量，不是债务存量。本文假设各期口径一致、估值日一致，且流量期间与存量期间首尾衔接；若假设不成立，残差应先核查口径。

期末存量等于期初存量加上交易与其他变化；联合国口径把存量定义为某一时点的持有量，把流量定义为一段期间内经济价值的创造、转换、交换、转移或消失[1]。

## 结果

设期初债务 100，当年净借款 8，重估价 -2，则期末债务 = 100 + 8 - 2 = 106。债务增加 6，而赤字是 8。若同年 GDP 为 210，政府债务余额占 GDP 比重为 `106 / 210 ≈ 50.5%`。分子是期末存量，分母是同年流量，必须同时说明时点和期间。

家庭例：期初财富 500，可支配收入 60，消费 45，储蓄 15，持有损益 10，则期末财富 = 500 + 15 + 10 = 525。财富增加 25，储蓄只有 15，差额来自资产价格。把财富增长全归因于储蓄，会把重估价误读成新增积累。

存货例：期初 40，购入 100，销售成本 95，持有损益 3，则期末 = 40 + 100 - 95 + 3 = 48。期末比期初多 8，但其中 3 来自价格变化。

### 汇总与期末规则

汇总存量时，所有单位必须使用同一估值日和估值基础；汇总流量时，所有流量必须属于同一期间和覆盖范围。存量与流量不能直接相加，也不能把不同日期的余额相加当作期间流量。总额与净额、资产总值与净值是不同指标；合并会抵消同一集团内部的债权债务，非合并则保留。期末规则是：本期期末存量等于下期期初存量，不能重复计入；流量按权责发生制记入发生期间，而不是现金收付日期——SNA 2008 逐字写 "In principle, national accounts record actual transactions on an accrual basis, not on a cash basis."，并补 "Conceptually national accounts follow the same principle as business accounting."[1]。

<figure>
  <svg role="img" aria-labelledby="fig-sf-title fig-sf-desc" viewBox="0 0 420 200" width="100%">
    <title id="fig-sf-title">存量与流量：期初、流量与期末</title>
    <desc id="fig-sf-desc">中央一个方框表示年末政府债务存量一百零六亿元；左侧流入箭头标注赤字每年加八，右侧流出箭头标注持有损益等每年减二；方框下方写明期初一百、变化加六、期末一百零六。</desc>
    <rect x="165" y="70" width="130" height="60" fill="var(--accent)" opacity="0.35"></rect>
    <line x1="70" y1="100" x2="155" y2="100" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="155,92 165,100 155,108" fill="var(--muted)"></polygon>
    <line x1="295" y1="100" x2="380" y2="100" stroke="var(--muted)" stroke-width="2"></line>
    <polygon points="372,92 380,100 372,108" fill="var(--muted)"></polygon>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">单位：亿元（教学假设）</text>
      <text x="176" y="96">债务余额</text>
      <text x="176" y="112">106（期末）</text>
      <text x="74" y="88">流量：赤字 +8/年</text>
      <text x="300" y="88">−2/年（持有损益等）</text>
      <text x="70" y="160">期初 100 ＋ 8 − 2 = 期末 106，存量变化 +6</text>
      <text x="70" y="180">存量是时点数，流量是期间数，两者单位同为亿元但不可直接相加</text>
    </g>
  </svg>
  <figcaption>图 1：存量—流量示意：政府债务余额是时点存量（期末 106 亿元），赤字与持有损益是期间流量（+8 与 −2 亿元每年），100 + 8 − 2 = 106。图为教学假设，方框与箭头的尺寸不表示任何比例尺度。</figcaption>
</figure>

## 稳健性

改用市值或名义值、总额或净额、合并或非合并、日历年末或财政年末，都会改变存量水平；外币债务折算也会让本币债务在没有新借款时变化。稳健性检查是重算恒等式并保留残差：若“期初 + 流量 + 其他变化 + 重估价”与期末不一致，应检查口径和估值日，而不是把残差硬塞进流量。跨期比较还要核对资产范围和部门边界。

## 局限

资产负债表可能漏掉或有负债、养老金缺口和未登记资产；估值日不同、数据修订和统计误差会产生残差。会计恒等式只保证记账一致，不说明债务为何增加，也不能证明政策效果。本文数字为假设，不能当作任何国家或机构的实际数据。

## 复现

记录序列代码、估值基础、合并范围、存量时点、流量期间、币种和汇率日期；保存数据版本与取得时间；用同一公式重算并报告残差；把假设情景与观测数据分开标注。

## 结论强度

存量—流量关系是会计关系，属于描述性一致性；它约束“什么可以和什么相加”，不提供因果识别。可以据此说赤字 8 与债务增加 6 的差额来自重估价，但不能据此说赤字导致了某种经济结果。

本文对两类概念的边界沿用 ONS 的定义：流量反映经济价值的创造、转换、交换、转移或消失，资产负债表则是某一时点资产与负债价值的报表[3]。

### 决策单：存量、流量、会计恒等式 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《存量与流量》时，把“存量”“流量”“会计恒等式”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写存量的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和流量是不是同一层次。

接着写流量与会计恒等式的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-002｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-002｜最后写反证：若换样本、换时期或换度量，会计恒等式消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-002｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-002｜如果只能保留一行，就保留会计恒等式的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-002｜这张单子不是一次性作业。每读到一个新数字，就回到“存量”或“会计恒等式”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-002｜存档时把《存量与流量》的“存量”与“会计恒等式”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-002｜来源怎么用：完整出处见文末来源。这条来自European Commission; International Monetary Fund; Organisation for Economic Co-operation and Development; United Nations; World Bank，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

在《存量与流量》中，先看这几条：
- 必需先修：数据单位与统计口径（RES-001）。
- 相关与推荐阅读：频率与时间对齐（RES-003）、季调与数据修订（RES-004）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">存量与流量：机制链</title>
    <desc id="fig-batch-chain-desc">存量与流量 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存量与流量：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存量是某一时点的余额</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，流量是一段期间的变…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">存量是某一时点的余</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">额，流量是一段期间</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的变动；把赤字当债</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">务、把收入当财富，</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会混淆会计恒等式与…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：同样说“债</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">务增加”，可能指年末…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：同样说“</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债务增加”，可能指</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">年末余额高于年初，</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">也可能指当年赤字。</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">两者常被写成同一个…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存量是某一时点持有或</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">承担的资产与负债；流…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">存量是某一时点持有</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">或承担的资产与负债</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；流量是一段期间内</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">经济价值的创造、转</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">换、交换、转移或消…</text>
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
  <figcaption>图 2：存量与流量的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">存量与流量：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存量与流量：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产负债表可能漏掉或有负债、养老</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金缺口和未登记资产；估值日不同、</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数据修订和统计误差会产生残差。会</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">计恒等式只保证记账一致，不说明债…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：存量与流量的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">存量与流量：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">存量与流量：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">存量是某一时点的余额，流</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">量是一段期间的变动；把赤…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产负债表可能漏掉或有负</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债、养老金缺口和未登记资…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES-00</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">1）。</text>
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
  <figcaption>图 4：存量与流量的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 期初债务 100，净借款 8，重估价 -2。期末债务是多少？债务增加多少？为什么不是 8？
2. 期初财富 500，储蓄 15，持有损益 10。期末财富是多少？财富变化中有多少来自储蓄？
3. 期末债务 106，同年 GDP 210。政府债务余额占 GDP 比重是多少？分子分母的时点与期间应如何说明？
4. 用 100 字说明《存量与流量》里的核心指标，必须写出分母和单位。
5. 把“存量”与“流量”各写成一个可观察变量，并指出二者的时间差。
6. 给“会计恒等式”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《存量与流量》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《存量与流量》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《存量与流量》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“存量”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《存量与流量》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **来源复核（高阶）。** 在《存量与流量》中，核心来源[1]《System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks,…》（United Nations）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：数据单位与统计口径（RES-001）。请结合《存量与流量》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 期末债务 = 100 + 8 - 2 = 106；增加 6。净借款是 8，但重估价 -2 使余额少增 2。

**2.** 期末财富 = 500 + 15 + 10 = 525；储蓄贡献 15，持有损益贡献 10。

**3.** `106 / 210 ≈ 50.5%`。106 是期末存量，210 是同年 GDP 流量；应写明估值日和 GDP 期间。

**12.** 参考答案：来源[1]为 United Nations 的《System of National Accounts 2008, Chapter 2 "Overview" (¶2.56), Chapter 3 "Stocks, flows and accounting rules" and Chapter 13 "The balance sheet"》（https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：数据单位与统计口径（RES-001）。结合本文的核心内容：存量是某一时点的余额，流量是一段期间的变动；把赤字当债务、把收入当财富，会混淆会计恒等式与因果解释。 作答时还应写出边界或反例：存量是某一时点的余额，流量是一段期间的变动；把赤字当债务、把收入当财富，会混淆会计恒等式与因果解释。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-002-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] United Nations | 权责发生制一句由第 2 章承担，逐字（¶2.56）："In principle, national accounts record actual transactions on an accrual basis, not on a cash basis." 与 "Conceptually national accounts follow the same principle as business accounting."，同段先写 "One has thus to distinguish carefully between the point in time at which a transaction and the corresponding cash movement take place."；登记章节名经目录核对为原题写法 "Chapter 3: Stocks, flows and accounting rules" 与 "Chapter 13: The balance sheet"（另 "Chapter 2: Overview" 为 accrual 句所在章）。存量／流量的定义与期末等于下期期初等规则仍出自第 3 章与第 13 章。取证说明：该 PDF 为双栏排版，pdftotext 的默认模式与 -layout 模式都会把左右栏文字互相插断（实测 "In principle, national accounts record a…" 在这两种输出中均不连续），只有 -raw 模式给出阅读顺序，故引文一律在 -raw 文本中断言连续命中后才登记。 |
| [2] Office for National Statistics (UK) | 国民账户同时记录流量与存量；资产负债表列示资产、负债与净值，期初到期末的变化来自积累账户中的交易和其他流量，以及重分类和重估价。 |
| [3] Office for National Statistics (UK) | 流量反映经济价值的创造、转换、交换、转移或消失；资产负债表是某一时点资产与负债价值的报表。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Statistical performance indicators (SPI): Overall score (scale 0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Lithuania (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Luxembourg (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Netherlands (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Net bilateral aid flows from DAC donors, Norway (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. European Commission, International Monetary Fund, Organisation for Economic Co-operation and Development, United Nations and World Bank. *System of National Accounts 2008*, Chapter 3 and Chapter 13. <https://unstats.un.org/unsd/nationalaccount/docs/SNA2008.pdf>（访问日期：2026-10-30）
2. Office for National Statistics. “An introduction to the UK national accounts.” Blue Book 2018. Open Government Licence v3.0. <https://www.ons.gov.uk/economy/grossdomesticproductgdp/compendium/unitedkingdomnationalaccountsthebluebook/2018/anintroductiontotheuknationalaccounts>（访问日期：2026-10-30）
3. Office for National Statistics. “Glossary.” Blue Book 2019. Open Government Licence v3.0. <https://www.ons.gov.uk/economy/grossdomesticproductgdp/compendium/unitedkingdomnationalaccountsthebluebook/2019/glossary>（访问日期：2026-10-30）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Statistical performance indicators (SPI): Overall score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.OVRL>（访问日期：2026-12-19）
8. World Bank. *Net bilateral aid flows from DAC donors, Lithuania (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.LTUL.CD>（访问日期：2026-12-19）
9. World Bank. *Net bilateral aid flows from DAC donors, Luxembourg (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.LUXL.CD>（访问日期：2026-12-19）
10. World Bank. *Net bilateral aid flows from DAC donors, Netherlands (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.NLDL.CD>（访问日期：2026-12-19）
11. World Bank. *Net bilateral aid flows from DAC donors, Norway (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/DC.DAC.NORL.CD>（访问日期：2026-12-19）
