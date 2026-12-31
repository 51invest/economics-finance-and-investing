---
lang: zh-CN
title: 回归与计量：系数、标准误与因果
slug: regression-and-econometrics-coefficients-standard-errors-causality
summary: 回归给出的是条件相关，不是自动的因果。系数大小、标准误、置信区间和模型设定共同决定结论强度；把标准误读小、把控制变量堆多，都会制造虚假的确定性。
---


## 研究问题

给定一组观测数据，变量 \(x\) 与 \(y\) 的关系有多强？这个关系能否解释为 \(x\) 导致 \(y\)？回归可以回答第一个问题的一部分，但不能自动回答第二个。本文用简单回归说明系数、标准误和因果识别的关系[1]。

## 数据

需要成对的 \(x\) 与 \(y\) 观测、样本来源、时间范围和缺失值处理。若要做因果解释，还要有外生冲击、工具变量、自然实验或面板固定效应等识别信息。数据频率和口径必须一致，否则系数可能只是统计假象[2]；预测与样本外检验另见预测方法条目[3]。

## 方法

简单线性回归写作：

$$
y = a + b x + e
$$

斜率估计为：

$$
b = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}
$$

截距 \(a = \bar{y} - b\bar{x}\)。标准误衡量 \(b\) 的抽样不确定性；95% 置信区间约为 \(b \pm 1.96 \, SE(b)\)。\(R^2\) 衡量解释的方差比例，但不衡量因果。

## 结果

取 \(x=1,2,3\)、\(y=2,4,6\)，斜率 \(b=2\)、截距 \(a=0\)、\(R^2=1\)。这组数据完全线性，但样本只有 3 个点，不能据此推断总体。若标准误为 0.5，95% 区间约为 1.0—3.0；若标准误为 0.1，区间更窄。系数大小与不确定性要一起报告。

## 稳健性

换样本期、换控制变量、换函数形式、删异常值、用聚类标准误，检查系数符号和显著性是否稳定。若系数随控制变量大幅变化，说明遗漏变量或共线性可能严重。稳健性不是“多跑几个回归”，而是有理由地改变假设。

## 局限

第一，遗漏变量；第二，反向因果；第三，测量误差；第四，样本选择；第五，函数形式错误；第六，多重比较。出现这些条件时，回归系数不能解释为因果效应。观察数据中的相关，可能来自共同原因。

## 复现

报告样本、变量定义、模型、标准误类型和置信区间；提供数据与代码；检查异常值和多重共线性；把主要结果与替代设定并列。复现的目标不是得到一个显著系数，而是让读者能判断结论的边界。

## 把模型放进真实判断

这一节不再重复定义，而是把“回归与计量：系数、标准误与因果”变成一张可以交给同事复核的判断表。先写模型：因变量、核心解释变量、控制变量和固定效应各自吸收什么 variation。

1. **先定对象和口径。** 先写模型：因变量、核心解释变量、控制变量和固定效应各自吸收什么 variation。 把主体、时间、单位、对照组写在表头，后面每个数字都必须能回溯到这四个字段。
2. **再算中间链。** 再看标准误：聚类层级、异方差和序列相关会改变置信区间，系数不变也可能结论翻转。 不要只保留最终值；把每个乘数、折扣率与时点单独列栏，并在此处引用[5][6]。把每个乘数、折扣率和时点单独列栏，才能看出结论对哪一步最敏感。
3. **最后做压力测试。** 最后做稳健性：换样本、换函数形式、加/减控制、 placebo 和外部验证，逐项记录。 至少改一个价格、一个时间窗口和一个制度假设，记录结论是否翻转。

## 数据与制度核对

把“斜率、截距与拟合”与“标准误与置信区间”放在一起比较前，先做四项核对。第一，单位与分母是否一致；第二，名义与实际、季调与非季调是否已经统一；第三，样本是否受同一法律和会计规则约束；第四，能否用另一个独立来源重算数量级。

## 三个反例

1. **反例 1。** 把 R² 高当成模型正确：拟合优度高可能来自趋势、滞后项或过拟合。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
2. **反例 2。** 按最低标准误选模型：标准误小不等于识别干净，可能是聚类层级选错。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。
3. **反例 3。** 用线性回归解释门槛和交互：关系在样本两端反转时，一个平均斜率会掩盖机制。 这个反例的价值不在于否定全文，而在于告诉你结论在哪一步开始需要额外证据。

三个反例共同指向一件事：模型给出的是条件命题，不是无条件预测。把条件写出来，读者才知道什么时候该用、什么时候该停。

## 决策清单

真正要用这篇文章做判断时，按下面五步走，并把每一步的输出留在纸上。

在《回归与计量：系数、标准误与因果》中，先看这几条：
- **范围：** 我讨论的主体、市场和时期是什么，是否与来源样本一致？
- **度量：** 核心变量用水平值、比率还是指数，分母和基期是什么？
- **对照：** 如果没有这个事件或政策，最合理的反事实是什么？
- **敏感：** 哪个假设一改，结论就从“成立”变成“不成立”？
- **复核：** 另一个独立来源能否复算数量级，差异如何解释？

清单不能替代判断，但能防止把一句抽象结论直接搬到一个完全不同的场景。

## 与其他文章的接口

- 与 RES-013 连读，先理解斜率、截距和残差，再谈因果。
- 与 RES-015 连读，把回归放进潜在结果框架，区分描述与识别。
- 与 RES-016 连读，检查非平稳和伪回归，避免把共同趋势当关系。

把这些接口写进笔记，比单独记住一篇结论更有用：同一模块的知识点应该能互相校验，而不是各自成立、放在一起就矛盾。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-res-031-1-title fig-res-031-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-1-title">回归系数到因果解释的机制链</title>
    <desc id="fig-res-031-1-desc">数据配对 x,y，系数估计 b=2，因果识别 外生冲击。x=1,2,3、y=2,4,6 时斜率 2、截距 0、R²=1；样本仅 3 点。单位：数值，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">b=Σ(x-x̄)(y-ȳ)/Σ(x-x̄)²</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">数据配对</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">x,y</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">样本</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">口径</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">系数估计</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">b=2</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">标准误</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">区间</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">因果识别</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">外生冲击</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">遗漏变量</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">反向</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">系数只是起点，识别才是因果的门槛</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">x=1,2,3、y=2,4,6 时斜率 2、截距 0、R²=1；样本仅 3 点</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：数值，数字为教学假设</text>
  </svg>
  <figcaption>图 1：数据配对 x,y，系数估计 b=2，因果识别 外生冲击。x=1,2,3、y=2,4,6 时斜率 2、截距 0、R²=1；样本仅 3 点。单位：数值，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-031-2-title fig-res-031-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-2-title">简单回归算例</title>
    <desc id="fig-res-031-2-desc">简单回归算例。完全线性：斜率 2，截距 0，R² 1；有噪声：Slope 1.8，Intercept 0.2，R² 0.92。有噪声时 R² 下降、标准误上升；系数仍可能显著，但解释力变弱。单位：数值，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">b=2；a=0；R²=1</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">完全线性</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">斜率</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">截距</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">R²</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">有噪声</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">斜率</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.8</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">截距</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.2</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">R²</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.92</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">有噪声时 R² 下降、标准误上升；系数仍可能显著，但解释力变弱</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：数值，数字为教学假设</text>
  </svg>
  <figcaption>图 2：简单回归算例。完全线性：斜率 2，截距 0，R² 1；有噪声：Slope 1.8，Intercept 0.2，R² 0.92。有噪声时 R² 下降、标准误上升；系数仍可能显著，但解释力变弱。单位：数值，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-031-3-title fig-res-031-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-3-title">相关与因果的证据对比</title>
    <desc id="fig-res-031-3-desc">相关与因果的证据对比。相关：证据 回归系数，威胁 遗漏/反向，结论 有条件；因果：证据 实验/工具变量，威胁 外生性，结论 更强。相关只需要数据，因果需要识别；两者不能互相替代。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">相关</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">证据</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">回归系数</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">威胁</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">遗漏/反向</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">有条件</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">因果</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">证据</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">实验/工具变量</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">威胁</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">外生性</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">更强</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">相关只需要数据，因果需要识别；两者不能互相替代</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：相关与因果的证据对比。相关：证据 回归系数，威胁 遗漏/反向，结论 有条件；因果：证据 实验/工具变量，威胁 外生性，结论 更强。相关只需要数据，因果需要识别；两者不能互相替代。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-031-4-title fig-res-031-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-031-4-title">回归因果解释的 6 个条件</title>
    <desc id="fig-res-031-4-desc">回归因果解释的 6 个条件。无遗漏变量；无反向因果；测量可靠；样本代表；函数形式正确；多重检验校正。6 项缺一，系数就不能解释为因果效应；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对识别、样本与模型</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">无遗漏变量</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">控制充分</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">无反向因果</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">时间顺序</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">测量可靠</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">误差</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">样本代表</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">选择偏差</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">函数形式正确</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">非线性</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">多重检验校正</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">假阳性</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，系数就不能解释为因果效应；是否可用取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：回归因果解释的 6 个条件。无遗漏变量；无反向因果；测量可靠；样本代表；函数形式正确；多重检验校正。6 项缺一，系数就不能解释为因果效应；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 深化：自变量选择、函数形式与稳健标准误

**遗漏变量偏误**是回归最常见的敌人。若真实模型是 \(y=a+bx+cz+e\)，而研究者只回归 \(y\) 对 \(x\)，则 \(x\) 的系数会吸收 \(z\) 的影响：\(b_{\text{short}}=b+c\cdot\frac{\operatorname{Cov}(x,z)}{\operatorname{Var}(x)}\)。只有 \(z\) 与 \(x\) 不相关时，短回归才无偏。把“相关”当“因果”，通常就是漏掉了 \(z\)。

**函数形式**也会改变结论。线性模型假设 \(x\) 每增加一单位对 \(y\) 的影响相同；若真实关系是 U 形或对数形，线性系数只是平均斜率，可能掩盖拐点。加入平方项、交互项或分段回归前，要看数据分布和经济含义，不能只靠 \(R^2\) 挑模型。

**标准误比系数更容易出错。** 经典标准误假设误差同方差、独立；若误差方差随 \(x\) 变化（异方差），标准误会偏小，t 值虚高；若观测按行业、地区或时间分组相关，需要聚类标准误。面板数据还要处理个体相关和序列相关。报告系数时，必须说明标准误类型和聚类层级。

**多重共线性**不会让系数有偏，但会放大标准误：两个高度相关的自变量同时入模，各自系数可能都不显著，联合检验却显著。判断共线性要看方差膨胀因子（VIF）和变量间的经济重叠，不是只看单个 t 值。

**\(R^2\) 不是模型好坏的全部。** 加变量总会提高 \(R^2\)，所以要看调整 \(R^2\)、信息准则和样本外预测。样本内拟合好、样本外失效，是过拟合的典型信号；经济研究还要看系数是否符合理论、是否稳健于不同样本和设定[2][3]。

**样本量与统计功效**决定能否发现真实效应。若真实效应很小、样本只有几十个观测，即使效应存在也可能不显著；反过来，大样本会把经济上微不足道的差异变成“显著”。报告系数时要同时给置信区间和经济量级，不能只看 p 值。检验多个系数时，还要考虑多重检验问题[3]。

**离群值与缺失值**会主导小样本回归。一个极端点可能把斜率拉偏；删除它要有事先规则，不能因为“结果不好看”就删。缺失值若不是随机缺失，完整案例回归会引入选择偏差；需要说明缺失机制和处理方法。

**回归的稳健性**要靠多种设定：换函数形式、换样本期、换标准误、加入或剔除控制变量。若结论只在某一种设定下成立，应标记为脆弱结论，而不是当作事实。稳健性表格比单一回归结果更有信息量。

**报告规范**：写明样本量、系数、标准误类型、置信区间、函数形式和缺失值处理；让读者能判断结论的强度，而不是只看到一个星号。若使用聚类标准误，还要报告聚类数量和每组观测数。这也是复现研究的基本要求，否则读者无法复核。

<figure>
  <svg role="img" aria-labelledby="res-031-zh-fig5-title res-031-zh-fig5-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-031-zh-fig5-title">参数扰动下的结果敏感性</title>
    <desc id="res-031-zh-fig5-desc">以斜率、截距与拟合为对象的四项教学情景：基准 100，折价上升、成本上升和时滞延长分别把结果压到 74、88 和 61。数字为教学假设，不是实测。</desc>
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
  <figcaption>图 5：参数扰动下的结果敏感性。 四项情景使用同一教学模型；柱高只说明方向和量级，不是统计估计。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="res-031-zh-fig6-title res-031-zh-fig6-desc" viewBox="0 0 460 300" width="100%">
    <title id="res-031-zh-fig6-title">结论可用性矩阵</title>
    <desc id="res-031-zh-fig6-desc">四项边界条件：把 R² 高当成模型正确：拟合优度高可能来自趋势、滞后项或过拟合。；按最低标准误选模型：标准误小不等于识别干净，可能是聚类层级选错。；用线性回归解释门槛和交互：关系在样本两端反转时，一个平均斜率会掩盖机制。满足多数条件才可外推，否则降级为情景分析。</desc>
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
  <figcaption>图 6：结论可用性矩阵。 矩阵是判断工具，不是概率估计；任一格落入右侧或下侧，都应先回到数据核对。</figcaption>
</figure>

<!-- flagship-topup-2026-11-25 -->
## 证据等级：这条结论能被谁复核

以“斜率、截距与拟合”为例，来源通常能支持它是什么、由谁发布、按什么口径统计，却不能自动支持“换一个市场也会如此”。把第三层句子挑出来，读者才知道风险在哪里。

复核时至少找一个人独立走一遍第二层：给他原始数字和假设，看他能否得到同一个数量级。走不通，不是他不专业，而是文章缺了一步。

<!-- flagship-topup-2026-11-25 -->
## 时间线与主体：一条可追溯链

任何机制都要落到具体时间。先写事件发生的顺序：哪个数据先发布，哪个价格先动，哪个机构先反应。顺序错了，因果叙事就会把结果当成原因。

再写主体：谁承担损失，谁获得收益，谁有权力改变规则。把“市场”“投资者”“监管”这些集合名词拆成可识别的机构与账户，才能判断激励。

最后写信息时点：决策者当天知道什么，什么时候知道。事后看很清楚的联系，在当时可能根本不可见。文章若跳过这一步，很容易把“事后解释”写成“当时必然”。

<!-- flagship-topup-2026-11-25 -->
## 关联

- 继续读：自相关与 HAC 推断：时间序列标准误、滞后与单位根（RES-064）、面板模型：固定效应、随机效应与不可观测异质性（RES-065）、测量误差、衰减偏误与工具变量（RES-079）。
- 与 **RES-013 线性回归入门** 的关系：母文给出模块总框架；本文把「系数、标准误和因果识别的关系」单独拆开，落到可计算的例子和适用条件上。
- 与 **RES-032 预测与机器学习：样本外、过拟合与基线** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「系数、标准误和因果识别的关系」。
- 与 **RES-033 另类数据与复杂系统：信号、噪声与网络** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「系数、标准误和因果识别的关系」。

## 练习

1. 回归题：x=1,2,3、y=2,4,6。斜率与截距各是多少？R² 是多少？
2. 不确定性题：系数 2、标准误 0.5。95% 置信区间约多少？若标准误 0.1 呢？
3. 因果题：列出把回归系数解释为因果效应时最需要检查的三项条件。
4. 遗漏变量题：真实模型含 \(z\)，但只回归 \(x\)。写出短回归系数与长回归系数的关系，并说明何时无偏。
5. 标准误题：观测按行业分组且组内相关，普通标准误可能偏大还是偏小？应怎样处理？
6. **口径压力测试。** 把“斜率、截距与拟合”换成另一个来源的定义，列出两处差异，并判断结论是否仍成立。
7. **反事实推演。** 假如标准误与置信区间反向变化，写出最先改变的中间量和最终结论。
8. 结合《回归与计量：系数、标准误与因果》：**数据核对。** 取文中一个数字，找到分母与基期；来源没给时，说明你怎样处理这个缺口。
9. 结合《回归与计量：系数、标准误与因果》：**写作练习。** 用三句话向非专业读者解释结论，必须包含一个条件和一个反例。
10. **来源对比。** 比较来源[1]《Introductory Statistics 2e, 12.3 The Regression Equation》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《回归与计量：系数、标准误与因果》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
12. **来源复核（高阶）。** 在《回归与计量：系数、标准误与因果》中，核心来源[1]《Introductory Statistics 2e, 12.3 The Regression Equation》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 RES-013 线性回归入门 的关系：母文给出模块总框架；本文把「系数、标准误和因果识别的关系」单独拆开，落到可计算的例子和适用条件上。请结合《回归与计量：系数、标准误与因果》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 12.3 The Regression Equation》（https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 RES-013 线性回归入门 的关系：母文给出模块总框架；本文把「系数、标准误和因果识别的关系」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：回归给出的是条件相关，不是自动的因果。 作答时还应写出边界或反例：回归给出的是条件相关，不是自动的因果。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-031-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对本文关于「回归与计量」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] OpenStax | 用于核对本文关于「回归与计量」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] OpenStax | 用于核对本文关于「回归与计量」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] NIST | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] NIST Physical Measurement Laboratory | 用作“斜率、截距与拟合”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [6] Office for National Statistics (UK) | 用作“斜率、截距与拟合”的背景核对来源；正文只引用其定义、制度或统计入口，具体数字以原文为准。 |
| [7] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CE2, French (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes (SNERS) in Senegal, CE2, French, minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 2, scores in indicated level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.3 The Regression Equation*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-3-the-regression-equation
2. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.4 Testing the Significance of the Correlation Coefficient*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-4-testing-the-significance-of-the-correlation-coefficient
3. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.5 Prediction*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction
4. NIST. *Engineering Statistics Handbook*. NIST. <https://www.itl.nist.gov/div898/handbook/>（访问日期：2026-11-25）
5. National Institute of Standards and Technology. *SI Units*. NIST Physical Measurement Laboratory. <https://www.nist.gov/pml/owm/metric-si/si-units>（访问日期：2026-11-25）
6. Office for National Statistics. *Seasonal adjustment*. Office for National Statistics (UK). <https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/seasonaladjustment>（访问日期：2026-11-25）
7. World Bank. *National assessment for learning outcomes in Niger, CE2, French (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_NER.LEAR.TEST.CE2.FR.MEAN>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes (SNERS) in Senegal, CE2, French, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_SEN.LEAR.TEST.CE2.FR.MIN>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Mathematics - Level 1, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_VNM.LEAR.TEST.5.MAT2>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Vietnam, grade 5, Reading - Level 2, scores in indicated level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_VNM.LEAR.TEST.5.READ2>（访问日期：2026-12-19）
