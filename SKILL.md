---
name: interface-layout-design
description: UI layout, spacing & responsive design skill for web pages, apps, admin dashboards, landing pages, forms, and cards. Use when designing or redesigning interfaces or choosing grids, gutters, margins, breakpoints, 4/8px spacing tokens, density, or whitespace hierarchy; based on Apple HIG, Material 3, Fluent 2, Carbon, Atlassian & Ant Design. Not for copywriting, backend logic, pure color/illustration, or non-layout tasks. 中文触发：界面设计、排版、布局、栅格、间距、断点与响应式适配；不适用：纯文案、后端逻辑、纯配色或插画。
---

# Interface Layout Design

设计或改版界面时：**先在第 1 节选唯一轨道，再按第 2 节顺序决策；所有手写间距只取第 3 节。** 完成后跑第 4 节。具体来源、计算、示例和测试不在本文件重复：见 [附录索引](#附录按需读取)。

## 1. 选轨道

| 产品 / 场景 | 轨道 | 硬约束 |
|---|---|---|
| 原生 iOS / iPadOS | **HIG** | 用 size class、safe area、系统 guide；不用网页断点。页边距 compact 16pt / regular 20pt；无固定列数。 |
| 原生 Android / Material App | **M3** | 8dp 基准，按窗口宽度断点；页边距 16/24dp；先定 1–3 pane，再对齐自适应栅格。 |
| 企业后台、数据密集 Web | **Ant 默认**；或 Carbon 16-column / Atlassian 12-column 二选一（已有品牌栈时） | 一个产品只选一种列制与一套断点；Ant 默认 24-column、gutter 16、内容 max 1168。 |
| 通用网页、桌面 Web | **Web（Fluent 2）** | 4px 基数 + 8px 主节奏；默认 12-column 配方；断点用 Fluent 的 6 档。 |
| 博客 / 文档等长文 | **Web** | 正文用 fixed-narrow 864 容器（含边距）；标题/图片可跨更宽。 |
| 落地页 / 营销页 | **Web** | 可用 bigger type 与 64 常规档；仅页面级 hero 可用 80/96；正文和 CTA 仍对齐同一容器。 |

信息不足时先按“通用 Web、390×844 与 1440×900、标准密度”工作，并在开头写明假设。密度默认 **标准**；`宽松（64 区块）`只用于落地页/低密度内容，`紧凑（32 区块）`只用于表格、筛选等数据局部且须可关闭。触控目标保持 ≥44pt（iOS）/ 48dp（Android），不能为紧凑而缩小。

## 2. 决策流程

① **选栅格**：按轨道取列制（HIG 无固定列；M3 自适应；Web 12；Ant 24；Carbon 16；Atlassian 12）。同一页只用一个家族；卡片只决定跨列，小控件靠 token。  
② **定页边距与内容最大宽度**：通用 Web 手机 16 / 平板 24 / 桌面 32，容器 max 1296（含边距）；长文 864；Ant 1440 画布 = 侧栏 240 + 主区 1200 − 2×16 = 内容 1168，1200 视口仅得 928，1168 是流式上限。避免双扣：padding 已承担页边距时不要再从 width 减。**正文行宽：英文 40–60 characters/line（M3）；中文 28–38 字/行（经验值，非现成规范）。**  
③ **分区块**：按阅读顺序排（顶栏 → 标题 → 筛选/主操作 → 主内容 → 辅助 → 页脚）；一个区块一个目的。只有内容关系需要时才拆 feed / list-detail / supporting pane，不为了大屏硬拆。  
④ **定区块间距**：标准 48；宽松 64；紧凑 32；只有页面级 hero 可用 80/96，普通 section 不用。上下级必须可辨：区块 48 > 组 24 > 组件 12 > 控件内 8（按密度可整体降档）。同级严格等距。  
⑤ **定组件间距**：同组控件 12–16；同级卡片/列表项 16–24；同卡片内 8–12。标题→正文 8–12；正文→下一组 24–32；上一区块→下一节标题 48–64。**近=相关，远=不相关；标题离自己的正文更近，而离上一节更远。**  
⑥ **定组件内边距**：紧凑 8–12；标准 16；舒适 24；宽裕营销卡 24–32。**卡片 padding ≥ 卡内组件 gap**；卡片 gap 小于 section gap。用父级 `gap`，别用子项 margin 互抵。  
⑦ **交付决策单**：

```text
轨道 / 视口 / 密度：
栅格：__ columns；gutter __；页边距 __；max-width __
区块：section→section __；group→group __
组件：card gap __；card padding __；内部 gap __；标题→正文 __
响应式：__ 断点下折叠 / 重排 / 显隐 / 换导航
来源：规范数值 / 经验配方分别标清
```

断点动作和完整表见 [布局轨道与断点](references/layout-tracks.md)；数值出处见 [规范对照与裁决](references/standards-and-rationale.md)。

## 3. 间距刻度表（常规八档 + hero 例外）

常规核心为 4/8/12/16/24/32/48/64，`0` 只表示无留白。**20 / 40 / 56 / 160 已删除**：20→16/24，40→32/48，56→48/64，160→64。**80/96 只回收到页面级 hero**（见下），普通 section、卡片、后台与表格仍禁用。严禁 13、27、30 等任意值。

| Token | px | Tailwind（`gap-*` / `p-*` / `m-*` / `space-y-*` 同一后缀） | 优先用途（默认语义） |
|---|---:|---|---|
| `space-0` | 0 | `0` → `gap-0`、`p-0` | 重置、紧贴 |
| `space-4` | 4 | `1` → `gap-1`、`p-1` | 最紧的 icon↔label、tag 内距、细调 |
| `space-8` | 8 | `2` → `gap-2`、`p-2` | 标准 icon↔label、label↔helper、chip 组 |
| `space-12` | 12 | `3` → `gap-3`、`p-3` | 控件组 gap、label↔control、紧凑按钮竖内距 |
| `space-16` | 16 | `4` → `gap-4`、`p-4` | 标准内边距/组件 gap、移动端页边距 |
| `space-24` | 24 | `6` → `gap-6`、`p-6` | 标准卡片 padding、卡片/组 gap、平板及桌面页边距 |
| `space-32` | 32 | `8` → `gap-8`、`p-8` | 桌面页边距、紧凑区块 gap、大卡片 padding |
| `space-48` | 48 | `12` → `gap-12`、`p-12` | 默认区块 gap |
| `space-64` | 64 | `16` → `gap-16`、`p-16` | 宽松区块 gap、落地页 band（常规最大档） |
| `space-80` | 80 | `20` → `py-20`、`pt-20` | **仅页面级 hero** 的块向留白 |
| `space-96` | 96 | `24` → `py-24`、`pb-24` | **仅页面级 hero** 的块向留白（上限） |

- **Hero-only 条件**：80/96 只作为**页面最顶部、全页唯一**的 page-level hero 的垂直 `padding-block`（`py-20` / `py-24`、`pt-*` / `pb-*`），或 hero 与首个内容区之间的一层块向 gap；仅桌面 ≥1024 用，移动端 hero 仍用 48/64。不得拿来做 hero 内部标题/副文/CTA 间距、卡片、普通 section、后台页头、弹窗、表格或 Footer；也不得和下一节的 top padding 重复叠加。**不得用于横向。**
- **Tailwind 落地**：默认 `--spacing: .25rem`（root 16px）时，上表后缀通用；方向变体同理：`px-6` = 24、`mt-8` = 32、`space-y-4` = 16、`gap-x-3` = 12。`p-5/p-7/p-10/p-14` 等值虽在 Tailwind 中存在，**在本 Skill 中禁止作为通用 spacing**；`py-20` / `py-24`（80/96）也只准用在上述 hero。若改了 `--spacing`，整套等比重映射并复核。
- **Optical 例外**：`2 / 6 / 10` 只做 icon 光学微调（`gap-0.5`、`p-1.5`、`p-2.5` 等），不得用于卡片、组件或区块的正常间距；不属于核心白名单。
- `border: 1px`、line-height、宽高/侧栏 240/行高 56 等 size 值、自动居中的剩余空间都不算 spacing；宽高尺寸仍尽量落 4/8 网格。断点处可跳档，不能留半档或用 `clamp()` 生成 23.7px。完整映射与 CSS 见 [Spacing tokens](references/spacing-tokens.md)。

## 4. 自检清单

- [ ] 已写明轨道、视口、密度与假设；全程只有一种列制和一套断点。
- [ ] 列数、gutter、页边距、max-width 有取值与依据；没有混用轨道。
- [ ] 手写 padding / gap / margin 都在常规八档内；80/96 仅用于页面级 hero 的块向留白（非 hero 不得出现）；没有 20/40/56/160 或 13/27 类旧值；含 Tailwind 类名。
- [ ] 关系有层级：控件内 < 同组件 < 同组 < 卡片/组间 < 区块；同级取同值；不是全等距。
- [ ] 标题→正文 8–12；正文→下一组 24–32；上一区块→下一节标题 48–64；卡片 padding ≥ 卡内 gap，卡片 gap < 区块 gap。
- [ ] 英文正文 40–60 characters/line（M3）；中文正文 28–38 字/行（**经验值**）；宽屏设 max-width，正文不铺满。
- [ ] 至少检查 390 / 768 / 1440 或 HIG compact/regular、M3 的代表断点；有重排/折叠/显露/换导航，不是等比缩小。
- [ ] 真表格可横向滚动并有提示，其他内容不横向溢出；长标题、200% 文字缩放、空态/报错态不裁切不重叠。
- [ ] 触控目标 ≥44pt / 48dp；safe area 未遮挡；紧凑模式可关闭。
- [ ] 规范数值与经验配方分别标明；未把 4/8 体系或中文行宽说成 Apple HIG 原文。

## 附录（按需读取）

- [规范对照与裁决](references/standards-and-rationale.md) — 六套规范摘要、官方来源、冲突裁决、版本差。
- [布局轨道与断点](references/layout-tracks.md) — HIG / M3 / Fluent / Ant / Carbon / Atlassian 的完整表。
- [Spacing tokens](references/spacing-tokens.md) — token 映射、CSS、Tailwind、密度与例外。
- [留白原则与反模式](references/whitespace-and-antipatterns.md) — 层级梯子、卡片/标题细则、常见错误。
- [三个示例](references/examples.md) — A 移动设置页、B 后台列表，C 指向真实博客审计。
- [真实案例：博客首页间距审计](references/blog-home-audit.md) — `daomengsite.pages.dev` 的改前/改后与计算。
- [测试集](references/test-suite.md) — 3 个全新场景、必须项、一票否决与记录表。
- [为什么做这个 Skill](blog/why-interface-layout-design.md) — 发布用博客稿。
