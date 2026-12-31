---
lang: zh-CN
title: "预测与机器学习"
slug: forecasting-and-machine-learning
summary: "预测与机器学习真正要管的是时间边界、基线、验证方式与漂移监控，模型复杂度不是第一位。"
---


> 读完这一篇，你能按预测原点切分训练、验证和测试，读懂 MAE 的下降，并用“特征当时可得吗”和“样本外是否赢基线”两道门检查数据泄漏与虚假提升。

## 问题

**预测与机器学习**（forecasting and machine learning）要解决的是：给定历史数据与时间边界，能否对未来某个变量给出可检验的预测，并知道模型在什么条件下会失效。真正决定成败的是任务定义、基线、验证方式与漂移监控，不是模型复杂度[1][3][4][5]。

## 输入

**输入**（inputs）包括：预测对象、预测期（1 步还是多步）、可用信息的时间戳、特征的定义与更新频率、评估指标（误差、方向准确率或经济价值）。如果输入包含未来才知道的数据，模型再准也是泄漏[4]。

## 假设

**假设**（assumptions）包括：历史模式在未来一段时间内可复用；样本具有代表性；特征与目标的关系相对稳定；误差分布可用于评估。时间序列还假设顺序重要、不能随机打乱；结构性断点会让历史关系失效。

**机器学习**（machine learning）额外假设训练与测试同分布；若分布漂移，模型性能会下降。可解释性方法（特征重要性、部分依赖）也有假设，不能直接当作因果关系[2][4]。

## 步骤

**步骤**（steps）可以归为四组动作：定任务（预测对象、期限、指标与时间边界）；建基线（上一期值或历史均值）；按时间验证（按时间切分、特征防泄漏、模型选择与调参、留出评估）；上线后监控漂移与误差。

示例：用 2010—2019 年数据训练、2020—2021 年验证、2022—2024 年测试；所有特征只能使用预测时点之前可得的信息。基线是“下个月的通货膨胀等于本月”，任何模型都必须先打败这个基线[3][4]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-res-026-chain-title fig-res-026-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-res-026-chain-title">预测与机器学习：三段判断链</title>
    <desc id="fig-res-026-chain-desc">定任务：预测对象、期限与指标；按时间验证：训练、验证、测试分开；监控漂移：上线后的误差与分布</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">定任务</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">预测对象、期限与指标</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">按时间验证</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">训练、验证、测试分开</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">监控漂移</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">上线后的误差与分布</text>
  </svg>
  <figcaption>图 1：预测与机器学习的三段判断链——定任务 → 按时间验证 → 监控漂移。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure id="figure-time-split">
  <svg role="img" aria-labelledby="fig-time-split-title fig-time-split-desc" viewBox="0 0 480 200" width="100%">
    <title id="fig-time-split-title">按时间切分训练、验证与测试</title>
    <desc id="fig-time-split-desc">一条从左到右的时间轴，2010 至 2019 为训练段，2020 至 2021 为验证段，2022 至 2024 为测试段；三段按真实年数比例绘制，按时间顺序排列，不能随机打乱。</desc>
    <line x1="60" y1="120" x2="440" y2="120" stroke="var(--border)" stroke-width="2"></line>
    <rect x="60" y="70" width="253.3" height="30" rx="4" fill="var(--accent)" opacity="0.75"></rect>
    <rect x="313.3" y="70" width="50.7" height="30" rx="4" fill="var(--gold)" opacity="0.6"></rect>
    <rect x="364" y="70" width="76" height="30" rx="4" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <g fill="var(--text)" font-size="10.5" font-family="inherit">
      <text x="62" y="58">训练 2010–2019（10 年）</text>
      <text x="338" y="40" text-anchor="middle">验证</text><text x="338" y="88" text-anchor="middle">2020–21</text>
      <text x="368" y="58">测试 2022–2024</text>
      <text x="60" y="142">过去</text><text x="410" y="142">未来</text>
      <text x="60" y="170">时间只向前：先训练，再验证，测试；不得打乱或使用未来信息。</text>
    </g>
  </svg>
  <figcaption>图 2：这条时间线按时间顺序切分训练、验证与测试；三段宽度按 10 年、2 年、3 年的真实年数比例绘制（每 1 年 25.33 像素）。随机打乱会把未来信息带进训练；正确做法是先按预测原点切块，再在训练块内做交叉验证。示例年份为教学设定。</figcaption>
</figure>

一个教学算例：测试期真实通胀为 2.0%、2.2%、2.1%，朴素基线用上月值预测为 1.9%、2.0%、2.2%，MAE=(0.1+0.2+0.1)/3≈0.133 个百分点；某模型预测 2.0%、2.1%、2.0%，MAE=(0+0.1+0.1)/3≈0.067 个百分点，误差约减半。若模型只把 MAE 降到 0.12，却带来更大的峰值误差、更高的维护成本或更差的解释性，就不值得替换基线。数值为教学假设，不是某国通胀数据。

## 图解：MAE 降了多少，以及提升是否可信

前两张图讲操作顺序和时间切分；下面两张图把测试集上的误差下降画成数量，并用决策树检查这个下降是不是来自未来信息或过拟合。

<figure>
  <svg role="img" aria-labelledby="fig-mae-bars-title fig-mae-bars-desc" viewBox="0 0 440 240" width="100%">
    <title id="fig-mae-bars-title">测试集 MAE：基线 0.133，模型 0.067</title>
    <desc id="fig-mae-bars-desc">在 2022–2024 测试集上，基线 MAE 约 0.133，模型 MAE 约 0.067，下降约 0.066，即约 49.6%。这是单点估计，没有置信区间；不能据此断言模型在别的时期或别的样本上也稳定。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">测试集 MAE 从 0.133 降到 0.067，约 −49.6%</text>
    <line x1="70" y1="180" x2="400" y2="180" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="110" y="80" width="80" height="100" fill="var(--muted)" opacity="0.5"/>
    <rect x="250" y="129.6" width="80" height="50.4" fill="var(--accent)" opacity="0.75"/>
    <g font-family="inherit" font-size="10" text-anchor="middle">
      <text x="150" y="70" fill="var(--text)">基线 0.133</text><text x="290" y="120" fill="var(--text)">模型 0.067</text>
      <text x="150" y="200" fill="var(--muted)">只用历史均值/简单规则</text><text x="290" y="200" fill="var(--muted)">加入特征与模型</text>
      <text x="220" y="222" fill="var(--gold)">下降约 0.066（相对基线 −49.6%）</text>
    </g>
    <text x="20" y="238" font-size="8.5" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：与目标同量纲的平均绝对误差；2022–2024 测试集、0.133/0.067 为教学示例。</text>
  </svg>
  <figcaption>图 3：2022–2024 测试集上，基线 MAE 约 0.133，模型 MAE 约 0.067，下降约 0.066，即相对基线约 −49.6%。这是单点估计，没有置信区间，不能据此断言模型在别的时期或别的样本上也稳定。单位与目标同量纲；数字为教学示例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-leakage-tree-title fig-leakage-tree-desc" viewBox="0 0 340 354" width="100%">
    <title id="fig-leakage-tree-title">从预测原点检查泄漏、基线和解法</title>
    <desc id="fig-leakage-tree-desc">先问每个特征在预测原点是否已经可得；若否，就是数据泄漏，必须删掉或改用当时可得版本。若是，再问样本外是否真的赢过基线；若否，不要部署。若是，仍要监控漂移并定期重训。时间切分和样本外比较是两道不同的门。</desc>
    <text x="16" y="22" font-size="10.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">两道门：先防泄漏，再问是否有用</text>
    <g font-family="inherit">
      <rect x="14" y="36" width="312" height="72" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="26" y="52" font-size="8.2" fill="var(--muted)" text-anchor="start">第 1 道门</text>
      <text x="26" y="70" font-size="9.3" font-weight="650" fill="var(--text)" text-anchor="start">特征在预测原点已经可得吗？</text>
      <text x="26" y="86" font-size="8.4" fill="var(--text)" text-anchor="start">否 → 数据泄漏：删掉或改用当时可得版本</text>
      <text x="26" y="100" font-size="8.2" fill="var(--muted)" text-anchor="start">不是“后来能拿到”</text>
    </g>
    <text x="170" y="122" font-size="8.4" fill="var(--muted)" font-family="inherit" text-anchor="middle">是 ↓</text>
    <g font-family="inherit">
      <rect x="14" y="126" width="312" height="76" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="26" y="142" font-size="8.2" fill="var(--muted)" text-anchor="start">第 2 道门</text>
      <text x="26" y="160" font-size="9.3" font-weight="650" fill="var(--text)" text-anchor="start">样本外真的赢过基线吗？</text>
      <text x="26" y="176" font-size="8.4" fill="var(--text)" text-anchor="start">否 → 不要部署：回到基线或改问题</text>
      <text x="26" y="190" font-size="8.2" fill="var(--muted)" text-anchor="start">同一测试期、同一指标</text>
    </g>
    <text x="170" y="212" font-size="8.4" fill="var(--muted)" font-family="inherit" text-anchor="middle">是 ↓</text>
    <g font-family="inherit">
      <rect x="14" y="216" width="312" height="58" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
      <text x="26" y="238" font-size="9.3" font-weight="650" fill="var(--text)" text-anchor="start">可以部署，但要监控漂移</text>
      <text x="26" y="254" font-size="8.4" fill="var(--text)" text-anchor="start">定期重训、记录失败条件</text>
      <text x="26" y="267" font-size="8.2" fill="var(--muted)" text-anchor="start">两道门都过，也只是一次测试期的证据</text>
    </g>
    <line x1="16" y1="292" x2="324" y2="292" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="306" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">时间切分防偷看未来；样本外赢基线证明有用。</text>
    <text x="16" y="320" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">漂移、样本选择与成本仍可能让上线失败。</text>
    <text x="16" y="334" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图为检查流程，不是模型选择或投资建议。</text>
  </svg>
  <figcaption>图 4：先问每个特征在预测原点是否已经可得，若否就是数据泄漏，必须删掉或改用当时可得版本；若是，再问样本外是否真的赢过基线，若否不要部署；若是，仍要监控漂移并定期重训。时间切分回答“有没有偷看未来”，样本外赢基线回答“模型有没有用”，两道门不能互相替代。图为检查流程，不是模型选择或投资建议。</figcaption>
</figure>

## 结果解读

**结果解读**（interpreting results）要报告样本外误差、误差的时间分布与方向准确率；区分统计显著与经济可用。模型在测试集上好，不等于在实盘或政策场景中可用；交易成本、决策延迟与阈值选择都会改变结果[2][3]。

## 失败条件

**失败条件**（failure conditions）包括：数据泄漏（未来信息进入特征）；随机切分时间序列；过拟合；样本外测试被反复用于调参；分布漂移与结构性断点；评估指标与决策目标不一致。模型失败，问题常常出在任务定义和验证设计上，而不在算法[4][5]。

## 复现与验证

**复现与验证**（reproduction）要求固定数据版本、特征代码、随机种子与超参数；保存训练/验证/测试切分；报告基线对比与敏感性。外部验证（不同时间段、不同地区）比单一样本内的交叉验证更能暴露漂移风险[1][2][3][5]。

<!-- kp-supplement:start -->
## 知识点精读

### 预测任务

**定义**：预测任务定义要预测的目标、时间范围、损失函数和可接受错误，分为回归、分类、排序和概率预测。

**机制**：目标决定特征、验证和评价；回归预测连续值，分类预测类别，概率预测给分布，损失函数影响优化重点。

**例子**：例如预测下月收益是回归，预测是否违约是分类，预测违约概率是概率模型。

**边界**：任务不是模型选择；目标泄漏、时间范围和损失错配会使模型优化错误，准确率高也不代表经济有用，预测目标需与决策一致。

### 基线

**定义**：基线是简单、透明、可复现的参照预测，如历史均值、朴素外推、随机猜测或线性模型。

**机制**：基线用于判断复杂模型是否真正改进；没有基线的高准确率可能只是任务简单或数据泄漏。

**例子**：例如预测明天价格用今天价格作基线，复杂模型必须显著超过它。

**边界**：基线不是形式；基线太弱会高估模型，太强会掩盖可行改进，基线也需同样数据和评估口径，时间序列基线尤其重要。

### 训练验证测试

**定义**：训练集用于拟合模型，验证集用于调参和选择，测试集用于最终评估；时间序列需按时间切分。

**机制**：训练-验证-测试分离防止过拟合；交叉验证提高样本利用，但时间序列不能随机打乱，否则泄漏未来。

**例子**：例如用 2010—2018 训练、2019 验证、2020—2022 测试，避免未来信息进入训练。

**边界**：切分不是机械步骤；时间泄漏、重叠样本和多次测试会使测试集失效，验证集被反复使用也会过拟合，分布漂移使历史测试不代表未来。

### 特征

**定义**：特征是模型输入的变量或变换，如收益率、估值、宏观指标、文本和交互项。

**机制**：特征工程把原始数据转为可学习信号；标准化、编码、缺失处理和特征选择影响模型；特征应与预测时点可得。

**例子**：例如用市盈率、动量和波动率作为选股特征，做标准化和缺失填补。

**边界**：特征不是越多越好；泄漏、共线性、噪声和维度灾难会降低泛化，特征重要性也可能不稳定，领域知识比自动生成更重要。

### 可解释性

**定义**：可解释性说明模型为何给出预测，方法包括特征重要性、部分依赖、SHAP、规则和代理模型。

**机制**：全局解释看整体模式，局部解释看单次预测；解释应稳定、可验证并与领域机制一致。

**例子**：例如 SHAP 显示某笔违约预测主要受负债率和逾期次数驱动。

**边界**：可解释不等于因果；重要性受相关和尺度影响，代理模型可能失真，解释也可能事后合理化，复杂交互难以完全呈现。

### 漂移与评估

**定义**：漂移是数据分布、关系或目标随时间变化，评估是用准确率、召回率、校准、经济收益等衡量预测。

**机制**：数据漂移、概念漂移和标签漂移改变模型表现；监控、再训练和校准维持效果。

**例子**：例如利率 regime 变化使历史违约模型失效，需重新校准和更新特征。

**边界**：评估不是单一准确率；类别不平衡、成本不对称和时间变化使指标失真，漂移检测有滞后，再训练也可能引入不稳定。
### 数据与制度核对：预测

把“预测”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“机器学习”时尤其要写明基期和折算方法。

第三是制度边界。样本外检验在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：预测

学习“预测”最容易停在定义。真正要练的是把它和“机器学习”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“样本外检验”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，预测的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，机器学习的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“预测”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“机器学习”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：预测任务、基线、训练验证测试

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 预测任务 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 基线 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 训练验证测试 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（RES-M09）

本模块登记了 6 个知识点：预测任务、基线、训练验证测试、特征、可解释性、漂移与评估。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 预测任务（关联主文：RES-026、RES-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 基线（关联主文：RES-026、RES-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 训练验证测试（关联主文：RES-026、RES-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 特征（关联主文：RES-026、RES-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 可解释性（关联主文：RES-026、RES-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 漂移与评估（关联主文：RES-026、RES-032）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：特征泄漏与交叉验证：时间序列机器学习的常见陷阱（RES-070）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| RES-017 | 领先滞后与预测 | 先修 |
| RES-013 | 线性回归入门 | 建议阅读 |
| RES-020 | 回测与前视偏差 | 建议阅读 |
| RES-022 | 样本外与过拟合 | 建议阅读 |
- 背景入口：[6][7] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 概念辨别：说明为什么时间序列不能随机划分训练集与测试集。
2. 计算或推理：给出一个朴素基线，并说明它为什么必须先于复杂模型建立。
3. 适用条件：举一个数据泄漏的例子，并说明如何避免。
4. **来源复核（高阶）。** 在《预测与机器学习》中，核心来源[1]《Introductory Statistics 2e, 12.5 Prediction》（OpenStax, Rice University）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：| RES-017 | 领先滞后与预测 | 先修 |。请结合《预测与机器学习》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《预测与机器学习》的「预测任务」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《预测与机器学习》对「预测任务」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《预测与机器学习》的「基线」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《预测与机器学习》对「基线」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《预测与机器学习》的「训练验证测试」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《预测与机器学习》对「训练验证测试」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 时间序列的相邻观测相关，未来值依赖过去；随机划分会让模型在训练中看到测试期之前/之后的信息，评估被高估。应按时间切块，并留出缓冲期。

**2.** 基线可以是“下月等于本月”或历史均值；它给出最低参照，暴露模型是否真的学到信号。复杂模型若连基线都打不败，就没有使用价值。

**3.** 例如用当月修订后的 GDP 预测当月市场反应，而修订数据在预测时点还不可得。避免方法是按预测原点保存数据快照、给每个特征标注可得时间，并在管线中做时间戳审计。

**4.** 参考答案：来源[1]为 OpenStax, Rice University 的《Introductory Statistics 2e, 12.5 Prediction》（https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction，访问日期 2026-11-21），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：| RES-017 | 领先滞后与预测 | 先修 |。结合本文的核心内容：例子：例如预测下月收益是回归，预测是否违约是分类，预测违约概率是概率模型。 作答时还应写出边界或反例：例子：例如预测下月收益是回归，预测是否违约是分类，预测违约概率是概率模型。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：预测任务定义要预测的目标、时间范围、损失函数和可接受错误，分为回归、分类、排序和概率预测。 机制：目标决定特征、验证和评价；回归预测连续值，分类预测类别，概率预测给分布，损失函数影响优化重点。

**7.** 参考答案：边界：任务不是模型选择；目标泄漏、时间范围和损失错配会使模型优化错误，准确率高也不代表经济有用，预测目标需与决策一致。 例子：例如预测下月收益是回归，预测是否违约是分类，预测违约概率是概率模型。

**8.** 参考答案：定义：基线是简单、透明、可复现的参照预测，如历史均值、朴素外推、随机猜测或线性模型。 机制：基线用于判断复杂模型是否真正改进；没有基线的高准确率可能只是任务简单或数据泄漏。

**9.** 参考答案：边界：基线不是形式；基线太弱会高估模型，太强会掩盖可行改进，基线也需同样数据和评估口径，时间序列基线尤其重要。 例子：例如预测明天价格用今天价格作基线，复杂模型必须显著超过它。

**10.** 参考答案：定义：训练集用于拟合模型，验证集用于调参和选择，测试集用于最终评估；时间序列需按时间切分。 机制：训练-验证-测试分离防止过拟合；交叉验证提高样本利用，但时间序列不能随机打乱，否则泄漏未来。

**11.** 参考答案：边界：切分不是机械步骤；时间泄漏、重叠样本和多次测试会使测试集失效，验证集被反复使用也会过拟合，分布漂移使历史测试不代表未来。 例子：例如用 2010—2018 训练、2019 验证、2020—2022 测试，避免未来信息进入训练。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-RES-026-01"></div>

<div data-photo="PH-RES-026-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax, Rice University | 该节说明用回归方程做预测、预测区间与外推风险；预测值依赖模型与样本范围，超出样本范围的外推不可靠。本文用其支持预测任务与基线/误差解释。 |
| [2] Frontiers in Big Data 5, 979465 | 文章给出监督学习结果验证建议：训练/验证/测试分离、避免数据泄漏、报告交叉验证与置信区间、比较基线、避免测试集反复调参；强调结果可复现与外部验证。本文用其支持验证设计与过拟合控制。 |
| [3] OTexts, 2021 | 该书覆盖时间序列探索、基准方法、训练/测试切分、时间序列交叉验证、预测准确度与残差诊断；强调测试集不能用于模型开发，朴素基准必须先建立。本文用其支持时间切分、基线与预测评估。 |
| [4] scikit-learn documentation | 文档说明数据泄漏（在切分前做预处理、用未来信息构造特征）、时间序列随机切分、测试集反复调参、样本不均衡与评估指标选择等常见错误，并给出 pipeline 与时间序列切分建议。本文用其支持泄漏与验证设计。 |
| [5] Google Research, 2014 | 论文指出机器学习系统有隐藏依赖、数据依赖、反馈回路、未稳定输入与变化的外部世界；模型上线后需要监控、测试与所有权，性能会随分布漂移下降。本文用其支持漂移监控与上线后验证。 |
| [6] NIST | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] OECD | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [8] World Bank | 世界银行世界发展指标（WDI）“Adolescent fertility rate (births per 1,000 women ages 15-19)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in highest level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Niger, CP, Mathematics, minimal competency (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“National assessment for learning outcomes in Albania, grade 9, Mathematics (mean score)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“National assessment for learning outcomes in Côte d'Ivoire, lower secondary (BEPC), mean score of all subjects”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. OpenStax. *Introductory Statistics 2e, 12.5 Prediction*. OpenStax, Rice University. https://openstax.org/books/introductory-statistics-2e/pages/12-5-prediction（访问日期：2026-10-30）
2. Davide Chicco; Giuseppe Jurman. *The ABC recommendations for validation of supervised machine learning results in biomedical sciences*. Frontiers in Big Data, 5, 979465. https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2022.979465/full（访问日期：2026-10-30）
3. Rob J. Hyndman and George Athanasopoulos. *Forecasting: Principles and Practice*, 3rd edition. OTexts, 2021. https://otexts.com/fpp3/（访问日期：2026-11-21）
4. scikit-learn developers. *Common pitfalls and recommended practices*. scikit-learn documentation. https://scikit-learn.org/stable/common_pitfalls.html（访问日期：2026-11-21）
5. D. Sculley et al. *Machine Learning: The High-Interest Credit Card of Technical Debt*. Google Research, 2014. https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/（访问日期：2026-11-21）
6. National Institute of Standards and Technology. *NIST data and standards*. NIST. <https://www.nist.gov/>（访问日期：2026-11-25）
7. OECD. *OECD data*. OECD. <https://www.oecd.org/>（访问日期：2026-11-25）
8. World Bank. *Adolescent fertility rate (births per 1,000 women ages 15-19) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/SP.ADO.TFRT>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in highest level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_GEO.LEAR.TEST.9.MAT.HIGHEST>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Niger, CP, Mathematics, minimal competency (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_NER.LEAR.TEST.CP.MATH.MIN>（访问日期：2026-12-19）
11. World Bank. *National assessment for learning outcomes in Albania, grade 9, Mathematics (mean score) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_ALB.LEAR.TEST.9.MAT.MEAN>（访问日期：2026-12-19）
12. World Bank. *National assessment for learning outcomes in Côte d'Ivoire, lower secondary (BEPC), mean score of all subjects — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.2_CIV.LEAR.TEST.SEC.ALL.MEAN>（访问日期：2026-12-19）
