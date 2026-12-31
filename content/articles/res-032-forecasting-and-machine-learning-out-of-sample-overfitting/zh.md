---
lang: zh-CN
title: 预测与机器学习：样本外、过拟合与基线
slug: forecasting-and-machine-learning-out-of-sample-overfitting
summary: 预测模型的成败不在训练集，而在样本外。基线、滚动窗口、过拟合和多重比较决定模型是否真的有用；复杂模型若输给简单基线，复杂就是成本而不是优势。
---

## 研究问题

一个预测模型在训练集上拟合得很好，是否说明它未来也能预测？答案通常是否定的。本文讨论三个判断标准：样本外误差是否低于基线、模型是否过拟合、比较是否经过多重检验校正[1]。

## 数据

需要时间序列或面板数据、预测目标、特征集、训练/验证/测试切分、滚动窗口长度和缺失值处理。时间序列不能随机打乱，否则未来信息会泄漏到训练集；横截面数据也要防止同一实体跨集合泄漏[2]。

## 方法

预测误差常用 RMSE：

$$
RMSE = \sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}
$$

基线可以是最朴素预测（上期值、均值或随机游走）。复杂模型只有在样本外 RMSE 稳定低于基线时才有价值。训练集用于拟合，验证集用于调参，测试集只用于最终报告；三者不能混用[3][4]。

## 结果

假设基线 RMSE 为 10，复杂模型训练集 RMSE 为 6、测试集 RMSE 为 12。训练集更好看，但样本外更差，说明过拟合。若复杂模型测试集 RMSE 为 8，相对基线改善 20%，但还要看不同窗口是否稳定，以及是否经过多重比较校正。

## 稳健性

换滚动窗口、换预测期限、换特征集、换随机种子，检查 RMSE 排名是否稳定。若模型只在某个窗口胜出，可能是数据挖掘。稳健性报告应包含均值、分布和最差窗口，而不只是平均改善。

## 局限

第一，数据泄漏；第二，样本外过短；第三，结构性变化；第四，多重比较；第五，基线太弱；第六，评价指标与决策目标不一致。出现这些条件时，模型排名可能失真。

## 复现

固定数据切分与随机种子，报告基线、验证集和测试集 RMSE；提供特征清单和调参范围；检查泄漏与多重比较；把最差窗口和置信区间一起报告。复现的目标是让读者能判断模型是否真的超过基线。

## 延伸判读

样本外比较要先把“基线”写死，再谈模型。可以设三个情景：基线用上月均值，线性模型只用两个变量，复杂模型加入十个特征；三者都在同一训练窗、同一测试窗、同一损失函数下比较。若复杂模型只在测试集低 5%，但训练集低 40%，差异更像过拟合而不是预测能力。还要报告测试误差的波动区间：滚动十次，若八次赢基线才算稳定；只赢一次，可能只是样本切分巧合。成本也要进决策：数据清洗、监控和重训的人力，若超过误差下降带来的收益，模型再准也不值得上线。


## 图表

<figure>
  <svg role="img" aria-labelledby="fig-res-032-1-title fig-res-032-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-1-title">基线到样本外预测的机制链</title>
    <desc id="fig-res-032-1-desc">基线 10 10，训练 RMSE 6 6，测试 RMSE 12 12。基线 10、训练 6、测试 12 时，模型样本外更差。单位：误差单位，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">RMSE=√(Σ(y-ŷ)²/n)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">基线 10</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">10</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">朴素预测</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">均值</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">训练 RMSE 6</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">6</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">拟合</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">调参</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">测试 RMSE 12</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">12</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">样本外</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">过拟合</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">训练集好看不等于预测有用</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">基线 10、训练 6、测试 12 时，模型样本外更差</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：误差单位，数字为教学假设</text>
  </svg>
  <figcaption>图 1：基线 10，训练 RMSE 6，测试 RMSE 12。基线 10、训练 6、测试 12 时，模型样本外更差。单位：误差单位，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-032-2-title fig-res-032-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-2-title">样本外 RMSE 算例</title>
    <desc id="fig-res-032-2-desc">样本外 RMSE 算例。简单基线：训练 10，测试 10，结论 稳定；复杂模型：Train 6，Test 8，Verdict 改善 20%。只有测试集稳定低于基线，复杂模型才有价值；否则复杂只是成本。单位：误差单位与百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">基线 10；模型 8；改善 20%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">简单基线</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">训练</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">测试</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">稳定</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">复杂模型</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">训练</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">6</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">测试</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">8</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">改善 20%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">只有测试集稳定低于基线，复杂模型才有价值；否则复杂只是成本</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：误差单位与百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：样本外 RMSE 算例。简单基线：训练 10，测试 10，结论 稳定；复杂模型：Train 6，Test 8，Verdict 改善 20%。只有测试集稳定低于基线，复杂模型才有价值；否则复杂只是成本。单位：误差单位与百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-032-3-title fig-res-032-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-3-title">训练集与测试集的评价对比</title>
    <desc id="fig-res-032-3-desc">训练集与测试集的评价对比。训练集：用途 拟合，偏差 乐观，结论 不可报告；测试集：用途 最终评价，偏差 较小，结论 可报告。训练集用于学习，测试集用于判断；混用会高估模型。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">训练集</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">用途</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">拟合</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">偏差</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">乐观</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">不可报告</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">测试集</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">用途</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">最终评价</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">偏差</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">较小</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">结论</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">可报告</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">训练集用于学习，测试集用于判断；混用会高估模型</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：训练集与测试集的评价对比。训练集：用途 拟合，偏差 乐观，结论 不可报告；测试集：用途 最终评价，偏差 较小，结论 可报告。训练集用于学习，测试集用于判断；混用会高估模型。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-res-032-4-title fig-res-032-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-res-032-4-title">预测模型有效的 6 个条件</title>
    <desc id="fig-res-032-4-desc">预测模型有效的 6 个条件。无数据泄漏；基线合理；样本外足够；指标匹配；多重检验校正；结构稳定。6 项缺一，模型排名可能失真；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对切分、基线、泄漏与稳定性</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">无数据泄漏</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">时间顺序</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">基线合理</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">朴素预测</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">样本外足够</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">多窗口</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">指标匹配</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">决策目标</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">多重检验校正</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">数据挖掘</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">结构稳定</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">制度/技术</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，模型排名可能失真；是否可用取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：预测模型有效的 6 个条件。无数据泄漏；基线合理；样本外足够；指标匹配；多重检验校正；结构稳定。6 项缺一，模型排名可能失真；是否可用取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="p7-res-032-title p7-res-032-desc" viewBox="0 0 460 300" width="100%">
    <title id="p7-res-032-title">基线、训练与测试 RMSE</title>
    <desc id="p7-res-032-desc">基线 10、训练 6、测试 12；教学假设。</desc>
    <text x="18" y="26" fill="var(--muted)" font-size="10.5" font-family="inherit">RMSE</text>
    <line x1="180.0" y1="44" x2="180.0" y2="258" stroke="var(--border)" stroke-width="1.2"></line>
    <g>
      <text x="18" y="76" fill="var(--text)" font-size="11.5" font-family="inherit">基线</text>
      <rect x="180.0" y="60" width="175.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="363.0" y="76" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">10</text>
    </g>
    <g>
      <text x="18" y="130" fill="var(--text)" font-size="11.5" font-family="inherit">训练</text>
      <rect x="180.0" y="114" width="105.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="293.0" y="130" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">6</text>
    </g>
    <g>
      <text x="18" y="184" fill="var(--text)" font-size="11.5" font-family="inherit">测试</text>
      <rect x="180.0" y="168" width="210.0" height="24" rx="4" fill="var(--accent)"></rect>
      <text x="398.0" y="184" fill="var(--text)" font-size="12" font-weight="600" font-family="inherit" text-anchor="start">12</text>
    </g>
    <text x="180.0" y="278" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">0</text>
  </svg>
  <figcaption>图 5：基线、训练与测试 RMSE。基线 10、训练 6、测试 12；教学算例，不是模型实测。</figcaption>
</figure>



## 判读清单

最后提醒一个常被忽略的边界：样本外测试也会被重复使用。若同一测试集被用来挑模型、调阈值和写结论，它就不再是真正的样本外。应保留一个只打开一次的最终测试集，或使用滚动时间窗并记录每次尝试。报告时把失败模型也写进去，否则读者只看到幸存者。


## 模型对账单：训练、测试、基线

先写三个数：基线 RMSE 10、复杂模型训练 6、测试 12。训练集看起来好 40%，测试集却差 20%，这就是过拟合。测试集不是训练集的附属，它是另一张考卷。

再把滚动窗口放进来：三个窗口 7、9、13，均值 9.67，相对基线改善只有 3.3%，且不稳定。单次测试集好，不等于样本外稳定；窗口一换，结论可能反转。

对账单要四行：基线、训练、测试、滚动窗口；每行写样本、期间和预处理。若存在数据泄漏，测试 RMSE 6 也可能是假的；先查特征是否用了未来信息，再谈模型优劣。

反证条件：若测试集改善在多个滚动窗口持续、且没有泄漏，模型才值得保留；若训练好、测试差，回到基线或简化模型。残余风险是 regime change，新的市场状态会让历史窗口失效。

数据泄漏要查三类：特征是否用了未来信息、预处理是否在训练集外拟合、样本是否按时间随机拆分。若用未来收益率做特征，测试 RMSE 6 也可能是假的；先做时间序列切分，再谈模型。

滚动窗口还要看 regime：三个窗口 7、9、13，均值 9.67，但如果第三个窗口正好遇到结构突变，模型失效不是参数问题。记录每个窗口的宏观状态、波动率和样本量，才能解释不稳定。

把“模型复杂度”和“样本量”一起记：参数越多，训练集越容易拟合噪声；样本量不变而参数翻倍，测试误差通常上升。报告里写清特征数、样本数和训练/测试比例，读者才能判断 6 和 12 的差距是过拟合还是样本不足。

复核时先跑一个“无特征基线”：只用历史均值预测，得到 RMSE 10；再加入特征，若测试 RMSE 没有低于 10，复杂模型没有增量价值。基线不是形式，它是判断模型是否值得部署的最低门槛。

把过拟合拆成三种：参数过多、特征过多、窗口过短。参数过多让训练误差降到 6、测试误差升到 12；特征过多让模型记住噪声；窗口过短让一次结构突变主导结果。对账单上分别写参数数、特征数、窗口长度和样本量，才能定位是哪一种。

若测试误差随参数增加先降后升，拐点之前的复杂度才值得保留；若增加特征后测试误差不变，特征没有增量信息。最后用无特征基线 10 做门槛，测试 RMSE 低于 10 且滚动窗口稳定，模型才有部署价值。

最后做一次“删特征”测试：逐个删掉特征，若测试误差不变，说明该特征没有贡献；若删掉后误差大升，才保留。模型对账单不是参数越多越专业，而是每加一项都能说出测试集上的增量。若增量消失，回到基线；若增量只在训练集出现，回到数据切分。基线不是装饰，是部署前的最低门槛。

还要记录“尝试次数”。同一测试集被反复使用，次数越多，偶然的低误差越容易被选中；报告里写出尝试过的模型数和特征数，读者才能判断 6 是真信号还是挑选结果。

## 边界算例：训练 RMSE 6、测试 12，复杂模型输给基线 10

设基线 RMSE 10，复杂模型训练 6、测试 12；训练集看起来好 40%，测试集却差 20%，过拟合。若测试 RMSE 8，相对基线改善 20%，但还要看滚动窗口：三个窗口分别为 7、9、13，均值 9.67，改善只有 3.3%，且不稳定。若存在数据泄漏，测试 RMSE 6 也可能是假的。

反转条件是“样本外稳定改善且成本可控”：如果复杂模型在多个留出期都优于基线，推理成本可接受，才值得上线。边界在于，训练误差不是模型价值，基线是必须跨过的门槛；多重比较和泄漏会让“改善”变成幻觉。

以上数字均为教学假设，不是模型结果。

## 关联

- 继续读：滚动窗口与结构突变：模型什么时候失效（RES-041）、预测与机器学习：“预测任务”与“基线”的进阶专题（RES-056）、预测评估：适当评分规则、基线与概率校准（RES-058）。
- 与 **RES-026 预测与机器学习** 的关系：母文给出模块总框架；本文把「样本外误差、基线与过拟合如何判断模型价值」单独拆开，落到可计算的例子和适用条件上。
- 与 **RES-031 回归与计量：系数、标准误与因果** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「样本外误差、基线与过拟合如何判断模型价值」。
- 与 **RES-033 另类数据与复杂系统：信号、噪声与网络** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「样本外误差、基线与过拟合如何判断模型价值」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. RMSE 题：基线 10、模型测试集 8。改善百分比是多少？若测试集 12 呢？
2. 过拟合题：训练集 RMSE 6、测试集 12、基线 10。模型是否值得使用？为什么？
3. 条件题：列出预测模型失效的三项条件，并说明每项如何影响样本外表现。
4. 用本文的框架说明「基线、RMSE 与样本外」与「训练/验证/测试与过拟合」之间的因果链，并给出一个可观察指标。
5. 结合《预测与机器学习：样本外、过拟合与基线》：把文中的基准数字换成另一个值，重算一次，并解释结果变化的方向和幅度。
6. 结合《预测与机器学习：样本外、过拟合与基线》：列出至少三项适用边界，并说明其中哪一项最容易被忽略。
7. 结合《预测与机器学习：样本外、过拟合与基线》：构造一个反例，使本文的结论不成立；写清反例需要的条件。
8. 结合《预测与机器学习：样本外、过拟合与基线》：如果只能保留一项检查，你会保留哪一项？说明它如何防止最严重的误判。
9. **反事实演算。** 从《预测与机器学习：样本外、过拟合与基线》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
10. **角色分析。** 选择文中一个主体，列出它在事件前后的收益、约束与信息集，再说明哪一项约束最可能因制度变化而松动；重点围绕“基线、RMSE 与样本外”。
11. **来源复核（高阶）。** 在《预测与机器学习：样本外、过拟合与基线》中，核心来源[1]《Introductory Statistics 2e, 12.5 Prediction》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：与 RES-026 预测与机器学习 的关系：母文给出模块总框架；本文把「样本外误差、基线与过拟合如何判断模型价值」单独拆开，落到可计算的例子和适用条件上。请结合《预测与机器学习：样本外、过拟合与基线》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 OpenStax 的《Introductory Statistics 2e, 12.5 Prediction》（https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：与 RES-026 预测与机器学习 的关系：母文给出模块总框架；本文把「样本外误差、基线与过拟合如何判断模型价值」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：预测模型的成败不在训练集，而在样本外。 作答时还应写出边界或反例：设基线 RMSE 10，复杂模型训练 6、测试 12；训练集看起来好 40%，测试集却差 20%，过拟合。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-032-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 用于核对本文关于「预测与机器学习」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] Frontiers in Big Data, 5, 979465 | 用于核对本文关于「预测与机器学习」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] OTexts, 2021 | 用于核对本文关于「预测与机器学习」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] scikit-learn documentation | 用于核对本文关于「预测与机器学习」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [5] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Adolescents out of school (% of lower secondary school age)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Zambia, grade 5, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CE2, Mathematics, minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CM2, Mathematics, minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CP, Mathematics, under minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Barbara Illowsky; Susan Dean, *Introductory Statistics 2e, 12.5 Prediction*, OpenStax. https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction
2. Davide Chicco; Giuseppe Jurman, *The ABC recommendations for validation of supervised machine learning results in biomedical sciences*, Frontiers in Big Data, 5, 979465. https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full
3. Rob J. Hyndman and George Athanasopoulos, *Forecasting: Principles and Practice, 3rd edition*, OTexts, 2021. https://otexts.com/fpp3/
4. scikit-learn developers, *Common pitfalls and recommended practices*, scikit-learn documentation. https://scikit-learn.org/stable/common_pitfalls.html
5. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
6. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
7. World Bank. *Adolescents out of school (% of lower secondary school age) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SE.SEC.UNER.LO.ZS>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Zambia, grade 5, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_ZMB.LEAR.TEST.5.MAT>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Niger, CE2, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.20_NER.LEAR.TEST.CE2.MATH.MIN>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Niger, CM2, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.21_NER.LEAR.TEST.CM2.MATH.MIN>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics, under minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.22_NER.LEAR.TEST.CP.MATH.UNDERMIN>（访问日期：2026-12-19）
