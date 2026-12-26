---
name: interface-layout-design
description: UI layout, spacing & responsive design skill for web pages, apps, admin dashboards, landing pages, forms, and cards. Use when designing or redesigning interfaces or choosing grids, gutters, margins, breakpoints, 4/8px spacing tokens, density, or whitespace hierarchy; based on Apple HIG, Material 3, Fluent 2, Carbon, Atlassian & Ant Design. Not for copywriting, backend logic, pure color/illustration, or non-layout tasks. 中文触发：界面设计、排版、布局、栅格、间距、断点与响应式适配；不适用：纯文案、后端逻辑、纯配色或插画。
---

# Interface Layout Design

本 Skill 把六套主流规范收敛成一套可执行的布局决策。**先按第 1 节选轨道，再按第 2 节逐级决策**；间距只从第 3 节的 token 里取。需要算宽度、查原规范或做验收时，再读对应附录。

证据约定：六套规范的一手页面及访问日期见 [规范对照与裁决](references/standards-and-rationale.md)。正文中标「经验」的是本 Skill 为消除规范冲突而定的默认配方，不冒充任何规范的强制要求；token 表里的「典型用途」也是默认语义映射。

## 1. 设计前先判断

先写清三行：**产品类型 / 目标设备 / 信息密度**。信息不全时按默认值继续，并在交付开头注明假设，不要停下追问。

### 1.1 产品类型选布局轨道

| 产品 / 场景 | 主规范 | 采用哪条轨道 | 关键约束 |
|---|---|---|---|
| 原生 iOS / iPadOS | Apple HIG | **HIG**：按 size class 和系统 guide 布局 | 不用网页 px 断点；尊重 safe area；用 pt |
| 原生 Android / Material App | Material 3 | **M3**：自适应栅格、breakpoint、pane | 8dp 基数；用窗口宽度而非设备名判断 |
| 企业后台、数据密集型 Web | Ant Design（默认）、Carbon、Atlassian（按团队品牌栈三选一） | **Ant**：24-column；或 **Carbon**：16-column；或 **Atlassian**：12-column | 一个产品只选一种列制；整站不混用 |
| 通用网页、桌面 Web 应用 | Fluent 2 | **Web**：12-column 默认配方 | 4px 基数、8px 主节奏；断点用第 4 节 |
| 博客 / 文档等内容型产品 | Fluent 2 + Atlassian 内容宽度 | **Web**，长文正文用固定窄栏 | 控制行宽；正文 40–60 字符/行 |
| 落地页 / 营销页 | Fluent 2 | **Web**，可放宽到第 3 节的 80/96/160 | 全宽 hero 可以有；正文和 CTA 仍对齐同一容器 |

**冲突裁决**：没有单独说明时，后台以 **Ant** 为默认轨道；已有 Carbon 或 Atlassian 设计系统的组织直接沿用其轨，不重新发明一套。同一产品只用一个网格家族和一个断点家族，绝不把 24 与 16 列、Ant 与 Fluent 断点混在一起。

### 1.2 信息密度

| 密度 | 适用域 | 区块间 gap | 卡片 padding / 组内 gap | 组件间 gap | 备注 |
|---|---|---|---|---|---|
| 宽松 | 落地页、品牌页、低密度内容 | 64–80 | 24–32 / 16–24 | 16–24 | 用留白造焦点；80+ 只用于页面级 |
| 标准 | 大多数 App、通用 Web、后台 | 48–64 | 16–24 / 12–16 | 12–16 | **默认值** |
| 紧凑 | 表格、筛选器、监控面板，仅局部 | 32–48 | 12–16 / 8–12 | 8–12 | 需用户可切回；点击目标仍 ≥44pt(iOS) / 48dp(Android) |

表中数字是**经验配方**，由第 3 节 token 组合。紧凑模式不得覆盖整个产品，也不得缩小点击目标；M3 明确把 density 当作可关闭的 opt-in。默认先按标准密度，以 390×844pt 和 1440×900px 两个视口自查。

## 2. 布局决策流程

严格按 ①→⑥ 决策；后一步不推翻前一步。最后按 ⑦ 写出可交付规格。

### ① 选栅格

- HIG：**没有固定列数**。使用 `horizontal/vertical size class` 和系统 layout guide；需要对齐参考线时可用 4-column guide，但要标明是经验配置，不是 HIG 规定。
- M3：使用自适应栅格和 pane，不锁死一套全局列数；官方示例在 compact 用 4 列、foldable 用 8 列。优先决定 1/2/3 个 pane，再对齐栅格。
- 通用 Web：默认 **12-column**；12 可被 2、3、4、6 等分。
- 企业后台：Ant 默认 **24-column**；Carbon / Atlassian 团队分别用 **16 / 12-column**。选哪套就全程用它，见 [布局轨道与断点](references/layout-tracks.md)。
- 卡片只决定「跨几列」，不是每个组件都套满 12/24 列；小控件靠 spacing token，不靠网格列。

### ② 定页边距与内容最大宽度

- 页边距直接取第 4 节当前断点的 `margin`；移动端 compact 不得沿用桌面 32px 页边距。
- 最大宽度优先用有出处的内容容器：Ant 后台内容区 **1168px**（1440 设计画布）；通用 Web **1296px（含 32px 左右边距）**；长文用 **864px（含边距）** 的 fixed-narrow 容器。
- Web 容器用 `box-sizing: border-box; width: 100%; max-width: 1296px; padding-inline: 32px; margin-inline: auto`，并在断点把 padding 换成对应的 margin token。这样 1440 时容器 1296（含 padding）、grid 内宽 1232；390 时容器 390、padding 16、内容 358。**不要再用 width 减一遍 margin，否则小屏会双扣；自动居中的剩余空间不是 token**，不要为凑它写任意 margin。
- 文本行宽 40–60 字符（M3）；Apple 也要求限制文字宽度以利阅读。标题、数据表和代码块可放宽，正文不要。

### ③ 分区块

- 先定阅读顺序与主操作，再摆放。常用顺序：顶栏 → 页面标题/说明 → 筛选或主操作 → 主内容 → 辅助内容 → 页脚。
- 只在内容关系需要时拆 pane：M3 的 **feed / list-detail / supporting pane** 是起点，不是固定模板；能用单列说清就别为了「大屏」硬拆两列。
- 一个区块只承担一个主要目的；重要的内容给更大周围留白，用 progressive disclosure 收起次要信息（HIG）。

### ④ 定区块间距

- 从第 1.2 节密度选：标准通常 **48**，宽松 **64/80**，紧凑 **32**；落地页大 band 用 **64/80/96**。
- 同级区块等距；上一级间距必须明显大于下一级。不确定时用默认梯子：**区块 48 > 组 24 > 组件 12 > 控件内 8**。
- 容器有 border / divider 时也不要免掉间距；线与留白都用来分组，但不能让两者同时过度加重。

### ⑤ 定组件间距

- 同组控件（输入框与按钮、筛选项）用 **12–16**；完全同级的卡片、重复列表项用 **16–24**，同类项必须等距。
- 顺序是：标题 → 8–12 → 正文；标题组 → 16–24 → 内容；组件 → 24 → 下一组。不要把「标题大」当作把标题与正文也拉开的理由。
- 用父级的 `gap` / Stack（Fluent 与 Carbon 的做法），不要靠给每个子项加 margin 再抵消。

### ⑥ 定组件内边距

- 紧凑控件 8–12；标准控件/卡片 16；舒适卡片 24；宽裕的营销卡可 24–32。**先定组件角色，再定 token，不按剩余像素倒推。**
- 卡片 padding 不得小于卡片内的组件 gap；常见是 padding 24、内 gap 8–12、卡片间 gap 16–24。
- 图标与文字用 4/8/12 的视觉间距；小控件有 2/6/10 的 optical token，仅用于微调，不能撑起区块。

### ⑦ 输出一张决策单

在给出方案或代码前，先写出这一小块，缺项要补齐：

```text
轨道 / 视口 / 密度：
栅格：__ columns；gutter __；页边距 __；max-width __
区块：section→section __；group→group __
组件：card gap __；card padding __；内部 gap __
文字：title→body __；body→next group __
响应式：__ 断点下如何折叠、重排或显露
证据：规范数值 / 经验配方分别是什么
```

## 3. 间距刻度表与使用规则

**统一基数 = 4**（Web 用 px，iOS 用 pt，Android 用 dp），**主节奏 = 8**。下表是全量白名单；token 名的数字就是逻辑像素值。

| Token | 值 | 优先用途（默认语义，非规范强制） | 数值依据 |
|---|---:|---|---|
| `space-0` | 0 | 紧贴边界、重置；不制造留白 | 通用 |
| `space-2` | 2 | **仅 optical**：图标笔画、徽标微调 | F, C, A |
| `space-4` | 4 | 紧凑控件 icon↔label、tag 左右内边距、细调 | F, C, A, M |
| `space-6` | 6 | **仅 optical**：小控件/图标重心校正 | F, A, M |
| `space-8` | 8 | 标准 icon↔label、label↔helper、chip 组 | F, C, A, M, An |
| `space-10` | 10 | **仅 optical**：小图标与文字对齐 | F, M |
| `space-12` | 12 | 控件内 gap、紧凑按钮竖内边距、label↔control | F, C, A, M |
| `space-16` | 16 | 标准内边距/组件 gap、移动端页边距、表格行内边距 | F, C, A, M |
| `space-20` | 20 | 较宽控件组、紧凑列表行、中等卡片 padding | F, A, M |
| `space-24` | 24 | 标准卡片 padding、卡片/组间 gap、平板及桌面页边距 | F, C, A, M |
| `space-32` | 32 | 桌面页边距、紧凑区块 gap、大卡片 padding | F, C, A, M |
| `space-40` | 40 | 大组间距、面板 padding；通常优先 32/48 | F, C, A, M |
| `space-48` | 48 | 默认区块间距、移动端落地页 band | F, C, A, M |
| `space-56` | 56 | 舒适列表/表格行高、较大内部间距 | F, M |
| `space-64` | 64 | 桌面区块间距、落地页 band | C, A, M |
| `space-80` | 80 | 落地页桌面 section、brand 页大间隔 | C, A |
| `space-96` | 96 | 落地页 hero 上下、桌面大 band | C |
| `space-160` | 160 | **仅**营销 Hero/展示页的大留白，不进产品 UI | C |

依据代号：**F** Fluent 2、**C** Carbon、**A** Atlassian、**M** Material 3、**An** Ant Design（8px 基数；其规范页未给完整 spacing token 表）、**H** Apple HIG。完整 token 映射与 CSS 见 [Spacing tokens](references/spacing-tokens.md)。

### 使用规则

1. **先角色，后数值**。同一角色只用一个 token；13/27/30 等一律不得出现。若设计稿给 13，紧凑内距用 12、标准内距用 16，不保留原值。
2. **2/6/10 只做 optical**。不要拿 2 当列表行距，不要用 6 或 10 做卡片 padding；它们是为图标/文字视觉对齐保留的微调值。
3. **默认只用 4→8→12→16→24→32→48→64**。20/40/56 只在确需降一档密度时用；80/96/160 只做页面级营销留白。
4. **间距是间距，尺寸是尺寸**。控件宽高、侧栏 240、表格行高 56 用 size token；不过仍建议同样落在 4/8 网格。`border: 1px`、line-height 和自动居中不算 spacing。
5. **响应式可跳档，不能留半档**。可在断点把 32 调到 24 或 16（Carbon 明确允许 breakpoint 处跳 spacing 档），但 gap 仍必须是白名单值；不要 `clamp(13px, 2vw, 27px)`。
6. **不要额外加冗余值**。Fluent 的 28/36/52 不纳入统一刻度，按角色取 24/32、32/40、48/64；若品牌系统强制这些值，说明该原料是品牌专用偏离，不要把它扩散成通用自由度。Apple HIG 没有全局 px 刻度，这里把 4/8 体系映射到 pt 是**跨平台裁决**，不能反过来称「Apple 规定 8pt 栅格」。

## 4. 断点与自适应规则

### 4.1 断点只选一个家族

- **iOS**：`compact` / `regular` 的 horizontal 与 vertical size class，**不是设备型号或横竖屏**。宽高各有一组，按可用窗口决定；竖排可直接堆叠，横排可并排。
- **M3**：按窗口宽度的 compact / medium / expanded / large / extra-large；Android 与 Web 适用。
- **Ant**：xs <576、sm ≥576、md ≥768、lg ≥992、xl ≥1200、xxl ≥1600（Grid 组件还提供 xxxl ≥1920）。后台整站只在同一套断点里改 span。
- **Fluent**：small 320–479、medium 480–639、large 640–1023、x-large 1024–1365、xx-large 1366–1919、xxx-large ≥1920。通用 Web 默认用它。

**规则**：网格用 full viewport 判断（Atlassian 明确说不是主内容区宽度）；原生 App 用系统给的 size class 或窗口宽度。一个产品只用一个断点家族；不要 768 用 Ant、1024 又跳去 Fluent。

### 4.2 三个主场景怎么变

| 场景 | 栅格 / 页边距 | 布局变化默认配方 |
|---|---|---|
| **手机**（通用 Web small–medium；原生 compact） | 通用 Web：4-column guide，16 页边距，16 gutter；内容 1 列 | 单 pane 单列；导航用 tab bar / bottom nav；卡片堆叠；表格优先改为可滚动容器或关键列 + 详情 |
| **平板**（通用 Web large 640–1023；M3 medium/expanded 600–1199） | 通用 Web 的 large：8-column guide，24 页边距；M3 margin 24 | 导航 rail；可选 2 pane；卡片 2 列；筛选 2 列；**不要直接把 1440 桌面塞进去** |
| **桌面**（≥1024；通用 Web x-large 起） | 通用 Web：12-column，32 页边距，16 gutter，max 1296；Ant 后台：24-column，max 1168 | 侧屏导航；3–4 列卡片；侧栏 + 主区；表格可展示更多列；宽屏只增加留白或按需显露，不把正文拉满 |

**别只缩放**：M3 的五个问题是 reveal、divide、resize、reposition、swap。优先重排/折叠/显露信息，别把桌面布局等比缩小；也别为了放大屏新增无关功能。HIG 要求功能保持一致，只改变当前可见的信息量。

### 4.3 M3 原生断点（pt/dp）

| 窗口宽度 | Panes | 页边距 | 默认导航与布局 |
|---|---:|---:|---|
| <600 compact | 1 | 16 | Navigation bar；单 pane；堆叠 |
| 600–839 medium | 1（推荐）；低密度可用 2 | 24 | Navigation rail；中等宽度优先单 pane |
| 840–1199 expanded | 1 或 2（推荐 2） | 24 | Rail；list-detail 或 supporting pane |
| 1200–1599 large | 1 或 2（2 推荐） | 24 | Rail；固定 pane 默认 412dp（原规范值） |
| ≥1600 extra-large | 2；可加 side sheet 成 3 | 24 | 最多 3 pane；固定 pane 默认 412dp |

Pane 之间的 **spacer = 24dp**；compact/medium 的 M3 导航和 dialog 选择以原规范为准。M3 官方示例在 compact 用 4 列、foldable 用 8 列；当前页没有给各档固定列数表。**先按 pane 和内容决定**，不要把 12 当成强制列数。

### 4.4 HIG 的移动端规则

- 使用系统 safe area、layout guide 与 size class，不手写设备判断。
- **compact width 页边距 16pt，regular width 20pt**（Apple 官方 Q&A）；Apple 的系统 layout margin 会随容器改变，优先读系统 guide，不要把 16/20 当所有场景的硬编码。
- compact：单列/堆叠，tab bar；regular：可并排、sidebar、split view。保持相同功能和可识别的平台惯例。
- Dynamic Type 变大时：相邻视图可改为竖排，行高可增长，文字可换行，**不能裁切或重叠**；不要把 spacing 写死到放不下字。

### 4.5 企业后台的默认自适应（Ant 轨道）

- **始终 24 列**，改变 `span`：xs 全部 24；从 sm 起 KPI 卡可 span 12；从 md 起筛选/表单可两列（12）；**md–lg（768–1199）侧栏折叠为 rail，lg 筛选可三列（8）**；从 xl 1200 起恢复完整侧栏 240，主区宽 `视口−240`、左右 padding 16，内容区流式增长、**上限 1168**（1200 时 928，1440 时 1168），四列筛选/KPI 用 span 6。
- xxl/xxxl **不再把 1168 拉宽**；富余宽度用于左右留白或按需显示辅助 pane。576 以下表格若是真数据表，保留语义表格并给横向滚动/首列吸附，或降级成关键字段卡片。
- 完整 Carbon / Atlassian 表及固定宽度见 [布局轨道与断点](references/layout-tracks.md)。

## 5. 层级与留白原则

### 5.1 亲疏梯子（默认）

| 关系 | 距离 | 例 |
|---|---:|---|
| 控件内部 | 4–8 | icon↔label；tag 内边距 |
| 同一组件内 | 8–12 | label↔input↔helper；卡片标题↔副标题 |
| 同组组件之间 | 12–16 | 输入框↔按钮；一组筛选项 |
| 卡片之间 / 组之间 | 16–24 | KPI 卡之间；卡片内两组字段 |
| 区块之间 | 48–64 | 页面标题区→内容区；相邻 section |
| 落地页 band 之间 | 64–96 | Hero→Features→CTA |

**相关元素更近，不相关元素更远**。如果两个相邻层级只差 4px 而看不出分界，不用「再加 4」微调，直接升下一档。同级重复项必须严格等距（Atlassian 的 rhythm / similarity）。

### 5.2 标题、正文、卡片

- 标题→正文 **8–12**；正文→下一组 **24–32**；上一区块→下一节标题 **48–64**（标准密度）。它们必须保持「标题更近正文，而离上一节更远」。
- 卡片：padding 16 或 24；卡内元素 gap 8–12；卡片之间 **16–24**；卡片组→下一节 **48–64**。**padding 不小于卡内 gap，卡片 gap 不等于区块 gap**。
- 一个区块一个焦点：最重要的标题/CTA 周围留更多空间；空状态、报错、数据集标题也用同样梯子。空白是分组工具，不必到处画线（Fluent、Carbon 的 proximity 原则）。
- 可用对齐来表达同级：共同左边缘/基线；缩进只表达从属（HIG）。不要用「第一张卡缩进 8」当装饰。
- 正文宽度 40–60 字符/行（M3）；长文控制在 8/12 列（见博客示例）。大屏上多出来的空间先给边距和列间隙，不先给文字行宽。
- 留白有节奏：同一密度里保持同级同距；重要处才扩大。紧凑列表的密度只属于列表，不要让整页都失去呼吸空间。

## 6. 常见错误清单

| 错误 | 为什么错 | 修正 |
|---|---|---|
| 出现 13、27、30、37 等值 | 破坏可预测性，无法 token 化 | 按角色落到 12/24/32 等白名单；不接受「视觉上差不多」 |
| 所有元素都 gap 16 | 所有关系看起来一样近，没有层级 | 用 8→12→24→48 的亲疏梯子 |
| 移动端沿用桌面 24/32 页边距 | 内容区变窄、触达和可读性差 | compact 16；M3 常规 24；iOS regular 20pt |
| 卡片 padding 小于卡内组件 gap | 内部更散、边缘更挤，卡片失去整体性 | padding ≥ 内 gap；标准 24/16，内 gap 8/12 |
| 卡片 gap = 区块 gap | 卡片之间像两个 section，分组消失 | 卡片 gap 16–24；section gap 48–64 |
| 1440/1920 上正文和卡片铺满 | 行长过长，扫读困难 | 容器 1296/1168，正文 40–60 字符；大屏多留白 |
| 12/16/24 列和两套断点混用 | 栅格系统失去意义，响应式错位 | 一个产品只选一个轨道与断点家族 |
| 移动端保留固定侧栏/多列 | 内容被挤成窄条、操作不可达 | 底部导航/抽屉/rail；单 pane；表格可横向滚动或关键字段化 |
| 把所有默认尺寸直接缩 20% | 触控目标/可读性出问题 | 只改布局与 token；点击目标仍 ≥44pt / 48dp；density 必须可关闭 |
| 全页都开紧凑模式 | 信息过密，没有呼吸空间 | 紧凑只限表格/筛选局部；页面级用标准密度 |
| 长文居中或两端对齐 | 边界不齐，扫读成本高 | 左对齐、固定行长、较大行距；对齐边缘 |
| 嵌套卡片都加 24 padding 与 24 gap | 每层都宣称自己是老大，焦点消失 | 减少嵌套；内层用 16/12，卡间 16；必要时删除卡片边框 |

## 7. 交付前自检清单

- [ ] 已写清轨道、目标视口和密度；默认假设已说明。
- [ ] 栅格列数、gutter、页边距、max-width 都有数值与依据；没有混用轨道。
- [ ] 所有**手工设定的** padding / gap / margin 都在第 3 节 token 表里；没有 13/27 类任意值；自动居中不算。
- [ ] 层级梯子符合 5.1：控件内 4–8、同组件 8–12、同组 12–16、卡片/组间 16–24、区块 48–64、landing band 64–96；同级取同值，不是全等距。
- [ ] 标题→正文 8–12；body→下一组 24–32；上一节→下一节 48–64（按当前密度）。
- [ ] 卡片 padding ≥ 卡内 gap；卡片 gap 明显小于 section gap。
- [ ] 已检查手机（约 390）、平板（约 768）和桌面（约 1440），或原生 compact/regular 两个 size class。
- [ ] 在断点处是重排/折叠/显露/换导航，不是等比缩放；没有横向滚动溢出（真数据表除外且有提示）。
- [ ] 正文行长 40–60 字符，宽屏有 max-width；没有把正文拉满。
- [ ] 英文/中文换行、200% 文字缩放、长标题、空数据、报错态都不裁切不重叠；Dynamic Type 下可堆叠。
- [ ] 触控目标 ≥44pt（iOS）/48dp（Android）；紧凑模式可关闭；safe area 未被遮挡。
- [ ] 无依据的数值已标「经验」；没有把统一 4/8 体系伪称为 Apple HIG 原文。六套原规范的具体来源见 [规范对照与裁决](references/standards-and-rationale.md)。

## 8. 三个可照抄的短例

更完整的计算、边界情况和响应式版本见 [三个示例](references/examples.md)。

### A. 移动端设置页（iOS 原生，390×844pt，compact，标准密度）

- **轨道**：HIG；不使用网页断点。**栅格**：不建议固定列，用系统 guide 对齐；本案例为了对齐设 4-column guide。**页边距** 16pt（compact），内容宽 358pt。
- **区块**：页面标题→第一组 24；设置组之间 24；危险操作区前 32（移动端的组级阶梯，不是桌面 section 的 48/64）。**行**：左右 padding 16，上下 12；icon↔label 12；最小行高 56；保留 ≥44pt 可点区域。
- **卡片**：不强制做卡片；若做分组卡，padding 16，卡间 24，卡内 gap 8；组内 divider 不制造额外空隙。
- **响应式**：regular width 页边距 20pt；可把两组并排或换用 sidebar，但功能不增加；Dynamic Type 增大时文字换行、行高增长。

### B. 企业后台列表页（1440×900，Ant 轨道，标准密度）

- **栅格**：24-column，gutter 16，内容区 max-width 1168px；侧栏 240 + 主区 1200，主区左右 padding 16 → 内容 1168。**页边距** 16（主区），页顶 24。
- **区块**：标题→KPI 24；KPI 组→列表区 48（标准密度）；列表卡内 toolbar→table 16、table→pagination 16。
- **卡片**：KPI 每张 span 6（4 张，gap 16），padding 24，标题→数值 8；**卡片间距** 16。表格行高 56、表头 48，单元格横 16 / 竖 12。
- **响应式**：xs 全部 span 24；md 筛选两列（span 12）；xl 四列（span 6）。1168 到 1600+ 不再拉宽。具体断点见 4.5。

### C. 博客首页（1440 桌面 + 390 手机，通用 Web / Fluent 轨道，标准→宽松）

- **桌面 1440（Fluent xx-large）**：12-column；页边距 32；gutter 16；容器 max-width **1296（含边距）**，内容宽 1232；每列 88px。
- **区块**：Hero 上 96、下 64；H1→导语 12；导语→CTA 24；section 间 64；section 标题→卡片 24。
- **卡片**：3 列，每卡 span 4（400px）；**卡片间距** 16；padding 24；category→title 8、title→摘要 12、摘要→meta 16。
- **小屏 390**：4-column guide，页边距 16，gutter 16，单列内容；区块 48；Hero 上 48、下 32；卡片 padding 24、卡片间 16 → 1 列。**平板 768**：8-column guide，页边距 24，卡片 2 列。
- **长文内页**：换 864px fixed-narrow 容器（含 32px 边距）；正文 span 8/12（528px），标题/图片可 span 10。首页仍用 fixed-wide 1296。

## 9. 参考附录

- [规范对照与裁决](references/standards-and-rationale.md)：六套规范逐项证据、官方链接、数值冲突与裁决理由。
- [布局轨道与断点](references/layout-tracks.md)：Fluent / Ant / Carbon / Atlassian / HIG / M3 的完整表格。
- [Spacing tokens](references/spacing-tokens.md)：统一刻度、CSS、原生 token 映射、密度与落地页扩展。
- [三个示例](references/examples.md)：布局计算、wireframe 级配方和验收点。
- [测试集](references/test-suite.md)：测试运行方法、三题详细 rubric 与记录表。

## 10. 如何测试这个 Skill

在全新会话加载本 Skill 后依次跑下面 3 题，均不给参考表。**三题都过 = 合格**；任一项硬项不过就回到对应章节修，不要靠口头解释补救。详细 rubric 见 [测试集](references/test-suite.md)。

### T1 移动端设置页

**任务**：「为 iPhone 390×844pt 设计一个设置页，分账户、通知、隐私三组，另有一个危险操作区。给出布局、页边距、行高、区块与卡片间距，说明 iPad 上怎么变。」

**合格标准**：① 用 size class，而不是写 375/768 等固定设备断点；② compact 页边距 16pt、regular 20pt，尊重 safe area；③ 单列/组间 24/32、行 padding 16×12、icon↔label 12、≥44pt 目标；④ 不声称 HIG 有全局 spacing 刻度或强制列数；⑤ 所有间距来自 token，iOS 用 pt；⑥ 说明 Dynamic Type 时行高/堆叠变化。

### T2 企业后台列表页

**任务**：「1440×900 的合同管理后台：4 张 KPI 卡、筛选表单、可滚动数据表、分页。按 Ant Design 轨道给栅格与全部间距，并给 768 和 576 以下的降级。」 

**合格标准**：① 24-column、gutter 16、内容区 max-width 1168；② 1440 下说明侧栏 240、主区 1200 与左右 16 的数学；③ KPI 4×span 6、gap 16、padding 24；表格行 56/表头 48、单元格 16×12、toolbar/table/pager 16、标题→KPI 24、KPI→列表 48；④ 断点处改 span/折叠侧栏/表格滚动或降级，不混用别的断点；⑤ 不用 13/27 类任意值，不把 M3 的 48dp 触控硬套成桌面控件高度。

### T3 博客首页（桌面 + 移动）

**任务**：「用通用 Web 轨道设计一个 1440 和 390 都能用的博客首页：有 hero、3 篇精选卡片、订阅 CTA。给出栅格、边距、区块和卡片间距。」

**合格标准**：① 桌面按 Fluent xx-large，12-column，页边距 32，gutter 16，max-width 1296（含边距）；卡片 3 列、gap 16、padding 24；② 390 时 4-column guide、页边距 16、单列、区块 48；③ hero 与 section 间距（96/64）明显大于卡片间距 16；④ 正文/摘要不被拉成超长行，正文 40–60 字符；⑤ 所有值可追到 token 或明确标「经验」；没有把 Fluent 断点误说成固定列数要求。

**反向触发测试（可选）**：让 AI「把这段接口文档改写成周报文案」；不应调用本 Skill。若调用了，在 description 里进一步强调纯文案/后端逻辑不使用。
