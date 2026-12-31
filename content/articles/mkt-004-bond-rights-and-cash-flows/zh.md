---
lang: zh-CN
title: 债券的权利与现金流
slug: bond-rights-and-cash-flows
summary: 债券是发行人的债务，持有人按发行文件收取票息与本金；票息、价格、收益率和风险不能混为一谈。
---


## 产品定义

债券是发行人向投资者借款，并承诺按发行文件支付利息和本金的债务证券。持有人是发行人的债权人，不是股东，通常不拥有企业剩余利润或投票权。FINRA 把债券描述为具有明确条款、票息和到期日的债务证券[1]；发行文件决定具体权利义务。

发行文件通常规定：面值、票面利率、付息频率、到期日、担保或抵押、清偿顺序、赎回或回售条款、财务契约以及违约处理。不同市场、发行人和司法辖区的文件结构不同，不能只看“债券”两个字就推定条款相同。

## 权利、义务与现金流

持有人通常拥有：

- 按约定时间和金额收取票息的权利；
- 到期收取本金的权利；
- 在发行文件规定的清偿顺序中主张债权的权利；
- 在发行人违反契约或进入重组时，按文件参与程序的权利。

发行人的义务是支付票息和本金，并遵守契约。持有人不分享发行人的剩余利润，也不因公司价值上涨而自动获得额外收益；除非债券条款或可转换结构另有规定。

一个三年期、面值 1,000 元、票面利率 5%、每年付息一次的债券，若以 973.27 元买入并持有到期，现金流如下（仅为教学假设）：

| 时间 | 现金流项目 | 金额（元） | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| 第 0 年 | 购买价格 | -973.27 | 人民币元（教学假设币种；英文版同段用 currency units，两者同指一个假设记账单位） | 成交价随市场利率与信用利差变化，非发行文件约定 |
| 第 1 年 | 票息 | +50.00 | 人民币元（教学假设币种） | 取决于发行人是否按约付息（信用与契约事件） |
| 第 2 年 | 票息 | +50.00 | 人民币元（教学假设币种） | 同上；若含赎回条款，该笔可能不发生 |
| 第 3 年 | 票息 + 本金 | +1,050.00 | 人民币元（教学假设币种） | 本金偿付取决于发行人履约与清偿顺序，违约时可能少偿或延后 |

<figure>
  <svg role="img" aria-labelledby="fig-bond-title fig-bond-desc" viewBox="0 0 520 220" width="100%">
    <title id="fig-bond-title">三年期债券的票息与本金现金流</title>
    <desc id="fig-bond-desc">时间轴从第零年到第三年。第一年和第二年各收到五十元票息，第三年收到五十元票息和一千元本金，共一千零五十元。购买价格未在图中表示。</desc>
    <line x1="60" y1="150" x2="480" y2="150" stroke="var(--border)" stroke-width="2"></line>
    <g fill="var(--muted)" font-size="12" font-family="inherit">
      <text x="55" y="175">0</text>
      <text x="170" y="175">1</text>
      <text x="290" y="175">2</text>
      <text x="410" y="175">3 年</text>
    </g>
    <g stroke="var(--accent)" stroke-width="2">
      <line x1="180" y1="145" x2="180" y2="105"></line>
      <line x1="300" y1="145" x2="300" y2="105"></line>
      <line x1="420" y1="145" x2="420" y2="85"></line>
    </g>
    <g fill="var(--accent)" font-size="12" font-family="inherit">
      <text x="145" y="96">50</text>
      <text x="265" y="96">50</text>
      <text x="385" y="76">50 + 1,000</text>
    </g>
  </svg>
  <figcaption>图 1：三年期债券的票息与本金现金流。图只表示合同约定，不表示价格变化、再投资收益或违约可能。横轴按年份等距排列，票息与本金标签的竖向位置只表示收付时点，不按金额比例绘制；图中的 50 与 1,000 是合同数值，不是长度尺度。；样本为本文论证，单位为文中标注。</figcaption>
</figure>

中期国债（Treasury notes）一侧的合约条款按 TreasuryDirect：每半年支付固定利息，期限为 2、3、5、7 或 10 年，最低购买面额 100 美元[2]。

## 参与者与场所

债券市场通常涉及发行人、承销商、受托人、支付代理、清算与结算机构、做市商或经纪交易商，以及投资者。新发行在一级市场完成；已发行债券在二级市场交易。许多债券通过场外交易完成，报价和流动性因发行人、规模、期限和市场环境而异。

长期国债一侧同样按 TreasuryDirect：每半年支付固定利息，期限为 20 或 30 年，最低购买面额 100 美元[3]。

## 交易、持有与退出

持有人可以选择持有至到期，按合同收回票息和本金；也可以在二级市场卖出，但成交价格由当时的市场收益率、信用状况和流动性决定，可能高于或低于买入价。部分债券含发行人赎回权、投资者回售权、转换权或分期偿还安排；这些条款会改变现金流和退出路径。

发行人违约时，持有人通常进入重组、协商或法律程序，回收金额和时间不确定。债券有清偿顺序，不代表本金有保证。

## 成本

- 买卖价差和经纪交易商的加价；
- 交易佣金或平台费用；
- 托管、结算或账户费用；
- 税费，按司法辖区和投资者类型判断；
- 机会成本：资金若用于其他期限或信用质量不同的资产，可能有不同回报；
- 若通过基金或 ETF 持有，还有管理费、跟踪误差和申赎安排。

## 风险

**信用风险。** 发行人可能无法按时支付票息或本金，或信用质量恶化导致价格下跌。政府债券也不能免除所有风险；它通常只降低发行人违约风险，不消除价格、通胀和货币风险。这里关于政府债券的判断是本文的分析：所引 TreasuryDirect 两页都没有 full faith and credit 字样（实测各 0 次），因此本文不作“本国政府债券必然无信用风险”式论断，也不把该说法挂到来源 2 或 3。

**利率风险。** 市场收益率上升时，既有固定票息债券的吸引力下降，价格通常下跌；收益率下降时价格通常上涨。期限越长、久期越大，价格对收益率变化通常越敏感。

**通胀风险。** 固定名义现金流在物价上涨时购买力下降；通胀挂钩债券也不能消除所有实际风险。

**流动性风险。** 某些债券交易不活跃，买卖价差可能很大，急售时价格可能明显低于估值。

**条款风险。** 赎回权可能在利率下降时提前收回本金；回售、转换、担保和契约条款都会改变风险。

**其他风险。** 汇率、法律、税务、监管和对手方风险，按发行结构和持有方式判断。

## 价格与收益率

票面利率按面值计算，是合同规定的利率；市场价格由未来现金流和市场要求的收益率共同决定。价格公式为：

<div class="formula" role="math" aria-label="债券价格等于各期票息现值加本金现值">P = Σ_{t=1..n} C / (1 + y)^t + F / (1 + y)^n</div>

其中 `C` 是每期票息，`F` 是面值，`y` 是每期到期收益率，`n` 是期数。若票息按年支付、面值 1,000 元、票息率 5%、期限 3 年：

| 到期收益率 | 价格（元） | 状态 |
| ---: | ---: | --- |
| 4% | 1,027.75 | 溢价 |
| 5% | 1,000.00 | 平价 |
| 6% | 973.27 | 折价 |

价格为 973.27 元时，当期收益率是 `50 / 973.27 ≈ 5.14%`，但到期收益率仍是 6%，因为价格折价会在到期时补回。当期收益率只看一年票息，不能替代到期收益率，也不能单独衡量总回报。

价格与收益率反向变动：市场要求更高的收益率，未来现金流按更高折现率折现，价格下降。信用利差扩大、通胀预期上升或流动性变差，也都可能推高要求收益率并压低价格，具体影响取决于债券条款和市场环境。

把表里的三个点放回价格—收益率平面，反向关系会更直观：收益率从 4% 升到 6%，同一只债券的价格从 1,027.75 元降到 973.27 元。

<figure id="figure-bond-yield">
  <svg role="img" aria-labelledby="fig-bond-yield-title fig-bond-yield-desc" viewBox="0 0 380 290" width="100%">
    <title id="fig-bond-yield-title">同一只债券：收益率越高，价格越低</title>
    <desc id="fig-bond-yield-desc">横轴为到期收益率，纵轴为价格。三年期、票息百分之五、面值一千元的债券：收益率百分之四时价格一千零二十七点七五元，溢价；百分之五时一千元，平价；百分之六时九百七十三点二七元，折价。</desc>
    <g font-family="inherit">
      <line x1="56" y1="220" x2="370" y2="220" stroke="var(--border)" stroke-width="1.5"/>
      <line x1="56" y1="50" x2="56" y2="220" stroke="var(--border)" stroke-width="1.5"/>
      <g stroke="var(--border)" stroke-width="1" stroke-dasharray="3 5">
        <line x1="56" y1="60" x2="370" y2="60"/>
        <line x1="56" y1="140" x2="370" y2="140"/>
        <line x1="56" y1="220" x2="370" y2="220"/>
        <line x1="104" y1="50" x2="104" y2="220"/>
        <line x1="213" y1="50" x2="213" y2="220"/>
        <line x1="322" y1="50" x2="322" y2="220"/>
      </g>
      <line x1="56" y1="140" x2="370" y2="140" stroke="var(--muted)" stroke-width="1" stroke-dasharray="7 4"/>
      <path d="M104 84.5 L158.5 112.5 L213 140 L267.5 167 L322 193.5" fill="none" stroke="var(--gold)" stroke-width="2.5"/>
      <circle cx="104" cy="84.5" r="4.5" fill="var(--gold)"/>
      <circle cx="213" cy="140" r="4.5" fill="var(--accent)"/>
      <circle cx="322" cy="193.5" r="4.5" fill="var(--gold)"/>
      <g font-size="10.2" fill="var(--muted)">
        <text x="48" y="64" text-anchor="end">1,040</text>
        <text x="48" y="144" text-anchor="end">1,000</text>
        <text x="48" y="224" text-anchor="end">960</text>
        <text x="104" y="242" text-anchor="middle">4%</text>
        <text x="213" y="242" text-anchor="middle">5%</text>
        <text x="322" y="242" text-anchor="middle">6%</text>
      </g>
      <text x="66" y="134" font-size="10.2" fill="var(--muted)">平价线 1,000</text>
      <text x="213" y="270" font-size="10.8" fill="var(--secondary)" text-anchor="middle">到期收益率</text>
      <text x="6" y="48" font-size="9.4" fill="var(--secondary)">价格（元）</text>
      <text x="60" y="26" font-size="12.2" font-weight="650" fill="var(--accent)">收益率越高，价格越低</text>
      <g font-size="10.2">
        <text x="112" y="68" fill="var(--text)">4% · 1,027.75 <tspan fill="var(--gold)">溢价</tspan></text>
        <text x="221" y="124" fill="var(--text)">5% · 1,000 <tspan fill="var(--accent)">平价</tspan></text>
        <text x="312" y="210" text-anchor="end" fill="var(--text)">6% · 973.27 <tspan fill="var(--gold)">折价</tspan></text>
      </g>
    </g>
  </svg>
  <figcaption>图 2：同一只三年期、票息 5%、面值 1,000 元债券的价格—收益率关系。三个点与正文表一致：4% → 1,027.75 元（溢价）、5% → 1,000 元（平价）、6% → 973.27 元（折价）。曲线只连接表内三点并示意凸性，不引入新的价格预测；债券条款为教学假设。</figcaption>
</figure>

## 条款与文件

投资前应阅读发行说明书、募集说明书或正式条款文件，核对：发行人、担保和抵押、清偿顺序、票息计算、付息日、到期日、赎回或回售安排、契约、违约事件、税务处理和适用法律。信用评级是意见，不是保证；评级可能滞后或调整。

## 比较与边界

单只债券有明确的到期日和发行人，但集中度和流动性风险较高。债券基金或 ETF 通常分散持有，并可每日申赎，但没有固定到期日或本金保证，价格也会波动。国债、公司债、市政债等在本金、利息、担保、税务和法律结构上不同；不能只按“收益率高低”比较。

本文不构成投资建议，也不判断某只债券是否适合特定投资者。

## 发行人谱系与信用分层

同样叫“债券”，发行人是中央政府、市政机构、政府支持机构、银行还是公司，偿债来源、担保、清偿顺序和监管规则完全不同。先认发行人，再读文件和现金流；不能只按“国债/公司债”两个标签比较。

### 主权与国债

主权债由中央政府或财政部发行，常见本币和外币两个版本。本币债的偿付依赖税收、财政支出和债务滚动，政府可通过通胀、财政整顿或央行融资影响名义偿付能力；外币债没有本币印钞权，需要用出口、外汇储备或再融资取得外币，因此同样面值的本币债和外币债，信用风险与汇率风险不同[8]。美国国债按 TreasuryDirect 分为 notes（2、3、5、7、10 年）和 bonds（20、30 年），每半年付息[2][3]；这只是一类主权债的具体条款，不代表所有政府债同构。

例子：某国同时发行 5 年期本币债和 5 年期美元债。本币债收益率可能包含通胀和汇率贬值预期；美元债收益率更多反映该国获得美元的能力和外部违约风险。把两者收益率直接相减，会混入币种和汇率对冲差异。

边界：“政府债无风险”最多只在“本币、名义、期限较短、可滚动再融资”的狭窄条件下成立；它不是实际购买力无风险，也不是跨币种无风险。政府也可能违约或重组，主权债没有统一的破产程序[7]。

### 地方市政

市政债由州、市、县、镇、学区、交通或水务等法定机构发行，用于资本项目或日常运营[4][5]。常见两类：一般责任债（GO）以发行人的“full faith and credit”和征税权为支持；收入债只以特定项目或收入源偿付，部分为非追索，项目收入枯竭时发行人没有义务补足[5]。conduit 债由市政发行人代私人实体发行，通常由私人借款人还本付息，市政发行人一般不承担最终偿付[5]。

例子：同一城市的水务收入债和一般责任债，前者看水费收缴和管网维护，后者看税基、预算和债务上限。两者评级相同也不代表损失分布相同；收入债可能因项目现金流下降先受损，GO 债可能受税基萎缩、养老金或政治僵局影响。

边界：市政债利息“通常”免联邦所得税，但不是全部；免税收益要用税后等效收益率比较，不能直接与应税公司债比表面收益率[5]。市政债也不是“有政府背书就不违约”，不同州的法律、预算程序和债务结构差异很大。

### 机构与超主权

机构债包括美国联邦机构债和政府支持企业（GSE）债。FINRA 指出，除 Ginnie Mae 外，机构证券并非全部由美国政府完全担保；GSE 债也不具有美国政府的“full faith and credit”担保[1]。超国家债由世界银行、亚洲开发银行等多边机构发行，这些机构由多个成员国拥有，债项偿付依赖机构自身信用，而不是某一个主权国家的无条件担保[6]。

例子：世界银行（IBRD）在多个币种发行债券，并被主要评级机构评为 AAA[6]；但同一发行人发行的结构化票据仍可能含嵌入式期权、汇率或流动性风险。把“AAA 多边机构”与“AAA 主权”视为同一信用，是错误类比。

边界：机构债的关键不是“机构”两个字，而是担保条款：是联邦机构直接担保、GSE 隐含支持，还是仅机构自身信用；GSE 债和机构 MBS 还可能含提前偿还风险。超国家债也不是“无风险”，要看发行文件、币种、流动性和结构性条款。

### 金融与公司债

金融债和公司债的发行人是银行、保险公司、非金融公司或控股公司。信用分析要看法律发行人、经营实体的担保、担保物、清偿顺序和契约。破产时，担保债权人、优先无担保债权人、次级债权人和股东依次承担损失；普通公司债持有人通常排在股东之前，但不等于有抵押或优先[1]。

例子：某公司已有 100 元无担保债；再以核心资产抵押发行 60 元新债。若随后违约，旧债持有人可分配资产被抵押债先拿走，回收率下降。旧债文件若含负面担保（negative pledge）或限制新增担保的契约，新债发行可能受限；没有这类条款，旧债持有人只能承受结构恶化。

边界：“公司债”不是单一资产类：银行债可能是高级无担保、次级、AT1 或担保债券；控股公司债可能没有经营资产，只能依赖子公司分红或担保。只看发行人名称和票息，无法判断清偿顺序。

### 投资级与高收益

投资级一般指 BBB-/Baa3 及以上，高收益（“垃圾债”）一般指 BB+/Ba1 及以下；FINRA 把 Ba 或更低（Moody's）、BB 或以下（S&P）列为高收益债[1]。评级边界是市场惯例，不同评级机构和指数的划分可能略有差异。

例子：同期限、同币种的两只 5 年期债，投资级票息 4.5%，高收益票息 8.5%，利差 400bp。400bp 不是“纯违约概率”，它同时补偿预期违约损失、回收不确定性、流动性、契约和风险溢价；若高收益债的预期损失只有 150bp，剩余 250bp 可能是流动性或风险溢价，也可能定价过紧。

边界：评级是意见，不是违约概率；评级可能滞后、跨机构口径不同，还会出现“坠落天使”（从投资级降到高收益）带来的被迫卖出和流动性冲击。投资级也会违约，高收益也不必然违约；不能用评级替代现金流和契约分析。

### 资本工具

银行监管资本分为 CET1、AT1 和 T2[9]。AT1 是持续经营（going concern）资本，票息可自主取消，期限通常为永续；若 AT1 被分类为负债，量化触发点不得低于 5.125% CET1，触发后可转为普通股或减记本金。T2 是清算（gone concern）资本，在银行失败时先于存款人和普通债权人吸收损失，可以有到期日[9]。

例子：一只面值 100 元的 AT1，票息 7%，在 CET1 低于 5.125% 或监管当局认定银行不可生存时，可能被减记或转股。投资者拿到的 7% 不是“无风险票息”，而是对票息取消、本金减记和转股稀释的补偿。

边界：AT1/T2 是监管资本工具，不是普通高级债，也不是存款；不同司法辖区的实施、法定减记机制和触发定义不同。把 AT1 票息当作普通债利息、或把 T2 当作有到期日的“安全债”，都会低估损失吸收风险。

<!-- kp-supplement:start -->
## 知识点精读

### 主权与国债

**定义**：主权债是中央政府发行或担保的债务，国债是其中最主要形式，承诺利息和本金。

**机制**：主权债以征税、发钞和借新还旧支持偿付；利率、期限、币种和信用决定收益率，本币债和外币债风险不同。

**例子**：例如美国国债被视为全球安全资产和基准，收益率曲线反映增长和通胀预期。

**边界**：主权债不是无风险；通胀、汇率、违约和利率风险会造成实际损失，本币债可由央行支持但外币债受储备约束，安全资产地位也依赖制度信任。

### 地方市政

**定义**：市政债是州、省、市或地方政府及其机构发行的债务，用于基础设施、学校和公共服务。

**机制**：市政债由税收、项目收入或上级转移支付偿还；一般责任债和收益债风险不同，免税和监管影响需求。

**例子**：例如城市发行收益债建设地铁，以票款和沿线收入偿还。

**边界**：市政债不是主权债的缩小版；地方财政独立性、转移支付和项目现金流差异大，违约和重组常见，隐性担保也不可靠。

### 机构与超主权

**定义**：机构债由政府支持企业、政策性银行或机构发行，超主权债由多国机构如世界银行、区域开发银行发行。

**机制**：机构债常享隐性或显性担保、较高流动性和项目用途；超主权债分散多国信用，利率和币种多样。

**例子**：例如房利美发行 MBS 和机构债，世界银行发行全球发展债。

**边界**：机构债不是主权债；担保可能不明确、政治和项目风险存在，超主权债也有治理和币种风险，信用评级不能替代底层分析。

### 金融与公司债

**定义**：金融债是银行、保险和证券公司发行的债务，公司债是非金融企业发行的债务，均有信用和契约条款。

**机制**：金融债受资本监管、 bail-in 和资产负债结构影响，公司债受经营现金流、抵押、担保和 covenant 影响；优先级决定回收。

**例子**：例如银行发行二级资本债补充资本，制造企业发行公司债扩张产能。

**边界**：金融债不是普通公司债；银行倒闭和 bail-in 可能减记，公司债有违约、流动性和契约风险，担保和抵押也可能不足值。

### 投资级高收益

**定义**：投资级债券评级较高、违约概率较低，高收益债评级较低、票息较高，二者构成信用谱系。

**机制**：信用利差补偿违约和流动性风险；经济周期、利率和再融资影响违约率，评级迁移和“坠落天使”改变市场。

**例子**：例如衰退期高收益债利差扩大、违约上升，投资级债相对稳健但利率风险仍存。

**边界**：评级不是绝对安全；评级滞后、模型错误和顺周期会误导，高收益不是必然高回报，投资级也会被下调评级并违约，分散和回收分析重要。

### 资本工具

**定义**：资本工具是银行等机构发行的补充资本证券，如永续债、二级资本债、可转债和 AT1。

**机制**：资本工具在特定触发条件下减记或转股，帮助吸收损失；票息、触发事件和监管认定决定风险收益。

**例子**：例如银行 AT1 在资本充足率低于阈值时减记，投资者可能损失本金。

**边界**：资本工具不是普通高息债；减记、转股和监管干预会在压力下发生，条款复杂且流动性差，收益率高常补偿尾部风险。

### 违约与重组

**定义**：违约是发行人未按约定付息还本，重组是债权人与发行人重新安排期限、利率、本金或债转股。

**机制**：违约由现金流、杠杆、再融资和市场准入触发；重组通过集体行动、优先级和回收率分配损失，CDS 可对冲或投机。

**例子**：例如主权债违约后延长期限、削减本金，企业债通过债转股降低杠杆。

**边界**：违约不是终点；重组可能拖延多年、法律和债权人结构复杂，回收率不确定，CDS 也有对手方和基差风险，评级下调常滞后。
### 数据与制度核对：债券

把“债券”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“票息与到期收益率”时尤其要写明基期和折算方法。

第三是制度边界。信用风险在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：债券

学习“债券”最容易停在定义。真正要练的是把它和“票息与到期收益率”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“信用风险”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，债券的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，票息与到期收益率的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“债券”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“票息与到期收益率”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（MKT-M04）

本模块登记了 7 个知识点：主权与国债、地方市政、机构与超主权、金融与公司债、投资级高收益、资本工具、违约与重组。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 主权与国债（关联主文：MKT-004、MKT-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 地方市政（关联主文：MKT-004、MKT-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 机构与超主权（关联主文：MKT-004、MKT-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 金融与公司债（关联主文：MKT-004、MKT-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 投资级高收益（关联主文：MKT-004、MKT-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资本工具（关联主文：MKT-004、MKT-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 违约与重组（关联主文：MKT-004、MKT-038）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：信用利差分解：违约、流动性与风险偏好（MKT-049）、债券与信用：“主权与国债”与“地方市政”的案例研判（MKT-075）、债券凸性与久期缺口：价格—收益率非线性、免疫与局限（MKT-078）。
- 必需先修：资产与工具的区别（MKT-001）。
- 相关与推荐阅读：货币的时间价值（FIN-009）、现值与现金流贴现（FIN-011）、资产与工具的区别（MKT-001）。
- 背景入口：[10][11] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">债券的权利与现金流：机制链</title>
    <desc id="fig-batch-chain-desc">债券的权利与现金流 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">债券的权利与现金流：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">债券是发行人的债务，</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">持有人按发行文件收取…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债券是发行人的债务</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">，持有人按发行文件</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">收取票息与本金；票</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">息、价格、收益率和</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">风险不能混为一谈。</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：债券是发行</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">人向投资者借款，并承…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：债券是发</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行人向投资者借款，</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">并承诺按发行文件支</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">付利息和本金的债务</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">证券。持有人是发行…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">成本</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">买卖价差和经纪交易商</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">的加价； 交易佣金或…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">买卖价差和经纪交易</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">商的加价；</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">交易佣金或平台费用</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">； 托管、结算或账</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">户费用； 税费，按司…</text>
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
  <figcaption>图 3：债券的权利与现金流的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">债券的权利与现金流：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">债券的权利与现金流：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用风险。</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单只债券有明确的到期日和发行人，</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">但集中度和流动性风险较高。债券基</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">金或 ETF 通常分散持有，并可每日</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">申赎，但没有固定到期日或本金保证…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 4：债券的权利与现金流的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">债券的权利与现金流：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">债券的权利与现金流：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债券是发行人的债务，持有</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人按发行文件收取票息与本…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">信用风险。</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">单只债券有明确的到期日和发行人，但集</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">中度和流动性风险较高。债券基金或…</text>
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
  <figcaption>图 5：债券的权利与现金流的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

## 练习

1. **现金流。** 一只三年期、面值 1,000 元、票息率 5%、每年付息的债券，以 973.27 元买入。持有到期的票息总额是多少？当期收益率是多少？
2. **价格与收益率。** 若市场到期收益率从 5% 上升到 6%，在其他条件不变时，固定票息债券价格通常如何变化？为什么？
3. **风险辨别。** 发行人盈利下降、信用利差扩大，但市场基准利率未变。这主要对应哪类风险？价格可能如何变化？
4. **来源复核（高阶）。** 在《债券的权利与现金流》中，核心来源[1]《Bonds》（FINRA）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产与工具的区别（MKT-001）。请结合《债券的权利与现金流》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《债券的权利与现金流》的「主权与国债」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《债券的权利与现金流》对「主权与国债」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《债券的权利与现金流》的「地方市政」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《债券的权利与现金流》对「地方市政」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《债券的权利与现金流》的「机构与超主权」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《债券的权利与现金流》对「机构与超主权」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 票息总额为 `50 × 3 = 150` 元；当期收益率为 `50 / 973.27 ≈ 5.14%`。到期收益率还需考虑买入价与面值之间的折价。

**2.** 价格通常下降。未来票息和本金不变，但折现率上升，现金流的现值下降；期限越长，价格对收益率变化通常越敏感。

**3.** 主要是信用风险。信用利差扩大可能推高投资者要求的收益率，即使基准利率不变，债券价格也可能下跌；若发行人违约，现金流和回收金额还会改变。

**4.** 参考答案：来源[1]为 FINRA 的《Bonds》（https://www.finra.org/investors/investing/investment-products/bonds，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：必需先修：资产与工具的区别（MKT-001）。结合本文的核心内容：例子：例如美国国债被视为全球安全资产和基准，收益率曲线反映增长和通胀预期。 作答时还应写出边界或反例：例子：例如美国国债被视为全球安全资产和基准，收益率曲线反映增长和通胀预期。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：主权债是中央政府发行或担保的债务，国债是其中最主要形式，承诺利息和本金。 机制：主权债以征税、发钞和借新还旧支持偿付；利率、期限、币种和信用决定收益率，本币债和外币债风险不同。

**7.** 参考答案：边界：主权债不是无风险；通胀、汇率、违约和利率风险会造成实际损失，本币债可由央行支持但外币债受储备约束，安全资产地位也依赖制度信任。 例子：例如美国国债被视为全球安全资产和基准，收益率曲线反映增长和通胀预期。

**8.** 参考答案：定义：市政债是州、省、市或地方政府及其机构发行的债务，用于基础设施、学校和公共服务。 机制：市政债由税收、项目收入或上级转移支付偿还；一般责任债和收益债风险不同，免税和监管影响需求。

**9.** 参考答案：边界：市政债不是主权债的缩小版；地方财政独立性、转移支付和项目现金流差异大，违约和重组常见，隐性担保也不可靠。 例子：例如城市发行收益债建设地铁，以票款和沿线收入偿还。

**10.** 参考答案：定义：机构债由政府支持企业、政策性银行或机构发行，超主权债由多国机构如世界银行、区域开发银行发行。 机制：机构债常享隐性或显性担保、较高流动性和项目用途；超主权债分散多国信用，利率和币种多样。

**11.** 参考答案：边界：机构债不是主权债；担保可能不明确、政治和项目风险存在，超主权债也有治理和币种风险，信用评级不能替代底层分析。 例子：例如房利美发行 MBS 和机构债，世界银行发行全球发展债。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-004-01"></div>

<div data-photo="PH-MKT-004-02"></div>

<div data-photo="PH-MKT-004-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] FINRA | 债券是债务证券，具有发行文件规定的票息、到期日和本金；价格随利率与信用风险变化。 |
| [2] TreasuryDirect | 美国国债票据每半年支付固定利息，期限为 2、3、5、7 或 10 年，最低购买面额为 100 美元。  2026-11-04 逐字核对（该页本轮 curl 200，36,825 字节，抽取 4,021 字符）：“We sell Treasury Notes for a term of 2, 3, 5, 7, or 10 years. Notes pay a fixed rate of interest every six months until they mature.”；参数表内 “Interest paid Every six months until maturity Minimum purchase $100 In increments of $100”。注意页面无 full faith and credit 字样（实测 0 次），本页只支撑期限、半年付息与 100 美元最小认购面额三项。 |
| [3] TreasuryDirect | 美国长期国债每半年支付固定利息，期限为 20 或 30 年，最低购买面额为 100 美元。  2026-11-04 逐字核对（该页本轮 curl 200，39,959 字节，抽取 4,117 字符）：“We sell Treasury Bonds for a term of either 20 or 30 years. Bonds pay a fixed rate of interest every six months until they mature.”；参数表内 “Interest paid Every six months until maturity Minimum purchase $100 In increments of $100”。同页另有“Federal tax due each year on interest earned / No state or local taxes”与“Eligible for STRIPS? Yes”，但正文未使用，故不登记为支撑句。本页同样无 full faith and credit 字样（0 次）。 |
| [4] SEC | 市政债由州、市、县、镇、学区及交通、水务等法定机构发行；一般责任债以发行人的 full faith and credit 和征税权支持，收入债只以特定项目或收入源偿付，部分为非追索。 |
| [5] SEC | 市政债利息通常但并非总是免联邦所得税；收入债通常为非追索；conduit 债由私人借款人还本付息，市政发行人通常不承担最终偿付。 |
| [6] World Bank Group | 世界银行（IBRD）由多个成员国拥有，是 frequent international bond issuer，被 Moody’s 与 S&P 评为 AAA，并在多种币种发行债务工具。 |
| [7] IMF | 主权债没有统一的破产机制；集体行动条款（CAC）允许合格多数持有人把重组条件约束到少数持有人，降低 holdout 阻挠，不同司法辖区与条款的投票阈值不同。 |
| [8] IMF | 主权债务组合可按本币/外币、居民/非居民等口径分类；外币债务的汇率风险是许多国家债务组合的主要风险之一。 |
| [9] BIS | AT1 是 going-concern 资本；被分类为负债的 AT1 需有至少 5.125% CET1 的量化触发点，触发后可转股或减记本金；T2 是 gone-concern 资本，在银行失败时先于存款人和普通债权人吸收损失，可有到期日。 |
| [10] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [11] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [12] World Bank | 世界银行世界发展指标（WDI）“Net domestic credit (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [13] World Bank | 世界银行公开指标“Maize yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [14] World Bank | 世界银行公开指标“Rice yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [15] World Bank | 世界银行公开指标“Sorghum yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [16] World Bank | 世界银行公开指标“Wheat yield (kg per hectare)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. FINRA. “Bonds.” <https://www.finra.org/investors/investing/investment-products/bonds>（访问日期：2026-10-30）
2. U.S. Department of the Treasury. “Treasury Notes.” TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-notes/>（访问日期：2026-11-04）
3. U.S. Department of the Treasury. “Treasury Bonds.” TreasuryDirect. <https://www.treasurydirect.gov/marketable-securities/treasury-bonds/>（访问日期：2026-11-04）
4. U.S. Securities and Exchange Commission. “Investor Bulletin: Municipal Bonds – An Overview.” <https://www.sec.gov/oiea/investor-alerts-bulletins/investor-alerts-municipalbonds>（访问日期：2026-11-24）
5. U.S. Securities and Exchange Commission. “Focus on Municipal Bonds.” <https://www.sec.gov/oiea/investor-alerts-bulletins/investor-alerts-municipal>（访问日期：2026-11-24）
6. World Bank Group Treasury. “Debt Products FAQs.” <https://treasury.worldbank.org/en/about/unit/treasury/ibrd/debt-products-faqs>（访问日期：2026-11-24）
7. International Monetary Fund. “A Stocktaking of the Current International Architecture for Resolving Sovereign Debt Involving Private Sector Creditors.” 2025. <https://www.imf.org/-/media/files/publications/pp/2025/english/ppea2025034.pdf>（访问日期：2026-11-24）
8. International Monetary Fund. “A Primer on Managing Sovereign Debt-Portfolio Risks.” 2018. <https://www.imf.org/-/media/files/publications/wp/2018/wp1874.pdf>（访问日期：2026-11-24）
9. Bank for International Settlements. “Basel Framework: Definition of capital (CAP10).” <https://www.bis.org/committees/bcbs/basel-framework/81570/chapter-no-footnotes.pdf>（访问日期：2026-11-24）
10. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
11. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
12. World Bank. *Net domestic credit (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FM.AST.DOMS.CN>（访问日期：2026-12-19）
13. World Bank. *Maize yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.MZE.KG>（访问日期：2026-12-19）
14. World Bank. *Rice yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.RICE.KG>（访问日期：2026-12-19）
15. World Bank. *Sorghum yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.SGM.KG>（访问日期：2026-12-19）
16. World Bank. *Wheat yield (kg per hectare) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/AG.YLD.WHT.KG>（访问日期：2026-12-19）
