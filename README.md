# catalyst-search-skill

> A bilingual **catalysis literature search skill** for AI agents. `SKILL.md` with host-specific metadata.

**⭐ GitHub — https://github.com/ANDYPENG09/catalyst-search-skill** · If this skill helps you, please **Star** the repo and check out the companion [`catalyst-design-skill`](https://github.com/ANDYPENG09/catalyst-design-skill).

## Introduction

A catalysis literature search skill. Given a catalyst topic, reaction type, or material system, it retrieves and organizes relevant papers from the open web (ScienceDirect / arXiv / OpenAlex / Google Scholar) into a structured literature matrix (title / authors / journal / year / DOI / reaction / catalyst system / key metrics / OA status / abstract highlights) + supporting conclusions + validation suggestions. Ranks by query fit, comparable protocols and traceable evidence. Uses GB/T 7714 style. Its output feeds directly into `catalyst-design-skill`.

## Compatibility

Uses the [Agent Skills](https://agentskills.io/specification) entry point with additional catalogue fields. Hosts and strict validators may handle these differently. Check discovery locally. Retrieval needs `WebSearch` and `WebFetch`.

## Install

**SkillHub CLI** (existing example, verify the current package name before use)
```bash
skillhub install catalyst-search
```

**Manual** — copy this repo into your tool's skills directory:
- Claude Code: `~/.claude/skills/catalyst-search/`
- OpenClaw: `~/.openclaw/skills/catalyst-search/`
- Hermes: `~/.hermes/skills/catalyst-search/`

## Structure
- `SKILL.md` — skill entry point
- `references/` — capabilities, reaction systems
- `templates/` — GB7714 citation, literature matrix
- [Acidic OER example](examples/acidic-oer.md) — one published experiment with separate electrode and cell results
- [Pt/PtNi annealing](examples/ptni-annealing.md) — trace six published conditions from synthesis through TEM, XRD and electrode testing. [Downloadable CSV](examples/ptni-annealing.csv)

## Pairs with
[`catalyst-design-skill`](https://github.com/ANDYPENG09/catalyst-design-skill) — catalyst design guidance skill

## Related Links
- 🔗 GitHub (source & issues): https://github.com/ANDYPENG09/catalyst-search-skill
- 🔗 Companion skill — [`catalyst-design-skill`](https://github.com/ANDYPENG09/catalyst-design-skill): turns this skill's literature matrix into concrete catalyst design advice
- 🛒 SkillHub: https://skillhub.cn/skills/catalyst-search-skill
- 🐾 ClawHub: https://clawhub.ai/andypeng09/skills/catalyst-search-skill

---

**⭐ GitHub — https://github.com/ANDYPENG09/catalyst-search-skill** · 如果本技能对你有帮助，欢迎点亮 **Star**，也欢迎试用配套的 [`catalyst-design-skill`](https://github.com/ANDYPENG09/catalyst-design-skill)。

## 简介

催化领域文献检索技能。根据催化剂主题 / 反应类型 / 材料体系，从开放网络（ScienceDirect / arXiv / OpenAlex / Google Scholar）检索并整理相关文献，输出结构化文献矩阵（标题 / 作者 / 期刊 / 年份 / DOI / 反应类型 / 催化剂体系 / 关键指标 / OA状态 / 摘要要点）+ 支撑结论 + 验证建议。优先匹配问题、测试条件可比且证据可追溯的文献。引用采用 GB/T 7714。其输出可直接作为 `catalyst-design-skill` 的输入。

## 兼容性

采用 [Agent Skills](https://agentskills.io/specification) 入口，保留平台扩展字段。严格校验器可能拒绝扩展字段，请按实际宿主核实识别情况。检索需要 `WebSearch` 和 `WebFetch`。

## 安装

**SkillHub CLI**（原示例，使用前核对当前包名）
```bash
skillhub install catalyst-search
```

**手动** — 将本仓库内容复制到对应工具的 skills 目录：
- Claude Code：`~/.claude/skills/catalyst-search/`
- OpenClaw：`~/.openclaw/skills/catalyst-search/`
- Hermes：`~/.hermes/skills/catalyst-search/`

## 结构
- `SKILL.md` — skill 入口
- `references/` — 能力边界、反应体系
- `templates/` — GB7714 引用、文献矩阵
- [酸性 OER 示例](examples/acidic-oer.md) — 区分公开论文中的电极与电解槽结果
- [Pt/PtNi 退火案例](examples/ptni-annealing.md) — 按六组文献条件核对制备、TEM、XRD 和电极测试结果。[数据 CSV](examples/ptni-annealing.csv)

## 配套
[`catalyst-design-skill`](https://github.com/ANDYPENG09/catalyst-design-skill) — 催化剂设计指导技能

## 相关链接
- 🔗 GitHub（源码与反馈）：https://github.com/ANDYPENG09/catalyst-search-skill
- 🔗 配套技能 —— [`catalyst-design-skill`](https://github.com/ANDYPENG09/catalyst-design-skill)：把本技能的文献矩阵转化为具体的催化剂设计建议
- 🛒 SkillHub：https://skillhub.cn/skills/catalyst-search-skill
- 🐾 ClawHub：https://clawhub.ai/andypeng09/skills/catalyst-search-skill
