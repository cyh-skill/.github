<h1 align="center">cyh · Claude Agent Skills</h1>

<p align="center">
  <b>Well-crafted, single-purpose skills for Claude Code / agents.</b><br>
  为 Claude Code / Agent 打造的、专注而精炼的技能集。
</p>

<p align="center">
  <img alt="Claude Code Skills" src="https://img.shields.io/badge/Claude%20Code-Skills-6C4FF6?style=flat-square">
  <img alt="License MIT" src="https://img.shields.io/badge/License-MIT-3fb950?style=flat-square">
  <img alt="Public data only" src="https://img.shields.io/badge/Public%20data-only-8b949e?style=flat-square">
</p>

---

### What is this? · 这是什么

A collection of **Agent Skills** — small, self-contained capabilities you drop into
Claude Code (`~/.claude/skills/`) to teach it one specific, repeatable job. Each skill
is a single repo: a `SKILL.md` plus the scripts it needs, no runtime lock-in.

一组 **Agent Skills**:每个都是可直接放进 Claude Code(`~/.claude/skills/`)、自包含的小能力,教会 Claude 干一件具体且可复用的事。一个 skill = 一个仓库,只有 `SKILL.md` + 所需脚本,不绑定任何运行时。

---

### Skills

| Skill | What it does · 做什么 | Stack |
|:--|:--|:--|
| [**cyh-field-graph**](https://github.com/cyh-skill/osint-field-graph)<br><sub>`osint-field-graph`</sub> | Find the *real* core people of any field by mapping its **endorsement graph** (following-BFS + cross-source ranking) — not by follower count.<br>用背书图谱(关注 BFS + 跨源排名)找出某领域**真正的核心人物**,而非按粉丝数排名。 | Shell · GitHub / OpenAlex |
| [**cyh-browser-skill**](https://github.com/cyh-skill/browser-skill)<br><sub>`browser-skill`</sub> | Drive your **real logged-in browser** — login-gated scraping, page interaction, multi-session isolation, humanized input, network interception, structured site adapters.<br>直连你**已登录的真实浏览器**:登录后抓取、页面交互、多会话隔离、拟人输入、网络拦截、结构化站点适配器。 | Node · CDP / Extension |
| [**cyh-artifact-share**](https://github.com/cyh-skill/artifact-share)<br><sub>`artifact-share`</sub> | Deploy a Claude **HTML artifact** to *your own* Cloudflare Pages and get a shareable permanent link — one project, one slug per page, redeploy to update in place.<br>把 Claude 生成的 **HTML 页面 / artifact** 部署到**你自己的** Cloudflare Pages,拿到可分享的永久链接:一个项目、每页一个 slug,重发同 slug 原地更新。 | Shell · Cloudflare Pages / Wrangler |


> 🚧 More skills on the way. · 更多技能陆续加入。

---

### Use a skill · 如何使用

```bash
# Clone a skill into Claude Code's skills dir — folder name = the SKILL.md `name`
git clone https://github.com/cyh-skill/osint-field-graph ~/.claude/skills/cyh-field-graph
```

Then just ask Claude Code in natural language; it auto-loads the matching skill when your request fits.

之后用自然语言向 Claude Code 提问即可 —— 命中时会自动加载对应 skill。

---

<p align="center"><sub>Public data only · 仅使用公开数据 &nbsp;·&nbsp; MIT Licensed &nbsp;·&nbsp; <a href="https://github.com/cyh-skill">github.com/cyh-skill</a></sub></p>
