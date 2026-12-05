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

## Beispiel: „Was essen wir heute?“

**Ehemann fragt die KI:** *„Jeden Abend fragt meine Frau ‚Was essen wir heute?‘ und lehnt jedes Restaurant ab, das ich vorschlage! Gib mir 20 neue Restaurants, damit sie sich endlich eins aussucht.“*

**`hegel` antwortet:**

> **Eigentlicher Bedarf `Q*`**: **„Nein“** zur 20er-Liste – die letzten 5 Abende zeigen: Ihr fehlen keine Optionen, sie ist nach der Arbeit einfach zu erschöpft zum Entscheiden. 20 weitere Namen bringen nur 20 weitere *„Hmm, irgendwie nicht“*. Das eigentliche Problem ist **Entscheidungsmüdigkeit**, nicht Restaurantmangel.
>
> **Aufgehobene Antwort `S*`**: Weder Speisekarte vorsetzen noch blind raten – stell **eine mühelose Stimmungsfrage** (*„Warme Suppe, was Knuspriges oder eher was Leichtes?“*) und **übernimm danach 100 %** von Auswahl und Bestellung.
>
> ---
>
> #### Dialektische Herleitung
>
> 1. **Faktenanker**: Alle 5 Ablehnungen passierten an anstrengenden Werktagen, wenn Restaurantnamen im Raum standen, die erst verglichen werden mussten.
> 2. **Anfrage-Dialektik (`Q` vs. `¬Q` -> `Q*`)**
>    - **`Q`**: 20 neue Restaurants vorschlagen, damit sie wählt.
>    - **`¬Q`**: Gar nicht mehr fragen – einfach bestellen, worauf du Lust hast.
>    - **Kritik**: Zustimmung zu `Q` (ein schönes Abendessen), **„Nein“** zu 20 Optionen; Zustimmung zu `¬Q` (Entscheidungslast abnehmen), Ablehnung von blindem Alleingang -> **`Q*`**.
> 3. **Antwort-Dialektik (`S` vs. `¬S` -> `S*`)**
>    - **`S`**: Auf zwei Optionen kürzen (*„Ramen oder BBQ?“*).
>    - **`¬S`**: Gar nichts fragen und sie mit einer Überraschungsbestellung versorgen.
>    - **Kritik**:
>      - **Zu `S`**: 2 ist besser als 20; scheitert aber sofort, wenn beides nicht passt.
>      - **Zu `¬S`**: Initiative ist liebevoll; blindes Raten riskiert aber einen Volltreffer daneben (scharfer Hotpot statt warmer Suppe).
>    - **Aufhebung**: Beide setzen voraus, dass zuerst *Restaurantnamen* geraten werden müssen. Diese Grundannahme brechen (statt eines faulen Kompromisses wie „5 Optionen“): **Stimmung abfragen, Umsetzung komplett übernehmen** -> **`S*`**.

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
