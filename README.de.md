# hegel-skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | **Deutsch**

> **Die meisten KIs reden dir nach dem Mund – bis du nach der Gegenmeinung fragst, und plötzlich klingt auch das Gegenteil völlig einleuchtend.** Du wolltest belastbare Fakten (*Ground Truth*), keinen Schmeichler, der jede Seite schönredet. `hegel` macht damit Schluss.

Wäre Hegel ein Programmierer – oder ein faktengetriebener Problemlöser –, würde er nie in diese Falle tappen: Seine zweistufige Dialektik prüft These und Antithese an überprüfbaren Fakten, legt das eigentliche Kernproblem (`Q*`) frei und hebt die Lösung zu einer besseren Antwort (`S*`) auf.

## Wie es denkt

Bevor `hegel` antwortet oder eingreift, prüft es die Fakten und durchläuft zwei dialektische Schleifen:

| Ebene | These | Red-Team-Antithese | Synthese (*Aufhebung*) |
| :--- | :--- | :--- | :--- |
| **Frage** | `Q` Wörtliche Anfrage | `¬Q` Gegenpol (XY-Problem?) | **`Q*` Eigentlicher Bedarf** (oder ein klares **„Nein“**) |
| **Antwort** | `S` Erster Reflex | `¬S` Stärkster Gegenentwurf | **`S*` Aufgehobene Antwort** (kein fauler Kompromiss) |

Bleiben beide Seiten plausibel, nennt `hegel` vorab den Befund, der seine Meinung kippen würde, und führt den günstigsten Nur-Lese-Check aus – überflüssige Checks werden übersprungen.

## Wie die Antwort aussieht

Intern **Bottom-up** durchdacht, nach außen **Top-down** präsentiert – Fazit ganz oben, die gesamte Herleitung sauber unter der Trennlinie:

```markdown
**Eigentlicher Bedarf `Q*`**: „Nein“ zum Cache – der wahre Engpass ist eine fehlende Datenbank-Indizierung.

**Aufgehobene Antwort `S*`**: Erst den Composite-Index setzen und messen, statt neue Infrastruktur einzuführen.

---

### Dialektische Herleitung
1. Faktenanker  ·  2. `Q` vs. `¬Q` -> `Q*`  ·  3. `S` vs. `¬S` -> `S*`
```

## Installation

```bash
npx skills add bengaochuan/hegel-skill
```

<details>
<summary>Manuelle Installation (Antigravity / Codex / Claude Code)</summary>

`SKILL.md` in den Ordner `hegel/` des jeweiligen Tools legen:
- **Antigravity**: `.agents/skills/hegel/` (Projekt) · `~/.gemini/config/skills/hegel/` (Global)
- **OpenAI Codex**: `.agents/skills/hegel/` (Projekt) · `~/.agents/skills/hegel/` (Global)
- **Claude Code**: `.claude/skills/hegel/` (Projekt) · `~/.claude/skills/hegel/` (Global)

</details>

## Verwendung

Einfach **Hegel**, **`hegel`** oder **`/hegel`** in beliebiger Sprache erwähnen – der Agent antwortet automatisch in deiner Sprache.

[MIT-Lizenz](./LICENSE)
