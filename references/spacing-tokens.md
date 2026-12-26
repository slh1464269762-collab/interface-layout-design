# Spacing tokens

## 1. 唯一白名单

**单位**：Web 用 CSS px；iOS 用 pt；Android 用 dp。**基数 4，主节奏 8。** token 名字里的数字就是逻辑像素值，因此跨端仍叫 `space-16`，实际落到 16px / 16pt / 16dp。

| Token | px | rem* | 角色 | 不能拿它做 | 出现该数值的规范 |
|---|---:|---:|---|---|---|
| `space-0` | 0 | 0 | reset / 无缝相接 | — | 各规范都有 0 |
| `space-2` | 2 | 0.125 | optical：图标笔画、徽标微调 | stack gap、卡片 padding | Fluent 2、Carbon、Atlassian |
| `space-4` | 4 | 0.25 | 最紧的 icon↔label、tag 内距 | 区块间距 | Fluent（base）、Carbon、Atlassian、M3 |
| `space-6` | 6 | 0.375 | optical：小控件重心 | 标题↔正文、卡片间距 | Fluent、Atlassian、M3 |
| `space-8` | 8 | 0.5 | 标准 icon↔label、label↔helper | 大区块间距 | F、C、A、M；An 为 grid 基数（无 token 表） |
| `space-10` | 10 | 0.625 | optical：小图标/文字对齐 | 卡片 padding、section gap | Fluent、M3 |
| `space-12` | 12 | 0.75 | 控件 gap、label↔control、紧凑按钮竖 padding | 页面区块间距 | Fluent、Carbon、Atlassian、M3 |
| `space-16` | 16 | 1 | 标准组件 gap/内边距、compact 页边距、表格单元格 | 大区块间距 | Fluent、Carbon、Atlassian、M3 |
| `space-20` | 20 | 1.25 | 紧凑列表行、较宽控件组、中等卡片 padding | 默认主要 padding | Fluent、Atlassian、M3 |
| `space-24` | 24 | 1.5 | 标准卡片 padding、卡片/组 gap、页边距 | — | Fluent、Carbon、Atlassian、M3 |
| `space-32` | 32 | 2 | 桌面页边距、紧凑 section gap、大卡片 padding | 控件内间距 | Fluent、Carbon、Atlassian、M3 |
| `space-40` | 40 | 2.5 | 大组间距、面板 padding | 默认主 padding | Fluent、Carbon、Atlassian、M3 |
| `space-48` | 48 | 3 | 默认区块 gap、移动端 landing band | 控件 gap | Fluent、Carbon、Atlassian、M3 |
| `space-56` | 56 | 3.5 | 舒适行高、较大内部间距 | 通用 section gap | Fluent、M3 |
| `space-64` | 64 | 4 | 桌面 section gap、landing band | 卡片内 gap | Carbon、Atlassian、M3 |
| `space-80` | 80 | 5 | landing 桌面 section | 产品后台 UI | Carbon、Atlassian |
| `space-96` | 96 | 6 | landing hero 上下、桌面大 band | 产品后台 UI | Carbon |
| `space-160` | 160 | 10 | 仅营销 hero 的大留白 | 普通 section、任何产品 UI | Carbon |

\* rem 按 16px root 换算，仅供对照；推荐直接用 px，避免 root font-size 变化时把 layout spacing 一起缩放。若团队以 rem 为唯一单位，也必须保持与上表等值。

**原始依据小结**

- Fluent：4px base；ramp 到 56（本表没有收 28/36/52）。
- Carbon：2,4,8,12,16,24,32,40,48,64,80,96,160；本表取了全部。
- Atlassian：8px base；0,2,4,6,8,12,16,20,24,32,40,48,64,80。
- M3：8dp base，`space100=8dp`；覆盖 0×–9×（到 72dp），并允许 2,4,6,10 nested。
- Ant：8 为 grid unit；没有官方完整 spacing token 表，所以不把某一格说成「Ant 规定」。
- Apple HIG：没有通用 spacing 表；16/20pt 是 compact/regular 页边距，不是这张表的来源。

## 2. 可复制 CSS

```css
:root {
  --space-0: 0;
  --space-2: 2px;
  --space-4: 4px;
  --space-6: 6px;
  --space-8: 8px;
  --space-10: 10px;
  --space-12: 12px;
  --space-16: 16px;
  --space-20: 20px;
  --space-24: 24px;
  --space-32: 32px;
  --space-40: 40px;
  --space-48: 48px;
  --space-56: 56px;
  --space-64: 64px;
  --space-80: 80px;
  --space-96: 96px;
  --space-160: 160px;
}
```

容器写法（`padding` 承担页边距，不要再从 width 里减一次）：

```css
.container {
  box-sizing: border-box;
  width: 100%;
  max-width: 1296px;
  margin-inline: auto;
  padding-inline: var(--space-32);
}

@media (max-width: 1023px) {
  .container { padding-inline: var(--space-24); }
}

@media (max-width: 639px) {
  .container { padding-inline: var(--space-16); }
}
```

这里用 `box-sizing: border-box`，所以 1296px 已包含左右 32px 的 padding，grid 内宽为 1232px。如果要用 content-box，请把 max-width 写成 1232px，不要两边混着写。

## 3. 与原生 token 的映射

| 统一值 | Fluent ramp | Carbon | Atlassian | M3（8dp base） |
|---:|---|---|---|---|
| 2 | size20 | `$spacing-01` | `space.025` | nested 2dp |
| 4 | size40 | `$spacing-02` | `space.050` | nested 4dp |
| 6 | size60 | — | `space.075` | nested 6dp |
| 8 | size80 | `$spacing-03` | `space.100` | `space100` |
| 10 | size100 | — | — | nested 10dp（如 `space125`） |
| 12 | size120 | `$spacing-04` | `space.150` | `space150` |
| 16 | size160 | `$spacing-05` | `space.200` | `space200` |
| 20 | size200 | — | `space.250` | `space250` |
| 24 | size240 | `$spacing-06` | `space.300` | `space300` |
| 32 | size320 | `$spacing-07` | `space.400` | `space400` |
| 40 | size400 | `$spacing-08` | `space.500` | `space500` |
| 48 | size480 | `$spacing-09` | `space.600` | `space600` |
| 56 | size560 | — | — | `space700` |
| 64 | — | `$spacing-10` | `space.800` | `space800` |
| 80 | — | `$spacing-11` | `space.1000` | — |
| 96 | — | `$spacing-12` | — | — |
| 160 | — | `$spacing-13` | — | — |

空白格表示该原系统没有这个 token，不代表错误；使用统一表时仍可写统一 token，或按目标平台的 scale 映射到最近的**语义等价**值。M3 的 nested token 名遵循 multiplier 规则（如 space225=18dp）；具体实现以项目的 Compose token 表为准，不要自行生成不存在的 token。

**Ant 的映射**：以 8px grid unit 为准；4/8/16/24/32 的组件使用可保留，但不声称来自官方 spacing token。后台中超过 64 的间距在本 Skill 里不使用。

## 4. 选值流程

```text
这段空白是在分开什么？
├─ 同一个控件的 icon 与 label？ → 4 / 8（icon optical 可 2/6/10）
├─ 同组控件的元素？ → 8 / 12
├─ 同组的不同控件？ → 12 / 16
├─ 同级卡片 / 表单组？ → 16 / 24
├─ 两组内容？ → 24 / 32
├─ 两个页面区块？ → 48 / 64（标准）
└─ 落地页的两个 band？ → 64 / 80 / 96
```

选择时只判断**关系层级**和**信息密度**，不要拿吸管量出一个像素再倒推。

### 密度对应的默认组合

| 密度 | 卡片 padding | 卡内 gap | 卡片 gap | 区块 gap |
|---|---:|---:|---:|---:|
| 宽松（营销/内容） | 24 / 32 | 16 / 24 | 24 | 64 / 80 |
| 标准（默认） | 16 / 24 | 8 / 12 | 16 / 24 | 48 / 64 |
| 紧凑（仅数据局部） | 12 / 16 | 8 | 12 / 16 | 32 / 48 |

无特别理由时从**标准**开始：卡片 padding 24（较大的卡）或 16（列表/表单卡），卡内 gap 12，卡片间 16，区块 48。这不是六套规范共同强制，是本 Skill 的默认配方。

### 取整裁决

| 设计稿/需求里的值 | 不要保留 | 按角色改写 |
|---:|---|---|
| 13 | 13 | 组内紧 spacing → 12；标准 padding → 16 |
| 27 | 27 | 组间 → 24；更大组间 → 32 |
| 30 | 30 | 24 或 32（看层级） |
| 35 | 35 | 32 或 40 |
| 52 | 52 | 48 或 64（Fluent 的 52 不进统一表） |
| 70 | 70 | 64 或 80 |

只有 1px 边框、焦点环、图标 glyph 内描边的抗锯齿补偿可以不进 spacing token；它们不是留白。

## 5. 使用规则与反例

1. **不要用 2px 来「微调」已经成体系的 16px 间距**。2/6/10 专门给图标/文字重心；整体对齐问题应改 grid 或 token，不是乱加 2。
2. **不要在同一组里混 16 和 20**。20 是降密度或较宽控件的整档选择；不是 16 的视觉补丁。
3. **间距要靠父容器 gap**。Fluent 和 Carbon 都鼓励用 Stack/gap，而不是子项 margin 相互抵消；这样 recycle 列表的末项不用额外清零。
4. **不要使用多重空白的叠加**。`gap 24 + 子项 margin-top 24 + section padding 24` 会造成 72 的视觉间距；在布局层检查最终相邻距离。
5. **文字放大时默认保留 spacing**（M3）。给文字容器高度 = auto、允许换行/竖排；不要用固定高度再把 padding 缩小去塞。
6. **响应式只换档**。可在断点把页边距 32→24→16、section gap 64→48→32；不要在 `clamp()` 里插值出 23.7px。若必须流式，gap 在断点间仍可用单档 token。
7. **品牌体系已有自己的 token 名**时，做映射表（如 `brand.gap.md → space-16`），保留原 token 与统一 token 的一一对应，不要一边叫 space200 一边把它设成 18。
8. **2px/4px 不用于默认正文行距**：line-height 是 typography 参数，不是 spacing token；不要把它们混为一个表。

## 6. 落地页扩展

只在内容型/营销页面使用：

- 页面级 section 之间 80 或 96；hero 的上下可 96；普通 band 之间 64。
- 卡片 padding 最多 32，正文仍锁 40–60 字符/行；宽度用 1296 容器或为营销内容自定义更窄容器。
- 160 仅留给 hero 或展示型空白；**不要**在 Ant 后台、表格、表单使用 80/96/160。
- 全宽背景可与内容网格分离：背景通栏，文字和卡片仍对齐到容器（参考 M3 的 margin ruler 可以有 wiggle room，但要有明确边界）。
