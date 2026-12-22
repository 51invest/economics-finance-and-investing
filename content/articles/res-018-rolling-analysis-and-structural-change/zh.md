---
lang: zh-CN
title: 滚动分析与结构变化
slug: rolling-analysis-and-structural-change
summary: >-
  前半段估到 0.54、后半段 0.20 时，全样本斜率 0.34
  会掩盖断点；滚动路径、断点检验和样本外预测必须一起报告，并说明窗口与断点如何选择——检验不显著也可能只是功效不足。
---

## 研究问题

一个假设关系中，前 60 个月的斜率为 0.60，后 60 个月为 0.10。全样本回归、滚动窗口和断点检验会分别给出什么？本文用 120 个月模拟数据说明滚动分析与结构变化。数据由种子 20261031 生成，不是真实数据。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 样本 | 120 个月 |
| 频率 | 月度 |
| 生成斜率 | 第 1–60 月 0.60；第 61–120 月 0.10 |
| 全样本回归 | b = 0.34（SE 0.07），R² = 0.16，r = 0.40 |
| 前 60 月 | b = 0.54（SE 0.11），R² = 0.30，r = 0.54 |
| 后 60 月 | b = 0.20（SE 0.09），R² = 0.07，r = 0.27 |
| 24 个月滚动相关 | 97 个窗口，范围 -0.19 至 0.71 |
| 24 个月滚动斜率 | 范围 -0.15 至 0.83 |
| 已知断点 F 检验 | F(2,116) = 2.8，p = 0.065（5% 水平不拒绝）|
| 前 60 月外推后 60 月 | 样本外 R² = -0.13（基准为训练期均值）|
| 许可 | 模拟数据，无外部许可 |

记号 N(μ,σ) 的第二参数是标准差而不是方差（本模型依次取 1、0.5 与 1）。x、y 是教学模拟的月度序列，单位为任意模拟单位（无量纲）；斜率读作“x 每变化 1 个单位对应的 y 变化”，滚动统计在 120 个月样本上按 24 个月窗口计算。

## 方法与假设

滚动分析在每个时点用最近 W 期重估参数，得到系数或相关系数路径；窗口越短越能捕捉变化，但噪声也越大。结构变化指参数在某个时点改变。断点已知时，可比较合并样本与两个子样本的残差平方和，构造 F 统计量；无约束模型有两个截距和两个斜率，所以分子自由度为 2、分母自由度为 120 − 4 = 116。断点未知时，Andrews（1993）对每个候选断点计算统计量并取上确界，分布非标准。R² 不能替代模型验证，残差图可显示漂移和非恒定方差（NIST 4.4.4）。

## 结果

全样本斜率 0.34，看似中等正关系。分段后前 60 月为 0.54、后 60 月为 0.20，后一段明显变弱，但估计仍高于设计真值 0.10；已知断点的 F(2,116) = 2.8，p = 0.065，在 5% 水平不能拒绝参数不变，在 10% 水平可以。24 个月滚动相关在 -0.19 至 0.71 之间，滚动斜率在 -0.15 至 0.83 之间；只报告 0.71 的那个窗口会同时夸大关系的强度和稳定性。用前 60 月模型预测后 60 月，样本外 R² = -0.13（基准为训练期均值），比直接用均值更差。上面全部数值由 `npm run sim:rolling-structure` 用种子 20261031 实跑得到，`npm run check:sim` 会把正文与脚本输出逐项比对。把种子换成从 20261031 起的 400 个连续值重跑：全样本斜率均值 0.35、95% 区间 0.18–0.51；F 统计量均值 6.71、区间 0.88–15.54；样本外 R² 均值 -0.38、区间 -1.19–0.11。本实现落在偏低端，说明 60+60 个月、噪声与断点幅度同量级时断点检验有功效但并不稳定——检验不显著不等于结构没有变化。

<figure>
  <svg role="img" aria-labelledby="fig-roll-title fig-roll-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-roll-title">全样本、前半段与后半段的回归斜率</title>
    <desc id="fig-roll-desc">三根零基线柱，每 0.1 斜率十八像素。全样本斜率 0.34（高 61.2 像素）；前六十个月 0.54（97.2 像素）；后六十个月 0.20（36 像素）。金色虚线标出数据生成时的真实斜率：前半段 0.60、后半段 0.10。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <rect x="90" y="118.8" width="60" height="61.2" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="190" y="82.8" width="60" height="97.2" fill="var(--accent)" opacity="0.9"></rect>
    <rect x="290" y="144" width="60" height="36" fill="var(--accent)" opacity="0.45"></rect>
    <line x1="190" y1="72" x2="250" y2="72" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <line x1="290" y1="162" x2="350" y2="162" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 3"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">斜率 b（零基线，每 0.1 = 18 像素）</text>
      <text x="96" y="114.8">0.34</text>
      <text x="196" y="78.8">0.54</text>
      <text x="296" y="140">0.20</text>
      <text x="256" y="68" fill="var(--gold)">真值 0.60</text>
      <text x="352" y="158" fill="var(--gold)">真值 0.10</text>
      <text x="80" y="200">全样本 120 月</text>
      <text x="196" y="200">前 60 月</text>
      <text x="296" y="200">后 60 月</text>
    </g>
  </svg>
  <figcaption>图 1：真实斜率在第 60 个月从 0.60 跳到 0.10，而全样本回归给出 0.34——一个在两段都不成立的折中值（零基线，每 0.1 为 18 像素；金色虚线为生成过程真值）。分段估计 0.54 与 0.20 更接近真值；已知断点的 F(2,116) = 2.8（p = 0.065）在 5% 水平未拒绝，24 个月滚动斜率范围 −0.15 至 0.83。数值为教学模拟。</figcaption>
</figure>

## 稳健性

- 窗口改为 18 或 36 个月，路径更抖或更平滑，但断点后系数同样下移。
- 用稳健标准误或秩相关，分段差异仍在，具体数值会变。
- 断点未知时用 sup 检验，已知时用 F 检验；若断点由数据窥探选出，临界值需相应校正。
- 检查子时期是否由少数观测驱动，并报告所有窗口长度和断点选择方式。

## 局限

模拟断点是外生、突变的；真实结构变化可能渐进、多次，或与波动率变化同时出现。滚动窗口有端点效应，窗口长度和断点日期都会影响结论。断点检测不解释原因，不能把统计断点直接当作政策或制度变化。向样本外时期外推属于超出观测范围（OpenStax 12.5）。

## 复现

1. 用固定种子 20261031 生成 120 个月的 x 和两段斜率（`npm run sim:rolling-structure`）。
2. 估计全样本与两个子样本回归。
3. 计算 24 个月滚动相关与滚动斜率。
4. 做已知断点 F 检验，并用前 60 月预测后 60 月。
5. 报告窗口长度、断点选择方式和所有子时期。

```text
seed = 20261031
lvl[0] = 0
lvl[t] = 0.5*lvl[t-1] + N(0,1)
x[t] = lvl[t] + N(0,0.5)
b = 0.60 (t <= 60), 0.10 (t > 60)
y[t] = 0.2 + b*x[t] + N(0,1)
rolling window = 24
F test, break = 60, df = (2,116)
每月抽样顺序：先 lvl innovations，再 x 噪声，最后 y 噪声
```

## 结论强度

模拟中参数确实改变（设计值为 0.60 与 0.10）：全样本系数混合了两段，滚动路径显示不稳定，样本外预测失败；而本实现的 F 检验没能在 5% 水平拒绝参数不变，这是功效不足，不是结构不变的证据。这些是描述性结论；真实数据中的断点需结合制度信息，不能仅凭统计结果断言因果。

### 决策单：滚动窗口、结构变化、参数不稳定 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《滚动分析与结构变化》时，把“滚动窗口”“结构变化”“参数不稳定”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写滚动窗口的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和结构变化是不是同一层次。

接着写结构变化与参数不稳定的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-018｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-018｜最后写反证：若换样本、换时期或换度量，参数不稳定消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-018｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-018｜如果只能保留一行，就保留参数不稳定的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-018｜这张单子不是一次性作业。每读到一个新数字，就回到“滚动窗口”或“参数不稳定”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-018｜存档时把《滚动分析与结构变化》的“滚动窗口”与“参数不稳定”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-018｜来源怎么用：完整出处见文末来源。这条来自Donald W. K. Andrews，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 边界算例：全样本 0.34，前后两段 0.54/0.20，断点在哪里

设 120 个月，前 60 月斜率 0.54、后 60 月 0.20，全样本 0.34；已知断点 F(2,116)=2.8、p=0.065，5% 水平不拒绝，10% 水平拒绝。24 个月滚动斜率在 -0.15 到 0.83 之间，若只挑 0.83 的窗口，会夸大强度和稳定性。若窗口缩到 12 个月，滚动范围更宽，假信号更多；若窗口拉到 36 个月，断点被平滑，可能看不见。

反转条件是“断点日期由数据挑选”：先看结果再选断点，p 值不再有效；预注册断点或使用 sup-F 检验更可靠。边界在于，滚动分析描述路径，断点检验判断参数是否变，样本外检验判断预测是否可用；三者回答不同问题。

以上数字来自本文模拟设定，不是市场数据。

## 关联

- 必需先修：趋势非平稳与伪回归（RES-016）、领先滞后与预测（RES-017）。
- 相关与推荐阅读：线性回归入门（RES-013）、趋势非平稳与伪回归（RES-016）、领先滞后与预测（RES-017）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

滚动窗口检验的是“关系是否随时间稳定”，不是“模型能否永远预测”。窗口太短，参数被噪声主导；窗口太长，结构变化被平均掉。要看滚动系数路径、样本外误差和断点检验：系数若在某次政策或危机后持续改变，说明旧模型失效；若只是短期跳动，可能仍在正常范围。报告窗口长度、重估频率和交易成本，才能判断结果是否可实施。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。


## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">滚动分析与结构变化：机制链</title>
    <desc id="fig-batch-chain-desc">滚动分析与结构变化 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">滚动分析与结构变化：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">前半段估到 0.54、后</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">半段 0.20 时，全样本…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前半段估到 0.54、</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">后半段 0.20</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">时，全样本斜率</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.34 会掩盖断点；</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">滚动路径、断点检验…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设关</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">系中，前 60…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">关系中，前 60</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月的斜率为 0.60</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，后 60 个月为</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0.10。全样本回归…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 样本 | 120</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月 | | 频率 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">月度 | | 生成斜率…</text>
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
  <figcaption>图 2：滚动分析与结构变化的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">滚动分析与结构变化：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">滚动分析与结构变化：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟断点是外生、突变的；真实结构</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">变化可能渐进、多次，或与波动率变</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">化同时出现。滚动窗口有端点效应，</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">窗口长度和断点日期都会影响结论。…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：趋势非平稳与伪回归（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-016）、领先滞后与预测（RES-017）</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：滚动分析与结构变化的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">滚动分析与结构变化：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">滚动分析与结构变化：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">前半段估到 0.54、后半段</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start"> 0.20 时，全样本斜率…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟断点是外生、突变的；</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">真实结构变化可能渐进、多…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：趋势非平稳与伪回归（RES-01</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">6）、领先滞后与预测（RES-017）。</text>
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
  <figcaption>图 4：滚动分析与结构变化的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 为什么全样本斜率 0.34 低于第一段的 0.54？
2. 滚动相关范围很宽说明什么？
3. 已知断点与未知断点的检验有何区别？
4. 用本文的框架说明「滚动窗口」与「结构变化」之间的因果链，并给出一个可观察指标。
5. 结合《滚动分析与结构变化》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“滚动窗口”的常见误读，用一个反例或数量级估算说明它为什么不成立。
7. **概念迁移。** 把《滚动分析与结构变化》中“滚动窗口”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
8. **来源复核（高阶）。** 在《滚动分析与结构变化》中，核心来源[1]《Tests for Parameter Instability and Structural Change with Unknown Change Point》（Econometrica, 61(4), 821-856）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：趋势非平稳与伪回归（RES-016）、领先滞后与预测（RES-017）。请结合《滚动分析与结构变化》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《滚动分析与结构变化》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《滚动分析与结构变化》的图 1：全样本、前半段与后半段的回归斜率。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 全样本把两段混合，后段接近零的斜率拉低了整体；权重还取决于各段 x 的方差。

**2.** 关系随时间变化；单一全样本相关系数掩盖了不稳定性，窗口选择也会影响看到的结论。

**3.** 已知断点可直接比较分段残差；未知断点需对所有候选日期取最大值，临界值更大、分布非标准。

**8.** 参考答案：来源[1]为 Econometrica, 61(4), 821-856 的《Tests for Parameter Instability and Structural Change with Unknown Change Point》（https://ideas.repec.org/a/ecm/emetrp/v61y1993i4p821-56.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：趋势非平稳与伪回归（RES-016）、领先滞后与预测（RES-017）。结合本文的核心内容：前半段估到 0.54、后半段 0.20 时，全样本斜率 0.34 会掩盖断点；滚动路径、断点检验和样本外预测必须一起报告，并说明窗口与断点如何选择——检验不显著也可能只是功效不足。 作答时还应写出边界或反例：设 120 个月，前 60 月斜率 0.54、后 60 月 0.20，全样本 0.34；已知断点 F(2,116)=2.8、p=0.065，5% 水平不拒绝，10% 水平拒绝。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：前半段估到 0.54、后半段 0.20 时，全样本斜率 0.34 会掩盖断点；滚动路径、断点检验和样本外预测必须一起报告，并说明窗口与断点如何选择——检验不显著也可能只是功效不足。 边界或前提：设 120 个月，前 60 月斜率 0.54、后 60 月 0.20，全样本 0.34；已知断点 F(2,116)=2.8、p=0.065，5% 水平不拒绝，10% 水平拒绝。

**11.** 参考答案：图 1「全样本、前半段与后半段的回归斜率」。图注：图 1：真实斜率在第 60 个月从 0.60 跳到 0.10，而全样本回归给出 0.34——一个在两段都不成立的折中值（零基线，每 0.1 为 18 像素；金色虚线为生成过程真值）。分段估计 0.54 与 0.20 更接近真值；已知断点的 F(2,116) = 2.8（p = 0.065）在 5% 水平未拒绝，24 个月滚动斜率范围 −0.15 至 0.83。数值为教学模拟。

</details>

## 进阶复核提示

作为进阶条目，《RES-018》在复核时应把机制解释与经验证据分开核对：先逐项确认来源（Econometrica, 61(4), 821-856、National Institute of Standards and Technology、OpenStax, Rice University、OpenStax、NIST、OECD）各自支持的主张和统计口径，再对照图表数字与正文表述是否一致，最后检查结论是否越过了样本范围、制度背景和时间窗口的适用边界。复核记录要写明所用来源版本、核对的图表编号以及结论可能失效的条件，便于下一位编辑按同一路径复算；若任一来源或图表更新，应同步修改相应段落并刷新内容摘要。

## 延伸核对

延伸核对时，可把《RES-018》与推荐阅读（RES-013、RES-016、RES-017）以及主题标签（[object Object]、[object Object]、[object Object]、[object Object]）下的文章交叉对照，检查同一机制在不同制度环境下是否得到一致表述，并把发现的差异记入复核记录。

## 学习目标与复核路径

下面把本条目登记的学习目标集中列出，供复习和复核时逐条对照正文、图表与来源；每条目标都应当能在正文中找到对应的解释、例子或数据支撑，而不是只停留在术语记忆。

- 能说明前半段 0.72、后半段 0.06 时全样本 0.43 为何掩盖断点，并用 F 检验复核
- 能交代滚动窗口长度的选择如何改变结论，并同时报告其范围

复核时可按“目标—正文段落—图表或来源”的顺序逐项打勾，遇到无法对应的目标，应回到相应章节补足解释或收窄表述。

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Econometrica, 61(4), 821-856 | 断点未知时检验参数不稳定与结构变化，统计量的渐近分布非标准，因为断点只出现在备择假设下。 |
| [2] National Institute of Standards and Technology | 高 R² 不保证模型拟合良好；残差图是模型验证的主要工具，可检查漂移、非恒定方差和非独立误差。 |
| [3] OpenStax, Rice University | 在观测到的 x 范围内预测属于内插；超出该范围为外推，即使能算出数值也不可靠。 |
| [4] OpenStax | 用于核对本文关于「滚动窗口」与「结构变化」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“CPIA structural policies cluster average (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Proportion of population pushed into poverty (based on the societal poverty line) due to out-of-pocket health expenditure (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Out-of-pocket expenditure (% of current health expenditure)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Out-of-pocket expenditure per capita (current US$)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-018-01"></div>

## 来源

1. Andrews, Donald W. K. “Tests for Parameter Instability and Structural Change with Unknown Change Point.” *Econometrica* 61, no. 4 (1993): 821–856. License unknown. <https://ideas.repec.org/a/ecm/emetrp/v61y1993i4p821-56.html>（访问日期：2026-10-30）
2. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “4.4.4 How can I tell if a model fits my data?” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm>（访问日期：2026-10-30）
3. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *CPIA structural policies cluster average (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.STRC.XQ>（访问日期：2026-12-19）
8. World Bank. *Proportion of population pushed into poverty (based on the societal poverty line) due to out-of-pocket health expenditure (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH_UHC_FH40_PUSHED>（访问日期：2026-12-19）
9. World Bank. *Out-of-pocket expenditure (% of current health expenditure) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.CH.ZS>（访问日期：2026-12-19）
10. World Bank. *Out-of-pocket expenditure per capita (current US$) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.OOPC.PC.CD>（访问日期：2026-12-19）
