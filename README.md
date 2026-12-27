# interface-layout-design

可复用的「界面布局与间距设计」Agent Skill。把 Apple HIG、Material 3、Fluent 2、Carbon、Atlassian Design 与 Ant Design 的布局规则收敛成一套可执行决策：先选轨道，再定栅格、最大宽度、区块、组件与内边距，常规只用八档核心 spacing；页面级 hero 额外可用 80/96。

A reusable UI layout & spacing Agent Skill for web pages, apps, admin dashboards, landing pages, forms, and cards. Trigger it for grids, gutters, margins, breakpoints, 4/8px spacing tokens, density, or whitespace hierarchy.

- GitHub：[slh1464269762-collab/interface-layout-design](https://github.com/slh1464269762-collab/interface-layout-design)
- skills.sh 目录页：[interface-layout-design](https://skills.sh/slh1464269762-collab/interface-layout-design/interface-layout-design)
- License：[MIT](LICENSE)

## 效果演示：真实博客首页审计

![博客首页间距审计：改前 2635px，改后 2352px；18 个非零 spacing 值收敛为 8 个](assets/blog-home-before-after.png)

对真实站点 [daomengsite.pages.dev](https://daomengsite.pages.dev/) 的首页做了一次只动 spacing 的审计：

- **页面总高** 1440px 视口：2,635px → **2,352px（−10.7%）**；390px 视口：4,036px → **3,678px（−8.9%）**。
- **非零 spacing 取值** 18 个 → **8 个**，全部落在 `4/8/12/16/24/32/48/64`。
- 字体、字号、行高、文案、颜色、图片一律没动；只把 20/28/36/40/56/80/96/112/128 等零散间距改成核心档。
- 改前/改后源码：[`bbf464c...58f6dbf`](https://github.com/slh1464269762-collab/daomengsite/compare/bbf464c...58f6dbf)；完整数据与逐项替换见 [博客首页间距审计](references/blog-home-audit.md)。

## 一键安装（npx skills）

需要 Node.js ≥22.20：

```bash
# 交互式：选择 Claude Code / Codex / Cursor 等 agent 和安装范围
npx skills add slh1464269762-collab/interface-layout-design

# 只装某一个 agent；默认项目级
npx skills add slh1464269762-collab/interface-layout-design --agent claude-code
npx skills add slh1464269762-collab/interface-layout-design --agent codex
npx skills add slh1464269762-collab/interface-layout-design --agent cursor

# 装到当前用户的所有项目：追加 --global（-g）；无交互：追加 --yes（-y）
npx skills add slh1464269762-collab/interface-layout-design --agent claude-code --global --yes

# 只预览仓库里有什么，不安装
npx skills add slh1464269762-collab/interface-layout-design --list
```

`--agent` 可重复指定；agent id、全局范围和 symlink/copy 模式以 [`skills` CLI 文档](https://github.com/vercel-labs/skills) 为准。

## 手动安装目录

把整个 `interface-layout-design/` 目录放到下面任一位置，确保 `SKILL.md` 在目录根部。`~` 在 Windows 上对应 `%USERPROFILE%`。

| 平台 | 项目级（随仓库提交） | 用户级（本机所有项目） | 说明 |
|---|---|---|---|
| **Claude Code** | `.claude/skills/interface-layout-design/` | `~/.claude/skills/interface-layout-design/` | 官方文档：[Agent Skills](https://code.claude.com/docs/en/skills) |
| **Codex** | `.agents/skills/interface-layout-design/` | `~/.agents/skills/interface-layout-design/` | 官方文档：[Agent Skills – Codex](https://developers.openai.com/codex/skills)；Codex 从当前目录向上到 repo root 扫描 `.agents/skills` |
| **Cursor** | `.agents/skills/interface-layout-design/` 或 `.cursor/skills/interface-layout-design/` | `~/.agents/skills/interface-layout-design/` 或 `~/.cursor/skills/interface-layout-design/` | 官方文档：[Agent Skills – Cursor](https://cursor.com/docs/skills)；两个目录家族均可 |
| **DeepSeek Harness (DSH)** | `<projectRoot>/.dsh/skills/interface-layout-design/` | `<DSH home>/skills/interface-layout-design/` | 必须是 skills 根目录的直属子目录，不支持 `**/SKILL.md` 递归发现；本工作区已安装 |

其他 Agent Skills 兼容宿主，把整个目录放进其 skills 根目录即可；不确定就用 `npx skills add`。

## 包内容

| 文件 | 用途 |
|---|---|
| [SKILL.md](SKILL.md) | **9.6KB 主文件**：只留轨道选择、决策流程、常规八档 + hero-only 80/96 + Tailwind、自检；示例与测试不再重复 |
| [LICENSE](LICENSE) | MIT 许可证 |
| [references/standards-and-rationale.md](references/standards-and-rationale.md) | 六套规范摘要、官方来源、冲突裁决、版本差 |
| [references/layout-tracks.md](references/layout-tracks.md) | HIG / M3 / Fluent / Ant / Carbon / Atlassian 完整轨道与断点表 |
| [references/spacing-tokens.md](references/spacing-tokens.md) | 常规八档 + hero-only 80/96 白名单、Tailwind 类名、CSS、原生映射、密度 |
| [references/whitespace-and-antipatterns.md](references/whitespace-and-antipatterns.md) | 层级梯子、标题与卡片细则、常见错误 |
| [references/examples.md](references/examples.md) | 移动设置页、Ant 后台列表页、真实博客首页入口 |
| [references/blog-home-audit.md](references/blog-home-audit.md) | **真实案例**：daomengsite 的改前/改后、计算、验证 |
| [references/test-suite.md](references/test-suite.md) | **新场景测试**：数据看板 / 电商详情页 / iPad 表单向导 |
| [assets/blog-home-before-after.png](assets/blog-home-before-after.png) | 真实首页改前/改后对比图 |
| [blog/why-interface-layout-design.md](blog/why-interface-layout-design.md) | 发布用文章：为什么做这个 Skill |

## 本轮更新

- **真瘦身**：主文件从约 26KB 降到 **9.6KB**（仍低于 10KB 上限）；示例、测试、细则全部下沉到 references，主文件只留链接。
- **去重**：示例只在 `references/examples.md`（C 指向真实审计），测试只在 `references/test-suite.md`，`SKILL.md` 不再复制一份。
- **新测试**：数据看板（Ant 24-col）、电商详情页（Fluent Web）、iPad 表单向导（HIG），不再复用示例原题。
- **间距收狠**：常规只留 **4/8/12/16/24/32/48/64**；**80/96 只给页面级 hero 的桌面垂直留白**（全页唯一，不用于卡片/普通 section）；20/40/56/160 删除；2/6/10 仅限图标 optical 例外；给出 Tailwind `gap-2` / `p-6` 对照。
- **中文行宽**：英文 40–60 characters/line（M3）；中文 28–38 字/行（**经验值，不是规范原文**）。
- **真实案例 + 对比图 + 博客稿**：见上；GitHub topics 为 `agent-skills`、`claude-skills`、`design-system`、`layout` 等，homepage 指向 skills.sh 目录页。

## 触发场景

- 「给这个 1440 的合同管理后台定一下栅格、间距和 768 的适配。」
- 「重排这个移动端设置页，告诉我每一层用什么 spacing。」
- 「落地页 hero 到卡片之间的距离不合理，按设计规范改一版。」

不触发：「润色这段文案」「优化这个接口的鉴权逻辑」「换一个主题色」。

`description` 已用英文写主触发词（UI layout、spacing、responsive、grid、breakpoint、dashboard、landing page、app、admin 等），并保留中文触发与不适用说明，便于 skills.sh 等目录站检索。

## 口径声明

- 数值来自规范正文时，标记「原」；由原文计算时标记「精」；统一裁决和默认配方标记「经」或「经验」。
- **Apple HIG 没有全局 spacing 刻度或固定列数**。16/20pt 页边距来自 Apple 官方开发者问答；4/8/12/16/24/32/48/64 是 Skill 的跨平台裁决。
- **原始规范里有更大的值**：Carbon 到 160、Fluent 到 56、Atlassian 到 80、M3 到 72；本 Skill 的常规白名单只保留八档（外加 0 与 optical 2/6/10），**80/96 仅作为页面级 hero 的垂直例外**，160 删除。来源列表说原值，不等于允许用。
- **M3 当前 layout guidance 不是固定 12-column 表**；4 列 compact / 8 列 foldable 是示例。
- **Fluent 只给 4px 基数和断点范围**；Web 轨道每档列数、gutter、margin 是经验默认配方。
- **中文 28–38 字/行**是为中文排版给出的经验口径，不冒充 M3 或其他规范。

## License

[MIT License](LICENSE) © 2026 slh1464269762-collab。可自由使用、修改、商用和再分发，请保留版权与许可声明。

最初制作：2026-12-23；本次更新：2026-12-27。参考页面及访问日期见 [规范对照与裁决](references/standards-and-rationale.md)；真实审计见 [博客首页间距审计](references/blog-home-audit.md)。
