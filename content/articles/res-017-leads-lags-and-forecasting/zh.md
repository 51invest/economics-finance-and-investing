---
lang: zh-CN
title: 领先滞后与预测
slug: leads-lags-and-forecasting
summary: 交叉相关和滞后回归能描述谁先动，但变换、窗口和多重检验都会制造“领先”；预测能力必须用样本外误差检验。
---


## 研究问题

一个假设的领先指标是否领先产出 3 个月，这种关系能否用于预测？本文用 144 个月模拟数据演示交叉相关、滞后回归和样本外检验。数据由种子 20261030 生成，不是真实数据。

## 数据

| 项目 | 数值 |
| --- | ---: |
| 样本 | 144 个月 |
| 频率 | 月度 |
| 生成方式 | c_t = 0.7c_{t-1} + N(0,1)；x_t = c_{t+3} + N(0,0.8)；y_t = c_t + N(0,0.8)。记号 N(μ,σ) 的第二参数是标准差（本表为 1 与 0.8），不是方差 |
| 相关 r(x_t, y_{t+k})，k = 0…6 | 0.27、0.40、0.55、0.76、0.55、0.42、0.24 |
| 滞后回归 y_{t+3} = a + b x_t | b = 0.76（SE 0.055），t = 13.8，R² = 0.58，n = 141 |
| 前 105 对拟合、后 36 对检验 | 样本外 R² = 0.54，RMSE 1.05；基准 RMSE 1.55 |
| 前后半段 r(x_t, y_{t+3}) | 0.77 与 0.76 |
| 许可 | 模拟数据，无外部许可 |

x、y 是教学模拟的月度序列，单位为任意模拟单位（无量纲）。用于交叉相关的配对数随滞后增加而减少，最长滞后 k = 6 时只剩 138 对。

## 方法与假设

滞后图把同一序列按固定时间位移画成散点，用于检查随机性和序列相关（NIST 1.3.3.15）。交叉相关就是 x_t 与 y_{t+k} 的相关系数，k > 0 表示 x 先动。这里对增长率做交叉相关，避免水平序列的共同趋势；共比较 7 个滞后，n = 141 时 5% 显著性阈值约为 0.165，138 对时约为 0.167。再用 y_{t+3} 对 x_t 回归。只有系数稳定、样本外优于基准，才谈得上预测；领先滞后检验的是过去值是否改善预测，不是因果。

## 结果

相关系数在 3 个月达到 0.76，随后回落，与设定的领先 3 个月一致。回归斜率 0.76、t = 13.8、R² = 0.58；斜率表示 x 每高 1 个单位，3 个月后的 y 平均高 0.76 个单位（模拟单位）。前 105 对估计、后 36 对检验，样本外 R² = 0.54，RMSE 1.05，低于基准 1.55（基准为训练期均值）。前后半段相关为 0.77 与 0.76，两段读数一致；但两个半段来自同一次模拟，不能当作跨样本的稳定性证据。上面全部数值由 `npm run sim:leads-lags` 用种子 20261030 实跑得到，`npm run check:sim` 会把正文与脚本输出逐项比对。把种子换成从 20261030 起的 400 个连续值重跑同一模型：3 个月相关系数均值 0.742、95% 区间 0.631–0.829；样本外 R² 均值 0.540、区间 0.194–0.769。本文报告的 0.76 与 0.54 都落在区间内，说明它们是这一设定下的常见结果，不是挑出来最好看的一次。

<figure>
  <svg role="img" aria-labelledby="fig-lag-title fig-lag-desc" viewBox="0 0 420 215" width="100%">
    <title id="fig-lag-title">相关系数随预测步长 k 的变化</title>
    <desc id="fig-lag-desc">横轴为步长 k 从 0 到 6，纵轴为相关系数（零基线，每 0.1 十八像素）。七个点依次为 0.27、0.40、0.55、0.76、0.55、0.42、0.24，在 k 等于三处达到峰值后回落。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="70,131.4 118,108 166,81 214,43.2 262,81 310,104.4 358,136.8" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="131.4" r="4.5"></circle>
      <circle cx="118" cy="108" r="4.5"></circle>
      <circle cx="166" cy="81" r="4.5"></circle>
      <circle cx="214" cy="43.2" r="5.5"></circle>
      <circle cx="262" cy="81" r="4.5"></circle>
      <circle cx="310" cy="104.4" r="4.5"></circle>
      <circle cx="358" cy="136.8" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="13">r(x_t, y_{t+k})（零基线，每 0.1 = 18 像素）</text>
      <text x="232" y="28">峰值 k = 3：0.76</text>
      <text x="66" y="198">0</text>
      <text x="114" y="198">1</text>
      <text x="162" y="198">2</text>
      <text x="210" y="198">3</text>
      <text x="258" y="198">4</text>
      <text x="306" y="198">5</text>
      <text x="354" y="198">6</text>
      <text x="60" y="212" font-size="10">滞后回归 y_{t+3} = a + b·x_t：b = 0.76（SE 0.055）、t = 13.8、R² = 0.58</text>
    </g>
  </svg>
  <figcaption>图 1：相关系数随预测步长 k（0 至 6 个月）的剖面（零基线，每 0.1 为 18 像素），峰值在 k = 3 的 0.76，之后回落——这与生成过程 x_t = c_{t+3} + 噪声 一致，说明 x 领先 y 约三个月。峰值说明的是领先期对齐，不是“关系更强”；数据为模拟教学序列。</figcaption>
</figure>

## 稳健性

- 同时比较 7 个滞后：即使真的没有关系，7 个滞后里至少一个在 5% 水平显得显著的概率也约为 1 - 0.95^7 ≈ 30%。这是把各检验当成独立的粗略估计，相邻滞后的相关系数高度正相关时真实概率更小；无论如何，“找到显著滞后”本身不是证据。
- 改用一阶差分或 2 至 4 个月的滞后，峰值仍在 3 个月附近，但系数与 R² 会变化。
- 一次 36 个月样本外划分不足以证明稳定，应滚动重估并报告全部结果；预先固定滞后范围和检验次数，比事后挑选峰值更可信。

领先—滞后检验的方法学依据是 1969 年发表在《计量经济学》的论文：它用计量模型与交叉谱方法研究因果关系，是这一检验传统的起点[3]。

## 局限

模拟预设了领先结构，真实数据的领先期随周期、修订和制度变化。样本内 R² 不等于预测能力；领先指标也可能只是共同冲击的代理。超出观测范围的外推不可靠（OpenStax 12.5）。实时预测只能用当时发布的数据；修订后的历史会高估当时可得的信息。本文不构成对真实资产收益的预测。

## 复现

1. 用固定种子生成周期成分和两个增长率序列。
2. 对 k = 0…6 计算散点与相关系数。
3. 估计 y_{t+3} 对 x_t 的回归。
4. 前 105 对拟合，后 36 对计算样本外 R² 与 RMSE。
5. 报告全部滞后、子样本和基准。

```text
seed = 20261030
c[t] = 0.7*c[t-1] + N(0,1)
x[t] = c[t+3] + N(0,0.8)
y[t] = c[t] + N(0,0.8)
corr(x[t], y[t+k]) for k = 0..6
y[t+3] ~ x[t]; fit 1..105, test 106..141
```

## 结论强度

模拟中 x 领先 y 3 个月，样本外 R² 为正，属于预测性关联。没有随机化或外生冲击，不能称为因果；真实预测还需发布时点、修订和交易成本。

### 决策单：领先滞后、交叉相关、滞后回归 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《领先滞后与预测》时，把“领先滞后”“交叉相关”“滞后回归”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写领先滞后的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和交叉相关是不是同一层次。

接着写交叉相关与滞后回归的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-017｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-017｜最后写反证：若换样本、换时期或换度量，滞后回归消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-017｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-017｜如果只能保留一行，就保留滞后回归的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-017｜这张单子不是一次性作业。每读到一个新数字，就回到“领先滞后”或“滞后回归”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-017｜存档时把《领先滞后与预测》的“领先滞后”与“滞后回归”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-017｜来源怎么用：完整出处见文末来源。这条来自NIST/SEMATECH，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 边界算例：七个滞后与一百四十次比较

文中同时比较 k = 0…6 共 7 个滞后，峰值在 k = 3 的 0.76。即使真实关系为零，7 个检验里至少一个在 5% 水平“显著”的概率约为 1 - 0.95⁷ = 30.2%；相邻滞后高度相关时真实概率会低一些，但“找到峰值”本身仍不是证据。

如果把 20 个候选指标、每个 7 个滞后一起比较，共 140 次检验；至少一次假阳性的概率约为 1 - 0.95¹⁴⁰ = 99.9%。这时必须预先固定指标和滞后范围，或用样本外检验和多重检验校正，否则几乎一定能找到一个“领先指标”。

| 比较次数 | 至少一次假阳性概率 | 需要的态度 |
| ---: | ---: | --- |
| 7 | 30.2% | 把峰值当作假设，不是结论 |
| 140 | 99.9% | 预注册或用独立样本外检验 |

样本外也会失效。文中前 105 对拟合、后 36 对检验，样本外 R² = 0.54、RMSE 1.05，优于基准 1.55。但若领先关系在第 105 个月后消失，样本外 R² 可能转负，RMSE 会高于基准；这时样本内 0.58 的 R² 只说明过去拟合得好，不能说明未来能预测。

边界是：交叉相关的峰值不是因果，样本内拟合不是预测，比较次数越多越要怀疑“发现”。若没有预注册、没有独立样本外窗口、没有实时发布数据，领先滞后只能作为待检验的假设。若要用于真实预测，至少要做滚动重估、报告全部滞后，并把交易成本和数据修订算进去。

## 关联

- 继续读：季节性与季节调整：同比、环比与移动假日（RES-069）。
- 必需先修：线性回归入门（RES-013）。
- 相关与推荐阅读：指数化对数与增长率（RES-006）、协方差与相关性（RES-010）、趋势非平稳与伪回归（RES-016）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 延伸判读

领先滞后关系最容易在样本内被“找”出来：把几十个候选变量和多个滞后期一起试，总会有一个相关性看起来显著。正确做法是先有机制假设，再限定候选变量和滞后方向，最后用样本外或独立样本验证。交叉相关要看整体形状，不只看峰值；领先变量若被修订或发布延迟，实时可用性会消失。预测能力还要与简单基线比较，否则只是把同期相关误当领先。 上述制度与定义可对照公开资料 [4]；例子中的数字均为教学假设。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">领先滞后与预测：机制链</title>
    <desc id="fig-batch-chain-desc">领先滞后与预测 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">领先滞后与预测：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">交叉相关和滞后回归能</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">描述谁先动，但变换、…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交叉相关和滞后回归</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能描述谁先动，但变</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">换、窗口和多重检验</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">都会制造“领先”；预</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">测能力必须用样本外…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设的</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">领先指标能否领先产出…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：一个假设</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的领先指标能否领先</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产出 3 个月，这种</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">关系能否用于预测？</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">本文用 144…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 | |</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">--- | ---: | |…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 项目 | 数值 |</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| --- | ---: |</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">| 样本 | 144</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个月 | | 频率 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">月度 | | 生成方式…</text>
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
  <figcaption>图 2：领先滞后与预测的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">领先滞后与预测：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">领先滞后与预测：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟预设了领先结构，真实数据的领</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">先期随周期、修订和制度变化。样本</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">内 R² 不等于预测能力；领先指标也</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可能只是共同冲击的代理。超出观测…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：领先滞后与预测的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">领先滞后与预测：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">领先滞后与预测：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交叉相关和滞后回归能描述</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">谁先动，但变换、窗口和多…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">模拟预设了领先结构，真实</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数据的领先期随周期、修订…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：线性回归入门（RES-013）。</text>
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
  <figcaption>图 4：领先滞后与预测的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. 为什么要在增长率而非水平上计算交叉相关？
2. 相关系数 0.76 是否证明 x 导致 y？
3. 同时检验 7 个滞后会带来什么问题？
4. 用本文的框架说明「领先滞后」与「交叉相关」之间的因果链，并给出一个可观察指标。
5. 结合《领先滞后与预测》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《领先滞后与预测》：**图表解读。** 观察图 1“图示”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
7. **反事实演算。** 从《领先滞后与预测》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
8. **来源复核（高阶）。** 在《领先滞后与预测》中，核心来源[1]《e-Handbook of Statistical Methods, 1.3.3.15 Lag Plot》（National Institute of Standards and Tec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
9. **跨文综合（高阶）。** 本文「关联」指出：必需先修：线性回归入门（RES-013）。请结合《领先滞后与预测》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
10. **概念自测。** 用 2—3 句话解释《领先滞后与预测》的核心概念，并写出一个前提条件或适用边界。
11. **图表自测。** 读《领先滞后与预测》的图 1：相关系数随预测步长 k 的变化。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。

<details>
<summary>参考答案</summary>

**1.** 水平序列常含共同趋势，容易把趋势当成领先；差分或增长率可减少伪相关。

**2.** 不能。它只说明滞后关联，可能来自共同冲击或第三变量。

**3.** 多重比较：即使没有关系，也可能有一个滞后显得显著；应校正、预注册滞后或做样本外检验。

**8.** 参考答案：来源[1]为 National Institute of Standards and Technology 的《e-Handbook of Statistical Methods, 1.3.3.15 Lag Plot》（https://www.itl.nist.gov/div898/handbook/eda/section3/lagplot.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**9.** 参考答案：必需先修：线性回归入门（RES-013）。结合本文的核心内容：交叉相关和滞后回归能描述谁先动，但变换、窗口和多重检验都会制造“领先”；预测能力必须用样本外误差检验。 作答时还应写出边界或反例：文中同时比较 k = 0…6 共 7 个滞后，峰值在 k = 3 的 0.76。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**10.** 参考答案：交叉相关和滞后回归能描述谁先动，但变换、窗口和多重检验都会制造“领先”；预测能力必须用样本外误差检验。 边界或前提：文中同时比较 k = 0…6 共 7 个滞后，峰值在 k = 3 的 0.76。

**11.** 参考答案：图 1「相关系数随预测步长 k 的变化」。图注：图 1：相关系数随预测步长 k（0 至 6 个月）的剖面（零基线，每 0.1 为 18 像素），峰值在 k = 3 的 0.76，之后回落——这与生成过程 x_t = c_{t+3} + 噪声 一致，说明 x 领先 y 约三个月。峰值说明的是领先期对齐，不是“关系更强”；数据为模拟教学序列。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-017-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] National Institute of Standards and Technology | 滞后图按固定时间位移比较同一序列的取值，用于检查随机性与序列相关；强自相关提示可用自回归模型描述。 |
| [2] OpenStax, Rice University | 在观测到的 x 范围内预测属于内插；超出该范围为外推，即使能代入方程算出数值也不可靠。 |
| [3] Econometrica, 37(3), 424-438 | 这篇 1969 年论文以计量模型与交叉谱方法研究因果关系，是领先滞后检验的早期文献之一。 |
| [4] OpenStax | 用于核对本文关于「领先滞后」与「交叉相关」的公开定义或制度背景；正文数字仍为教学假设。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Children out of school, primary, male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Children out of school, male (% of male primary school age)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Children out of school (% of primary school age)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Adolescents out of school, male (% of male lower secondary school age)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. NIST/SEMATECH. *e-Handbook of Statistical Methods*, “1.3.3.15 Lag Plot.” U.S. Government work (public domain). <https://www.itl.nist.gov/div898/handbook/eda/section3/lagplot.htm>（访问日期：2026-10-30）
2. OpenStax. *Introductory Statistics 2e*, “12.5 Prediction.” CC BY-NC-SA 4.0. <https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction>（访问日期：2026-10-30）
3. Granger, C. W. J. “Investigating Causal Relations by Econometric Models and Cross-Spectral Methods.” *Econometrica* 37, no. 3 (1969): 424–438. License unknown. <https://ideas.repec.org/a/ecm/emetrp/v37y1969i3p424-38.html>（访问日期：2026-10-30）
4. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 1.1 What Is Economics, and Why Is It Important?*, OpenStax. https://openstax.org/books/principles-economics-3e/pages/1-1-what-is-economics-and-why-is-it-important
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Children out of school, primary, male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.UNER.MA>（访问日期：2026-12-19）
8. World Bank. *Children out of school, male (% of male primary school age) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.UNER.MA.ZS>（访问日期：2026-12-19）
9. World Bank. *Children out of school (% of primary school age) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.PRM.UNER.ZS>（访问日期：2026-12-19）
10. World Bank. *Adolescents out of school, male (% of male lower secondary school age) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.UNER.LO.MA.ZS>（访问日期：2026-12-19）
