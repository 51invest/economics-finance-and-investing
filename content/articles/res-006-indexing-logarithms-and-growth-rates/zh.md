---
lang: zh-CN
title: 指数化对数与增长率
slug: indexing-logarithms-and-growth-rates
summary: 指数把水平换成相对基期的比例，对数把比例换成可相加的变化；增长率、复合年增长率和翻倍时间只有在对口径、对基期一致时才可比较。
---

## 研究问题

同一组数值可读作以某年为 100 的指数、逐期增长率，或取对数后的斜率。若第 0 年指数为 100.00，第 4 年为 146.41，四年总涨幅是 46.41%；按复合增长算每年 10.00%，按对数差算每年 9.53%。本文问：三者各回答什么，何时可互换，何时会误导。范围限于指数与增长率的算术；文中数值均为教学假设。

## 数据

假设年度指数在第 0 年为 100.00，之后每年增长 10.00%。

| 指标 | 定义 | 单位 | 频率 | 期间 | 示例值（假设） | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| 指数 | 基年 = 100，报告期值 ÷ 基期值 × 100 | 指数 | 年 | 第 0–4 年 | 100.00 / 110.00 / 121.00 / 133.10 / 146.41 | 不适用（教学假设） |
| 年增长率 | 相对上一年的百分比变化 | % | 年 | 第 1–4 年 | 10.00 / 10.00 / 10.00 / 10.00 | 不适用（教学假设） |
| 复合年增长率 | 连接首末值的恒定年率 | %/年 | 年 | 第 0–4 年 | 10.00 | 不适用（教学假设） |
| 对数差 | ln(第 4 年 ÷ 第 0 年) | 对数点 | 年 | 第 0–4 年 | 0.3812 | 不适用（教学假设） |

季度实际 GDP 增长率按乘以四折算为年率，且只有实际 GDP 才用于跨期比较——本文的年化口径取自 OpenStax[2]。

## 方法与假设

指数化为 `I_t = 100 × V_t ÷ V_0`，基年指数恒为 100；换基期只改变水平，`I_t = 100 × V_t ÷ V_b`。把两个序列放在一起比较时，先取两者都可得的共同期间，再把两条序列重基到同一时点 = 100；两条线起点相同是重基的结果，不是数据的性质。逐期增长率为 `g_t = V_t ÷ V_{t-1} - 1`；复合年增长率为 `g = (V_T ÷ V_0)^(1/T) - 1`，它假设每年按同一比率复利。对数差为 `ln(V_T) - ln(V_0) = ln(V_T ÷ V_0)`，等于各期 `ln(1+g_t)` 之和；当年增长率较小时 `ln(1+g) ≈ g`，年化值接近几何平均增长率。对数坐标以 `ln(V_t)` 为纵轴：恒定增长是斜率 `ln(1+g)` 的直线；相等纵向距离代表相等比例变化，而非相等绝对增量。翻倍时间由 `ln 2 ÷ ln(1+g)` 给出，常用 70 ÷ 增长率（百分数）近似。以上假设口径、频率和价格基准一致；比较名义值前先用价格指数平减。

价格指数的口径按 OpenStax：把基年一篮子商品的成本设为 100，报告期指数等于报告期成本除以基年成本再乘 100，通胀率为（新值−旧值）÷旧值×100[1]。

## 结果

指数从 100.00 升到 146.41，总涨幅 46.41%，复合年增长率 `(1.4641)^(1/4) - 1 = 10.00%`。对数差 `ln(1.4641) = 0.3812`，年化 `0.3812 ÷ 4 = 0.0953`，即 9.53%；与 10.00% 相差 0.47 个百分点，来自复利与对数近似，增长越大差别越大。以第 2 年为基期，第 0 年指数为 82.64，第 4 年为 121.00；各期水平都变了，但第 4 年对第 0 年的比值与逐期增长率不变，因为换基期等于给所有水平同乘一个常数。按 10.00% 计算，精确翻倍时间为 `ln 2 ÷ ln 1.10 = 7.27` 年，70 规则给出 7.0 年，差 0.27 年。线性坐标上每年增量从 10.00 增至 13.31，显得越来越大；对数坐标上每年增加 0.0953，斜率不变。

<figure>
  <svg role="img" aria-labelledby="fig-log-title fig-log-desc" viewBox="0 0 420 230" width="100%">
    <title id="fig-log-title">等比增长的指数序列看起来上凸</title>
    <desc id="fig-log-desc">零基线折线，横轴第 0 到第 4 年，纵轴指数（每一点一像素）。五点依次为一百、一百一十、一百二十一、一百三十三点一、一百四十六点四一，年增长率都是百分之十。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <polyline points="70,80 140,70 210,59 280,46.9 350,33.6" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="80" r="4.5"></circle>
      <circle cx="140" cy="70" r="4.5"></circle>
      <circle cx="210" cy="59" r="4.5"></circle>
      <circle cx="280" cy="46.9" r="4.5"></circle>
      <circle cx="350" cy="33.6" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">指数（基年 = 100，零基线，每 1 点 = 1 像素）</text>
      <text x="58" y="92">100.00</text>
      <text x="128" y="82">110.00</text>
      <text x="198" y="71">121.00</text>
      <text x="264" y="59">133.10</text>
      <text x="332" y="46">146.41</text>
      <text x="66" y="200">第 0 年</text>
      <text x="206" y="200">第 2 年</text>
      <text x="342" y="200">第 4 年</text>
      <text x="60" y="214">年增长率恒为 10.00%；CAGR = 10.00%</text>
      <text x="60" y="226">对数差 ln(146.41/100) = 0.3812 = 4 × ln(1.10)</text>
    </g>
  </svg>
  <figcaption>图 1：指数 100.00 → 146.41 在零基线上呈上凸曲线，但每年增长率恒为 10.00%，复合年增长率也是 10.00%。曲线弯曲来自&quot;等比增长的绝对增量逐年变大&quot;，而不是增速上升；对数差 0.3812 等于 4 × ln(1.10)，说明按对数刻度这其实是一条直线。数值为教学假设。</figcaption>
</figure>

<figure id="figure-log-axis-line">
  <svg role="img" aria-labelledby="fig-logline-title fig-logline-desc" viewBox="0 0 420 220" width="100%">
    <title id="fig-logline-title">同一组指数在对数纵轴上是一条直线</title>
    <desc id="fig-logline-desc">横轴为第零到第四年，纵轴取自然对数，刻度按指数一百、一百一十、一百二十一、一百三十三点一、一百四十六点四一排列。五个点落在同一条直线上，每年上升同样的纵向距离。</desc>
    <line x1="60" y1="180" x2="380" y2="180" stroke="var(--border)" stroke-width="2"></line>
    <line x1="60" y1="180" x2="60" y2="30" stroke="var(--border)" stroke-width="1"></line>
    <polyline points="70,170 140,137.5 210,105 280,72.5 350,40" fill="none" stroke="var(--accent)" stroke-width="2.5"></polyline>
    <g fill="var(--gold)">
      <circle cx="70" cy="170" r="4.5"></circle><circle cx="140" cy="137.5" r="4.5"></circle><circle cx="210" cy="105" r="4.5"></circle><circle cx="280" cy="72.5" r="4.5"></circle><circle cx="350" cy="40" r="4.5"></circle>
    </g>
    <g fill="var(--muted)" font-size="10.5" font-family="inherit">
      <text x="60" y="18">对数纵轴：等比例变化对应相等纵向距离</text>
      <text x="66" y="186">第 0 年 100.00</text><text x="136" y="154">110.00</text><text x="206" y="122">121.00</text><text x="276" y="90">133.10</text><text x="342" y="58">146.41</text>
      <text x="60" y="206">每段纵向距离 = ln(1.10) ≈ 0.0953；直线斜率恒定</text>
    </g>
  </svg>
  <figcaption>图 2：同一组指数换到对数纵轴。指数 100、110、121、133.10、146.41 按等比例增长，相邻点的纵向距离都等于 ln(1.10) ≈ 0.0953，所以五点落在同一条直线上。线性轴上的“上凸”不是增速加快，而是等比增长的绝对增量在变大。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 稳健性

换基期、起止年份或数据频率，重算指数与复合增长率；对照对数差与简单增长率；名义序列先平减；有断点、口径变化或重新加权时分段计算并记录。结论若只在某一基期或某一段成立，应如实报告。失败条件包括：序列含零或负值（对数无定义）、基期篮子改变、指数重新加权，以及把不同口径的指数直接相接。

自然对数由积分定义，一般底对数满足 log_a z = ln z ÷ ln a，对数差可用来表示比例变化；本文对数变换的口径取自 NIST/SEMATECH 手册[3]。

## 局限

指数水平依赖基期与篮子，不同基期的水平不能直接比较；固定篮子有替代偏差，质量变化和覆盖范围也会影响读数。复合年增长率只连接首末值，掩盖中间波动；同样首末值可对应不同路径。对数差是对称的：上涨 100% 是 +0.693 个对数点，下跌 50% 是 -0.693 个对数点，绝对值相等而符号相反；读者容易把对数变化当成百分比。对数坐标不能显示零或负值，也会压缩大值。数值为假设，不代表任何国家、市场或机构的实际数据。

## 复现

记录序列代码、基期、单位、频率、价格基准、平减指数、公式、软件版本与舍入规则；保留原始值和脚本；用 `1.10^4 = 1.4641`、`ln(1.4641) = 0.3812` 核对；教学假设与观测数据分开标注。

## 结论强度

以上是指标算术与描述性换算：指数上涨 46.41%、复合年增长率为 10.00%、对数年化增长为 9.53%；但不能说增长稳定、可外推或由某一因素造成。复合增长率是连接两点的恒定速率，不是对路径的证明；对数坐标改变的是呈现方式，不是数据本身。

### 决策单：指数化、对数、增长率 怎么放进同一张表

这张研究单先写“问题能否被证伪”。读《指数化对数与增长率》时，把“指数化”“对数”“增长率”分别写成问题、识别策略和可观察结果；三者不闭合，就不要开始收数据。这是研究文，先分清问题、识别策略和可复现结果。

先写指数化的定义和测量：单位、样本、时间窗口、缺失值怎么处理？“把相关关系当成因果关系”常把相关关系写成因果关系；先问这个指标能不能被独立测量，再问它和对数是不是同一层次。

接着写对数与增长率的口径关系：先问它们是不是同一层次、同一单位、同一时点，再看样本、对照组和混淆因素。若没有识别策略，回归系数只是描述，不是因果效应。

RES-006｜然后把正文算例或复现放回同一张表：先抄下原始数值、单位、样本和步骤，按原步骤复算一次，再换一组参数。如果结果只在某一种编码下成立，说明测量比结论更值得写；把数据版本、代码和筛选规则一起留下。

RES-006｜最后写反证：若换样本、换时期或换度量，增长率消失，原来的机制还剩下什么？把失败条件写进研究单，读者才知道这条结论能推广到哪里。

RES-006｜再把样本选择放进来。幸存者偏差、缺失值、口径变更和多重比较都会让显著性虚高；先写数据是怎么进来的，再写模型是怎么选的，最后才写系数和置信区间。

RES-006｜如果只能保留一行，就保留增长率的复现条件：用什么数据、跑什么步骤、得到什么量级。其余解释可以压缩，这一行不能省；它决定读者能不能独立重做这项研究。

RES-006｜这张单子不是一次性作业。每读到一个新数字，就回到“指数化”或“增长率”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

RES-006｜存档时把《指数化对数与增长率》的“指数化”与“增长率”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

RES-006｜来源怎么用：完整出处见文末来源。这条来自Steven A. Greenlaw; David Shapiro; Daniel MacDonald，只支撑方法或定义，不替代你的识别与复现。引用时把作者、标题、年份和访问日期写全，别把二手综述当成原始数据。

## 边界算例：100 到 200 的十年，CAGR 7.18%，翻倍 9.66 年

设值从 100 升到 200，十年复合年增长率=(200÷100)^(1/10)-1=7.18%；对数差 ln(200)-ln(100)=0.693，翻倍时间 ln2÷ln1.0718=9.66 年，70÷7.18≈9.75 年的近似也接近。若只五年，复合年增长率=(2)^(1/5)-1=14.87%，翻倍时间仍是 5 年；同样“翻倍”，年化速度不同。

反转条件是“基期或价格口径改变”：若把基期从 100 改成 150，指数水平变，但增长率不变；若用名义值而不平减，通胀会抬高复合年增长率。边界在于，指数化只改变水平，对数差可相加，复合年增长率假设恒定复利；三者不能互相替代。

以上数字均为教学假设，不是统计数据。

增长率比较还要看口径是否一致。名义与实际上、算术与几何平均、年初与年末基期，都会改变数字；若把不同口径的增长率并列，排序可能失真。先统一价格、基期和复利假设，再谈谁增长更快。

## 关联

- 继续读：单位与量纲：图表里的尺度陷阱（RES-038）、图表与表达：“坐标”与“双轴”的案例研判（RES-054）、图表诚信：双轴、对数刻度、截断纵轴与误导风险（RES-062）。
- 必需先修：数据单位与统计口径（RES-001）。
- 相关与推荐阅读：频率与时间对齐（RES-003）、坐标双轴与误导图表（RES-005）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">指数化对数与增长率：机制链</title>
    <desc id="fig-batch-chain-desc">指数化对数与增长率 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数化对数与增长率：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数把水平换成相对基</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">期的比例，对数把比例…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数把水平换成相对</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">基期的比例，对数把</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">比例换成可相加的变</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">化；增长率、复合年</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">增长率和翻倍时间只…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">研究问题</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：同一组数值</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">可读作以某年为 100…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">研究问题：同一组数</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">值可读作以某年为</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 的指数、逐期</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">增长率，或取对数后</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的斜率。若第 0…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">数据</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设年度指数在第 0</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">年为 100.00，之后每…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设年度指数在第</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">0 年为 100.00，之</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">后每年增长 10.00%</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">。</text>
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
  <figcaption>图 3：指数化对数与增长率的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">指数化对数与增长率：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数化对数与增长率：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数水平依赖基期与篮子，不同基期</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的水平不能直接比较；固定篮子有替</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">代偏差，质量变化和覆盖范围也会影</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">响读数。复合年增长率只连接首末值…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">必需先修：数据单位与统计口径（RES</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">-001）。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：指数化对数与增长率的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">指数化对数与增长率：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">指数化对数与增长率：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数把水平换成相对基期的</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">比例，对数把比例换成可相…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">指数水平依赖基期与篮子，</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">不同基期的水平不能直接比…</text>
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
  <figcaption>图 5：指数化对数与增长率的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-res-006-cpi-index-em-6-zh-t wbf-res-006-cpi-index-em-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-res-006-cpi-index-em-6-zh-t">消费者价格指数（2010=100）：五个新兴经济体（1986—2025）</title>
<desc id="wbf-res-006-cpi-index-em-6-zh-d">世界银行消费者价格指数（2010=100），1986—2025 年五国完整年度序列，共 40 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,197.7 51.7,196.4 61.5,192.9 71.2,188.8 81.0,187.9 90.7,187.0 100.5,185.2 110.2,180.8 119.9,172.4 129.7,165.2 139.4,161.0 149.2,159.5 158.9,159.9 168.7,160.7 178.4,160.5 188.2,160.1 197.9,160.5 207.6,159.9 217.4,157.8 227.1,156.8 236.9,155.8 246.6,152.9 256.4,149.2 266.1,149.7 275.8,147.6 285.6,143.9 295.3,142.0 305.1,140.1 314.8,138.6 324.6,137.5 334.3,136.0 344.1,134.7 353.8,133.1 363.5,130.7 373.3,128.6 383.0,127.8 392.8,126.0 402.5,125.8 412.3,125.6 422.0,125.6"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,204.1 51.7,203.1 61.5,202.0 71.2,201.1 81.0,199.8 90.7,197.6 100.5,195.5 110.2,194.3 119.9,192.1 129.7,189.8 139.4,187.5 149.2,185.5 158.9,181.5 168.7,180.0 178.4,178.5 188.2,177.2 197.9,175.5 207.6,174.0 217.4,172.4 227.1,170.6 236.9,168.0 246.6,165.0 256.4,160.8 266.1,154.9 275.8,147.6 285.6,141.6 295.3,134.6 305.1,126.5 314.8,120.6 324.6,116.0 334.3,111.1 344.1,107.6 353.8,103.4 363.5,99.2 373.3,91.5 383.0,85.1 392.8,76.4 402.5,68.6 412.3,61.3 422.0,57.6"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,215.3 51.7,215.3 61.5,215.3 71.2,215.3 81.0,215.3 90.7,215.3 100.5,215.3 110.2,214.6 119.9,200.4 129.7,190.5 139.4,186.6 149.2,184.6 158.9,183.6 168.7,182.1 178.4,179.8 188.2,177.3 197.9,174.1 207.6,168.1 217.4,164.9 227.1,161.5 236.9,159.2 246.6,157.2 256.4,153.9 266.1,150.9 275.8,147.6 285.6,143.1 295.3,139.3 305.1,134.5 314.8,129.4 324.6,121.7 334.3,113.5 344.1,110.0 353.8,106.1 363.5,102.0 373.3,98.4 383.0,88.7 392.8,76.9 402.5,70.6 412.3,64.3 422.0,56.7"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,209.0 51.7,208.4 61.5,207.8 71.2,207.4 81.0,206.7 90.7,205.9 100.5,205.2 110.2,204.3 119.9,203.3 129.7,202.2 139.4,201.1 149.2,200.3 158.9,191.5 168.7,186.6 178.4,185.5 188.2,182.1 197.9,178.1 207.6,175.6 217.4,173.2 227.1,168.8 236.9,162.7 246.6,159.4 256.4,153.7 266.1,150.9 275.8,147.6 285.6,144.0 295.3,141.0 305.1,136.2 314.8,131.1 324.6,125.8 334.3,122.6 344.1,119.1 353.8,116.0 363.5,113.0 373.3,111.0 383.0,109.4 392.8,105.0 402.5,100.9 412.3,98.4 422.0,96.2"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,214.3 51.7,212.9 61.5,210.1 71.2,209.0 81.0,207.4 90.7,205.6 100.5,204.0 110.2,202.9 119.9,202.1 129.7,197.5 139.4,191.3 149.2,186.4 158.9,181.7 168.7,176.2 178.4,172.5 188.2,169.7 197.9,167.4 207.6,165.3 217.4,162.9 227.1,160.8 236.9,158.9 246.6,156.6 256.4,153.6 266.1,150.3 275.8,147.6 285.6,145.3 295.3,142.5 305.1,139.7 314.8,136.6 324.6,134.5 334.3,132.2 344.1,127.2 353.8,122.9 363.5,119.5 373.3,116.3 383.0,110.6 392.8,102.4 402.5,96.1 412.3,90.5 422.0,85.8"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">253.2 指数（2010=100）</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-18.8 指数（2010=100）</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1986</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2025</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">巴西</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度尼西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">墨西哥</text>
</svg>
  <figcaption>图 6：消费者价格指数（2010=100）：五个新兴经济体（1986—2025）。单位：指数（2010=100）；样本：1986—2025 年5国完整年度序列，共 40 个年度观测（中国、印度、巴西、印度尼西亚、墨西哥）；数据来源：World Bank Open Data（FP.CPI.TOTL），见来源[12]；可复算数据表：docs/data-verification/wb-res-006-cpi-index-em.csv。</figcaption>
</figure>

## 练习

1. 指数从 100.00 升到 146.41，共四年，总涨幅和复合年增长率各是多少？
2. `ln(146.41 ÷ 100)` 是多少？年化对数增长是多少？
3. 年增长率为 10.00% 时，精确翻倍时间与 70 规则估计各是多少？
4. 以第 4 年为基期（=100），第 0 年指数是多少？
5. **来源复核（高阶）。** 在《指数化对数与增长率》中，核心来源[1]《Principles of Economics 3e, 22.1 Tracking Inflation》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
6. **跨文综合（高阶）。** 本文「关联」指出：必需先修：数据单位与统计口径（RES-001）。请结合《指数化对数与增长率》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
7. **概念自测。** 用 2—3 句话解释《指数化对数与增长率》的核心概念，并写出一个前提条件或适用边界。
8. **图表自测。** 读《指数化对数与增长率》的图 1：等比增长的指数序列看起来上凸。请说明它展示的对象、单位或样本，以及一个能从图中读出的关系。
9. **摘要复述（1）。** 用 2—3 句话复述《指数化对数与增长率》的核心问题与结论，并指出一个限制条件。
10. **摘要复述（2）。** 用 2—3 句话复述《指数化对数与增长率》的核心问题与结论，并指出一个限制条件。
11. **摘要复述（3）。** 用 2—3 句话复述《指数化对数与增长率》的核心问题与结论，并指出一个限制条件。

<details>
<summary>参考答案</summary>

**1.** 总涨幅 `146.41 ÷ 100 - 1 = 46.41%`；复合年增长率 `(1.4641)^(1/4) - 1 = 10.00%`。

**2.** `ln(1.4641) = 0.3812`；年化 `0.3812 ÷ 4 = 0.0953 = 9.53%`。

**3.** 精确值 `ln 2 ÷ ln 1.10 = 7.27` 年；70 规则 `70 ÷ 10 = 7.0` 年。

**4.** `100 ÷ 1.4641 = 68.30`。

**5.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 22.1 Tracking Inflation》（https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**6.** 参考答案：必需先修：数据单位与统计口径（RES-001）。结合本文的核心内容：指数把水平换成相对基期的比例，对数把比例换成可相加的变化；增长率、复合年增长率和翻倍时间只有在对口径、对基期一致时才可比较。 作答时还应写出边界或反例：设值从 100 升到 200，十年复合年增长率=(200÷100)^(1/10)-1=7.18%；对数差 ln(200)-ln(100)=0.693，翻倍时间 ln2÷ln1.0718=9.66 年，70÷7.18≈9.75 年的近似也接近。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**7.** 参考答案：指数把水平换成相对基期的比例，对数把比例换成可相加的变化；增长率、复合年增长率和翻倍时间只有在对口径、对基期一致时才可比较。 边界或前提：设值从 100 升到 200，十年复合年增长率=(200÷100)^(1/10)-1=7.18%；对数差 ln(200)-ln(100)=0.693，翻倍时间 ln2÷ln1.0718=9.66 年，70÷7.18≈9.75 年的近似也接近。

**8.** 参考答案：图 1「等比增长的指数序列看起来上凸」。图注：图 1：指数 100.00 → 146.41 在零基线上呈上凸曲线，但每年增长率恒为 10.00%，复合年增长率也是 10.00%。曲线弯曲来自&quot;等比增长的绝对增量逐年变大&quot;，而不是增速上升；对数差 0.3812 等于 4 × ln(1.10)，说明按对数刻度这其实是一条直线。数值为教学假设。

**9.** 参考答案：指数把水平换成相对基期的比例，对数把比例换成可相加的变化；增长率、复合年增长率和翻倍时间只有在对口径、对基期一致时才可比较。

**10.** 参考答案：指数把水平换成相对基期的比例，对数把比例换成可相加的变化；增长率、复合年增长率和翻倍时间只有在对口径、对基期一致时才可比较。

**11.** 参考答案：指数把水平换成相对基期的比例，对数把比例换成可相加的变化；增长率、复合年增长率和翻倍时间只有在对口径、对基期一致时才可比较。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-006-01"></div>

<div data-photo="PH-RES-006-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 价格指数把基年一篮子商品的成本设为 100，报告期指数等于报告期成本除以基年成本再乘 100；通胀率按（新值−旧值）÷旧值×100 计算。 |
| [2] OpenStax | 季度实际 GDP 增长率按乘以四折算为年率；实际 GDP 用于跨期比较。 |
| [3] National Institute of Standards and Technology | 自然对数由积分定义；一般底对数满足 log_a z = ln z ÷ ln a；对数差可用来表示比例变化。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Fertilizer consumption (kilograms per hectare of arable land)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, GIZ/BMZ to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Guinea (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNESCO to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNESCO to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于说明指数化与基期选择：同一指数换基期只会改变刻度，不改变增长率；跨国的指数水平还受各国基期价格与权重影响。 |

## 来源

1. OpenStax. “Principles of Economics 3e, 22.1 Tracking Inflation.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/22-1-tracking-inflation>（访问日期：2026-10-30）
2. OpenStax. “Principles of Economics 3e, 19.3 Tracking Real GDP over Time.” CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/19-3-tracking-real-gdp-over-time>（访问日期：2026-10-30）
3. National Institute of Standards and Technology. “NIST Digital Library of Mathematical Functions, 4.2 Logarithm.” 美国联邦政府作品（公有领域，17 U.S.C. §105）. <https://dlmf.nist.gov/4.2>（访问日期：2026-10-30）
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Fertilizer consumption (kilograms per hectare of arable land) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/AG.CON.FERT.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, GIZ/BMZ to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_ETH.BAS.AID.GIZ>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, UNICEF to Guinea (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_GIN.BAS.AID.ADPP.UNICEF>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, UNESCO to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_KHM.BAS.AID.UNESCO>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to basic education, UNESCO to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.7_LAO.BAS.AID.UNESCO>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator FP.CPI.TOTL: Consumer price index (2010 = 100)*. World Bank. <https://data.worldbank.org/indicator/FP.CPI.TOTL>（访问日期：2026-12-21）
