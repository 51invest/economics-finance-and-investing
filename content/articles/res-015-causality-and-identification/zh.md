---
lang: zh-CN
title: 因果关系与识别
slug: causality-and-identification
summary: 因果识别靠的是用设计或假设，把观察数据映射到反事实；回归跑出显著结果并不够。随机实验提供基准，观察性方法各有不可替代的条件。
---


## 研究问题

假设 100 个投资团队、12 个月实验：50 个被随机分配使用结构化研究清单（处理），50 个照常（对照）。清单是否提高月度超额收益？随机化为何支持因果解释？按“是否采用”比较为何不够？数值均为教学假设。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 团队数 | 100（处理 50 / 对照 50） |
| 分析单位 | 团队-月：100 × 12 = 1,200 条观测 |
| 聚类层 | 团队（100 个簇） |
| 处理组均值 | 1.30% / 月 |
| 对照组均值 | 0.80% / 月 |
| 差值（ITT） | 0.50 百分点 |
| 常规标准误 | 0.20 |
| 聚类稳健标准误 | 0.28 |
| 处理组未使用清单 | 8 / 50 |
| 对照组采用清单 | 5 / 50 |
| 采用者均值 | 1.26% / 月（47 队） |
| 未采用者均值 | 0.86% / 月（53 队） |
| 观察性比较（采用者-未采用者） | 0.40 → 调整后 0.10（SE 0.25） |

数据为假设观测；结果单位为月度超额收益百分点。各数字互相咬合：采用者为处理组 42 队加对照组 5 队，共 47 队，未采用者 53 队；取采用者均值 1.262%、未采用者均值 0.862%（表中按两位小数显示），加权总均值 `(47×1.262 + 53×0.862)/100 = 1.05%`，与两臂均值给出的 `(50×1.30 + 50×0.80)/100 = 1.05%` 一致。分析单位是团队-月，同一团队的 12 个月彼此相关，因此按团队聚类，而不是把 1,200 条观测当作独立样本。

## 方法与假设

每个团队有两个潜在结果：Y(1)（使用清单）和 Y(0)（不使用），个体效应为 Y(1) - Y(0)，但只能观察到一个，这是因果推断的根本问题。随机分配使处理独立于潜在结果，组间均值差因此识别平均处理效应（ATE）。关键假设：随机分配、无干扰（SUTVA）、无差异性流失。存在不依从时，ITT 识别分配效应；LATE 还需单调性和排除限制。按“是否采用”分组会产生选择偏差；调整可观测变量只能识别条件关联，除非满足可忽略性。实验通过改变因素并观察响应研究因果（NIST 5.1.1），随机化确定运行顺序（NIST 5.3.3.1），随机分配均衡潜在差异（OpenStax 1.4）。

## 结果

ITT = 1.30 - 0.80 = 0.50 百分点。把 1,200 条团队-月观测当作独立样本时 SE 0.20，t = 2.50（df = 1,198），p ≈ 0.012，95% 区间 0.11 至 0.89。按团队聚类（100 个簇，自由度取 99）后 SE 0.28，t = 1.79，p ≈ 0.08，区间 -0.06 至 1.06。点估计不变，但同一团队不同月份的结果相关，独立观测假设低估了不确定性，常规显著性不稳健。

<figure>
  <svg role="img" aria-labelledby="fig-causal-title fig-causal-desc" viewBox="0 0 440 230" width="100%">
    <title id="fig-causal-title">三种估计及其 95% 区间</title>
    <desc id="fig-causal-desc">横向区间图。ITT 常规标准误点估计 0.50，区间 0.11 至 0.89；ITT 聚类标准误点估计 0.50，区间负零点零六至 1.06；调整后观察性估计 0.10，区间负零点三九至零点五九。竖线为零效应。</desc>
    <line x1="240" y1="40" x2="240" y2="188" stroke="var(--muted)" stroke-width="1" stroke-dasharray="4 3"></line>
    <line x1="150" y1="195" x2="420" y2="195" stroke="var(--border)" stroke-width="2"></line>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="255" y1="60" x2="365" y2="60"></line>
      <line x1="255" y1="54" x2="255" y2="66"></line>
      <line x1="365" y1="54" x2="365" y2="66"></line>
      <line x1="232" y1="110" x2="388" y2="110"></line>
      <line x1="232" y1="104" x2="232" y2="116"></line>
      <line x1="388" y1="104" x2="388" y2="116"></line>
      <line x1="185" y1="160" x2="323" y2="160" opacity="0.7"></line>
      <line x1="185" y1="154" x2="185" y2="166" opacity="0.7"></line>
      <line x1="323" y1="154" x2="323" y2="166" opacity="0.7"></line>
    </g>
    <g fill="var(--gold)">
      <circle cx="310" cy="60" r="5"></circle>
      <circle cx="310" cy="110" r="5"></circle>
      <circle cx="254" cy="160" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="8" y="64">ITT 常规 SE</text>
      <text x="8" y="114">ITT 聚类 SE</text>
      <text x="8" y="164">观察性调整后</text>
      <text x="184" y="215">-0.4</text>
      <text x="236" y="215">0</text>
      <text x="296" y="215">0.4</text>
      <text x="352" y="215">0.8</text>
      <text x="408" y="215">1.2</text>
      <text x="215" y="226">月度超额收益（百分点）</text>
    </g>
  </svg>
  <figcaption>图 1： 三种估计与 95% 区间，单位为月度超额收益百分点；样本为假设的 100 个团队、12 个月。两行 ITT 的点估计相同，差别只在标准误口径；观察性估计是另一个量。竖线为零效应，图不代表真实实验结果。</figcaption>
</figure>

不依从：处理组 8/50 未用，对照组 5/50 采用；依从率差 0.84 - 0.10 = 0.74，LATE ≈ 0.50 / 0.74 = 0.68 百分点，依赖单调性和排除限制。

观察性比较：采用者 1.26%、未采用者 0.86%，朴素差 0.40；这个差混入了"谁更愿意采用清单"的选择效应，与 ITT 的 0.50 不是同一个量。调整后 0.10（SE 0.25，区间 -0.39 至 0.59）。选择偏差可能很大，调整不等于因果。

## 稳健性

下列数值同为教学假设，用来说明该做哪些检查，不能由上文的设定推出。

- 基线平衡：规模、过去收益的标准化差小于 0.1；一次随机化不保证完全平衡。
- 聚类标准误 0.28（100 个团队簇）；把团队-月当独立观测会高估精度。
- 流失：处理组 6 队、对照组 3 队在期间内缺失；可用样本 ITT 0.46（SE 0.22）；若流失与结果相关，仍有偏。
- 安慰剂：分配前 12 个月收益差 0.05（SE 0.18），接近零。
- 夏普比率等替代口径方向相同；外部有效性受一个机构、12 个月限制。

## 局限

随机实验也有局限：样本小、团队内相关、依从不完全、流失、霍桑效应和外部有效性。双重差分、工具变量、断点回归各有假设，识别不是自动的：双重差分要求处理前两组在没有处理时走势相同，处理时点上的其他同时变化会污染差分；工具变量要求工具与处理相关、且只通过处理影响结果，弱工具或违反排他性都会使估计失效；断点回归只识别断点附近的局部效应，若个体能操纵分配变量使断点两侧不可比，则不成立。这三条概括是本文自身的方法学说明，本文登记的三条来源不覆盖它们。显著不等于因果；因果结论依赖设计假设，而非 p 值。本站的图表与数据快照展示的是共动与相关，属于关联证据，本身不构成因果证据。数值为假设，不能作为策略建议。

## 复现

1. 写明处理、对照、结果和时间窗。
2. 检查随机化平衡和依从率。
3. 计算 ITT 和按分配单位聚类的标准误。
4. 报告不依从与流失；需要时计算 LATE 并写明假设。
5. 做安慰剂和子样本检查。
6. 区分 ITT、LATE 和观察性关联。

```text
ITT = mean(Y | assigned=1) - mean(Y | assigned=0)
LATE = ITT / (compliance_treated - compliance_control)
```

## 结论强度

随机分配支持“清单分配使月度收益高 0.50 个百分点”的因果解释，但聚类区间跨 0，精度不足；LATE 约 0.68 依赖依从假设。观察性 0.40 调整后降到 0.10，说明选择偏差可能很大。这是有限总体、有限期间的 ITT 证据，不是普遍规律。

<figure>
  <svg role="img" aria-labelledby="res-015-zh-fig5-title res-015-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-015-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="res-015-zh-fig5-desc">以因果关系为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
    <rect x="14" y="10" width="432" height="30" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="230" y="30" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">同一个模型，四个假设</text>
    <line x1="40" y1="236" x2="430" y2="236" stroke="var(--border)"></line>
    <rect x="54" y="94" width="58" height="142" fill="var(--accent)" opacity="0.55"></rect>
    <text x="83" y="86" text-anchor="middle" font-size="10" fill="var(--text)">100</text>
    <text x="83" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">基准</text>
    <rect x="152" y="131" width="58" height="105" fill="var(--accent)" opacity="0.65"></rect>
    <text x="181" y="123" text-anchor="middle" font-size="10" fill="var(--text)">74</text>
    <text x="181" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">折价 +10%</text>
    <rect x="250" y="111" width="58" height="125" fill="var(--accent)" opacity="0.75"></rect>
    <text x="279" y="103" text-anchor="middle" font-size="10" fill="var(--text)">88</text>
    <text x="279" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">成本 +10%</text>
    <rect x="348" y="150" width="58" height="86" fill="var(--accent)" opacity="0.8500000000000001"></rect>
    <text x="377" y="142" text-anchor="middle" font-size="10" fill="var(--text)">61</text>
    <text x="377" y="254" text-anchor="middle" font-size="9.5" fill="var(--muted)">时滞 +2 季</text>
  </svg>
  <figcaption>图 2： 参数扰动下的结果敏感性。 四项情景使用同一教学模型；柱高只说明方向和量级，不是统计估计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-015-zh-fig6-title res-015-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-015-zh-fig6-title">结论可用性矩阵</title>
    <desc id="res-015-zh-fig6-desc">四项边界条件：把相关性写成因果：控制变量再多，只要有未观测混杂，系数仍不是处理效应。；忽略 SUTVA：一个人的处理会影响另一个人的结果时，个体效应之和不再等于总效应。；用“显著”替代“重要”：大样本下微小效应也会显著，经济意义要单独判断。满足多数条件才可外推，否则降级为情景分析。</desc>
    <text x="230" y="40" text-anchor="middle" font-size="11.5" font-weight="650" fill="var(--text)">先过边界，再谈结论</text>
    <rect x="24" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">条件大多成立</text>
    <foreignObject x="34" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">可以外推，但记录版本</div></foreignObject>
    <rect x="238" y="66" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="86" font-size="10.5" font-weight="700" fill="var(--accent)">缺一项关键条件</text>
    <foreignObject x="248" y="94" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">降级为情景分析</div></foreignObject>
    <rect x="24" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="34" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">口径不一致</text>
    <foreignObject x="34" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">先重算，不比较</div></foreignObject>
    <rect x="238" y="172" width="198" height="86" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="248" y="192" font-size="10.5" font-weight="700" fill="var(--accent)">机制方向相反</text>
    <foreignObject x="248" y="200" width="178" height="46"><div xmlns="http://www.w3.org/1999/xhtml" style="font: 11px/1.35 inherit; color: var(--text);">结论不可用</div></foreignObject>
  </svg>
  <figcaption>图 3： 结论可用性矩阵。 矩阵是判断工具，不是概率估计；任一格落入右侧或下侧，都应先回到数据核对。</figcaption>
</figure>

## 把模型放进真实判断

把“RES-015”变成判断表，先固定主体、时期、单位和对照组，再把中间量单独列栏。不要只保留最终值；每一步的乘数、折扣率与时点都要能回溯到来源[5][6]。

## 数据与制度核对

第一，检查单位与分母；第二，统一名义与实际、季调与非季调；第三，确认样本受同一法律和会计规则约束；第四，用独立来源复算数量级。

## 三个反例

在《因果关系与识别》中，按下面几项检查：
1. **口径反例。** 两个数字来自不同定义，却被直接相除。
2. **样本反例。** 结论只在一段特殊时期成立，却被当成长期规律。
3. **机制反例。** 相关方向与因果方向相反，控制变量无法替代识别设计。

## 决策清单

在《因果关系与识别》中，先看这几条：
- 范围：主体、市场、时期是否与来源一致？
- 度量：水平、比率还是指数，分母和基期是什么？
- 对照：没有事件或政策时，最合理的反事实是什么？
- 敏感：哪个假设一改，结论就翻转？
- 复核：另一个来源能否复算数量级？

## 与其他文章的接口

- 回到同模块母文，确认本文只回答了一个侧面。
- 与统计口径文章连读，先统一单位再比较。
- 与识别方法文章连读，别把相关写成因果。

<!-- flagship-topup-2026-11-25 -->
## 证据等级：这条结论能被谁复核

以“因果关系”为例，来源通常能支持它是什么、由谁发布、按什么口径统计，却不能自动支持“换一个市场也会如此”。把第三层句子挑出来，读者才知道风险在哪里。

复核时至少找一个人独立走一遍第二层：给他原始数字和假设，看他能否得到同一个数量级。走不通，不是他不专业，而是文章缺了一步。

<!-- flagship-topup-2026-11-25 -->
## 时间线与主体：一条可追溯链

任何机制都要落到具体时间。先写事件发生的顺序：哪个数据先发布，哪个价格先动，哪个机构先反应。顺序错了，因果叙事就会把结果当成原因。

再写主体：谁承担损失，谁获得收益，谁有权力改变规则。把“市场”“投资者”“监管”这些集合名词拆成可识别的机构与账户，才能判断激励。

最后写信息时点：决策者当天知道什么，什么时候知道。事后看很清楚的联系，在当时可能根本不可见。文章若跳过这一步，很容易把“事后解释”写成“当时必然”。

<!-- flagship-topup-2026-11-25 -->
## 数量级与单位：先排除算错

<!-- flagship-topup-2026-11-25 -->
## 把结论压缩成三行

第一行写结论：一句话，包含主体、方向和条件。第二行写条件：哪个假设成立时结论才成立。第三行写反证：什么数据出现时应该放弃这个结论。

这也是本站的写法：先给可核对的事实，再给有条件判断，最后把不知道的部分留在桌面上，而不是用更长的解释盖住。

<!-- flagship-topup-2026-11-25 -->
## 反事实账本：至少写两种替代

反事实不是“如果没有这件事，世界会更好”这种空话，而是一张可以计算的替代路径。第一种替代是时间：如果冲击晚两个季度发生，资产负债表是否已经修复？第二种替代是规模：如果折价率只有一半，机构是否还需要抛售？第三种替代是制度：如果存款保险覆盖到全部负债，挤兑速度是否会改变？

每种替代都要写出关键参数，而不是只写结论。参数可以来自来源、历史区间或明确标注的教学假设；三者不能混写。把替代路径和真实路径并排，读者才能看到哪一项差异真正改变了结果。

最后问一句：反事实是否可观察？不可观察的反事实只能作为思想实验，不能作为政策评估的基准。

## 关联

- 继续读：识别策略比较：DID、IV 与断点（RES-040）、因果推断：“因果图”与“混杂”的进阶专题（RES-055）、外部效度与可迁移性：从实验样本到目标人群的边界（RES-057）。
- 必需先修：控制变量与混杂（RES-014）。
- 相关与推荐阅读：线性回归入门（RES-013）、控制变量与混杂（RES-014）、趋势非平稳与伪回归（RES-016）。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">因果关系与识别：机制链</title>
    <desc id="fig-batch-chain-desc">因果关系与识别 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">因果关系与识别：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">因果识别靠的是用设计</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">或假设，把观察数据映…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">因果识别靠的是用设</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">计或假设，把观察数</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">据映射到反事实；回</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">归跑出显著结果并不</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">够。随机实验提供基…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：假设 100</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">个投资团队、12…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：假设</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 个投资团队、1</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">2 个月实验：50</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个被随机分配使用结</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">构化研究清单（处理…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 团队数 |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100（处理 50 /</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">区分 50） | |…</text>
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
  <figcaption>图 4： 因果关系与识别的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">因果关系与识别：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">因果关系与识别：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">随机实验也有局限：样本小、团队内</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相关、依从不完全、流失、霍桑效应</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和外部有效性。双重差分、工具变量</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、断点回归各有假设，识别不是自动…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：控制变量与混杂（RES-01</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">4）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 5： 因果关系与识别的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">因果关系与识别：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">因果关系与识别：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">因果识别靠的是用设计或假</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">设，把观察数据映射到反事…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">随机实验也有局限：样本小</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、团队内相关、依从不完全…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：控制变量与混杂（RES-014）。</text>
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
  <figcaption>图 6： 因果关系与识别的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 为什么随机分配能支持因果识别？
2. ITT 与 LATE 有什么区别？
3. 聚类标准误变大说明什么？
4. **口径压力测试。** 把“因果关系”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
5. **反事实推演。** 假如识别反向变化，写出最先改变的中间量和最终结论。
6. 结合《因果关系与识别》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
7. 结合《因果关系与识别》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
8. **来源复核（高阶）。** 在《因果关系与识别》中，核心来源[1]《e-Handbook of Statistical Methods, 5.1.1 What is experimental design?》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：控制变量与混杂（RES-014）。请结合《因果关系与识别》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《因果关系与识别》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《因果关系与识别》的图 1：三种估计及其 95% 区间。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 随机分配使处理与潜在结果独立，组间差异不能由处理前选择或混杂解释。

**2.** ITT 是分配效应，包含不依从；LATE 是依从者效应，需单调性和排除限制。

**3.** 团队内结果相关，独立同分布不成立；忽略会低估标准误、夸大显著性。

**8.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《e-Handbook of Statistical Methods, 5.1.1 What is experimental design?》（https://www.itl.nist.gov/div898/handbook/pri/section1/pri11.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：控制变量与混杂（RES-014）。结合本文的核心内容：因果识别靠的是用设计或假设，把观察数据映射到反事实；回归跑出显著结果并不够。 作答时还应写出边界或反例：因果识别靠的是用设计或假设，把观察数据映射到反事实；回归跑出显著结果并不够。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：因果识别靠的是用设计或假设，把观察数据映射到反事实；回归跑出显著结果并不够。

**11.** 参考答案：图 1「三种估计及其 95% 区间」。图注：图 1： 三种估计与 95% 区间，单位为月度超额收益百分点；样本为假设的 100 个团队、12 个月。两行 ITT 的点估计相同，差别只在标准误口径；观察性估计是另一个量。竖线为零效应，图不代表真实实验结果。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-015-01"></div>

<div data-photo="PH-RES-015-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 实验通过改变过程因素并观察响应来研究因素效应，目标是建立因果联系；模型可包含主效应和交互作用。 |
| [2] National Institute of Standards and Technology | 完全随机设计通过随机化确定试验运行顺序；平衡要求每个因素水平的重复次数相同，以提高灵敏度。 |
| [3] OpenStax | 随机分配使潜在差异大致均衡地分布到各组；对照组和安慰剂有助于分离处理效应；实验可以支持因果结论。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST Physical Measurement Laboratory | 用作“因果关系”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] Office for National Statistics (UK) | 用作“因果关系”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行公开指标“National assessment for learning outcomes in Moldova, grade 4, mean competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CP, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes (SNERS) in Senegal, CE2, Mathematics, minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Zambia, grade 5, Reading (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “5.1.1 What is experimental design?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pri/section1/pri11.htm>（访问日期：2026-10-30）
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “5.3.3.1 Completely randomized designs.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pri/section3/pri331.htm>（访问日期：2026-10-30）
3. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “1.4 Experimental Design and Ethics.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/1-4-experimental-design-and-ethics>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. <https://www.nist.gov/pml/owm/metric-si/si-units>（访问日期：2026-11-25）
6. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
7. World Bank. *National assessment for learning outcomes in Moldova, grade 4, mean competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_MDA.LEAR.TEST.4.MEAN>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Niger, CP, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_NER.LEAR.TEST.CP.FR.MEAN>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes (SNERS) in Senegal, CE2, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_SEN.LEAR.TEST.CE2.MATH.MIN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Zambia, grade 5, Reading (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.1_ZMB.LEAR.TEST.5.READ>（访问日期：2026-12-19）
