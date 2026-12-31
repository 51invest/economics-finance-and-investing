---
lang: zh-CN
title: "行为实验与公共服务"
slug: behavior-experiments-and-public-services
summary: "行为经济学用可观察的偏差修正标准模型，实验与公共服务则把这些偏差转化为可检验、可撤回的政策工具。"
---


## 定义

**行为经济学**（behavioral economics）研究人在注意力、记忆、风险感知和社会比较受限时，实际决策与标准理性模型的偏离；**公共服务的实验评估**（experimental evaluation of public services）则用随机对照或准实验判断一项干预是否真的改变了结果[1][3]。它不把“非理性”当作道德评价，而是把可观察的偏差写成可检验的机制。

## 直觉

同样是参加养老储蓄计划，表格自动勾选“参加”、需要自己主动勾选“参加”，两种安排的参与率可能差很多。人们并没有突然更爱储蓄；是默认选项降低了决策成本。行为干预的力量常来自这些看似微小的安排，而不是更大的补贴。

## 正式表达

### 有限理性

**有限理性**（bounded rationality）指决策者受注意力、计算能力、时间与信息限制，无法穷尽所有选项。常见表现包括：只比较显眼维度、对默认值有惰性、把名义变化当成实际变化、对损失和收益的反应不对称[3]。

### 偏好

偏好不是固定不变的：标准消费模型把偏好视为给定，并用效用与预算约束求最优[2]；行为经济学则指出**参照点**（reference point）改变得失判断，**框架**（framing）改变同一信息的表达效果，**现时偏好**（present bias）让人高估当下收益[1]。分析时要写清楚偏好的对象、时间尺度与参照点。

### 实验

**随机对照试验**（randomized controlled trial, RCT）把对象随机分到处理组与对照组，用结果差估计干预效应。以下设计清单是本文的方法性归纳：实验设计要预先写清样本、随机化单位、主要结果、统计功效与停止规则；观察性设计则要处理选择偏差与遗漏变量。

### 行为干预

**行为干预**（behavioral intervention）包括默认选项、简化流程、提醒、社会规范反馈和承诺机制。它们改变的是决策环境，不是直接命令；效果通常依赖场景，不能把一次实验的成功直接复制到另一个群体[3]。

### 医疗健康与公共服务

在医疗与公共服务中，行为干预常用于提高参保、预约到场、用药依从与筛查参与。评估时要同时看结果指标、公平性（是否只帮到本来就更容易行动的人）与长期维持效果[3][4]；这三项是本文归纳的评估维度，具体指标取决于项目。

## 适用条件

1. 行为偏差的标签必须能被独立测量；只凭故事解释“为什么”不是因果证据。
2. RCT 的外部效度依赖样本、场景与实施方式；在一个城市有效，不代表在另一个城市同样有效。
3. 干预可能带来意想不到的替代行为或公平问题；评估要预设这些风险，而不是事后挑选指标。
4. 公共服务的伦理与隐私约束高于普通营销实验；随机化与数据使用需要合法授权。

## 例子与计算

假设一项养老储蓄计划在两个社区推行：A 社区采用“默认参加、可退出”，B 社区采用“默认不参加、需主动加入”。两社区其他条件相近，数字为本文教学假设。

| 安排 | 默认状态 | 参加率 |
| --- | --- | ---: |
| A 社区 | 参加 | 85% |
| B 社区 | 不参加 | 55% |

差异为 30 个百分点，但不能立刻断言“默认选项造成 30 个百分点”。还要检查两社区的人口、收入与宣传力度是否可比；若不可比，差异可能来自选择偏差。即使差异真是干预造成的，也要看新增参加者是否持续缴费、是否选择了不合适的产品，以及退出是否足够容易。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-eco-030-chain-title fig-eco-030-chain-desc" viewBox="0 0 560 310" width="100%">
    <title id="fig-eco-030-chain-title">行为实验与公共服务：三段判断链</title>
    <desc id="fig-eco-030-chain-desc">有限理性与偏好：偏差来自注意力、默认选项与社会规范；实验识别：随机对照把因果与相关分开；干预与公平：落地前检查覆盖、成本与副作用</desc>
    <rect x="0.5" y="0.5" width="559" height="309" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <rect x="24" y="16" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="16" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="35" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">起点</text>
    <text x="44" y="56" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">有限理性与偏好</text>
    <text x="44" y="76" font-size="10.5" fill="var(--secondary)" font-family="inherit">偏差来自注意力、默认选项与社会规范</text>
    <line x1="280" y1="102" x2="280" y2="108" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 106 L280 110 L284 106" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="112" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="112" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="131" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">机制</text>
    <text x="44" y="152" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">实验识别</text>
    <text x="44" y="172" font-size="10.5" fill="var(--secondary)" font-family="inherit">随机对照把因果与相关分开</text>
    <line x1="280" y1="198" x2="280" y2="204" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M276 202 L280 206 L284 202" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="24" y="208" width="512" height="86" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-width="1"/>
    <rect x="24" y="208" width="5" height="86" rx="2.5" fill="var(--accent)"/>
    <text x="44" y="227" font-size="9.5" letter-spacing="1.1" fill="var(--accent)" font-family="inherit">判断</text>
    <text x="44" y="248" font-size="13" font-weight="650" fill="var(--text)" font-family="inherit">干预与公平</text>
    <text x="44" y="268" font-size="10.5" fill="var(--secondary)" font-family="inherit">落地前检查覆盖、成本与副作用</text>
  </svg>
  <figcaption>图 1：行为实验与公共服务的三段判断链——有限理性与偏好 → 实验识别 → 干预与公平。三段是判断链，不是唯一路径；图中文字取自本文正文，不含统计数据。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 常见误解

**行为经济学证明人都是非理性的。** 它研究的是特定条件下的系统性偏差，不是给所有人贴“非理性”标签；许多决策仍符合理性模型。

**一个小实验有效就能全国推广。** 外部效度、实施能力与公平性都要重新检验；复制失败在行为干预中很常见。

<!-- kp-supplement:start -->
## 知识点精读

### 有限理性

**定义**：有限理性指决策者受信息、时间、计算能力和注意力限制，只能采用启发式而非完全最优化。

**机制**：启发式降低认知成本，但会产生系统性偏差；框架、默认、可得性和情绪影响选择。

**例子**：例如面对复杂保险条款，消费者常选默认选项或只看保费，忽略赔付范围。

**边界**：有限理性不是愚蠢；启发式在熟悉环境可能有效，实验情境与真实高风险决策的差异限制了外推。

### 偏好

**定义**：行为经济学中的偏好并非固定揭示，而会在 elicitation、框架和社会情境中被 constructed。

**机制**：损失厌恶、参照点、默认和比较改变估值；相同结果因描述不同而被不同评价。

**例子**：例如同一手术成功率写成“90% 存活”或“10% 死亡”，患者选择可能不同。

**边界**：偏好建构不否定真实需求；测量工具、激励和情境会制造伪差异，政策不能借“助推”替代知情同意。

### 实验

**定义**：实验通过随机分配处理和控制条件识别因果效应，分为实验室、田野和自然实验。

**机制**：随机化平衡可观测和不可观测差异；样本、依从、 attrition 和外部效度决定结论。

**例子**：例如随机给一部分家庭发送节能提示，比较用电变化，可估计提示的因果效果。

**边界**：实验不是万能；小样本、策略性行为、伦理和短期窗口会限制结果，实验室行为也未必迁移到真实市场。

### 行为干预

**定义**：行为干预是用默认、提示、简化、社会规范或承诺工具改变选择架构，而不大幅改变经济激励。

**机制**：干预通过降低摩擦和注意力成本起作用；效果取决于目标行为、群体和持续暴露，可能衰减或产生反作用。

**例子**：例如自动加入退休储蓄计划提高参与率，但默认基金和缴费率也决定最终储蓄。

**边界**：助推不是中立；默认可能被操纵，干预效果异质，政府能力与透明问责决定是否应使用。

### 医疗健康与公共服务

**定义**：医疗健康与公共服务具有信息不对称、外部性、公平和供给约束，难以完全按普通市场定价。

**机制**：保险池、医生激励、等待时间、质量监管和预防服务共同决定结果；支付方式影响过度治疗和选择性收治。

**例子**：例如按项目付费可能鼓励多做检查，按人头付费则可能减少必要服务，需质量指标配合。

**边界**：公共服务不能只看效率；可及性、公平、信任和长期健康结果重要，市场机制和政府供给都可能有失灵。
### 数据与制度核对：行为经济学

把“行为经济学”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“有限理性”时尤其要写明基期和折算方法。

第三是制度边界。随机对照试验在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：行为经济学

学习“行为经济学”最容易停在定义。真正要练的是把它和“有限理性”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“随机对照试验”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，行为经济学的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，有限理性的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“行为经济学”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“有限理性”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：有限理性、偏好、实验

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 有限理性 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 偏好 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 实验 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M20）

本模块登记了 5 个知识点：有限理性、偏好、实验、行为干预、医疗健康与公共服务。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 有限理性（关联主文：ECO-030、ECO-046、ECO-057）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 偏好（关联主文：ECO-030、ECO-046、ECO-057）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 实验（关联主文：ECO-030、ECO-046、ECO-057）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 行为干预（关联主文：ECO-030、ECO-046、ECO-057）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 医疗健康与公共服务（关联主文：ECO-030、ECO-046、ECO-057）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。


### 知识点互查记录（ECO-M20）

复核本模块时，建议按“概念界定、机制链条、边界条件、例子复算、来源核对”五个环节逐项留痕：第1项围绕“有限理性”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第2项围绕“偏好”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第3项围绕“实验”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第4项围绕“行为干预”记录其定义出处、与相邻知识点的联系以及一个可复算例子；第5项围绕“医疗健康与公共服务”记录其定义出处、与相邻知识点的联系以及一个可复算例子；并把关联主文（ECO-030、ECO-046、ECO-057、ECO-030、ECO-046、ECO-057）中的同一表述相互对照。若发现口径不一致，应标明差异来自时间范围、样本对象还是指标定义，再决定修改正文还是收窄结论；复核完成后保留记录，供下一次更新按同一路径复查。

## 数值边界

设 10,000 人参加默认选项实验：默认加入参与率 72%，默认退出 45%，差 27 个百分点，即 2,700 人。若每人补贴 20 元、总成本 20 万元，每多一个参与者成本约 74 元；但效果可能在 12 个月后衰减到 2 个百分点。

边界在于样本、选择和外部有效性；默认效应不是万能，强制默认也可能损害选择自由。以上为教学假设。

## 关联

- 继续读：行为干预的规模化与伦理：默认选项何时越界（ECO-057）。
| 知识 ID | 标题 | 关系 |
| --- | --- | --- |
| ECO-004 | 边际与激励 | 先修 |
| ECO-013 | 价格指数与通胀 | 建议阅读 |
| ECO-014 | 就业与失业 | 建议阅读 |
| ECO-024 | 收入分配与不平等 | 建议阅读 |
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">行为实验与公共服务：机制链</title>
    <desc id="fig-batch-chain-desc">行为实验与公共服务 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行为实验与公共服务：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行为经济学用可观察的</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">偏差修正标准模型，实…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行为经济学用可观察</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的偏差修正标准模型</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，实验与公共服务则</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把这些偏差转化为可</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">检验、可撤回的政策…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：行为经济学（beh</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">avioral economics…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：行为经济学（b</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ehavioral</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">economics）研究人</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">在注意力、记忆、风</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">险感知和社会区分受…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一项养老储蓄计划</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">在两个社区推行：A…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一项养老储蓄计</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">划在两个社区推行：</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">A 社区采用“默认参</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">加、可退出”，B</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">社区采用“默认不参…</text>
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
  <figcaption>图 2：行为实验与公共服务的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">行为实验与公共服务：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行为实验与公共服务：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行为偏差的标签必须能被独立测量；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">只凭故事解释“为什么”不是因果证</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">据。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行为经济学证明人都是非理性的。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：行为实验与公共服务的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">行为实验与公共服务：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行为实验与公共服务：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行为经济学用可观察的偏差</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">修正标准模型，实验与公共…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行为偏差的标签必须能被独</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">立测量；只凭故事解释“为…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行为经济学证明人都是非理性的。</text>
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
  <figcaption>图 4：行为实验与公共服务的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-eco-030-behavior-experiments-and-public-services-zh-5-title fig-eco-030-behavior-experiments-and-public-services-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-030-behavior-experiments-and-public-services-zh-5-title">默认选项参与率（教学假设）</title>
    <desc id="fig-eco-030-behavior-experiments-and-public-services-zh-5-desc">默认选项参与率。默认加入与默认退出差 27 个百分点；框架效应不是小数。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">默认选项参与率</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">默认加入、默认退出、主动选择、提醒</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">72</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">48.24</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">24.48</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">72</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">默认加入</text>
<rect x="145.7" y="146.0" width="42.1" height="90.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="141.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">45</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">默认退出</text>
<rect x="220.9" y="160.0" width="42.1" height="76.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="155.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">38</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">主动选择</text>
<rect x="296.1" y="126.0" width="42.1" height="110.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="121.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">55</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">提醒</text>
<rect x="371.3" y="176.0" width="42.1" height="60.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="171.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">30</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">无提醒</text>
  </svg>
  <figcaption>图 5：默认选项参与率（教学假设）。默认加入与默认退出差 27 个百分点；框架效应不是小数；单位：%。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-eco-030-behavior-experiments-and-public-services-zh-6-title fig-eco-030-behavior-experiments-and-public-services-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-eco-030-behavior-experiments-and-public-services-zh-6-title">实验效应衰减（教学假设）</title>
    <desc id="fig-eco-030-behavior-experiments-and-public-services-zh-6-desc">实验效应衰减。第 12 个月效应降到 2 个百分点，统计显著不等于长期有效。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">实验效应衰减</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">0 到 24 个月，百分点</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">百分点</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">效应</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">显著线</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">8</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5.36</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">2.72</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 92.0 L148.0 126.5 L242.0 161.0 L336.0 195.5 L430.0 212.8" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">8</text>
<circle cx="148.0" cy="126.5" r="3.2" fill="var(--accent)"/><text x="148.0" y="119.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">6</text>
<circle cx="242.0" cy="161.0" r="3.2" fill="var(--accent)"/><text x="242.0" y="154.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">4</text>
<circle cx="336.0" cy="195.5" r="3.2" fill="var(--accent)"/><text x="336.0" y="188.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="430.0" cy="212.8" r="3.2" fill="var(--accent)"/><text x="430.0" y="205.8" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">1</text>
<path d="M54.0 195.5 L148.0 195.5 L242.0 195.5 L336.0 195.5 L430.0 195.5" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="54.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="148.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="148.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="242.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="242.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="336.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="336.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
<circle cx="430.0" cy="195.5" r="3.2" fill="var(--muted)"/><text x="430.0" y="188.5" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">2</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">3</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">6</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">12</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">24</text>
  </svg>
  <figcaption>图 6：实验效应衰减（教学假设）。第 12 个月效应降到 2 个百分点，统计显著不等于长期有效；单位：百分点。样本：本文教学算例。</figcaption>
</figure>

## 练习

1. 概念辨别：区分默认选项、框架效应与现时偏好，各举一个公共服务例子。
2. 计算或推理：在上例中，若 A 社区参加率 85%、B 社区 65%，差异是多少？还需要哪些信息才能判断因果？
3. 适用条件：说明一项行为干预在什么情况下可能扩大而不是缩小不公平。
4. 结合《行为实验与公共服务》：**边界检查。** 列出两个会让本文结论失效的条件，并说明你会用什么数据发现它们。
5. 结合《行为实验与公共服务》：**比较阅读。** 与同模块的另外一篇主文相比，本文多回答了哪个问题、少回答了哪个？
6. 结合《行为实验与公共服务》：**决策场景。** 给一个你熟悉的真实场景，写出做决定前必须核对的三项数据和一项反例。
7. **概念复述。** 用不超过三句话解释“行为经济学”，并举一个它不适用的小例子。
8. **机制链。** 把“行为经济学”到“有限理性”的传导写成三步，指出哪一步最依赖未言明的假设。
9. **图表解读。** 观察图 1“行为实验与公共服务：三段判断链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
10. **误解纠正。** 从本文“边界与误读”部分挑出一条关于“行为经济学”的常见误读，用一个反例或数量级估算说明它为什么不成立。
11. **来源复核（高阶）。** 在《行为实验与公共服务》中，核心来源[1]《Behavioral Economics》（Econlib, The Concise Encyclopedia of Ec…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
12. **跨文综合（高阶）。** 本文「关联」指出：| ECO-004 | 边际与激励 | 先修 |。请结合《行为实验与公共服务》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**11.** 参考答案：来源[1]为 Econlib, The Concise Encyclopedia of Economics 的《Behavioral Economics》（https://www.econlib.org/library/Enc/BehavioralEconomics.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**12.** 参考答案：| ECO-004 | 边际与激励 | 先修 |。结合本文的核心内容：行为经济学（behavioral economics）研究人在注意力、记忆、风险感知和社会比较受限时，实际决策与标准理性模型的偏离；公共服务的实验评估（experimental evaluation of public services）则用随机对照或准实验判断一项干预是否真的改变了结果[1][3]。 作答时还应写出边界或反例：行为偏差的标签必须能被独立测量；只凭故事解释“为什么”不是因果证据。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-030-01"></div>

<div data-photo="PH-ECO-030-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Econlib, The Concise Encyclopedia of Economics | 该条目支持本文关于西蒙1955年有限理性、卡尼曼与特沃斯基的前景理论关于得失不对称与参照点的概述，以及行为经济学对无界理性假设的批评。 |
| [2] OpenStax | 效用是消费者从商品组合获得的满足；预算约束列出可负担的组合；最优选择使各商品最后一单位每元边际效用相等。 |
| [3] World Bank | 人有自动与审慎两套思维系统；默认选项、框架、社会规范等可改变判断与行为；报告讨论行为洞察在公共服务与发展政策中的应用、评估与限制。 |
| [4] OECD Publishing | 2017 年报告汇集 100 多项行为洞察在公共政策中的应用，覆盖消费者保护、教育、能源、金融、健康、劳动市场、公共服务、税收与电信等；强调实验评估与可持续使用。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: International Trade Pillar 2: Quality of Public Services for the Facilitation of International Trade”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“110730:TRANSPORT SERVICES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“1107300:TRANSPORT SERVICES”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Coverage: Science Proficiency Level 2, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Coverage: Science Proficiency Level 3, Public schools”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Travel services (% of service imports, BoP)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Sendhil Mullainathan and Richard H. Thaler. *Behavioral Economics*. Econlib, The Concise Encyclopedia of Economics. https://www.econlib.org/library/Enc/BehavioralEconomics.html（访问日期：2026-10-30）
2. Steven A. Greenlaw; David Shapiro; Daniel MacDonald. *Principles of Economics 3e, 6.1 Consumption Choices*. OpenStax. https://openstax.org/books/principles-economics-3e/pages/6-1-consumption-choices（访问日期：2026-10-30）
3. World Bank. *World Development Report 2015: Mind, Society, and Behavior*. World Bank. https://documents1.worldbank.org/curated/en/645741468339541646/txt/World-development-report-2015-mind-society-and-behavior.txt（访问日期：2026-11-21）
4. OECD. *Behavioural Insights and Public Policy: Lessons from Around the World*. OECD Publishing. https://www.oecd.org/en/publications/behavioural-insights-and-public-policy_9789264270480-en.html（访问日期：2026-11-21）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *B-READY: International Trade Pillar 2: Quality of Public Services for the Facilitation of International Trade — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.IT.P2>（访问日期：2026-12-19）
8. World Bank. *110730:TRANSPORT SERVICES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/110730>（访问日期：2026-12-19）
9. World Bank. *1107300:TRANSPORT SERVICES — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1107300>（访问日期：2026-12-19）
10. World Bank. *Coverage: Science Proficiency Level 2, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_2.pub>（访问日期：2026-12-19）
11. World Bank. *Coverage: Science Proficiency Level 3, Public schools — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/2.0.cov.Scie.pl_3.pub>（访问日期：2026-12-19）
12. World Bank. *Travel services (% of service imports, BoP) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/BM.GSR.TRVL.ZS>（访问日期：2026-12-19）
