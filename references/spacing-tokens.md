# Spacing tokens 与 Tailwind 落地

## 1. 收敛后的唯一白名单

**单位**：Web 用 CSS px；iOS 用 pt；Android 用 dp。**基数 4，主节奏 8。** 核心只有八档：

`4 / 8 / 12 / 16 / 24 / 32 / 48 / 64`（外加 `0` = 无留白）

原稿的 **20 / 40 / 56 / 80 / 96 / 160 全部删除**，不是隐藏档：20→16/24，40→32/48，56→48/64，80/96/160→64 或更低。原规范里确实有这些值，见 [规范对照与裁决](standards-and-rationale.md)；但本 Skill 的统一体系只保留上表。

| Token | px | rem* | 默认用途（经验语义，不是规范强制） | 数值依据（原始系统里有对应值） |
|---|---:|---:|---|---|
| `space-0` | 0 | 0 | 重置、无缝相接 | 各系统 |
| `space-4` | 4 | 0.25 | 最紧的 icon↔label、tag 内距、细调 | F size40；C 01；A .050；M nested 4 |
| `space-8` | 8 | 0.5 | 标准 icon↔label、label↔helper、chip 组 | F size80；C 03；A .100；M 100；Ant grid 8 |
| `space-12` | 12 | 0.75 | 控件组 gap、label↔control、紧凑按钮竖内距 | F size120；C 04；A .150；M 150 |
| `space-16` | 16 | 1 | 标准组件 gap、compact 页边距、表格内距 | F size160；C 05；A .200；M 200 |
| `space-24` | 24 | 1.5 | 标准卡片 padding、卡片/组 gap、平板及桌面页边距 | F size240；C 06；A .300；M 300 |
| `space-32` | 32 | 2 | 桌面页边距、紧凑区块 gap、大卡片 padding | F size320；C 07；A .400；M 400 |
| `space-48` | 48 | 3 | 默认区块 gap | F size480；C 09；A .600；M 600 |
| `space-64` | 64 | 4 | 宽松区块 gap、landing band（最大档） | C 10；A .800；M 800 |

\* rem 按 16px root 换算；推荐直接用 px，避免 root font-size 改变时把 layout spacing 一起缩放。若团队规定用 rem，也须保持等值。

**不再有 80/96/160 的“营销例外档”**：落地页同样最大到 64。需要更多空气感时用字号/行高/图片比例、减少内容或加 section 高度，不要换一套更大的间距表。**Ant 也没有官方完整 spacing token 表**；8 只是它的 grid unit。

## 2. Tailwind 类名对照表

以 Tailwind 默认 `--spacing: 0.25rem`、root 16px 为基准；`gap-*` / `p-*` / `m-*` / `space-y-*` 共用同一个数字后缀。`px-*`、`py-*`、`mt-*` 等方向类照此类推。

| Token | px | Tailwind 后缀 | gap 示例 | padding 示例 | margin / stack 示例 |
|---|---:|---:|---|---|---|
| `space-0` | 0 | `0` | `gap-0` | `p-0` | `mt-0`、`space-y-0` |
| `space-4` | 4 | `1` | `gap-1` | `p-1`、`px-1` | `m-1`、`space-y-1` |
| `space-8` | 8 | `2` | `gap-2` | `p-2`、`py-2` | `mt-2`、`space-y-2` |
| `space-12` | 12 | `3` | `gap-3` | `p-3`、`px-3` | `m-3`、`space-y-3` |
| `space-16` | 16 | `4` | `gap-4` | `p-4`、`px-4` | `m-4`、`space-y-4` |
| `space-24` | 24 | `6` | `gap-6` | `p-6`、`px-6` | `m-6`、`space-y-6` |
| `space-32` | 32 | `8` | `gap-8` | `p-8`、`px-8` | `m-8`、`space-y-8` |
| `space-48` | 48 | `12` | `gap-12` | `p-12`、`px-12` | `m-12`、`space-y-12` |
| `space-64` | 64 | `16` | `gap-16` | `p-16`、`px-16` | `m-16`、`space-y-16` |

**禁用**：虽然框架仍生成，但本 Skill 禁止把 `p-5 / gap-7 / p-9 / gap-10 / p-14 / p-20 / p-24 / p-28 / p-32` 等（对应 20/28/36/40/56/80/96/112/128）用于布局间距；也不得写 `p-[13px]`、`gap-[27px]`。如果项目覆盖了 `--spacing`，重新核对数值，别假设类名等于上表。

### Optical 例外（不属于核心白名单）

| 值 | Tailwind | 唯一允许的用途 |
|---:|---|---|
| 2 | `gap-0.5`、`p-0.5` | 图标笔画/徽标的光学微调 |
| 6 | `gap-1.5`、`p-1.5` | 小控件/图标重心校正 |
| 10 | `gap-2.5`、`p-2.5` | 小图标与文字对齐 |

它们来自 Fluent / Atlassian / M3 的小步长，但**不能**作为 card padding、section gap、表单字段间距。需要「微调 16」时改 grid/alignment，不要改成 18；18 不在任何白名单。

## 3. 可复制 CSS

```css
:root {
  --space-0: 0;
  --space-4: 4px;
  --space-8: 8px;
  --space-12: 12px;
  --space-16: 16px;
  --space-24: 24px;
  --space-32: 32px;
  --space-48: 48px;
  --space-64: 64px;
}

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

`box-sizing: border-box` 时 1296 已含左右 32 padding，grid 内宽 1232；如果改成 content-box，max-width 要写成 1232。`padding` 已经承担页边距，不要再用 `width: calc(100% - 2×margin)` 双扣。自动居中的余量不是 token，不要为了让它“落在刻度上”改成固定 margin。

## 4. 与原生 token 的对应

| 统一值 | Fluent ramp | Carbon | Atlassian | M3（8dp base） |
|---:|---|---|---|---|
| 4 | size40 | `$spacing-02` | `space.050` | nested 4dp |
| 8 | size80 | `$spacing-03` | `space.100` | `space100` |
| 12 | size120 | `$spacing-04` | `space.150` | `space150` |
| 16 | size160 | `$spacing-05` | `space.200` | `space200` |
| 24 | size240 | `$spacing-06` | `space.300` | `space300` |
| 32 | size320 | `$spacing-07` | `space.400` | `space400` |
| 48 | size480 | `$spacing-09` | `space.600` | `space600` |
| 64 | — | `$spacing-10` | `space.800` | `space800` |

原始体系里 Fluent 还有 20/28/36/52/56，Carbon 还有 2/40/80/96/160，Atlassian 还有 2/6/20/40/80，M3 还有 2/6/10/20/40/56/72；**均不作为本 Skill 的通用 spacing**。仅 2/6/10 以 optical 例外保留。M3 名称遵循 multiplier 规则（`space100=8dp`）；具体实现以项目 token 表为准。

## 5. 选值与密度

```text
同一控件 icon↔label → 4 / 8（optical 例外 2/6/10）
同组控件的元素 → 8 / 12
同组的不同控件 → 12 / 16
同级卡片 / 表单组 → 16 / 24
两组内容 → 24 / 32
两个页面区块 → 48（紧凑 32 / 宽松 64）
落地页两个 band → 64
```

| 密度 | 卡片 padding | 卡内 gap | 卡片 gap | 区块 gap |
|---|---:|---:|---:|---:|
| 宽松（营销/内容） | 24 / 32 | 12 / 16 | 24 | 64 |
| 标准（默认） | 16 / 24 | 8 / 12 | 16 / 24 | 48 |
| 紧凑（仅数据局部） | 12 | 8 | 16 | 32 |

无特别理由时从**标准**开始。紧凑模式只用于表格、筛选等局部，必须能关闭；不得缩小 44pt / 48dp 点击目标。**2/6/10 永远不属于这张密度表。**

## 6. 使用规则与取整

1. **先角色，后数值**。按关系挑档，不比大小；13 → 12（紧）或 16（标准）；27 → 24/32；30 → 24/32；35 → 32/48；52 → 48/64；70 → 64。**20/40/56 / 80+ 不再作为可选项**。
2. 间距靠父级 `gap` / Stack；别用子项 margin 互抵。检查最终相邻距离，防止 `gap 24 + margin-top 24 + padding 24` 叠成 72。
3. 响应式只换档：页边距 `32→24→16`，section gap `64→48→32`；不要在 `clamp()` 中生成 23.7px。gap 仍须是白名单值。
4. 文字放大时默认保留 spacing（M3）；换行、行高增长、容器 auto，不要用固定高度裁切。
5. `1px` 边框、焦点环、line-height、图标抗锯齿不属于 spacing；控件宽高、侧栏 240、行高 56 是 size，不是 `space-56`，但尺寸也建议落 4/8 网格。
6. **行宽**：英文正文 40–60 characters/line（M3）；中文正文 28–38 字/行（经验值，不是规范）。宽屏要 `max-width`，不要用增大 spacing 代替行宽控制。
7. 品牌已有 token 时建映射表（如 `brand.gap.md → space-16`），不要一边叫 `space200` 一边设置成 18。
