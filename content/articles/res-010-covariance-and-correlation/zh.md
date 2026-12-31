---
lang: zh-CN
title: 协方差与相关性
slug: covariance-and-correlation
summary: 协方差和相关系数描述两个变量的线性共同变动；它们不识别因果，也不能替代对样本、时间对齐和异常值的检查。
---

## 研究问题

两个变量一起变动，意味着什么？如果失业率上升时通胀下降，是否说明失业导致通胀变化？本文明确定义协方差与相关系数，说明它们能回答什么、不能回答什么，并用一个小样本演示计算。结论只适用于该样本的描述，不构成因果或预测。

## 数据

使用五个观察值（纯教学数据，不是真实统计序列）：

| 观察 | x | y |
| ---: | ---: | ---: |
| 1 | 1 | 2 |
| 2 | 2 | 4 |
| 3 | 3 | 5 |
| 4 | 4 | 4 |
| 5 | 5 | 5 |

要求：x、y 按同一观察单位对齐；没有缺失；样本量仅为演示。若这是时间序列，还必须先确认频率、共同区间、季调口径和修订版本，不能把不同口径的序列直接配对。

在计算相关或回归之前先看散点图，检查关系形状与异常点，这是 OpenStax 建议的步骤[2]。

## 方法与公式

样本协方差衡量两个变量偏离各自均值的共同方向：

<div class="formula" role="math" aria-label="样本协方差等于离差乘积之和除以样本量减一">cov(x, y) = Σ[(x_i - x̄)(y_i - ȳ)] / (n - 1)</div>

样本标准差为：

<div class="formula" role="math" aria-label="样本标准差等于方差开平方">s_x = √[Σ (x_i - x̄)² / (n - 1)]</div>

协方差的单位是两个变量单位的乘积（例如“百分点 × 百分点”），数值大小依赖量纲，不便跨组比较；相关系数把协方差标准化，消除单位和量纲：

<div class="formula" role="math" aria-label="相关系数等于协方差除以两个标准差的乘积">r = cov(x, y) / (s_x × s_y)</div>

`r` 的范围是 -1 到 1。符号表示线性方向，绝对值表示线性关联的强度；`r = 0` 只表示没有线性关联，不代表两个变量独立。分母使用 `n - 1` 还是 `n` 会改变协方差和标准差的数值（本文样本上协方差由 1.5 变为 1.2，标准差同向变化），但不会改变相关系数：两条路径都给出 `r = 0.7746`，因为分子分母同时缩放；报告时仍必须说明口径。这一不变性是本文按自身算例复算的结果，不是引用外部结论。

相关系数 r 衡量 x 与 y 之间线性关系的强度与方向，检验的原假设是总体相关系数为零——OpenStax 的口径[1]。

## 结果

均值为 `x̄ = 3`，`ȳ = 4`。离差和乘积如下：

| x | y | x - x̄ | y - ȳ | 乘积 |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 2 | -2 | -2 | 4 |
| 2 | 4 | -1 | 0 | 0 |
| 3 | 5 | 0 | 1 | 0 |
| 4 | 4 | 1 | 0 | 0 |
| 5 | 5 | 2 | 1 | 2 |
| 合计 |  | 0 | 0 | 6 |

因此：

- 样本协方差 `cov = 6 / 4 = 1.5`；
- `s_x = √(10 / 4) ≈ 1.5811`；
- `s_y = √(6 / 4) ≈ 1.2247`；
- 相关系数 `r = 1.5 / (1.5811 × 1.2247) ≈ 0.7746`。

在这个五观察值样本中，x 与 y 呈正线性关联，强度中等偏高。这个数字不是总体相关系数的可靠估计，也不能说明 x 的变化导致 y 的变化。

<figure>
  <svg role="img" aria-labelledby="fig-corr-title fig-corr-desc" viewBox="0 0 420 260" width="100%">
    <title id="fig-corr-title">五个观察值的散点图</title>
      <desc id="fig-corr-desc">横轴为观察值序号 0 至 5，每单位 60 像素；纵轴数值 1 至 5，每单位 32 像素，横向虚线网格对应 y=2 至 5 并在轴左侧标注数值。五个点为 (1,2)、(2,4)、(3,5)、(4,4)、(5,5)，自左下向右上，显示正线性关联；样本量只有 5，仅用于演示，不足以推断总体。</desc>
    <g stroke="var(--border)" stroke-width="1">
      <line x1="60" y1="210" x2="380" y2="210"></line>
      <line x1="60" y1="40" x2="60" y2="210"></line>
      <line x1="60" y1="146" x2="380" y2="146" stroke-dasharray="3 4"></line>
      <line x1="60" y1="114" x2="380" y2="114" stroke-dasharray="3 4"></line>
      <line x1="60" y1="82" x2="380" y2="82" stroke-dasharray="3 4"></line>
      <line x1="60" y1="50" x2="380" y2="50" stroke-dasharray="3 4"></line>
      <line x1="120" y1="40" x2="120" y2="210" stroke-dasharray="3 4"></line>
      <line x1="180" y1="40" x2="180" y2="210" stroke-dasharray="3 4"></line>
      <line x1="240" y1="40" x2="240" y2="210" stroke-dasharray="3 4"></line>
      <line x1="300" y1="40" x2="300" y2="210" stroke-dasharray="3 4"></line>
      <line x1="360" y1="40" x2="360" y2="210" stroke-dasharray="3 4"></line>
    </g>
    <g fill="var(--accent)">
      <circle cx="120" cy="146" r="5"></circle>
      <circle cx="180" cy="82" r="5"></circle>
      <circle cx="240" cy="50" r="5"></circle>
      <circle cx="300" cy="82" r="5"></circle>
      <circle cx="360" cy="50" r="5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="56" y="225">0</text>
      <text x="116" y="225">1</text>
      <text x="176" y="225">2</text>
      <text x="236" y="225">3</text>
      <text x="296" y="225">4</text>
      <text x="356" y="225">5</text>
      <text x="40" y="182">1</text>
      <text x="40" y="150">2</text>
      <text x="40" y="118">3</text>
      <text x="40" y="86">4</text>
      <text x="40" y="54">5</text>
      <text x="170" y="245">x（观察值序号）</text>
      <text x="14" y="55">y</text>
    </g>
  </svg>
  <figcaption>图 1：五个观察值的散点图；样本协方差 1.5、相关系数约 0.77。点为教学示例，图形用于检查方向和形状，不足以支持总体推断或因果结论。</figcaption>
</figure>

样本协方差的公式为离差乘积之和除以 n−1，本文的 `cov = 6 / 4` 就是这条式子的代入（NIST/SEMATECH 手册）[3]。

## 稳健性与失败条件

- **样本量过小。** 五个点很容易被一个观察值改变；不能据此估计总体关系。时间序列滚动相关应报告窗口长度和有效配对数量；本站正式图表在少于 12 个有效配对时不显示系数。
- **异常值。** 单个极端值可能显著改变协方差和相关系数；应先检查原始序列和测量口径，而不是自动删除。
- **非线性。** `r` 只衡量线性关系。明显的 U 形关系可能得到接近零的相关系数，但两个变量并非独立。
- **取值范围受限。** 只观察一小段区间可能压低相关性，不能外推到完整范围。
- **共同样本与频率。** 两个序列必须有相同的观察期和频率；不同频率、缺失和修订会造成伪配对。
- **时间趋势与伪相关。** 两个都随时间上升的序列可能高度相关，但没有直接机制；需要去趋势、差分或明确研究设计。
- **选择与混杂。** 样本如何进入、遗漏了哪些变量、是否存在共同原因，都会影响解释。
- **多重尝试。** 反复尝试不同区间、变换和指标后只报告最强结果，会高估证据强度。

## 局限

本样本只有五个观察值，且是人为构造的教学数据；没有抽样设计，没有总体推断，也没有控制任何混杂因素。相关分析不能回答因果方向，不能预测未来，也不能说明关系的稳定性。若要研究现实问题，需要明确数据来源、样本期、频率、缺失处理和研究设计，并报告替代口径与失败结果。

## 复现

1. 对齐观察值和单位，检查缺失与异常。
2. 计算均值、离差、离差乘积和。
3. 选择 `n - 1` 或 `n` 作为分母，并在结果中注明。
4. 计算协方差、两个标准差和相关系数。
5. 画散点图，检查非线性、异常值和取值范围。
6. 报告样本量、有效配对、期间和任何变换；不要只报一个 `r`。

伪代码：

```text
mx = mean(x)
my = mean(y)
cov = sum((x[i] - mx) * (y[i] - my)) / (n - 1)
r = cov / (sd(x, n - 1) * sd(y, n - 1))
```

## 结论强度

这里可以陈述的是：在这五个教学观察值中，x 与 y 存在正线性关联（`r ≈ 0.7746`）。不能陈述总体相关、因果关系、预测能力或统计显著性；显著性检验需要满足相应假设，且不能弥补样本设计或识别问题。

### 决策单：协方差、相关系数、散点图 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《协方差与相关性》时，把“协方差”“相关系数”“散点图”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写协方差的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和相关系数是不是同一层次。

接着写相关系数与散点图的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-010｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-010｜最后写反证：若换样本、换时期或换度量，散点图消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-010｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-010｜如果只能保留一行，就保留散点图的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-010｜这张单子不是一次性作业。每读到一个新数字，就回到“协方差”或“散点图”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-010｜存档时把《协方差与相关性》的“协方差”与“散点图”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-010｜来源怎么用：完整出处见文末来源。这条来自Barbara Illowsky; Susan Dean，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 关联

- 继续读：尾部相关与 Copula：危机里相关性为何跳升（RES-037）、概率与统计：“随机变量”与“分布”的案例研判（RES-052）。
- 必需先修：概率分布与期望方差（RES-009）。
- 相关与推荐阅读：数据单位与统计口径（RES-001）、概率分布与期望方差（RES-009）、线性回归入门（RES-013）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">协方差与相关性：机制链</title>
    <desc id="fig-batch-chain-desc">协方差与相关性 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">协方差与相关性：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">协方差和相关系数描述</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">两个变量的线性共同变…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">协方差和相关系数描</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">述两个变量的线性共</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同变动；它们不识别</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">因果，也不能替代对</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">样本、时间对齐和异…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：两个变量一</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">起变动，意味着什么？…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：两个变量</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">一起变动，意味着什</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">么？如果失业率上升</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时通胀下降，能否说</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">明失业导致通胀变化…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">使用五个观察值（纯教</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">学数据，不是真实统计…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">使用五个观察值（纯</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">教学数据，不是真实</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">统计序列）： |</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">观察 | x | y |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| ---: | ---: |…</text>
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
  <figcaption>图 2：协方差与相关性的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">协方差与相关性：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">协方差与相关性：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">样本量过小。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：概率分布与期望方差（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-009）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：协方差与相关性的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">协方差与相关性：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">协方差与相关性：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">协方差和相关系数描述两个</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变量的线性共同变动；它们…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">样本量过小。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：概率分布与期望方差（RES-00</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">9）。</text>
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
  <figcaption>图 4：协方差与相关性的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **退化情形。** 如果所有 y 值都相同，协方差是多少？相关系数能否计算？
2. **非线性。** 令 x = -2, -1, 0, 1, 2，y = x²。y 明显依赖 x，相关系数大约是多少？这说明了什么？
3. **因果判断。** 观察到冰淇淋销量与溺水人数正相关，能否说明冰淇淋导致溺水？还需要考虑哪些解释？
4. 用 100 字说明《协方差与相关性》里的核心指标，必须写出分母和单位。
5. 把“协方差”与“相关系数”各写成一个可观察变量，并指出二者的时间差。
6. 给“散点图”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《协方差与相关性》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《协方差与相关性》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《协方差与相关性》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. 结合《协方差与相关性》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《协方差与相关性》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **来源复核（高阶）。** 在《协方差与相关性》中，核心来源[1]《Introductory Statistics 2e, 12.4 Testing the Significance of the Correlation Coeffi…》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：概率分布与期望方差（RES-009）。请结合《协方差与相关性》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 所有 y 相同，`y_i - ȳ = 0`，协方差为 0；同时 `s_y = 0`，相关系数的分母为零，因此 `r` 无定义。应报告“无法计算”，而不是报 0。

**2.** 由于 x 的均值为 0、y 的均值为 2，离差乘积之和为 0，协方差为 0，相关系数为 0。尽管 y 完全由 x 决定，线性相关系数仍为零；这提示必须先看散点图和非线性关系。

**3.** 不能。常见解释包括天气或季节这一共同原因、人们在水边活动增加、样本选择和报告偏差等；相关本身不能区分这些机制，需要额外识别策略。

**12.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 12.4 Testing the Significance of the Correlation Coefficient》（https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：概率分布与期望方差（RES-009）。结合本文的核心内容：协方差和相关系数描述两个变量的线性共同变动；它们不识别因果，也不能替代对样本、时间对齐和异常值的检查。 作答时还应写出边界或反例：协方差和相关系数描述两个变量的线性共同变动；它们不识别因果，也不能替代对样本、时间对齐和异常值的检查。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-010-01"></div>

<div data-photo="PH-RES-010-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 相关系数 r 衡量 x 与 y 之间线性关系的强度和方向；原假设为总体相关系数为零。 |
| [2] OpenStax | 散点图用于观察两变量之间的关系，并在计算回归或相关前检查形状和异常。 |
| [3] National Institute of Standards and Technology | 样本协方差公式为离差乘积之和除以 n−1。 |
| [4] World Bank | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Statistical performance indicators (SPI): Pillar 3 data products score (scale 0-100)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid to basic education executed by UNICEF in Madagascar (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.4 Testing the Significance of the Correlation Coefficient.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient>（访问日期：2026-10-30）
2. Illowsky, Barbara, and Susan Dean. *Introductory Statistics 2e*, “12.2 Scatter Plots.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-2-scatter-plots>（访问日期：2026-10-30）
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “6.5.4.1 Mean Vector and Covariance Matrix.” <https://www.itl.nist.gov/div898/handbook/pmc/section5/pmc541.htm>（访问日期：2026-10-30）
4. World Bank. *DataBank*. World Bank. <https://databank.worldbank.org/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Statistical performance indicators (SPI): Pillar 3 data products score (scale 0-100) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IQ.SPI.PIL3>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, UNICEF to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_KHM.BAS.AID.UNICEF>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, UNICEF to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_LAO.BAS.AID.UNICEF>（访问日期：2026-12-19）
10. World Bank. *International aid to basic education executed by UNICEF in Madagascar (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_MDG.BAS.AID.UNICEF>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, UNICEF to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.8_MWI.BAS.AID.UNICEF>（访问日期：2026-12-19）
