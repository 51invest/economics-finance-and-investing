---
lang: zh-CN
title: 平台进入壁垒：数据、网络效应与互操作
slug: platform-entry-barriers-data-network-effects-interoperability
summary: >-
  平台的进入壁垒不只是“用户多”。网络效应、数据反馈、转换成本和多归属共同决定一个新平台能不能达到最小临界规模。本文把双边市场的补贴、数据飞轮和互操作义务放进同一张进入账，说明反垄断为什么要看“可竞争性”而不是只看份额。
---


## 定义与直觉

**平台**连接两组或多组用户，并通过规则、匹配和基础设施促成交易。平台的价值取决于同一边的用户数量（直接网络效应）和另一边用户的数量（间接网络效应）。例如，支付平台的价值取决于有多少商户接受它（间接），社交平台的价值取决于多少朋友在上面（直接）。

**进入壁垒**是潜在进入者达到同样规模所付出的额外成本。平台壁垒至少有四种：网络效应带来的临界规模、数据反馈带来的质量优势、用户转换成本带来的锁定、以及多归属（multi-homing）的难易程度[1]。份额高不等于壁垒高：如果一个平台虽然份额高，但用户一键就能转到别家、商家同时接入多个平台，进入仍然可能发生。

**互操作**（interoperability）是降低转换成本的政策工具：让用户把数据、关系链或支付账户带到新平台。它可以把“赢家通吃”改成“赢家可被挑战”，但也会带来安全、隐私和投资激励的权衡。

## 数据飞轮

数据壁垒的机制不是“数据越多越好”，而是“数据—模型—体验—更多用户—更多数据”的反馈环。假设平台用用户行为数据改进推荐，推荐质量提升带来留存，留存带来更多数据，再提升推荐[4]。这个环在早期很弱，达到临界规模后变强；后来者即使算法相同，也可能因为数据量不足而体验更差。

但数据不是无限规模经济。数据有折旧、有偏、有隐私成本；当边际收益递减时，数据飞轮会减速。判断数据是否构成壁垒，要看三个条件：数据是否独特、是否可复制、是否直接改善关键体验。三个条件缺一个，数据优势就可能被算法、渠道或内容采购抵消。

## 正式表达与示例

假设一个新平台的最低可行规模是 1,000 万用户。平台每获得一个用户，需要 20 元补贴；用户增长函数为 `U_t = U_0 + 0.3×补贴×曝光`，且每增加 100 万用户，单位服务成本下降 2%。

情形 A：只靠补贴。第一年获得 500 万用户，单位成本仍比 incumbent 高 8%；第二年再补贴 500 万，达到临界规模，但累计补贴 2 亿元。情形 B：补贴加互操作。互操作让 30% 的 incumbent 用户可以低成本迁移，第一年就达到 700 万；第二年达到 1,000 万，累计补贴 1.2 亿元。

互操作并不免费：平台要建接口、做安全审计、承担数据泄露责任。假设合规成本 3,000 万元，仍比纯补贴便宜。但互操作也可能让 incumbent 更容易吸收新平台的创新，政策要权衡“进入”与“搭便车”。以上数字均为教学假设。

## 监管工具箱

针对平台进入壁垒，监管至少有五种工具，各有代价：

**事前禁止**：禁止具有排除竞争效果的并购或排他协议[2]。优点是直接，缺点是监管者要预判未来竞争，容易误判。

**互操作义务**：要求开放数据、关系链或支付接口。优点是降低转换成本，缺点是安全、隐私和投资激励的权衡。

**数据可携带**：让用户把历史数据带到新平台。比全面互操作温和，但对网络效应强的平台效果有限。

**行为救济**：禁止自我优待、排他性定价或默认预装。优点是针对具体行为，缺点是企业可以换一种方式规避。

**结构分离**：把平台的基础设施业务与竞争性业务分开。优点是削弱交叉补贴，缺点是可能损失范围经济。

选择工具要看壁垒的来源：如果是转换成本，互操作和可携带更有效；如果是数据反馈，开放数据或数据共享更有效；如果是收购消灭潜在竞争，事前审查更有效。用错工具，会把竞争政策变成合规负担。

## 图表

<figure>
<svg role="img" aria-labelledby="fig-platform-entry-barriers-data-network-effects-interoperability-1-title fig-platform-entry-barriers-data-network-effects-interoperability-1-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-platform-entry-barriers-data-network-effects-interoperability-1-title">平台进入壁垒的四层机制</title>
<desc id="fig-platform-entry-barriers-data-network-effects-interoperability-1-desc">四步：网络效应、临界规模、数据反馈、转换成本。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">平台进入壁垒的形成链</text>
<text x="24" y="54" font-size="11" text-anchor="start">网络效应先到临界规模，数据反馈再加固，转换成本最后锁定用户。</text>
<rect x="14" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="69" y="140" font-size="12" text-anchor="middle">网络效应</text>
<text x="69" y="184" font-size="12" text-anchor="middle" font-weight="700">同边/跨边</text>
<rect x="136" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="191" y="140" font-size="12" text-anchor="middle">临界规模</text>
<text x="191" y="184" font-size="12" text-anchor="middle" font-weight="700">1000 万</text>
<rect x="258" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="313" y="140" font-size="12" text-anchor="middle">数据反馈</text>
<text x="313" y="184" font-size="12" text-anchor="middle" font-weight="700">体验+留存</text>
<rect x="380" y="116" width="110" height="88" rx="10" fill="currentColor" opacity=".08" stroke="currentColor" stroke-width="1.2"/>
<text x="435" y="140" font-size="12" text-anchor="middle">转换成本</text>
<text x="435" y="184" font-size="12" text-anchor="middle" font-weight="700">锁定</text>
<line x1="125" y1="160" x2="135" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="247" y1="160" x2="257" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<line x1="369" y1="160" x2="379" y2="160" stroke="currentColor" stroke-width="1.4" opacity=".55"/>
<text x="24" y="246" font-size="11" text-anchor="start">教学示意，不含统计数据。</text>
</g>
</svg>
<figcaption>图 1：平台进入壁垒的四层机制；教学示意。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-platform-entry-barriers-data-network-effects-interoperability-2-title fig-platform-entry-barriers-data-network-effects-interoperability-2-desc" viewBox="0 0 640 320" xmlns="http://www.w3.org/2000/svg">
<title id="fig-platform-entry-barriers-data-network-effects-interoperability-2-title">两种进入路径的成本</title>
<desc id="fig-platform-entry-barriers-data-network-effects-interoperability-2-desc">纯补贴 2.0 亿元；补贴加互操作 1.2 亿元补贴 + 0.3 亿元合规。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">纯补贴与补贴加互操作</text>
<text x="24" y="54" font-size="11" text-anchor="start">纯补贴累计 2 亿元；补贴加互操作 1.2 亿元，另加 0.3 亿元</text>
<text x="24" y="68" font-size="11" text-anchor="start">合规成本。</text>
<line x1="178" y1="64" x2="178" y2="270" stroke="currentColor" stroke-width="1" opacity=".45"/>
<text x="20" y="97" font-size="12">纯补贴</text>
<rect x="178" y="78" width="360" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="95" font-size="12" font-weight="700">2.0 亿</text>
<text x="20" y="145" font-size="12">补贴+互操作</text>
<rect x="178" y="126" width="216" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="143" font-size="12" font-weight="700">1.2 亿</text>
<text x="20" y="193" font-size="12">合规成本</text>
<rect x="178" y="174" width="54" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="191" font-size="12" font-weight="700">0.3 亿</text>
<text x="20" y="241" font-size="12">合计</text>
<rect x="178" y="222" width="270" height="24" rx="5" fill="currentColor" opacity=".22" stroke="currentColor" stroke-width="1"/>
<text x="554" y="239" font-size="12" font-weight="700">1.5 亿</text>
<text x="24" y="292" font-size="11" text-anchor="start">教学假设；单位：亿元。</text>
</g>
</svg>
<figcaption>图 2：两种进入路径的成本；教学假设，单位亿元。</figcaption>
</figure>

<figure>
<svg role="img" aria-labelledby="fig-platform-entry-barriers-data-network-effects-interoperability-3-title fig-platform-entry-barriers-data-network-effects-interoperability-3-desc" viewBox="0 0 640 330" xmlns="http://www.w3.org/2000/svg">
<title id="fig-platform-entry-barriers-data-network-effects-interoperability-3-title">平台竞争状态的二维矩阵</title>
<desc id="fig-platform-entry-barriers-data-network-effects-interoperability-3-desc">两轴：转换成本高低、多归属高低；四象限分别对应锁定、可竞争、部分锁定和脆弱垄断。</desc>
<g fill="currentColor">
<text x="24" y="30" font-size="16" text-anchor="start">转换成本与多归属的四种状态</text>
<text x="24" y="54" font-size="11" text-anchor="start">转换成本高、多归属低时壁垒最强；转换成本低、多归属高时最可竞争。</text>
<text x="40" y="68" font-size="11">转换成本高</text>
<text x="40" y="286" font-size="11">转换成本低</text>
<text x="110" y="314" font-size="11" text-anchor="middle">多归属高</text>
<text x="500" y="314" font-size="11" text-anchor="middle">多归属低</text>
<rect x="96" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="100" font-size="12" text-anchor="start">部分锁定</text>
<text x="108" y="130" font-size="11" text-anchor="start">用户可多归属但迁移贵</text>
<text x="108" y="170" font-size="11" font-weight="700">中等壁垒</text>
<rect x="338" y="76" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="100" font-size="12" text-anchor="start">强锁定</text>
<text x="350" y="130" font-size="11" text-anchor="start">迁移贵且少多归属</text>
<text x="350" y="170" font-size="11" font-weight="700">高壁垒</text>
<rect x="96" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="108" y="214" font-size="12" text-anchor="start">可竞争</text>
<text x="108" y="244" font-size="11" text-anchor="start">迁移便宜且多归属</text>
<text x="108" y="284" font-size="11" font-weight="700">低壁垒</text>
<rect x="338" y="190" width="226" height="104" rx="8" fill="currentColor" opacity=".06" stroke="currentColor" stroke-width="1"/>
<text x="350" y="214" font-size="12" text-anchor="start">脆弱垄断</text>
<text x="350" y="244" font-size="11" text-anchor="start">迁移便宜但少多归属</text>
<text x="350" y="284" font-size="11" font-weight="700">份额易变</text>
</g>
</svg>
<figcaption>图 3：平台竞争状态的二维矩阵；对比分类示意。</figcaption>
</figure>

图 1 展示网络效应、数据反馈、转换成本和临界规模如何形成进入壁垒；图 2 比较纯补贴与补贴加互操作的用户增长和成本；图 3 用“转换成本—多归属”两轴划出四种竞争状态。图中数字均为教学假设。

## 适用条件与边界

**边界一：网络效应的方向。** 负网络效应（拥堵、噪音、 spam）会让规模变成负担；平台越大，体验可能越差。

**边界二：多归属的普遍性。** 用户和商家可能同时使用多个平台，壁垒被削弱；但多归属有切换成本和时间成本，不是零成本。

**边界三：数据保护的合规成本。** 互操作要求数据可携带，可能泄露隐私或让弱势用户被精准营销；政策要配套隐私和安全标准。

**边界四：动态竞争。** 今天的进入壁垒可能被技术变化削弱；反垄断看的是可竞争性，不是静态份额。

**边界五：收购新兴竞争者。** 平台收购一个小公司，可能消灭未来的竞争[3]；也可能把技术整合进更大的生态。判断要看收购后的创新、价格和用户选择，而不是只看交易金额。

## 常见误解

**误解一：用户多就是垄断。** 份额高但用户多归属、转换成本低时，进入仍可能发生。

**误解二：数据越多，壁垒越高。** 数据有折旧和边际收益递减；独特、可复制、直接改善体验的数据才构成壁垒。

**误解三：互操作一定促进竞争。** 互操作降低转换成本，也可能让大平台更容易吸收小平台的创新；设计不当会把竞争变成搭便车。

## 深化：网络效应、多归属与可竞争性

**网络效应不是单一力量**。直接网络效应是“用户越多、对彼此越有价值”（社交、通讯）；间接网络效应是“一边越多、另一边越有价值”（卖家与买家、开发者与用户）。直接效应容易赢家通吃，间接效应可能支持多平台共存，取决于多归属成本。

**多归属**是平台竞争的关键变量。用户能同时用两个平台，进入者就不必从零建立全部网络；若多归属成本高（ exclusivity、数据迁移、身份认证），市场容易 tipping。监管推动互操作、数据可携带和开放 API，本质是降低多归属成本。

**数据壁垒**要看“数据是否稀缺、可复制、有网络效应”。用户行为数据可以复制，不一定构成进入壁垒；但历史交易记录、社交图谱和专有标注数据可能难以复制。数据规模与算法效果的关系也存在边际递减。

**市场定义**不能只看产品功能。即时通讯、短视频和电商可能在同一个注意力市场竞争；但反垄断市场定义要看需求替代和供给替代，不能因为“都在手机上”就归为一类。

**可竞争性**取决于沉没成本、转换成本和进入速度。若进入需要巨额补贴、独家内容和监管牌照，即使市场上有多个平台，也可能不可竞争。

**监管工具**：互操作、数据可携带、非歧视接入、并购审查、行为救济。互操作能降低壁垒，也可能带来隐私、安全和搭便车问题；设计要区分“核心设施”和“增值功能”。

**常见误用**：把“用户多”直接等同于“垄断”；把“网络效应”当成不可打破；忽略多归属和转换成本。平台力量要具体到市场、行为和进入条件。

## 反证条件

平台进入壁垒的结论依赖用户行为和监管边界：

1. **多归属是否普遍。** 若用户和商家同时使用多个平台，网络效应被削弱，规模优势不再等于锁定。
2. **数据是否可携带。** 若数据可迁移、隐私规则限制复用，数据规模经济会被监管封顶。
3. **互操作是否强制。** 若监管要求消息、支付或身份互操作，进入壁垒下降，现有平台的网络价值被分摊。
4. **转换成本是否足够低。** 若迁移工具、合约解除和声誉携带容易，用户退出成本下降，定价权受限。
5. **补贴是否可持续。** 若增长靠补贴而非真实网络效应，补贴退出后留存会迅速下降。

平台壁垒不是“用户多”本身，而是多归属、数据携带、互操作和转换成本共同决定的进入成本。

## 反证条件（续）

还有一项：**平台是否被拆分或强制开放接口。** 若结构性分离或 API 开放降低数据聚合优势，现有进入壁垒会被监管直接削平。

**实践含义：** 平台监管应先测多归属率、数据携带成本和互操作收益，再判断是否构成壁垒；只按用户规模认定垄断，容易误伤可竞争市场。

**数据附注：** 平台市场定义会改变集中度；把线下替代和全球竞争者排除在外，会高估壁垒。

**范围说明：** 先定义相关市场，再测份额和壁垒；把不同市场混在一起，集中度会失真。

## 判读补充

平台进入壁垒还要区分“规模大”与“不可替代”。网络效应可能让大平台更强，也可能因多归属和互操作而被削弱；数据优势若不能跨场景迁移，只是局部优势。判断壁垒，要看用户切换成本、数据可携带性、互操作规则和补贴能否被复制，而不是只看市场份额。

<figure>
  <svg role="img" aria-labelledby="fig-eco-054-4-boundary-title fig-eco-054-4-boundary-desc" viewBox="0 0 460 320" width="100%">
    <title id="fig-eco-054-4-boundary-title">四项边界条件检查</title>
    <desc id="fig-eco-054-4-boundary-desc">平台与网络效应、数据、互操作与竞争政策、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数。</desc>
    <text x="14" y="34" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">边界检查：4 项中 ≥3 项成立</text>
    <rect x="14" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="26" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">01</text>
    <text x="26" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">平台与网络效应</text>
    <text x="26" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="64" width="204" height="66" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="254" y="86" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">02</text>
    <text x="254" y="106" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">数据、互操作与竞争政策</text>
    <text x="254" y="122" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">03</text>
    <text x="26" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">数据口径</text>
    <text x="26" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="242" y="146" width="204" height="66" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="254" y="168" font-size="9.4" font-weight="700" fill="var(--accent)" font-family="inherit">04</text>
    <text x="254" y="188" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">时间窗口</text>
    <text x="254" y="204" font-size="9" fill="var(--muted)" font-family="inherit">成立=1；不成立=0</text>
    <rect x="14" y="238" width="432" height="40" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="26" y="263" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">计数：0—2 项=假设；3—4 项=可外推</text>
    <text x="14" y="312" font-size="8.6" fill="var(--muted)" font-family="inherit" text-anchor="start">边界条件：3/4 项成立才外推（示意）；样本：本文教学假设；单位：项</text>
</svg>
  <figcaption>图 4：平台与网络效应、数据、互操作与竞争政策、数据口径、时间窗口四项条件中至少三项成立，结论才可外推；少于三项时只能作为待检验假设。教学示意，单位：条件数；样本：本文教学假设（ECO-054）；单位：图内数字标注。</figcaption>
</figure>

## 练习

1. 区分直接网络效应、间接网络效应和数据反馈。
2. 最低规模 1,000 万用户、单位补贴 20 元，纯补贴需要多少累计补贴？
3. 若互操作让 30% 的用户低成本迁移，重算上题的补贴需求。
4. 判断：一个市场份额 60% 的平台，用户多归属、转换成本低，是否一定有高进入壁垒？
5. 数据构成壁垒的三个条件是什么？各举一个反例。
6. 互操作的政策成本有哪些？如何设计隐私与安全配套？
7. 平台收购新兴竞争者，什么情况下可能促进竞争？什么情况下可能消灭竞争？
8. 直接网络效应与间接网络效应在“赢家通吃”上有什么不同？
9. 互操作政策为什么能降低进入壁垒？它又带来哪些风险？
10. 结合《平台进入壁垒：数据、网络效应与互操作》：把四项边界条件逐一标成 0 或 1；若只有两项成立，写出一个会推翻结论的反例。
11. **证据分级。** 从《平台进入壁垒：数据、网络效应与互操作》中分别找出一个事实陈述、一个教学推演和一个反事实，说明三类判断各自需要什么证据才能成立。
12. **图表解读。** 观察图 1“平台进入壁垒的四层机制”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
13. **来源复核（高阶）。** 在《平台进入壁垒：数据、网络效应与互操作》中，核心来源[1]《Principles of Economics 3e, 9.1 How Monopolies Form: Barriers to Entry》（OpenStax）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
14. **跨文综合（高阶）。** 本文「关联」指出：先修 ECO-027；对照 ECO-043；相邻 FIN-037、RES-033。请结合《平台进入壁垒：数据、网络效应与互操作》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**13.** 参考答案：来源[1]为 OpenStax 的《Principles of Economics 3e, 9.1 How Monopolies Form: Barriers to Entry》（https://openstax.org/books/principles-economics-3e/pages/9-1-how-monopolies-form-barriers-to-entry，访问日期 2026-11-23），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**14.** 参考答案：先修 ECO-027；对照 ECO-043；相邻 FIN-037、RES-033。结合本文的核心内容：平台连接两组或多组用户，并通过规则、匹配和基础设施促成交易。 作答时还应写出边界或反例：边界一：网络效应的方向。 负网络效应（拥堵、噪音、 spam）会让规模变成负担；平台越大，体验可能越差。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 数值边界

设新平台获客成本 100 元/用户，用户年贡献 80 元、留存 2 年，LTV 160 元；要达到 100 万用户的临界规模需 1 亿元。若多归属把获客成本推到 150 元，LTV 不变，回收期从 1.25 年拉到 1.875 年。以上为教学假设。

## 关联

先修 ECO-027；对照 ECO-043；相邻 FIN-037、RES-033。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-ECO-054-01"></div>

<div data-photo="PH-ECO-054-02"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] OpenStax | 支持进入壁垒、规模经济与网络效应的一般框架。 |
| [2] Federal Trade Commission | 支持反垄断法、市场界定与排除竞争行为的执法口径。 |
| [3] Federal Trade Commission | 支持数字平台收购新兴竞争者与数据壁垒的竞争分析。 |
| [4] OECD Publishing | 支持人工智能、数据与平台经济的政策讨论边界。 |
| [5] FRED | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] World Bank | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“B-READY: Business Entry Pillar 2: Digital Public Services and Transparency of Information for Business Entry”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Poverty Severity ($2.50 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Poverty Severity ($4 a day)-Rural”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Access to electricity (% of rural population)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“Poverty Headcount ($1.90 a day)-Urban”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] World Bank | 世界银行公开指标“Self-Employed (%), Male”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Steven A. Greenlaw; David Shapiro; Daniel MacDonald, *Principles of Economics 3e, 9.1 How Monopolies Form: Barriers to Entry*. OpenStax, accessed 2026-11-23. <https://openstax.org/books/principles-economics-3e/pages/9-1-how-monopolies-form-barriers-to-entry>
2. Federal Trade Commission, *The Antitrust Laws*. Federal Trade Commission, accessed 2026-11-03. <https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/antitrust-laws>
3. Federal Trade Commission, *Competition in Digital Technology Markets: Examining Acquisitions of Nascent or Potential Competitors by Digital Platforms*. Federal Trade Commission, accessed 2026-11-23. <https://search.ftc.gov/system/files/documents/public_statements/1545208/p180101_testimony_-_acquisitions_of_nascent_or_potential_competitors_by_digital_platforms.pdf>
4. OECD, *Artificial Intelligence in Society*. OECD Publishing, accessed 2026-11-21. <https://www.oecd.org/en/publications/artificial-intelligence-in-society_eedfee77-en.html>
5. Federal Reserve Bank of St. Louis. *FRED economic data*. FRED. <https://fred.stlouisfed.org/>（访问日期：2026-11-25）
6. World Bank. *World Development Indicators*. World Bank. <https://data.worldbank.org/>（访问日期：2026-11-25）
7. World Bank. *B-READY: Business Entry Pillar 2: Digital Public Services and Transparency of Information for Business Entry — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/IC.BRE.BE.P2>（访问日期：2026-12-19）
8. World Bank. *Poverty Severity ($2.50 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PSev.2.5usd>（访问日期：2026-12-19）
9. World Bank. *Poverty Severity ($4 a day)-Rural — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.1.PSev.Poor4uds>（访问日期：2026-12-19）
10. World Bank. *Access to electricity (% of rural population) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2_ACCESS.ELECTRICITY.RURAL>（访问日期：2026-12-19）
11. World Bank. *Poverty Headcount ($1.90 a day)-Urban — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/1.2.HCount.1.90usd>（访问日期：2026-12-19）
12. World Bank. *Self-Employed (%), Male — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/9.1.SelfEmp.All>（访问日期：2026-12-19）
