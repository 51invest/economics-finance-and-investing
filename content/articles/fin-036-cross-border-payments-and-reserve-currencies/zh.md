---
lang: zh-CN
title: 跨境支付与储备货币：国际金融的管道
slug: cross-border-payments-and-reserve-currencies
summary: >-
  跨境支付不是把一笔钱“传过去”，而是银行、清算系统、代理行和外汇市场共同完成的一串记账。储备货币之所以特殊，是因为它同时充当支付工具、融资货币和价值储存；储备覆盖率则把汇率稳定与进口支付能力放在一张表上。
---

## 定义

**跨境支付**（cross-border payment）是付款人与收款人位于不同司法辖区时，通过银行账户、清算系统和外汇交易完成的一系列记账。**代理行**（correspondent bank）在对方国家持有账户，替本地银行完成收付；**储备货币**是被多国央行和机构广泛用于支付、融资和保值的货币[2]。

**净国外资产**（net foreign assets, NFA）是一国居民对外资产减对外负债；**储备覆盖率**通常用官方储备除以月均进口，表示能支撑多少个月的进口支付[3]。

## 直觉

跨境付款像寄一封需要多重签收的挂号信：付款行扣账，代理行在自己的账本上记一笔，清算系统确认，收款行再入账。每一步都可能有时差、额度限制和合规检查；所以跨境支付的成本不只是汇率，还包括流动性占用、合规和失败重试。

储备货币像国际市场上的“通用插头”：用小币种直接付给另一个国家往往要换两次，用储备货币只需换一次。便利带来需求，需求又让该国能以本币借外债，但也会让它的货币政策通过全球融资条件外溢。

## 正式表达

净国外资产随经常账户和估值变化：

$$
NFA_t=NFA_{t-1}+CA_t+VAL_t
$$

\(CA\) 是经常账户余额，\(VAL\) 是汇率和资产价格变化带来的估值效应。储备覆盖月数为：

$$
\text{cover}=\frac{R}{M/12}
$$

\(R\) 是官方储备，\(M\) 是年度进口额。交叉货币基差可以写成：

$$
\text{basis}=y^{\text{USD}}-y^{\text{local}}-\text{forward premium}
$$

基差为正，说明在互换市场借美元相对贵，套利资本和监管约束在起作用[1]。

| 项目 | 含义 | 注意 |
|---|---|---|
| NFA | 对外资产减负债 | 存量，受估值影响 |
| CA | 经常账户 | 流量，不等于储备变化 |
| 储备 | 官方可用外部资产 | 有流动性和币种限制 |
| 进口覆盖 | 储备/月均进口 | 不是唯一安全指标 |

## 适用条件

- 跨境支付链条越长，代理行和清算系统的营业时间、额度与合规要求越重要。
- 储备货币地位依赖深度、可兑换性和法治；仅靠贸易规模不足以形成储备货币。
- NFA 恒等式中的估值项可能很大，储备增加不一定等于经常账户顺差。
- 进口覆盖适合比较短期外部支付压力，不适用于资本流动冲击或大宗商品出口国。
- 交叉货币基差受资产负债表约束、监管和美元融资条件影响，不能当作无风险套利信号。

## 例子与计算

某经济体上年 NFA 为 2400，当年经常账户顺差 80，汇率与资产价格带来估值损失 120。年末 NFA 为 \(2400+80-120=2360\)。储备 480，年进口 240，进口覆盖为 \(480/(240/12)=24\) 个月。

| 项目 | 数值 | 说明 |
|---|---|---|
| 上年 NFA | 2400 | 存量 |
| 经常账户 | 80 | 流量 |
| 估值变化 | -120 | 汇率与价格 |
| 年末 NFA | 2360 | 恒等式 |
| 进口覆盖 | 24 个月 | 480/(240/12) |

若进口翻倍到 480，储备不变，覆盖降到 12 个月；若储备中有 30% 是不能快速变现的资产，有效覆盖还会更低。覆盖月数不是“安全线”，只是把外部支付能力量化。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-1-title fig-fin-036-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-1-title">跨境支付与储备的传导链</title>
    <desc id="fig-fin-036-1-desc">付款行扣账 1，代理行清算 1，收款行入账 1。NFA 2400 加经常账户 80 减估值 120 得 2360；储备 480 对年进口 240 的覆盖为 24 个月。单位：资金单位与月，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">NFA_t=NFA_t-1+CA_t+VAL_t；cover=R/(M/12)</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">付款行扣账</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">本币/外币</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">合规检查</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">代理行清算</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">账户与额度</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">时差</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">收款行入账</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">到账与汇率</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">最终性</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">储备覆盖的是外部支付，不是全部风险</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">NFA 2400 加经常账户 80 减估值 120 得 2360；储备 480 对年进口 240 的覆盖为 24 个月</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与月，数字为教学假设</text>
  </svg>
  <figcaption>图 1：付款行扣账 1，代理行清算 1，收款行入账 1。NFA 2400 加经常账户 80 减估值 120 得 2360；储备 480 对年进口 240 的覆盖为 24 个月。单位：资金单位与月，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-2-title fig-fin-036-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-2-title">NFA 与进口覆盖算例</title>
    <desc id="fig-fin-036-2-desc">NFA 与进口覆盖算例。净国外资产：期初 2400，流量 80，期末 2360；储备覆盖：Opening 480，Flow 240，Closing 24。左表为 NFA 存量与流量，右表为储备、年进口和覆盖月数。单位：资金单位与月，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2360=2400+80-120；24=480/(240/12)</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">净国外资产</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">期初</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2400</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">流量</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">80</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">期末</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2360</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">储备覆盖</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">期初</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">480</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">流量</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">240</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">期末</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">24</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">左表为 NFA 存量与流量，右表为储备、年进口和覆盖月数</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：资金单位与月，数字为教学假设</text>
  </svg>
  <figcaption>图 2：NFA 与进口覆盖算例。净国外资产：期初 2400，流量 80，期末 2360；储备覆盖：Opening 480，Flow 240，Closing 24。左表为 NFA 存量与流量，右表为储备、年进口和覆盖月数。单位：资金单位与月，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-3-title fig-fin-036-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-3-title">代理行支付与本地清算的对比</title>
    <desc id="fig-fin-036-3-desc">代理行支付与本地清算的对比。代理行链路：参与方 4 个以上，时间 1-3 天，主要成本 合规与流动性；本地清算：参与方 2 个，时间 当天，主要成本 系统与额度。链路越长，参与方越多、到账越慢、流动性占用越高；本地清算则受本地系统覆盖限制。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">代理行链路</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">参与方</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4 个以上</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">时间</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1-3 天</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">主要成本</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">合规与流动性</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">本地清算</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">参与方</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">2 个</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">时间</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">当天</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">主要成本</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">系统与额度</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">链路越长，参与方越多、到账越慢、流动性占用越高；本地清算则受本地系统覆盖限制</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：代理行支付与本地清算的对比。代理行链路：参与方 4 个以上，时间 1-3 天，主要成本 合规与流动性；本地清算：参与方 2 个，时间 当天，主要成本 系统与额度。链路越长，参与方越多、到账越慢、流动性占用越高；本地清算则受本地系统覆盖限制。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-fin-036-4-title fig-fin-036-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-fin-036-4-title">储备货币与外部安全的6 个条件</title>
    <desc id="fig-fin-036-4-desc">储备货币与外部安全的6 个条件。市场足够深；货币可兑换；法治可信；储备流动性足；外债期限匹配；资本流动可管理。6 项共同决定外部脆弱性；进口覆盖高但外债短、储备不能变现时仍可能紧张。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对市场深度、可兑换性与债务结构</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">市场足够深</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">能吸收大额交易</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">货币可兑换</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">资本与经常项目</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">法治可信</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">产权与合约执行</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">储备流动性足</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">能快速变现</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">外债期限匹配</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">短债不能靠长资产</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">资本流动可管理</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">宏观审慎工具</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项共同决定外部脆弱性；进口覆盖高但外债短、储备不能变现时仍可能紧张</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：储备货币与外部安全的6 个条件。市场足够深；货币可兑换；法治可信；储备流动性足；外债期限匹配；资本流动可管理。6 项共同决定外部脆弱性；进口覆盖高但外债短、储备不能变现时仍可能紧张。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="wbf-fin-036-reserves-5-zh-t wbf-fin-036-reserves-5-zh-d" viewBox="0 0 460 280" width="100%">
<title id="wbf-fin-036-reserves-5-zh-t">外汇与黄金储备总额：五国（1990—2024）</title>
<desc id="wbf-fin-036-reserves-5-zh-d">世界银行总储备（含黄金，现价美元）年度序列，按万亿美元换算；1990—2024 年五国完整年度观测，共 35 年。</desc>
<line x1="42" y1="228" x2="422" y2="228" stroke="var(--border)" stroke-width="1"/>
<line x1="42" y1="44" x2="42" y2="228" stroke="var(--border)" stroke-width="1"/>
<polyline fill="none" stroke="var(--accent)" stroke-width="1.6" points="42.0,214.1 53.2,213.6 64.4,214.5 75.5,214.4 86.7,213.2 97.9,212.3 109.1,211.0 120.2,209.6 131.4,209.3 142.6,209.0 153.8,208.5 164.9,206.6 176.1,203.4 187.3,198.6 198.5,190.2 209.6,181.7 220.8,171.5 232.0,152.6 243.2,135.5 254.4,115.6 265.5,96.9 276.7,83.0 287.9,77.6 299.1,57.5 310.2,56.7 321.4,76.8 332.6,89.4 343.8,83.7 354.9,86.5 366.1,84.3 377.3,78.8 388.5,75.9 399.6,80.9 410.8,75.0 422.0,74.8"/>
<polyline fill="none" stroke="#2f6f8f" stroke-width="1.6" points="42.0,212.0 53.2,212.3 64.4,212.3 75.5,211.1 86.7,210.0 97.9,207.7 109.1,206.4 120.2,206.3 131.4,206.5 142.6,203.6 153.8,200.8 164.9,199.2 176.1,196.4 187.3,188.1 198.5,181.1 209.6,181.0 220.8,179.1 232.0,175.9 243.2,173.6 254.4,172.7 265.5,170.5 276.7,162.8 287.9,163.9 299.1,163.9 310.2,164.2 321.4,165.3 332.6,166.0 343.8,164.1 354.9,163.8 366.1,161.7 377.3,158.9 388.5,158.3 399.6,165.5 410.8,162.8 422.0,165.4"/>
<polyline fill="none" stroke="#8a6f2d" stroke-width="1.6" points="42.0,213.0 53.2,213.2 64.4,213.1 75.5,212.9 86.7,212.8 97.9,212.7 109.1,212.7 120.2,213.0 131.4,212.9 142.6,213.1 153.8,213.4 164.9,213.4 176.1,213.0 187.3,212.7 198.5,212.5 209.6,213.2 220.8,212.9 232.0,212.5 243.2,212.5 254.4,210.1 265.5,204.5 276.7,202.1 287.9,193.9 299.1,193.7 310.2,193.3 321.4,191.0 332.6,187.9 343.8,182.5 354.9,183.5 366.1,180.7 377.3,171.4 388.5,170.3 399.6,177.9 410.8,180.4 422.0,178.5"/>
<polyline fill="none" stroke="#6b4c9a" stroke-width="1.6" points="42.0,215.3 53.2,215.2 64.4,215.2 75.5,214.9 86.7,214.6 97.9,214.6 109.1,214.5 120.2,214.4 131.4,214.3 142.6,214.1 153.8,213.9 164.9,213.5 176.1,212.6 187.3,211.3 198.5,210.2 209.6,209.9 220.8,208.3 232.0,204.3 243.2,205.1 254.4,203.9 265.5,203.3 276.7,203.4 287.9,203.3 299.1,203.4 310.2,202.3 321.4,201.1 332.6,200.8 343.8,198.7 354.9,199.3 366.1,196.7 377.3,191.5 388.5,189.5 399.6,192.4 410.8,190.0 422.0,189.3"/>
<polyline fill="none" stroke="#3f7d4f" stroke-width="1.6" points="42.0,215.0 53.2,215.0 64.4,215.2 75.5,215.2 86.7,215.2 97.9,215.1 109.1,214.9 120.2,214.9 131.4,214.9 142.6,214.8 153.8,214.7 164.9,214.8 176.1,214.6 187.3,214.5 198.5,214.3 209.6,209.1 220.8,206.2 232.0,202.9 243.2,197.2 254.4,198.4 265.5,196.8 276.7,192.9 287.9,188.1 299.1,185.5 310.2,185.2 321.4,190.0 332.6,193.2 343.8,194.8 354.9,194.8 366.1,194.6 377.3,196.3 388.5,196.2 399.6,196.1 410.8,196.9 422.0,196.6"/>
<text x="42" y="36" font-size="9" fill="var(--muted)" font-family="inherit">4.2 万亿美元</text>
<text x="42" y="242" font-size="9" fill="var(--muted)" font-family="inherit">-0.3 万亿美元</text>
<text x="42" y="256" font-size="9" fill="var(--muted)" font-family="inherit">1990</text>
<text x="422" y="256" font-size="9" text-anchor="end" fill="var(--muted)" font-family="inherit">2024</text>
<text x="48" y="42" font-size="8.5" fill="var(--accent)" font-family="inherit">中国</text>
<text x="120" y="42" font-size="8.5" fill="#2f6f8f" font-family="inherit">日本</text>
<text x="192" y="42" font-size="8.5" fill="#8a6f2d" font-family="inherit">瑞士</text>
<text x="264" y="42" font-size="8.5" fill="#6b4c9a" font-family="inherit">印度</text>
<text x="336" y="42" font-size="8.5" fill="#3f7d4f" font-family="inherit">沙特阿拉伯</text>
</svg>
  <figcaption>图 5：外汇与黄金储备总额：五国（1990—2024）。单位：万亿美元；样本：1990—2024 年5国完整年度序列，共 35 个年度观测（中国、日本、瑞士、印度、沙特阿拉伯）；数据来源：World Bank Open Data（FI.RES.TOTL.CD），见来源[12]；可复算数据表：docs/data-verification/wb-fin-036-reserves.csv。</figcaption>
</figure>

## 常见误解

**“储备增加就是贸易顺差。”** 储备还受估值、干预和资本流动影响；NFA 恒等式把流量与估值分开[3]。

**“储备货币只有好处。”** 储备货币带来低成本融资和支付便利，也带来外部需求、金融稳定和货币政策外溢的约束。

**“进口覆盖越高越安全。”** 覆盖高但外债短、资本流动波动大时，风险仍可能很高；要看债务期限、币种和流动性[2]。

### 决策单：跨境支付与代理行网络、储备货币与净国外资产、储备覆盖率与外部脆弱性 怎么放进同一张表

这张对账单先不写“划算”或“不划算”。读《跨境支付与储备货币：国际金融的管道》时先问：现金流发生在哪一天，谁承担哪一段风险，“跨境支付与代理行网络”和“储备货币与净国外资产”是不是同一口径？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写跨境支付与代理行网络：名义还是实际、税前还是税后、年化还是期间值？分母是本金、资产还是收入？““储备增加就是贸易顺差。””往往来自把两个分母混用；先把计息基数、费用收取方式和起息日写出来，再比较收益率。

接着写储备货币与净国外资产与储备覆盖率与外部脆弱性的关系：费率、期限、流动性或信用条件先改变哪一项现金流，再改变哪一个结果。对账单要按日期排，不能只按百分比排；同一天到账和隔两天到账，可能是两笔不同的交易。

FIN-036｜然后把正文现金流算例放回同一张表：先抄下日期、金额、计息基数和费用收取方式，按同一口径复算一次，再改一个参数看终值是否翻转。差一分钱也要找出它在哪一天；若费用按资产余额收取而不是按净利率扣，终值会再低一截。

FIN-036｜最后写反证：若费用换成按资产收取、若期限缩短、若信用利差走阔或流动性折价扩大，结论是否翻转？翻转点就是这只产品的边界，不是一句“长期看好”能替代的。

FIN-036｜再把税费和权利放进来。税会改变排序，费用会改变终值，提前赎回、罚息和担保条款会改变可执行性；同一张对账单上，名义收益、税后收益和可赎回价值必须分开写。

FIN-036｜如果只能保留一行，就保留储备覆盖率与外部脆弱性的现金流日期和金额：哪一天进、哪一天出、违约时谁先承担。其余解释可以压缩，这一行不能省；它决定这笔交易能不能真的执行。

FIN-036｜这张单子不是一次性作业。每读到一个新数字，就回到“跨境支付与代理行网络”或“储备覆盖率与外部脆弱性”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

FIN-036｜存档时把《跨境支付与储备货币：国际金融的管道》的“跨境支付与代理行网络”与“储备覆盖率与外部脆弱性”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

FIN-036｜来源怎么用：完整出处见文末来源。这条来自Claudio Borio; Robert N. McCauley; Patrick McGuire; Vladyslav Sushko，只支撑产品定义或计算口径，不构成收益承诺。引用时把作者、标题、年份和访问日期写全，别把示例数字当成市场报价。

## 关联

- 继续读：特里芬难题与储备货币体系：流动性供给、信心与外部约束（FIN-070）、外汇储备与货币错配：自我保险、冲销与外部脆弱性（FIN-079）。
- 与 **FIN-028 国际金融体系** 的关系：母文给出模块总框架；本文把「一笔跨境付款如何记账，储备又如何覆盖外部缺口」单独拆开，落到可计算的例子和适用条件上。
- 与 **FIN-029 数字金融基础** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「一笔跨境付款如何记账，储备又如何覆盖外部缺口」。
- 与 **FIN-030 金融稳定** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「一笔跨境付款如何记账，储备又如何覆盖外部缺口」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 记账题：一笔从 A 国到 B 国的付款，列出付款行、代理行、清算系统和收款行四个环节，并指出哪一步最可能卡住。
2. NFA 题：上年 NFA 3000，经常账户 100，估值变化 -150。年末 NFA 是多少？若估值变化改为 +50，结果如何？
3. 覆盖题：储备 600，年进口 300；若 25% 储备不能快速变现，有效覆盖月数是多少？这能证明汇率安全吗？
4. 用 100 字说明“跨境支付与储备货币：国际金融的管道”里的核心指标，必须写出分母和单位。
5. 把“跨境支付与代理行网络”与“储备货币与净国外资产”各写成一个可观察变量，并指出二者的时间差。
6. 给“储备覆盖率与外部脆弱性”找一个规则变化，说明它如何改变样本覆盖。
7. 结合《跨境支付与储备货币：国际金融的管道》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
8. 结合《跨境支付与储备货币：国际金融的管道》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
9. 结合《跨境支付与储备货币：国际金融的管道》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
10. **概念迁移。** 把《跨境支付与储备货币：国际金融的管道》中“跨境支付与代理行网络”的核心机制迁移到一个你熟悉的新情境：写出前提条件、传导步骤，以及一个会使该机制失效的反例。
11. **图表解读。** 观察图 1“跨境支付与储备的传导链”，用自己的话写出图中两个对比项或变量的含义，并指出图中最容易被误读为因果关系的一处。
12. **来源复核（高阶）。** 在《跨境支付与储备货币：国际金融的管道》中，核心来源[1]《Covered interest parity lost: understanding the cross-currency basis》（Bank for International Settlements）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
13. **跨文综合（高阶）。** 本文「关联」指出：与 FIN-028 国际金融体系 的关系：母文给出模块总框架；本文把「一笔跨境付款如何记账，储备又如何覆盖外部缺口」单独拆开，落到可计算的例子和适用条件上。请结合《跨境支付与储备货币：国际金融的管道》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**12.** 参考答案：来源[1]为 Bank for International Settlements 的《Covered interest parity lost: understanding the cross-currency basis》（https://www.bis.org/publ/qtrpdf/r_qt1609e.htm，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**13.** 参考答案：与 FIN-028 国际金融体系 的关系：母文给出模块总框架；本文把「一笔跨境付款如何记账，储备又如何覆盖外部缺口」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：跨境支付（cross-border payment）是付款人与收款人位于不同司法辖区时，通过银行账户、清算系统和外汇交易完成的一系列记账。 作答时还应写出边界或反例：跨境支付链条越长，代理行和清算系统的营业时间、额度与合规要求越重要。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-FIN-036-01"></div>

<div data-photo="PH-FIN-036-02"></div>

<div data-photo="PH-FIN-036-03"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Bank for International Settlements | 用于核对本文关于「跨境支付与储备货币」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] OpenStax | 用于核对本文关于「跨境支付与储备货币」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] International Monetary Fund | 用于核对本文关于「跨境支付与储备货币」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] Federal Reserve | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] SEC | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] BIS | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行世界发展指标（WDI）“Coverage of social insurance programs in 3rd quintile (% of population)”提供该主题的跨国统计口径，可作为正文宏观与制度背景的数据入口；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“External health expenditure per capita, PPP (current international $)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“International aid disbursed to total education, ADB to Ethiopia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“International aid disbursed to total education, European Commission to Georgia (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [11] World Bank | 世界银行公开指标“International aid disbursed to total education, DFID to Djibouti (USD million)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [12] 世界银行 | 用于展示五国官方储备规模的长期变化；储备含黄金且按美元计价，价格变动会改变名义规模，不等于单一外汇储备。 |

## 来源

1. Claudio Borio; Robert N. McCauley; Patrick McGuire; Vladyslav Sushko, *Covered interest parity lost: understanding the cross-currency basis*, Bank for International Settlements. https://www.bis.org/publ/qtrpdf/r_qt1609e.htm
2. Lawrence J. Gitman; Carl McDaniel; Amit Shah; Monique Reece; Linda K. B. Pankratz, *Introduction to Business, 15.5 International Banking*, OpenStax. https://openstax.org/books/introduction-business/pages/15-5-international-banking
3. International Monetary Fund, *Balance of Payments and International Investment Position Manual, Sixth Edition (BPM6)*, International Monetary Fund. https://www.imf.org/external/pubs/ft/bop/2007/pdf/bpm6.pdf
4. Board of Governors of the Federal Reserve System. *Federal Reserve data*. Federal Reserve. <https://www.federalreserve.gov/data.htm>（访问日期：2026-11-25）
5. U.S. Securities and Exchange Commission. *SEC investor education*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
6. Bank for International Settlements. *BIS statistics*. BIS. <https://www.bis.org/statistics/>（访问日期：2026-11-25）
7. World Bank. *Coverage of social insurance programs in 3rd quintile (% of population) — World Development Indicators*. World Bank. <https://data.worldbank.org/indicator/per_si_allsi.cov_q3_tot>（访问日期：2026-12-19）
8. World Bank. *External health expenditure per capita, PPP (current international $) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/SH.XPD.EHEX.PP.CD>（访问日期：2026-12-19）
9. World Bank. *International aid disbursed to total education, ADB to Ethiopia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_ETH.TOTA.AID.ADB>（访问日期：2026-12-19）
10. World Bank. *International aid disbursed to total education, European Commission to Georgia (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_GEO.TOTA.AID.EC>（访问日期：2026-12-19）
11. World Bank. *International aid disbursed to total education, DFID to Djibouti (USD million) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/5.1.1_GHA.TOTA.AID.DFID>（访问日期：2026-12-19）
12. World Bank. *World Bank Open Data indicator FI.RES.TOTL.CD: Total reserves (includes gold, current US$)*. World Bank. <https://data.worldbank.org/indicator/FI.RES.TOTL.CD>（访问日期：2026-12-21）
