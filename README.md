# interface-layout-design

可复用的「界面布局与间距设计」Agent Skill。适用于网页、App、企业后台、博客/内容和落地页；把 Apple HIG、Material 3、Fluent 2、Carbon、Atlassian Design 与 Ant Design 的布局规则收敛成一套可执行决策，而不是把六套规范并列堆在一起。

A reusable interface layout and spacing Agent Skill for designing or redesigning web pages, apps, admin dashboards, landing pages, forms, and cards. Trigger it for grids, gutters, margins, breakpoints, 4/8px spacing tokens, density, and whitespace hierarchy.

- GitHub：[slh1464269762-collab/interface-layout-design](https://github.com/slh1464269762-collab/interface-layout-design)
- skills.sh 目录页：[interface-layout-design](https://skills.sh/slh1464269762-collab/interface-layout-design/interface-layout-design)
- License：[MIT](LICENSE)

## 一键安装（npx skills）

用 `skills` CLI 安装当前 GitHub 仓库（需要 Node.js ≥22.20）：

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

`--agent` 可重复指定；具体 agent id、全局范围和 symlink/copy 模式以 [`skills` CLI 文档](https://github.com/vercel-labs/skills) 为准。`npx skills add` 本质是从 GitHub 下载 Skill，再把选中的 Skill 配到对应 agent 的 skills 目录。

## 手动安装目录

把整个 `interface-layout-design/` 目录放到下面任一位置，确保里面的 `SKILL.md` 位于目录根部。`~` 在 Windows 上对应 `%USERPROFILE%`。

| 平台 | 项目级（随仓库提交） | 用户级（本机所有项目） | 说明 |
|---|---|---|---|
| **Claude Code** | `.claude/skills/interface-layout-design/` | `~/.claude/skills/interface-layout-design/` | 官方文档：[Agent Skills](https://code.claude.com/docs/en/skills)；项目和用户目录都可直接复制整个目录。 |
| **Codex** | `.agents/skills/interface-layout-design/` | `~/.agents/skills/interface-layout-design/` | 官方文档：[Agent Skills – Codex](https://developers.openai.com/codex/skills)；Codex 会从当前目录向上到仓库根逐层扫描 `.agents/skills`。 |
| **Cursor** | `.agents/skills/interface-layout-design/`<br>或 `.cursor/skills/interface-layout-design/` | `~/.agents/skills/interface-layout-design/`<br>或 `~/.cursor/skills/interface-layout-design/` | 官方文档：[Agent Skills – Cursor](https://cursor.com/docs/skills)；这两个目录家族都被 Cursor 识别。 |
| **DeepSeek Harness (DSH)** | `<projectRoot>/.dsh/skills/interface-layout-design/` | `<DSH home>/skills/interface-layout-design/` | 必须是 skills 根目录的直属子目录，不支持用更深层的 `**/SKILL.md` 递归发现。本工作区已同步安装到项目级目录。 |

其他 Agent Skills 兼容宿主，把整个目录放到它自己的 skills 根目录即可；安装后确认宿主能找到 `interface-layout-design/SKILL.md`。如果不确定宿主目录，优先用上面的 `npx skills add`。

## 包内容

| 文件 | 用途 |
|---|---|
| [SKILL.md](SKILL.md) | 核心指令，一次可读完；含 1–7 节、三个短例与 3 个测试任务 |
| [LICENSE](LICENSE) | MIT 许可证 |
| [references/standards-and-rationale.md](references/standards-and-rationale.md) | 六套规范逐项摘要、官方来源、口径差异和冲突裁决 |
| [references/layout-tracks.md](references/layout-tracks.md) | HIG / M3 / Fluent / Ant / Carbon / Atlassian 的完整轨道与断点表 |
| [references/spacing-tokens.md](references/spacing-tokens.md) | 统一 token 白名单、原生映射、CSS、密度与落地页扩展 |
| [references/examples.md](references/examples.md) | 移动设置页、Ant 后台列表页、博客首页的完整数值与计算 |
| [references/test-suite.md](references/test-suite.md) | 3 个测试任务、必须项、一票否决和记录表 |

## 触发场景

触发例子：

- 「给这个 1440 的合同管理后台定一下栅格、间距和 768 的适配。」
- 「重排这个移动端设置页，告诉我每一层用什么 spacing。」
- 「落地页 hero 到卡片之间的距离不合理，按设计规范改一版。」

不触发例子：「润色这段文案」「优化这个接口的鉴权逻辑」「换一个主题色」。

`description` 已用英文写主触发词（UI layout、spacing、responsive、grid、breakpoint、dashboard、landing page、app、admin 等），并保留中文触发与不适用说明，便于 skills.sh 等目录站检索。

## 口径声明

- 数值来自规范正文时，标记「原」；由原文计算时标记「精」；统一裁决和默认配方标记「经」或「经验」。
- **Apple HIG 的 Layout 页没有全局 spacing 刻度或固定列数**。16/20pt 的页边距来自 Apple 官方开发者问答；其余以 4/8 token 映射是 Skill 的跨平台裁决。
- **Carbon 的 2026 页面已把 spacing scale 扩到 160px**；2–64 是产品 UI 的核心段，80/96/160 在 Skill 中限定为页面/营销留白。
- **M3 当前 layout guidance 不是固定 12-column 表**；4 列 compact / 8 列 foldable 是官方示例，不是所有页面的硬性列数。
- **Fluent 只给了 4px 基数和断点范围**；Skill 的 Web 轨道下每档列数、gutter、margin 是合成的默认配方，不是 Fluent 原文。

## 自检

修改后至少检查：

1. `SKILL.md` 的 YAML frontmatter 可解析，`name` 为 kebab-case，`description` 写明触发与不适用。
2. 所有正文引用的 `references/...` 文件存在；三个例子中的 margin/gap/padding 来自 token 白名单。
3. `references/test-suite.md` 的三题必须项和 `SKILL.md` 第 10 节的合格标准不矛盾。
4. 在全新对话不做提示地跑三题，三题全过；再跑一次「纯文案」反向测试，不应触发本 Skill。

## License

[MIT License](LICENSE) © 2026 slh1464269762-collab。可自由使用、修改、商用和再分发，请保留版权与许可声明。

最初制作：2026-12-23；最后更新：2026-12-27。参考页面及其访问日期见 [规范对照与裁决](references/standards-and-rationale.md)。
