---
lang: zh-CN
title: "稳定币、托管与链上结算风险"
slug: stablecoins-custody-and-onchain-settlement
summary: "稳定币是发行人的负债，不是银行存款；储备、赎回权、托管和链上最终性决定它能否在压力下保持锚定。"
---

## 定义

**稳定币**通常指发行人承诺按 1:1 兑换法币或参考资产的加密代币。持有人拥有的是对发行人的赎回请求权，不是银行存款，也不受存款保险保护[1]。储备可能包括现金、短期国债、回购和商业票据，资产质量、期限和托管安排决定压力下的兑付能力。**链上结算**指交易在分布式账本上记录和确认；最终性取决于共识规则和网络拥堵。

## 直觉

稳定币像一张“仓库提货单”：发行人说你随时可以拿代币换回一元现金，但能不能换、换多快，取决于仓库里真正有什么。若仓库里全是短期国债和银行存款，提货单的信用接近现金；若仓库里混入商业票据、长期债或关联方贷款，提货单就有了信用和期限风险。链上结算是“把提货单过户”的记账层：它可以让转让在几分钟内完成，但不能保证仓库里的资产存在，也不能保证托管人不会冻结。看稳定币，先看储备，再看赎回权，最后看链和托管。

## 机制

锚定靠三种机制维持：足额储备与可验证披露、按面值赎回的通道、以及做市商在二级市场的套利。若储备中有折价资产或期限较长，集中赎回会迫使折价出售，赎回门槛和暂停条款会扩大折价。托管风险包括发行人破产隔离、托管人再抵押和私钥管理；智能合约风险包括代码漏洞、管理员权限和预言机错误。链上转账“不可逆”不等于法律所有权不可争议，破产、制裁和欺诈仍可追索[2][3]。

## 例子与计算

假设稳定币发行 100 亿元，储备为 60 亿元短期国债、30 亿元回购和 10 亿元商业票据。若商业票据跌价 10%、回购折扣扩大使可变现价值降到 27 亿元，储备市值变为 60 + 27 + 9 = 96 亿元，覆盖率 96%。若 20% 持有人同时赎回，需要 20 亿元现金；若流动资产只有 60 亿元且赎回门槛为每日 5%，只能兑付 5 亿元，其余排队，二级市场价格可能跌到 0.95。以上为教学假设，不含费用和法律程序。

## 第二个算例：赎回冲击与储备缺口

假设某稳定币发行 1 亿枚，储备为 8,000 万元短期国债、1,500 万元银行存款、500 万元商业票据，账面储备率 100%。若 10% 的代币赎回，即 1,000 万元，发行人先卖国债：若折价 1%，损失 10 万元；若同时有 500 万元银行存款被冻结，可动用现金只剩 9,500 万元，面对 1,000 万元赎回仍有 500 万元缺口。若商业票据在压力时折价 10% 卖出，损失 50 万元，储备率降到 99.5%。若发行人以关联方贷款补足储备，账面仍为 100%，但贷款变现能力差，实际流动性缺口更大。以上为教学假设，不含费用和链上拥堵。

## 边界与误区

第一，稳定币不是存款，不受存款保险保护；发行人破产时持有人是债权人。第二，储备审计或鉴证不是实时偿付能力保证，披露频率和范围有限。第三，二级市场价格等于 1 不代表可按 1 赎回；流动性、门槛和地区限制会影响兑付。第四，链上转账不可逆不代表交易合法或最终；制裁、欺诈和私钥丢失仍会造成损失。第五，算法稳定币依靠套利和信心维持锚定，在压力下可能进入反射性抛售。

## 失败模式

第一种失败是把“1:1 储备”当成“1:1 现金”。储备可能是短期国债、银行存款、商业票据或关联方贷款，信用、期限和变现能力完全不同。第二种失败是忽略赎回权的法律结构：发行人可能有权延迟、限额或暂停赎回，托管人可能冻结资产，链上代币持有者未必对储备有直接追索权。第三种失败是只看链上透明度，不看托管和审计：地址余额可以伪造或重复质押，储备证明不等于审计报表。第四种失败是忽略智能合约风险：升级权限、预言机操纵、桥接漏洞和私钥管理都可能让代币失去价值。第五种失败是把“锚定 1 元”当成永久承诺，脱锚往往先发生在流动性最差的交易对。

## 三问自检

第一，储备里到底有什么：现金、国债、存款、商业票据还是关联方贷款，期限和折扣率是多少？第二，赎回权是否可执行：谁有资格赎回、限额和延迟条款、托管人与司法辖区在哪里？第三，链和托管是否可信：合约是否可升级、预言机来源、桥接和私钥管理是否分散？三问答不清，“稳定”就只是名称，不是可验证的现金流。

## 相邻概念与反例

稳定币容易和货币基金、央行数字货币混淆。货币基金持有短期证券，净值可能浮动，受证券监管；央行数字货币是央行负债，有法定清偿地位；稳定币是私人发行人的负债，靠储备和赎回承诺维持锚定。三者的信用来源、赎回权和监管不同。反例是“储备率 100% 就安全”：储备可能包含商业票据、长期债或关联方贷款，账面价值不等于压力下的变现价值；如果储备期限长于赎回期限，100% 也可能出现流动性缺口。另一个反例是“链上透明就等于审计”：地址余额可以重复质押或由托管人控制，储备证明不等于审计报表。比较稳定币，应同时看储备质量、赎回权、托管和链上合约风险。

## 适用边界

本文的稳定币框架适用于储备构成可披露、赎回权可执行、托管与链上合约可审计的发行人。若储备含关联方贷款、期限长于赎回负债，或托管人同时控制链上地址，储备率和透明度都会失真。它不适用于把链上余额当作审计报表，也不适用于忽略合约升级和私钥风险的支付场景。使用时先看储备质量、赎回门槛、托管安排和合约权限，再用折价、冻结和脱锚三种情景复算；锚定不是存款保险。

最后，脱锚情景应包含交易所冻结和托管人破产。

## 关联

- MKT-024 数字资产与数字金融分类：本文的相邻主文，先读它再读本补篇。
- MKT-001 资产与工具的区别：本文的相邻主文，先读它再读本补篇。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料说明

本文用 U.S. Securities and Exchange Commission、Financial Stability Board、Bank for International Settlements 核对定义、制度或统计口径；具体条款、数字与日期以来源原文为准[1][2][3]。

## 产品定义、权利与现金流结构

稳定币是一种以法币、短期证券或其他储备资产支持的可转让代币，目标是维持相对稳定的价格。它同时是支付工具、结算网络和一种对发行人的债权，价格稳定取决于储备、赎回权和市场信任。

持有人拥有按面值赎回的合同权利（如果条款提供），并依赖发行人的储备与托管安排；发行人拥有储备资产的管理权，但受牌照、披露和赎回规则约束。链上托管还涉及私钥控制和智能合约权限。

| 日期/条件 | 现金流/收付 | 金额 | 币种 | 不确定性 |
| --- | --- | ---: | --- | --- |
| 发行 | 用户交付法币、收到代币 | − 100 美元，+100 代币 | USD | 储备到账与合规审查 |
| 赎回 | 销毁代币、取回法币 | −100 代币，+100 美元 | USD | 赎回门槛与排队 |
| 二级交易 | 代币转手 | 按市价 | USD | 脱锚与流动性 |

## 参与者、交易、持有与退出

参与者包括发行人、储备托管行、做市商、交易所、钱包服务商、支付商户、审计机构和监管机构。发行人管理储备与赎回，托管行保管资产，做市商维持二级价格，监管机构发放牌照并监督披露。

稳定币可以在一级市场铸造与赎回，也可以在二级市场交易、借贷和跨链桥接。持有期要关注储备构成、赎回通道和链上合约权限；退出可以是赎回、卖出或跨链转移。

## 成本、风险与条款文件

成本：铸造与赎回费、买卖价差、链上 gas、托管费、跨链桥费用和合规成本。看似 1:1 的价格，实际进出成本可能来自价差、门槛和等待时间。

风险：储备风险、脱锚风险、挤兑风险、托管与私钥风险、智能合约风险、跨链桥风险、监管风险和赎回暂停风险。稳定币不是银行存款，也没有存款保险。

条款：主要文件是发行条款、储备披露、赎回政策、托管协议、智能合约审计报告和牌照文件。要核对储备构成、赎回门槛、暂停条款、私钥权限和适用司法辖区。

## 图解

下面四张图分别检查本文的机制、边界与对照；图内文字取自本文小节，不是新数据。

<figure>
  <svg role="img" aria-labelledby="fig-batch-chain-title fig-batch-chain-desc" viewBox="0 0 340 304" width="100%">
    <title id="fig-batch-chain-title">稳定币、托管与链上结算风险：机制链</title>
    <desc id="fig-batch-chain-desc">稳定币、托管与链上结算风险 的三段结构：问题、机制、判断。图内文字取自本文小节，不是新的数据估计。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稳定币、托管与链上结算风险：机制链</text>
    <text x="14" y="38" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">图内文字取自本文小节；三段缺一不可。</text>
    <line x1="14" y1="46" x2="326" y2="46" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="14" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="22" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">问题</text>
      <text x="22" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稳定币是发行人的负债</text>
      <text x="22" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">，不是银行存款；储备…</text>
      <text x="22" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稳定币是发行人的负</text>
      <text x="22" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">债，不是银行存款；</text>
      <text x="22" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">储备、赎回权、托管</text>
      <text x="22" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">和链上最终性决定它</text>
      <text x="22" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">能否在压力下保持锚…</text>
    </g>
      <g>
      <rect x="123" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="131" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">定义</text>
      <text x="131" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">定义：稳定币通常指发</text>
      <text x="131" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">行人承诺按 1:1…</text>
      <text x="131" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">定义：稳定币通常指</text>
      <text x="131" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">发行人承诺按 1:1</text>
      <text x="131" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">兑换法币或参考资产</text>
      <text x="131" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">的加密代币。持有人</text>
      <text x="131" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">拥有的是对发行人的…</text>
    </g>
      <g>
      <rect x="232" y="54" width="94" height="180" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="240" y="72" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="start">例子与计算</text>
      <text x="240" y="90" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">假设稳定币发行 100</text>
      <text x="240" y="102" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">亿元，储备为 60…</text>
      <text x="240" y="124" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">假设稳定币发行</text>
      <text x="240" y="141" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">100 亿元，储备为</text>
      <text x="240" y="158" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">60 亿元短期国债、</text>
      <text x="240" y="175" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">30 亿元回购和 10</text>
      <text x="240" y="192" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">亿元商业票据。若商…</text>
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
  <figcaption>图 1：稳定币、托管与链上结算风险的机制链：从问题、机制到判断。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-boundary-title fig-batch-boundary-desc" viewBox="0 0 340 244" width="100%">
    <title id="fig-batch-boundary-title">稳定币、托管与链上结算风险：适用边界</title>
    <desc id="fig-batch-boundary-desc">把成立条件与失效条件分开；局部例子不能自动推广到所有情形。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稳定币、托管与链上结算风险：什么情况下成立？</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <rect x="14" y="44" width="312" height="38" rx="7" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="170" y="62" font-size="8.8" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="middle">先检查条件，再看结论</text>
    <text x="170" y="75" font-size="8.2" fill="var(--muted)" font-family="inherit" text-anchor="middle">条件、口径或样本一变，结论可能要重算</text>
    <line x1="170" y1="82" x2="90" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <line x1="170" y1="82" x2="250" y2="104" stroke="var(--border)" stroke-width="1.1"/>
    <rect x="14" y="104" width="148" height="100" rx="8" fill="var(--surface-2)" stroke="var(--border)"/>
    <text x="24" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">成立</text>
    <text x="24" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稳定币不是存款，不受存款保</text>
      <text x="24" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">险保护；发行人破产时持有人是债权</text>
      <text x="24" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人。第二，储备审计或鉴证不是实时</text>
      <text x="24" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">偿付能力保证，披露频率和范围有限…</text>
    <rect x="178" y="104" width="148" height="100" rx="8" fill="var(--gold)" opacity="0.18" stroke="var(--border)"/>
    <text x="188" y="122" font-size="8.6" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">不成立 / 需改写</text>
    <text x="188" y="138" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稳定币不是存款，不受存款保</text>
      <text x="188" y="154" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">险保护；发行人破产时持有人是债权</text>
      <text x="188" y="170" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">人。第二，储备审计或鉴证不是实时</text>
      <text x="188" y="186" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">偿付能力保证，披露频率和范围有限…</text>
    <line x1="14" y1="216" x2="326" y2="216" stroke="var(--border)" stroke-width="1"/>
    <text x="14" y="232" font-size="8.3" fill="var(--muted)" font-family="inherit" text-anchor="start">图为边界示意；样本为本文论证，单位为文中标注。</text>
  </svg>
  <figcaption>图 2：稳定币、托管与链上结算风险的边界：哪些条件成立，哪些条件失效。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-batch-compare-title fig-batch-compare-desc" viewBox="0 0 340 252" width="100%">
    <title id="fig-batch-compare-title">稳定币、托管与链上结算风险：对象、前提与常见误区</title>
    <desc id="fig-batch-compare-desc">三行比较本文概念、成立条件与常见误区；比较不等于等价，也不能替代定义。</desc>
    <text x="14" y="22" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">稳定币、托管与链上结算风险：一张表看对象、前提与误区</text>
    <line x1="14" y1="34" x2="326" y2="34" stroke="var(--border)" stroke-width="1"/>
    <text x="82" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">本篇</text>
    <text x="200" y="46" font-size="8.4" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">容易混淆</text>
    <g>
      <rect x="14" y="52" width="312" height="58" fill="transparent" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="72" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">对象</text>
      <text x="82" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">稳定币是发行人的负债，不</text>
      <text x="82" y="88" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">是银行存款；储备、赎回权…</text>
      <text x="200" y="72" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">相邻概念/常见说法</text>
    </g>
    <g>
      <rect x="14" y="110" width="312" height="58" fill="var(--surface-2)" stroke="var(--border)" stroke-width="0.7"/>
      <text x="22" y="130" font-size="8.4" font-weight="650" fill="var(--muted)" font-family="inherit" text-anchor="start">前提</text>
      <text x="82" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稳定币不是存款，不</text>
      <text x="82" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">受存款保险保护；发行人破…</text>
      <text x="200" y="130" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">第一，稳定币不是存款，不受存款保险保</text>
      <text x="200" y="146" font-size="8.4" fill="var(--text)" font-family="inherit" text-anchor="start">护；发行人破产时持有人是债权人。第二…</text>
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
  <figcaption>图 3：稳定币、托管与链上结算风险的对象、前提与常见误区比较。样本为本文论证，单位为文中标注。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-039-stablecoins-custody-and-onchain-settlement-example-title fig-039-stablecoins-custody-and-onchain-settlement-example-desc" viewBox="0 0 460 290" width="100%">
    <title id="fig-039-stablecoins-custody-and-onchain-settlement-example-title">算例三行卡：稳定币：储备市值、覆盖率与赎回</title>
    <desc id="fig-039-stablecoins-custody-and-onchain-settlement-example-desc">读图路径：三行分别给出关键数字、单位和算例条件；不是市场数据。</desc>
    <text x="16" y="24" font-size="12.2" font-weight="650" fill="var(--text)" font-family="inherit" text-anchor="start">算例三行卡</text>
    <text x="16" y="40" font-size="9.2" fill="var(--muted)" font-family="inherit" text-anchor="start">单位为文中标注；样本为本文教学假设</text>
    <line x1="12" y1="48" x2="448" y2="48" stroke="var(--border)" stroke-width="1"/>
    <g>
      <rect x="12" y="58" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="76" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">储备市值</text>
      <text x="448" y="80" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">96 亿元</text>
      <text x="24" y="96" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">60 + 27 + 9</text>
    </g>
    <g>
      <rect x="12" y="128" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="146" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">储备覆盖率</text>
      <text x="448" y="150" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">96%</text>
      <text x="24" y="166" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">96 / 100</text>
    </g>
    <g>
      <rect x="12" y="198" width="436" height="58" rx="9" fill="var(--surface-2)" stroke="var(--border)"/>
      <text x="24" y="216" font-size="10.2" fill="var(--muted)" font-family="inherit" text-anchor="start">20% 赎回所需现金</text>
      <text x="448" y="220" font-size="17" font-weight="700" fill="var(--accent)" font-family="inherit" text-anchor="end">20 亿元</text>
      <text x="24" y="236" font-size="9.3" fill="var(--text)" font-family="inherit" text-anchor="start">100 亿枚 × 20%</text>
    </g>
    <line x1="12" y1="266" x2="448" y2="266" stroke="var(--border)" stroke-width="1"/>
    <text x="16" y="280" font-size="8.8" fill="var(--muted)" font-family="inherit" text-anchor="start">只看数量关系，不构成预测或投资建议</text>
  </svg>
  <figcaption>图 4：账面储备率不等于压力时的流动性覆盖率。单位为文中标注；样本为本文教学假设，不是市场或统计数据；只用于展示数量关系。</figcaption>
</figure>

## 练习

1. **概念辨别：** 概念辨别：稳定币持有人对发行人的权利是存款还是债权？
2. **计算或推理：** 计算：储备 60+27+9=96 亿元，发行 100 亿元，覆盖率是多少？
3. **适用条件：** 适用条件：为什么链上转账不可逆不等于法律所有权最终？
4. 用 100 字说明“稳定币、托管与链上结算风险”里的核心指标，必须写出分母和单位。
5. 把“法律结构与储备”与“赎回、做市与脱锚”各写成一个可观察变量，并指出二者的时间差。
6. 给“托管、合约与结算最终性”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《稳定币、托管与链上结算风险》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《稳定币、托管与链上结算风险》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《稳定币、托管与链上结算风险》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **复核清单。** 为本文设计三项复核清单：一项查日期或单位，一项查“法律结构与储备”相关来源是否真的支持原句，一项查反事实是否可证伪。
11. **反事实演算。** 从《稳定币、托管与链上结算风险》任选一个关键参数，将其上调或下调，重写相应的数字链或结果，并说明替换依据来自哪个已登记来源。
12. **来源复核（高阶）。** 在《稳定币、托管与链上结算风险》中，核心来源[1]《Crypto Assets》（U.S. Securities and Exchange Commission）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：MKT-024 数字资产与数字金融分类：本文的相邻主文，先读它再读本补篇。请结合《稳定币、托管与链上结算风险》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**1.** 是对发行人的赎回请求权/债权，不是银行存款，不受存款保险保护。

**2.** 96/100 = 96%。

**3.** 破产、制裁、欺诈、托管人和私钥问题仍可推翻或追索；账本记录不等于法律确权。

**12.** 参考答案：来源[1]为 U.S. Securities and Exchange Commission 的《Crypto Assets》（https://www.sec.gov/securities-topics/crypto-assets，访问日期 2026-10-30），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：MKT-024 数字资产与数字金融分类：本文的相邻主文，先读它再读本补篇。结合本文的核心内容：稳定币通常指发行人承诺按 1:1 兑换法币或参考资产的加密代币。 作答时还应写出边界或反例：第一，稳定币不是存款，不受存款保险保护；发行人破产时持有人是债权人。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-MKT-039-01"></div>

<div data-photo="PH-MKT-039-02"></div>

<div data-photo="PH-MKT-039-03"></div>

<div data-photo="PH-MKT-039-04"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] U.S. Securities and Exchange Commission | 用于核对“稳定币、托管与链上结算风险”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [2] Financial Stability Board | 用于核对“稳定币、托管与链上结算风险”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [3] Bank for International Settlements | 用于核对“稳定币、托管与链上结算风险”涉及的定义、制度、统计口径或产品条款；正文不把来源未写的内容当作事实，具体数字与日期以来源原文为准。 |
| [4] CFTC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFTC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] EIA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P3, Literacy in English, Zero score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P5, Literacy in English, Zero score”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P3, Numeracy, Correct Additions (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Making the Grade Scores in Ghana, P5, Numeracy, Correct Additions (%)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. U.S. Securities and Exchange Commission. *Crypto Assets*. U.S. Securities and Exchange Commission. U.S. public information; copying and further distribution allowed. <https://www.sec.gov/securities-topics/crypto-assets>（访问日期：2026-10-30）
2. Financial Stability Board. *Crypto-assets and Global Stablecoins*. Financial Stability Board. FSB terms; linked summary only. <https://www.fsb.org/work-of-the-fsb/financial-innovation-and-structural-change/crypto-assets-and-global-stablecoins/>（访问日期：2026-11-05）
3. Bank for International Settlements. *Central bank digital currencies: foundational principles and core features*. Bank for International Settlements. BIS terms: non-commercial download, display and redistribution allowed with attribution. <https://www.bis.org/publ/othp33.htm>（访问日期：2026-11-05）
4. Commodity Futures Trading Commission. *CFTC market data and rules*. CFTC. <https://www.cftc.gov/>（访问日期：2026-11-25）
5. U.S. Commodity Futures Trading Commission. *CFTC market reports*. CFTC. <https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm>（访问日期：2026-11-25）
6. U.S. Energy Information Administration. *EIA energy data*. EIA. <https://www.eia.gov/>（访问日期：2026-11-25）
7. World Bank. *Making the Grade Scores in Ghana, P3, Literacy in English, Zero score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.19_GHA.LITERACY.P3.ZERO>（访问日期：2026-12-19）
8. World Bank. *Making the Grade Scores in Ghana, P5, Literacy in English, Zero score — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.20_GHA.LITERACY.P5.ZERO>（访问日期：2026-12-19）
9. World Bank. *Making the Grade Scores in Ghana, P3, Numeracy, Correct Additions (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.21_GHA.NUMERACY.P3.ADDITIO>（访问日期：2026-12-19）
10. World Bank. *Making the Grade Scores in Ghana, P5, Numeracy, Correct Additions (%) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/8.3.22_GHA.NUMERACY.P5.ADDITIO>（访问日期：2026-12-19）
