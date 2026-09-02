<h1 align="center">cyh · Agent Skills & Tools</h1>

<p align="center">
  <b>Well-crafted, single-purpose skills and tools for Codex / Claude Code agents.</b><br>
  为 Codex、Claude Code 与 Agent 打造的专注技能与工具集。
</p>

<p align="center">
  <img alt="Claude Code Skills" src="https://img.shields.io/badge/Claude%20Code-Skills-6C4FF6?style=flat-square">
  <img alt="Licenses per repository" src="https://img.shields.io/badge/License-per%20repository-3fb950?style=flat-square">
  <img alt="Scoped agent tooling" src="https://img.shields.io/badge/Agent%20tooling-scoped-8b949e?style=flat-square">
</p>

---

### What is this? · 这是什么

A collection of **Agent Skills** — small, self-contained capabilities you drop into
Codex (`~/.agents/skills/`) or Claude Code (`~/.claude/skills/`) to teach it one
specific, repeatable job. Each skill is a single repo: a `SKILL.md` plus the scripts
it needs, no runtime lock-in.

一组 **Agent Skills**：每个都是可直接放进 Codex（`~/.agents/skills/`）或 Claude Code（`~/.claude/skills/`）的自包含小能力，教会 Agent 完成一件具体且可复用的事。一个 skill = 一个仓库，只有 `SKILL.md` + 所需脚本，不绑定任何运行时。

---

### Skills

| Skill | What it does · 做什么 | Stack |
|:--|:--|:--|
| [**cyh-field-graph**](https://github.com/cyh-skill/field-graph)<br><sub>`cyh-field-graph`</sub> | Find the *real* core people of any field by mapping its **endorsement graph** (following-BFS + cross-source ranking) — not by follower count.<br>用背书图谱(关注 BFS + 跨源排名)找出某领域**真正的核心人物**,而非按粉丝数排名。 | Shell · GitHub / OpenAlex |
| [**cyh-browser-skill**](https://github.com/cyh-skill/browser-skill)<br><sub>`cyh-browser-skill`</sub> | Drive your **real logged-in browser** through an Agent Window, safe tab borrowing, semantic observation, and an Extension/CDP sidecar.<br>通过 Agent Window、安全标签借还、语义观察与 Extension/CDP 侧车，操作你**已登录的真实浏览器**。 | Rust · CDP / Extension |
| [**cyh-artifact-share**](https://github.com/cyh-skill/artifact-share)<br><sub>`cyh-artifact-share`</sub> | Deploy a Claude **HTML artifact** to *your own* Cloudflare Pages and get a shareable permanent link — one project, one slug per page, redeploy to update in place.<br>把 Claude 生成的 **HTML 页面 / artifact** 部署到**你自己的** Cloudflare Pages,拿到可分享的永久链接:一个项目、每页一个 slug,重发同 slug 原地更新。 | Shell · Cloudflare Pages / Wrangler |
| [**cyh-flow**](https://github.com/cyh-skill/cyh-flow)<br><sub>`cyh-flow` · private</sub> | Run explicit Codex software-delivery workflows for planning, building, unattended convergence, read-only review, repairs, and persistent task pools — with strict authorization boundaries.<br>用显式 `$cyh-flow` 统一规划、实现、无人值守收敛、只读审查、修复与持久任务池，并严格保留提交、推送、PR 和部署的授权边界。 | Markdown · Codex · Multi-Agent |


> 🚧 More skills on the way. · 更多技能陆续加入。

---

### Tools · 工具

| Tool | What it does · 做什么 | Stack |
|:--|:--|:--|
| [**Skill Manager**](https://github.com/cyh-skill/skill-manager)<br><sub>`skill-manager` · private</sub> | Native macOS manager for GitHub-backed Codex and Claude Code skills. Keep one central checkout, switch each skill between managed-direct and Lazy cold-library modes, migrate existing installs, and update repositories in the background.<br>原生 macOS Skill 管理器：以 GitHub 中央工作副本为唯一来源，在托管直装与 Lazy 冷库之间切换，迁移现有安装，并在后台更新仓库。 | SwiftUI · SwiftPM · GitHub CLI |

---

### Use a skill · 如何使用

```bash
# Codex — folder name = the SKILL.md `name`
git clone https://github.com/cyh-skill/field-graph ~/.agents/skills/cyh-field-graph

# Claude Code
git clone https://github.com/cyh-skill/field-graph ~/.claude/skills/cyh-field-graph
```

Then follow each skill's invocation policy. CYH Flow loads only when you explicitly use `$cyh-flow ...` or select it from the skill picker.

之后按各 Skill 的调用策略使用；CYH Flow 仅在显式输入 `$cyh-flow ...` 或从 Skill 选择器中主动选择时加载。

---

<p align="center"><sub>Scoped agent tooling · 按任务边界使用 &nbsp;·&nbsp; License per repository &nbsp;·&nbsp; <a href="https://github.com/cyh-skill">github.com/cyh-skill</a></sub></p>
