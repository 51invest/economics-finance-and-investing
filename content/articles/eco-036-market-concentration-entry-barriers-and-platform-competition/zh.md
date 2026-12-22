---
lang: zh-CN
title: 市场集中度、进入壁垒与平台竞争
slug: market-concentration-entry-barriers-and-platform-competition
summary: >-
  市场集中度描述份额如何分布，进入壁垒描述新对手为何难进来，平台竞争则把网络效应、多归属和转换成本放进同一张图。高集中度不自动等于高价格，低集中度也不自动等于竞争充分；关键是市场边界、进入条件和实际行为。
---


> 读完这一篇，你能计算 HHI、解释合并前后的集中度变化，并判断“份额高”与“有市场力量”为什么不是同一件事。

## 定义

**市场集中度**（market concentration）衡量少数企业占多大份额，常用 **HHI**（Herfindahl-Hirschman Index）和 **CR4**（前四大企业合计份额）。**进入壁垒**（barriers to entry）是新企业进入市场时遇到的成本、法律或网络障碍[2]。**市场力量**（market power）是企业把价格持续抬高到竞争水平之上、而不失去太多客户的能力。

平台竞争还要看 **网络效应**（network effects）、**多归属**（multi-homing）和 **转换成本**（switching costs）。用户越多，平台对另一边用户越有价值；商家可以同时上多个平台；用户迁移社交关系、评价和历史数据的成本，会改变进入难度[3]。

## 直觉

假设一个市场有四家企业，份额分别是 40%、30%、20%、10%。HHI 是份额百分比的平方和：`1600 + 900 + 400 + 100 = 3000`。如果四家各占 25%，HHI 是 `4 × 625 = 2500`。份额越不均匀，HHI 越高。

但 HHI 高不等于价格一定高。若市场每年有新进入者、客户可低成本切换、进口产能充足，现有企业仍可能不敢提价。反过来，HHI 不高但企业通过默契协调、价格透明或渠道控制维持高价，也可能有市场力量。HHI 是筛查指标，不是结论[1]。

## 正式表达

HHI 定义为各企业市场份额百分比的平方和：

`HHI = Σ s_i²`，其中 `s_i` 是第 i 家企业的百分比份额，范围 0–10,000。

一次合并后的 HHI 变化为：

`ΔHHI = (s_a + s_b)² − s_a² − s_b² = 2 s_a s_b`

其中 `s_a`、`s_b` 是合并双方的份额。美国司法部与联邦贸易委员会的横向合并指南把 HHI 低于 1,500 视为低集中，1,500–2,500 为中度集中，高于 2,500 为高度集中；这些阈值是筛查起点，不是违法结论[1]。

市场力量常用勒纳指数表示：

`L = (P − MC) / P`

`L` 越大，价格相对边际成本越高。但 `L` 的测量依赖边际成本估计，会计成本、资本成本和风险调整不同会改变结果。

进入条件可以写成：

`进入收益 = 进入后的可维持利润 − 进入沉没成本 − 进入后的竞争损失`

只有当进入者预期收益为正，且有能力克服法律、资本、技术和网络壁垒时，进入才会发生。

## 适用条件

1. **先定义相关市场。** 产品替代、地理范围和客户群不同，HHI 会完全不同；不能用全行业份额代替相关市场[1]。
2. **份额要能反映竞争约束。** 高份额但低利润、产能过剩或进口开放，可能没有相应市场力量。
3. **区分集中度与行为。** HHI 是结构指标；价格协调、排他协议、掠夺性定价需要另找证据。
4. **平台要按多边市场分析。** 只算一边的用户份额，会忽略另一边商家、广告主和开发者；网络效应可能同时提高效率和排斥。
5. **合并阈值不是判决。** 低 HHI 合并通常较少担忧，高 HHI 合并需要进一步审查，但不等于必然违法[1]。

## 例子与计算

假设五家企业份额为 35%、25%、20%、12%、8%（教学假设）：

`HHI = 35² + 25² + 20² + 12² + 8² = 1225 + 625 + 400 + 144 + 64 = 2458`

属于中度集中。若第二、第四家合并，合并后份额 37%，新 HHI 为：

`2458 + 2 × 25 × 12 = 2458 + 600 = 3058`

增加 600 点，进入高度集中区间。若合并后价格没有变化、客户切换成本很低、产能充足，监管仍可能认为竞争约束足够；若合并消除了唯一的价格挑战者，则需要更深入审查。

再考虑平台。一个平台有 60% 的用户份额，但 70% 商家同时入驻两个平台，用户多归属率 40%。这时用户份额高，但商家侧可多归属，平台对商家的提价能力受限；如果平台通过排他协议把多归属降到 15%，同样的用户份额就可能对应更强的市场力量。

以上数字均为教学假设，不是真实市场数据。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-conc-mech-title fig-conc-mech-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-conc-mech-title">集中度到市场力量的传导链与断点</title>
    <desc id="fig-conc-mech-desc">份额分布进入 HHI，再经过市场范围、进入难度和行为证据，才可能形成市场力量。箭头表示分析顺序，不是自动因果。图中数字为教学示意：40%、30%、20%、10% 对应 HHI 3000。</desc>
    <rect x="22" y="48" width="96" height="54" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="152" y="48" width="96" height="54" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <rect x="282" y="48" width="130" height="54" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="70" font-size="11" fill="var(--text)" font-family="inherit">份额分布</text>
    <text x="40" y="88" font-size="10" fill="var(--muted)" font-family="inherit">40/30/20/10%</text>
    <text x="170" y="70" font-size="11" fill="var(--text)" font-family="inherit">HHI</text>
    <text x="170" y="88" font-size="10" fill="var(--muted)" font-family="inherit">3000 点</text>
    <text x="186" y="112" font-size="10" fill="var(--accent)" font-family="inherit" text-anchor="middle">传导机制</text>
    <text x="300" y="70" font-size="11" fill="var(--text)" font-family="inherit">市场力量？</text>
    <text x="300" y="88" font-size="10" fill="var(--muted)" font-family="inherit">要看约束</text>
    <g stroke="var(--accent)" stroke-width="1.8" fill="none">
      <line x1="118" y1="75" x2="152" y2="75"></line>
      <line x1="248" y1="75" x2="282" y2="75"></line>
      <path d="M 264 75 l 8 -8 M 264 75 l 8 8"></path>
    </g>
    <rect x="22" y="134" width="390" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="158" font-size="11" fill="var(--text)" font-family="inherit">断点 1：相关市场定义是否过宽或过窄？</text>
    <rect x="22" y="184" width="390" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="208" font-size="11" fill="var(--text)" font-family="inherit">断点 2：进入、进口、多归属是否形成约束？</text>
    <rect x="22" y="234" width="390" height="38" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="40" y="258" font-size="11" fill="var(--text)" font-family="inherit">断点 3：有没有价格协调、排他或掠夺行为证据？</text>
  </svg>
  <figcaption>图 1：集中度传导到市场力量的机制链：份额分布 → HHI → 市场范围 → 进入难度 → 行为证据。箭头表示分析顺序，不是自动因果；HHI 3000 为教学示意。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-hhi-title fig-hhi-desc" viewBox="0 0 440 280" width="100%">
    <title id="fig-hhi-title">HHI 算例：五家企业份额与合并后变化</title>
    <desc id="fig-hhi-desc">五家企业份额为 35%、25%、20%、12%、8%，HHI 为 2458。第二、第四家合并后份额 37%，HHI 升至 3058，增加 600 点。柱高按份额绘制，数值为教学假设。</desc>
    <line x1="70" y1="210" x2="410" y2="210" stroke="var(--border)" stroke-width="1.5"></line>
    <g fill="var(--accent)" opacity="0.82">
      <rect x="84" y="76" width="42" height="134" rx="3"></rect>
      <rect x="146" y="114" width="42" height="96" rx="3"></rect>
      <rect x="208" y="134" width="42" height="76" rx="3"></rect>
      <rect x="270" y="164" width="42" height="46" rx="3"></rect>
      <rect x="332" y="180" width="42" height="30" rx="3"></rect>
    </g>
    <g fill="var(--text)" font-size="10.5" font-family="inherit" text-anchor="middle">
      <text x="105" y="68">35%</text>
      <text x="167" y="106">25%</text>
      <text x="229" y="126">20%</text>
      <text x="291" y="156">12%</text>
      <text x="353" y="172">8%</text>
      <text x="105" y="228">A</text>
      <text x="167" y="228">B</text>
      <text x="229" y="228">C</text>
      <text x="291" y="228">D</text>
      <text x="353" y="228">E</text>
    </g>
    <text x="20" y="26" font-size="12" font-weight="650" fill="var(--text)" font-family="inherit">HHI = 1225 + 625 + 400 + 144 + 64 = 2458</text>
    <text x="20" y="48" font-size="11" fill="var(--gold)" font-family="inherit">B + D 合并：2458 + 2 × 25 × 12 = 3058（+600）</text>
    <text x="70" y="252" font-size="10" fill="var(--muted)" font-family="inherit">份额（%）；柱高按百分比绘制；教学假设</text>
  </svg>
  <figcaption>图 2：HHI 算例。五家份额 35/25/20/12/8% 对应 HHI 2458；B 与 D 合并后升到 3058，增加 600 点。数值为教学假设，不是真实市场数据。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-conc-compare-title fig-conc-compare-desc" viewBox="0 0 440 300" width="100%">
    <title id="fig-conc-compare-title">高集中度与市场力量的四种对照</title>
    <desc id="fig-conc-compare-desc">四种组合：高 HHI 高价格、 高 HHI 低价格、低 HHI 高价格、低 HHI 低价格。说明集中度只是结构筛查，价格、进入和切换成本才决定实际约束。表内数字为教学示意。</desc>
    <rect x="22" y="44" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="70" font-size="11" fill="var(--text)" font-family="inherit">高 HHI + 高价格：可能有市场力量，需看进入与行为</text>
    <rect x="22" y="96" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="122" font-size="11" fill="var(--text)" font-family="inherit">高 HHI + 低价格：可能产能过剩、进口开放或竞争激烈</text>
    <rect x="22" y="148" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="174" font-size="11" fill="var(--text)" font-family="inherit">低 HHI + 高价格：可能协调、渠道控制或市场定义过窄</text>
    <rect x="22" y="200" width="396" height="42" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="226" font-size="11" fill="var(--text)" font-family="inherit">低 HHI + 低价格：竞争充分，但仍要检查质量与创新</text>
    <text x="22" y="274" font-size="10.5" fill="var(--muted)" font-family="inherit">四个格子是教学示意；HHI 不是价格或福利的直接度量。</text>
  </svg>
  <figcaption>图 3：集中度与市场力量的四种对照。高 HHI 可以对应低价格，低 HHI 也可以对应高价格；表内组合为教学示意（4 种情形）。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-platform-boundary-title fig-platform-boundary-desc" viewBox="0 0 440 310" width="100%">
    <title id="fig-platform-boundary-title">平台竞争分析的适用边界</title>
    <desc id="fig-platform-boundary-desc">平台分析要先问四件事：市场是否多边、用户是否多归属、网络效应是否可绕过、转换成本是否高。若只算一边份额或忽略多归属，HHI 可能高估或低估市场力量。教学示意，不是法律判断。</desc>
    <rect x="20" y="42" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="70" font-size="11" fill="var(--text)" font-family="inherit">1. 市场是单边还是双边/多边？</text>
    <rect x="20" y="98" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="126" font-size="11" fill="var(--text)" font-family="inherit">2. 用户和商家能否多归属？</text>
    <rect x="20" y="154" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="182" font-size="11" fill="var(--text)" font-family="inherit">3. 网络效应能否被兼容或互操作绕过？</text>
    <rect x="20" y="210" width="400" height="46" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="36" y="238" font-size="11" fill="var(--text)" font-family="inherit">4. 转换成本是否锁定用户与数据？</text>
    <text x="20" y="286" font-size="10.5" fill="var(--muted)" font-family="inherit">四项都指向同一结论时，份额才更可能转化为持续市场力量。</text>
  </svg>
  <figcaption>图 4：平台竞争的四项适用边界：多边市场、多归属、网络效应可绕过性、转换成本。教学示意（4 个检查点），不构成法律或投资判断。</figcaption>
</figure>

## 常见误解

**“HHI 超过 2,500 就一定垄断。”** 2,500 是审查筛查线，不是违法结论；还要看市场定义、进入、行为和效率[1]。

**“份额高就是市场力量。”** 高份额可能来自更低价格、更好产品；若利润薄、客户易切换、进口开放，提价能力有限。

**“平台越大，网络效应越强，所以一定反竞争。”** 网络效应可以提高匹配效率，也可以形成进入壁垒；关键看多归属、互操作和排他行为。

**“合并只看合并后 HHI。”** 还要看 HHI 增量、消除的竞争约束、进入难度和效率抵补；单看水平会漏掉“从 2,400 到 2,600”这类关键变化[1]。

### 决策单：市场集中度与 HHI、进入壁垒、平台竞争与网络效应 怎么放进同一张表

这张单子不为《市场集中度、进入壁垒与平台竞争》复述定义，而是把“市场集中度与 HHI”“进入壁垒”“平台竞争与网络效应”摆到同一张桌面上。这是概念文，先把定义和边界钉住，不急着找政策结论。先写一句可检验的问题：在一个可观察的季度到一年内，市场集中度与 HHI的哪一种变化会让平台竞争与网络效应改变？如果问题里没有约束、没有时间窗口，也没有可观察的结果，后面的排序都只是意见。

先钉住市场集中度与 HHI的口径。它是水平值、比率、指数还是名义金额？分母是产出、人口、资产还是交易量，基期是哪一年，和进入壁垒的边界在哪里？““HHI 超过 2,500 就一定垄断。””这类说法通常不是事实错误，而是把两个口径压进同一个词；先把分母写出来，再谈高低。

接着写进入壁垒与平台竞争与网络效应的关系。先发生的是一组决策，再经过价格、数量或制度中介，最后才落到本文关心的结果。每一步都要写清“谁在什么约束下改了什么、隔多久能看到”，不能只画一条没有节点的箭头。

ECO-036｜然后把正文算例放回同一张表：先抄下原始数值、单位和基期，按同一口径复算一次，再改一个参数看结果是否翻转。若算出来的方向和正文相反，先检查分母和时点，不要急着改结论；若换一组参数就翻转，把翻转点记在边界栏。

ECO-036｜最后写反证。若市场集中度与 HHI上升而平台竞争与网络效应没有按预期变化，可能是进入壁垒被制度、时滞或测量误差挡住了；若算例里的关键数值越过临界点，原来的排序就应降级为情景判断。

ECO-036｜再把制度放回来。市场集中度与 HHI不是自然常数，它的统计口径、覆盖范围和执行规则都随制度变；同样的数字在不同规则下会对应不同激励。跨市场比较前，先确认分子、分母和规则是不是同一套，否则只能并列展示，不能排高低。

ECO-036｜如果只能保留一行，就保留平台竞争与网络效应的阈值：写出一个可观察的数值或日期，说明什么结果会让你改写判断。其余解释可以压缩，这一行不能省；它决定了这张单子是决策工具，还是事后总结。

ECO-036｜这张单子不是一次性作业。每读到一个新数字，就回到“市场集中度与 HHI”或“平台竞争与网络效应”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

ECO-036｜存档时把《市场集中度、进入壁垒与平台竞争》的“市场集中度与 HHI”与“平台竞争与网络效应”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

ECO-036｜来源怎么用：完整出处见文末来源。这条来自U.S. Department of Justice; Federal Trade Commission，只能支撑对应的定义或口径，不能替代正文算例。引用时把作者、标题、年份和访问日期写全，别把背景来源当成证据。

## 边界算例：高份额平台为什么仍可能受竞争约束

五家企业份额 35%、25%、20%、12%、8%，HHI=2,458；第二、第四合并后份额 37%，HHI=2,458+2×25×12=3,058，增加 600 点。若平台用户份额 60%，但 70% 商家同时入驻两个平台，商家侧多归属让平台对商家的提价能力受限；若排他协议把多归属降到 15%，同样的用户份额可能对应更强市场力量。反过来，若合并后价格下降 3%、客户切换成本很低、产能充足，HHI 上升也未必证明竞争受损。

反转条件是“份额与行为脱钩”：份额高但用户可以低成本多归属，或新进入者能在一年内达到 10% 份额，集中度指标就不能单独决定结论。边界在于，HHI 描述份额分布，进入壁垒描述新对手能否进来，平台竞争还要看多归属、转换成本和排他安排；三者不能互相代替。

以上数字均为教学假设，不是市场数据。

## 关联

- 与 **ECO-009 竞争与垄断** 的关系：那一篇讲四种市场结构和定价行为，这一篇把集中度、进入壁垒和平台因素拆开。
- 与 **MKT-005 市场微观结构** 的关系：市场份额不等于流动性或交易成本，订单簿结构会改变实际竞争。
- 与 **RES-013 回归与计量** 的关系：估计 HHI 对价格的影响，需要处理市场定义、内生进入和同时性。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 四家企业份额为 40%、30%、20%、10%，计算 HHI。若后两家合并，计算新 HHI 和 ΔHHI。
2. 一个市场 HHI 为 2,800，但进口占消费 35%、客户平均切换成本为 0。说明为什么不能直接推断高价格。
3. 平台用户份额 55%，商家多归属率 80%；若平台签排他协议把多归属降到 20%，分析市场力量可能如何变化。
4. 用 100 字说明“市场集中度、进入壁垒与平台竞争”里的核心指标，必须写出分母和单位。
5. 把“市场集中度与 HHI”与“进入壁垒”各写成一个可观察变量，并指出二者的时间差。
6. 给“平台竞争与网络效应”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《市场集中度、进入壁垒与平台竞争》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《市场集中度、进入壁垒与平台竞争》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《市场集中度、进入壁垒与平台竞争》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“市场集中度与 HHI”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“市场集中度与 HHI”的常见误读，用一个反例或数量级估算说明它为什么不成立。
12. **来源复核（高阶）。** 在《市场集中度、进入壁垒与平台竞争》中，核心来源[1]《Horizontal Merger Guidelines, Appendix A: Herfindahl-Hirschman Index》（U.S. Department of Justice; Federal Tra…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 ECO-009 竞争与垄断 的关系：那一篇讲四种市场结构和定价行为，这一篇把集中度、进入壁垒和平台因素拆开。请结合《市场集中度、进入壁垒与平台竞争》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 U.S. Department of Justice; Federal Trade Commission 的《Horizontal Merger Guidelines, Appendix A: Herfindahl-Hirschman Index》（https://www.justice.gov/atr/horizontal-merger-guidelines-08192010，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 ECO-009 竞争与垄断 的关系：那一篇讲四种市场结构和定价行为，这一篇把集中度、进入壁垒和平台因素拆开。结合本文的核心内容：市场集中度（market concentration）衡量少数企业占多大份额，常用 HHI（Herfindahl-Hirschman Index）和 CR4（前四大企业合计份额）。 作答时还应写出边界或反例：先定义相关市场。 产品替代、地理范围和客户群不同，HHI 会完全不同；不能用全行业份额代替相关市场[1]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-036-01"></div>

<div data-photo="PH-ECO-036-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Department of Justice; Federal Trade Commission | 用于核对 HHI 公式、合并前后 HHI 变化，以及 1,500/2,500 的筛查区间；正文明确这些阈值不是违法结论。 |
| [2] OpenStax | 用于核对进入壁垒的主要类型，包括法律、资源、技术、规模与网络障碍；不把高份额直接写成垄断。 |
| [3] Federal Trade Commission | 用于核对数字平台竞争中的网络效应、多归属、转换成本、排他与收购新生竞争对手的分析框架；不把平台规模本身写成违法。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Air transport, passengers carried”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“B-READY: Business Entry: Overall Score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“B-READY: Business Entry Pillar 1: Quality of Regulations for Business Entry”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“B-READY: Business Entry Pillar 3: Operational Efficiency of Business Entry”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Official Moderate Poverty Rate- Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Employees-Top 60 Percent (%), Male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Department of Justice and Federal Trade Commission, *Horizontal Merger Guidelines*, Appendix A: Herfindahl-Hirschman Index. https://www.justice.gov/atr/horizontal-merger-guidelines-08192010
2. OpenStax, *Principles of Economics 3e*, 9.1 How Monopolies Form: Barriers to Entry. https://openstax.org/books/principles-economics-3e/pages/9-1-how-monopolies-form-barriers-to-entry
3. Federal Trade Commission, *Competition in Digital Technology Markets: Examining Acquisitions of Nascent or Potential Competitors by Digital Platforms*. https://search.ftc.gov/system/files/documents/public_statements/1545208/p180101_testimony_-_acquisitions_of_nascent_or_potential_competitors_by_digital_platforms.pdf
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Air transport, passengers carried — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IS.AIR.PSGR>（访问日期：2026-12-19）
8. World Bank. *B-READY: Business Entry: Overall Score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.OS>（访问日期：2026-12-19）
9. World Bank. *B-READY: Business Entry Pillar 1: Quality of Regulations for Business Entry — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.P1>（访问日期：2026-12-19）
10. World Bank. *B-READY: Business Entry Pillar 3: Operational Efficiency of Business Entry — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.P3>（访问日期：2026-12-19）
11. World Bank. *Official Moderate Poverty Rate- Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.HCount.Ofcl>（访问日期：2026-12-19）
12. World Bank. *Employees-Top 60 Percent (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.Employee.T60>（访问日期：2026-12-19）
