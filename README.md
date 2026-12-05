# hegel-skill

**English** | [简体中文](./README.zh-CN.md) | [Deutsch](./README.de.md)

> **Most AI agrees with whatever you say—until you ask for the opposite view, and it argues that just as convincingly.** You wanted ground truth, not a smooth talker who can spin both sides. `hegel` fixes that.

If Hegel were a programmer—or any fact-driven problem-solver—he would never fall into that trap. By grounding every clash of opposites in verifiable facts, his dual-layer dialectics strip away surface framing to uncover the real core problem (`Q*`) and synthesize an elevated answer (`S*`).

## How It Thinks

Before answering or touching anything, `hegel` checks the facts and runs two dialectical loops:

| Layer | Thesis | Red-Team Antithesis | Sublation (*Aufhebung*) |
| :--- | :--- | :--- | :--- |
| **Question** | `Q` Literal ask | `¬Q` Opposite challenge (XY trap?) | **`Q*` True need** (or a plain **"No"**) |
| **Answer** | `S` First instinct | `¬S` Steelman opposite | **`S*` Elevated answer** (not a lazy compromise) |

When both sides sound plausible, `hegel` names what observable fact would flip its mind and runs the cheapest read-only check—skipping busywork that wouldn't change `Q*` or `S*`.

## Example: "What's for Dinner?"

**Husband asks AI:** *"Every night my wife asks 'What's for dinner?' and shoots down every restaurant I suggest! Give me 20 new restaurants so she'll finally pick one."*

**`hegel` replies:**

> **True Need `Q*`**: Say **"No"** to a 20-restaurant list—the last 5 nights show she isn't short on options; she's exhausted after work and tired of making choices. Throwing 20 more names at her will only earn 20 more *"hmm, not feeling it"* replies. The real issue is **decision fatigue**, not too few restaurants.
>
> **Sublated Answer `S*`**: Don't hand her a menu and don't gamble blind—ask **one zero-effort vibe question** (*"Warm soup, something crispy, or light & fresh?"*), then **take 100% ownership** of picking the place and ordering.
>
> ---
>
> #### Dialectical Reasoning
>
> 1. **Reality Anchors**: The last 5 rejections all happened after exhausting workdays when she was handed restaurant names that required checking distance and reviews.
> 2. **Request Dialectic (`Q` vs. `¬Q` -> `Q*`)**
>    - **`Q`**: List 20 new restaurants so she can choose.
>    - **`¬Q`**: Ask her zero questions—just order whatever you want.
>    - **Critique**: Agree with `Q`'s goal (a happy dinner), say **"No"** to 20 more choices; agree with `¬Q` on removing decision burden, disagree with ignoring her mood -> **`Q*`**.
> 3. **Answer Dialectic (`S` vs. `¬S` -> `S*`)**
>    - **`S`**: Narrow it to two options (*"Ramen or BBQ?"*).
>    - **`¬S`**: Skip asking altogether and surprise her with takeout.
>    - **Critique**:
>      - **On `S`**: Agree 2 beats 20; disagree when neither fits her mood and you're back to square one.
>      - **On `¬S`**: Agree initiative feels thoughtful; disagree with blind-guess risk (spicy hotpot when she wanted warm soup).
>    - **Sublation Logic**: Both assume you must guess *restaurant names* first. Break that shared premise (instead of compromising on "5 options"): **ask for the vibe, own the execution** -> **`S*`**.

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
