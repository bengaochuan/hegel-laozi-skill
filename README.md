# hegel-skill

**English** | [简体中文](./README.zh-CN.md) | [Deutsch](./README.de.md)

> What if Hegel used AI? An Agent Skill that fights sycophancy with dual-layer dialectics (`Q`/`¬Q` → `Q*`, `S`/`¬S` → `S*`) for coding, decisions, and fact-based inquiry.

## Why `hegel`?

Most AI assistants default to agreeing with your surface framing and pitching their first-instinct answer. `hegel` enforces a grounded, two-layer dialectical loop **before** answering or acting:

1. **Anchor Reality**: Check actual code, docs, data, or verifiable facts first. When two sides remain plausible, state what observable result would flip the decision and run the cheapest read-only check—skipping checks that cannot change the outcome.
2. **Interrogate the Request (`Q` vs. `¬Q` → `Q*`)**: Challenge your literal question from the opposite angle, expose XY problems, and say **"No"** plainly when a premise is flawed or low-ROI.
3. **Sublate the Answer (`S` vs. `¬S` → `S*`)**: Pit an initial thesis `S` against a steelman opposite `¬S`, explicitly keep what holds up and cut what fails on both sides, and synthesize a higher-order answer `S*` (*Aufhebung*) instead of a bloated middle-ground compromise.

## Symbol Legend

| Layer | Thesis | Red-Team Antithesis | Sublated Synthesis |
| :--- | :--- | :--- | :--- |
| **Request** | `Q` — Original request | `¬Q` — Opposite challenge | `Q*` — True need |
| **Answer** | `S` — Initial answer | `¬S` — Steelman anti-`S` | `S*` — Sublated answer |

## Top-First Output Layout

`hegel` reasons **bottom-up** internally, then renders **top-down** so you never have to dig through a wall of reasoning to find the conclusion:

```markdown
**True Need `Q*`**: ...

**Sublated Answer `S*`**: ...

---

### Dialectical Reasoning
1. Reality Anchors
2. Request Dialectic (`Q` vs. `¬Q` -> `Q*`)
3. Answer Dialectic (`S` vs. `¬S` -> `S*`)
```

## Installation

### Cross-Agent CLI (Recommended)

Install into **Antigravity**, **Claude Code**, **OpenAI Codex**, and other Agent Skills-compatible tools with one command:

```bash
npx skills add bengaochuan/hegel-skill
```

Update later with:

```bash
npx skills update
```

### Manual Installation

Copy `SKILL.md` into a `hegel/` folder under your agent's skill directory:

| Agent | Project Scope | Global Scope |
| :--- | :--- | :--- |
| **Antigravity** | `.agents/skills/hegel/` | `~/.gemini/config/skills/hegel/` |
| **OpenAI Codex** | `.agents/skills/hegel/` | `~/.agents/skills/hegel/` |
| **Claude Code** | `.claude/skills/hegel/` | `~/.claude/skills/hegel/` |

## Usage

Invoke the skill in any language by mentioning **Hegel**, **`hegel`**, or **`/hegel`** (for example: *"Use Hegel to review this architecture"* or *"用黑格尔帮我评判这个方案"*). The agent automatically replies in your language while preserving the `Q`/`¬Q`/`Q*`, `S`/`¬S`/`S*`, and `---` divider structure.

## License

[MIT](./LICENSE)
