# hegel-laozi-skill

**English** | [简体中文](./README.zh-CN.md) | [Deutsch](./README.de.md)

> **Most AI agrees with whatever you say—until you ask for the opposite view, and it argues that just as convincingly.** You wanted ground truth, not a smooth talker who can spin both sides. `hegel-laozi-skill` fixes that.

It wires two seemingly opposite minds into one reasoning engine: **Hegel's sword, paired with Laozi's brake**. Hegel smashes thesis against antithesis on hard facts to uncover the real problem (`Q*`) and forge a structural breakthrough (`S*`); Laozi then turns a cold eye on `S*` itself to ask whether it truly solved the contradiction—or just squeezed the balloon somewhere darker.

## How It Thinks

Before answering or touching anything, `hegel` anchors in verifiable facts and runs two complementary stages of thought:

### 1. Hegel: Dual-Layer Clash & Structural Breakthrough (*Aufhebung*)

Ordinary AI takes your prompt at face value; Hegel treats both your **question** and its own **first answer** as hypotheses to be smashed against their strongest opposites on hard evidence:

| Layer | Thesis | Red-Team Antithesis | Sublation (*Aufhebung*) |
| :--- | :--- | :--- | :--- |
| **Question** | `Q` Literal ask | `¬Q` Opposite challenge (XY trap?) | **`Q*` True need** (or a plain **"No"**) |
| **Answer** | `S` First instinct | `¬S` Steelman opposite | **`S*` Elevated answer** (breaks shared false premise; zero lazy compromise) |

Instead of splitting the difference 50/50, Hegelian sublation hunts down the **hidden flawed assumption shared by both `S` and `¬S`** and breaks it—keeping `S`'s upside while structurally eliminating `¬S`'s failure modes. When both sides remain plausible, it names what observable fact would flip its verdict and runs the cheapest read-only check first.

### 2. Laozi: Conservation Gate & Disciplined Subtraction (*Via Negativa*)

Hegel alone has a blind spot: smart people and frontier AIs suffer from **silver-bullet addiction**. Even when facing an inescapable real-world trade-off, they love inventing elaborate new systems to promise "the best of both worlds"—often making life worse than before. To stop that, `hegel` turns three principles from Laozi's *Dao De Jing* onto `S*` itself:

- **Watch the Pendulum (*Guan Fu* · 观复)**: Check historical baselines and past swings—is this an actual breakdown, or just the normal cost of doing things? Stop swinging endlessly between over-control and chaos.
- **Reversal at the Extreme (*Fan Zhe Dao Zhi Dong* · 反者道之动)**: Strip `S*` of immunity. Question the "clever" new solution itself—did it actually solve the problem, or just squeeze the balloon elsewhere (like adding five approval steps to stop rare mistakes, only to create rubber-stamping and gridlock)?
- **Subtract Daily (*Wei Dao Ri Sun* · 为道日损)**: When a clean structural fix exists, take **Hegel's path** (*Aufhebung*) and solve it at the root. Only when every new mechanism creates as much trouble as it saves, take **Laozi's path** (*Via Negativa*): admit there is no silver bullet, add zero new rules, keep what simply works, and cut only pure busywork.

## Example: "Build Me a Brutal Anti-Procrastination Schedule!"

**User asks AI:** *"I keep doomscrolling after work, and my last three study plans all collapsed by Day 3! Build me a strict 30-minute-block evening schedule with cash penalties for missed check-ins so I finally stop slacking!"*

**`hegel` replies:**

> **True Need `Q*`**: Say **"No"** to a 30-minute timetable and cash penalties—all three past plans broke on exhausting late-work nights, triggering guilt and total abandonment. The problem isn't weak discipline; it's **mistaking post-work mental exhaustion for laziness and trapping yourself in an over-control -> burnout -> quit pendulum**.
>
> **Sublated Answer `S*`**: Admit that exhausted nights can't be engineered away—**zero timetables, zero habit-tracker apps, zero penalties**. Accept rest on draining workdays, cut the single biggest trigger (**plug your phone in the living room when you get home**), count 5 minutes with an open book as a win, and save deep study for weekend mornings.
>
> ---
>
> #### Dialectical Reasoning
>
> 1. **Reality Anchors**: All 3 prior schedules collapsed after exhausting mid-week workdays, whereas on rested weekend mornings you already study 2 hours effortlessly without any tracker.
> 2. **Request Dialectic (`Q` vs. `¬Q` -> `Q*`)**
>    - **`Q`**: Enforce a rigid 30-minute evening schedule + fines to crush procrastination.
>    - **`¬Q`**: Drop studying altogether—evenings are meant for zoning out on the couch.
>    - **Critique**: Agree with `Q`'s goal of steady learning, say **"No"** to rigid blocks + fines (falsified 3 times already); agree with `¬Q` that post-work energy is depleted, disagree with abandoning growth -> **`Q*`**.
> 3. **Answer Dialectic (`S` vs. `¬S` -> `S*`)**
>    - **`S`**: Use a smart habit app with "skip tokens," streak-freeze credits, and a friend holding a cash deposit.
>    - **`¬S`**: Set zero rules and study purely whenever inspiration strikes.
>    - **Critique**:
>      - **On `S`**: Agree flexibility beats rigidity; disagree with rule overhead and deposit pressure breeding fake check-ins (flipping two pages at midnight just to save the money).
>      - **On `¬S`**: Agree zero guilt helps; disagree when a phone in hand guarantees "inspiration" never comes.
>    - **Sublation Logic**: Anti-`S*` check shows post-work cognitive fuel is a hard ceiling—any clever point or deposit system just trades streak anxiety for bookkeeping friction and performative check-ins (hitting the Conservation Floor). Reject new tracking machinery, accept low-output tired nights, and subtract the one pure friction source (taking the phone into the bedroom) -> **`S*`**.

## Install

```bash
npx skills add bengaochuan/hegel-laozi-skill
```

<details>
<summary>Manual install (Antigravity / Codex / Claude Code)</summary>

Copy `SKILL.md` into `hegel/SKILL.md` under your tool's skill folder:
- **Antigravity**: `.agents/skills/hegel/` (project) · `~/.gemini/config/skills/hegel/` (global)
- **OpenAI Codex**: `.agents/skills/hegel/` (project) · `~/.agents/skills/hegel/` (global)
- **Claude Code**: `.claude/skills/hegel/` (project) · `~/.claude/skills/hegel/` (global)

</details>

## Use

Invoke with **`/hegel`**, or mention **Hegel / Laozi** (`hegel` / `laozi` / `/laozi`) in any language—the agent replies in your language automatically.

[MIT License](./LICENSE)
