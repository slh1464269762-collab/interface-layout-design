# 布局轨道与断点

这份附录把 `SKILL.md` 第 4 节展开成可直接查的数值表。**一个产品只选一条轨道**；轨道用于选栅格和断点，spacing 统一使用 [Spacing tokens](spacing-tokens.md)。

```text
原生 iOS/iPadOS？ ───────────────────────→ HIG（size class）
原生 Android / Material？ ───────────────→ M3（breakpoint + pane）
已有品牌系统是 Carbon / Atlassian / Ant？ ─→ 沿用该品牌轨道
否则是企业后台、表格/表单密集？ ─────────→ Ant（24-column）默认
否则是博客、文档等长文？ ───────────────→ Web 轨道 + 864 内容容器
否则（通用网页、桌面 Web、落地页） ───────→ Web 轨道（Fluent 断点）
```

## 1. Web 轨道：Fluent 2 断点 + 默认 12-column 配方

### 1.1 原始依据与配方边界

- **来自 Fluent 原文**：4px base、完整的 spacing ramp、下列 6 个 width range、12-column 常见、gutter 为 4 的倍数、margin 可变。
- **来自本 Skill 的默认配方**：下面每档具体用几列 guide、每档 gutter/margin 多少。Fluent 没给这些数；我们取 M3 的 16/24 页边距、Atlassian 的 32 页边距 / 16 gutter / 1296 max，以及 4/8/12-column 的常见结构合成。它们是**经验**，不叫「Fluent 官方断点网格」。

| Fluent size class | 宽度（px） | Columns guide | Page margin | Gutter | 内容列与变化（默认） |
|---|---:|---:|---:|---:|---|
| small | 320–479 | 4 | 16 | 16 | 单主列；导航在底部或收进 drawer；卡片堆叠 |
| medium | 480–639 | 4 | 16 | 16 | 仍单主列；仅短 chip / 小操作并排 |
| large | 640–1023 | 8 | 24 | 16 | 可上 rail；卡片 / 筛选 2 列；内容支持 2 pane |
| x-large | 1024–1365 | 12 | 32 | 16 | 可上常驻侧栏；卡片 3 列；wide 内容容器最大 1296 |
| xx-large | 1366–1919 | 12 | 32 | 16 | 内容 max 1296 居中；卡片 3–4 列；不把正文拉满 |
| xxx-large | ≥1920 | 12 | 32 | 16 | 仍 max 1296 居中；多出来的宽度只做边距/背景，不放大正文 |

**列数 guide 的解释**：guide 是给卡片/区块跨列对齐用的，不是要求页面上有 12 条可见竖线或 12 个内容框。例如 3 张卡各 span 4，2 张卡各 span 6。

**Hero-only 例外**：Web 落地页/首页的**页面级 hero** 在 ≥1024 时，可用 80/96 做垂直 `padding-block`（或与首个内容区之间的单层块向 gap）；小屏仍用 48/64。普通 section、卡片、页内 CTA 与后台继续最大 64。完整条件和 Tailwind 写法见 [Spacing tokens](spacing-tokens.md)。

### 1.2 计算示例

- 视口 **1440**，内容容器 max-width **1296**（含左右 margin 32），所以 grid 内宽 = 1296 − 64 = **1232**。12 列、gutter 16 时：列宽 = (1232 − 11×16) / 12 = **88**。3 张卡各 span 4 时：每卡 4×88 + 3×16 = **400**；总宽 3×400+2×16 = 1232。
- 视口 **768**，8 列 guide，页边距 24，gutter 16：可用 720；列宽 = (720 − 7×16) / 8 = **76**。2 张卡各 span 4：每卡 352，恰好 720。
- 视口 **390**，4 列 guide，页边距 16，gutter 16：可用 358；列宽 = (358−3×16)/4 = **77.5**。小数是流式网格的正常结果；不要去凑整成 78。

### 1.3 容器 CSS 模式

```css
.page {
  box-sizing: border-box;
  width: 100%;
  max-width: 1296px;
  margin-inline: auto;
  padding-inline: var(--space-32);
}

@media (max-width: 1023px) {
  .page { padding-inline: var(--space-24); }
}

@media (max-width: 639px) {
  .page { padding-inline: var(--space-16); }
}
```

`padding-inline` 已经承担了页边距，不要再写 `width: calc(100% - 2×margin)`，否则小屏会被扣两次。1440 时容器 1296 含 padding → grid 内 1232；390 时容器 390、padding16 → 内容 358。

`margin-inline: auto` 留下的余量随视口变化，**它不是 spacing token**；不要因为 1440 − 1296 = 144 不是 token 就改成固定 `margin: 72px`。token 管的是你手写的边距、间距和内边距。

## 2. Ant 轨道：企业后台默认

### 2.1 原规范的硬数字

- **24 columns**；**1440** 是统一画板示例；其中内容区 **1168** 分为 24 grid。
- 8 为 grid unit；Common Scales 是 8 的倍数。gutter 在单一区间内固定、column 流动；Grid API 允许跨 breakpoint 设 responsive gutter。默认 API gutter 是 0，所以设计必须明确设置；本 Skill 的默认是 **16**。
- 页面没给固定页边距；1168 是内容宽度。用 1168 时不要再把它说成包括外部 margin。

### 2.2 本 Skill 的 1440 后台配方

```text
视口 1440
├─ 固定侧栏：240（size 值，不是 spacing token）
└─ 主区：1440 − 240 = 1200
   ├─ 左右页边距：16 + 16
   └─ 内容区：1200 − 32 = 1168  ✓ 对齐 Ant 原规范示例
      └─ 24-column grid，gutter 16
```

此时列宽 = (1168 − 23×16) / 24 = **33.33px**；一张 span 6 的 KPI 卡 = 6×33.33 + 5×16 = **280px**；4 张卡 + 3 个 16 gap = 1168px。完美贴满不是因为数字巧合，而是由 24、6、16 算出来的。

**1168 是上限，不是 1200 就达到。** 全宽侧栏从 xl 1200 起启用，内容区宽 = 视口 − 240 − 32：1200 时 **928**，1280 时 1008，1439 时 1167，1440 才达到 **1168**。所以 `max-width: 1168px` 仍要写；不要把它当固定宽度。

### 2.3 断点下的默认变化

| Ant 断点 | 宽度 | 布局变化（经验配方） |
|---|---:|---|
| xs | <576 | 保留 24-column 定义，但所有块 span 24；导航用 drawer；表格横向滚动或降级成关键字段卡片 |
| sm | ≥576 | KPI 卡可 span 12（2 列）；筛选字段仍可 24 |
| md | ≥768 | 侧栏折叠为 rail；筛选/表单两列，各 span 12；KPI 仍可 span 12 |
| lg | ≥992 | 侧栏保持 rail；筛选项 span 8（3 列）；卡片可 span 8 |
| xl | ≥1200 | 完整侧栏 240；主区左右 16；内容从 928 流式增长到 **1168 上限**（1440 达到）；筛选与 KPI span 6（4 列） |
| xxl | ≥1600 | 内容保持 1168 居中；不增加列数，不把表格和正文拉伸；可用多余空间给辅助 pane 或边距 |
| xxxl | ≥1920 | 与 xxl 相同；属于 Grid 组件后加的断点，非所有项目都必须启用 |

**不要把断点理解为「到了某宽度就换一套网格」**：列数始终 24，变的是 `span`、导航形态、是否并排和表格显隐。对 24 列后台，在 `<1200` 时不强留完整 240 侧栏；`<576` 不强行展示 24 个表头，用横向滚动或降级。

### 2.4 表格和卡片的默认值

- 表头 48、行高 56（紧凑 48），单元格水平 16、垂直 12（或紧凑 8）；行高是尺寸值，不占 spacing 白名单。
- `toolbar→table = 16`，`table→pagination = 16`，卡片内部 `标题→值 = 8`，`筛选组→KPI 组 = 24`，`大区块 = 48`。
- KPI 卡片 `padding 24`、卡片间 `gutter 16`；表格外层如做卡，`padding 16/24` 保持一致，不要让格子与列对齐打架。

## 3. Carbon 轨道：IBM 企业产品沿用

只用在以 Carbon 为品牌/实现基础的团队；不要在 Ant 后台上混用 16-col。

### 3.1 2x Grid 表（原文）

| Breakpoint | 起点（px / rem） | Columns | Column size | Padding | Margin |
|---|---:|---:|---:|---:|---:|
| Small | 320 / 20 | 4 | 80px | 16 | 0 |
| Medium | 672 / 42 | 8 | 80px | 16 | 16 |
| Large | 1056 / 66 | 16 | 64px | 16 | 16 |
| X-Large | 1312 / 82 | 16 | 80px | 16 | 16 |
| Max | 1584 / 99 | 16 | 96px | 16 | 24 |

- 最小单位是 8px mini unit；padding 固定 16；默认 gutter **32px**（Figma 模板；每个 grid box 左右各 16，总 gutter 32）。
- Gutter modes（总 gutter 宽）：**wide 32px**（默认；带 label 的 input、dropdown 必须用它）；**narrow 16px**（容器向首列 gutter 悬入 16px、文字仍对齐列，常用）；**condensed 1px**（通常配 1px border）。可按区域混用，但要完整遵循每种模式规则。
- small 的 margin 为 0，不代表文字能贴边：每列的 16 padding 仍然在。mobile 端按 Carbon 的 grid 实现，不要拿这个 0 去覆盖其他系统的 16。
- 断点之间 fluid column 按百分比变化；到断点边界列宽对齐到 multiple of mini unit。margin/padding 总是固定。

### 3.2 间距刻度用法

Carbon 原表的 tokens 是 `2,4,8,12,16,24,32,40,48,64,80,96,160`；本 Skill 的常规档只收 `4,8,12,16,24,32,48,64`（2 只留 optical），**80/96 只回收为页面级 hero 的垂直例外**，20/40/56/160 不采用。Stack 组件用 token 控制 gap；优先让父级管理 gap，而非给子项各自加 margin。

## 4. Atlassian 轨道

### 4.1 默认网格表（原文）

| Device | Breakpoint | Viewport | Columns | Gutters | Margins |
|---|---|---:|---:|---:|---:|
| Mobile | xxs | 320–479px | 2 | 12 | 16 |
| Tablet | xs | 480–767px | 6 | 12 | 16 |
| Tablet | s | 768–1023px | 6 | 12 | 16 |
| Desktop | m | 1024–1439px | 12 | 16 | 32 |
| Desktop | l | 1440–1767px | 12 | 16 | 32 |
| Desktop | xl | ≥1768px | 12 | 16 | 32 |

- 断点看 **full viewport**，不是主内容区；开合 side nav / panel 不改 breakpoint。
- 对齐的是顶层容器（卡片、图、表、表单）；按钮、icon 用 space token，不硬对齐列。
- **fixed-wide** = 1296px max，默认，适合 dashboard、search、directory；**fixed-narrow** = 864px max，适合 blog/article/docs；**fluid** 无 max，适合 kanban/whiteboard。三者都包含 margin；在窄屏时 fixed behaves as fluid。

### 4.2 常见计算

- **1296 fixed-wide @ 1440**：左右 margin 32 → grid 内 1232；12 列 gutter 16 → 列宽 88；3 张卡各 span 4、卡间 16 → 每张 400。
- **864 fixed-narrow**：左右 margin 32 → 内 800；12 列 gutter 16 → 列宽 52；正文 span 8 → 528px，适合英文 40–60 characters/line（M3）或中文 28–38 字/行（**经验值**）；标题/图可 span 10 → 664px。
- mobile 320–479 只有 **2 columns**（不是通用 Web 配方的 4），如果要走 Atlassian 轨道，照它的表走，不要混合。

### 4.3 间距使用

space.0–100（0–8）给 icon-text、badge/icon button/table cell padding、input padding、卡片内标题↔描述；space.150–300（12–24）给大组件、头像↔内容、卡片内竖距；space.400–1000（32–80）给页面大块。不要跨越这个阶梯只凭视觉「看起来差一点」改值。

## 5. HIG 轨道：原生 iOS / iPadOS

- **没有固定列数、没有 px 断点**；用 `horizontal size class` 与 `vertical size class` 的 compact/regular 组合，配合系统 guides 和 safe area。
- **页边距**：compact width 16pt；regular width 20pt（官方 Q&A）。系统 layout margins 会随 container 和位置变，优先读 guide，不要把所有值硬编码。
- 紧凑宽度：单列、tab bar。常规宽度：可并排、sidebar、split view；可把 tab bar 变 sidebar、显露更多。**功能不因空间大小而改，只改可见信息量。**
- 对齐用统一边缘；缩进只表示从属。分组用留白/容器/分隔线，不要三样全叠满。主要信息在阅读顺序前面（顶部/leading）。
- Dynamic Type：文本放大时允许邻近视图竖排、行高增长、换行；不能裁切、重叠或被 tab bar 遮住。不缩放文字来硬塞。
- 可用 4-column alignment guide 协助移动端排版，但必须标为经验配置，不说成 HIG 强制。

## 6. M3 轨道：Android / Material

| 宽度（dp） | Breakpoint | Panes（推荐） | 外边距 | 导航 / 布局默认 |
|---:|---|---:|---:|---|
| <600 | compact | 1 | 16 | navigation bar；单 pane；堆叠 |
| 600–839 | medium | 1（低密度可 2，各 50%） | 24 | navigation rail；单 pane 推荐 |
| 840–1199 | expanded | 1 或 2（推荐 2） | 24 | rail；list-detail / supporting pane；固定 pane 默认 360dp |
| 1200–1599 | large | 2 | 24 | rail；固定 pane 默认 412dp |
| ≥1600 | extra-large | 2；可加 side sheet 为 3 | 24 | 最多 3 pane；固定 pane 默认 412dp |

- **spacer between panes = 24dp**；margins 以原文为准：compact 16，其余 24。
- 栅格例子：compact 4 列、foldable 8 列。当前 M3 以 adaptive grid / rulers / pane 为核心，**没有「所有项目固定 12 列」**的原文；列数由内容和 pane 决定。
- 跨断点要问：reveal、divide、resize、reposition、swap。比如 compact 的列表/详情拆成两 pane、把 actions 从底部换到 side、在 extra-large 才显露 side sheet。
- 组件密度是 opt-in；高度/padding 可每档减 4dp，但**可点目标至少 48×48dp**。文字放大到 200% 时默认保留 spacing。
- 正文：英文 40–60 characters/line（M3）；中文 28–38 字/行（**经验值，非 M3 原文**）。宽屏需要调 margin/type 控制行宽，不要无限铺开。

## 7. 选择时的两个硬约束

1. **跨平台品牌一致 ≠ 抹平平台差异。** 原生 iOS 保持 16/20pt margin、size class 和 safe area；Android 用 M3 的 16/24dp margins 与 48dp 目标。统一 token 只统一刻度名和品牌节奏，不覆盖平台行为。
2. **固定宽度容器必须明确是否含边距。** Atlassian 的 1296/864 是「含 margins」；Ant 的 1168 不含外部 margin（在 1440 画布里的内容宽）。实现时用 `box-sizing: border-box` 并把 margin/padding 分开算。
