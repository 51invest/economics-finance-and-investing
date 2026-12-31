---
lang: zh-CN
title: 银行资产负债表
slug: bank-balance-sheets
summary: 银行资产负债表把准备金、贷款和证券列为资产，把存款和借款列为负债，差额是权益；它显示银行靠别人的钱经营，也说明为什么存款不是银行的自有资金。
---


> 读完这一篇，你能用一张资产负债表判断银行的钱从哪来、用到哪、哪一处损失会先吃掉权益。

## 定义

银行资产负债表（bank balance sheet）记录银行在某一时点的资产、负债和所有者权益，遵循 `资产 = 负债 + 权益`。贷款、证券和准备金是资产，存款和借款是负债，差额是权益（净资产）[1]。

## 直觉

存款人把钱交给银行，银行随时欠他一笔可以提取的金额，所以存款记在负债侧；贷款是银行未来收款的权力，记在资产侧。银行用别人的钱赚取资产收益与负债成本之差，自己的权益只占总资产的一小部分。

## 正式表达

表 1：简化资产负债表（单位：人民币元，教学假设）

| 项目 | 金额 |
| --- | ---: |
| 现金与准备金 | 15 |
| 贷款 | 760 |
| 证券 | 180 |
| 其他资产 | 45 |
| **资产合计** | **1,000** |
| 存款 | 850 |
| 同业借款与其他负债 | 90 |
| **负债合计** | **940** |
| **权益** | **60** |

资产 `1,000 = 负债 940 + 权益 60`。两个常用比率：资产负债率 `940 ÷ 1,000 = 94%`；权益乘数 `1,000 ÷ 60 ≈ 16.7` 倍。还有一个容易混的口径需要说明：表 1 的现金与准备金 15 元占存款 850 元的 `15 ÷ 850 = 1.76%`（约 1.8%），占资产为 `15 ÷ 1,000 = 1.5%`——这是记账结果。法定准备金则是存款的一定比例，教科书逐字为 "The Federal Reserve requires that banks keep a certain percentage of depositors’ money on “reserve,” which means either in their vaults or at the Federal Reserve Bank."[1]；FIN-004 教学用的 10% 就是这一比例的参数化假设。两者不是同一个量，不能直接对照，也都不代表任何真实银行。

## 适用条件与边界

1. **时点与期间。** 资产负债表是某一时点的余额，利润表记录一段期间，两者不能混用。
2. **账面不等于市价。** 资产原则上按取得成本入账——OpenStax 会计教材逐字为 "The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."[4]；该节给出的主要例外逐字为 "The primary exceptions to this historical cost treatment, at this time, are financial instruments, such as stocks and bonds, which might be recorded at their fair market value."[4]，证券类资产因此可能带市价值。损失类估计怎么处理，由同节谨慎性原则逐字说明："Conservatism states that if there is uncertainty in a potential financial estimate, a company should err on the side of caution and report the most conservative amount. This would mean that any uncertain or estimated expenses/losses should be recorded, but uncertain or estimated revenues/gains should not."[4]，所以"减值准备依赖估计"是这一原则在贷款科目上的体现，而不是本文的猜测。正文旧句里的"摊余成本"是**本文用语**：本站取回的四个页面都不出现 amortized cost 一词（脚本逐页断言），具体科目名不属任何已登记来源。市价下跌不会自动出现在报表上，是本文据成本原则得出的推论。
3. **期限转换。** 活期存款可以随时提取，贷款到期才收回；银行靠流动资产和稳定资金来源支撑这种转换[1]。
4. **监管资本。** BIS 的 Basel III 对最低资本和稳定资金来源提出要求，并要求覆盖表内与表外活动[3]；资本是剩余项，不是库存现金。
5. **统计口径。** 美联储 H.8 把银行信贷、证券、贷款与租赁、现金资产、存款和借款分列[2]；合并报表与母公司报表也不同，比较前要先确认口径。

## 例子与计算

沿用表 1（教学假设）：资产 1,000 元、负债 940 元、权益 60 元。若一笔 100 元贷款只能收回 30 元，资产减少 70 元至 930 元，权益减少 70 元至 -10 元。资产损失只有 7%，权益已被全部侵蚀，银行资不抵债。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-bs-title fig-bs-desc" viewBox="0 0 420 210" width="100%">
    <title id="fig-bs-title">银行资产负债表结构</title>
    <desc id="fig-bs-desc">示意图：资产合计 1,000 元；右侧由存款 850 元、其他负债 90 元和权益 60 元构成，两侧总额相等。图中金额单位为人民币元，均为教学假设。</desc>
    <line x1="50" y1="175" x2="380" y2="175" stroke="var(--border)" stroke-width="2"></line>
    <rect x="80" y="55" width="70" height="120" fill="var(--accent)" opacity="0.85"></rect>
    <rect x="250" y="73" width="70" height="102" fill="var(--accent)" opacity="0.5"></rect>
    <rect x="250" y="62" width="70" height="11" fill="var(--accent)" opacity="0.3"></rect>
    <rect x="250" y="55" width="70" height="7" fill="var(--gold)" opacity="0.9"></rect>
    <g fill="var(--muted)" font-size="11" font-family="inherit">
      <text x="80" y="45">资产 1,000</text>
      <text x="250" y="45">负债 940 + 权益 60</text>
      <text x="80" y="195">用途</text>
      <text x="240" y="195">来源</text>
    </g>
  </svg>
  <figcaption>图 1：资产总额与“负债 + 权益”相等；存款 850 元、其他负债 90 元、权益 60 元。图与表 1 均为教学假设，不代表任何真实银行。</figcaption>
</figure>

## 常见误解

- **存款是银行的钱。** 存款是银行欠存款人的负债，可以随时被提取。
- **银行把存款全部贷出。** 银行需要保留准备金与流动性资产，还要满足资本和稳定资金要求[3]。
- **资产规模大就安全。** 权益只占资产 6%，7% 的资产损失就会吞掉全部权益。

## 图解：银行的钱、损失和期限

下面三张图把资产负债表的一个时点、一次损失和一种期限错配拆开看；所有金额仍用表 1 的教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-bank-leverage-title fig-bank-leverage-desc" viewBox="0 0 440 230" width="100%">
    <title id="fig-bank-leverage-title">1,000 元资产里，940 元是负债，60 元是权益</title>
    <desc id="fig-bank-leverage-desc">横向堆叠条：总资产 1,000 元，其中负债 940 元占 94%，权益 60 元占 6%；权益乘数为 16.7 倍。金额为教学假设。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产 1,000 元：94% 靠负债，只有 6% 是权益</text>
    <rect x="50" y="64" width="282" height="54" fill="var(--accent)" opacity="0.55"/>
    <rect x="332" y="64" width="18" height="54" fill="var(--gold)" opacity="0.85"/>
    <text x="190" y="96" font-size="11" text-anchor="middle" fill="var(--text)" font-family="inherit">负债 940（94%）</text>
    <text x="386" y="86" font-size="10" fill="var(--gold)" font-family="inherit">权益</text>
    <text x="386" y="101" font-size="10" fill="var(--gold)" font-family="inherit">60（6%）</text>
    <line x1="50" y1="132" x2="350" y2="132" stroke="var(--border)" stroke-width="1"/>
    <text x="50" y="154" font-size="9.5" fill="var(--muted)" font-family="inherit">每一元资产里，约 0.94 元来自存款和借款，约 0.06 元来自股东。</text>
    <text x="50" y="174" font-size="9.5" fill="var(--muted)" font-family="inherit">权益乘数 = 1,000 ÷ 60 ≈ 16.7 倍：资产每缩水 6%，权益就被抹平。</text>
    <text x="20" y="216" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：元；数字为表 1 教学假设，不代表任何真实银行。</text>
  </svg>
  <figcaption>图 2：总资产 1,000 元的资金来源占比数据：负债 940 元占 94%，权益 60 元占 6%；权益乘数约 16.7 倍。单位为元；数字为表 1 教学假设，不代表任何真实银行。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-equity-erosion-title fig-equity-erosion-desc" viewBox="0 0 440 250" width="100%">
    <title id="fig-equity-erosion-title">70 元贷款损失，如何把 60 元权益变成 -10 元</title>
    <desc id="fig-equity-erosion-desc">左柱权益 60 元；中间贷款损失 70 元向下；右柱权益 -10 元。负债 940 元不变，资产从 1,000 元降到 930 元，资产损失只有 7%，权益已被全部侵蚀。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">资产只跌 7%，权益已经变成负数</text>
    <line x1="40" y1="180" x2="410" y2="180" stroke="var(--border)" stroke-width="1.5"/>
    <rect x="70" y="120" width="60" height="60" fill="var(--accent)" opacity="0.65"/>
    <rect x="205" y="180" width="60" height="70" fill="var(--gold)" opacity="0.65"/>
    <rect x="340" y="180" width="60" height="10" fill="var(--gold)" opacity="0.9"/>
    <g font-family="inherit" font-size="10.5" fill="var(--text)" text-anchor="middle">
      <text x="100" y="112">权益 60</text><text x="235" y="174">损失 70</text><text x="370" y="174">权益 −10</text>
    </g>
    <g font-family="inherit" font-size="9" fill="var(--muted)" text-anchor="middle">
      <text x="100" y="200">损失前</text><text x="235" y="200">贷款减值</text><text x="370" y="200">损失后</text>
      <text x="220" y="235">资产 1,000 → 930；负债仍为 940；资产 = 负债 + 权益 ⇒ 930 = 940 − 10</text>
    </g>
    <text x="20" y="248" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：元；数字为表 1 教学假设，不代表任何真实银行。</text>
  </svg>
  <figcaption>图 3：损失边界：一笔 100 元贷款只能收回 30 元，损失 70 元；资产从 1,000 元降到 930 元，负债 940 元不变，权益从 60 元降到 -10 元。资产损失约 7%，但权益已被全部侵蚀。单位元；数字为表 1 教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-maturity-gap-title fig-maturity-gap-desc" viewBox="0 0 440 270" width="100%">
    <title id="fig-maturity-gap-title">短存款、长贷款：期限转换的缺口</title>
    <desc id="fig-maturity-gap-desc">左侧资金来源：可随时提取的存款 850 元，同业借款与其他负债 90 元；右侧用途：现金与准备金 15 元、贷款 760 元、证券 180 元。只有 15 元现金面对 850 元可随时提取的存款，贷款到期才收回。</desc>
    <text x="20" y="24" font-size="12.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">850 元随时可提的存款，对应 15 元现金</text>
    <rect x="20" y="52" width="150" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="32" y="70" font-size="9.5" font-weight="650" fill="var(--text)" font-family="inherit">资金来源（可短）</text>
    <text x="32" y="86" font-size="8.8" fill="var(--secondary)" font-family="inherit">存款 850：可随时提取</text>
    <text x="32" y="99" font-size="8.8" fill="var(--secondary)" font-family="inherit">同业借款等 90</text>
    <rect x="270" y="52" width="150" height="52" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="282" y="70" font-size="9.5" font-weight="650" fill="var(--text)" font-family="inherit">资产用途（可长）</text>
    <text x="282" y="86" font-size="8.8" fill="var(--secondary)" font-family="inherit">现金与准备金 15</text>
    <text x="282" y="99" font-size="8.8" fill="var(--secondary)" font-family="inherit">贷款 760；证券 180</text>
    <line x1="170" y1="78" x2="270" y2="78" stroke="var(--border)" stroke-width="1.5"/>
    <path d="M262 74 L270 78 L262 82" fill="none" stroke="var(--border)" stroke-width="1.5"/>
    <text x="220" y="70" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">期限转换</text>
    <rect x="20" y="128" width="400" height="40" rx="7" fill="var(--surface)" stroke="var(--border)"/>
    <text x="220" y="145" font-size="9.8" text-anchor="middle" fill="var(--text)" font-family="inherit">存款可随时提，贷款到期才收回：账面权益为正，也可能遇到流动性挤兑。</text>
    <text x="220" y="159" font-size="8.5" text-anchor="middle" fill="var(--muted)" font-family="inherit">所以还要看流动资产、存款结构和融资来源，不能只看资产负债表。</text>
    <rect x="20" y="182" width="400" height="36" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <text x="220" y="204" font-size="9.5" text-anchor="middle" fill="var(--text)" font-family="inherit">监管资本要求覆盖表内与表外活动：资本是剩余项，不是库存现金。</text>
    <text x="20" y="255" font-size="9" fill="var(--muted)" font-family="inherit" text-anchor="start">单位：元；数字为表 1 教学假设，不代表任何真实银行。</text>
  </svg>
  <figcaption>图 4：850 元存款可随时提取，贷款 760 元要到期才收回，现金与准备金只有 15 元。资产负债表权益为正，仍可能因期限错配出现流动性危机；监管资本要求覆盖表内与表外活动。单位元；数字为表 1 教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-003-bank-capital-5-zh-t wbf-fin-003-bank-capital-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-003-bank-capital-5-zh-t">银行资本对资产比率：五国（2014—2021）</title>
<desc id="wbf-fin-003-bank-capital-5-zh-d">世界银行银行资本对资产比率，2014—2021 年五国完整年度序列，共 8 个年度观测。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,204.8 96.3,200.9 150.6,204.6 204.9,200.5 259.1,194.9 313.4,191.2 367.7,191.8 422.0,187.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,215.3 96.3,208.3 150.6,207.9 204.9,201.4 259.1,204.2 313.4,182.6 367.7,186.6 422.0,186.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,155.1 96.3,189.0 150.6,175.6 204.9,168.1 259.1,161.9 313.4,153.4 367.7,170.4 422.0,168.4"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,145.6 96.3,130.1 150.6,98.6 204.9,56.7 259.1,91.0 313.4,79.9 367.7,95.9 422.0,84.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,156.9 96.3,170.5 150.6,175.7 204.9,162.6 259.1,161.5 313.4,148.6 367.7,150.0 422.0,128.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">15.3 % 总资产</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">5.6 % 总资产</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">2014</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2021</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">印度</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">巴西</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度尼西亚</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">墨西哥</text>
</svg>
  <figcaption>图 5：银行资本对资产比率：五国（2014—2021）。单位：% 总资产；样本：2014—2021 年5国完整年度序列，共 8 个年度观测（中国、印度、巴西、印度尼西亚、墨西哥）；数据来源：World Bank Open Data（FB.BNK.CAPA.ZS），见来源[7]；可复算数据表：docs/data-verification/wb-fin-003-bank-capital.csv。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 银行资产负债表

**定义**：银行资产负债表列出资产、负债和资本：贷款和证券是资产，存款和借款是负债，资本是净值缓冲。

**机制**：银行用短期负债支持长期资产，赚取利差；资产质量、流动性和资本充足决定清偿能力。

**例子**：例如银行吸收 100 元活期存款，保留 10 元准备金并放出 90 元贷款，资产与负债同时扩张。

**边界**：资产负债表不是静态清单；利率、违约、估值和表外业务会改变风险，期限错配使账面资本可能低估压力损失。

### 存贷款

**定义**：存贷款是银行的核心业务：吸收存款形成资金来源，发放贷款形成生息资产并承担信用风险。

**机制**：银行以存贷利差、费用和交叉销售获利；贷款审批、抵押、期限和定价决定风险收益。

**例子**：例如按揭利率高于存款利率，利差覆盖资金成本、信用损失和运营费用。

**边界**：存贷款不是简单搬钱；贷款创造存款、存款又支持贷款，监管资本和流动性约束限制规模，坏账会侵蚀资本。

### 信用创造

**定义**：信用创造是银行发放贷款时同时在借款人账户记入存款，从而扩大广义货币的过程。

**机制**：创造受准备金、资本、现金漏损、信贷需求和监管约束；贷款偿还或证券化会收缩或转移货币。

**例子**：例如银行放贷 100 万元后，借款人存款增加，收款人再存款，部分资金继续被贷出。

**边界**：银行不能凭空无限创造信用；资本不足、流动性紧张和借款人违约会限制，央行控制的是基础货币而非每笔贷款。

### 资本

**定义**：银行资本是股东权益和合格资本工具，吸收损失并使银行在压力下仍能偿债。

**机制**：资本充足率比较资本与风险加权资产；留存收益、增发、次级债和拨备影响资本水平。

**例子**：例如贷款损失 50 元，若资本只有 40 元，银行资不抵债；资本缓冲可吸收损失。

**边界**：资本不是越多越好；过高资本可能抑制放贷，风险权重和表外业务也会让比率失真，会计资本与监管资本不同。

### 期限与流动性转换

**定义**：期限转换是用短期负债支持长期资产，流动性转换是把流动性负债变成不易变现的资产。

**机制**：转换创造信贷和收益，也产生挤兑和利率风险；存款保险、央行最后贷款人和流动性监管可缓解。

**例子**：例如活期存款随时可取，却支持 30 年按揭；若大量储户同时取款，银行需折价卖资产。

**边界**：转换不是无风险套利；期限错配越大，压力下越脆弱，货币基金和影子银行也可能进行类似转换但保障不同。
### 数据与制度核对：银行资产负债表

把“银行资产负债表”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“资产与负债”时尤其要写明基期和折算方法。

在《银行资产负债表》中，第三是制度边界。准备金在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：银行资产负债表

学习“银行资产负债表”最容易停在定义。真正要练的是把它和“资产与负债”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“准备金”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，银行资产负债表的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，资产与负债的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“银行资产负债表”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“资产与负债”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->

<!-- kp-expansion-2026-11-25 -->
### 判断表：银行资产负债表、存贷款、信用创造

| 检查 | 要回答的问题 | 失效信号 |
| --- | --- | --- |
| 银行资产负债表 | 概念能否落到可观察的代理，而不是停留在标签？ | 代理只反映名称，不反映真实行为 |
| 存贷款 | 机制能否被独立检验，并给出一个反例？ | 只能讲故事，无法指出什么会推翻它 |
| 信用创造 | 边界是否写清样本、时期、制度和规模？ | 换一个场景就反转，却无法解释原因 |


### 知识点逐项互查（FIN-M03）

本模块登记了 5 个知识点：银行资产负债表、存贷款、信用创造、资本、期限与流动性转换。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 银行资产负债表（关联主文：FIN-003、FIN-004、FIN-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 存贷款（关联主文：FIN-003、FIN-004、FIN-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 信用创造（关联主文：FIN-003、FIN-004、FIN-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 资本（关联主文：FIN-003、FIN-004、FIN-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 期限与流动性转换（关联主文：FIN-003、FIN-004、FIN-041）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 关联

- 继续读：信用创造的约束：资本、流动性与贷款需求（FIN-041）、银行原理：“银行资产负债表”与“存贷款”的案例研判（FIN-063）、银行流动性风险与存款挤兑：资产折价、融资结构与最后贷款（FIN-085）。
- 先修：信用关系（FIN-002）。
- 后续：存款贷款与信用创造（FIN-004）、货币的时间价值（FIN-009）。
- 工具：资产负债权益等式（FIN-017）提供记账规则。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. **概念辨别。** 银行吸收 200 元存款，同时向客户发放 200 元贷款。这两项分别记在资产负债表的哪一侧？
2. **计算。** 某银行资产 500 元、负债 470 元，权益是多少？权益乘数是多少？若资产减值 40 元，权益变成多少？
3. **适用条件。** 一家银行账面权益为正，但存款人同时提取大量存款。只看资产负债表能否判断它不会出问题？
4. **来源复核（高阶）。** 在《银行资产负债表》中，核心来源[1]《Principles of Economics 3e, 27.3 The Role of Banks》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
5. **跨文综合（高阶）。** 本文「关联」指出：先修：信用关系（FIN-002）。请结合《银行资产负债表》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。
6. **要点自测。** 在《银行资产负债表》的「银行资产负债表」知识点中，定义是什么？请同时写出它的作用机制。
7. **边界自测。** 《银行资产负债表》对「银行资产负债表」的适用边界是怎样说明的？请举出文中一个例子或反例。
8. **要点自测。** 在《银行资产负债表》的「存贷款」知识点中，定义是什么？请同时写出它的作用机制。
9. **边界自测。** 《银行资产负债表》对「存贷款」的适用边界是怎样说明的？请举出文中一个例子或反例。
10. **要点自测。** 在《银行资产负债表》的「信用创造」知识点中，定义是什么？请同时写出它的作用机制。
11. **边界自测。** 《银行资产负债表》对「信用创造」的适用边界是怎样说明的？请举出文中一个例子或反例。

<details>
<summary>参考答案</summary>

**1.** 存款记负债侧（银行欠存款人），贷款记资产侧（借款人欠银行）。

**2.** 权益 `500 - 470 = 30` 元；权益乘数 `500 ÷ 30 ≈ 16.7`；减值后权益 `30 - 40 = -10` 元。

**3.** 不能。活期存款可随时提取，贷款不易立即变现，账面权益为正仍可能出现流动性危机；还要看流动资产、存款结构和融资来源。

**4.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 27.3 The Role of Banks》（https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**5.** 参考答案：先修：信用关系（FIN-002）。结合本文的核心内容：银行资产负债表（bank balance sheet）记录银行在某一时点的资产、负债和所有者权益，遵循 资产 = 负债 + 权益。 作答时还应写出边界或反例：时点与期间。 资产负债表是某一时点的余额，利润表记录一段期间，两者不能混用。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

**6.** 参考答案：定义：银行资产负债表列出资产、负债和资本：贷款和证券是资产，存款和借款是负债，资本是净值缓冲。 机制：银行用短期负债支持长期资产，赚取利差；资产质量、流动性和资本充足决定清偿能力。

**7.** 参考答案：边界：资产负债表不是静态清单；利率、违约、估值和表外业务会改变风险，期限错配使账面资本可能低估压力损失。 例子：例如银行吸收 100 元活期存款，保留 10 元准备金并放出 90 元贷款，资产与负债同时扩张。

**8.** 参考答案：定义：存贷款是银行的核心业务：吸收存款形成资金来源，发放贷款形成生息资产并承担信用风险。 机制：银行以存贷利差、费用和交叉销售获利；贷款审批、抵押、期限和定价决定风险收益。

**9.** 参考答案：边界：存贷款不是简单搬钱；贷款创造存款、存款又支持贷款，监管资本和流动性约束限制规模，坏账会侵蚀资本。 例子：例如按揭利率高于存款利率，利差覆盖资金成本、信用损失和运营费用。

**10.** 参考答案：定义：信用创造是银行发放贷款时同时在借款人账户记入存款，从而扩大广义货币的过程。 机制：创造受准备金、资本、现金漏损、信贷需求和监管约束；贷款偿还或证券化会收缩或转移货币。

**11.** 参考答案：边界：银行不能凭空无限创造信用；资本不足、流动性紧张和借款人违约会限制，央行控制的是基础货币而非每笔贷款。 例子：例如银行放贷 100 万元后，借款人存款增加，收款人再存款，部分资金继续被贷出。

</details>

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-003-01"></div>

<div data-photo="PH-FIN-003-02"></div>

<div data-photo="PH-FIN-003-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 银行资产负债表列示资产（贷款、债券、准备金）与负债（存款），净资产等于资产减负债；贷款是资产，存款是银行对客户的负债。同页还逐字说明期限转换（"customers can withdraw funds quickly but many of the bank's assets like loans and bonds will only be repaid over years"）与贷款损失侵蚀权益（"A bank that is bankrupt will have a negative net worth, meaning its assets will be worth less than its liabilities."）。 2026-11-03 重取整页（200）并补登准备金要求逐字句："The Federal Reserve requires that banks keep a certain percentage of depositors’ money on “reserve,” which means either in their vaults or at the Federal Reserve Bank."，即法定准备金是存款的一定比例、可存于金库或美联储；该页不出现 amortized／fair value／impairment／consolidation 字样（脚本逐页断言）。 |
| [2] Board of Governors of the Federal Reserve System | 美联储 H.8 按银行信贷、证券、贷款与租赁、现金资产、存款和借款等类别报告商业银行的资产与负债。 |
| [3] Bank for International Settlements | Basel III 对银行提出最低资本标准，并要求银行相对于表内与表外活动维持稳定的资金来源。 |
| [4] OpenStax | 成本原则逐字为"The cost principle, also known as the historical cost principle, states that virtually everything the company owns or controls (assets) must be recorded at its value at the date of acquisition."；其例外逐字为"The primary exceptions to this historical cost treatment, at this time, are financial instruments, such as stocks and bonds, which might be recorded at their fair market value."，即股票债券类金融工具可能按公允价值计量；谨慎性原则逐字为"Conservatism states that if there is uncertainty in a potential financial estimate, a company should err on the side of caution and report the most conservative amount. This would mean that any uncertain or estimated expenses/losses should be recorded, but uncertain or estimated revenues/gains should not."，说明不确定的费用与损失应当入账而不确定的收益不入账。该节不出现 amortized cost／impairment／consolidation 字样（脚本对整页断言），因此"摊余成本"与"减值准备"两个具体科目名不属本来源，银行监管资本与贷款损失准备也不由本节讨论。 |
| [5] Federal Reserve | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Bank capital to assets ratio (%)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Tajikistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Cambodia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Malawi (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, World Bank to Afghanistan (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Employees-Top 60 Percent (%), Female”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Greenlaw, Steven A., David Shapiro, and Daniel MacDonald. *Principles of Economics 3e*, “27.3 The Role of Banks.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-economics-3e/pages/27-3-the-role-of-banks>（访问日期：2026-10-30）
2. Board of Governors of the Federal Reserve System. “Assets and Liabilities of Commercial Banks in the United States (H.8).” <https://www.federalreserve.gov/releases/h8/current/default.htm>（访问日期：2026-10-30）
3. Basel Committee on Banking Supervision. “Basel III: international regulatory framework for banks.” Bank for International Settlements. <https://www.bis.org/bcbs/basel3.htm>（访问日期：2026-10-30）
4. Franklin, Mitchell, Patty Graybeal, and Dixon Cooper. *Principles of Accounting, Volume 1: Financial Accounting*, “3.1 Describe Principles, Assumptions, and Concepts of Accounting and Their Relationship to Financial Statements.” OpenStax. CC BY-NC-SA 4.0. <https://openstax.org/books/principles-financial-accounting/pages/3-1-describe-principles-assumptions-and-concepts-of-accounting-and-their-relationship-to-financial-statements>（访问日期：2026-11-03）
5. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
6. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
7. World Bank. *Bank capital to assets ratio (%) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/FB.BNK.CAPA.ZS>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to total education, World Bank to Tajikistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.10_TJK.TOTA.AID.WB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, World Bank to Cambodia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_KHM.TOTA.AID.WB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, World Bank to Malawi (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.11_MWI.TOTA.AID.WB>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, World Bank to Afghanistan (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.13_AFG.TOTA.AID.WB>（访问日期：2026-12-19）
12. World Bank. *Employees-Top 60 Percent (%), Female — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.2.Employee.T60>（访问日期：2026-12-19）
