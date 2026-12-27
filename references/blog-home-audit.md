# 真实案例：博客首页间距审计

审计对象：[daomengsite.pages.dev](https://daomengsite.pages.dev/)（[源码仓库](https://github.com/slh1464269762-collab/daomengsite)，Astro + Tailwind CSS）。

- **改前**：[`bbf464c`](https://github.com/slh1464269762-collab/daomengsite/tree/bbf464c)
- **改后**：[`58f6dbf`](https://github.com/slh1464269762-collab/daomengsite/tree/58f6dbf)
- **截图**：同一视口、同一内容，无颜色/字体/文案/结构改动；只调整 spacing 相关类。下图为 1440×900 的完整页面截图并排：

![博客首页改前改后对比：2635px 降到 2352px](../assets/blog-home-before-after.png)

## 1. 怎么审计

1. 用现有源码的 `main`（`bbf464c`）和改后提交（`58f6dbf`）在本地 `npm run build`、`npm run preview`。
2. 用本机 Chrome 无头模式访问 1440×900 与 390×844 视口，`prefers-reduced-motion: reduce`，滚动触发全部内容后截完整页。
3. 从 `getComputedStyle` 读取 padding / gap / margin / 元素边界，同时扫描首页涉及的 5 个源码文件里的 Tailwind spacing 类：`index.astro`、`PostCard.astro`、`Header.astro`、`Footer.astro`、`TagPill.astro`。
4. 把值按 [Spacing tokens](spacing-tokens.md) 的常规八档白名单归类（80/96 现为 page-level hero 专用，本案未采用）；共享的 `.site-container` 与 `.button-primary` padding 在 `global.css` 中核对。

## 2. 改前量到了什么

| 量 | 改前（1440×900） | 解读 |
|---|---:|---|
| 页面总高 | **2,635px** | 内容节奏偏长 |
| `.site-container` 左右 padding | 48px；移动端 20px，`sm` 32px | 20 是旧值，不是核心档 |
| `.site-container` grid 内宽 | 1216 − 96 = **1,120px** | 同是 1216 容器，横向留白吃掉 96px |
| Hero 上下 padding | **96 / 112px** | `sm:pt-24 sm:pb-28`，使用 96 与 112 |
| Hero 网格 gap | **80px** | 左侧标题与右侧简介卡拉得很开 |
| Hero 高度 | **605px** | 首屏只能看到「最近写下」标题 |
| H1 上边距 / 简介上边距 | 28 / 28px | 使用旧值 28 |
| 最新写作 section 上下 padding | 96 / 96px | 与下一 section 的 96/96 叠加 |
| 继续阅读 section 上下 padding | 96 / 96px | 精选卡底到下一节标题约 233px |
| 卡片区列 gap / 行 gap | 32 / 56px | `gap-x-8 gap-y-14`；行 gap 超出紧凑的 card gap |
| 精选卡图文 gap | **36px** | 28/36 不在 8 档白名单 |
| 通用卡片宽 | **352px** | 内容 1120 分摊 |
| Footer 顶部 margin | **128px** | `sm:mt-32`，与底部 padding 叠加 |
| 全页非零 spacing 取值 | **18 个**：4/8/10/12/16/20/24/28/32/36/40/48/56/64/80/96/112/128 | 其中 **10 个**不在最终 8 档核心中 |

我把「非零间距值」当作**类名统计**而非每个 DOM 盒的最终相邻距离：5 个文件共有 77 个 spacing 类，18 个不同非零 px 值。它们从 4 跨到 128，意味着同类关系会落到不同档；这不是字体或内容造成的，是间距没有统一。

### 三个真实问题

1. **区间太多、关系不稳定**：标题→简介、标题→CTA、卡片图文间距分别用 28/36；卡片与区块不是同一个阶梯。
2. **双重纵向 padding 把页面撑长**：首屏 padding 96/112 + grid gap80 + section 的 96/96，让首屏只有标题和介绍；页面要到 2635px 才结束。
3. **共享容器也有旧值**：`px-5 / sm:px-8 / lg:px-12`（20/32/48）和按钮 `px-5 py-2.5`（20/10）落在 20/40/56 旧刻度上。只改页面里的类不改共享层，会残留不一致。

## 3. 实际怎么改

只取核心 8 档（4/8/12/16/24/32/48/64）。20、40、56、80、96、112、128 全部离开首页 spacing。

**边界说明**：Skill 现在已把 80/96 恢复为仅页面级 hero 可用的垂直档位。这篇博客的 hero 改后仍选择 64/64，是**刻意采用的更紧凑版本**，不是 64 上限；若想让首屏更舒展，可把 `.home-hero .site-container` 改为 `sm:pt-20 sm:pb-20` 或 `sm:py-24`（仅此一处），其余 section 不动。不要把 80/96 加回普通 section。

| 位置 | 改前 | 改后（token） |
|---|---|---|
| `.site-container` 左右 padding | 20 / 32 / 48 | **16 / 24 / 32**；max-width 1216 保留，grid 内宽 1120→**1152** |
| `.button-primary` | `px-5 py-2.5`（20/10） | `px-6 py-2`（24/8）；`min-h-11` 44px 保留 |
| Hero 容器 | `pt-16 pb-20 sm:pt-24 sm:pb-28`（64/80→96/112） | `pt-12 pb-12 sm:pt-16 sm:pb-16`（48/48→64/64） |
| Hero 网格 gap | 56→80 | **48→64** |
| H1 / 简介的 `mt` | 28 / 28 | **24 / 24** |
| CTA 行 `mt` / 内部 gap | 36 / 20 | **32 / 16** |
| 简介卡 padding / 简介 `mt` | 24→28 / 20 | **24→32 / 16** |
| 两个内容 section 的上下 padding | 80/96 | **48 / 64**（`py-12 sm:py-16`） |
| section 标题下 `mb` | 40 | **32** |
| 最新卡片网格 gap | x32 / y56 | **x24 / y32** |
| 精选卡图文 gap / 非精选卡 `pt` / actions `mt` | 28→36 / 20 / 20 | **24→32 / 16 / 16** |
| 话题面板 | `px-6 py-10 sm:px-10 sm:py-12` | `px-6 py-8 sm:px-8 sm:py-12` |
| 话题列 gap | 32→56 | **32→48** |
| 话题链接 `mt` / tag gap | 20 / 10 | **16 / 8** |
| Footer margin-top / 上下 padding | 96→128 / 40→48 | **64 / 32→48** |
| Footer 内部 `mt` / 底行 gap | 40 / 20 | **32 / 16** |
| Header 主行 gap / 移动菜单 x | 20 / 20 | **16 / 16** |

代码落点：

- [首页 index.astro @ 58f6dbf](https://github.com/slh1464269762-collab/daomengsite/blob/58f6dbf/src/pages/index.astro#L19-L20)：Hero padding/gap、section padding、卡片网格、话题区。
- [PostCard.astro](https://github.com/slh1464269762-collab/daomengsite/blob/58f6dbf/src/components/PostCard.astro#L20-L51)：精选卡 gap、普通卡顶部留白、actions 上边距。
- [global.css](https://github.com/slh1464269762-collab/daomengsite/blob/58f6dbf/src/styles/global.css#L82-L84)：`.site-container`；[`.button-primary`](https://github.com/slh1464269762-collab/daomengsite/blob/58f6dbf/src/styles/global.css#L163-L164)。
- [Header.astro](https://github.com/slh1464269762-collab/daomengsite/blob/58f6dbf/src/components/Header.astro#L12) / [Footer.astro](https://github.com/slh1464269762-collab/daomengsite/blob/58f6dbf/src/components/Footer.astro#L8-L32)。
- 前后完整 diff：[bbf464c...58f6dbf](https://github.com/slh1464269762-collab/daomengsite/compare/bbf464c...58f6dbf)

保留未改的：品牌最大宽度 1216（`76rem`，是尺寸不是 spacing）、字体尺寸、圆角、颜色、阴影、文案和图像。博客首页原本不是显式 12-column 轨道；这次是间距审计，不借机重做信息架构。

## 4. 改后结果

| 量 | 改前 | 改后 | 变化 |
|---|---:|---:|---:|
| 页面总高（1440） | 2,635px | **2,352px** | **−283px（−10.7%）** |
| 页面总高（390） | 4,036px | **3,678px** | **−358px（−8.9%）** |
| Hero 高度（1440） | 605px | **529px** | −76px |
| Hero padding（1440） | 96 / 112 | **64 / 64** | 每边回到 64 档 |
| Hero grid gap | 80 | **64** | 减一档 |
| 内容内宽（1440） | 1,120px | **1,152px** | 页边距 48→32 后释放 32px |
| 通用卡片宽（1440） | 352px | **368px** | 每张多 16px 内容空间 |
| Footer 顶部（1440） | 2,381px | **2,106px** | 提前 275px |
| 非零 spacing 取值 | **18 个** | **8 个** | 只留 4/8/12/16/24/32/48/64 |
| 全页 spacing 类实例 | 77 | 76 | 少一个零散类 |

改后首屏能看到「最近写下」区和精选卡的一部分；「继续阅读」更早出现，三张卡的视觉位置更集中。**不是靠缩字号或删内容达到的**：字体、行高、文案和卡片数量完全没动。

## 5. 验证

- `npm run check`：0 errors / 0 warnings / 0 hints。
- `npm run build`：35 pages built，Pagefind 索引 35 页。
- `npm run test:build`：35 HTML pages、2455 local references，缺失文件/锚点 0。
- `npm run test:e2e`（`PLAYWRIGHT_CHANNEL=chrome`）：**26 passed**；含 390px 移动导航无横向溢出、主题切换、搜索、TOC、reduced motion 等。

## 6. 可复用的审计方法

1. 先 grep 源码，列出所有 spacing 取值——不要凭眼睛猜「太挤/太松」。
2. 记录固定视口的关键盒模型：容器 padding、grid gap、section padding、卡片 gap、Footer top。
3. 只改 spacing；保持字号、文案、颜色、宽高约束（必要时保留 min-height 可点目标）。
4. 重跑静态检查、构建、e2e，并用同视口截图验证页高与层级变化。
5. 报告「改前/改后/差值/对应 token」，不要把字体改动说成间距优化的功劳。
