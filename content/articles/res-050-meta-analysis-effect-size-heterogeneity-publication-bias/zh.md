---
lang: zh-CN
title: 元分析与研究综合：效应量、异质性与发表偏差
slug: meta-analysis-effect-size-heterogeneity-publication-bias
summary: 元分析不是把论文数量相加，而是把可比的效应量按精度加权，并同时报告异质性、偏倚与证据确定性。
---

## 问题与范围

**元分析**（meta-analysis）是把多篇研究的结果转换成同一种效应量，再按样本精度加权合成，并估计研究之间的差异是否超出随机误差。它回答的不是“有几篇论文支持某个结论”，而是“在可比的条件下，效应有多大、有多确定、在哪些人群或制度里会变”。

本文只讨论定量综合的五个环节：效应量、权重、异质性、发表偏差和证据确定性。它不替代单篇研究的设计审查，也不把观察性研究与随机试验混成同一个证据等级。文中的数字是教学算例，不是某一篇综述的复算结果。

## 直觉：五篇论文不等于五个结论

假设五种研究都问“某项培训是否提高收入”，但样本从 120 人到 2,000 人不等。小样本的估计更粗糙，大样本的估计更精确；如果直接把五个效应量取平均，等于给一个 120 人的研究和一个 2,000 人的研究相同话语权。元分析的第一课，就是**按精度加权**，而不是按论文数量投票。

第二课是区分“同一个问题”和“同一个名字”。五项研究可能都写“培训”，但一项是六周技能课，一项是两年学徒制，一项只给求职补贴。把它们硬合成一个数，会得到一个看似精确、实际上混合了不同机制的平均值。合成之前必须先做**可比性判断**：结果变量、对照、时间窗和人群是否足够接近。

第三课是承认差异。即使每项研究都无偏，真实效应也可能因制度、剂量和执行质量不同而不同。元分析因此同时报告一个“平均效应”和一个“差异有多大”。只报平均、不报差异，等于把异质性藏进一个漂亮的小数点里。

## 正式表达：从效应量到合并估计

连续结果常用**标准化均值差**（standardized mean difference, SMD）：

\[
\begin{aligned}
d&=\frac{\bar{Y}_{t}-\bar{Y}_{c}}{s_{p}},\\
s_{p}&=\sqrt{\frac{(n_t-1)s_t^2+(n_c-1)s_c^2}{n_t+n_c-2}}
\end{aligned}
\]

其中 \(\bar{Y}_{t}\) 和 \(\bar{Y}_{c}\) 是处理组与对照组的均值，\(s_p\) 是合并标准差。二分类结果常用风险比、 odds ratio 或风险差；选择哪一种，要看读者需要“相对变化”还是“绝对人数”。

固定效应模型把每项研究的权重设为 \(w_i=1/se_i^2\)，合并估计为：

\[
\hat{\theta}_{F}=\frac{\sum_i w_i\theta_i}{\sum_i w_i}
\]

随机效应模型先把研究间方差 \(\tau^2\) 加进权重：

\[
w_i^{*}=\frac{1}{se_i^2+\tau^2},\qquad
\hat{\theta}_{R}=\frac{\sum_i w_i^{*}\theta_i}{\sum_i w_i^{*}}
\]

当 \(\tau^2\) 很大时，小研究的权重被压低，合并估计更接近大研究；这也是随机效应与固定效应结果常常不同的原因。异质性常用 \(I^2\) 表示，即研究间方差占总变异的比例。经验上 \(I^2\) 超过 50% 就应认真解释，而不是只报一个“平均值”。

发表偏差的常用检查是漏斗图：横轴为效应量，纵轴为标准误；研究应大致对称分布。Egger 检验对漏斗图的不对称做回归检验，但它只能提示偏倚，不能证明偏倚。Trim-and-fill 通过补入“缺失”的对称研究来估计偏倚后的效应，补出来的不是实际观测，不能当成新证据。

## 适用条件：什么时候可以合并

第一，**构念可比**。所有研究测的是同一个结果变量，且方向一致；把“收入”与“就业”合成一个效应，不是综合，是替换。

第二，**对照可比**。处理组与对照组之间的差异必须能对应到同一个机制；把“无培训”和“另一种培训”混为同一个对照，会改变效应含义。

第三，**研究独立**。同一批样本被写成两篇论文，不能当两项独立证据；否则大样本被重复计算，权重失真。

第四，**报告足够**。每项研究要给出效应量和标准误，或至少给出可换算的统计量；只写“显著”而没有点数估计，无法进入合并。

第五，**偏倚已评估**。至少检查发表偏差、选择性结果报告和小样本效应；不能因为漏斗图看起来对称，就宣布没有偏倚。

第六，**不做因果越界**。元分析合并的是已有设计的估计；如果原始研究主要是相关关系，合并后仍然是相关关系，不会因为样本变大而变成因果结论。

## 数值算例：五项研究的固定与随机合并

假设五项研究都测同一项培训对收入的 SMD，标准误如下：

| 研究 | 样本 | 效应量 \(d_i\) | 标准误 \(se_i\) | 固定权重 \(1/se_i^2\) |
| --- | ---: | ---: | ---: | ---: |
| A | 2,000 | 0.15 | 0.045 | 494 |
| B | 1,000 | 0.20 | 0.063 | 252 |
| C | 500 | 0.35 | 0.090 | 123 |
| D | 250 | 0.50 | 0.128 | 61 |
| E | 120 | 0.80 | 0.183 | 30 |

固定效应权重合计约 960。加权和为 \(494\times0.15+252\times0.20+123\times0.35+61\times0.50+30\times0.80=74.1+50.4+43.1+30.5+24.0=222.1\)，合并估计为 \(222.1/960\approx0.231\)。

如果研究间方差 \(\tau^2=0.04\)，随机效应权重变为 \(1/(se_i^2+0.04)\)：A 约 22.8、B 约 20.8、C 约 17.8、D 约 13.6、E 约 23.8。权重合计约 98.7，合并估计约 0.356。小研究 E 的权重从 30 升到 23.8 的相对份额明显变大，合并值被拉高。这不是随机效应“更保守”，而是它对研究间差异的处理不同。

假设去掉 E 后，固定合并降到约 0.20，随机合并降到约 0.28。一个 120 人的小研究能把平均效应抬高 0.08—0.15，说明小样本效应对结论很敏感。若漏斗图显示小研究集中在右侧，就要把发表偏差列入结论边界，而不是只报合并值。

## 两个模型怎么选

固定效应假设所有研究估计同一个参数，随机效应假设研究间存在真实差异。若研究几乎同质、目标是描述这一组研究的共同效应，固定效应更合适；若研究来自不同人群、剂量或制度，结论要外推到新情境，随机效应更合适。最稳妥的做法是两者都报，并说明差异来自权重还是 \(\tau^2\)。如果固定与随机结果方向相反，不要挑一个更好看的，而要把差异写成结论边界。

## 常见误解

**误解一：元分析等于“论文投票”。** 五篇支持、两篇反对，并不说明效应是正的五分之二；每篇的精度和设计不同，必须加权并评估偏倚。

**误解二：\(I^2=0\) 就没有问题。** \(I^2\) 只是研究间方差的比例；样本小、事件少时，它可能被低估。异质性低也不代表每项研究都无偏。

**误解三：合并估计就是“真实效应”。** 合并估计是给定研究集合的加权平均，换一组研究、换一个结果变量或换一个时间窗，数值就会变。

**误解四：观察性研究和随机试验可以随便合并。** 两者回答的问题和识别条件不同；可以并列报告，但不能用一个合并值掩盖设计差异。

**误解五：Trim-and-fill 补完就“纠正”了发表偏差。** 它补的是对称假设下的推测研究，不是实际观测；只能作为敏感性分析。

**误解六：效应量大就是政策有效。** SMD 是无单位相对量，0.2 与 0.5 的差别要放回具体结果和成本来解释；统计显著不等于实际重要。

## 异质性的三种来源

第一是**临床或政策异质性**：人群、剂量、执行质量不同，真实效应本来就不同。第二是**方法异质性**：对照定义、结果测量、随访长度不同，估计的不是同一个参数。第三是**报告异质性**：只报告有利结果、只报告显著结果，导致可见的研究集合有偏。

处理异质性不是把它“删掉”。可以先做 subgroup analysis，按人群、剂量或制度分组；再做 meta-regression，用研究级变量解释差异；最后做敏感性分析，逐项剔除高风险研究，看结论是否翻转。 subgroup 分析要有预设假设，不能看到结果后再分组，否则就是数据窥探。

## 证据确定性：GRADE 的五项降级

GRADE 把证据确定性分为高、中、低、很低。随机试验从“高”起步，观察性研究从“低”起步，然后按五项因素降级：偏倚风险、不一致性、间接性、不精确性和发表偏差。升级理由包括效应量大、剂量反应、反向偏倚和残余混杂。

这套框架的价值不是给论文打分，而是把“我们有多确定”写清楚。一个合并估计可以很精确，但证据确定性很低；一个单篇试验可以不够精确，但设计很强。读者需要同时看到点估计、区间和确定性，而不是只看星号。

## 口径表：合并前必须对齐的六个字段

| 字段 | 本文算例 | 复核问题 |
| --- | --- | --- |
| 效应量 | SMD | 是均值差、风险比还是风险差？方向是否统一？ |
| 标准误 | 各研究 \(se_i\) | 是否由样本量和方差正确换算？ |
| 模型 | 固定与随机并列 | 选择模型的理由是否事先写定？ |
| 异质性 | \(\tau^2\)、\(I^2\) | 是否报告了置信区间和 subgroup 结果？ |
| 偏倚 | 漏斗图、Egger | 是否只凭图形象对称就宣布无偏？ |
| 确定性 | GRADE | 降级理由是否逐项写出？ |

这张表的作用是防止“把不同口径的数字放进同一个公式”。如果一项研究报告的是 odds ratio，另一项报告的是风险差，先换算或分开合成；不能直接相加。

## 边界与复核

元分析的结论至少受四个边界约束。第一，**研究集合边界**：只包括已发表、特定语言、特定时间的文献，结论不能外推到未覆盖的人群。第二，**构念边界**：SMD 是无单位量，不能直接转换成“多赚多少钱”。第三，**设计边界**：合并观察性研究不产生因果识别。第四，**时间边界**：政策环境变化后，旧研究的效应可能不再适用。

复核时先看森林图，再看漏斗图，再看敏感性分析，最后看 GRADE。顺序不能反：先看合并值容易被一个漂亮的总点骗过去；先看单项研究和偏倚，才知道这个总点由什么组成。

## 关联

- 先修：RES-034 研究阅读与写作：问题、证据与复现
- 延伸：RES-024 证据等级与研究报告
- 延伸：RES-022 样本外与过拟合
- 延伸：RES-023 多重检验与数据窥探

## 图解：森林图、漏斗图、权重与确定性

下面四张图分别检查合并估计、发表偏差、权重变化和证据确定性；图内数字取自本文教学算例。

<figure>
  <svg role="img" aria-labelledby="fig-res-050-zh-1-title fig-res-050-zh-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-zh-1-title">五项研究的森林图</title>
    <desc id="fig-res-050-zh-1-desc">横轴为效应量，纵轴为 A 到 E 五项研究；方块大小表示固定效应权重，横线为 95% 置信区间，底部菱形为合并估计 0.23。数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">五项研究的森林图</text>
    <line x1="70" y1="250" x2="420" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <line x1="245" y1="50" x2="245" y2="250" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 4"></line>
    <text x="245" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">0</text>
    <text x="420" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">效应量</text>
    <text x="70" y="270" font-size="9.5" fill="var(--muted)" text-anchor="middle" font-family="inherit">负</text>
    <text x="52" y="70" font-size="10" fill="var(--text)" font-family="inherit">A</text>
    <text x="52" y="105" font-size="10" fill="var(--text)" font-family="inherit">B</text>
    <text x="52" y="140" font-size="10" fill="var(--text)" font-family="inherit">C</text>
    <text x="52" y="175" font-size="10" fill="var(--text)" font-family="inherit">D</text>
    <text x="52" y="210" font-size="10" fill="var(--text)" font-family="inherit">E</text>
    <line x1="210" y1="66" x2="330" y2="66" stroke="var(--text)" stroke-width="1"></line>
    <rect x="251" y="60" width="20" height="12" fill="var(--accent)"></rect>
    <line x1="200" y1="101" x2="360" y2="101" stroke="var(--text)" stroke-width="1"></line>
    <rect x="285" y="95" width="16" height="12" fill="var(--accent)"></rect>
    <line x1="185" y1="136" x2="390" y2="136" stroke="var(--text)" stroke-width="1"></line>
    <rect x="315" y="130" width="12" height="12" fill="var(--accent)"></rect>
    <line x1="155" y1="171" x2="420" y2="171" stroke="var(--text)" stroke-width="1"></line>
    <rect x="350" y="165" width="9" height="12" fill="var(--accent)"></rect>
    <line x1="120" y1="206" x2="440" y2="206" stroke="var(--text)" stroke-width="1"></line>
    <rect x="395" y="200" width="6" height="12" fill="var(--accent)"></rect>
    <polygon points="245,235 285,228 285,242 245,235" fill="var(--accent)"></polygon>
    <text x="230" y="292" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">固定合并 0.23；随机合并 0.36；横线为 95% 区间</text>
  </svg>
  <figcaption>图 1：五项研究的森林图。方块大小对应固定效应权重，A 与 E 样本较大，权重较高；底部菱形为固定合并估计 0.23，随机合并为 0.36。数字为教学算例，不是某项综述的实测结果。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-050-zh-2-title fig-res-050-zh-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-zh-2-title">发表偏差漏斗图</title>
    <desc id="fig-res-050-zh-2-desc">横轴为效应量，纵轴为标准误；大研究在上、小研究在下，右侧小研究更密集，提示可能的发表偏差。图为教学示意。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">发表偏差漏斗图</text>
    <line x1="70" y1="250" x2="420" y2="250" stroke="var(--border)" stroke-width="1"></line>
    <line x1="245" y1="45" x2="245" y2="250" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 4"></line>
    <line x1="245" y1="70" x2="120" y2="230" stroke="var(--border)" stroke-width="1"></line>
    <line x1="245" y1="70" x2="370" y2="230" stroke="var(--border)" stroke-width="1"></line>
    <circle cx="250" cy="88" r="6" fill="var(--accent)"></circle>
    <circle cx="232" cy="105" r="6" fill="var(--accent)"></circle>
    <circle cx="265" cy="122" r="5" fill="var(--accent)"></circle>
    <circle cx="220" cy="140" r="5" fill="var(--accent)"></circle>
    <circle cx="290" cy="155" r="5" fill="var(--accent)"></circle>
    <circle cx="315" cy="172" r="4" fill="var(--accent)"></circle>
    <circle cx="335" cy="190" r="4" fill="var(--accent)"></circle>
    <circle cx="350" cy="208" r="3.5" fill="var(--accent)"></circle>
    <text x="80" y="70" font-size="9.5" fill="var(--muted)" font-family="inherit">标准误小</text>
    <text x="80" y="235" font-size="9.5" fill="var(--muted)" font-family="inherit">标准误大</text>
    <text x="230" y="278" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">小研究在右侧更密集，提示可能的发表偏差</text>
  </svg>
  <figcaption>图 2：发表偏差漏斗图。大研究集中在顶部、靠近合并值，小研究向下散开；右侧小研究更密集时，应把发表偏差列入敏感性分析。图为教学示意，不代表真实文献分布。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-050-zh-3-title fig-res-050-zh-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-zh-3-title">固定效应与随机效应的权重</title>
    <desc id="fig-res-050-zh-3-desc">五组柱形比较固定权重与随机权重；E 研究在固定模型下权重最高，随机模型下与其他研究更接近。数字为教学算例。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">固定效应与随机效应的权重</text>
    <line x1="60" y1="240" x2="430" y2="240" stroke="var(--border)" stroke-width="1"></line>
    <text x="60" y="260" font-size="9.5" fill="var(--muted)" font-family="inherit">0</text>
    <text x="420" y="260" font-size="9.5" fill="var(--muted)" font-family="inherit">权重</text>
    <rect x="80" y="150" width="24" height="90" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="110" y="190" width="24" height="50" fill="var(--text)" opacity="0.35"></rect>
    <rect x="155" y="180" width="24" height="60" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="185" y="195" width="24" height="45" fill="var(--text)" opacity="0.35"></rect>
    <rect x="230" y="205" width="24" height="35" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="260" y="198" width="24" height="42" fill="var(--text)" opacity="0.35"></rect>
    <rect x="305" y="212" width="24" height="28" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="335" y="205" width="24" height="35" fill="var(--text)" opacity="0.35"></rect>
    <rect x="380" y="160" width="24" height="80" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="410" y="192" width="24" height="48" fill="var(--text)" opacity="0.35"></rect>
    <text x="92" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">A</text>
    <text x="167" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">B</text>
    <text x="242" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">C</text>
    <text x="317" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">D</text>
    <text x="392" y="285" font-size="9" fill="var(--muted)" text-anchor="middle" font-family="inherit">E</text>
    <text x="130" y="140" font-size="9" fill="var(--muted)" font-family="inherit">浅色为随机权重</text>
  </svg>
  <figcaption>图 3：固定效应与随机效应的权重。固定模型给大样本 A、E 更高权重；随机模型加入 \(\tau^2=0.04\) 后，小研究 D、E 的相对权重上升。数字为教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-050-zh-4-title fig-res-050-zh-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-050-zh-4-title">GRADE 证据确定性的五个降级口</title>
    <desc id="fig-res-050-zh-4-desc">从高确定性到很低确定性的阶梯，标出偏倚风险、不一致性、间接性、不精确性和发表偏差五个降级理由。</desc>
    <text x="230" y="22" font-size="12" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">GRADE 证据确定性的五个降级口</text>
    <rect x="70" y="55" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.3"></rect>
    <text x="230" y="77" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">高：随机试验，五项都无问题</text>
    <rect x="70" y="100" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.2"></rect>
    <text x="230" y="122" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">中：降一项</text>
    <rect x="70" y="145" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.12"></rect>
    <text x="230" y="167" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">低：降两项</text>
    <rect x="70" y="190" width="320" height="34" rx="4" fill="var(--accent)" opacity="0.06"></rect>
    <text x="230" y="212" font-size="11" fill="var(--text)" text-anchor="middle" font-family="inherit">很低：降三项以上</text>
    <text x="70" y="250" font-size="9.5" fill="var(--muted)" font-family="inherit">降级口：偏倚风险 · 不一致性 · 间接性 · 不精确性 · 发表偏差</text>
    <text x="70" y="270" font-size="9" fill="var(--muted)" font-family="inherit">观察性研究从“低”起步；升级理由须逐项写明</text>
  </svg>
  <figcaption>图 4：GRADE 证据确定性的四个等级与五个降级口。合并估计可以很精确，但证据确定性仍可能很低；读结论时要同时看点数、区间和确定性。图为教学框架。</figcaption>
</figure>

## 练习

1. 用本文五项研究的固定权重，重算合并估计；若把 E 的标准误改为 0.25，结果变成多少？
2. 若 \(\tau^2=0.02\)，重算随机效应权重与合并估计，并与 0.04 的结果比较。
3. 解释为什么 \(I^2=70\%\) 时不能只报一个平均效应，至少应补哪两项分析。
4. 漏斗图右侧小研究更密集，可能对应哪三种偏倚？各写一个可检验的后果。
5. 一项研究只报告“p<0.05”，没有效应量和标准误；它能否进入本文的合并？说明两种补救办法。
6. 把一项观察性研究和一项随机试验放在同一森林图里，读者最容易误读什么？
7. 用 GRADE 的五项降级，给本文算例写一个“低确定性”的理由链。
8. 若一项研究的效应量是 odds ratio，另一项是风险差，合并前应做哪两步换算或分组？
9. 设计一个敏感性分析：逐项剔除研究后，合并值在什么范围内你会改变结论？
10. 写一段给政策读者的摘要，必须同时包含合并值、区间、异质性和发表偏差四项。
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《元分析与研究综合：效应量、异质性与发表偏差》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **证据分级。** 从《元分析与研究综合：效应量、异质性与发表偏差》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
13. **来源复核（高阶）。** 在《元分析与研究综合：效应量、异质性与发表偏差》中，核心来源[1]《Cochrane Handbook for Systematic Reviews of Interventions》（Cochrane）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修：RES-034 研究阅读与写作：问题、证据与复现。请结合《元分析与研究综合：效应量、异质性与发表偏差》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 Cochrane 的《Cochrane Handbook for Systematic Reviews of Interventions》（https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current，访问日期 2026-11-26），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修：RES-034 研究阅读与写作：问题、证据与复现。结合本文的核心内容：假设五种研究都问“某项培训是否提高收入”，但样本从 120 人到 2,000 人不等。 作答时还应写出边界或反例：第一，构念可比。所有研究测的是同一个结果变量，且方向一致；把“收入”与“就业”合成一个效应，不是综合，是替换。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Cochrane | 用于核对效应量、固定与随机效应、异质性和偏倚检查的方法定义。 |
| [2] PRISMA | 用于核对系统综述的检索、筛选、偏倚评估与报告清单。 |
| [3] GRADE Working Group | 用于核对证据确定性的四个等级与五项降级因素。 |
| [4] Campbell Collaboration | 用于核对社会科学系统综述的注册、方法和证据综合实践。 |
| [5] PLOS Medicine | 用于核对小样本、发表偏差与研究结论可信度的讨论。 |
| [6] International Monetary Fund | 作为同模块（RES-M14）的背景延伸来源，用于对照相关制度、统计口径或术语背景；不用于支持本文新增的具体数字或因果结论。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Employment in industry (% of total employment) (modeled ILO estimate)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Ghana, P3, Mathematics, students above minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“PASEC in Guinea, CP2, French and Mathematics, mean score at the end of year (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“PISA in Kyrgyzstan, grades 8-9, Reading - mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Laos, grade 5, world around us (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-050-01"></div>

## 来源

1. Cochrane. *Cochrane Handbook for Systematic Reviews of Interventions*. <https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current>（访问日期：2026-11-26）
2. PRISMA. *PRISMA 2020 Statement*. <https://www.prisma-statement.org/prisma-2020-statement>（访问日期：2026-11-26）
3. GRADE Working Group. *GRADE: Grading of Recommendations, Assessment, Development and Evaluations*. <https://www.gradeworkinggroup.org/>（访问日期：2026-11-26）
4. Campbell Collaboration. *Campbell Systematic Reviews*. <https://www.campbellcollaboration.org/>（访问日期：2026-11-26）
5. Ioannidis, J. P. A. *Why Most Published Research Findings Are False*. PLOS Medicine, 2005. <https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.0020124>（访问日期：2026-11-26）
6. International Monetary Fund. *Fifth Review of the Fund's Data Standards Initiatives*. International Monetary Fund. <https://www.imf.org/external/np/sta/dsbb/2003/eng/dqaf.htm>（访问日期：2026-11-03）
7. World Bank. *Employment in industry (% of total employment) (modeled ILO estimate) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SL.IND.EMPL.ZS>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Ghana, P3, Mathematics, students above minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_GHA.LEAR.TEST.P3.MAT.ABOV.MIN>（访问日期：2026-12-19）
9. World Bank. *PASEC in Guinea, CP2, French and Mathematics, mean score at the end of year (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_GIN.PASEC.CP2.FR.MATH.MEAN.END>（访问日期：2026-12-19）
10. World Bank. *PISA in Kyrgyzstan, grades 8-9, Reading - mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_KGZ.PISA.89.READ7>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Laos, grade 5, world around us (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.7_LAO.LEAR.TEST.5.WORLD.MEAN>（访问日期：2026-12-19）
