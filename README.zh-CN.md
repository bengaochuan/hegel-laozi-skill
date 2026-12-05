# hegel-skill

[English](./README.md) | **简体中文** | [Deutsch](./README.de.md)

> **大多数 AI 迎合你太快。`hegel` 会先反着想一遍——并且敢直接对你说“不”。**

一个以事实为锚点的黑格尔辩证法 Agent Skill——不止写代码，也适用于工程决策、方案评审与任何事实性探讨。

## 它怎么思考

在给结论或动手之前，`hegel` 先查证现实，并在内部跑完两重正反合：

| 层级 | 正题 | 相反方向红队 | 扬弃升华（*Aufhebung*） |
| :--- | :--- | :--- | :--- |
| **审题层** | `Q` 原始提问 | `¬Q` 反向质询（是不是 XY 问题？） | **`Q*` 真实诉求**（伪前提直接说**“不”**） |
| **答题层** | `S` 初始方案 | `¬S` 最强反方（钢人红队） | **`S*` 升华答案**（破除矛盾，拒绝和稀泥） |

当正反双方都说得通时，它会先讲明“看到什么事实就改主意”，再用最省事的只读方式验证；不改变结论的检查一律跳过。

## 你看到的回答长这样

内部**自底向上**想透，输出**自顶向下**直给——最上面一眼看清结论，完整辩证推演收在分割线下面：

```markdown
**真实诉求 `Q*`**：对“加缓存”说不——真正拖慢接口的是缺少索引，不是缓存缺失。

**升华答案 `S*`**：先补一条联合索引并实测耗时，不引入额外的缓存复杂度。

---

### 辩证推理过程
1. 现状锚点  ·  2. `Q` vs. `¬Q` -> `Q*`  ·  3. `S` vs. `¬S` -> `S*`
```

## 安装

```bash
npx skills add bengaochuan/hegel-skill
```

<details>
<summary>手动安装（Antigravity / Codex / Claude Code）</summary>

将 `SKILL.md` 放到对应工具的 `hegel/` 技能目录即可：
- **Antigravity**：`.agents/skills/hegel/`（当前项目） · `~/.gemini/config/skills/hegel/`（全局）
- **OpenAI Codex**：`.agents/skills/hegel/`（当前项目） · `~/.agents/skills/hegel/`（全局）
- **Claude Code**：`.claude/skills/hegel/`（当前项目） · `~/.claude/skills/hegel/`（全局）

</details>

## 使用

在对话中提 **黑格尔**、**`hegel`** 或 **`/hegel`** 即可触发；你用什么语言问，它就自动用什么语言答。

[MIT 协议](./LICENSE)
