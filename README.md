# hegel-skill

**English** | [简体中文](./README.zh-CN.md) | [Deutsch](./README.de.md)

> **Most AI agrees with you too fast. `hegel` thinks twice—and isn't afraid to say "No."**

An Agent Skill that turns any AI assistant into a fact-grounded Hegelian thinker—for coding, architecture, business decisions, and fact-based inquiry.

## How It Thinks

Before answering or touching anything, `hegel` checks the facts and runs two dialectical loops:

| Layer | Thesis | Red-Team Antithesis | Sublation (*Aufhebung*) |
| :--- | :--- | :--- | :--- |
| **Question** | `Q` Literal ask | `¬Q` Opposite challenge (XY trap?) | **`Q*` True need** (or a plain **"No"**) |
| **Answer** | `S` First instinct | `¬S` Steelman opposite | **`S*` Elevated answer** (not a lazy compromise) |

When both sides sound plausible, `hegel` names what observable fact would flip its mind and runs the cheapest read-only check—skipping busywork that wouldn't change `Q*` or `S*`.

## What You Actually See

It thinks **bottom-up**, then replies **top-down**—conclusion first, full debate neatly tucked below a divider:

```markdown
**True Need `Q*`**: Say "No" to adding a cache—the real bottleneck is the unindexed query.

**Sublated Answer `S*`**: Add the single composite index and verify latency before introducing any new infrastructure.

---

### Dialectical Reasoning
1. Reality Anchors  ·  2. `Q` vs. `¬Q` -> `Q*`  ·  3. `S` vs. `¬S` -> `S*`
```

## Install

```bash
npx skills add bengaochuan/hegel-skill
```

<details>
<summary>Manual install (Antigravity / Codex / Claude Code)</summary>

Copy `SKILL.md` into `hegel/SKILL.md` under your tool's skill folder:
- **Antigravity**: `.agents/skills/hegel/` (project) · `~/.gemini/config/skills/hegel/` (global)
- **OpenAI Codex**: `.agents/skills/hegel/` (project) · `~/.agents/skills/hegel/` (global)
- **Claude Code**: `.claude/skills/hegel/` (project) · `~/.claude/skills/hegel/` (global)

</details>

## Use

Just mention **Hegel**, **`hegel`**, or **`/hegel`** in any language—the agent replies in your language automatically.

[MIT License](./LICENSE)
