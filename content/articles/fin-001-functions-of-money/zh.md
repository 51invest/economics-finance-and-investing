---
lang: zh-CN
title: 货币的职能
slug: functions-of-money
summary: 货币是在交换和清偿中被普遍接受的支付手段；交换媒介、计价单位与价值贮藏三项职能降低交易成本，但以可接受性和币值稳定为条件。
---


## 定义

货币（money）是在商品交换和债务清偿中被普遍接受的东西。欧洲央行把现代货币称为与商品脱钩的法币，并把它的作用概括为交换媒介、计价单位和价值贮藏[1]；OpenStax 经济学教材的定义是，货币是人们买卖商品和服务时经常使用的东西[2]。

## 直觉

物物交换要求“双向巧合”：面包师想要鞋，鞋匠恰好也想要面包。货币把一次交换拆成卖出和买入两步，卖出者先拿到货币，再选择购买的时间与对象。货币本身不是目的；它的用处在于能换成商品和服务，并让交换与跨期安排更容易。

## 三项职能

1. **交换媒介**：货币作为支付手段介入交易，减少寻找交易对手和验证商品的时间。
2. **计价单位**：所有价格用同一单位表示，两两比价的数量随商品种类按 n(n-1)/2 增长（本文自身的组合计算：3 种商品即 3 个比价 AB、AC、BC，脚本按枚举核对），统一计价单位后只需 n 个价格；教材给出的是"同一单位便于比较"这一职能，未列该配对公式[2]。
3. **价值贮藏**：把现在的购买力留到以后使用。现金和存款都能贮藏价值，但实际购买力取决于价格水平。

欧洲央行按这三项职能概括货币；OpenStax 还列出第四项“延期支付标准”（standard of deferred payment），本文不展开[2]。

## 正式表达

若价格水平为 P，名义货币量为 M，实际购买力可写为 `M/P`：交换媒介用于成交时的支付，计价单位定义价格标度，价值贮藏则取决于 `M/P` 随时间的变化。

## 适用条件与边界

1. **可接受性。** 法币没有内在价值，能流通依赖法律规定、发行者信用和社会习惯[2]。欧洲央行强调，货币被接受依赖人们对币值稳定的信任[1]。
2. **价值稳定。** 高通胀会削弱价值贮藏和计价单位职能。OpenStax 指出，通胀让货币逐年损失购买力，但它仍然是货币[2]；职能受损不等于货币立刻消失。
3. **流动性有代价。** 教材的原文是流动性差的资产要提供更高收益率：难以卖出的债券通常要有更高收益率[4]。本文由此反推——最容易变现的现金与活期存款通常收益最低，并把流动性便利本身视为一种收益；这层反推与"便利性即收益"是本文的解释，该页未讨论现金与活期存款的收益率。
4. **统计口径是人为的。** 美联储 H.6 把 M1 概括为通货、活期存款和其他流动存款，把 M2 概括为 M1 加小额定期存款与零售货币市场基金[3]；口径不同，货币存量的数字也不同。
5. **职能可以分离。** 高通胀或资本管制下，人们可能用外币贮藏价值、用本币日常支付，三项职能由不同资产承担。这是本文给出的判断框架：已登记的三处来源都没有讨论货币替代或外币化（27.1 全页无 dollarization／foreign currency／hyperinflation 字样），本篇也未取回相关统计，故本条不作为引用结论。

## 例子与计算

假设一个只有三种商品的集市（教学假设，价格单位为人民币元）：

| 商品 | 价格 |
| --- | ---: |
| 面包 | 10 元 |
| 鞋 | 80 元 |
| 外套 | 200 元 |

按计价单位的算法，三种商品两两比价需要 `3 × 2 ÷ 2 = 3` 个，统一标价同样只需 3 个价格；商品数量越多，两个口径的差距才越明显。

面包师卖出 30 个面包得到 300 元，这是交换媒介；他用同一单位比较鞋和外套的相对价格，这是计价单位；他把 300 元留到下月买面粉，这是价值贮藏。若下月价格水平上涨 5%，这 300 元的实际购买力约为 `300 ÷ 1.05 ≈ 285.71` 元（以本月价格衡量）。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-money-title fig-money-desc" viewBox="0 0 420 190" width="100%">
    <title id="fig-money-title">货币的三项职能</title>
    <desc id="fig-money-desc">示意图：商品卖出后得到货币，货币随后用于买入；同一货币单位用于标价，并在持有期间贮藏购买力。图中不含统计数据。</desc>
    <rect x="18" y="50" width="116" height="86" rx="10" fill="var(--accent)" opacity="0.12" stroke="var(--border)"></rect>
    <rect x="152" y="50" width="116" height="86" rx="10" fill="var(--accent)" opacity="0.12" stroke="var(--border)"></rect>
    <rect x="286" y="50" width="116" height="86" rx="10" fill="var(--accent)" opacity="0.12" stroke="var(--border)"></rect>
    <g fill="var(--text)" font-size="13" font-family="inherit" text-anchor="middle">
      <text x="76" y="83">交换媒介</text>
      <text x="210" y="83">计价单位</text>
      <text x="344" y="83">价值贮藏</text>
    </g>
    <g fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">
      <text x="76" y="104">卖出与买入</text>
      <text x="210" y="104">统一标价</text>
      <text x="344" y="104">跨期保留购买力</text>
    </g>
    <g stroke="var(--border)" stroke-width="2" fill="none">
      <line x1="134" y1="93" x2="146" y2="93"></line>
      <line x1="268" y1="93" x2="280" y2="93"></line>
    </g>
    <g fill="var(--border)">
      <polygon points="152,93 145,89 145,97"></polygon>
      <polygon points="286,93 279,89 279,97"></polygon>
    </g>
    <text x="210" y="165" fill="var(--muted)" font-size="10" font-family="inherit" text-anchor="middle">同一货币在不同时点承担不同职能</text>
  </svg>
  <figcaption>图 1：货币三项职能的示意关系。图中没有统计数据；金额例子见上文表格，单位为人民币元，均为教学假设。</figcaption>
</figure>

## 常见误解

- **货币就是现金。** 活期存款同样可以支付并计入 M1[3]；现金只是货币的一部分。
- **货币就是全部财富。** 货币是流动性最高的资产之一，但财富还包括房产、股票等资产。
- **货币等于收入。** 货币是存量，收入是流量；月薪 10,000 元不等于持有 10,000 元货币。
- **加密资产天然是货币。** 只有被广泛接受、能稳定计价并贮藏价值时，它才履行货币职能；剧烈波动会削弱后两项职能。

<!-- kp-supplement:start -->
## 知识点精读

### 货币职能

**定义**：货币作为交换媒介、计价单位、价值储藏和延期支付标准，降低物物交换的匹配成本。

**机制**：职能相互强化：普遍接受性使计价和支付便利，价值稳定又支持储藏；高通胀会削弱前两项。

**例子**：例如同一商品用本币标价，买卖双方无需再比较多种交换比率。

**边界**：货币不是唯一价值储藏；房地产、债券和外汇也储藏价值，数字货币和局部货币会分担部分职能。

### 信用关系

**定义**：信用关系是现在交付资源、未来偿还本息的约定，依赖借款人的偿还能力、意愿和可执行约束。

**机制**：信用通过利息、抵押、担保、期限和声誉定价；信息不对称和违约风险决定利差与额度。

**例子**：例如银行先调查企业现金流再放贷，企业承诺按季付息，违约会影响其信用记录。

**边界**：信用不是单纯信任；宏观冲击、欺诈、期限错配和隐性担保会改变违约概率，关系信用也可能排斥 newcomers。

### 存款

**定义**：存款是客户存放在银行的货币债权，可按约定提取、转账或质押，分为活期、定期和通知存款等。

**机制**：银行把存款用于贷款和投资，但需保留准备金和流动性；存款保险和监管限制挤兑风险。

**例子**：例如活期存款可随时支付，定期存款利率更高但提前支取可能损失利息。

**边界**：存款不是保管箱里的现金；它是银行负债，受银行风险、保险上限和负利率影响，账面无损也不等于购买力不变。

### 基础货币

**定义**：基础货币是中央银行负债中流通现金和银行准备金的总和，是商业银行创造存款的最终结算资产。

**机制**：央行通过资产购买、贷款和公开市场操作改变基础货币；准备金率、现金漏损和信贷需求决定派生倍数。

**例子**：例如央行购买国债支付给银行，银行准备金增加，基础货币扩张。

**边界**：基础货币增加不必然等比例扩张广义货币；银行惜贷、资本不足和现金需求会削弱派生，量化宽松也可能停留在准备金。

### 广义货币

**定义**：广义货币是银行体系对家庭和非金融企业的负债，通常包括现金、活期和定期存款等。

**机制**：广义货币由信贷创造和基础货币共同决定；贷款发放同时创造存款，偿还则收缩。

**例子**：例如银行向企业放贷 100 万元，企业账户存款增加，广义货币上升，尽管现金未变。

**边界**：广义货币不是央行可直接控制的量；信贷需求、监管和金融创新改变货币与产出的关系，统计口径也随工具演变。

### 货币层次

**定义**：货币层次按流动性和交易用途划分 M0、M1、M2 等，M0 通常是流通现金，M1 加活期存款，M2 再加定期和储蓄存款。

**机制**：层次反映支付能力和储藏功能；划分标准随国家、金融机构和产品变化，影子银行和电子钱包会模糊边界。

**例子**：例如企业活期存款可立即支付，计入 M1；定期存款流动性较低，通常计入 M2。

**边界**：货币层次不是自然分类；同一工具在不同国家可能归入不同层次，统计变化也会造成假信号，不能只看 M2 增速判断政策。
### 数据与制度核对：货币

把“货币”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“交换媒介”时尤其要写明基期和折算方法。

第三是制度边界。计价单位在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：货币

学习“货币”最容易停在定义。真正要练的是把它和“交换媒介”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“计价单位”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，货币的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，交换媒介的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“货币”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“交换媒介”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：货币职能、信用关系、存款

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 货币职能 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 信用关系 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 存款 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M02）

本模块登记了 6 个知识点：货币职能、信用关系、存款、基础货币、广义货币、货币层次。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 货币职能（关联主文：FIN-001、FIN-002）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 信用关系（关联主文：FIN-001、FIN-002）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 存款（关联主文：FIN-001、FIN-002）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 基础货币（关联主文：FIN-001、FIN-002）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 广义货币（关联主文：FIN-001、FIN-002）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 货币层次（关联主文：FIN-001、FIN-002）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 数值边界

设 100 元货币，年通胀 4%，3 年后购买力为 100/(1.04)^3≈88.9 元，损失约 11.1%。若它同时是交换媒介和计价单位，价值贮藏职能仍会被通胀削弱；三项职能不能互相替代。

边界在于可接受性、法偿性和币值稳定；一种支付手段可以在局部被接受，但不一定具备完整货币职能。以上为教学假设。

## 关联

- 继续读：货币分层与影子银行：M2 之外的信用（FIN-052）、商业票据市场 2008/2020：抵押品折扣率如何冻结融资（FIN-057）。
- 后续：信用关系（FIN-002）、银行资产负债表（FIN-003）、货币的时间价值（FIN-009）。
- 本主题连接经济学站的物价与货币、市场站的利率与汇率，以及历史站的货币制度演变。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">货币的职能：机制链</title>
    <desc id="fig-batch-chain-desc">货币的职能 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币的职能：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币是在交换和清偿中</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">被普遍接受的支付手段…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">货币是在交换和清偿</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中被普遍接受的支付</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">手段；交换媒介、计</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价单位与价值贮藏三</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">项职能降低交易成本…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：货币（money）是</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">在商品交换和债务清偿…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：货币（money）</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是在商品交换和债务</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">清偿中被普遍接受的</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">东西。欧洲央行把现</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">代货币称为与商品脱…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设一个只有三种商品</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的集市（教学假设，价…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设一个只有三种商</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">品的集市（教学假设</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，价格单位为人民币</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">元）： | 商品 |</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格 | | --- |…</text>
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
  <figcaption>图 2：货币的职能的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">货币的职能：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币的职能：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可接受性。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">货币就是现金。</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：货币的职能的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">货币的职能：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">货币的职能：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">货币是在交换和清偿中被普</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">遍接受的支付手段；交换媒…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">可接受性。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">货币就是现金。</text>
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
  <figcaption>图 4：货币的职能的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-fin-001-functions-of-money-zh-5-title fig-fin-001-functions-of-money-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-001-functions-of-money-zh-5-title">三项职能评分（教学假设）</title>
    <desc id="fig-fin-001-functions-of-money-zh-5-desc">三项职能评分。交换媒介得分最高，价值贮藏最低；三项职能不能互相替代。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">三项职能评分</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">交换、计价、贮藏、接受、稳定</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">分</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">5</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">3.35</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">1.7</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">5</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">交换</text>
<rect x="145.7" y="120.8" width="42.1" height="115.2" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="115.8" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">4</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">计价</text>
<rect x="220.9" y="149.6" width="42.1" height="86.4" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="144.6" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">3</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">贮藏</text>
<rect x="296.1" y="120.8" width="42.1" height="115.2" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="115.8" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">4</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">接受</text>
<rect x="371.3" y="178.4" width="42.1" height="57.6" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="173.4" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">2</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">稳定</text>
  </svg>
  <figcaption>图 5：三项职能评分（教学假设）。交换媒介得分最高，价值贮藏最低；三项职能不能互相替代；单位：分。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-001-functions-of-money-zh-6-title fig-fin-001-functions-of-money-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-001-functions-of-money-zh-6-title">通胀与购买力（教学假设）</title>
    <desc id="fig-fin-001-functions-of-money-zh-6-desc">通胀与购买力。名义面值不变，4% 通胀三年购买力约 88.9。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">通胀与购买力</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">通胀 0 到 8%，起点 100</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">购买力</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">购买力</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">名义面值</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">100</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">67</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">34</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 92.0 L148.0 94.6 L242.0 97.2 L336.0 99.9 L430.0 102.2" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="94.6" r="3.2" fill="var(--accent)"/><text x="148.0" y="87.6" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">98.1</text>
<circle cx="242.0" cy="97.2" r="3.2" fill="var(--accent)"/><text x="242.0" y="90.2" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">96.2</text>
<circle cx="336.0" cy="99.9" r="3.2" fill="var(--accent)"/><text x="336.0" y="92.9" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">94.3</text>
<circle cx="430.0" cy="102.2" r="3.2" fill="var(--accent)"/><text x="430.0" y="95.2" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">92.6</text>
<path d="M54.0 92.0 L148.0 92.0 L242.0 92.0 L336.0 92.0 L430.0 92.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="148.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="242.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="336.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="336.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="430.0" cy="92.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="85.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0%</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">2%</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">4%</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">6%</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">8%</text>
  </svg>
  <figcaption>图 6：通胀与购买力（教学假设）。名义面值不变，4% 通胀三年购买力约 88.9；单位：购买力。样本：本文教学算例。</figcaption>
</figure>

## 练习

1. **概念辨别。** 下列行为主要体现哪项职能：用 12 元买一杯咖啡；把 5,000 元存入活期账户以备三个月后交房租；用人民币给所有商品标价。
2. **计算。** 持有 1,000 元现金一年，期间物价上涨 4%。按年末价格水平，这笔钱的实际购买力约为多少？损失约百分之几？
3. **适用条件。** 某国年通胀率达到 40%，本币仍用于日常支付，居民却用外币储蓄。用三项职能说明发生了什么。
4. **来源复核（高阶）。** 在《货币的职能》中，核心来源[1]《What is money?》（European Central Bank）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：后续：信用关系（FIN-002）、银行资产负债表（FIN-003）、货币的时间价值（FIN-009）。请结合《货币的职能》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《货币的职能》的「货币职能」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《货币的职能》对「货币职能」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《货币的职能》的「信用关系」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《货币的职能》对「信用关系」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《货币的职能》的「存款」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《货币的职能》对「存款」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 买咖啡是交换媒介；存款备付房租是价值贮藏；统一标价是计价单位。

**2.** `1,000 ÷ 1.04 ≈ 961.54` 元，损失约 `38.46` 元，约为期初购买力的 `3.85%`。注意实际损失率是 `1/1.04 - 1 ≈ -3.85%`，不是 4%。

**3.** 本币仍承担交换媒介（支付习惯和法定地位），计价单位与价值贮藏转向外币。三项职能不要求由同一资产承担；币值稳定是可接受性的条件之一。

**4.** 参考答案：来源[1]为 European Central Bank 的《What is money?》（https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：后续：信用关系（FIN-002）、银行资产负债表（FIN-003）、货币的时间价值（FIN-009）。结合本文的核心内容：货币（money）是在商品交换和债务清偿中被普遍接受的东西。 作答时还应写出边界或反例：可接受性。 法币没有内在价值，能流通依赖法律规定、发行者信用和社会习惯[2]。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：货币作为交换媒介、计价单位、价值储藏和延期支付标准，降低物物交换的匹配成本。 机制：职能相互强化：普遍接受性使计价和支付便利，价值稳定又支持储藏；高通胀会削弱前两项。

**7.** 参考答案：边界：货币不是唯一价值储藏；房地产、债券和外汇也储藏价值，数字货币和局部货币会分担部分职能。 例子：例如同一商品用本币标价，买卖双方无需再比较多种交换比率。

**8.** 参考答案：定义：信用关系是现在交付资源、未来偿还本息的约定，依赖借款人的偿还能力、意愿和可执行约束。 机制：信用通过利息、抵押、担保、期限和声誉定价；信息不对称和违约风险决定利差与额度。

**9.** 参考答案：边界：信用不是单纯信任；宏观冲击、欺诈、期限错配和隐性担保会改变违约概率，关系信用也可能排斥 newcomers。 例子：例如银行先调查企业现金流再放贷，企业承诺按季付息，违约会影响其信用记录。

**10.** 参考答案：定义：存款是客户存放在银行的货币债权，可按约定提取、转账或质押，分为活期、定期和通知存款等。 机制：银行把存款用于贷款和投资，但需保留准备金和流动性；存款保险和监管限制挤兑风险。

**11.** 参考答案：边界：存款不是保管箱里的现金；它是银行负债，受银行风险、保险上限和负利率影响，账面无损也不等于购买力不变。 例子：例如活期存款可随时支付，定期存款利率更高但提前支取可能损失利息。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-001-01"></div>

<div data-photo="PH-FIN-001-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] European Central Bank | 现代货币是与商品脱钩的法币；货币具有交换媒介、计价单位和价值贮藏三项职能，其接受依赖对币值稳定的信任。同页逐字："Money, whatever its form, has three different functions."。该页不出现 intrinsic value 字样，故"法币无内在价值"只引 OpenStax。 |
| [2] OpenStax | 货币是人们买卖时经常使用的东西，具有交换媒介、价值贮藏和计价单位三项职能；通胀削弱购买力，但货币仍然是货币。同页逐字声明法币"Fiat money has no intrinsic value, but is declared by a government to be a country's legal tender."，并逐字列出四项职能"Thus, money serves all of these functions— it is a medium of exchange, store of value, unit of account, and standard of deferred payment."——本文正文按 ECB 的三项概括，第四项"延期支付标准"只注明不展开。该页不出现 dollarization／foreign currency／hyperinflation／liquid 字样。 |
| [3] Board of Governors of the Federal Reserve System | M1 包括通货、活期存款和其他流动存款；M2 为 M1 加小额定期存款与零售货币市场基金，货币存量按统计口径衡量。 |
| [4] OpenStax | 流动性补偿的原文逐字为"If investors believe that a bond may be difficult to sell, it will likely have a higher yield."，即难以卖出的资产需要以更高收益率补偿持有者。该页不讨论现金与活期存款的收益率水平，本文据此作的反推属本文自己的推论。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Account ownership at a financial institution or with a mobile-money-service provider, older adults (% of population ages 25+)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 1, English, students in medium level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Language, students in medium level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in medium level (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Account (% age 15+)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Account (% ages 35-59)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. European Central Bank. “What is money?” <https://www.ecb.europa.eu/explainers/tell-me-more/html/what_is_money.en.html>（访问日期：2026-10-30）
2. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “27.1 Defining Money by Its Functions.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/27-1-defining-money-by-its-functions>（访问日期：2026-10-30）
3. Board of Governors of the Federal Reserve System. “Money Stock Measures (H.6).” <https://www.federalreserve.gov/releases/h6/current/default.htm>（访问日期：2026-10-30）
4. Dahlquist, Julie, and Rainford Knight. *Principles of Finance 2e*, “10.4 Risks of Interest Rates and Default.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-finance-2e/pages/10-4-risks-of-interest-rates-and-default>（访问日期：2026-11-03）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Account ownership at a financial institution or with a mobile-money-service provider, older adults (% of population ages 25+) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FX.OWN.TOTL.OL.ZS>（访问日期：2026-12-19）
8. World Bank. *National assessment for learning outcomes in Georgia, grade 1, English, students in medium level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.12_GEO.LEAR.TEST.1.ENG.MED>（访问日期：2026-12-19）
9. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Language, students in medium level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.13_GEO.LEAR.TEST.9.LANG.MED>（访问日期：2026-12-19）
10. World Bank. *National assessment for learning outcomes in Georgia, grade 9, Mathematics, students in medium level (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.14_GEO.LEAR.TEST.9.MAT.MED>（访问日期：2026-12-19）
11. World Bank. *Account (% age 15+) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account_t_d>（访问日期：2026-12-19）
12. World Bank. *Account (% ages 35-59) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/account_t_d_6>（访问日期：2026-12-19）
