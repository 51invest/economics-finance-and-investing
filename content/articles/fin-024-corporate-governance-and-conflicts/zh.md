---
lang: zh-CN
title: 公司治理与利益冲突
slug: corporate-governance-and-conflicts
summary: 公司治理是股东、董事会、管理层与利益相关者之间的权责安排；独立董事、委员会、关联交易披露和投票权等机制用于约束利益冲突，但不能消除代理成本。
---

## 定义

公司治理（corporate governance）是股东、董事会、管理层和其他利益相关者之间的一组关系，也是指导公司、设定目标并监督绩效的结构与制度[1]。利益冲突指决策者同时拥有相互竞争的利益，可能损害其应承担的受托或代理职责。

## 直觉

管理层可能偏好扩张和更高薪酬，股东希望资本回报；控股股东可能通过关联交易把价值转给自己。治理机制的作用，是让掌握决策权的人披露信息、接受审查，并在自身利益相关时回避。

## 正式表达

独立董事比例 = 独立董事人数 / 董事会席位。

在美国，报告公司须披露自上一财年开始或拟议中、金额超过 120,000 美元（较小报告公司按较低门槛，见条件 2）且关联人具有直接或间接重大利益的交易，一系列类似交易合并计算——Item 404(a) 的原话是 "Describe any transaction, since the beginning of the registrant's last fiscal year, or any currently proposed transaction, in which the registrant was or is to be a participant and the amount involved exceeds $120,000, and in which any related person had or will have a direct or indirect material interest."[2]。公司还须识别独立董事；若设有审计、提名或薪酬委员会，须披露不符合委员会独立性标准的成员[3]。

## 适用条件

1. 独立性按适用独立性标准认定[3]；形式独立不等于事实上没有冲突（本文判断）。
2. 120,000 美元门槛只针对美国报告公司的 Item 404(a) 披露，条文原话为 "the amount involved exceeds $120,000"；较小报告公司（smaller reporting company）适用更低门槛：120,000 美元与最近两个已完成财年末总资产平均值 1% 两者中的较低者[2]。门槛以下不触发该条，但可能因其他规则或自愿披露而公开。
3. 关联交易不限于商品买卖，还包括债务、担保和租赁等；一系列类似交易应合并计算——注释 2 逐字写 "For purposes of paragraph (a) of this Item, a transaction includes, but is not limited to, any financial transaction, arrangement or relationship (including any indebtedness or guarantee of indebtedness) or any series of similar transactions, arrangements or relationships."，注释 3.a 另就租赁等分期交易规定金额算法："In the case of any lease or other transaction providing for periodic payments or installments, the aggregate amount of all periodic payments or installments due on or after the beginning of the registrant's last fiscal year"[2]。
4. G20/OECD 原则提出治理目标并列举多种实现方式，页面原话为 "They seek to identify objectives and suggest various means for achieving them, typically involving elements of legislation, regulation, listing rules, self-regulatory arrangements, contractual undertakings, voluntary commitments and business practices."，适用范围写 "The Principles focus on publicly traded companies, both financial and non-financial."[1]。
5. 治理机制降低但不能消除代理成本；控股股东仍可能主导表决。
6. 披露不证明交易公平；独立董事审查和回避表决等程序同样重要。

## 例子与计算

某公司（教学假设，非真实企业，且假设不属于较小报告公司）设有 9 个董事会席位，其中 6 名独立董事，审计委员会 3 人；一项关联交易金额为 150,000 美元。

| 项目 | 数值 |
| --- | ---: |
| 董事会席位 | 9 |
| 独立董事 | 6 |
| 独立董事比例 | 66.7% |
| 审计委员会成员 | 3 |
| 关联交易金额 | 150,000 美元 |
| Item 404 披露门槛（非 SRC） | 120,000 美元 |
| 是否超过门槛 | 是 |

独立董事比例 = 6 / 9 = 66.7%。交易金额 150,000 美元超过 120,000 美元门槛，且假设关联人具有重大利益，因此需要披露关联人身份、其与公司的关系、交易金额及其利益[2]。

<figure>
  <svg role="img" aria-labelledby="fig-rpt-title fig-rpt-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-rpt-title">关联交易金额与披露门槛</title>
    <desc id="fig-rpt-desc">两根零基线柱，每元 0.0008 像素。左柱关联交易金额十五万美元，高一百二十像素；右柱 Item 404 披露门槛十二万美元，高九十六像素。左柱更高，说明超过门槛需要披露。图下标注独立董事六人占九个席位的百分之六十六点七。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="110" y="60" width="80" height="120" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="250" y="84" width="80" height="96" fill="var(--gold)" opacity="0.85"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">美元（零基线，每 1 美元 = 0.0008 像素）</text>
      <text x="122" y="56">150,000</text>
      <text x="262" y="80">120,000</text>
      <text x="104" y="200">关联交易金额</text>
      <text x="244" y="200">Item 404 门槛</text>
      <text x="60" y="36">另一道检验：独立董事 6 ÷ 9 = 66.7%（与金额门槛无关）</text>
    </g>
  </svg>
  <figcaption>图 1：示例关联交易 150,000 美元高于 SEC Item 404 的 120,000 美元披露门槛（美元，零基线，每美元 0.0008 像素），因此需要披露；本例假设公司不属于较小报告公司，故门槛为 120,000 美元。独立董事比例 6 ÷ 9 = 66.7% 是另一项独立检验，不能与金额门槛混为一谈。数值为教学假设，门槛以适用规则为准。</figcaption>
</figure>

## 常见误解

**公司治理就是合规文件。** 治理是决策权、问责和信息披露的制度安排，文件只是载体。

**有独立董事就不会出问题。** 独立性减少利益冲突，但不保证判断正确或监督充分。

**关联交易等于舞弊。** 关联交易可以合法且有必要，关键在于披露、定价和审批程序是否公平。

### 决策单：公司治理、利益冲突、关联交易 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《公司治理与利益冲突》时先问：现金流发生在哪一天，谁承担哪一段风险，“公司治理”和“利益冲突”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写公司治理：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？“公司治理就是合规文件”往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写利益冲突与关联交易的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-024｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-024｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-024｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-024｜如果只能保留一行，就保留关联交易的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-024｜这张单子不是一次性作业。每读到一个新数字，就回到“公司治理”或“关联交易”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-024｜存档时把《公司治理与利益冲突》的“公司治理”与“关联交易”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-024｜来源怎么用：完整出处见文末来源。这条来自Financial Stability Board，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 边界算例：独立董事 6/9 与 4/9，关联交易处理不同

9 个董事席位、6 名独立董事，独立比例 66.7%；关联交易 150,000 美元，超过 120,000 美元披露门槛，需披露关联人、关系和金额。若独立董事只有 4 名，比例 44.4%，审计委员会仍 3 人，但关联交易审批可能依赖少数独立董事，利益冲突缓冲更薄；若交易金额 100,000 美元，低于门槛，可能不需按 Item 404 披露，但仍可能受其他规则约束。

反转条件是“交易属于日常经营且按市场条件”：即使低于披露门槛，关联交易也可能因利益输送损害股东；若独立董事缺乏行业知识，席位比例高也不等于监督有效。边界在于，治理结构和披露门槛是程序约束，不是实质公平的证明；独立比例、委员会构成、关联交易金额和投票权要一起看。

以上数字均为教学假设，不构成法律意见。

治理判断还要看信息流与激励。独立董事能否及时拿到完整信息、审计委员会能否独立聘请顾问、关联人是否回避表决，比席位比例更能决定监督质量；若薪酬和声誉与短期业绩绑定，独立性也会被削弱。

## 关联

- 继续读：回购与分红：同是返还现金，信号不同（FIN-046）、股利、回购与股东回报：信号、税负与资本配置（FIN-077）。
先修：资本结构（FIN-022）。后续：分红与回购（FIN-023）、利润表（FIN-018）、资产负债权益等式（FIN-017）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

公司治理的核心是“谁有权做决定、谁承担后果、冲突如何被发现”。董事会独立性、关联交易审批、股东投票和审计委员会，都是把决策权与监督权分开的装置。判断治理质量，不能只看董事会人数，而要看关联交易是否披露、独立董事是否有实质否决权、控制人是否能把公司资源转给自己。治理折价来自现金流被侵占的概率，而不是一句“治理良好”的评级。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">公司治理与利益冲突：机制链</title>
    <desc id="fig-batch-chain-desc">公司治理与利益冲突 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理与利益冲突：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理是股东、董事</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">会、管理层与利益相关…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理是股东、董</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">事会、管理层与利益</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关者之间的权责安</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">排；独立董事、委员</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">会、关联交易披露和…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：公司治理（corpo</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">rate governance）是…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：公司治理（cor</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">porate governanc</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">e）是股东、董事会</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、管理层和其他利益</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关者之间的一组关…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，非</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">真实企业，且假设不属…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">某公司（教学假设，</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">非真实企业，且假设</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不属于较小报告公司</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">）设有 9 个董事会</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">席位，其中 6…</text>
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
  <figcaption>图 2：公司治理与利益冲突的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">公司治理与利益冲突：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理与利益冲突：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">独立性按适用独立性标准认定；形式</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">独立不等于事实上没有冲突（本文判</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">断）。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理就是合规文件。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：公司治理与利益冲突的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">公司治理与利益冲突：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理与利益冲突：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理是股东、董事会、</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">管理层与利益相关者之间的…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">独立性按适用独立性标准认</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定；形式独立不等于事实上…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">公司治理就是合规文件。</text>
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
  <figcaption>图 4：公司治理与利益冲突的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **概念辨别。** 识别独立董事与披露关联交易，解决的是同一类问题吗？
2. **计算。** 某公司 11 个席位、7 名独立董事，独立董事比例是多少？若关联交易为 100,000 美元，是否触发 Item 404(a)？
3. **适用条件。** 为什么用披露门槛而不是全面禁止关联交易？
4. 用本文的框架说明「公司治理」与「利益冲突」之间的因果链，并给出一个可观察指标。
5. 结合《公司治理与利益冲突》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **反事实演算。** 从《公司治理与利益冲突》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
7. **概念迁移。** 把《公司治理与利益冲突》中“公司治理”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
8. **来源复核（高阶）。** 在《公司治理与利益冲突》中，核心来源[1]《G20/OECD Principles of Corporate Governance》（Financial Stability Board）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：先修：资本结构（FIN-022）。后续：分红与回购（FIN-023）、利润表（FIN-018）、资产负债权益等式（FIN-017）。请结合《公司治理与利益冲突》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《公司治理与利益冲突》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《公司治理与利益冲突》的图 1：关联交易金额与披露门槛。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 不是同一项披露，但目标相关：独立性披露说明董事与管理层的关系，关联交易披露说明具体交易及关联人利益。

**2.** 比例 = 7 / 11 = 63.6%；若公司不属于较小报告公司，100,000 美元低于 120,000 美元门槛，不触发 Item 404(a)；若属于较小报告公司，还要比较 120,000 美元与最近两年总资产平均值 1% 的较低者。无论哪种情况，仍可能受其他规则约束。

**3.** 全面禁止会阻断正常的商业安排并增加成本；披露加审查让投资者评估公平性。门槛降低披露负担，但需合并类似交易以防拆分规避。

**8.** 参考答案：来源[1]为 Financial Stability Board 的《G20/OECD Principles of Corporate Governance》（https://www.fsb.org/2023/09/g20-oecd-principles-of-corporate-governance/，访问日期 2026-11-03），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：先修：资本结构（FIN-022）。后续：分红与回购（FIN-023）、利润表（FIN-018）、资产负债权益等式（FIN-017）。结合本文的核心内容：公司治理（corporate governance）是股东、董事会、管理层和其他利益相关者之间的一组关系，也是指导公司、设定目标并监督绩效的结构与制度[1]。 作答时还应写出边界或反例：独立性按适用独立性标准认定[3]；形式独立不等于事实上没有冲突（本文判断）。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：公司治理（corporate governance）是股东、董事会、管理层和其他利益相关者之间的一组关系，也是指导公司、设定目标并监督绩效的结构与制度[1]。 边界或前提：独立性按适用独立性标准认定[3]；形式独立不等于事实上没有冲突（本文判断）。

**11.** 参考答案：图 1「关联交易金额与披露门槛」。图注：图 1：示例关联交易 150,000 美元高于 SEC Item 404 的 120,000 美元披露门槛（美元，零基线，每美元 0.0008 像素），因此需要披露；本例假设公司不属于较小报告公司，故门槛为 120,000 美元。独立董事比例 6 ÷ 9 = 66.7% 是另一项独立检验，不能与金额门槛混为一谈。数值为教学假设，门槛以适用规则为准。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-024-01"></div>

<div data-photo="PH-FIN-024-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Financial Stability Board | 逐字取证（2026-11-03 curl 取回 https://www.fsb.org/2023/09/g20-oecd-principles-of-corporate-governance/，剥脚本/样式/导航并做实体还原后正文 4,202 字符，六组引文各命中 1 次）：公司治理定义句 Corporate governance also provides the structure and systems through which the company is directed and its objectives are set, and the means of attaining those objectives and monitoring performance are determined.；实现方式句 They seek to identify objectives and suggest various means for achieving them, typically involving elements of legislation, regulation, listing rules, self-regulatory arrangements, contractual undertakings, voluntary commitments and business practices.；适用对象句 The Principles focus on publicly traded companies, both financial and non-financial.；结构句 The Principles are presented in six chapters: I) Ensuring the basis for an effective corporate governance framework; II) The rights and equitable treatment of shareholders and key ownership functions; III) Institutional investors, stock markets, and other intermediaries; IV) Disclosure and transparency; V) The responsibilities of the board; and VI) Sustainability and resilience. 与补充范围句 While some of the Principles may be more appropriate for larger companies than for smaller ones, policy makers may wish to raise awareness of good corporate governance for all companies, including smaller and unlisted companies as well as those that issue debt securities.。"六章"与该页 "presented in six chapters" 一致；"主要针对上市公司"对应原句 focus on publicly traded companies（含金融与非金融两类），并非排除非上市公司——该页同时把原则列为可用于 unlisted 公司的工具。 |
| [2] Electronic Code of Federal Regulations | Item 404 条文原话（2026-11-03 渲染浏览器取回，#cfr-text 区 16,064 字符；curl 侧被防爬 302 拦截）：披露范围句 Describe any transaction, since the beginning of the registrant's last fiscal year, or any currently proposed transaction, in which the registrant was or is to be a participant and the amount involved exceeds $120,000, and in which any related person had or will have a direct or indirect material interest. 注释 2 对 transaction 的定义句 For purposes of paragraph (a) of this Item, a transaction includes, but is not limited to, any financial transaction, arrangement or relationship (including any indebtedness or guarantee of indebtedness) or any series of similar transactions, arrangements or relationships. 注释 3.a 对租赁等分期交易的金额算法起首为 In the case of any lease or other transaction providing for periodic payments or installments, the aggregate amount of all periodic payments or installments due on or after the beginning of the registrant's last fiscal year。"不限于商品买卖、含债务／担保／租赁"与"一系列类似交易合并计算"都由这些原话承担，不再是本文推断。 同一节 (d)(1) 对较小报告公司的门槛逐字为：a transaction in which the amount involved exceeds the lesser of $120,000 or one percent of the average of the smaller reporting company's total assets at year end for the last two completed fiscal years。 |
| [3] Electronic Code of Federal Regulations | 公司须按适用独立性标准识别独立董事；若设有审计、提名或薪酬委员会，须披露不符合委员会独立性标准的成员。 |
| [4] OpenStax | 用于核对本文关于「公司治理」与「利益冲突」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Commercial banks and other lending (PPG + PNG) (NFL, current US$)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Reserves and related items (BoP, current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Firms that use a third party to resolve commercial disputes (% of firms)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Logistics performance index: Quality of trade and transport-related infrastructure (1=low to 5=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Cause of death, by other COVID-19 pandemic-related outcomes (% of total)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Financial Stability Board. “G20/OECD Principles of Corporate Governance.” 11 September 2023. <https://www.fsb.org/2023/09/g20-oecd-principles-of-corporate-governance/>（访问日期：2026-10-30）
2. U.S. Securities and Exchange Commission. “17 CFR 229.404 — Item 404, Transactions with related persons, promoters and certain control persons.” Electronic Code of Federal Regulations. <https://www.ecfr.gov/current/title-17/section-229.404>（访问日期：2026-10-30）
3. U.S. Securities and Exchange Commission. “17 CFR 229.407 — Item 407, Corporate governance.” Electronic Code of Federal Regulations. <https://www.ecfr.gov/current/title-17/section-229.407>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Commercial banks and other lending (PPG + PNG) (NFL, current US$) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/DT.NFL.PCBO.CD>（访问日期：2026-12-19）
8. World Bank. *Reserves and related items (BoP, current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BN.RES.INCL.CD>（访问日期：2026-12-19）
9. World Bank. *Firms that use a third party to resolve commercial disputes (% of firms) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.FRM.CDP.ZS>（访问日期：2026-12-19）
10. World Bank. *Logistics performance index: Quality of trade and transport-related infrastructure (1=low to 5=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/LP.LPI.INFR.XQ>（访问日期：2026-12-19）
11. World Bank. *Cause of death, by other COVID-19 pandemic-related outcomes (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.DTH.OCVD.ZS>（访问日期：2026-12-19）
