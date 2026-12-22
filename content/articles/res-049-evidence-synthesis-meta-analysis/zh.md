---
title: 证据综合、元分析与研究合并
slug: evidence-synthesis-meta-analysis
summary: 元分析不是把一堆论文的结论取平均，而是把问题、效应量、样本、偏差和异质性放到同一张表上，判断“平均效应”是否值得相信。
lang: zh-CN
---

## 问题与范围

一篇论文的结论往往被媒体放大成“研究证明”。但单一研究样本小、口径不同、选择偏差多，结论可能只是噪声。证据综合（evidence synthesis）要做的，不是找一篇“最权威”的论文，而是系统检索、筛选、编码、加权和检验异质性，最后给出一个带不确定性和适用边界的结论。元分析（meta-analysis）是其中一种定量合并方法，不是证据综合的全部。

本文按 PICO 问题、检索筛选、效应量、权重模型、异质性、发表偏差和适用边界七步走。重点不是教软件操作，而是让读者看懂一张 forest plot（森林图）为什么把某些研究权重大、为什么“平均效应显著”仍可能不可信。所有数值都是教学假设，不是对任何真实文献的复制。

## 从 PICO 开始

一个问题如果不能写成 PICO，就很难做证据综合。**P** 是人群/对象，**I** 是干预/暴露，**C** 是比较对象，**O** 是结果指标。比如“某职业培训对低收入青年就业率的影响”，P 是 18—24 岁低收入青年，I 是 8 周培训，C 是无培训或 placebo，O 是 12 个月后的正式就业率。若问题写成“培训有没有用”，结果指标可以有一百种，检索和合并就失去边界。

PICO 之后要写**纳入/排除标准**：研究设计（随机实验、准实验、观察研究）、时间窗口、地理范围、语言、出版类型、结果测量方式。标准必须在检索前写下，不能看到结果后再改。否则就是“先射箭再画靶”。

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-zh-1-title fig-res-049-evidence-synthesis-meta-analysis-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-zh-1-title">PICO、检索、编码与合并的证据综合流程（教学示意）</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-zh-1-desc">PICO、检索、编码与合并的证据综合流程（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="40" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">四个核算节点</text>
    <rect x="16" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="64" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">PICO</text>
    <line x1="112" y1="151" x2="126" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="126" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="174" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">检索筛选</text>
    <line x1="222" y1="151" x2="236" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="236" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="284" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">编码</text>
    <line x1="332" y1="151" x2="346" y2="151" stroke="currentColor" stroke-width="1.4"></line>
    <rect x="346" y="120" width="96" height="62" rx="9" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="394" y="155" font-size="10.5" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">合并/评级</text>
    <text x="230" y="238" font-size="9.5" font-weight="500" fill="var(--muted)" text-anchor="middle" font-family="inherit">箭头表示核算顺序，不代表因果</text>
  </svg>
  <figcaption>图 1：PICO、检索、编码与合并的证据综合流程（教学示意）。</figcaption>
</figure>

## 检索、筛选与编码

检索要至少覆盖三类来源：数据库（Web of Science、Scopus、PubMed、CNKI 等）、灰色文献（工作论文、政府报告、学位论文）和参考文献追溯。只搜英文期刊会漏掉本地政策评估；只搜已发表论文会高估效应，因为负面结果更难发表。

筛选通常分两步：先读标题/摘要，再读全文。每一步都要记录排除原因和数量，最后画 PRISMA 流程图。两个人独立筛选并计算一致率，分歧由第三人裁定；单人筛选至少要做一次抽样复核。

编码表要提前设计：样本规模、对象特征、干预强度、对照类型、结果定义、随访时长、效应量、标准误、调整变量、研究质量。编码不是抄摘要，而是把每篇研究翻译成可比较的数。编码错误比统计模型错误更常见，也更难修。

## 效应量与权重

不同研究的结果指标不同：有的报告均值差，有的报告标准化均值差（SMD），有的报告风险比（RR）或优势比（OR）。合并前要统一到同一效应量尺度。连续变量常用 Hedges' g，二分类变量常用 RR 或 OR；转换公式要写清，不能把 OR 直接当 RR。

权重取决于精度。固定效应模型按 1/方差加权：样本越大、标准误越小，权重越高。随机效应模型在固定权重上再加一个研究间方差 τ²，让大研究和小研究更均衡。固定效应回答“这些研究是否共享一个真效应”；随机效应回答“这些研究来自一个效应分布，平均是多少”。问题不同，模型不同，不能只看哪个结果更显著。

## 异质性与发表偏差

异质性（heterogeneity）是元分析的核心，不是附属品。Q 检验判断观察到的差异是否超过抽样误差；I² 表示总变异中由研究间差异解释的比例。I²=0 表示很一致，I²=50% 表示中等，I²=75% 以上表示高异质。高异质时，合并一个“平均效应”可能没有意义，应该做亚组分析或叙事综合。

发表偏差是另一个陷阱。显著结果更容易发表，导致合并效应偏高。漏斗图（funnel plot）把效应量对精度作图，样本小、效应大的研究应散在底部两侧；若明显不对称，可能存在发表偏差。但漏斗图在异质性高、研究少时不可靠，Egger 检验也只能作为线索，不是判决。

## 数值算例

假设三项教学研究，效应量分别为 0.20、0.35、0.50，标准误为 0.10、0.12、0.15。固定效应权重为 1/SE²：100、69.44、44.44，权重和 213.88。加权平均为（100×0.20+69.44×0.35+44.44×0.50）/213.88=（20+24.30+22.22）/213.88=0.311。

Q 值为各研究对加权平均的偏差平方乘权重：100×(0.20-0.311)²=1.23；69.44×(0.35-0.311)²=0.104；44.44×(0.50-0.311)²=1.59；合计 2.92。自由度 df=3-1=2。Q=2.92 小于临界值约 5.99，不能拒绝“同质”假设；I²=max(0,(2.92-2)/2.92)=31.5%，属于低到中等异质。这个例子说明：效应量从 0.20 到 0.50 看起来差很多，但在这些标准误下，抽样误差可以解释一部分差异。

若把第三项标准误改为 0.05，权重变为 400，Q 值会大幅上升，I² 也会升高。样本更精确的研究如果结论不同，异质性更值得警惕，而不是被“大样本”自动压平。元分析不是“谁样本大谁说了算”，而是“谁精确谁权重高，同时看研究间差异是否真实”。

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-zh-2-title fig-res-049-evidence-synthesis-meta-analysis-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-zh-2-title">三项研究的固定效应权重：100、69.4、44.4（教学假设）</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-zh-2-desc">三项研究的固定效应权重：100、69.4、44.4（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">数值对照（教学假设）</text>
    <line x1="40" y1="232" x2="430" y2="232" stroke="var(--border)" stroke-width="1.2"></line>
    <rect x="63" y="172" width="56" height="60" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="91" y="165" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">100权重</text>
    <text x="91" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究1</text>
    <rect x="153" y="190.36" width="56" height="41.64" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="181" y="183.36" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">69.4权重</text>
    <text x="181" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究2</text>
    <rect x="243" y="205.36" width="56" height="26.64" rx="4" fill="currentColor" opacity=".82"></rect>
    <text x="271" y="198.36" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">44.4权重</text>
    <text x="271" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究3</text>
    <rect x="333" y="103.66" width="56" height="128.34" rx="4" fill="currentColor" opacity=".55"></rect>
    <text x="361" y="96.66" font-size="9.5" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">213.9权重</text>
    <text x="361" y="252" font-size="9" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">合计</text>
  </svg>
  <figcaption>图 2：三项研究的固定效应权重：100、69.4、44.4（教学假设）。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-zh-3-title fig-res-049-evidence-synthesis-meta-analysis-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-zh-3-title">三项研究的效应量与加权平均 0.311（教学假设）</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-zh-3-desc">三项研究的效应量与加权平均 0.311（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">路径与阈值（教学假设）</text>
    <line x1="44" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.2"></line>
    <line x1="50" y1="180" x2="170" y2="142.5" stroke="currentColor" stroke-width="2"></line>
    <line x1="170" y1="142.5" x2="290" y2="105" stroke="currentColor" stroke-width="2"></line>
    <line x1="290" y1="105" x2="410" y2="152.25" stroke="currentColor" stroke-width="2"></line>
    <circle cx="50" cy="180" r="3.4" fill="currentColor"></circle>
    <text x="50" y="170" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.2效应量</text>
    <text x="50" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究1</text>
    <circle cx="170" cy="142.5" r="3.4" fill="currentColor"></circle>
    <text x="170" y="132.5" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.35效应量</text>
    <text x="170" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究2</text>
    <circle cx="290" cy="105" r="3.4" fill="currentColor"></circle>
    <text x="290" y="95" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.5效应量</text>
    <text x="290" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究3</text>
    <circle cx="410" cy="152.25" r="3.4" fill="currentColor"></circle>
    <text x="410" y="142.25" font-size="9" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0.311效应量</text>
    <text x="410" y="252" font-size="8.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">合并</text>
  </svg>
  <figcaption>图 3：三项研究的效应量与加权平均 0.311（教学假设）。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-zh-4-title fig-res-049-evidence-synthesis-meta-analysis-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-zh-4-title">效应量、标准误与固定效应权重（教学假设）</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-zh-4-desc">效应量、标准误与固定效应权重（教学假设）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="38" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">关键数字表（教学假设）</text>
    <rect x="20" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="90" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">研究</text>
    <rect x="170" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="240" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">效应</text>
    <rect x="320" y="62" width="140" height="38" rx="4" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="390" y="86" font-size="9.6" font-weight="700" fill="var(--text)" text-anchor="middle" font-family="inherit">标准误</text>
    <rect x="20" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究1</text>
    <rect x="170" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.20</text>
    <rect x="320" y="108" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="132" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.10</text>
    <rect x="20" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究2</text>
    <rect x="170" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.35</text>
    <rect x="320" y="154" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="178" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.12</text>
    <rect x="20" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="90" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">研究3</text>
    <rect x="170" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="240" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.50</text>
    <rect x="320" y="200" width="140" height="38" rx="4" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="390" y="224" font-size="9.6" font-weight="500" fill="var(--text)" text-anchor="middle" font-family="inherit">0.15</text>
  </svg>
  <figcaption>图 4：效应量、标准误与固定效应权重（教学假设）。</figcaption>
</figure>

## 数据口径

口径一：效应量要统一方向和尺度。SMD、RR、OR 不能混用；OR 不能直接当 RR，事件率高于 20% 时差异更明显。每项研究的编码要写清对照组、时间窗和结果定义。

口径二：权重、模型和异质性要一起报。固定效应按 1/SE² 加权，三项 SE=0.10/0.12/0.15 的权重是 100/69.4/44.4；Q=2.92、df=2 时 I² 约 31.5%，换随机效应模型结果会变。

口径三：发表偏差要写检索范围、灰色文献和检验力。研究少于 10 项时，漏斗图和 Egger 检验不足以确诊；阴性结果未发表、结局未预注册，仍会让汇总效应偏高。

口径四：报告要留复现包。检索式、筛选表、编码表、效应量转换、权重、模型和敏感性分析都要可复算；只给一张森林图，读者无法判断 0.311 是数据结果还是分析者选择的结果。

## 边界与反例

第一，**不能把不同问题合并**。把“职业培训对就业”和“职业培训对工资”的研究放在一个池子里，平均效应没有意义。PICO 必须先统一。

第二，**不能只看显著性**。一个效应 0.05 但在大样本下显著，政策价值可能很小；一个效应 0.30 但标准误大，可能证据不足。报告要同时给效应量、置信区间和临床/政策意义。

第三，**不能忽略研究质量**。随机实验和观察研究、预注册和事后分析、同行评审和工作论文，证据等级不同。质量评级（如 GRADE）要进入结论，不是附录。

第四，**不能把 I² 当成绝对阈值**。I² 受样本量和研究数影响；研究少时 I² 不稳定。异质性要看方向、来源和亚组，而不是只看一个百分比。

第五，**不能只用漏斗图判断发表偏差**。研究少于 10 项时，漏斗图检验功效很低；Egger 检验也容易受异质性影响。更稳妥的是预注册、检索灰色文献、做 trim-and-fill 敏感性分析，并披露不能排除的偏差。

第六，**元分析不是永久结论**。新研究、新数据和新方法会改变结果；证据综合要注明检索日期和更新计划。把一次元分析当成“最终答案”，和把一篇论文当成真理一样危险。

<figure>
  <svg role="img" aria-labelledby="fig-res-049-evidence-synthesis-meta-analysis-zh-5-title fig-res-049-evidence-synthesis-meta-analysis-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-049-evidence-synthesis-meta-analysis-zh-5-title">异质性与研究数量组合下的合并策略（教学示意）</title>
    <desc id="fig-res-049-evidence-synthesis-meta-analysis-zh-5-desc">异质性与研究数量组合下的合并策略（教学示意）。图中数字为教学假设，不是真实统计。</desc>
<text x="230" y="36" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">二维判断矩阵（教学示意）</text>
    <rect x="88" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">可合并</text>
    <rect x="88" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="173" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">亚组</text>
    <rect x="268" y="76" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="124" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">叙事综合</text>
    <rect x="268" y="174" width="170" height="88" rx="6" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="353" y="222" font-size="10" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">不合并</text>
    <text x="44" y="118" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">异质性低</text>
    <text x="44" y="216" font-size="9" font-weight="600" fill="var(--text)" text-anchor="start" font-family="inherit">异质性高</text>
    <text x="173" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">研究多</text>
    <text x="353" y="62" font-size="9" font-weight="600" fill="var(--text)" text-anchor="middle" font-family="inherit">研究少</text>
  </svg>
  <figcaption>图 5：异质性与研究数量组合下的合并策略（教学示意）。</figcaption>
</figure>

补充边界一：元分析不是把结论取平均。它先定义问题、检索、筛选、编码，再按标准误加权；三项研究 SE=0.10/0.12/0.15 的固定权重是 100/69.4/44.4，效应 0.20/0.35/0.50 的加权平均约 0.311，换一种模型就会变。

补充边界二：异质性不是噪音。Q=2.92、df=2 时 I² 约 31.5%，属于低到中等；若 Q=12、df=2，I² 约 83%，此时合并一个平均值会掩盖研究对象、剂量和结局的差异。

补充边界三：发表偏差不能靠漏斗图确诊。研究少于 10 项时，漏斗图和 Egger 检验的检验力不足；阴性结果未发表、结局未预注册、分析路径未披露，都会让效应量偏高。

补充边界四：GRADE 评的是证据信心，不是效应大小。偏倚风险、不一致、间接性、不精确和发表偏差五个维度可以降级；观察性研究起始等级更低。元分析可以算出 0.311，但不能替读者决定这个效应是否值得行动。

## 一页清单

- 先写 PICO、纳入/排除标准和结果指标，再开始检索。
- 检索数据库、灰色文献和参考文献追溯；记录排除原因与数量。
- 用 PRISMA 流程图报告筛选过程；双人筛选或抽样复核。
- 统一效应量，写清转换公式；固定/随机效应模型按问题选择。
- 报告 Q、I²、τ² 和亚组分析，不只报一个平均效应。
- 检查发表偏差：漏斗图、Egger、trim-and-fill 和灰色文献。
- 用 GRADE 或类似框架评证据等级；结论写清适用人群和边界。
- 所有教学数字标注“假设”，不冒充真实文献结果。

- 把检索式、筛选表、编码表和敏感性分析放进复现包，确保第三方能重算 0.311。
- 结论写成“在什么人群、什么剂量、什么结局下”成立，不写“研究证明有效”。
- 对少于 10 项研究的合成，明确写“检验力不足”，不把漏斗图对称当作无偏证据。
- 报告纳入研究的样本重叠和多重发表，避免同一批参与者被重复加权。
- 若多篇研究使用同一 cohort，必须在敏感性分析中剔除或降权，不能当作独立证据重复计数；这一条要写进报告脚注，并在复核时重算三遍。
## 常见误读

误读一：元分析样本越多越好。把不同问题、剂量和结局的研究硬合并，样本越大，偏倚越精确；先看 PICO 和纳入标准，再看数量。

误读二：I² 高就不能合并。高异质说明平均值的解释力弱，不是禁止合成；可以用 subgroup、meta-regression 或只做叙事综合，但必须说明为什么。

误读三：漏斗图对称就没有发表偏差。漏斗图和 Egger 检验在少于 10 项研究时检验力不足；阴性结果未发表、结局未预注册，仍会让效应量偏高。

误读四：元分析的平均效应可以直接变成政策。0.311 是加权平均，不是任何人群的因果效应；外推要看研究对象、实施质量和剂量，GRADE 评的是证据信心。

误读五：研究数量越多，证据越强。十项设计糟糕、样本重叠的研究，不如三项预注册、口径一致的研究；信息量取决于偏倚风险、独立性和结局一致性，不是 PDF 数量。,误读六：GRADE 低就说明效应小。GRADE 评的是对效应估计的信心，不是效应值本身；一个效应很大但偏倚风险高的研究，仍可能被评为低信心。

## 练习

1. 把“职业培训是否提高就业”写成 PICO，并指定一个结果指标。
2. 写出至少四条纳入/排除标准，说明为什么必须在检索前定下。
3. 列出数据库、灰色文献和参考文献追溯三类来源，各举一个例子。
4. 说明 SMD、RR 和 OR 的适用场景，为什么不能把 OR 直接当 RR。
5. 三项研究 SE=0.10/0.12/0.15，计算固定效应权重 1/SE²。
6. 用效应 0.20/0.35/0.50 与上面的权重，计算加权平均。
7. 计算 Q=2.92、df=2 时的 I²，并解释它属于低、中还是高异质。
8. 高异质时，为什么“合并一个平均值”可能没有意义？给出两种替代做法。
9. 漏斗图和 Egger 检验各有什么局限？研究少于 10 项时尤其要注意什么？
10. 列出 GRADE 五个降级维度，并说明它评的是证据信心还是效应大小。
11. 软件默认随机效应或固定效应会改变结论，设计一个三模型敏感性表。
12. 用一段话说明：元分析不是把论文结论取平均，而是可复现的证据审计。
13. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“证据综合”相关来源是否真的支持原句，一项查反事实是否可证伪。
14. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《证据综合、元分析与研究合并》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
15. **来源复核（高阶）。** 在《证据综合、元分析与研究合并》中，核心来源[1]《Cochrane Handbook for Systematic Reviews of Interventions》（Cochrane）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
16. **跨文综合（高阶）。** 本文「关联」指出：先修：RES-035 多源测量的三角验证：卫星、文本与行政数据。请结合《证据综合、元分析与研究合并》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**15.** 参考答案：来源[1]为 Cochrane 的《Cochrane Handbook for Systematic Reviews of Interventions》（https://training.cochrane.org/handbook，访问日期 2026-11-25），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**16.** 参考答案：先修：RES-035 多源测量的三角验证：卫星、文本与行政数据。结合本文的核心内容：元分析不是把一堆论文的结论取平均，而是把问题、效应量、样本、偏差和异质性放到同一张表上，判断“平均效应”是否值得相信。 作答时还应写出边界或反例：第二，不能只看显著性。一个效应 0.05 但在大样本下显著，政策价值可能很小；一个效应 0.30 但标准误大，可能证据不足。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 关联

- 先修：RES-035 多源测量的三角验证：卫星、文本与行政数据
- 延伸：RES-044 一篇论文的复现：从摘要到代码

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Cochrane | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [2] PRISMA | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [3] GRADE | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [4] Campbell Collaboration | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [5] Wiley | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [6] PLOS Medicine | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [7] CRAN | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [8] NIH | 用于核对本文的制度、数据或方法入口；正文中的教学推演与来源事实分开标注。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“PASEC in Côte d'Ivoire, CP2 and CM1, French and Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ethiopia, grade 12, English, optimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“PISA in Georgia, grade 9, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-049-01"></div>

## 来源

1. Cochrane. *Cochrane Handbook for Systematic Reviews of Interventions*. <https://training.cochrane.org/handbook>（访问日期：2026-11-25）
2. PRISMA. *Preferred Reporting Items for Systematic Reviews and Meta-Analyses*. <https://www.prisma-statement.org/>（访问日期：2026-11-25）
3. GRADE Working Group. *Grading of Recommendations Assessment, Development and Evaluation*. <https://www.gradeworkinggroup.org/>（访问日期：2026-11-25）
4. Campbell Collaboration. *Systematic reviews and evidence synthesis*. <https://www.campbellcollaboration.org/>（访问日期：2026-11-25）
5. Borenstein, M. et al. *Introduction to Meta-Analysis*. <https://www.wiley.com/>（访问日期：2026-11-25）
6. Ioannidis, J. P. A. *Why most published research findings are false*. <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1182327/>（访问日期：2026-11-25）
7. R Foundation. *metafor package for meta-analysis*. <https://cran.r-project.org/package=metafor>（访问日期：2026-11-25）
8. National Institutes of Health. *Evidence-based research resources*. <https://www.nih.gov/>（访问日期：2026-11-25）
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.6_VNM.LEAR.TEST.5.MAT6>（访问日期：2026-12-19）
10. World Bank. *PASEC in Côte d'Ivoire, CP2 and CM1, French and Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_CIV.PASEC.PRI.FRE.MAT>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Ethiopia, grade 12, English, optimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_ETH.LEAR.TEST.12.ENG.OPT>（访问日期：2026-12-19）
12. World Bank. *PISA in Georgia, grade 9, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_GEO.PISA.9.MAT.MEAN>（访问日期：2026-12-19）
