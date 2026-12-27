---
title: "为什么我把六套设计规范，压成了一张 8 档间距表"
date: 2026-12-27
description: "六套主流设计规范并不需要六份互相打架的答案。我做的 interface-layout-design Skill，先把产品分成轨道，再让所有 spacing 落到 4/8/12/16/24/32/48/64。"
tags: ["设计", "AI", "设计系统", "Agent Skill"]
---

让 AI 设计一个页面，最常看到的建议大概是「加一点留白」「用 16px gap」「卡片再呼吸一点」。问题是：哪一层该 16？为什么不是 24？如果上一个 gap 是 13，下一个是不是 27？

很多 AI 生成的界面看起来「差不多」，但细看没有节奏：标题和正文隔着 28，卡片内部 12，卡片之间 32，下一段又是 40。每个数字单独看都不离谱，放在同一页就互相不认识。

所以我没有再写一份「设计十原则」，而是把 Apple HIG、Material 3、Fluent 2、Carbon、Atlassian 和 Ant Design 放在一起，做成一个能直接跑的 Agent Skill：[interface-layout-design](https://github.com/slh1464269762-collab/interface-layout-design)。

## 六套规范，不必给六份答案

把六套规范逐页读完，最先发现的是它们并不在同一层回答同一个问题：

- Apple HIG 的 Layout 页几乎没有全局的 spacing 刻度，它讲的是 size class、safe area、对齐和缩进。所谓「Apple 的 8pt 网格」，并不是那一页的规定。
- Material 3 用 8dp 基准、5 个 width breakpoint、1–3 个 pane 和自适应栅格；它没有要求每个页面都是 12 列。
- Fluent 2 的 base unit 是 4px，有一串很细的 ramp；它给了断点范围，但没有规定每档必须有多少列、多少 gutter。
- Carbon 从 8px mini unit 出发，默认 16 列、2x Grid；Atlassian 用 8px 基数、12 列，固定宽 1296 / 864；Ant 是 24 列，示例画布 1440、内容区 1168。

如果继续把它们的数字都列给 AI，只会得到一份更大的「随你挑」菜单。真正要回答的是：**什么时候听谁的？**

我的裁决是按产品分轨道，而不是按数字投票：

| 产品 | 轨道 |
|---|---|
| 原生 iOS / iPadOS | HIG：size class、safe area、16/20pt 页边距 |
| 原生 Android | M3：8dp 基准、窗口断点、pane |
| 企业后台、数据密集 Web | 默认 Ant 24-column；已有 Carbon / Atlassian 品牌栈就整站沿用 16 / 12 列 |
| 通用网页、桌面 Web | Fluent 断点 + 12-column 默认配方 |
| 长文 | 在上面加 864px fixed-narrow 容器与中文行宽 |

一个产品只选一种列制和一套断点。混用 24 列和 12 列，不是「灵活」，只是让对齐失效。

## 留白也要收狠

第一版我把六套规范的 spacing 做了并集：0、2、4、6、8、10、12、16、20、24、32、40、48、56、64、80、96、160。看起来很有依据，用起来却等于没有刻度——18 个非零值，AI 仍然可以在 16 和 20 之间随手猜。

我一度把 80/96 也删掉了，结果 hero 被压到最多 64，显得局促。最终常规表只留八档：**4 / 8 / 12 / 16 / 24 / 32 / 48 / 64**；20、40、56、160 删掉（20→16/24、40→32/48、56→48/64、160→64）。80/96 重新放回来，但只准页面级 hero 在桌面用垂直 `padding-block`（全页唯一、块向、不叠加）；普通 section 仍然最大 64，卡片和后台更不许偷用 96。2、6、10 只做图标重心的 optical 微调，不能拿来撑卡片和区块。

收紧后的规则非常适合写进 AI 的上下文。它不再需要「觉得大一点更好看」，只需要回答：**这两个东西是什么关系？**

- 同一个控件里的 icon 和 label：4 / 8
- 同组控件：12 / 16
- 同级卡片：16 / 24
- 卡片组到下一个区块：48 / 64

你还可以直接把它翻成 Tailwind：`space-4 → gap-1 / p-1`、`space-8 → gap-2`、`space-16 → gap-4`、`space-24 → gap-6`、`space-32 → gap-8`、`space-48 → gap-12`、`space-64 → gap-16`。只有页面级 hero 才能出现 `py-20 / py-24`（80/96）。设计稿和代码终于可以说同一种语言。

## 中文行宽不能照抄英文

M3 提醒英文正文保持 40–60 characters/line。到了中文，如果也写「40–60 个字符」，一行会明显太宽：汉字更方，同样宽度里塞得下的意义更多。

这个 Skill 单独给了经验口径：**中文正文 28–38 字/行**。它明确标成经验值，不假称是哪套规范的原文。英文仍按 M3 的 40–60 characters/line。用 `max-width` 和容器管行宽，不要靠增大行间距制造「窄栏」的错觉。

## 我不拿假案例证明自己

规则说得再整齐，落地也可能翻车。所以我真的审计了自己的博客首页 [daomengsite.pages.dev](https://daomengsite.pages.dev/)。

改前，首页 5 个相关源码文件里出现 **18 个不同的非零 spacing 值**，从 4 一直到 128；Hero 上下 padding 是 96 / 112，网格 gap 80，下面的 section 又是 96 / 96，整页高 2,635px。许多值来自 Tailwind 的 `px-5`、`py-2.5`、`gap-14`、`mt-32`——单独看都不算错，放在一起就没有统一刻度。

我只改了 spacing 类：Hero 的 96/112 → 64/64，网格 80 → 64，section 的 96 → 64，卡片网格 32/56 → 24/32，容器 padding 20/32/48 → 16/24/32；字体、字号、行高、文案、颜色、图片全没动。

结果：

- 全页非零 spacing 值：**18 个 → 8 个**，全部在 `4/8/12/16/24/32/48/64` 内。
- 1440px 页面高度：**2,635px → 2,352px（−10.7%）**。
- 390px 页面高度：**4,036px → 3,678px（−8.9%）**。
- `astro check` 0 error，构建 35 页，26 个 Playwright 测试全过。

改前改后的完整截图与逐项映射都在 [博客首页间距审计](https://github.com/slh1464269762-collab/interface-layout-design/blob/main/references/blog-home-audit.md)。它比「假设有一个博客首页」更有说服力，也帮我抓到共享容器和按钮上的旧值——只改页面组件是抓不到的。

## 给 AI 的 Skill 应该长什么样

最后我把主文件从约 26KB 砍到了 **9.6KB**，只留四件事：

1. 先选哪条轨道及其硬约束；
2. 六步布局决策流程；
3. 常规八档 + hero-only 80/96 的 spacing token 与 Tailwind 对照；
4. 交付前自检。

示例、六套规范的证据、真实审计、反模式与新测试全部下沉到 `references/`。主文件不再放一遍示例和测试，避免改一处漏一处。

新测试也不再拿示例原题凑数，而是三个没见过的场景：**实时数据看板**（Ant 24 列与信息层级）、**电商商品详情页**（中文行宽、两栏转单列与手机购买栏）、**iPad 表单向导**（HIG size class 与 Dynamic Type）。通过的硬标准是：没有任意值、没有已删除的旧刻度、没有 false claim，并且层级能解释。

## 它也有限制

这是一个 layout 与 spacing Skill，不负责文案、品牌色、插画或后端逻辑。它不会替你决定产品最重要的内容是什么，也不保证每个页面都好看。它做的是把「为什么这里用 24 而不是 20」变成可检查、可复用、能被 AI 执行的判断。

如果你也厌倦了 AI 端上来的「清一色 gap-4」，可以试试：

```bash
npx skills add slh1464269762-collab/interface-layout-design
```

仓库在 [GitHub](https://github.com/slh1464269762-collab/interface-layout-design)，目录页在 [skills.sh](https://skills.sh/slh1464269762-collab/interface-layout-design/interface-layout-design)。有问题、不同意见或在你项目里的实际效果，欢迎来 Issue 里聊。
