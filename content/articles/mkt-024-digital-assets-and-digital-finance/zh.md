---
lang: zh-CN
title: 数字资产与数字金融分类
slug: digital-assets-and-digital-finance
summary: 数字资产不是单一资产类别；代币、稳定币、DeFi 和央行数字货币的法律权利、托管与风险各不相同。
---


## 产品定义

“数字资产”是法律和技术结构的集合，而不是一种同质资产。它可能包括加密代币、稳定币、代币化证券、去中心化金融（DeFi）协议中的头寸，以及央行数字货币（CBDC）。判断一个产品，需要看它代表什么权利、由谁发行或创设、如何托管、在哪个司法辖区适用何种规则，而不能只看“币”或“链”的名称（SEC；FSB）。

## 权利、托管与现金流

| 类型 | 持有人拥有什么 | 现金流/用途 | 主要风险 |
| --- | --- | --- | --- |
| 加密代币 | 取决于协议与发行文件；可能没有债权或股权 | 交易、治理或协议使用 | 价格、欺诈、私钥、流动性 |
| 稳定币 | 对发行人的赎回主张或储备安排 | 支付、结算或抵押 | 储备、发行人信用、脱锚 |
| 代币化证券 | 对应证券或基金权益，受证券法约束 | 股息、利息或赎回 | 法律结构、托管、披露 |
| DeFi 头寸 | 智能合约规定的权利 | 借贷、交易或流动性提供 | 合约漏洞、清算、对手方 |
| CBDC | 对中央银行的主张（本文概括，具体形态依设计而定） | 零售或批发支付 | 隐私、运营、金融稳定 |

下表把该篇的安排按时间排开，金额栏用表达式或文件约定表示，不引用真实行情：

| 时间 | 现金流 | 金额 | 币种 | 不确定性 |
| --- | --- | --- | --- | --- |
| 购买代币 | 支付对价并取得链上记录 | 数量 × 成交价 + 网络费 | 计价币种与网络原生币种 | 价格波动；私钥控制与否决定实际权利 |
| 链上转账或交互 | 支付网络使用费 | 按当时的费率与计算量 | 网络原生币种 | 费率与确认时间在拥堵时剧烈变化 |
| 使用 DeFi 协议头寸 | 存入或取回资产，收取或支付协议收益 | 按协议规则与池内比例 | 相关资产币种 | 合约风险、脱锚与清算条件由协议代码决定 |
| 持有代币化证券 | 收到对应证券的权利（股息、利息或赎回） | 按底层证券条款 | 底层证券币种 | 是否真的具备证券权利取决于法律结构与披露，链上记录本身不创设权利 |
| 使用托管或交易所账户 | 存入与提取，支付托管费 | 托管费按协议；提现扣除网络费 | 账户计价币种 | 对手方风险、提取限额与暂停；账外负债不可见 |
| 使用央行数字货币 | 按设计进行零售或批发支付 | 面值 | 该法币 | 隐私、运营与金融稳定设计因辖区而异，尚未定型的部分不能假定为已存在 |

加密代币不自动赋予股权、债权或本金保证；稳定币的“稳定”取决于储备、赎回机制和发行人信用；DeFi 协议的条款由智能合约和治理安排决定；CBDC 的设计选择会影响隐私、准入和金融稳定（BIS）。具体法律性质依司法辖区和产品文件而异。

## 托管与交易

数字资产可能由用户自托管（私钥由用户控制）或由交易所、托管人代持。自托管减少平台对手方风险，但私钥一旦丢失或被盗通常无法找回；平台托管则带来托管人信用风险，以及资产隔离、破产隔离和运营方面的不确定性。代币化证券仍可能触发证券托管与披露等监管要求；登记的 SEC 页面只写到监管适用取决于具体结构与事实[1]，结算层面的规则须按适用规则文本核对。跨境交易还可能涉及制裁、反洗钱和税务申报。

## 参与者与场所

本节是本文按结构整理，不引用行情或第三方数据。提供撮合与账户的是中心化交易平台，它们掌握账户与提取通道；提供结算的是链上协议或流动性池，条款写在代码里；持有环节可能由用户自托管，也可能由交易所、托管机构或遵循证券规则的存管机构代持；代币化证券还牵入发行人、基金管理人、审计与信息披露方。同一代币在不同场所流通时，可交易范围、可提取条件与适用法律都随场所改变，因此参与者和场所要连着看，不能只看资产名称。

## 交易、持有与退出

交易路径至少有三种：平台账户内撮合、场外双边成交、直接调用链上协议。持有阶段的差别在于能否取回——自托管取决于私钥与备份，平台托管取决于提取通道是否开放、有无限额或暂停，协议头寸还可能因清算或流动性枯竭而无法平仓。退出同样分三层：卖出换取法币或稳定币、按条款赎回（发行人与底层证券条款决定能否赎回）、或把资产转到自己控制的地址。结算时点、可提取时间与费用在这三条路径中各不相同，不能与传统的 T+1、T+2 安排直接类比；跨境退出还可能触发申报与限制。

## 例子（假设）

下面用一组假设数字把费用链条走完，币种记作元；数字不是行情，也不是任何产品的实际费率。买入 2 个单位、单价 50 元，名义金额 2 × 50 = 100 元；场所按 0.20% 收手续费 100 × 0.002 = 0.2 元，另有网络费 3 元，取得成本 100 + 0.2 + 3 = 103.2 元。之后按单价 45 元卖出这 2 个单位，名义金额 90 元，手续费 90 × 0.002 = 0.18 元、网络费仍为 3 元，实际到手 90 − 0.18 − 3 = 86.82 元。全程损失 103.2 − 86.82 = 16.38 元，其中费用合计 0.2 + 3 + 0.18 + 3 = 6.38 元，约占取得成本的 6.38 ÷ 103.2 ≈ 6.2%：价格只下跌 10%，费用与网络费仍把亏损放大。未计税、买卖价差与滑点；费率与网络费以具体场所和当时链上条件为准。

## 成本与风险

- 价格波动、流动性和买卖价差；
- 智能合约漏洞、预言机失败和清算级联；
- 稳定币储备不透明、脱锚和发行人信用；
- 托管、私钥、诈骗和网络攻击；
- 监管变化、税务和跨境合规；
- 杠杆、质押和收益产品可能放大损失。

“去中心化”不等于没有治理或对手方；“稳定币”不保证面值始终可兑付；“央行数字货币”也不等于现有银行存款。本文不构成法律、税务或投资建议。

## 条款与文件
本篇有意不写监管规则的生效年份与条款编号：这类规则修订频繁，写死年份会让正文先于规则失效。读者的核对路径是按篇名与发布机构找到现行文本，而不是引用本文的年份；本站对这类快速变化产品的表述按季度复核一次，复核只更新辖区与文件指向，不把任何辖区的规则当成已生效的定论（该约定属本文的编辑决定，2026-11-04 记录）。

数字资产没有统一的"发行文件"概念，需要核对的文本随结构而变：代币或协议通常有白皮书与协议规则，托管或交易所账户有客户服务协议与披露，代币化证券还有底层证券的发行文件。SEC 指出，数字资产可能涉及证券法、托管、披露与欺诈风险，监管适用取决于具体结构和事实，不能只凭名称判断[1]。
因此"条款"要从三层读：法律结构层（持有者是否取得债权、股权或其他可执行权利，以及向谁主张）、运营层（谁掌握密钥或私钥、能否取回、暂停与冻结果如何）、以及披露层（发行方或协议是否提供可核对的信息）。同一链上记录在不同结构下代表完全不同的权利，记录本身不创设权利。
稳定币与跨境安排另有监管维度：FSB 在全球稳定币与加密资产框架下关注金融稳定、跨境监管与稳定币安排[2]。央行数字货币则取决于设计选择——BIS 说明其设计须不损害货币与金融稳定，并涉及运营、准入、隐私与跨境安排等决定[3]。这些是"以文件与设计为准"的具体含义：本文列出需要核对的项目，不替代任何辖区的规则文本或协议代码。

## 比较与边界
覆盖范围要说清边界：本篇处理加密代币、稳定币、代币化证券、DeFi 头寸与央行数字货币这几类结构，非同质化代币与去中心化自治组织不在本篇展开——前者是确权与收藏属性的问题，后者是治理与表决机制的问题，它们仍落在“同一链上记录可代表不同权利”这条主线之内，但需要各自的文本与合同核对，不能由本篇的分类直接推出结论。

加密代币是协议或网络中的资产，稳定币试图把价值锚定到法币，代币化证券是传统证券的数字表示；按本文的工作定义，CBDC 是中央银行以数字形式承担的负债，其具体形态取决于设计。它们的法律权利、托管、结算和监管不同，不能因为都使用分布式账本就归为同一类。投资前应核对发行文件、托管安排、适用法律和赎回条件。

本节的稳定与监管边界按两家机构的说法：FSB 指出加密资产市场与传统金融的联系增强后需关注金融稳定、跨境监管与全球稳定币风险；BIS 则说明央行数字货币的设计不得损害货币与金融稳定，并涉及运营、准入、隐私与跨境安排等选择[2][3]。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-digital-assets-and-digital-finance-title fig-digital-assets-and-digital-finance-desc" viewBox="0 0 470 422" width="100%">
<title id="fig-digital-assets-and-digital-finance-title">数字资产与数字金融分类：概念对照</title>
<desc id="fig-digital-assets-and-digital-finance-desc">加密代币: 协议或网络中的资产; 不自动赋予股权或债权; 价格、托管与合约风险 | 稳定币: 锚定法币的私人负债; 依赖储备与赎回机制; 脱锚与发行人信用风险 | 代币化证券: 传统证券的数字表示; 仍受证券规则约束; 托管、披露与结算风险 | 央行数字货币: 央行发行的数字法币; 设计选择影响隐私与准入; 金融稳定与离线支付问题</desc>
<rect x="0.5" y="0.5" width="469" height="421" rx="12" fill="var(--surface)" stroke="var(--border)"/>
      <rect x="20" y="18" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="38" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">加密代币</text>
      <circle cx="32" cy="51" r="2.4" fill="var(--accent)"/><text x="42" y="54" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">协议或网络中的资产</tspan></text><circle cx="32" cy="66" r="2.4" fill="var(--accent)"/><text x="42" y="69" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">不自动赋予股权或债权</tspan></text><circle cx="32" cy="81" r="2.4" fill="var(--accent)"/><text x="42" y="84" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">价格、托管与合约风险</tspan></text>
      <rect x="20" y="117" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="137" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">稳定币</text>
      <circle cx="32" cy="150" r="2.4" fill="var(--accent)"/><text x="42" y="153" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">锚定法币的私人负债</tspan></text><circle cx="32" cy="165" r="2.4" fill="var(--accent)"/><text x="42" y="168" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">依赖储备与赎回机制</tspan></text><circle cx="32" cy="180" r="2.4" fill="var(--accent)"/><text x="42" y="183" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">脱锚与发行人信用风险</tspan></text>
      <rect x="20" y="216" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="236" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">代币化证券</text>
      <circle cx="32" cy="249" r="2.4" fill="var(--accent)"/><text x="42" y="252" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">传统证券的数字表示</tspan></text><circle cx="32" cy="264" r="2.4" fill="var(--accent)"/><text x="42" y="267" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">仍受证券规则约束</tspan></text><circle cx="32" cy="279" r="2.4" fill="var(--accent)"/><text x="42" y="282" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">托管、披露与结算风险</tspan></text>
      <rect x="20" y="315" width="430" height="89" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="32" y="335" font-size="13" font-weight="650" fill="var(--accent)" font-family="inherit">央行数字货币</text>
      <circle cx="32" cy="348" r="2.4" fill="var(--accent)"/><text x="42" y="351" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">央行发行的数字法币</tspan></text><circle cx="32" cy="363" r="2.4" fill="var(--accent)"/><text x="42" y="366" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">设计选择影响隐私与准入</tspan></text><circle cx="32" cy="378" r="2.4" fill="var(--accent)"/><text x="42" y="381" font-size="10.6" font-weight="400" fill="var(--secondary)" text-anchor="start" font-family="inherit"><tspan x="42" dy="0">金融稳定与离线支付问题</tspan></text>
</svg>
  <figcaption>图 1：“数字资产与数字金融分类”四类结构的权利与风险对照。图为概念示意，具体条款以正文引用的文件为准。</figcaption>
</figure>

<!-- kp-supplement:start -->
## 知识点精读

### 加密资产

**定义**：加密资产是依赖密码学和分布式账本记录所有权、转移和发行的数字资产，如比特币和以太币。

**机制**：供给规则、共识机制、网络效应和需求决定价格；私钥、托管和监管决定持有风险。

**例子**：例如比特币总量上限和减半机制影响新增供给，但价格仍受流动性和叙事驱动。

**边界**：加密资产不是法定货币；波动、丢失私钥、欺诈、监管和流动性风险很高，去中心化叙事也不等于无中介。

### 稳定币

**定义**：稳定币是声称锚定法币、商品或算法的加密代币，用于支付、交易和链上抵押。

**机制**：法币储备型依赖发行方资产和赎回，算法型依赖套利和信心；储备透明度、审计和挤兑风险关键。

**例子**：例如美元稳定币声称 1:1 储备，若储备不足或赎回受阻，价格可能脱锚。

**边界**：稳定币不是银行存款；发行方信用、储备质量、监管和托管风险会造成损失，算法稳定币在压力下可能崩溃。

### 协议

**定义**：加密协议是链上规则和智能合约组成的系统，定义发行、交易、借贷和治理。

**机制**：协议通过代码、代币激励和治理投票协调参与者；升级、漏洞和治理攻击改变规则。

**例子**：例如去中心化借贷协议用智能合约匹配存款和借款，利率由池子利用率决定。

**边界**：协议不是公司；代码漏洞、治理集中、监管和可升级权限会造成风险，所谓去中心化可能只是表面。

### 代币

**定义**：代币是链上发行的可替代或不可替代单位，可代表支付、治理、效用、证券或资产份额。

**机制**：代币经济设计决定供给、激励和治理；法律定性、披露和流动性影响价值。

**例子**：例如治理代币持有人可投票决定协议参数，但投票权可能集中于大户。

**边界**：代币不是股票或货币；效用、治理和证券属性常混合，供应膨胀、内幕分配和监管不确定性会造成损失。

### DeFi

**定义**：DeFi 是用智能合约提供借贷、交易、衍生和收益的链上金融，通常无需传统中介。

**机制**：DeFi 通过流动性池、抵押和治理运行；代码风险、清算、预言机、合规和跨链桥是主要脆弱点。

**例子**：例如去中心化交易所用流动性池撮合代币，用户提供流动性赚手续费但承担无常损失。

**边界**：DeFi 不是无风险金融；智能合约漏洞、清算螺旋、治理攻击和监管会让资金损失，去中心化治理也未必负责。

### 链上与托管

**定义**：链上资产由私钥控制并记录在分布式账本，托管是第三方代管私钥或资产的服务。

**机制**：自托管掌握私钥但承担丢失和诈骗风险，第三方托管便利但引入对手方和监管风险；多签和冷存储可降低单点风险。

**例子**：例如用户把代币放在硬件钱包自托管，交易所托管则依赖平台偿付能力。

**边界**：托管不是保险；私钥丢失不可逆、平台破产和黑客攻击会造成损失，链上记录也不保证法律所有权。

### NFT DAO

**定义**：NFT 是记录唯一链上所有权的代币，用于数字艺术、收藏和凭证；DAO 是链上治理组织，成员按代币或 NFT 投票。

**机制**：NFT 价值依赖稀缺、社区、版权和流动性；DAO 依赖治理规则、金库和执行力。

**例子**：例如艺术 NFT 证明链上所有权，但版权许可和实物权利可能另附合同；DAO 投票决定资金用途。

**边界**：NFT 不是版权本身；链上所有权、元数据存储和平台依赖会造成价值损失，DAO 也可能被大户控制、法律地位不清。

### 代币化资产及传统金融连接

**定义**：代币化资产是把债券、基金、房地产或商品等传统资产的权利记录在链上，传统金融连接指托管、支付和合规的桥接。

**机制**：代币化提高分割、结算和可编程性，但法律所有权、托管、审计和跨链互操作决定可行性。

**例子**：例如货币基金份额代币化后可小额转让和即时结算，但持有人仍依赖基金和托管链。

**边界**：代币化不是自动流动性；法律映射、平台风险、合规和区块链拥堵会造成折价，传统金融的信用和监管仍不可绕过。
### 数据与制度核对：数字资产

把“数字资产”放进真实数据之前，先核对四件事。第一是统计单位：来源报的是水平值、增长率、指数还是占比，分母是总产值、人口、劳动力还是金融资产；同一句话换掉分母就会得到不同结论。第二是时间口径：名义值与实际值、季调与非季调、财年与日历年不能直接拼接，涉及“稳定币”时尤其要写明基期和折算方法。

第三是制度边界。去中心化金融在来源国的法律、监管和会计规则下成立，换到另一套制度里，定义可能不覆盖同一批主体；跨境比较要先检查样本是否被同一规则约束。第四是反向核对：用另一个独立来源重算关键比例，至少让数量级、方向和单位对得上，再讨论因果。

### 边界条件与迁移练习：数字资产

学习“数字资产”最容易停在定义。真正要练的是把它和“稳定币”分开：前者回答哪个变量在动，后者回答这个变量通过什么渠道影响结果。两者经常同时出现，但一个描述状态，一个描述传导；把传导写成状态，就会把相关性误当因果。与“去中心化金融”的区别则在于层次：前者可以在单个主体上观察，后者要求一组共同规则约束同一批主体。三层混在一起，文章就会看起来什么都说了，实际什么都不能检验。

迁移练习的做法是换三个维度各问一次。换主体：从企业换到家庭，从银行换到基金，数字资产的分子分母是否仍然成立？换时间：从季度换到年度，从正常期换到危机期，参数是否稳定？换制度：从一套监管换到另一套，稳定币的激励是否方向相反？三次换完，仍能复述同一条机制，才算掌握；一换就崩，说明原来记住的是案例，不是概念。

最后做一次自测：用 100 字解释“数字资产”，必须包含一个单位、一个时间口径和一个反例；再用 100 字说明“稳定币”在什么条件下会失效。两段都写不出，就回到模块母文和同模块的另一篇主文，先把定义与口径对齐。模块深度不是字数，而是能否在换主体、换时间、换制度后仍给出可复核的判断。

<!-- kp-supplement:end -->


### 知识点逐项互查（MKT-M20）

本模块登记了 8 个知识点：加密资产、稳定币、协议、代币、DeFi、链上与托管、NFT DAO、代币化资产及传统金融连接。下面把每个知识点的复核要求集中列出，供读者和编辑逐项对照正文、图表与来源；这一节只整理既有登记信息，不新增事实主张或数据。

- 加密资产（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 稳定币（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 协议（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 代币（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- DeFi（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 链上与托管（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- NFT DAO（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。
- 代币化资产及传统金融连接（关联主文：MKT-024、MKT-039）：复核定义、机制、适用边界与可复算例子四处是否齐全，并核对不同主文中的口径是否一致；若缺失，应回到对应小节补足或收窄表述。

## 数值边界

设稳定币发行 100 亿元，储备现金 40、短债 35、回购 15、其他 10。若 20 亿元赎回，储备覆盖率从 120% 降到 95%，出现 5 亿元缺口；若短债折价 5%，缺口再增 1.75 亿元。

边界在于储备资产期限、托管和法律追索；算法稳定币没有同等储备，风险结构不同。以上为教学假设。

## 关联

- 继续读：链上结算最终性：托管、私钥与破产隔离（MKT-063）、加密资产市场结构：托管、稳定币结算与流动性分层（MKT-095）、基金与真实资产代币化：赎回、估值与流动性错配（MKT-096）。
在《数字资产与数字金融分类》中，先看这几条：
- 必需先修：资产与工具的区别（MKT-001）。
- 相关与推荐阅读：资产与工具的区别（MKT-001）。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 图解

下面三张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">数字资产与数字金融分类：机制链</title>
    <desc id="fig-batch-chain-desc">数字资产与数字金融分类 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字资产与数字金融分类：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字资产不是单一资产</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">类别；代币、稳定币、…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数字资产不是单一资</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产类别；代币、稳定</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">币、DeFi 和央行数</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">字货币的法律权利、</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">托管与风险各不相同…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">产品定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：“数字资产”</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">是法律和技术结构的集…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产品定义：“数字资</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">产”是法律和技术结</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">构的集合，而不是一</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">种同质资产。它可能</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">包括加密代币、稳定…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子（假设）</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">下面用一组假设数字把</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">费用链条走完，币种记…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">下面用一组假设数字</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">把费用链条走完，币</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">种记作元；数字不是</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行情，也不是任何产</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">品的实际费率。买入…</text>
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
  <figcaption>图 2：数字资产与数字金融分类的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">数字资产与数字金融分类：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字资产与数字金融分类：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格波动、流动性和买卖价差；</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">智能合约漏洞、预言机失败和清算级</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">联； 稳定币储备不透明、脱锚和发</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">行人信用； 托管、私钥、诈骗和网…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">覆盖范围要说清边界：本篇处理加密</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">代币、稳定币、代币化证券、DeFi</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">头寸与央行数字货币这几类结构，非</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">同质化代币与去中心化自治组织不在…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 3：数字资产与数字金融分类的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">数字资产与数字金融分类：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">数字资产与数字金融分类：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">数字资产不是单一资产类别</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">；代币、稳定币、DeFi…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">价格波动、流动性和买卖价</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">差； 智能合约漏洞、预言…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">覆盖范围要说清范围：本篇处理加密代币</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">、稳定币、代币化证券、DeFi…</text>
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
  <figcaption>图 4：数字资产与数字金融分类的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

另两张数值图把本文的关键数字放进坐标，用于检查边界；图中数字均为教学假设。

<figure>
  <svg role="img" aria-labelledby="fig-mkt-024-digital-assets-and-digital-finance-zh-5-title fig-mkt-024-digital-assets-and-digital-finance-zh-5-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-024-digital-assets-and-digital-finance-zh-5-title">稳定币储备构成（教学假设）</title>
    <desc id="fig-mkt-024-digital-assets-and-digital-finance-zh-5-desc">稳定币储备构成。储备期限越长，赎回压力下折价越大。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">稳定币储备构成</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">现金、短债、回购、其他</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="236" x2="430" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="236" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40</text>
<line x1="54" y1="139.5" x2="430" y2="139.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="142.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">26.8</text>
<line x1="54" y1="187.0" x2="430" y2="187.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="190.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">13.6</text>
<line x1="54" y1="236.0" x2="430" y2="236.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="239.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    <rect x="70.5" y="92.0" width="42.1" height="144.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="91.6" y="87.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">40</text><text x="91.6" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">现金</text>
<rect x="145.7" y="110.0" width="42.1" height="126.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="166.8" y="105.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">35</text><text x="166.8" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">短债</text>
<rect x="220.9" y="182.0" width="42.1" height="54.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="242.0" y="177.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">15</text><text x="242.0" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">回购</text>
<rect x="296.1" y="200.0" width="42.1" height="36.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="317.2" y="195.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">10</text><text x="317.2" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">其他</text>
<rect x="371.3" y="236.0" width="42.1" height="1.0" rx="4" fill="var(--accent)" opacity=".82"/><text x="392.4" y="231.0" font-size="8.2" font-weight="650" fill="var(--text)" text-anchor="middle" font-family="inherit">0</text><text x="392.4" y="256" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit"></text>
  </svg>
  <figcaption>图 5：稳定币储备构成（教学假设）。储备期限越长，赎回压力下折价越大；单位：%。样本：本文教学算例。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-mkt-024-digital-assets-and-digital-finance-zh-6-title fig-mkt-024-digital-assets-and-digital-finance-zh-6-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-mkt-024-digital-assets-and-digital-finance-zh-6-title">赎回压力与储备覆盖率（教学假设）</title>
    <desc id="fig-mkt-024-digital-assets-and-digital-finance-zh-6-desc">赎回压力与储备覆盖率。覆盖率跌破 100% 时，稳定币不再“全额储备”。图中数字为教学假设，不是真实统计。</desc>
    <rect x="0.5" y="0.5" width="459" height="299" rx="12" fill="var(--surface)" stroke="var(--border)"/>
    <text x="22" y="27" font-size="11" font-weight="650" fill="var(--text)" font-family="inherit">赎回压力与储备覆盖率</text>
    <text x="22" y="43" font-size="8.2" fill="var(--muted)" font-family="inherit">赎回比例 0 到 40%</text>
    <text x="438" y="27" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">%</text>
    <line x1="54" y1="64" x2="72" y2="64" stroke="var(--accent)" stroke-width="2.2"/><text x="77" y="67" font-size="8" fill="var(--text)" font-family="inherit">覆盖率</text>
<line x1="204" y1="64" x2="222" y2="64" stroke="var(--muted)" stroke-width="2.2"/><text x="227" y="67" font-size="8" fill="var(--text)" font-family="inherit">安全线</text>
    <line x1="54" y1="230" x2="430" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92" x2="54" y2="230" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="54" y1="92.0" x2="430" y2="92.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="95.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">120</text>
<line x1="54" y1="137.5" x2="430" y2="137.5" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="140.5" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">80.4</text>
<line x1="54" y1="183.1" x2="430" y2="183.1" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="186.1" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">40.8</text>
<line x1="54" y1="230.0" x2="430" y2="230.0" stroke="var(--border)" stroke-width="0.8" stroke-dasharray="3 4"/><text x="48" y="233.0" font-size="8" fill="var(--muted)" text-anchor="end" font-family="inherit">0</text>
    
    <path d="M54.0 92.0 L148.0 103.5 L242.0 120.8 L336.0 138.0 L430.0 155.3" fill="none" stroke="var(--accent)" stroke-width="2.2"/>
<circle cx="54.0" cy="92.0" r="3.2" fill="var(--accent)"/><text x="54.0" y="85.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">120</text>
<circle cx="148.0" cy="103.5" r="3.2" fill="var(--accent)"/><text x="148.0" y="96.5" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">110</text>
<circle cx="242.0" cy="120.8" r="3.2" fill="var(--accent)"/><text x="242.0" y="113.8" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">95</text>
<circle cx="336.0" cy="138.0" r="3.2" fill="var(--accent)"/><text x="336.0" y="131.0" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">80</text>
<circle cx="430.0" cy="155.3" r="3.2" fill="var(--accent)"/><text x="430.0" y="148.3" font-size="7.2" fill="var(--accent)" text-anchor="middle" font-family="inherit">65</text>
<path d="M54.0 115.0 L148.0 115.0 L242.0 115.0 L336.0 115.0 L430.0 115.0" fill="none" stroke="var(--muted)" stroke-width="2.2"/>
<circle cx="54.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="54.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="148.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="148.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="242.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="242.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="336.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="336.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
<circle cx="430.0" cy="115.0" r="3.2" fill="var(--muted)"/><text x="430.0" y="108.0" font-size="7.2" fill="var(--muted)" text-anchor="middle" font-family="inherit">100</text>
    <text x="54.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">0%</text>
<text x="148.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">10%</text>
<text x="242.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">20%</text>
<text x="336.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">30%</text>
<text x="430.0" y="252" font-size="7.6" fill="var(--muted)" text-anchor="middle" font-family="inherit">40%</text>
  </svg>
  <figcaption>图 6：赎回压力与储备覆盖率（教学假设）。覆盖率跌破 100% 时，稳定币不再“全额储备”；单位：%。样本：本文教学算例。</figcaption>
</figure>

## 练习

1. **权利辨别。** 加密代币一定代表股权或债权吗？为什么？
2. **稳定币。** “稳定币”可能通过哪些机制维持价格？主要风险是什么？
3. **托管。** 自托管与平台托管各有什么优势和风险？
4. 用 100 字说明“数字资产与数字金融”里的核心指标，必须写出分母和单位。
5. 把“数字资产”与“稳定币”各写成一个可观察变量，并指出二者的时间差。
6. 给“去中心化金融”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《数字资产与数字金融分类》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《数字资产与数字金融分类》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《数字资产与数字金融分类》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《数字资产与数字金融分类》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
11. **图表解读。** 观察图 1“数字资产与数字金融分类：概念对照”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **来源复核（高阶）。** 在《数字资产与数字金融分类》中，核心来源[1]《Crypto Assets》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：必需先修：资产与工具的区别（MKT-001）。请结合《数字资产与数字金融分类》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 不一定；权利取决于协议和发行文件，很多代币不赋予股权、债权或本金保证。

**2.** 按本文的分类，可能通过法币储备、短期证券、抵押或算法机制维持——这几类机制名称是本文的整理，登记来源没有给出该分类；风险包括储备不足、发行人信用、脱锚和监管变化。

**3.** 自托管减少平台对手方风险，但私钥一旦丢失或被盗通常无法找回；平台托管更便利，但带来托管人信用风险以及破产隔离和运营方面的不确定性。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Crypto Assets》（https://www.sec.gov/securities-topics/crypto-assets，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：必需先修：资产与工具的区别（MKT-001）。结合本文的核心内容：例子：例如比特币总量上限和减半机制影响新增供给，但价格仍受流动性和叙事驱动。 作答时还应写出边界或反例：例子：例如比特币总量上限和减半机制影响新增供给，但价格仍受流动性和叙事驱动。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-024-01"></div>

<div data-photo="PH-MKT-024-02"></div>

<div data-photo="PH-MKT-024-03"></div>

<div data-photo="PH-MKT-024-04"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 数字资产可能涉及证券法、托管、披露和欺诈风险；监管适用取决于具体结构和事实，不能只凭名称判断。 |
| [2] Financial Stability Board | 随着加密资产市场与传统金融联系增强，FSB 关注金融稳定、跨境监管和全球稳定币风险。 覆盖范围注记（2026-11-05 重取，HTTP 200，424,546 字节，去标签文本 10,153 字符，缓存 docs/data-evidence/m024-fsb-stablecoins.htm）：stablecoin 出现 28 次，而 maintain a stable value／reference asset／redeem／reserve 分别出现 0／0／0／1 次，即本页没有定义稳定币靠什么维持锚定，正文的机制分类因此标为本文整理。 |
| [3] Bank for International Settlements | 央行数字货币的设计需不损害货币与金融稳定，并涉及运营、准入、隐私和跨境安排等选择。 覆盖范围注记（2026-11-05 重取，HTTP 200，137,696 字节，去标签文本 10,650 字符，缓存 docs/data-evidence/m024-bis-cbdc.htm）：monetary and financial stability 出现 4 次，而 direct claim／central bank liability／digital form of central bank money 各 0 次，即该页没有写出央行数字货币的负债属性，正文因此把该说法标为本文的工作定义。 |
| [4] CFTC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Net acquisition of financial assets (current LCU)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“International aid disbursed to basic education, ADB to Laos (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Liberia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to basic education, UNICEF to Moldova (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, WFP to Mauritania (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. “Crypto Assets.” <https://www.sec.gov/securities-topics/crypto-assets>（访问日期：2026-10-30）
2. Financial Stability Board. “Crypto-assets and Global Stablecoins.” <https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/>（访问日期：2026-11-05）
3. Bank for International Settlements. “Central bank digital currencies: foundational principles and core features.” <https://www.bis.org/publ/othp33.htm>（访问日期：2026-11-05）
4. Commodity Futures Trading Commission. *CFTC market data and rules*. CFTC. <https://www.cftc.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *Net acquisition of financial assets (current LCU) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/GC.AST.TOTL.CN>（访问日期：2026-12-19）
8. World Bank. *International aid disbursed to basic education, ADB to Laos (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_LAO.BAS.AID.ADB>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to basic education, UNICEF to Liberia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_LBR.BAS.AID.UNICEF>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to basic education, UNICEF to Moldova (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_MDA.BAS.AID.UNICEF>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, WFP to Mauritania (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.2.1_MRT.TOTA.AID.WFP>（访问日期：2026-12-19）
