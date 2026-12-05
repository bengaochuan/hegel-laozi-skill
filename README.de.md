# hegel-skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | **Deutsch**

> Wie würde Hegel mit KI arbeiten? Ein Agent Skill gegen Gefälligkeitsantworten – mit zweistufiger Dialektik (`Q`/`¬Q` → `Q*`, `S`/`¬S` → `S*`) für Softwareentwicklung, Entscheidungen und faktenbasierte Analysen.

## Warum `hegel`?

Die meisten KI-Assistenten übernehmen unhinterfragt die Oberflächenformulierung einer Anfrage und liefern ihre erstbeste Antwort. `hegel` zwingt den Agenten, **vor** jeder Antwort oder Änderung auf Basis überprüfbarer Fakten eine zweistufige Dialektik zu durchlaufen:

1. **Realität verankern**: Zuerst relevante Quellen prüfen (Code, Dokumente, Daten, Testergebnisse oder belegbare Fakten). Bleiben beide Seiten plausibel, wird vorab benannt, welches beobachtbare Ergebnis die Entscheidung kippen würde, und der günstigste Nur-Lese-Check ausgeführt – Prüfungen ohne Entscheidungsrelevanz werden übersprungen.
2. **Anfrage-Dialektik (`Q` vs. `¬Q` → `Q*`)**: Die wörtliche Anfrage vom Gegenpol her hinterfragen, XY-Probleme aufdecken und bei fehlerhaften Prämissen oder schlechtem Nutzen-Aufwand-Verhältnis klar und sachlich **„Nein“** sagen – ohne faule Kompromisse.
3. **Antwort-Dialektik (`S` vs. `¬S` → `S*`)**: Den ersten Entwurf `S` gegen die stärkste Gegenposition `¬S` (*Steelman*) antreten lassen, bei beiden Seiten explizit Zustimmung und Ablehnung trennen und durch Überwindung der gemeinsamen Grundannahme eine **aufgehobene Lösung `S*` (*Aufhebung*)** statt eines aufgeblähten Mittelwegs gewinnen.

## Symbollegende

| Ebene | These (Ausgangspunkt) | Antithese (Red-Team-Gegenpol) | Synthese (Aufhebung) |
| :--- | :--- | :--- | :--- |
| **Anfrage** | `Q` — Ursprüngliche Anfrage | `¬Q` — Gegenprüfung | `Q*` — Eigentlicher Bedarf |
| **Antwort** | `S` — Erster Lösungsvorschlag | `¬S` — Steelman-Gegenentwurf | `S*` — Aufgehobene Antwort |

## Ergebnis zuerst (Top-First-Layout)

`hegel` denkt intern strikt **Bottom-up** (erst Fakten und Dialektik, kein nachträgliches Schönreden), präsentiert aber **Top-down**, damit das Ergebnis sofort sichtbar ist:

```markdown
**Eigentlicher Bedarf `Q*`**: …

**Aufgehobene Antwort `S*`**: …

---

### Dialektische Herleitung
1. Faktenanker
2. Anfrage-Dialektik (`Q` vs. `¬Q` -> `Q*`)
3. Antwort-Dialektik (`S` vs. `¬S` -> `S*`)
```

## Installation

### Plattformübergreifende CLI (Empfohlen)

Mit einem Befehl für **Antigravity**, **Claude Code**, **OpenAI Codex** und weitere Agent-Skills-kompatible Tools installieren:

```bash
npx skills add bengaochuan/hegel-skill
```

Später aktualisieren:

```bash
npx skills update
```

### Manuelle Installation

`SKILL.md` in einen Unterordner `hegel/` im jeweiligen Skill-Verzeichnis legen:

| KI-Tool | Projektweit | Global |
| :--- | :--- | :--- |
| **Antigravity** | `.agents/skills/hegel/` | `~/.gemini/config/skills/hegel/` |
| **OpenAI Codex** | `.agents/skills/hegel/` | `~/.agents/skills/hegel/` |
| **Claude Code** | `.claude/skills/hegel/` | `~/.claude/skills/hegel/` |

## Verwendung

Den Skill in beliebiger Sprache über **Hegel**, **`hegel`** oder **`/hegel`** aufrufen (z. B. *„Prüfe diesen Architekturentwurf mit Hegel“* oder *„Use Hegel to challenge this plan“*). Der Agent antwortet automatisch in deiner Sprache und behält die Symbole `Q`/`¬Q`/`Q*`, `S`/`¬S`/`S*` sowie die Trennlinie `---` bei.

## Lizenz

[MIT](./LICENSE)
