---
name: "appstore-aso-marketing"
description: "App Store 营销优化（ASO）：关键词三层布局与多 locale 矩阵、截图/图标/主视觉图与 Asset Library、站外供流、A/B 测试和 Apple Ads 投放，以及立项前的市场结构验证。当用户要求 ASO 诊断、改 App 标题/副标题/关键词、优化截图或图标、制定投放顺序或判断新 App 切口时使用。"
compatibility: "需要联网查证 App Store / Apple Ads 官方资料；Astro、Sensor Tower 为可选第三方工具，需各自账号，无账号时用公开数据替代。"
license: Apache-2.0
---

# 🍎 App Store 营销优化（ASO）

> 目的市场是 App Store，所以机制、官方能力、主流工具都要用上，不做抽象化。
> 核心公式：**自然流量 = 被索引 × 排得上 × 愿下载**。三项是乘法，最弱一项决定总量。

## 何时用

- 要给某个 App 做 ASO 诊断 / 写标题、副标题、关键词字段
- 要改截图、图标、主视觉图，或规划素材迭代
- 要决定 Apple Ads 什么时候开、怎么开、预算顺序
- 新 App 立项前要判断这个切口能不能做

不覆盖：Android 商店、非 Apple 渠道的付费投放、商标 / 法务审查。遇到这些需求直接说明超出本技能范围。

## 快速路由（先判任务类型，再决定读哪几份）

| 任务 | 走哪些步骤 | 先读 |
|---|---|---|
| 新 App / 新切口立项 | 0 → 1；结论「做」后再继续 | [市场结构验证](references/market-validation.md) |
| ASO 诊断 / 改标题、副标题、关键词 | 0 → 2 → 7；素材或转化有疑问再走 3、5 | [关键词布局](references/keyword-layout.md) |
| 改截图 / 图标 / 头图 | 0 → 3 → 5 → 7 | [素材机制](references/store-mechanics.md)、[转化与投放](references/conversion-and-ads.md) |
| 准备投 Apple Ads | 0 → 5 → 6 → 7；先核对第 2–4 步的前置条件 | [转化与投放](references/conversion-and-ads.md)、[站外供流](references/offstore-supply.md) |
| 站外流量 / 冷启动 | 0 → 4 → 7 | [站外供流](references/offstore-supply.md) |

- **全量审计**才按 0 → 7 全走；**单点任务**只走相关步骤，并在产出里列出「未覆盖的步骤 / 对结论的影响 / 待补数据」。
- 用户没给输入时先做第 0 步；缺的项标「待采集」或「跳过」，不要编造。

## 通用硬规则

1. **不编造数据**：每个数字都要有「来源 + 采集日期」；拿不到就写「待采集」。经验阈值要标「经验值，按类目校准」。
2. **官方与经验分开**：WWDC / App Store Connect 的官方能力才写「官方」；US Matrix、截图文字索引、转化 <10% 重做等按「待验证」写（见文末可信度分层）。
3. **元数据必须与 App 功能强相关**：不为凑量堆无关词或竞品商标，可能触发 App Review 的元数据合规风险。
4. **建议要可验证**：每条动作带验证指标与复核日期；没有指标的建议不算完成。

## 先定位：哪一层最弱

用最近 4 周的 App Store Connect 数据（曝光 → 产品页浏览 → 下载）判断，不要凭感觉：

| 症状 | 最弱一层 | 先做什么 |
|---|---|---|
| 搜索曝光少 / 关键词覆盖窄 | 被索引 | 第 2 步关键词布局；必要时补第 4 步站外供流 |
| 有曝光，但点进产品页的人少 | 搜索结果吸引力 | 第 3 步：搜索结果主视觉 / 图标 / 标题 |
| 产品页浏览尚可，下载少 | 愿下载 | 第 3 步截图与卖点；第 5 步 PPO 测试 |
| 排名有了，但自然量增长停滞 | 排名 / 供流 | 第 4 步站外供流；第 6 步再考虑 Apple Ads |

> 没有后台数据就先列「待采集」，不要把假设当诊断。判不准时，从第 2 步建立基线。

## 产物清单

| 产物 | 模板 |
|---|---|
| ASO 审计表（现状 → 诊断 → 动作） | [assets/aso-audit-template.md](assets/aso-audit-template.md) |
| 关键词分层表（标题/副标题/关键词字段/locale 矩阵） | [assets/aso-audit-template.md](assets/aso-audit-template.md) |
| 素材迭代计划（截图/图标/头图 + 送审批次） | [assets/aso-audit-template.md](assets/aso-audit-template.md) |

> 不确定怎么填？先看 [examples/example-audit.md](examples/example-audit.md)（虚构示意数据，仅示范格式）。结论必须来自本次采集的数据。

---

## 流程（全量审计按 0 → 7 执行）

### 0. 收齐输入
- App 名称、类目、目标市场（国家/语言）、线上版本
- 当前标题 / 副标题 / 关键词字段 / 截图与图标
- 漏斗数据：近 4 周曝光、产品页浏览、下载、转化率（产品页浏览→下载）、自然量占比
- 已知竞品 3–5 个

**完成标准**：以上为空或"不知道"的项全部列出，并标注是"待采集"还是"跳过"。

### 1. 选题层：市场结构验证（新 App / 新切口必做）

在写代码或改元数据之前做，成本为零。方法见 [references/market-validation.md](references/market-validation.md)：
- 用 Astro 查竞品关键词，记录**热度（约 20+ 起）与难度（约 60- 以内）**（经验值，按类目校准）
- 用 Sensor Tower 看利基收入的**分散度**
- **若 80% 收入集中在单一 App → 倾向放弃这个切口**（经验阈值，不是官方规则）
- 没有 Astro / Sensor Tower 账号：改用 App Store 搜索联想、竞品评论与公开榜单等可验证数据，并注明来源与采集日期（见 reference 的替代方案）

**完成标准**：给出「做 / 不做 / 换更窄切口」结论 + 依据的数据点 + 来源和采集日期。

### 2. 索引层：关键词三层布局

规则见 [references/keyword-layout.md](references/keyword-layout.md)：
- 权重档：**标题 > 副标题 > 关键词字段**，不在同一档，别把最值钱的词埋在字段里
- 字段内**不重复已出现在标题/副标题里的词**（省字数）
- 选市场 ≥ 选词：不同区域成本/竞争差异大（如巴西套利），先选市场再选词
- **US Matrix（待验证，非 Apple 官方机制）**：多个 locale（约 9 个）交叉填写英语词，观察是否带动美区排名；需实测，不可当保证
- 截图/视频里的文字**写进目标词**（见第 3 步；截图文字是否参与索引属开发者观察，未获 Apple 官方确认）

**完成标准**：每个目标市场一份分层表，词有热度/难度记录，无跨字段重复。

### 3. 素材层：把素材做成索引 + 转化界面

规则见 [references/store-mechanics.md](references/store-mechanics.md) 与 [references/conversion-and-ads.md](references/conversion-and-ads.md)：
- 官方能力：产品页 Header 区、搜索结果可换**自定义主视觉图/视频**、**Asset Library**（素材独立送审，过审后可在 Header / 搜索结果中免再次审核替换，支持 App Store Connect API 自动化）
- 官方测试与定向工具：**Product Page Optimization（PPO）**、**Custom Product Pages**（见第 5 步）
- 截图文案写目标词 + 写清楚"凭什么下载"（差异化卖点）
- **截图文字参与索引**是开发者观察、苹果未官方承认——按它布局，但别当成保证

**完成标准**：一版新素材（截图×N / 图标 / 头图），每张标注承载的目标词与卖点，并说明送审路径。

### 4. 排名层：站外持续供流

规则见 [references/offstore-supply.md](references/offstore-supply.md)：
- 排名的动力是**持续的站外下载速度**，不是一次性元数据优化
- 主力渠道：**SEO 独立站**——用内容接搜索需求再导到 App Store；**几个月不见效是常态**
- 零预算：换量网络（展示位换展示位），如 Kickstart Exchange
- 元数据只决定"识别"，外部流量决定"爬升"

**完成标准**：列出渠道、内容主题、起步动作与预期见效周期（以月计）。

### 5. 转化层：A/B 测试

规则见 [references/conversion-and-ads.md](references/conversion-and-ads.md)：
- 官方工具：**Product Page Optimization（PPO）**做产品页 A/B（图标 / 截图 / 预览视频）；**Custom Product Pages**按搜索词或渠道定制素材
- 测**截图**与**图标**（转化主要来源）
- 转化率不达标 → **重做素材**，不是加预算（参考阈值：产品页转化 < 10% 即重做，属经验值，需按类目校准）
- 一次只改一变量，记录基线

**完成标准**：测试计划（变量/假设/期数/停止条件）+ 当前基线数值。

### 6. 投放层：Apple Ads 顺序

规则见 [references/conversion-and-ads.md](references/conversion-and-ads.md)：
- **ASO 做完再开 Ads**：元数据与素材没修好就投放，是放大漏洞
- 新账户可留意一次性促销额度（约 **$100**，仅限符合条件的新账户，地区与时间以 Apple Ads 官方条款为准）
- 先跑 **broad** 后 **exact**（先探词再收口）——策略经验，不是 Apple 官方规则
- 预算服从已验证转化率，不服从"想加速"

**完成标准**：投放前置条件逐条打勾，broad/exact 启动顺序与观察指标写明。

### 7. 复核与记录

- 结果指标按周记录：排名、关键词覆盖、产品页转化、下载量、投放 ROAS
- 数字口径与来源写清楚（自测 / 工具 / 第三方）
- 若引用外部经验数据，标注"单源自述、未核验"，只读量级不读数字
- 用 [assets/aso-audit-template.md](assets/aso-audit-template.md) 填表；不确定格式先看 [examples/example-audit.md](examples/example-audit.md)（虚构示意）

**完成标准**：审计表填完，含下一次复核日期。

---

## 可信度分层（引用时必看）

| 层级 | 内容 | 用法 |
|---|---|---|
| 官方 / 结构性 | WWDC 官方能力（Header、自定义主视觉图、Asset Library、API、PPO、Custom Product Pages）；Apple Ads 促销额度（仅限符合条件的新账户，以官方条款为准） | 可直接依赖；引用前核对官方来源与日期 |
| 机制合理 | 关键词分层、市场分散度筛选、A/B 先于投放、站外供流 | 可作默认动作 |
| 观察推断 | 截图文字参与索引、转化 <10% 重做、热度 20+/难度 60-、80% 收入集中即放弃、US Matrix 多 locale 交叉填词、Apple Ads 先 broad 后 exact | 参考值，需实测校准；不可写成硬规则 |
| 单源自述 | 具体排名涨幅、收入、MRR、样本量 | 只读量级，不引用数字 |

> 利益披露：文中工具（Everank、AppSprint ASO）为作者自家产品，机制可参考，结论要打折。
>
> 官方能力依据：Apple WWDC26《Enhance your presence on the App Store》<https://developer.apple.com/videos/play/wwdc2026/205/>（核对日期：2026-12-17）。Apple 能力与促销条款会更新，引用前请重新核对。
