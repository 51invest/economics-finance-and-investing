---
lang: zh-CN
title: 策略的收益来源：beta、因子与容量
slug: strategy-return-sources-beta-factors-capacity
summary: >-
  任何策略的收益都可以拆成市场 beta、可识别因子、真正的 alpha
  和运气。把收益来源拆开，才能判断它是否可复制、是否会被容量和费用吃掉；高收益不等于高能力。
---


## 定义

**收益归因**（return attribution）是把策略收益拆成可解释来源的过程。最基础的三层是：市场 beta、风格或因子暴露、残差 alpha[1]。**beta** 衡量策略对市场波动的敏感度；**因子** 是规模、价值、盈利、投资、动量等系统性暴露；**alpha** 是扣掉这些暴露后仍无法解释的部分。

## 直觉

把策略想成一家餐厅：beta 是“整条街的客流”，因子是“这条街的口味偏好”，alpha 是“这家店自己的手艺”。客流好时所有店都赚钱，不能证明厨师厉害；只有把街区和口味的影响扣掉，剩下的才是手艺。容量则像餐厅座位：客人再多，出品和服务就跟不上；对冲基金的容量与披露问题也属于这一类[3]。

## 正式表达

对策略超额收益做多因子回归：

$$
R_p - R_f = \alpha + \beta (R_m - R_f) + \sum_k \beta_k F_k + \varepsilon
$$

其中 \(R_p\) 是策略收益，\(R_f\) 是无风险利率，\(F_k\) 是因子收益，\(\varepsilon\) 是残差。若 \(\alpha\) 显著为正，且在不同样本期和不同市场环境下稳定，才可能是能力；若 \(\alpha\) 不显著但因子暴露很高，策略更像“包装过的 beta”[2]。

## 适用条件

第一，因子定义与数据口径一致；第二，样本期覆盖不同市场环境；第三，交易成本与费用已扣除；第四，容量约束已纳入；第五，基准选择合理；第六，多重检验已校正。缺一项，alpha 就可能只是数据挖掘或风险暴露。

## 例子

假设市场超额收益 6%，策略 beta 1.2，价值因子暴露 0.3、因子收益 4%，alpha 2%，无风险 2%。则预期总收益约为 \(2\% + 1.2 \times 6\% + 0.3 \times 4\% + 2\% = 11.2\%\)。其中 7.2 个百分点来自市场 beta，1.2 个百分点来自价值因子，2 个百分点才是 alpha。

## 常见误解

第一，“高收益就是高 alpha”：可能只是高 beta 或小盘暴露。第二，“回测漂亮就能实盘”：容量、换手和拥挤会改变收益。第三，“因子越多越准”：过拟合和共线性会制造假 alpha。第四，“alpha 稳定不变”：策略被复制后，alpha 会衰减。

## 图表

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-1-title fig-inv-031-1-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-1-title">策略收益的三层拆分</title>
    <desc id="fig-inv-031-1-desc">市场 beta 7.2%，因子暴露 1.2%，残差 alpha 2%。市场超额 6%、beta 1.2 时贡献 7.2%；价值因子 0.3×4% 贡献 1.2%；alpha 2%。单位：百分比，数字为教学假设。 教学机制图。</desc>
    <rect x="14" y="38" width="432" height="32" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="59" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">Rp-Rf=α+β(Rm-Rf)+ΣβkFk+ε</text>
    <rect x="14" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="26" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">市场 beta</text>
    <text x="26" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">7.2%</text>
    <text x="26" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">跟随市场</text>
    <text x="26" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">暴露</text>
    <rect x="164" y="82" width="132" height="92" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="176" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">因子暴露</text>
    <text x="176" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">1.2%</text>
    <text x="176" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">价值/规模</text>
    <text x="176" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">风格</text>
    <rect x="314" y="82" width="132" height="92" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="326" y="104" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">残差 alpha</text>
    <text x="326" y="128" font-size="12" font-weight="700" fill="var(--accent)" font-family="inherit">2%</text>
    <text x="326" y="148" font-size="9.2" fill="var(--muted)" font-family="inherit">无法解释</text>
    <text x="326" y="164" font-size="9.2" fill="var(--muted)" font-family="inherit">能力</text>
    <line x1="146" y1="128" x2="164" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <line x1="296" y1="128" x2="314" y2="128" stroke="var(--border)" stroke-width="1.5"></line>
    <rect x="14" y="190" width="432" height="82" rx="8" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="214" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">先扣 beta 和因子，剩下的才是 alpha</text>
    <text x="28" y="236" font-size="9.6" fill="var(--muted)" font-family="inherit">市场超额 6%、beta 1.2 时贡献 7.2%；价值因子 0.3×4% 贡献 1.2%；alpha 2%</text>
    <text x="28" y="256" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 1：市场 beta 7.2%，因子暴露 1.2%，残差 alpha 2%。市场超额 6%、beta 1.2 时贡献 7.2%；价值因子 0.3×4% 贡献 1.2%；alpha 2%。单位：百分比，数字为教学假设。 教学机制图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-2-title fig-inv-031-2-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-2-title">策略收益归因算例</title>
    <desc id="fig-inv-031-2-desc">策略收益归因算例。高 beta 策略：beta 1.5，alpha 0%，总收益 11%；高 alpha 策略：Beta 0.8，Alpha 4%，Total 10.8%。两种策略总收益接近，但来源不同；高 beta 更依赖市场，高 alpha 更依赖能力。单位：百分比，数字为教学假设。 数字为教学假设。</desc>
    <rect x="14" y="36" width="432" height="34" rx="7" fill="var(--surface-2)" stroke="var(--border)"></rect>
    <text x="28" y="57" font-size="10" font-weight="650" fill="var(--text)" font-family="inherit">2%+1.2×6%+0.3×4%+2%=11.2%</text>
    <rect x="14" y="86" width="204" height="132" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">高 beta 策略</text>
    <text x="26" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">beta</text>
    <text x="206" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">1.5</text>
    <text x="26" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">alpha</text>
    <text x="206" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0%</text>
    <text x="26" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">总收益</text>
    <text x="206" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">11%</text>
    <rect x="242" y="86" width="204" height="132" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="109" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">高 alpha 策略</text>
    <text x="254" y="135" font-size="9.4" fill="var(--muted)" font-family="inherit">beta</text>
    <text x="434" y="135" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">0.8</text>
    <text x="254" y="163" font-size="9.4" fill="var(--muted)" font-family="inherit">alpha</text>
    <text x="434" y="163" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">4%</text>
    <text x="254" y="191" font-size="9.4" fill="var(--muted)" font-family="inherit">总收益</text>
    <text x="434" y="191" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">10.8%</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">两种策略总收益接近，但来源不同；高 beta 更依赖市场，高 alpha 更依赖能力</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：百分比，数字为教学假设</text>
  </svg>
  <figcaption>图 2：策略收益归因算例。高 beta 策略：beta 1.5，alpha 0%，总收益 11%；高 alpha 策略：Beta 0.8，Alpha 4%，Total 10.8%。两种策略总收益接近，但来源不同；高 beta 更依赖市场，高 alpha 更依赖能力。单位：百分比，数字为教学假设。 数字为教学假设。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-3-title fig-inv-031-3-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-3-title">beta 与 alpha 的风险特征对比</title>
    <desc id="fig-inv-031-3-desc">beta 与 alpha 的风险特征对比。beta：来源 市场，容量 大，衰减 随市场；alpha：来源 选股/交易，容量 小，衰减 被复制后衰减。beta 容易复制、容量大；alpha 容量小、衰减快；两者不能混为一谈。单位：定性对比，数字为教学假设。 教学对比图。</desc>
    <rect x="14" y="38" width="204" height="172" rx="8" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="28" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">beta</text>
    <text x="26" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">来源</text>
    <text x="206" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">市场</text>
    <text x="26" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">容量</text>
    <text x="206" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">大</text>
    <text x="26" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">衰减</text>
    <text x="206" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">随市场</text>
    <rect x="242" y="38" width="204" height="172" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="256" y="61" font-size="10.2" font-weight="650" fill="var(--text)" font-family="inherit">alpha</text>
    <text x="254" y="88" font-size="9.4" fill="var(--muted)" font-family="inherit">来源</text>
    <text x="434" y="88" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">选股/交易</text>
    <text x="254" y="116" font-size="9.4" fill="var(--muted)" font-family="inherit">容量</text>
    <text x="434" y="116" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">小</text>
    <text x="254" y="144" font-size="9.4" fill="var(--muted)" font-family="inherit">衰减</text>
    <text x="434" y="144" text-anchor="end" font-size="9.6" font-weight="650" fill="var(--text)" font-family="inherit">被复制后衰减</text>
    <text x="28" y="240" font-size="9.6" fill="var(--muted)" font-family="inherit">beta 容易复制、容量大；alpha 容量小、衰减快；两者不能混为一谈</text>
    <text x="28" y="262" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：定性对比，数字为教学假设</text>
  </svg>
  <figcaption>图 3：beta 与 alpha 的风险特征对比。beta：来源 市场，容量 大，衰减 随市场；alpha：来源 选股/交易，容量 小，衰减 被复制后衰减。beta 容易复制、容量大；alpha 容量小、衰减快；两者不能混为一谈。单位：定性对比，数字为教学假设。 教学对比图。</figcaption>
</figure>

<figure>
  <svg role="img" aria-labelledby="fig-inv-031-4-title fig-inv-031-4-desc" viewBox="0 0 460 300" width="100%">
    <title id="fig-inv-031-4-title">策略归因适用的 6 个条件</title>
    <desc id="fig-inv-031-4-desc">策略归因适用的 6 个条件。因子定义一致；样本覆盖；费用已扣；容量纳入；基准合理；多重检验校正。6 项缺一，alpha 就可能只是风险暴露或数据挖掘；是否可信取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</desc>
    <text x="28" y="36" font-size="10.5" font-weight="650" fill="var(--text)" font-family="inherit">先核对因子、样本、费用与容量</text>
    <rect x="14" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="24" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">因子定义一致</text>
    <text x="24" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">数据与口径</text>
    <rect x="242" y="52" width="204" height="52" rx="7" fill="var(--accent-soft)" stroke="var(--accent)"></rect>
    <text x="252" y="72" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">样本覆盖</text>
    <text x="252" y="89" font-size="9.2" fill="var(--muted)" font-family="inherit">牛熊与利率</text>
    <rect x="14" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">费用已扣</text>
    <text x="24" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">管理+交易</text>
    <rect x="242" y="110" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="130" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">容量纳入</text>
    <text x="252" y="147" font-size="9.2" fill="var(--muted)" font-family="inherit">规模与换手</text>
    <rect x="14" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="24" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">基准合理</text>
    <text x="24" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">风格匹配</text>
    <rect x="242" y="168" width="204" height="52" rx="7" fill="var(--surface)" stroke="var(--border)"></rect>
    <text x="252" y="188" font-size="9.8" font-weight="650" fill="var(--text)" font-family="inherit">多重检验校正</text>
    <text x="252" y="205" font-size="9.2" fill="var(--muted)" font-family="inherit">数据挖掘</text>
    <text x="28" y="248" font-size="9.6" fill="var(--muted)" font-family="inherit">6 项缺一，alpha 就可能只是风险暴露或数据挖掘；是否可信取决于这些条件</text>
    <text x="28" y="270" font-size="9.6" fill="var(--muted)" font-family="inherit">单位：条件清单，数字为教学假设</text>
  </svg>
  <figcaption>图 4：策略归因适用的 6 个条件。因子定义一致；样本覆盖；费用已扣；容量纳入；基准合理；多重检验校正。6 项缺一，alpha 就可能只是风险暴露或数据挖掘；是否可信取决于这些条件。单位：条件清单，数字为教学假设。 这些条件决定方法是否适用。</figcaption>
</figure>

## 深化：容量、换手与费用怎样吃掉 alpha

收益归因的最后一层不是“alpha 有多少”，而是“扣掉容量和费用后还剩多少”。**容量**是策略在不显著恶化收益的前提下能管理的资金规模；它由市场流动性、换手率、持仓集中度和市场冲击决定。

一个粗略的容量估算：某股票日均成交额 5 亿元，策略愿意参与 10% 的成交，组合年换手 200%，则单只股票可支持 `5×10%/200% = 0.25 亿元` 的持仓；若组合持有 40 只类似股票，容量约 10 亿元。超过这个规模，交易冲击和滑点会迅速上升。

**市场冲击**与交易规模非线性相关：小额交易按买卖价差付费，大额交易会推动价格。若策略每天交易组合的 1%，冲击成本可能 10 个基点；若每天交易 10%，冲击可能 100 个基点以上。高换手策略的容量通常更低，因为每年要多次支付冲击成本。

**费用**包括管理费、业绩提成、托管、审计和交易成本。2% 管理费加 20% 业绩提成，在毛收益 10% 时，投资者净收益约 `10%−2%−0.2×(10%−2%)=6.4%`；若毛收益只有 6%，净收益约 3.2%，一半以上被费用吃掉。费用对 alpha 的侵蚀是非线性的：收益越低，费用占比越高。

**alpha 衰减**来自竞争和拥挤。一个新因子被发现后，资金流入会压低溢价；若策略容量小、换手低，衰减慢；若容量大、公开度高，衰减快。归因报告应同时披露毛 alpha、净 alpha、容量利用率和费用率，否则“高 alpha”可能只是小规模样本的幻觉[2][3]。

**样本偏差**会让 alpha 看起来更高。回测常剔除已退市股票、只保留存活样本，或只报告成功策略；**幸存者偏差**和**回填偏差**会把失败者的负收益从样本中抹掉，剩下的平均收益自然偏高。若基金数据库只收录仍在运营的产品，历史业绩的分布就被截断。归因前要问：样本里有没有已经消失的账户、产品和策略？样本口径应在事前锁定，不能因为剔除后结果更漂亮就临时调整。

**因子定义会漂移。** 价值、质量、动量的具体构造（账面市值比、毛利率、12 个月动量）在不同数据商之间不一致；换一套定义，因子暴露和 alpha 都会变。报告要写明因子来源、构造方法和更新频率，不能把“某因子”当成固定不变的实体。

**归因的频率要与考核周期匹配。** 日频归因噪声大，月频或季频更稳定；但频率越低，样本越少，统计显著性越弱。若用三年数据判断一个季频策略，只有 12 个观测，结论很容易是噪声。归因报告应同时给出频率、样本长度和置信区间[1][2][3]。

**归因报告要区分毛与净。** 同一个策略，毛 alpha 可能 4%，扣掉管理费、交易成本和冲击后净 alpha 只有 1%；投资者拿到的是净收益，不是归因表上的毛数字。报告口径应固定并连续更新，避免每期换算法导致结果不可比。口径变化后历史归因不可直接比较，必须按新口径重算全部期间，并披露差异。

### 决策单：beta 与因子暴露、alpha、运气与样本、容量、换手与拥挤 怎么放进同一张表

这张组合单先写约束，不写观点。读《策略的收益来源：beta、因子与容量》时先问：组合的负债、期限、税基和可交易范围是什么？“beta 与因子暴露”和“alpha、运气与样本”在哪个账户、哪一段期限里比较？这是概念文，先把定义和边界钉住，不急着找政策结论。

先写beta 与因子暴露的口径：总收益还是价格收益、税前还是税后、本币还是外币？“把相关关系当成因果关系”多半是把不同账户、不同期限的收益放在一张表上；先统一币种、费用和再平衡频率，再谈优劣。

接着写alpha、运气与样本与容量、换手与拥挤的关系：风险预算、相关性、流动性和交易成本各改变多少，最后落到组合的哪一项？若某一环只是假设，就在表里标出来，不要把它写成已实现的事实。

INV-031｜然后把正文组合算例放回同一张表：先抄下币种、费用、再平衡频率和原始数值，按同一口径复算一次，再改一个参数看结果是否翻转。若结果只在某个假设下成立，就把这个假设写在表头；换了假设就翻转的结论，只能作为情景，不能作为配置依据。

INV-031｜最后写反证：若相关性上升、流动性变差、税后收益被费用吃掉，beta 与因子暴露的优势是否还在？把翻转条件写进组合单，才知道什么时候应该减仓、换仓或什么都不做。

INV-031｜再把负债和期限放进来。长期负债配短久期资产、浮动负债配固定收益，都会让“平均收益”在某个时点失效；组合单要写现金流到期表，不能只写预期收益和波动率。

INV-031｜如果只能保留一行，就保留容量、换手与拥挤的再平衡规则：什么信号触发、多久检查一次、交易成本上限是多少。其余解释可以压缩，这一行不能省；它决定这套配置能不能被持续执行。

INV-031｜这张单子不是一次性作业。每读到一个新数字，就回到“beta 与因子暴露”或“容量、换手与拥挤”那一格，确认它改变的是口径、机制还是边界；如果只改变叙事，不改变可观察结果，就不要把它塞进结论。

INV-031｜存档时把《策略的收益来源：beta、因子与容量》的“beta 与因子暴露”与“容量、换手与拥挤”表头写全：日期、数据版本、来源链接各占一行；下一次出现新数据时，先改哪一格、先删哪一句，按这张表逐项核对。没有这一行，复盘会变成重新讲一遍故事；有了它，下一次判断才有起点。

INV-031｜来源怎么用：完整出处见文末来源。这条来自Kenneth R. French，只支撑方法或口径，不构成投资建议。引用时把作者、标题、年份和访问日期写全，别把历史示例当成未来收益。

## 关联

- 继续读：价值与成长风格：估值、久期与风格轮动（INV-071）。
- 与 **INV-025 投资策略** 的关系：母文给出模块总框架；本文把「如何把 beta、因子与 alpha 分开，并判断容量约束」单独拆开，落到可计算的例子和适用条件上。
- 与 **INV-006 宏观情景分析** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「如何把 beta、因子与 alpha 分开，并判断容量约束」。
- 与 **INV-020 对冲的目的与代价** 的关系：同站相邻主题，提供背景或对照；本文不重复它的重点，而聚焦「如何把 beta、因子与 alpha 分开，并判断容量约束」。
- 背景入口：[5][6] 只用于查找同主题的官方数据与规则，不替代正文证据。

## 练习

1. 归因题：市场超额 6%、beta 1.2、alpha 2%、无风险 2%。预期总收益是多少？其中多少来自 beta？
2. 容量题：一个策略容量 10 亿元，规模升到 50 亿元后换手成本上升。收益会怎样变化？
3. 条件题：列出判断 alpha 是否真实的三项条件，并说明每项需要什么证据。
4. 费用题：毛收益 8%、管理费 2%、业绩提成 20%，投资者净收益约多少？
5. 容量题：日均成交 4 亿元、参与率 10%、年换手 250%，单只股票支持多少持仓？40 只股票的容量约多少？
6. 用 100 字说明“策略的收益来源：beta、因子与容量”里的核心指标，必须写出分母和单位。
7. 把“beta 与因子暴露”与“alpha、运气与样本”各写成一个可观察变量，并指出二者的时间差。
8. 给“容量、换手与拥挤”找一个规则变化，说明它如何改变样本覆盖。
9. 结合《策略的收益来源：beta、因子与容量》：用本文的方法做一次反事实：只改变一个变量，其他条件保持不变。
10. 结合《策略的收益来源：beta、因子与容量》：如果换一个独立来源，哪一个数量级最可能变化？为什么？
11. 结合《策略的收益来源：beta、因子与容量》：写一条可证伪判断，包含观察信号、等待时间和复核指标。
12. **回源核对。** 回到来源[1]《Description of Fama/French 5 Factors (2x3)》，找出正文关于“beta 与因子暴露”的一项可核查事实，记录该来源的发布日期与口径；若这项数字随后被修订，指出《策略的收益来源：beta、因子与容量》中哪一个结论需要重写。
13. **三句话解释。** 用不超过三句话向没有背景知识的读者解释《策略的收益来源：beta、因子与容量》的核心结论，必须包含一个限制条件，且不能使用未定义的术语。
14. **来源复核（高阶）。** 在《策略的收益来源：beta、因子与容量》中，核心来源[1]《Description of Fama/French 5 Factors (2x3)》（Dartmouth College, Tuck School of Busin…）支持正文的哪项主张？请写出该主张，并给出两条核对来源时效与口径的检查步骤。
15. **跨文综合（高阶）。** 本文「关联」指出：与 INV-025 投资策略 的关系：母文给出模块总框架；本文把「如何把 beta、因子与 alpha 分开，并判断容量约束」单独拆开，落到可计算的例子和适用条件上。请结合《策略的收益来源：beta、因子与容量》的核心概念解释这一关联，并写出本文与其中一篇相关文章在问题、证据或边界上的一个区别。

<details>
<summary>参考答案</summary>

**14.** 参考答案：来源[1]为 Dartmouth College, Tuck School of Business 的《Description of Fama/French 5 Factors (2x3)》（https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html，访问日期 2026-11-24），登记为核心来源；其支持的主张见「主张与来源核对表」[1] 行，作答时须用自己的话写出该行主张，并说明它属于定义、统计口径还是制度背景。时效与口径检查可写：① 核对访问日期与正文引用的统计期或条款版本是否一致；② 回到来源页确认指标代码、单位或条款口径未被更新，若有更新则按「主张与来源核对表」重核对应主张。

**15.** 参考答案：与 INV-025 投资策略 的关系：母文给出模块总框架；本文把「如何把 beta、因子与 alpha 分开，并判断容量约束」单独拆开，落到可计算的例子和适用条件上。结合本文的核心内容：收益归因（return attribution）是把策略收益拆成可解释来源的过程。 作答时还应写出边界或反例：第一，因子定义与数据口径一致；第二，样本期覆盖不同市场环境；第三，交易成本与费用已扣除；第四，容量约束已纳入；第五，基准选择合理；第六，多重检验已校正。 与相关文章的区别可落在研究对象、数据或样本口径、或结论可外推的条件上；只要论点与正文一致即可。

</details>

## 统计与制度背景

本主题的官方统计口径与制度背景可参见[4]。这些页面用于核对概念边界与数据入口，不替代正文中带日期的具体数字。

## 资料照片与档案图像

以下照片用于补充实物、机构或历史背景，均来自允许商业使用与改编的开放许可来源；照片是资料补充，不替代正文中的解释图与数据。

<div data-photo="PH-INV-031-01"></div>

## 主张与来源核对表

下表把正文引用的来源与它们分别支持的主张逐条对应，便于逐项复算与核查；来源编号与文末来源清单一致，不新增来源，也不把同一来源用于它没有支持的主张。

| 来源 | 支持的主要主张 |
| --- | --- |
| [1] Dartmouth College, Tuck School of Business | 用于核对本文关于「策略收益来源」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [2] The Journal of Portfolio Management 44(1), 2017 | 用于核对本文关于「策略收益来源」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [3] U.S. Securities and Exchange Commission | 用于核对本文关于「策略收益来源」的公开概念、制度或历史背景；正文数字与算例为教学假设，不写成统计。 |
| [4] SEC | 该页提供本主题的官方统计、制度或数据入口，用作背景阅读；本篇具体数字仍以正文已有来源为准。 |
| [5] CFA Institute | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [6] FINRA | 仅作为同主题的官方数据与制度入口，供读者继续查找；正文具体数字和判断仍以原有来源为准。 |
| [7] World Bank | 世界银行公开指标“Electricity production from oil, gas and coal sources (% of total)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [8] World Bank | 世界银行公开指标“Electricity production from hydroelectric sources (% of total)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [9] World Bank | 世界银行公开指标“Electricity production from natural gas sources (% of total)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |
| [10] World Bank | 世界银行公开指标“Electricity production from nuclear sources (% of total)”提供该主题的跨国统计口径与数据入口，可作为背景核对线索；文中带日期的具体数字与判断仍以原有来源为准。 |

## 来源

1. Kenneth R. French, *Description of Fama/French 5 Factors (2x3)*, Dartmouth College, Tuck School of Business. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_5_factors_2x3.html
2. Brian Hurst, Yao Hua Ooi and Lasse Heje Pedersen, *A Century of Evidence on Trend-Following Investing*, The Journal of Portfolio Management 44(1), 2017. https://www.efficient.com/pdfs/AQR_JPM_Fall_2017_A_Century_of_Evidence.pdf
3. U.S. Securities and Exchange Commission, Office of Investor Education and Advocacy, *Investor Bulletin: Hedge Funds*, U.S. Securities and Exchange Commission. https://www.sec.gov/files/ib_hedgefunds.pdf
4. U.S. Securities and Exchange Commission. *Investor.gov*. SEC. <https://www.investor.gov/>（访问日期：2026-11-25）
5. CFA Institute. *Refresher readings*. CFA Institute. <https://www.cfainstitute.org/en/membership/professional-development/refresher-readings>（访问日期：2026-11-25）
6. FINRA. *FINRA investor education*. FINRA. <https://www.finra.org/investors>（访问日期：2026-11-25）
7. World Bank. *Electricity production from oil, gas and coal sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.FOSL.ZS>（访问日期：2026-12-19）
8. World Bank. *Electricity production from hydroelectric sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.HYRO.ZS>（访问日期：2026-12-19）
9. World Bank. *Electricity production from natural gas sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.NGAS.ZS>（访问日期：2026-12-19）
10. World Bank. *Electricity production from nuclear sources (% of total) — World Bank Open Data indicator*. World Bank. <https://data.worldbank.org/indicator/EG.ELC.NUCL.ZS>（访问日期：2026-12-19）
