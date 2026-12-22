---
lang: zh-CN
title: 规模经济、范围经济与产能利用率
slug: scale-scope-and-capacity-utilization
summary: >-
  规模经济来自固定成本被更大产量摊薄和专业化，范围经济来自多条产品线共享能力，产能利用率则衡量实际产出离可持续最大产出有多远。三者都能降低成本，但都有边界：协调成本、需求不足和质量折损会把“更大”变成“更贵”。
---


> 读完这一篇，你能用单位成本表判断扩产是否划算，区分规模经济与范围经济，并解释为什么“产能利用率 100%”不一定是好事。

## 定义

**规模经济**（economies of scale）指产量扩大后单位成本下降；**规模不经济**（diseconomies of scale）指产量继续扩大后单位成本反而上升[1]。**范围经济**（economies of scope）指同时生产多种产品或服务比分别生产更便宜。**产能利用率**（capacity utilization）是实际产出除以可持续最大产出，美联储把它定义为产出指数除以产能指数[2]。

这三个概念经常被混用：规模经济看单一产品“做多少”，范围经济看多产品“一起做”，产能利用率看现有能力“用了多少”。

## 直觉

一座工厂每月固定成本 12 万元，不管开工多少都要付；每多生产一件的变量成本是 6 元。开工 6,000 件时，每件要摊 20 元固定成本，单位成本 26 元；开工 10,000 件时，每件只摊 12 元，单位成本 18 元。固定成本被更大产量摊薄，这是规模经济最直观的来源。

但“更大”不会一直便宜。订单超过可持续产能后，企业要加班、外包、加急运输，变量成本上升；管理层级变多，协调和沟通成本也会上升。此时单位成本可能掉头向上。

## 正式表达

设固定成本为 `FC`，产量为 `Q`，单位变量成本为 `v`，平均总成本为：

`AC(Q) = FC/Q + v`

其中固定成本、可变成本和平均总成本的关系沿用短期成本定义[3]。在只有固定成本被摊薄的简单情形里，`AC` 随 `Q` 下降。更一般地，用规模弹性衡量成本对产量的反应：

`E_scale = (ΔAC/AC) / (ΔQ/Q)`

`E_scale < 0` 表示规模经济，接近 0 表示规模报酬不变，大于 0 表示规模不经济。

范围经济用成本比较定义：

`S = [C(Q1,0) + C(0,Q2) − C(Q1,Q2)] / [C(Q1,0) + C(0,Q2)]`

`S > 0` 表示一起生产更便宜；`S < 0` 表示范围不经济。产能利用率写作：

`u = Q / Q_cap`

其中 `Q_cap` 是可持续最大产出，不是理论峰值。美联储强调产能是“现实工作安排、正常停机并假定投入可得”下的可持续最大产出[2]，不是把机器开到冒烟的极限。

## 适用条件

1. **看长期平均成本。** 规模经济要求所有投入都能调整；短期厂房固定，只能谈短期成本曲线。
2. **固定成本确实不随产量变化。** 如果扩产要新建厂房、增加维护或加班，这部分就不是可摊薄的固定成本。
3. **变量成本不因质量折损而隐性上升。** 赶工时次品率、返工和客户流失要计入成本。
4. **需求能吸收更大产量。** 单位成本下降不等于利润上升；卖不出去的库存会占用资金。
5. **产能按可持续最大产出计量。** 用理论峰值当分母，会低估利用率、误判扩产空间[2]。

## 例子与计算

假设某工厂月产能 10,000 件，固定成本 120,000 元，单位变量成本 6 元。不同利用率下的单位成本如下（教学假设，单位为元/件）：

| 利用率 | 产量（件/月） | 固定成本（元） | 可变成本（元） | 总成本（元） | 单位成本（元/件） |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 60% | 6,000 | 120,000 | 36,000 | 156,000 | 26.00 |
| 80% | 8,000 | 120,000 | 48,000 | 168,000 | 21.00 |
| 100% | 10,000 | 120,000 | 60,000 | 180,000 | 18.00 |

从 60% 提到 80%，单位成本下降 5 元；从 80% 提到 100%，再下降 3 元。摊薄效应在低利用率时最强，越接近满产，边际改善越小。

再看范围经济。两条产品线各自建仓库，每条固定成本 80,000 元，合计 160,000 元；共用一个仓库固定成本 130,000 元，节省 30,000 元，范围经济为 `30,000/160,000 = 18.75%`。如果共用后协调、排程和跨产品管理额外增加 40,000 元，净成本变为 170,000 元，反而多 10,000 元，这就是范围不经济。

以上均为教学假设，不是真实企业数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-lrac-title fig-lrac-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-lrac-title">长期平均成本的规模经济与规模不经济</title>
    <desc id="fig-lrac-desc">横轴为月产量（千件），纵轴为单位成本（元/件）。产量从 10 千件增加到 60 千件时，平均成本从 32 元降到 18 元；超过 70 千件后，协调和加班使平均成本回升到 28 元。曲线为教学示意，不是真实企业数据。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="58" y1="232" x2="410" y2="232"></line>
      <line x1="58" y1="232" x2="58" y2="42"></line>
    </g>
    <path d="M 78 92 C 130 66, 190 48, 250 54 C 300 60, 330 92, 370 135" fill="none" stroke="var(--accent)" stroke-width="2.6"></path>
    <circle cx="250" cy="54" r="4" fill="var(--gold)"></circle>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="46" y="236">0</text>
      <text x="110" y="248">20</text>
      <text x="190" y="248">40</text>
      <text x="270" y="248">60</text>
      <text x="350" y="248">80</text>
      <text x="360" y="268">产量（千件/月）</text>
      <text x="12" y="48">元/件</text>
      <text x="72" y="70" fill="var(--accent)">规模经济</text>
      <text x="300" y="74" fill="var(--accent)">规模不经济</text>
      <text x="250" y="40" text-anchor="middle" fill="var(--gold)">最低 18 元</text>
      <text x="82" y="92" font-size="10">32 元</text>
      <text x="330" y="126" font-size="10">28 元</text>
    </g>
  </svg>
  <figcaption>图 1：规模经济的机制是固定成本摊薄与专业化，规模不经济来自协调、加班和质量折损。曲线为教学示意，横轴单位为千件/月，纵轴单位为元/件。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-util-title fig-util-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-util-title">产能利用率与单位成本算例</title>
    <desc id="fig-util-desc">固定成本 120,000 元、单位变量成本 6 元的教学算例。利用率 60%、80%、100% 对应产量 6,000、8,000、10,000 件，单位成本分别为 26、21、18 元/件。数值来自正文表格。</desc>
    <line x1="72" y1="220" x2="400" y2="220" stroke="var(--border)" stroke-width="1.5"></line>
    <g fill="var(--accent)" opacity="0.82">
      <rect x="96" y="90" width="58" height="130" rx="4"></rect>
      <rect x="186" y="115" width="58" height="105" rx="4"></rect>
      <rect x="276" y="130" width="58" height="90" rx="4"></rect>
    </g>
    <g fill="var(--text)" font-size="11" font-family="inherit" text-anchor="middle">
      <text x="125" y="82">26.0 元</text>
      <text x="215" y="107">21.0 元</text>
      <text x="305" y="122">18.0 元</text>
      <text x="125" y="238">60%</text>
      <text x="215" y="238">80%</text>
      <text x="305" y="238">100%</text>
      <text x="125" y="256">6,000 件</text>
      <text x="215" y="256">8,000 件</text>
      <text x="305" y="256">10,000 件</text>
    </g>
    <text x="20" y="26" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">固定成本 120,000 元，单位变量成本 6 元</text>
    <text x="350" y="238" fill="var(--muted)" font-size="10" font-family="inherit">利用率</text>
    <text x="14" y="64" fill="var(--muted)" font-size="10" font-family="inherit">元/件</text>
  </svg>
  <figcaption>图 2：算例显示利用率从 60% 提到 100%，单位成本由 26 元降到 18 元/件；摊薄效应随利用率上升而减弱。教学假设，不是真实企业数据。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-scope-title fig-scope-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-scope-title">范围经济与范围不经济的对照</title>
    <desc id="fig-scope-desc">两条产品线分别建仓库的固定成本合计 160,000 元；共用仓库固定成本 130,000 元，节省 30,000 元。若共用带来 40,000 元协调成本，净成本变为 170,000 元，反而多 10,000 元。数值为教学假设。</desc>
    <rect x="24" y="52" width="180" height="148" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="236" y="52" width="180" height="148" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="76" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">分开做：160,000 元</text>
    <text x="254" y="76" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">一起做：130,000 元</text>
    <text x="42" y="104" font-size="11" fill="var(--muted)" font-family="inherit">仓库 A：80,000 元</text>
    <text x="42" y="128" font-size="11" fill="var(--muted)" font-family="inherit">仓库 B：80,000 元</text>
    <text x="254" y="104" font-size="11" fill="var(--muted)" font-family="inherit">共用仓库：130,000 元</text>
    <text x="254" y="128" font-size="11" fill="var(--gold)" font-family="inherit">表面节省：30,000 元</text>
    <text x="254" y="158" font-size="11" fill="var(--accent)" font-family="inherit">加 40,000 元协调成本</text>
    <text x="254" y="182" font-size="11" fill="var(--accent)" font-family="inherit">净成本：170,000 元</text>
    <line x1="204" y1="126" x2="236" y2="126" stroke="var(--border)" stroke-width="1.5"></line>
    <text x="24" y="232" font-size="11" fill="var(--muted)" font-family="inherit">判断标准：S =（分开成本 − 一起成本）/ 分开成本</text>
    <text x="24" y="254" font-size="11" fill="var(--muted)" font-family="inherit">S &gt; 0 为范围经济；S &lt; 0 为范围不经济。教学假设。</text>
  </svg>
  <figcaption>图 3：范围经济的对照算例。共用能力节省 30,000 元，但协调成本 40,000 元会把 18.75% 的表面节省变成 6.25% 的净不经济；数值为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-scale-boundary-title fig-scale-boundary-desc" viewBox="0 0 440 300" width="100%">
    <title id="fig-scale-boundary-title">扩产是否降低单位成本的适用边界</title>
    <desc id="fig-scale-boundary-desc">四个条件依次检查：需求能否吸收新增产量、固定成本是否可摊薄、变量成本是否因加班上升、协调成本是否超过节省。任一条件不满足，扩产就可能不降低成本。教学示意，不是决策模板。</desc>
    <rect x="24" y="42" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="72" font-size="12" fill="var(--text)" font-family="inherit">1. 需求能吸收新增产量吗？</text>
    <text x="350" y="72" font-size="11" fill="var(--accent)" font-family="inherit">否 → 库存</text>
    <rect x="24" y="102" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="132" font-size="12" fill="var(--text)" font-family="inherit">2. 固定成本真能被摊薄吗？</text>
    <text x="350" y="132" font-size="11" fill="var(--accent)" font-family="inherit">否 → 不变</text>
    <rect x="24" y="162" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="192" font-size="12" fill="var(--text)" font-family="inherit">3. 变量成本会因加班上升吗？</text>
    <text x="350" y="192" font-size="11" fill="var(--accent)" font-family="inherit">是 → 变贵</text>
    <rect x="24" y="222" width="392" height="48" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="42" y="252" font-size="12" fill="var(--text)" font-family="inherit">4. 协调成本小于节省吗？</text>
    <text x="350" y="252" font-size="11" fill="var(--accent)" font-family="inherit">否 → 不经济</text>
    <g stroke="var(--border)" stroke-width="1.2">
      <line x1="220" y1="90" x2="220" y2="102"></line>
      <line x1="220" y1="150" x2="220" y2="162"></line>
      <line x1="220" y1="210" x2="220" y2="222"></line>
    </g>
  </svg>
  <figcaption>图 4：扩产的适用边界。需求、固定成本、变量成本和协调成本四个条件都要通过；这是教学示意（4 个检查点），不是企业决策模板。</figcaption>
</figure>

## 常见误解

**“产量越大，单位成本一定越低。”** 只在规模经济区间成立。超过可持续产能后，加班、外包、次品和管理层级会把成本推高。

**“产能利用率越高越好。”** 利用率接近 100% 时，设备没有检修余量，交付弹性下降；高于可持续最大产出还会牺牲质量和安全[2]。

**“范围经济就是垂直整合。”** 范围经济看多产品共享能力是否省钱；垂直整合看产业链上下游是否内部化。两者可能重叠，但不是同一个判断。

**“固定成本一定可以摊薄。”** 如果扩产需要新建产能、增加维护或改变组织，新增支出就是新的固定成本，不能按旧分母摊。

## 深化：利用率、经营杠杆与“满产陷阱”

产能利用率高不一定是好事，至少要分三种情形。**第一种是需求真实、价格覆盖边际成本**：满产带来摊薄和交付信誉，扩产值得评估。**第二种是需求靠折扣或赊销撑起**：满产只是把固定成本摊薄到亏损订单上，现金流可能更差。**第三种是设备没有维护窗口**：100% 利用率意味着没有停机检修、没有切换产品的时间，故障和次品率上升，长期成本更高。

**经营杠杆**把利用率与利润波动连起来。固定成本占比越高，利用率每下降 10%，单位成本上升越快，利润跌幅越大。月产能 10,000 件、固定成本 12 万元的企业，从 100% 降到 80%，单位成本从 18 元升到 21 元；若售价 24 元，单位利润从 6 元降到 3 元，利润减半。若固定成本只有 6 万元，单位成本从 12 元升到 15 元，单位利润从 12 元降到 9 元，跌幅小得多。

**规模经济与范围经济也会互相抵消。** 共用仓库降低固定成本，但跨产品排程、质量控制和协调会增加变量成本；共用销售团队扩大覆盖，但可能稀释专业度。判断时要比较“合并后的总成本”与“分别经营的总成本”，而不是只看某一项固定成本节省。

**需求约束是规模经济的边界。** 单位成本下降只说明供给端更便宜；如果市场只能吸收 8,000 件，扩到 10,000 件会形成库存和降价压力。规模经济要求产量能被需求吸收，否则只是把成本转移到库存和应收账款。

**政策含义**：产能利用率是周期指标，不是越高越好的目标；合理的维护余量、产品切换能力和供应链缓冲，都是“可持续产能”的一部分[2][3]。

### 决策单：规模经济与范围经济、产能利用率、扩产的成本边界 怎么放进同一张表

这张单子不为《规模经济、范围经济与产能利用率》复述定义，而是把“规模经济与范围经济”“产能利用率”“扩产的成本边界”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，规模经济与范围经济的哪一种变化会让扩产的成本边界改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住规模经济与范围经济的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和产能利用率的边界在哪里？““产量越大，单位成本一定越低。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写产能利用率与扩产的成本边界的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-035｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-035｜最后写反证。若规模经济与范围经济上升而扩产的成本边界没有按预期变化，可能是产能利用率被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-035｜再把制度放回来。规模经济与范围经济不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-035｜如果只能保留一行，就保留扩产的成本边界的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-035｜这张单子不是一次性作业。每读到一个新数字，就回到“规模经济与范围经济”或“扩产的成本边界”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-035｜存档时把《规模经济、范围经济与产能利用率》的“规模经济与范围经济”与“扩产的成本边界”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-035｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 关联

- 与 **ECO-008 生产与成本** 的关系：那一篇讲短期边际成本与停产点，这一篇讲长期平均成本形状和多产品共享。
- 与 **ECO-009 竞争与垄断** 的关系：规模经济可能形成自然垄断或进入壁垒，但“成本低”不等于“有市场力量”。
- 与 **ECO-017 增长与生产率** 的关系：规模经济是企业层面的成本现象，生产率的持续上升还要靠技术、组织和配置效率。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 固定成本 90,000 元，单位变量成本 8 元，月产能 6,000 件。分别计算利用率 50%、75%、100% 时的单位成本。
2. 两条产品线各自固定成本 50,000 元，共用后 80,000 元，协调成本 15,000 元。计算范围经济 `S`，并判断是否应该共用。
3. 一家工厂把利用率从 85% 提到 95%，单位成本只降 0.8 元，但次品率从 1% 升到 3%。说明为什么“单位成本”可能低估真实代价。
4. 固定成本 120,000 元、单位变量成本 6 元、售价 24 元，利用率从 100% 降到 80%，单位利润如何变化？
5. 为什么 100% 产能利用率可能是“满产陷阱”？写出三个条件。
6. 用 100 字说明“规模经济、范围经济与产能利用率”里的核心指标，必须写出分母和单位。
7. 把“规模经济与范围经济”与“产能利用率”各写成一个可观察变量，并指出二者的时间差。
8. 给“扩产的成本边界”找一个规则变化，说明它如何改变样本覆盖。
9. 结合《规模经济、范围经济与产能利用率》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
10. 结合《规模经济、范围经济与产能利用率》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
11. 结合《规模经济、范围经济与产能利用率》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
12. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《规模经济、范围经济与产能利用率》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
13. **来源对比。** 比较来源[1]《Principles of Economics 3e, 7.5 Long-Run Costs and Economies of Scale》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
14. **来源复核（高阶）。** 在《规模经济、范围经济与产能利用率》中，核心来源[1]《Principles of Economics 3e, 7.5 Long-Run Costs and Economies of Scale》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-008 生产与成本 的关系：那一篇讲短期边际成本与停产点，这一篇讲长期平均成本形状和多产品共享。请结合《规模经济、范围经济与产能利用率》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 7.5 Long-Run Costs and Economies of Scale》（https://openstax.org/books/principles-economics-3e/pages/7-5-costs-in-the-long-run，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：与 ECO-008 生产与成本 的关系：那一篇讲短期边际成本与停产点，这一篇讲长期平均成本形状和多产品共享。结合本文的核心内容：规模经济（economies of scale）指产量扩大后单位成本下降；规模不经济（diseconomies of scale）指产量继续扩大后单位成本反而上升[1]。 作答时还应写出边界或反例：看长期平均成本。 规模经济要求所有投入都能调整；短期厂房固定，只能谈短期成本曲线。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-035-01"></div>

<div data-photo="PH-ECO-035-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对规模经济、规模不经济、长期平均成本与最低有效规模的定义；正文中的企业数字为教学示例，不标为真实数据。 |
| [2] Board of Governors of the Federal Reserve System | 用于核对产能利用率等于产出指数除以产能指数，以及产能是现实工作安排和正常停机下的可持续最大产出；不把理论峰值当作产能。 |
| [3] OpenStax | 用于核对固定成本、可变成本、平均总成本与边际成本的定义；本文只用这些定义构造单位成本算例。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Disaster risk reduction progress score (1-5 scale; 5=best)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“WBL: Enforcement Perceptions Index (scale 0-100)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“WBL: Legal Framework Index (scale 0-100)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“WBL: Supportive Framework Index (scale 0-100)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Merchandise imports from low- and middle-income economies outside region (% of total merchandise imports)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. OpenStax, *Principles of Economics 3e*, 7.5 Long-Run Costs and Economies of Scale. https://openstax.org/books/principles-economics-3e/pages/7-5-costs-in-the-long-run
2. Board of Governors of the Federal Reserve System, *Industrial Production and Capacity Utilization*, G.17 Capacity and Capacity Utilization. https://www.federalreserve.gov/releases/g17/capnotes.htm
3. OpenStax, *Principles of Economics 3e*, 7.3 Costs in the Short Run. https://openstax.org/books/principles-economics-3e/pages/7-3-costs-in-the-short-run
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Disaster risk reduction progress score (1-5 scale; 5=best) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EN.CLC.DRSK.XQ>（访问日期：2026-12-19）
8. World Bank. *WBL: Enforcement Perceptions Index (scale 0-100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GD_WBL_OVL_ENF>（访问日期：2026-12-19）
9. World Bank. *WBL: Legal Framework Index (scale 0-100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GD_WBL_OVL_LAW>（访问日期：2026-12-19）
10. World Bank. *WBL: Supportive Framework Index (scale 0-100) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/GD_WBL_OVL_SFR>（访问日期：2026-12-19）
11. World Bank. *Merchandise imports from low- and middle-income economies outside region (% of total merchandise imports) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/TM.VAL.MRCH.OR.ZS>（访问日期：2026-12-19）
