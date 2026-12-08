# How to Put Hegel and Laozi Into an AI (`hegel-laozi-skill`)

**English** | [简体中文](./README.zh-CN.md) | [Deutsch](./README.de.md)

AI sycophancy drives me nuts.

You ask: "What do you think of Option A?"  
It says: "Option A is brilliant—practically flawless."  
You follow up: "What about Option B?"  
It pivots immediately: "Now that you mention it, Option B is actually even better."

If you're just looking for a digital pep talk or some emotional validation, that's totally fine. But the moment you want to have a serious conversation, this **people-pleasing reflex** starts to feel unsettling—you can never tell whether it's genuinely thinking with you or just telling you what you want to hear.

So I built this Skill to fix it.

---

## The Core Idea: Two Dialectics for Two AI Flaws

Strip away the politeness, and AI sycophancy really comes down to two annoying habits: **it bends whichever way the wind blows, and it pretends to have an answer for everything.**

To tackle both, I wired **Hegel** and **Laozi** into its reasoning loop—one to push forward and break bad premises, the other to hit the brakes.

### 1. Hegel: Curing the "Weathervane"

The AI's first bad habit is agreeing with whatever premise you hand it: pitch A, and it gives you ten reasons why A is great; switch to B, and it effortlessly invents a case for B.

To cure this weathervane mentality, we use **Hegelian dialectics**. It's an **active, forward-pushing** way of thinking: whenever an idea or plan is put on the table, the AI is forced to stop nodding along, actively construct the opposite view, and even challenge the premise of your question itself. Then it synthesizes both sides through **sublation (*Aufhebung*)**—digging up the real underlying problem to arrive at a sharper, higher-order answer.

In practice, it runs both *your question* and *its own solution* through a head-on clash:

| Stage | Thesis (Starting Point) | Antithesis (Forced Pushback) | Sublation (*Aufhebung*) |
| :--- | :--- | :--- | :--- |
| **Questioning** | `Q` Your original prompt | `¬Q` Reverse interrogation (Is the premise itself flawed?) | **`Q*` Real intent** (Says **"No"** straight to bad premises) |
| **Answering** | `S` Initial solution | `¬S` Strongest counter-case (Hunts for fatal flaws) | **`S*` Elevated answer** (No weak compromises—dismantles shared false assumptions) |

It never lazily splits the difference between the two sides. Instead, it grounds itself in objective facts, keeps what actually holds water, and throws out the broken assumptions.

### 2. Laozi: Curing the "Illusion of Omnipotence"

The AI's second bad habit is that it *always* hands you a solution. Talk to it long enough and you start to buy into a false illusion—that it knows everything, and that every problem in the world can be solved.

In reality, plenty of problems simply don't have a clean solution (think of any classic "impossible trinity"), yet an AI will almost never admit it. Even with Hegel's critical rigor, an AI still falls into the trap of trying to engineer a "perfect fix."

To counter this, we bring in **Laozi's dialectics of *Wu Wei* (*Via Negativa*)**. Whenever the AI proposes a plan and explains *why it can be done*, we force it to ask the flip side: **What unintended consequences will doing this trigger?**

More often than not, the friction and side effects of meddling outweigh the gains. Sometimes, **not doing it** is the smarter move; sometimes the right answer isn't forcing a change, but stepping back and **subtracting**. Before delivering its final answer `S*`, the AI runs it through three Laozi checkpoints:

- **See the baseline (*Wu yi guan fu*)**: Is this actually a broken anomaly, or just the normal, unavoidable cost of doing this thing?
- **Watch for blowback (*Fan zhe dao zhi dong*)**: Even if `S*` looks brilliant, does it genuinely solve the issue, or is it just playing whack-a-mole? (Like adding ten approval layers to prevent one minor mistake, only to turn the whole team into rubber-stampers.)
- **Subtract when there's no silver bullet (*Wei dao ri sun*)**: If rethinking the structure truly fixes it, take Hegel's path. If every new fix just creates an equal amount of new headaches, take Laozi's path—admit upfront that there's no perfect answer, stop adding new rules, and simply cut out the wasted effort.

---

In short, here is how they split the work:

- **Hegel** is active and forward-moving: using critique and sublation to uncover the real problem and push toward a better solution.
- **Laozi** is restrained and backward-stepping: using *Wu Wei* and subtraction to puncture the illusion of omnipotence and remind you when stepping back is the better move.

---

## Example in Action: "A 5-Day Trip to Japan"

**You ask the AI:** *"First time going to Japan. I took 5 days off and want to visit Tokyo, Kyoto, and Osaka. Can you plan an itinerary for me?"*

A standard AI will almost certainly reply with *"Absolutely! Here's a tight yet rewarding classic golden route,"* complete with early-morning Shinkansen trains, luggage forwarding, and open-jaw flights—pretending that if you optimize the logistics hard enough, you can magically pull off "5 days + 3 cities + relaxing." With this Skill enabled, here's how it responds instead:

> **Real Intent `Q*`**: Say **no** to "casually seeing three cities in 5 days"—that's a physical **impossible trinity** that no amount of route optimization can solve. The reason you named Tokyo, Kyoto, and Osaka isn't because you want to check boxes on a map; it's because you want **variety** (both modern metropolis energy and old-world temple charm).
>
> **Elevated Answer `S*`**: **Cut the cross-country transit and get variety through a "single base + short day trip" setup**—stay in Tokyo for all 5 days (no hotel-hopping, no Shinkansen burn), soak up the big city, and take a 1-hour local train to **Kamakura** or **Kawagoe** for that Kyoto-style mix of ancient temples, historic streets, and traditional atmosphere. Cap it at **one** day trip max, pick just one main anchor per day, and leave the rest open.
>
> ---
>
> #### Reasoning Breakdown
>
> 1. **Ground Truth First**: Getting from Tokyo to Kansai (Kyoto/Osaka)—factoring in packing, checkout, station transfers, and checking into a new hotel—realistically eats half a day each way. Add airport transit on your arrival and departure days, and cross-region travel wipes out over a third of a 5-day trip.
> 2. **Question Dialectics (`Q` vs. `¬Q` → `Q*`)**
>    - **`Q`**: Hit Tokyo, Kyoto, and Osaka in 5 days without feeling rushed.
>    - **`¬Q`**: Five days is too short—just pick one city (e.g., do a deep dive into Tokyo) and skip the whirlwind tour.
>    - **Sublation**: Reject the false premise in `Q` ("three cities across regions + relaxed"), while preserving your genuine desire for **diverse experiences (modern + historic)**. Accept the restraint of `¬Q` ("stay put, don't switch hotels"), while breaking the assumption that staying in one city means a one-note trip → **`Q*`** (anchor in one well-connected hub that delivers variety without the transit burnout).
> 3. **Solution Dialectics (`S` vs. `¬S` → `S*`)**
>    - **`S`**: Use Tokyo as a base and pack the calendar with day trips—Kamakura for temples, Hakone for hot springs, Yokohama for the bay—to max out variety.
>    - **`¬S`**: Stay strictly inside central Tokyo with zero plan and just wing it.
>    - **Laozi Check (Blowback Test)**: Stuffing 5 days with two or three suburban day trips (`S`) to compensate for skipping Kyoto and Osaka just trades "Shinkansen exhaustion" for "waking up early every day to catch commuter trains" (classic whack-a-mole). Since human energy and vacation length are hard caps, stop adding density and **subtract** instead: one hotel for the whole trip, at most **one** historic day-trip town (like Kamakura or Kawagoe), and give the rest of your time back to wandering and doing nothing → **`S*`**.

---

## Install

### Everyday Chat Users (Claude / ChatGPT / Gemini / Grok)

Major AI chat apps now natively support the open **`SKILL.md` (Agent Skills)** standard—just download [`SKILL.md`](./SKILL.md) (or the repo `.zip`) and import it directly:

- **Claude (Web / Desktop)**: Go to `Customize → Skills` (or `Settings → Capabilities → Skills`) → click **Upload Skills**, upload a `.zip` containing `SKILL.md`, and toggle it on.
- **ChatGPT (Web / Desktop)**: Open **Skills** in the sidebar → click **Add / Upload** and upload `SKILL.md` or a `.zip` (if native Skills isn't enabled on your plan yet, upload it to **Project → Sources**); once enabled, it triggers automatically or via `@`.
- **Gemini (Web)**: Open `Customize → Skills` in the sidebar → click **Create** and upload `SKILL.md`; triggers automatically or inline via `@` / `/`.
- **Grok**: Natively supports `SKILL.md`—import via `/create-skill` or place it in `~/.grok/skills/hegel/`.
- **Quick single-chat try**: You can also drop [`SKILL.md`](./SKILL.md) straight into any chat window and say *"Follow these instructions."*

### Coding Agents (Antigravity / Codex / Claude Code)

```bash
npx skills add bengaochuan/hegel-laozi-skill
```

<details>
<summary>Manual install paths</summary>

Copy `SKILL.md` into `hegel/SKILL.md` under your tool's skill folder:
- **Antigravity**: `.agents/skills/hegel/` (project) · `~/.gemini/config/skills/hegel/` (global)
- **OpenAI Codex**: `.agents/skills/hegel/` (project) · `~/.agents/skills/hegel/` (global)
- **Claude Code**: `.claude/skills/hegel/` (project) · `~/.claude/skills/hegel/` (global)

</details>

## Use

Invoke with **`/hegel`**, or mention **Hegel / Laozi** (`hegel` / `laozi` / `/laozi`) in any language—the agent replies in your language automatically.

[MIT License](./LICENSE)
