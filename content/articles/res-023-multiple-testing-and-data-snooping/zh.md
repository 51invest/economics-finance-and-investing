---
lang: zh-CN
title: 多重检验与数据窥探
slug: multiple-testing-and-data-snooping
summary: >-
  60 条无预测力的模拟规则中，按 5% 水平有 4 条“显著”；Bonferroni 门槛 0.000833 下全部不显著，而至少一条假显著的概率为
  95.4%。
---


## 研究问题

如果 60 条交易规则都没有真实预测力，按 5% 水平检验，出现至少一条“显著”结果的概率有多大？Bonferroni 校正后的门槛是多少？在一组 240 个月的模拟数据中，有多少条规则会误判？数据由种子 20261037 生成，是教学模拟，不是真实策略。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 候选规则 | 60 条 |
| 样本 | 240 个月 |
| 频率与单位 | 月度收益；p 值为概率 |
| 真实预测力 | 无（模拟原假设）|
| 单次检验水平 | 5% |
| 期望假显著数 | 3 条 |
| 至少一次假显著的概率 | 95.4%（独立假设下）|
| 模拟中 p<0.05 的规则 | 4 条 |
| 最小 p 值 | 0.001185 |
| Bonferroni 门槛 | 0.000833 |
| 校正后显著规则 | Bonferroni 0 条、Holm 0 条 |
| Benjamini–Hochberg（q=5%）发现数 | 2 条 |
| 复现脚本 | `scripts/simulate-multiple-testing.mjs` |
| 许可 | 模拟数据，无外部许可 |

## 方法与假设

每条规则对 240 个月的收益做单样本均值检验，原假设为平均收益为零。p 值是在原假设为真时出现至少同样极端结果的概率，它的定义与常见误读见假设检验与实际意义主文（RES-012）。α 是原假设为真时拒绝原假设的概率，即第一类错误的概率（OpenStax, 9.2）；本文取 α = 0.05 作为每条规则的拒绝门槛。进行 m 次独立检验时，至少一次误拒的概率为 1-(1-α)^m，这就是族错误率（FWER，下文复现代码里的 fwer）。Bonferroni 不等式说明：g 次比较各自按 1-α/g 的置信水平构造区间时，全部结论同时成立的置信系数至少为 1-α（NIST/SEMATECH, 7.4.6.3）；把同一不等式用于假设检验，就是给每次检验设 α/m 的门槛，使整体第一类错误率不超过 α。数据窥探指反复尝试规则、只看最好结果，却不报告尝试次数。它与前视偏差、过拟合的分工，见回测与前视偏差主文（RES-020）和样本外与过拟合主文（RES-022）。Sullivan、Timmermann 和 White（1999）用 White 的 Reality Check 自助法评估 26 条技术规则、100 年道琼斯日数据，并在完整规则族上量化数据窥探偏差[2]。本文全部模拟数字由 `scripts/simulate-multiple-testing.mjs` 生成：mulberry32 种子随机数、Box–Muller 正态收益、每条规则对 240 个月做单样本双侧 t 检验（df = 239，p 值用不完全贝塔函数计算），Holm 与 Benjamini–Hochberg 的判定也在该脚本内实现；重复运行同一种子得到同一组数字。

## 结果

60 次检验、α=0.05 时，期望假显著数为 3，至少一次假显著的概率为 1 - 0.95^60 = 95.4%。种子 20261037 的这一次模拟给出 4 条 p 值低于 0.05 的规则，最小 p 为 0.001185；Bonferroni 门槛为 0.05/60 = 0.000833，Holm 的第一步门槛同样是 0.000833，两者都拦住了全部规则（0 条通过）；Benjamini–Hochberg 在 q=5% 下给出 2 条发现。

单看最小 p 的那条规则，读者可以逐项复算：240 个月的平均收益 -0.21187（收益单位）、标准差 1.00007，均值标准误 `1.00007 / √240 = 0.064554`，`t = -0.21187 / 0.064554 = -3.282`，df = 239 的双侧 p 值为 0.001185。它"显著"，但真实效应是零——这正是 60 次比较带来的后果。

把同一实验重复 200 次（从种子 20261037 起连续取 200 个种子），每次 p<0.05 的规则数均值为 3.03、标准差 1.91、范围 0 至 10，94% 的重复里至少出现一条假显著，与 95.4% 的理论值一致。

<figure>
  <svg role="img" aria-labelledby="fig-p-title fig-p-desc" viewBox="0 0 420 190" width="100%">
    <title id="fig-p-title">最小五个 p 值与 Bonferroni 门槛的位置</title>
    <desc id="fig-p-desc">水平数轴从 0 到 0.08。五个观测点依次为 0.001185、0.001215、0.015293、0.043303 与 0.076635。竖虚线标出 Bonferroni 门槛 0.000833，竖实线标出单次检验水平 0.05。门槛线在所有观测点的左侧。</desc>
    <line x1="60" y1="120" x2="380" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <line x1="63.3" y1="55" x2="63.3" y2="140" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <line x1="260" y1="55" x2="260" y2="140" stroke="var(--muted)" stroke-width="1.5"></line>
    <g fill="var(--accent)">
      <circle cx="64.7" cy="120" r="5"></circle>
      <circle cx="64.9" cy="120" r="5"></circle>
      <circle cx="121.2" cy="120" r="5"></circle>
      <circle cx="233.2" cy="120" r="5"></circle>
      <circle cx="366.5" cy="120" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">p 值（0 至 0.08，每 0.01 = 40 像素）</text>
      <text x="66" y="48">Bonferroni 0.000833</text>
      <text x="222" y="48">单次水平 0.05</text>
      <text x="60" y="160">0</text>
      <text x="256" y="160">0.05</text>
      <text x="366" y="160">0.08</text>
      <text x="120" y="100">0.0153</text>
      <text x="230" y="100">0.0433</text>
      <text x="344" y="100">0.0766</text>
      <text x="60" y="180">0.001185 与 0.001215（两点几乎重合）</text>
    </g>
  </svg>
  <figcaption>图 1：种子 20261037 那次模拟里最小的五个 p 值（脚本 smallestFivePValues 输出）与 Bonferroni 门槛 0.000833 在同一条数轴上的位置，比例每 0.01 对应 40 像素。门槛线落在全部观测点的左侧，所以 0 条通过校正；0.05 线左侧有四个点、右侧一个，因此“朴素显著”为 4 条。其余 55 条规则的 p 值最大到 0.981638，未在本图区间内。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 稳健性

- 若 60 次检验相关，95.4% 只是独立假设下的近似；Bonferroni 仍控制族错误率，但更保守。
- 把候选规则增到 200 条，门槛降为 `0.05/200 = 0.00025`，期望假显著数升到 `200 × 0.05 = 10`；该口径可用 `node scripts/simulate-multiple-testing.mjs 20261037 200 240` 直接跑出。
- 校准检查：`node scripts/simulate-multiple-testing.mjs --check` 用 5,000 条零效应规则复跑，p<0.05 的比例为 5.16%、p 值均值 0.5011、p 值小于 0.25/0.5/0.75 的比例为 0.252/0.497/0.748，与原假设下 p 值应近似均匀的预期一致；`--selftest` 则把 p 值函数对已知 t 分位数对照（如 t=1.96、df=239 得 0.0512）。
- Holm 与 Bonferroni 控制同一个族错误率，但通常更有功效；Benjamini–Hochberg 改控制错误发现率，目标不同。本文的 Holm 与 BH 判定由复现脚本自行实现，属方法学表述，登记的三条来源不覆盖它们；两者都不豁免报告全部尝试和选择过程的要求。
- 换一段样本，p 值会变；单次显著不等于可复现。

## 局限

模拟规则独立且近似正态，真实策略存在相关性和非正态性；检验只覆盖一种规则族。未计交易成本、数据修订和发表偏差，也未报告效应量和置信区间。Bonferroni 控制的是错误率，不是每个结论为真的概率；校正后仍可能有假阳性。结论不支持任何真实规则的有效性。

## 复现

1. `node scripts/simulate-multiple-testing.mjs` 用种子 20261037 生成 60 条规则、240 个月的零均值收益，逐条计算 t 统计量与 df=239 的双侧 p 值。
2. 读脚本输出：p<0.05 的规则数、最小 p、期望假显著数与 Bonferroni/Holm/BH 判定。
3. `--selftest` 校验 p 值函数，`--check` 校验 p 值均匀性，`--repeat 200` 给出假显著数的抽样分布。
4. 换规则数或月份数（位置参数 `seed rules months`）检查结论是否翻转。
5. 报告尝试次数、相关结构和全部 p 值，而不只报告最小 p。

```text
node scripts/simulate-multiple-testing.mjs          # seed rules months = 20261037 60 240
expected_false = 60 * 0.05 = 3
fwer = 1 - 0.95^60 = 0.9539
bonferroni = 0.05 / 60 = 0.000833
min_p = 0.001185 (mean -0.21187, sd 1.00007, se 0.064554, t -3.282)
naive_sig = 4; bonferroni_sig = 0; holm_sig = 0; bh_discoveries(q=0.05) = 2
--repeat 200 -> mean_hits 3.03, sd 1.91, range 0..10, share_with_hit 0.94
--check      -> 5000 rules: share p<0.05 = 0.0516, mean p = 0.5011
```

## 结论强度

4 条“显著”结果与零预测力一致，是多次比较的产物；Bonferroni 门槛把它们全部排除。结论支持预先登记假设、报告尝试次数并使用多重检验校正，不支持把单次显著结果当作策略有效的证据。

还要区分两种错误控制：**FWER**（族错误率）控制“至少一次误拒”的概率，Bonferroni 和 Holm 属于这一类，较保守；**FDR**（错误发现率）控制“被判定显著的结果中假结果的比例”，Benjamini–Hochberg 属于这一类，在大量检验时更有功效。本文的 BH 在 q=5% 下给出 2 条发现，不代表这 2 条就是真的；FDR 允许一定比例的假发现，适合探索性研究，不适合单策略决策。

**分叉路径**（garden of forking paths）比显式尝试 60 条规则更隐蔽：研究者没有记录所有尝试，只报告最终那条“显著”的规则。解决方式不是事后编一个门槛，而是事前写明假设、样本、规则族和停止规则；如果做不到，就把结果标为探索性，并用独立样本复现。多重检验校正只能处理“已知的尝试次数”，处理不了“未报告的尝试”[1][2]。

### 决策单：多重检验、数据窥探、第一类错误 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《多重检验与数据窥探》时，把“多重检验”“数据窥探”“第一类错误”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写多重检验的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和数据窥探是不是同一层次。

接着写数据窥探与第一类错误的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-023｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-023｜最后写反证：若换样本、换时期或换度量，第一类错误消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-023｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-023｜如果只能保留一行，就保留第一类错误的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-023｜这张单子不是一次性作业。每读到一个新数字，就回到“多重检验”或“第一类错误”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-023｜存档时把《多重检验与数据窥探》的“多重检验”与“第一类错误”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-023｜来源怎么用：完整出处见文末来源。这条来自NIST/SEMATECH，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

- 必需先修：假设检验与实际意义（RES-012）、样本外与过拟合（RES-022）。
- 相关与推荐阅读：假设检验与实际意义（RES-012）、回测与前视偏差（RES-020）、样本外与过拟合（RES-022）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">多重检验与数据窥探：机制链</title>
    <desc id="fig-batch-chain-desc">多重检验与数据窥探 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">多重检验与数据窥探：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">条无预测力的模拟规则</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">中，按 5% 水平有 4…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">条无预测力的模拟规</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">则中，按 5%</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">水平有 4 条“显著”</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；Bonferroni</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">门槛 0.000833…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：如果 60</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">条交易规则都没有真实…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：如果 60</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">条交易规则都没有真</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">实预测力，按 5%</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">水平检验，出现至少</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一条“显著”结果的…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 候选规则 | 60</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">条 | | 样本 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">240 个月 | |…</text>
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
  <figcaption>图 2：多重检验与数据窥探的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">多重检验与数据窥探：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">多重检验与数据窥探：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟规则独立且近似正态，真实策略</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">存在相关性和非正态性；检验只覆盖</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一种规则族。未计交易成本、数据修</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">订和发表偏差，也未报告效应量和置…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：假设检验与实际意义（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-012）、样本外与过拟合（RES-022）</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：多重检验与数据窥探的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">多重检验与数据窥探：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">多重检验与数据窥探：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">条无预测力的模拟规则中，</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">按 5% 水平有 4…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟规则独立且近似正态，</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">真实策略存在相关性和非正…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：假设检验与实际意义（RES-01</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">2）、样本外与过拟合（RES-022）。</text>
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
  <figcaption>图 4：多重检验与数据窥探的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 60 次独立检验、α=0.05，期望假显著数是多少？
2. 至少一次假显著的概率是多少？
3. 最小 p=0.001185，Bonferroni 门槛 0.000833，是否显著？
4. 为什么数据窥探会抬高回测结果？
5. FWER 与 FDR 各控制什么？哪一种更适合探索性研究？
6. 什么是“分叉路径”？为什么它比显式尝试 60 条规则更难处理？
7. **来源复核（高阶）。** 在《多重检验与数据窥探》中，核心来源[1]《e-Handbook of Statistical Methods, 7.4.6.3 Bonferroni's method》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
8. **跨文综合（高阶）。** 本文「关联」指出：必需先修：假设检验与实际意义（RES-012）、样本外与过拟合（RES-022）。请结合《多重检验与数据窥探》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
9. **概念自测。** 用 2—3 句话解释《多重检验与数据窥探》的核心概念，并写出一个前提条件或适用边界。
10. **图表自测。** 读《多重检验与数据窥探》的图 1：最小五个 p 值与 Bonferroni 门槛的位置。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。
11. **摘要复述（1）。** 用 2—3 句话复述《多重检验与数据窥探》的核心问题与结论，并指出一个限制条件。

<details>
<summary>参考答案</summary>

**1.** 60 × 0.05 = 3。

**2.** 1 - 0.95^60 = 95.4%。

**3.** 不显著；0.001185 > 0.000833，Holm 第一步用的也是 0.000833，同样拦住。

**4.** 因为只报告最好的尝试，选择次数被隐藏；最大值容易被偶然高值占据。

**5.** FWER 控制“至少一次误拒”的概率，Bonferroni、Holm 属于此类，较保守；FDR 控制“被判显著的结果中假结果的比例”，BH 属于此类，在大量检验时更有功效，更适合探索性研究。

**6.** 分叉路径指研究者没有记录所有尝试，只报告最终“显著”的那条规则；校正只能处理已知尝试次数，处理不了未报告的尝试。

**7.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《e-Handbook of Statistical Methods, 7.4.6.3 Bonferroni's method》（https://www.itl.nist.gov/div898/handbook/prc/section4/prc463.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**8.** 参考答案：必需先修：假设检验与实际意义（RES-012）、样本外与过拟合（RES-022）。结合本文的核心内容：60 条无预测力的模拟规则中，按 5% 水平有 4 条“显著”；Bonferroni 门槛 0.000833 下全部不显著，而至少一条假显著的概率为 95.4%。 作答时还应写出边界或反例：60 条无预测力的模拟规则中，按 5% 水平有 4 条“显著”；Bonferroni 门槛 0.000833 下全部不显著，而至少一条假显著的概率为 95.4%。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**9.** 参考答案：60 条无预测力的模拟规则中，按 5% 水平有 4 条“显著”；Bonferroni 门槛 0.000833 下全部不显著，而至少一条假显著的概率为 95.4%。

**10.** 参考答案：图 1「最小五个 p 值与 Bonferroni 门槛的位置」。图注：图 1：种子 20261037 那次模拟里最小的五个 p 值（脚本 smallestFivePValues 输出）与 Bonferroni 门槛 0.000833 在同一条数轴上的位置，比例每 0.01 对应 40 像素。门槛线落在全部观测点的左侧，所以 0 条通过校正；0.05 线左侧有四个点、右侧一个，因此“朴素显著”为 4 条。其余 55 条规则的 p 值最大到 0.981638，未在本图区间内。；样本为本文论证，单位为文中标注。

**11.** 参考答案：60 条无预测力的模拟规则中，按 5% 水平有 4 条“显著”；Bonferroni 门槛 0.000833 下全部不显著，而至少一条假显著的概率为 95.4%。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 进阶复核提示

作为进阶条目，《RES-023》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（National Institute of Standards and Technology、Journal of Finance, 54(5), 1647-1691、OpenStax, Rice University、World Bank、NIST、OECD）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 能计算 60 次检验下的期望假显著数与族错误率 1 - 0.95^60 = 95.4%，并复算 Bonferroni 门槛 0.000833
- 能区分 Bonferroni、Holm 与 BH 控制的目标，并说明报告尝试次数的必要性

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 对 g 次比较，Bonferroni 方法用 1−α/g 的逐次置信水平，使整体置信系数至少为 1−α。 |
| [2] Journal of Finance, 54(5), 1647-1691 | 用 White 的 Reality Check 自助法评估 26 条技术规则、100 年道琼斯日数据，并在完整规则族上量化数据窥探偏差。 |
| [3] OpenStax, Rice University | α 是原假设为真时拒绝原假设的概率，即第一类错误的概率。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Child employment in manufacturing, female (% of female economically active children ages 7-14)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“TIMSS in Ghana, grade 8, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CP, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“TIMSS in Ghana, grade 8, Science (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CE2, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-023-01"></div>

在复核多重检验时，还应把探索性分析与确认性检验分开记录。探索阶段可以广泛尝试变量、样本区间和模型设定，但必须保留试验清单与失败结果；确认阶段则应把主要假设、检验指标和停止规则提前固定，并在未参与选择的新数据或新市场上复核。若只报告最终最优结果，读者无法判断显著性门槛是否被选择效应抬高，也无法区分稳定的经济机制与偶然的样本内拟合。对于使用同一公开数据集的多篇研究，还应核对样本期、变量定义和异常值处理是否一致，避免把不同口径的结果误当作独立证据。

## 来源

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “7.4.6.3 Bonferroni's method.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/prc/section4/prc463.htm>（访问日期：2026-10-30）
2. Sullivan, Ryan, Allan Timmermann, and Halbert White. “Data-Snooping, Technical Trading Rule Performance, and the Bootstrap.” *Journal of Finance* 54, no. 5 (1999): 1647–1691. License unknown. <https://ideas.repec.org/a/bla/jfinan/v54y1999i5p1647-1691.html>（访问日期：2026-10-30）
3. OpenStax. *Introductory Statistics 2e*, “9.2 Outcomes and the Type I and Type II Errors.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/9-2-outcomes-and-the-type-i-and-type-ii-errors>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Child employment in manufacturing, female (% of female economically active children ages 7-14) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.MNF.0714.FE.ZS>（访问日期：2026-12-19）
8. World Bank. *TIMSS in Ghana, grade 8, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.13_GHA.TIMSS.8.MAT.MEAN>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.13_NER.LEAR.TEST.CP.MATH.MEAN>（访问日期：2026-12-19）
10. World Bank. *TIMSS in Ghana, grade 8, Science (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.14_GHA.TIMSS.8.SCI.MEAN>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.14_NER.LEAR.TEST.CE2.MATH.MEAN>（访问日期：2026-12-19）
