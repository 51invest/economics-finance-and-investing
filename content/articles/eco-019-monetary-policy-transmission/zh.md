---
lang: zh-CN
title: 货币政策传导
slug: monetary-policy-transmission
summary: 货币政策通过利率、信用、资产价格、汇率与预期影响总需求，从政策利率到产出和通胀存在时滞与漏损。
---


## 定义

**货币政策传导**（monetary policy transmission）是中央银行通过政策工具改变金融条件，进而影响总需求、产出、就业与通胀的过程。政策工具包括政策利率、准备金余额利率、资产购买与前瞻指引；渠道包括利率、信用、资产价格、汇率与预期 [1]。

## 直觉

央行降低政策利率，先影响银行间隔夜资金价格 [1][2]，再传导到贷款、债券和存款利率 [2]。融资成本下降使部分投资变得可行，资产价格上涨增加家庭财富，本币走弱提高出口竞争力 [1]。这些变化推高总需求 [3]，但需要时间，并会被银行风险偏好、债务和供给约束削弱。

## 正式表达

实际利率近似为 `r ≈ i - π^e`，`i` 为名义利率，`π^e` 为预期通胀。

传导链可写为：

`政策利率 i_p → 市场利率 i_m → 贷款利率 i_l` [2]；`投资 I、消费 C、净出口 NX → 总需求 AD → 产出 Y、价格 P` [3]。

`AD = C + I + G + NX`；投资与耐用消费品对实际利率更敏感。短期产出受需求影响，通胀响应通常更慢。

## 适用条件

1. **传导不完全。** 银行加点、固定利率合同和市场分割会使贷款利率不随政策利率一比一变化；资本不足或信贷配给也会削弱降息效果。
2. **零下限与时滞。** 名义利率接近零时常规降息空间有限 [1][3]；从政策到产出和通胀见效需要时间。
3. **供给冲击。** 紧缩能压低需求与通胀，但不能直接增加能源、粮食或劳动力供给，且会牺牲产出。
4. **开放经济。** 汇率、资本流动与外国政策会改变传导方向与强度。

边界说明：实际利率近似式 r≈i−π^e、总需求恒等式 AD=C+I+G+NX、政策时滞、不完全传导与信贷配给均不在登记来源的 supports 之内；资产购买与前瞻指引由 [1] 支撑。本文把它们作为教科书通识与模型假设给出，属方法学表述，不是登记来源的引证结论。

## 例子与计算

假设某央行把政策利率从 4.50% 降到 4.00%（-50 个基点，即 0.50 个百分点）。这是不指定币种的教学模型，下表中所有利率均为年化百分比；预期通胀为 2.00%，银行平均贷款加点 1.50 个百分点。某项目预期名义收益率为 5.75%（年化）。本例假设贷款加点不变，且政策利率的变化一比一传导到贷款利率。

| 环节 | 降息前 | 降息后 |
| --- | ---: | ---: |
| 政策利率 | 4.50% | 4.00% |
| 预期通胀 | 2.00% | 2.00% |
| 实际政策利率 | 2.50% | 2.00% |
| 贷款利率 | 6.00% | 5.50% |
| 项目名义收益率 | 5.75% | 5.75% |
| 项目是否可行 | 否 | 是 |

降息前贷款利率 6.00% 高于项目收益率 5.75%，项目不融资；降息后 5.50% 低于 5.75%，项目变得可行。这里的可行性判断直接比较名义贷款利率与名义项目收益率。以上均为教学假设，不代表任何央行的实际利率或项目。

<figure>
  <svg role="img" aria-labelledby="fig-trans-title fig-trans-desc" viewBox="0 0 420 210" width="100%">
    <title id="fig-trans-title">贷款利率降到项目收益率之下，项目由不可行变可行</title>
    <desc id="fig-trans-desc">水平数轴为百分率，零基线，每百分点四十五点七一四像素。上条为降息前贷款利率百分之六点零零，长度二百七十四点三像素；下条为降息后百分之五点五零，长度二百五十一点四像素。竖直虚线标在项目名义收益率百分之五点七五处：降息前利率条超过虚线，降息后不足。</desc>
    <line x1="60" y1="170" x2="380" y2="170" stroke="var(--border)" stroke-width="2"></line>
    <rect x="60" y="80" width="274.3" height="26" fill="var(--accent)" opacity="0.7"></rect>
    <rect x="60" y="130" width="251.4" height="26" fill="var(--gold)" opacity="0.85"></rect>
    <line x1="322.9" y1="55" x2="322.9" y2="165" stroke="var(--muted)" stroke-width="2" stroke-dasharray="5 3"></line>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="60" y="20">百分率（零基线，每 1 个百分点 = 45.714 像素）</text>
      <text x="64" y="74">降息前贷款利率 6.00% ⇒ 项目不可行</text>
      <text x="64" y="124">降息后贷款利率 5.50% ⇒ 项目可行</text>
      <text x="228" y="50">项目名义收益率 5.75%</text>
      <text x="60" y="192">政策利率 4.50→4.00%，实际 2.50→2.00%（通胀 2.00%）</text>
    </g>
  </svg>
  <figcaption>图 1：传导链条的落点——项目名义收益率固定 5.75%（虚线），贷款利率从 6.00% 降到 5.50% 后由&quot;高于收益率&quot;变成&quot;低于收益率&quot;，项目可行性翻转（零基线条形，每百分点 45.714 像素）。上游是政策利率 4.50%→4.00%、实际政策利率 2.50%→2.00%。数值为教学假设。</figcaption>
</figure>

图 1 只放大了链条的末端。图 2 把整条基准链连起来：政策利率下行先改变银行资金与市场利率，再传到贷款利率，最后才落到项目的可行性；每一环都可能被漏损削弱。

## 图解：从政策利率到项目

<figure id="figure-trans-chain">
  <svg role="img" aria-labelledby="fig-trans-chain-title fig-trans-chain-desc" viewBox="0 0 380 300" width="100%">
    <title id="fig-trans-chain-title">货币政策传导的基准链条</title>
    <desc id="fig-trans-chain-desc">四个环节：政策和市场利率从百分之四点五零降到百分之四点零零；贷款利率从百分之六点零零降到百分之五点五零；项目收益率保持百分之五点七五不变；项目由不可行变为可行。下方虚线框列出漏损：银行不传导、信用配给、需求不足、预期偏弱、供给约束。</desc>
    <g font-family="inherit">
      <rect x="4" y="44" width="88" height="84" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="98" y="44" width="88" height="84" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="192" y="44" width="88" height="84" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <rect x="286" y="44" width="88" height="84" rx="9" fill="var(--accent-soft)" stroke="var(--accent)"/>
      <g text-anchor="middle">
        <text x="48" y="66" font-size="11.2" font-weight="650" fill="var(--text)">政策 → 市场利率</text>
        <text x="48" y="88" font-size="11.2" font-weight="600" fill="var(--accent)">4.50→4.00%</text>
        <text x="48" y="106" font-size="10.2" fill="var(--secondary)">实际 2.50→2.00%</text>
        <text x="48" y="120" font-size="10.2" fill="var(--muted)">−50 bp</text>
        <text x="142" y="66" font-size="11.2" font-weight="650" fill="var(--text)">贷款利率</text>
        <text x="142" y="88" font-size="11.2" font-weight="600" fill="var(--accent)">6.00→5.50%</text>
        <text x="142" y="106" font-size="10.2" fill="var(--secondary)">加点 1.50pp</text>
        <text x="142" y="120" font-size="10.2" fill="var(--muted)">银行传导</text>
        <text x="236" y="66" font-size="11.2" font-weight="650" fill="var(--text)">项目收益率</text>
        <text x="236" y="88" font-size="11.2" font-weight="600" fill="var(--accent)">5.75% 不变</text>
        <text x="236" y="106" font-size="10.2" fill="var(--secondary)">名义、年化</text>
        <text x="236" y="120" font-size="10.2" fill="var(--muted)">融资前</text>
        <text x="330" y="66" font-size="11.2" font-weight="650" fill="var(--text)">投资可行性</text>
        <text x="330" y="88" font-size="11.2" font-weight="600" fill="var(--gold)">否 → 是</text>
        <text x="330" y="106" font-size="10.2" fill="var(--secondary)">贷款利率更低</text>
        <text x="330" y="120" font-size="10.2" fill="var(--muted)">临界点翻转</text>
      </g>
      <g stroke="var(--muted)" stroke-width="1.5">
        <line x1="92" y1="86" x2="95" y2="86"/>
        <path d="M95 82 L98 86 L95 90 z" fill="var(--muted)" stroke="none"/>
        <line x1="186" y1="86" x2="189" y2="86"/>
        <path d="M189 82 L192 86 L189 90 z" fill="var(--muted)" stroke="none"/>
        <line x1="280" y1="86" x2="283" y2="86"/>
        <path d="M283 82 L286 86 L283 90 z" fill="var(--muted)" stroke="none"/>
      </g>
      <rect x="4" y="154" width="372" height="72" rx="10" fill="var(--surface-2)" stroke="var(--border)" stroke-dasharray="5 4"/>
      <text x="18" y="176" font-size="11.2" font-weight="650" fill="var(--gold)">漏损会让链条变短</text>
      <text x="18" y="196" font-size="10.2" fill="var(--secondary)">银行不传导 · 信用配给 · 需求不足 · 预期偏弱 · 供给约束</text>
      <text x="18" y="214" font-size="10.2" fill="var(--muted)">这些因素会改变幅度和时滞，极端时可能使链条中断。</text>
      <text x="4" y="254" font-size="11.2" fill="var(--text)">判断落点只看一件事：贷款利率是否低于项目收益率。</text>
      <text x="4" y="276" font-size="10.2" fill="var(--muted)">实际利率、增长、时滞与信用条件决定这条链走得多快、多远。</text>
    </g>
  </svg>
  <figcaption>图 2：从政策利率到项目可行性的基准链条。图中数字与表 1 相同，均为教学假设；箭头表示基准情形，不表示必然发生，时滞和漏损会把链条拉长或削弱。</figcaption>
</figure>

## 常见误解

**央行直接决定房贷和信用卡利率。** 央行主要通过政策利率与准备金操作影响短端资金价格 [2]，其他利率还由市场、期限与信用风险决定。

**降息立刻提高 GDP。** 传导有时滞，且可能被信用条件、预期和供给约束抵消。

**货币政策可以精确控制通胀。** 通胀还受能源、粮食、汇率、工资与供给冲击影响。

**传导只通过利率。** 信用、资产价格、汇率和预期同样是渠道。

**低政策利率就是宽松政策。** 通胀更低时，低名义利率对应的实际利率仍可能偏紧；判断松紧要看实际利率 `r ≈ i - π^e`。

<!-- kp-supplement:start -->
## 知识点精读

### 利率渠道

**定义**：利率渠道是货币政策通过改变短期利率、进而影响借贷成本和资产价格来调节需求。

**机制**：政策利率下降降低融资成本、提高资产估值，刺激投资和耐用品消费；上升则相反，且存在时滞。

**例子**：例如降息后企业贷款建厂更便宜，家庭按揭月供下降，投资和消费可能增加。

**边界**：利率渠道在零利率附近、债务高企或预期悲观时可能失效；名义利率下降若实际利率仍高，刺激有限。

### 信用渠道

**定义**：信用渠道是货币政策通过银行信贷供给、利差和抵押条件影响企业融资，而不只通过无风险利率。

**机制**：银行依赖存款和批发融资，政策变化会改变可贷资金、风险偏好和信贷标准，放大或削弱政策效果。

**例子**：例如央行降息但银行担心坏账收紧审批，中小企业仍借不到钱，信用渠道削弱了降息效果。

**边界**：信用渠道强度取决于银行资本、监管和借款人质量；直接融资占比高的经济体对银行信贷依赖较低。

### 资产负债表渠道

**定义**：资产负债表渠道是政策通过资产价格、抵押品价值和债务负担改变借款人资产负债表，从而影响融资能力。

**机制**：降息抬升资产价格、减轻浮动利率债务，改善净值和抵押率；资产下跌则触发去杠杆和信贷收缩。

**例子**：例如房价下跌使家庭抵押品不足，银行减少贷款，家庭被迫削减消费，即使利率已经很低。

**边界**：该渠道可能加剧顺周期和分配不均；资产持有者受益更多，无资产家庭感受有限，估值也未必反映现金流。

### 政策工具

**定义**：货币政策工具包括政策利率、准备金、公开市场操作、再贷款和前瞻指引，用于调节流动性与融资条件。

**机制**：常规工具通过价格和数量调节短端利率；非常规工具购买资产、提供定向贷款或管理预期，但退出更复杂。

**例子**：例如央行通过逆回购注入短期资金，或购买国债压低长期利率，以支持信贷和市场运转。

**边界**：工具效果受传导渠道、财政配合和金融监管影响；长期依赖非常规工具可能扭曲定价、积累风险。

### 预期与约束

**定义**：预期与约束指政策效果受公众对未来政策、通胀和风险的判断，以及法律、汇率、财政和金融稳定限制。

**机制**：可信、持续和沟通清晰的政策能锚定预期；突然转向、规则模糊或政治干预会提高不确定性，削弱传导。

**例子**：例如央行明确长期通胀目标，工资谈判更少提前涨价，政策紧缩所需幅度可能更小。

**边界**：央行不是不受约束的行动者；汇率目标、债务可持续性、金融稳定和独立性都会限制选择，预期管理也不能替代实际调整。
### 数据与制度核对：货币政策传导

把“货币政策传导”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“政策利率”时尤其要写明基期和折算方法。

第三是制度边界。利率渠道在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：货币政策传导

学习“货币政策传导”最容易停在定义。真正要练的是把它和“政策利率”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“利率渠道”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，货币政策传导的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，政策利率的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“货币政策传导”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“政策利率”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：利率渠道、信用渠道、资产负债表渠道

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 利率渠道 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 信用渠道 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 资产负债表渠道 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（ECO-M11）

本模块登记了 5 个知识点：利率渠道、信用渠道、资产负债表渠道、政策工具、预期与约束。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 利率渠道（关联主文：ECO-019、ECO-039、ECO-051）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 信用渠道（关联主文：ECO-019、ECO-039、ECO-051）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资产负债表渠道（关联主文：ECO-019、ECO-039、ECO-051）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 政策工具（关联主文：ECO-019、ECO-039、ECO-051）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 预期与约束（关联主文：ECO-019、ECO-039、ECO-051）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：货币政策传导：利率、信贷、资产价格与预期渠道（ECO-087）。
- 先修：GDP 与国民经济核算（ECO-011）、价格指数与通胀（ECO-013）、经济周期（ECO-018）。
- 延伸：中央银行资产负债表（FIN-005）、财政政策与乘数（ECO-020）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">货币政策传导：机制链</title>
    <desc id="fig-batch-chain-desc">货币政策传导 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币政策传导：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币政策通过利率、信</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">用、资产价格、汇率与…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">货币政策通过利率、</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用、资产价格、汇</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率与预期影响总需求</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，从政策利率到产出</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和通胀存在时滞与漏…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：货币政策传导（m</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">onetary policy…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：货币政策传导</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">（monetary</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">policy transmiss</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">ion）是中央银行通</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">过政策工具改变金融…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设某央行把政策利率</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">从 4.50% 降到…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设某央行把政策利</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">率从 4.50% 降到</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">4.00%（-50</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个基点，即 0.50</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">个百分点）。这是不…</text>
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
  <figcaption>图 3：货币政策传导的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">货币政策传导：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币政策传导：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">传导不完全。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">央行直接决定房贷和信用卡利率。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：货币政策传导的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">货币政策传导：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币政策传导：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">货币政策通过利率、信用、</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">资产价格、汇率与预期影响…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">传导不完全。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">央行直接决定房贷和信用卡利率。</text>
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
  <figcaption>图 5：货币政策传导的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-eco-019-realrate-6-zh-t wbf-eco-019-realrate-6-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-eco-019-realrate-6-zh-t">实际利率（GDP 平减指数口径）：五国（1997—2021）</title>
<desc id="wbf-eco-019-realrate-6-zh-d">世界银行实际利率年度序列（贷款利率按 GDP 平减指数调整）；1997—2021 年五国完整年度观测，共 25 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,197.0 57.8,196.2 73.7,196.4 89.5,203.4 105.3,203.5 121.2,201.4 137.0,205.5 152.8,213.2 168.7,207.1 184.5,206.6 200.3,211.4 216.2,215.3 232.0,199.9 247.8,212.7 263.7,213.3 279.5,203.7 295.3,203.4 311.2,201.8 327.0,202.3 342.8,205.0 358.7,210.2 374.5,208.9 390.3,204.7 406.2,203.1 422.0,210.9"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,197.5 57.8,196.4 73.7,197.8 89.5,197.1 105.3,201.6 121.2,204.5 137.0,206.4 152.8,207.4 168.7,204.8 184.5,201.2 200.3,200.3 216.2,204.5 232.0,205.4 247.8,206.6 263.7,208.3 279.5,207.9 295.3,207.6 311.2,207.7 327.0,206.0 342.8,205.6 358.7,206.1 374.5,205.6 390.3,203.5 406.2,206.3 422.0,213.1"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,80.9 57.8,56.7 73.7,77.6 89.5,114.4 105.3,120.1 121.2,114.8 137.0,118.5 152.8,123.8 168.7,122.1 184.5,128.8 200.3,141.2 216.2,140.5 232.0,141.6 247.8,152.9 263.7,145.5 279.5,157.9 295.3,173.9 311.2,166.2 327.0,143.5 342.8,129.9 358.7,127.9 374.5,145.0 390.3,147.4 406.2,168.6 422.0,180.9"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,196.9 57.8,200.5 73.7,192.4 89.5,194.1 105.3,193.6 121.2,194.9 137.0,196.1 152.8,200.9 168.7,201.0 184.5,205.5 200.3,199.4 216.2,203.1 232.0,201.1 247.8,214.6 263.7,208.0 279.5,205.7 295.3,203.0 311.2,197.3 327.0,195.6 342.8,198.3 358.7,200.1 374.5,200.0 390.3,197.0 406.2,202.4 422.0,210.0"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,188.9 57.8,185.5 73.7,190.0 89.5,201.0 105.3,199.6 121.2,205.0 137.0,194.7 152.8,200.8 168.7,201.2 184.5,201.1 200.3,201.6 216.2,197.2 232.0,205.1 247.8,203.7 263.7,204.1 279.5,202.9 295.3,205.6 311.2,203.6 327.0,203.4 342.8,204.1 358.7,201.4 374.5,206.1 390.3,201.3 406.2,208.4 422.0,210.1"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">84 %</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-8.8 %</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1997</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">美国</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">巴西</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">南非</text>
</svg>
  <figcaption>图 6：实际利率（GDP 平减指数口径）：五国（1997—2021）。单位：%；样本：1997—2021 年5国完整年度序列，共 25 个年度观测（中国、美国、巴西、印度、南非）；数据来源：World Bank Open Data（FR.INR.RINR），见来源[13]；可复算数据表：docs/data-verification/wb-eco-019-realrate.csv。</figcaption>
</figure>

## 练习

1. **概念辨别：** 列出三种传导渠道，并各写一个中间变量。
2. **计算：** 政策利率从 3.00% 降到 2.75%，预期通胀 2.00%，贷款加点 1.20 个百分点。求实际政策利率与贷款利率；项目名义收益率 4.10%，降息前后是否可行？
3. **适用条件：** 为什么降息后企业投资可能不增加？
4. 用 100 字说明《货币政策传导》里的核心指标，必须写出分母和单位。
5. 把“货币政策传导”与“政策利率”各写成一个可观察变量，并指出二者的时间差。
6. 给“利率渠道”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《货币政策传导》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《货币政策传导》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《货币政策传导》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. 结合《货币政策传导》：**来源对比。** 比较来源[1]《Monetary Policy: What Are Its Goals? How Does It Work?》与来源[2]对同一事件的处理：它们的口径、时间范围或侧重点有何差异？哪一项差异会改变你的判断？
11. **证据分级。** 从《货币政策传导》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **来源复核（高阶）。** 在《货币政策传导》中，核心来源[1]《Monetary Policy: What Are Its Goals? How Does It Work?》（Board of Governors of the Federal Reser…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：先修：GDP 与国民经济核算（ECO-011）、价格指数与通胀（ECO-013）、经济周期（ECO-018）。请结合《货币政策传导》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 利率渠道：贷款利率；信用渠道：放贷标准；资产价格渠道：股价或房价；汇率渠道：本币汇率；预期渠道：未来政策利率预期。列出三种即可。

**2.** 实际政策利率从 `3.00%-2.00% = 1.00%` 降到 `2.75%-2.00% = 0.75%`；贷款利率从 `3.00% + 1.20% = 4.20%` 降到 `2.75% + 1.20% = 3.95%`。降息前 4.20% 高于 4.10%，不可行；降息后 3.95% 低于 4.10%，可行。

**3.** 银行不传导、企业悲观、需求不足、信贷配给、零下限、供给约束或时滞。

**12.** 参考答案：来源[1]为 Board of Governors of the Federal Reserve System 的《Monetary Policy: What Are Its Goals? How Does It Work?》（https://www.federalreserve.gov/monetarypolicy/monetary-policy-what-are-its-goals-how-does-it-work.htm，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：先修：GDP 与国民经济核算（ECO-011）、价格指数与通胀（ECO-013）、经济周期（ECO-018）。结合本文的核心内容：货币政策传导（monetary policy transmission）是中央银行通过政策工具改变金融条件，进而影响总需求、产出、就业与通胀的过程。 作答时还应写出边界或反例：传导不完全。 银行加点、固定利率合同和市场分割会使贷款利率不随政策利率一比一变化；资本不足或信贷配给也会削弱降息效果。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-019-01"></div>

<div data-photo="PH-ECO-019-02"></div>

<div data-photo="PH-ECO-019-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Board of Governors of the Federal Reserve System | 美联储的法定目标是最大就业、稳定物价与适度的长期利率，FOMC 以每年 2% 的 PCE 通胀率为目标；联邦基金利率是银行间隔夜准备金借贷利率；政策通过利率、资产价格、汇率、信用条件与预期影响家庭和企业支出，进而影响总需求；名义利率接近零时常规降息空间受限；资产购买与前瞻指引是危机期额外工具，前者压低长期利率并推高资产估值，后者通过沟通引导未来政策预期。 |
| [2] OpenStax | 公开市场操作买卖国债以影响银行准备金数量与利率水平，目标是联邦基金利率；准备金增加可支持贷款并扩张货币供给；IORB 是央行对超额准备金支付的利率；联邦基金利率变化后，大多数其他利率最终也会变化。 |
| [3] OpenStax | 扩张性货币政策降低利率并刺激借贷，收缩性货币政策提高利率并减少借贷；政策通过利率影响投资与消费，使总需求移动；短期结果是价格水平与实际 GDP 变化；名义利率接近零时公开市场操作难以再降息。 |
| [4] IMF | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Domestic credit provided by financial sector (% of GDP)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“CPIA debt policy rating (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“CPIA policy and institutions for environmental sustainability rating (1=low to 6=high)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Poverty Severity ($4 a day)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Access to electricity (% of total population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Unemployed-Top 60 Percent (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] 世界银行 | 用于对照五国实际利率的长期水平与波动；该指标反映宏观资金价格，不等同于具体贷款产品的合同利率。 |

## 来源

正文中的 [1][2][3] 对应以下来源。

1. Board of Governors of the Federal Reserve System. "Monetary Policy: What Are Its Goals? How Does It Work?" <https://www.federalreserve.gov/monetarypolicy/monetary-policy-what-are-its-goals-how-does-it-work.htm>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, "28.3 How a Central Bank Executes Monetary Policy." OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/28-3-how-a-central-bank-executes-monetary-policy>（访问日期：2026-10-30）
3. 同上书，"28.4 Monetary Policy and Economic Outcomes." <https://openstax.org/books/principles-economics-3e/pages/28-4-monetary-policy-and-economic-outcomes>（访问日期：2026-10-30）
4. International Monetary Fund. *Back to Basics: GDP*. IMF. <https://www.imf.org/external/pubs/ft/fandd/basics/index-0629.htm>（访问日期：2026-11-25）
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *Domestic credit provided by financial sector (% of GDP) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FS.AST.DOMS.GD.ZS>（访问日期：2026-12-19）
8. World Bank. *CPIA debt policy rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.DEBT.XQ>（访问日期：2026-12-19）
9. World Bank. *CPIA policy and institutions for environmental sustainability rating (1=low to 6=high) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/IQ.CPA.ENVR.XQ>（访问日期：2026-12-19）
10. World Bank. *Poverty Severity ($4 a day) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.0.PSev.Poor4uds>（访问日期：2026-12-19）
11. World Bank. *Access to electricity (% of total population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1_ACCESS.ELECTRICITY.TOT>（访问日期：2026-12-19）
12. World Bank. *Unemployed-Top 60 Percent (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.0.Unemp.T60>（访问日期：2026-12-19）
13. World Bank. *World Bank Open Data indicator FR.INR.RINR: Real interest rate (%)*. World Bank. <https://data.worldbank.org/indicator/FR.INR.RINR>（访问日期：2026-12-21）
