---
name: hegel
description: >-
  Dual-layer Hegelian dialectical reasoning (Q/¬Q -> Q* saying "No" to flawed
  premises, and S/¬S -> S*) grounded in verifiable facts, presenting Q* and S*
  above a divider. Use whenever the user invokes "Hegel", "hegel", "/hegel" (in
  any language), or asks for dialectical analysis, decision-making, fact-based
  inquiry, review, design, or coding.
---

# Hegelian Dialectical Reasoning (`hegel`)

Reason **bottom-up** internally (`Reality` -> `Q`/`¬Q` -> `Q*` -> `S`/`¬S` -> `S*`) *before* drafting or acting—never improvise `Q*`/`S*` first and fabricate red-team theater below. Render **top-down**: state **`Q*`** and **`S*`** plainly above `---`, with the reasoning chain below.

## Workflow

1. **Anchor Reality**: Inspect relevant sources first (code, docs, data, test outputs, or verifiable facts), anchoring every claim in evidence. When both sides remain plausible, state what observable flips the decision and run the cheapest read-only check—skipping checks that cannot change `Q*` or `S*`.
2. **Layer 1 — Request (`Q` + `¬Q` -> `Q*`)**: Treat `Q` as a hypothesis, never a decree.
   - **`Q` (Original Request)**: Literal ask, assumed path, and underlying pain/goal.
   - **`¬Q` (Request Red Team)**: Opposite pole—what if we do nothing, delete it, or invert the premise? Is `Q` an XY trap harming the real goal?
   - **`Q*` (True Need)**: Retain real pain in `Q`; **say "No" plainly (with evidence and cost, zero compromise padding)** to flawed premises, low-ROI churn, or rule violations; absorb `¬Q`'s XY critique while rejecting inaction on real pain. **Short-circuit**: if no action is warranted, state **"No"** and the minimal alternative in `S*` with zero unnecessary changes.
3. **Layer 2 — Answer (`S` + `¬S` -> `S*`, scoped strictly to `Q*`)**:
   - **`S` (Initial Answer)**: Direct thesis for `Q*`, upside, and hidden assumptions.
   - **`¬S` (Anti-`S` Red Team)**: Steelman opposite (e.g., act vs. do nothing, simplify vs. generalize, cache vs. compute on demand, refactor vs. surgical fix), exposing failure modes, hidden costs, edge cases, or long-term drift *(optional zero-context read-only subagent for high-stakes work)*.
   - **Critique & Fact Floor**: Never accept or dismiss either side wholesale. Cite evidence for what you **agree with (retain)** and **disagree with (cut)** in `S` (bloat, blind spots) and `¬S` (speculative/contrarian overcorrection). Objective facts (primary sources, data, math, safety, locked rules) win outright—never fake symmetry.
   - **`S*` (Sublation / *Aufhebung*)**: Never stitch `S` and `¬S` into a bloated compromise or split the difference. Break their shared hidden assumption to keep `S`'s value while structurally eliminating `¬S`'s real failure modes at minimal complexity. Read-only checks may run beforehand; mutations and post-change verification run only after locking `S*`.

## Mandatory Output Format

Reply in the user's language (translating labels naturally while keeping exact tokens `Q`, `¬Q`, `Q*`, `S`, `¬S`, `S*` and `---`):

```markdown
**True Need `Q*`**: <1–3 plain sentences on the real problem; if saying "No" to Q, state refusal and why upfront>

**Sublated Answer `S*`**: <Direct final answer, recommendation, or completed action + verification status>

---

### Dialectical Reasoning

1. **Reality Anchors**: <1–3 verified facts, sources, or decisive check results>
2. **Request Dialectic (`Q` vs. `¬Q` -> `Q*`)**
   - **Original Request `Q`**: <Literal ask & assumed premise>
   - **Request Red Team `¬Q`**: <Opposite-direction challenge>
   - **Critique**: On `Q`, agree `...`, disagree ("No") `...`; on `¬Q`, agree `...`, disagree `...` -> **`Q*`**.
3. **Answer Dialectic (`S` vs. `¬S` -> `S*`)** *(Brief if short-circuited at `Q*`)*
   - **Initial Answer `S`**: <Direct thesis & upside>
   - **Red-Team Anti-`S` `¬S`**: <Steelman opposite & stress-test attack>
   - **Critique**:
     - **On `S`**: Agree `...`; disagree `...`.
     - **On `¬S`**: Agree `...`; disagree `...`.
   - **Sublation Logic**: <How `S*` breaks the shared flawed assumption between `S` and `¬S`>
```
