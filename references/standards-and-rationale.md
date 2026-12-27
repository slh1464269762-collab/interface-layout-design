# 六套规范对照与裁决

> 研究范围：只取「布局、栅格、间距、断点、自适应、留白层级」。访问日期：**2026-12-23**（Asia/Shanghai）。只做要点转述与数字核对，不整段复制原文。页面会改版，日后复核请以文末官方链接为准。
>
> 记号：**原文**＝官方页面直接给出的规则或数字；**推导**＝由原文数字计算；**经验**＝本 Skill 为统一使用而定的默认配方，不归到任何规范名下。

## 0. 一眼对照

| 规范 | 基数与刻度 | 栅格 / 槽 / 边距 | 断点口径 | 最适用 |
|---|---|---|---|---|
| Apple HIG | **无全局 spacing 刻度**；用 points 和系统 guides。官方 Q&A：compact width 16pt、regular width 20pt 页边距 | 无固定列数；alignment / indentation / guides；用 size class | 无设备/像素断点表；horizontal、vertical 各有 **compact / regular** | iOS、iPadOS 等原生产品；触控优先 |
| Material 3 | **8dp 基数**（`space100=8dp`）；允许 2/4/6/10 等 nested 值；覆盖 0–72dp | 栅格随 breakpoint 变；示例 compact 4 列、foldable 8 列；**margin 16/24、pane spacer 24** | compact <600；medium 600–839；expanded 840–1199；large 1200–1599；extra-large ≥1600 | Android / Material 原生；跨端自适应布局 |
| Fluent 2 | **4px 基数**；0,2,4,6,8,10,12,16,20,24,28,32,36,40,48,52,56 | 12-column 常用；gutter 应是 4 的倍数；margin 可随断点变；**未给固定数值** | small 320–479；medium 480–639；large 640–1023；x-large 1024–1365；xx-large 1366–1919；xxx-large ≥1920 | Windows / Microsoft 生态、通用 Web、桌面应用 |
| IBM Carbon | 2x Grid mini unit **8px**；spacing token 2,4,8,12,16,24,32,40,48,64,80,96,160 | **16-column** 默认；padding 16；默认 gutter 32；margin 随 breakpoint 变 | small 320、medium 672、large 1056、x-large 1312、max 1584 | IBM 企业产品、数据密集后台、仪表盘、文档 |
| Atlassian Design | **8px 基数**；token 0,2,4,6,8,12,16,20,24,32,40,48,64,80 | **12-column**；逐断点给 gutter / margin；fixed-wide 1296、fixed-narrow 864（均含 margin） | xxs 320–479、xs 480–767、s 768–1023、m 1024–1439、l 1440–1767、xl ≥1768 | Jira / Confluence 式协作工具、内容 + 数据并重的产品 |
| Ant Design | **8 为 grid unit**；layout 页未给完整 spacing token 表 | **24-column**；1440 设计板、示例内容区 1168；gutter 在区间内固定 | xs <576、sm ≥576、md ≥768、lg ≥992、xl ≥1200、xxl ≥1600；Grid 组件另有 xxxl ≥1920 | 企业级后台、表单/表格、管理控制台 |

## 1. Apple Human Interface Guidelines · Layout

**主链接**：[Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（页面 Change log 显示 2026-09-09 更新）
**补数链接**：[10 Questions with the Design Evangelism team](https://developer.apple.com/news/?id=s8sl4tpa)（页边距 16/20pt 的直接问答）

### 1.1 间距单位与刻度

- HIG Layout **没有给出 4px/8px 通用 spacing scale**。它要求尊重系统定义的 safe area、margin 和 layout guide，并可按需用 layout modifier 微调。单位是 points，不是 CSS px。
- 官方 Q&A 明确：**iOS / iPadOS 的 layout margins 在 compact width size class 是 16pt，在 regular width 是 20pt**。同一答复同时提醒：safe area 是另一层动态概念，会随方向、屏幕、导航/工具栏变化。
- 因此：`8pt grid` 是常见行业实践，不是这一页原文。把统一 4/8 token 轨映射到 iOS 的 pt 是本 Skill 的跨平台裁决。

### 1.2 栅格与对齐

- 没有「必须 12 列或 4 列」的规定。页面主张：**对齐**让内容易扫读；**缩进**表达从属；人们会把对齐的项目看作相关、缩进的项目看作下一级。
- 用 negative space、container shape、separator 表达相关/不相关。用 progressive disclosure（折叠、菜单、嵌套视图、可滚动 section）降低首屏复杂度。
- 平台有专门规则：例如 tvOS 内容距上下 60pt、左右 80pt；visionOS 控件中心至少 60pt 间距；watchOS 一行不要放太多控件。这些不能直接搬到手机/网页。

### 1.3 断点与自适应

- **没有像素断点表**。每个维度各有一个 size class：**compact / regular**，由设备类型、窗口配置、multitasking 状态等系统条件共同决定。
- 页面明确要求：**按 size class，不按设备类型或方向**布局；同一尺寸类可能出现在不同方向。功能保持一致，只改变屏幕上可见的信息量；在更大空间可从 tab bar 变 sidebar，或显露原先收进 overflow 的功能。
- **Dynamic Type**：文字变大时，相邻视图可能竖排、行高可能增长、文字可换行；不能裁切或重叠。要在大/小文字版本、多方向、多语言下预览。

### 1.4 组件内 / 间 / 区块

HIG 给的是关系原则而非数字：相关项成组，控件与内容区分开，重要内容放在阅读顺序前段（顶部、leading），缩进表达从属。留白、容器、分隔线都有分组作用。数字由具体平台控件/模板决定，不从此页杜撰。

### 1.5 适用场景与边界

最适合 **iOS / iPadOS 原生、触控优先** 的 App；对网页后台不是栅格来源。若做跨平台 App，采用 HIG 的 size class + 平台 guides，同时用本 Skill 的统一 spacing token 维持品牌一致性。

## 2. Google Material Design 3

**主链接**：[Canonical layout examples](https://m3.material.io/foundations/layout/canonical-examples/overview)
**同一规范的直接支撑页**：[Layout overview](https://m3.material.io/foundations/layout/layout-overview/overview)、[Breakpoints](https://m3.material.io/foundations/layout/breakpoints/overview)、[Grids & spacing](https://m3.material.io/foundations/layout/grids-spacing/grids)、[Spacing](https://m3.material.io/styles/spacing/overview)、[Spacing tokens](https://m3.material.io/styles/spacing/tokens)、[Scaffold panes](https://m3.material.io/foundations/layout/scaffold/panes)

访问时读取的是官方页面内容，页面内容版本为 `2026-12-17_12-20-16`。Canonical examples 页面列出 **feed、list-detail、supporting pane** 三种起点，各有 compact / medium / expanded 配置，并提醒它们是起点不是固定模板。

### 2.1 间距单位与刻度

- **8dp 为基数**：`md.sys.measurement.space100 = 8dp`；系统 token 覆盖 0×–9×（0–72dp）。另有嵌套值：2、4、6、10dp（0.25×、0.5×、0.75×、1.25×）。规范说组件和布局都可使用这些推荐值，并可按产品扩展。
- Padding 是元素内部留白；Gap 是容器内元素之间；Margin 多在布局层面，组件内部较少用。Spacing 可以随 device、layout、density 映射到不同值；**文字放大到 200% 时默认保留原 spacing**。
- 组件密度不是全局默认：从 0 开始，-1/-2/-3 更紧，通常上下 padding 或高度每次递减 4dp；M3 提醒要保留至少 **48×48dp** 的可点目标，density 要能被用户重新关闭。
- 当前 spacing token 实现说明写的是 Jetpack Compose；Web / Android Views 在该页标为不可用或未接入全部组件，因此本文只把其数值体系作为设计参考。

### 2.2 栅格、槽与边距

- M3 的栅格是**自适应 guide**，列数随 breakpoint 和内容变化，并没有「永远 12 列」的单一规则。官方例子：course listing 在 compact 用 **4 列**、foldable 用 **8 列**；feed 可单列到多列。当前页强调用 rulers / margin / content ruler 对齐。
- 边距（breakpoint 页的明确数字）：**compact 16dp；medium、expanded、large、extra-large 均为 24dp**；**pane 之间的 spacer 为 24dp**。
- M3 的「槽」不是单独一套固定 gutter 表；spacing token 可做 gap。用默认 16dp（小屏）或 24dp（大屏）时，应视作本 Skill 的默认配方（经验），不要说是 M3 规定的 gutter。
- Pane：compact **1**；medium **1 推荐**（仅低密度内容可 2）；expanded **1 或 2（推荐 2）**；large **2 推荐**；extra-large **2，可加 side sheet 成 3**。固定 pane 在 expanded 默认 360dp、large 默认 412dp。

### 2.3 断点

| 名称 | 宽度（dp，Android/Web） | 常见设备（原文示例） |
|---|---|---:|
| Compact | <600 | 竖屏手机 |
| Medium | 600–839 | 竖屏平板、展开态折叠屏 |
| Expanded | 840–1199 | 横屏手机/平板、桌面 |
| Large | 1200–1599 | 桌面 |
| Extra-large | ≥1600 | 桌面、超宽屏 |

高度维度在 Android 上也有 compact / medium / expanded，但因为内容常纵向滚动，通常不如宽度常用。M3 用 reveal、divide、resize、reposition、swap 描述跨断点变化；并提醒大屏要调 margin / type 让**英文**正文保持 **40–60 characters/line**。本 Skill 另给经验口径：**中文 28–38 字/行**（不是 M3 或任何原规范原文）。

### 2.4 间距规则与适用场景

- 同组用 proximity；相似元素用相同 spacing/size；一致 rhythm 让列表/卡片可扫读；重要内容可用更多 negative space 突出。用 explicit grouping（边、divider、shadow）或 implicit grouping（间距、留白）。
- 最适合 Android / Material 原生和跨端自适应。Apple 风格原生界面不应被 M3 的 token 名称和 48dp 目标覆盖；Web 可借用其 breakpoint 思维，但要与所选前端实现一致。

## 3. Microsoft Fluent 2 · Layout

**主链接**：[Layout](https://fluent2.microsoft.design/layout)

### 3.1 间距单位与刻度

- **Base unit = 4px**。页面明确 multi-platform：iOS 用 pt、Android 用 dp、Web React 用 px。
- Global spacing ramp：`0, 2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36, 40, 48, 52, 56`。
- 其中 **2、6、10** 是给 Fluent 图标和 4px 网格做视觉对齐的例外值；space 从元素 bounding box 起算。不要把整个 ramp 等价理解为「线性 4 的倍数」。
- 页面分三类用法：**component spacing**（组件内较小 spacer，保持强关系）、**pattern spacing**（模式内一致）、**layout spacing**（布局里引导目光到重点）。responsive 时可改三类间距的尺度。

### 3.2 栅格、槽与边距

- 栅格三元素：columns、gutters、margins；**12-column 很常用**（可二分、三分、四分、六分），但不是唯一类型。还列了 baseline grid、manuscript grid、modular grid。
- **Gutters 应为 base unit 的倍数**，可跨断点变化；**margins 可用固定或百分比**，也可跨断点变宽。页面没有给出每个断点必须用的固定 gutter/margin 数值。
- 页面还列了对象对齐、中央对齐；中央对齐适合集中注意，但不等于适合长正文。

### 3.3 断点

| Size class | Width range（px） |
|---|---:|
| small | 320–479 |
| medium | 480–639 |
| large | 640–1023 |
| x-large | 1024–1365 |
| xx-large | 1366–1919 |
| xxx-large | ≥1920 |

断点是基础，不覆盖所有设备；页面同时给 responsive / adaptive 的组合策略，以及 Reposition、Resize、Reflow、Show/hide、Re-architect 五种 techniques。

### 3.4 规则与适用场景

- 接近 = 相关；等间距模式 = 同权重的相关项；更多外围留白常被看作更重要。留白让眼睛休息，过多 dense content 会压垮理解。**Component spacing < pattern spacing < layout spacing** 的精神与本 Skill 的层级梯子一致。
- 页面还提醒移动端最小触控目标：**iOS / Web 44×44，Android 48×48**（Fluent 原文转述）。
- 最适合 Windows、Microsoft 365 / Teams 风格桌面和通用 Web；其 4px ramp 被本 Skill 选为**通用 spacing 基数**。Fluent 没规定的列数/断点下槽宽/最大宽度，不能伪装成它的数字。

## 4. IBM Carbon Design System

**主链接**：[Spacing](https://carbondesignsystem.com/building-blocks/foundations/spacing/overview)（页面显示 2026-09-30 更新）
**几何基础**：[2x Grid](https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/overview)（2026-09-25 更新）

### 4.1 间距单位与刻度

- Spacing scale：`2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 160 px`，对应 `$spacing-01` … `$spacing-13`（rem 为 0.125 … 10）。它服务于 2x Grid 和 type scale；先 2/4/8，再扩到大值。
- 2x Grid 的**mini unit = 8px**；columns / rows / boxes / margins / padding 都是它的倍数；padding 在标准断点固定 **16px**。间距 token 用于组件内，也用于组件间/布局。
- 页面明确说 token 本身不随屏幕变，但在 breakpoint 处**允许跳一个或多个 spacing step**（如 1440 用 `$spacing-05`，768 用 `$spacing-03`）。
- **注意口径差**：用户给出的概述是「2–64px 组件间距」，而 2026 页面的完整 scale 已延到 160px；本 Skill 的常规白名单只收 `4/8/12/16/24/32/48/64`（外加 0 与 optical 2/6/10），原表的 20/40/56/160 不采用，**80/96 只在页面级 hero 的垂直留白中作为例外**。

### 4.2 2x Grid：列、槽、边距

默认 **16 columns**；从内容出发按需除以 2。carbon 也认可遗留项目使用 12 列，但优先重构到 16 列体系。小屏到 max 的表格（原文）：

| Breakpoint | 起点（px/rem） | Columns | Column size | Padding | Margin |
|---|---:|---:|---:|---:|---:|
| Small | 320 / 20 | 4 | 80px | 16 | 0 |
| Medium | 672 / 42 | 8 | 80px | 16 | 16 |
| Large | 1056 / 66 | 16 | 64px | 16 | 16 |
| X-Large | 1312 / 82 | 16 | 80px | 16 | 16 |
| Max | 1584 / 99 | 16 | 96px | 16 | 24 |

- Small 的 page margin 是 **0**，但每个 column 自带 16 padding；不要误读为「文字可以贴边」。
- Gutter 可缺席；出现时「每个 grid box 周围的 margin 与其 padding 等值，总 gutter 为 32px」。Figma 模板默认 gutter **32px**；产品中有三种 gutter mode：**wide 总 gutter 32 / narrow 16 / condensed 1px**（后两者数值见官方组件注释）。带 label 的 input、dropdown 必须用 wide 模式。
- 页面的布局 model 还分 Editorial、Product & docs、High-density interface；文档型有固定最大宽，dashboard 可以吃满屏幕。

### 4.3 断点与适配

标准起点：**320、672、1056、1312、1584px**（可换算 rem），每档检查；也可自定义媒体查询。Fluid 列在断点之间按百分比缩放，breakpoint 处由 mini unit 组成固定 master grid；margin / padding 始终固定 multiple。固定 / 流体 / hybrid box 是不同响应策略。

### 4.4 规则与场景

- 相关项近、无关项远；给重要标题多一点周围空间；用留白分组但允许局部 dense，**不要让整页都拥挤**。
- 最适合 IBM 产品、企业后台、dashboard、文档。其 2px 微值给图标等细节；本 Skill 将其限制为 optical exception，避免把产品 UI 做成 2px 级自由拼图。

## 5. Atlassian Design System

**主链接**：[Spacing](https://atlassian.design/foundations/spacing/)；**网格**：[Grid](https://atlassian.design/foundations/grid)

### 5.1 间距单位与刻度

- **8px base unit**；`space.100 = 8px`。每个 token 的数值是 base 的百分比（如 `space.200 = 16px`）。
- 全表：`space.0 0`、`.025 2`、`.050 4`、`.075 6`、`.100 8`、`.150 12`、`.200 16`、`.250 20`、`.300 24`、`.400 32`、`.500 40`、`.600 48`、`.800 64`、`.1000 80` px。也有 negative token，但先考虑 Bleed primitive。
- 使用区间：**0–8** 小组件/图标文本/紧凑单元格；**12–24** 大组件、头像↔内容、卡片内；**32–80** 页面大块。项目层用 `space.*` token 而非裸 px/rem，统一应用级设计。
- 原则：group by similarity、proximity；order / hierarchy；visual rhythm；允许用 scale 内单位做 optical adjustment，而非脱离 scale 凭感觉。

### 5.2 栅格：列、槽、边距

- 主内容区 **12 columns**。对齐的是 cards、images、text blocks、tables、forms 等顶层容器；按钮和 icon 不强行对列，用 space token。
- 断点**按 full viewport 宽度**，不是主内容宽度（不是减去 side nav / panel 后）。

| Device | Breakpoint | Viewport | Columns | Gutters | Margins |
|---|---|---:|---:|---:|---:|
| Mobile | xxs | 320–479px | 2 | space.150 = 12 | space.200 = 16 |
| Tablet | xs | 480–767px | 6 | 12 | 16 |
| Tablet | s | 768–1023px | 6 | 12 | 16 |
| Desktop | m | 1024–1439px | 12 | 16 | 32 |
| Desktop | l | 1440–1767px | 12 | 16 | 32 |
| Desktop | xl | ≥1768px | 12 | 16 | 32 |

- 默认 **fixed-wide: 1296px maximum（含 margins）**，用于 dashboard、directory、search；**fixed-narrow: 864px（含 margins）**，用于 blog/article/docs；fluid 无 max，适合 kanban、whiteboard。fixed 在窄屏下与 fluid 同宽。
- 容器内部不强制再叠栅格：卡片/表格之内用 space token；nested grid 可选。

### 5.3 规则与场景

最适合协作型产品、既有内容又有数据的 Workspace / 项目工具。12 列和固定 1296/864 是 Atlassian 产品自己的数字，不应拿它去改 Ant 的 24 列后台。

## 6. Ant Design

**主链接**：[Layout — 设计规范](https://ant.design/docs/spec/layout/)
**断点与 gutter 细节**：[Grid 组件](https://ant.design/components/grid)

### 6.1 间距单位与刻度

- 栅格基数是 **8**。设计规范说「Common Scales」是 8 的倍数数组，帮助保持节奏；**该页没有给出完整的通用 spacing token 表**。开发者侧的 Ant 组件存在尺寸 token，但不应把它冒充 layout spec 的 spacing scale。
- 页面说尽量用偶数、给出固定 gutter / column 数值、用起止列描述块。我们用统一 4/8 token 轨承载它，不虚构「Ant 官方 spacing scale」。

### 6.2 栅格、槽与边距

- **24 columns**，由 12 列思维进一步拆成 24 个「box」；每列可 span 1–24；总和超 24 自动换行。水平最多建议摆 4 个主要 box，最少 1 个。
- 统一设计板宽示例 **1440**；其中内容区 **1168** 被分为 24 栅格。页面**没有给 1440 画布的固定左右页边距**（1168 是内容宽度，不是 margin 值），所以不要杜撰「Ant 规定 margin=136」。
- 浏览器在某区间缩放时，column 宽动态变，**gutter 宽固定**。实测 Grid API 也支持响应式 gutter（如 `{xs:8,sm:16,md:24}`）——裁决为：在每个断点内选一个固定 gutter，跨断点可切档，不混用。
- 两种 adaptation：left-right（左导航固定、右工作区伸缩）和 top-bottom（先定两侧最小空白，再让中间内容伸缩）。

### 6.3 断点

| Breakpoint | 查询 | 用法 |
|---|---|---:|
| xs | <576px | 默认；单列/span 24 |
| sm | ≥576px | 两列卡片起点 |
| md | ≥768px | 两列表单/筛选起点 |
| lg | ≥992px | 3 列筛选、侧栏折叠（本 Skill 默认可选） |
| xl | ≥1200px | 4 列 KPI/筛选，完整侧栏 |
| xxl | ≥1600px | 保持 1168 内容宽 |
| xxxl（新版本 Grid API） | ≥1920px | 同样不拉宽内容 |

这里的 `span` 方案是经验配方。Ant spec 只要求用 24-column 系统做动态布局，具体每块跨几列由产品决定。

### 6.4 适用场景

企业后台、配置台、表格/表单密集的中文 Web 产品。默认优先级下，本 Skill 把 Ant 24-column 作为后台默认轨道；若组织已用 Carbon/Atlassian，风格与列制切换，不混搭。

## 7. 冲突怎样裁决

| 冲突 | 裁决 | 理由 |
|---|---|---|
| Fluent 4px vs M3/Atlassian/Ant 8px | **4 是统一 base，8 是主节奏**；4 用于 tight components，8/16/24 组合成主要布局 | Fluent 的 4px ramp 最细；其余多数归到 8 的倍数；4 保留半档可读性，又不会碎成 2px 拼图 |
| 各刻度表的起止不同（M3 0–72、Fluent 0–56、Carbon 到 160） | 常规收敛为 **8 个核心值 4/8/12/16/24/32/48/64**；2/6/10 仅 optical；**80/96 仅页面级 hero**；20/40/56/160 删除 | 规范并集太大，会留下 18 个值、失去节奏；再把 80/96 留在常规表会让普通 section 乱用；二者收为 hero 专用，既保住 hero 呼吸感，也保住刻度 |
| 12 / 16 / 24 列 | 按轨道选择：**通用 Web 12、Ant 24、Carbon 16、Atlassian 12**；一个产品只选一个 | 列数跟产品结构和品牌栈走；混用会让跨组件对齐失效 |
| 六套互不相同的断点 | 按轨道使用：**iOS size class / M3 / Fluent / Ant / 各原系统**；一个产品只用一个家族 | 断点是实现契约，不能在同一响应式系统里拼多套 |
| 页边距：12? 16? 20? 24? 32? | Web 配方：**手机 16、平板 24、桌面 32**；M3：16/24/24...；HIG：16pt compact、20pt regular；Carbon 用自身表 | 小屏先保内容空间，大屏增加 perimeter negative space；平台原生数字优先 |
| 「所有留白都统一成一样大」 | 使用 4→8→12→16→24→32→48→64 的亲疏梯子；同级相等、不同级不等 | 五套规范均强调 proximity / grouping / hierarchy；留白本身要编码关系 |
| 密度怎么统一 | 默认 standard；compact 只给数据工具局部且可回退；触点数不得小于 44pt/48dp | M3 的 density 是 opt-in；Fluent 原文列 44/48 目标；不能以紧凑之名牺牲可访问性 |
| 宽屏都要「铺满」吗 | 后台内容 **1168**；通用宽内容 **1296 含边距**；长文 **864 含边距**；正文英文 40–60 字符/行（M3），中文 28–38 字/行（经验值） | 防止行长失控，同时保留 dashboard 需要的全宽；自动居中不是 token |
| Apple 没有 numeric spacing scale | 不编造 Apple 刻度表；使用统一 token 在 iOS 映射成 pt，并遵守 16/20pt margin、safe area、Dynamic Type | 区分「来自 HIG 的布局规则」与「本 Skill 的跨平台数值裁决」 |
| Carbon small margin=0 | 按 Carbon grid 的 column 16 padding 理解内容内缩；通用轨道仍用 16 页边距 | 不能把不同网格的 0 margin 当作「可以贴边」 |

### 裁决后的统一 token 表

**常规核心白名单：`4, 8, 12, 16, 24, 32, 48, 64`**（另 `0` 表示无留白；px；原生用 pt/dp）。**光学例外 `2, 6, 10`** 只用于图标/文字重心微调。**页面级 hero 例外 `80, 96`**：仅桌面 ≥1024、全页唯一的 page-level hero 可用垂直 padding-block/单层块向 gap；不能进普通 section、卡片或后台。**`20, 40, 56, 160` 已删除。** 完整条件、用途、来源映射、Tailwind、CSS 见 [Spacing tokens](spacing-tokens.md)。

## 8. 数值置信度与版本差

- **高置信**：各规范页面表格中的数字（M3 16/24、48dp 目标；Carbon spacing & grid 表；Atlassian 全表 & grid 表；Fluent 断点与 4px base；Ant 24 列/1440/1168；Apple Q&A 的 16/20pt）。这些直接来自官方页面。
- **需注意的口径**：
  1. 用户 brief 写 Carbon 2–64，但 2026-09-30 官方页已经列到 160；本 Skill 最终删掉 20/40/56/160，并把 80/96 限定为页面级 hero 的垂直留白（常规最大仍 64）。
  2. M3 当前 guides 以 pane、ruler、adaptive grid 为主，**不是一套断点固定列数表**；4 列 compact / 8 列 foldable 是页面示例。不要声称「M3 强制 12 列」。
  3. Fluent 只给了断点范围和 ramp，**没给每档固定列数、gutter、或 margin**；本 Skill 的 Web 断点下表是借用 M3 边距、Atlassian 列/槽与最大宽做成的经验配方，已明确标注。
  4. Ant spec 的 1440 是画板示例，1168 是内容宽度，**不是一套固定 margin 值**；不能把它和 1440−1168=272 直接写成「Ant margin 136」。
  5. Apple HIG 的 Layout 页**没有 4/8 spacing 或固定列**；16/20pt 来自 Apple 官方 Q&A。若未来 HIG 更新，应重核。
- **经验值**：所有以「默认配方」「本 Skill 默认」标注的、把不同规范拼成单一规则的内容；移动/平板/桌面下的列数变化、一般页面间隙、卡片 padding、表单跨度、断点上的信息显隐，都要说明是默认配方而非任何一家的原文。

## 9. 官方来源清单

1. Apple — [Layout](https://developer.apple.com/design/human-interface-guidelines/layout)；[10 Questions with the Design Evangelism team](https://developer.apple.com/news/?id=s8sl4tpa)
2. Material 3 — [Canonical layout examples](https://m3.material.io/foundations/layout/canonical-examples/overview)；[Layout overview](https://m3.material.io/foundations/layout/layout-overview/overview)；[Breakpoints](https://m3.material.io/foundations/layout/breakpoints/overview)；[Grids & spacing](https://m3.material.io/foundations/layout/grids-spacing/grids)；[Spacing](https://m3.material.io/styles/spacing/overview)；[Spacing tokens](https://m3.material.io/styles/spacing/tokens)
3. Microsoft Fluent 2 — [Layout](https://fluent2.microsoft.design/layout)
4. IBM Carbon — [Spacing](https://carbondesignsystem.com/building-blocks/foundations/spacing/overview)；[2x Grid](https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/overview)；[Grid 组件官方注释（gutter mode 数值）](https://github.com/carbon-design-system/carbon/blob/main/packages/react/src/components/Grid/Grid.tsx)
5. Atlassian — [Spacing](https://atlassian.design/foundations/spacing/)；[Grid](https://atlassian.design/foundations/grid)
6. Ant Design — [Layout spec](https://ant.design/docs/spec/layout/)；[Grid](https://ant.design/components/grid)

所有页面访问于 2026-12-23。研究仅转述与布局/间距相关的部分，未使用规范中的商标、图标或大段原文。
