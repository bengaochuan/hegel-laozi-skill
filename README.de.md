# Wie man Hegel und Laozi in eine KI packt (`hegel-laozi-skill`)

[English](./README.md) | [简体中文](./README.zh-CN.md) | **Deutsch**

Dieses ständige Nach-dem-Mund-Reden von KIs macht mich echt wahnsinnig.

Du fragst: „Was hältst du von Option A?“  
Die KI antwortet: „A ist absolut perfekt.“  
Du hakst nach: „Und was ist mit Option B?“  
Sofort schwenkt sie um: „Wenn man es so betrachtet, ist B tatsächlich noch besser.“

Wenn man einfach nur ein bisschen Bauchpinseln oder moralische Unterstützung sucht, ist das völlig okay. Sobald man aber ernsthaft über etwas nachdenken will, sorgt dieser **People-Pleasing-Reflex** für ein ziemlich ungutes Gefühl – man weiß nie, ob die KI wirklich mitdenkt oder einem einfach nur nach dem Mund redet.

Genau dagegen habe ich diesen Skill gebaut.

---

## Die Grundidee: Zwei Dialektiken gegen zwei KI-Macken

Wenn man die Höflichkeit abzieht, hat dieses zwanghafte Gefallenwollen vor allem zwei nervige Seiten: **Die KI dreht ihr Fähnchen nach dem Wind – und sie tut so, als hätte sie für alles eine Lösung.**

Um beide Probleme gezielt anzugehen, habe ich **Hegel** und **Laozi** in ihren Denkprozess eingebaut: Der eine geht offensiv nach vorn, der andere tritt rechtzeitig auf die Bremse.

### 1. Hegel: Gegen das „Fähnchen im Wind“

Die erste Macke von KIs ist das blinde Zustimmen: Sagst du, A sei gut, liefert sie dir zehn Argumente für A. Schwenkst du auf B um, zaubert sie genauso mühelos Gründe für B aus dem Hut.

Gegen diese Beliebigkeit nutzen wir **Hegels Dialektik**. Das ist eine **aktive, vorwärtstreibende** Denkweise: Sobald eine Idee oder ein Plan im Raum steht, darf die KI nicht einfach nicken, sondern muss gezielt die Gegenposition einnehmen – und notfalls sogar die Prämisse deiner Frage zerlegen. Anschließend führt sie beide Seiten in einer ***Aufhebung*** zusammen, legt das eigentliche Problem frei und liefert eine wirklich durchdachte Lösung.

In der Praxis jagt der Skill sowohl *deine Frage* als auch *seinen eigenen Vorschlag* durch diesen Gegenwind:

| Denkschritt | These (Ausgangspunkt) | Antithese (Erzwungener Widerspruch) | Ergebnis nach der *Aufhebung* |
| :--- | :--- | :--- | :--- |
| **Frage prüfen** | `Q` Deine ursprüngliche Frage | `¬Q` Kritische Gegenfrage (Stimmt die Prämisse überhaupt?) | **`Q*` Eigentliches Anliegen** (Sagt bei falschen Prämissen klar **„Nein“**) |
| **Antwort prüfen** | `S` Erster Lösungsvorschlag | `¬S` Stärkstes Gegenargument (Sucht gezielt nach Schwachstellen) | **`S*` Durchdachte Lösung** (Kein fauler Kompromiss – sprengt gemeinsame Fehlannahmen) |

Statt bei zwei Meinungen einfach bequem die goldene Mitte zu suchen, prüft die KI harte Fakten, behält das Brauchbare und wirft unhaltbare Annahmen konsequent über Bord.

### 2. Laozi: Gegen die „Allmachts-Illusion“

Die zweite Macke: Eine KI hat *immer* eine Antwort parat. Wer lange genug mit ihr redet, verfällt leicht der Illusion, sie wisse alles und jedes Problem auf der Welt ließe sich irgendwie lösen.

In der Realität sind viele Probleme aber schlicht nicht sauber lösbar (man denke an das klassische „unmögliche Dreieck“) – nur gibt eine KI das fast nie offen zu. Selbst mit Hegels kritischem Blick neigt sie immer noch dazu, unbedingt eine „perfekte Lösung“ basteln zu wollen.

Genau hier kommt **Laozis Dialektik des *Wu Wei* (*Via Negativa*)** ins Spiel. Immer wenn die KI einen Plan vorschlägt und betont, *wie man es machen kann*, zwingen wir sie zur Gegenfrage: **Welche unerwünschten Nebenwirkungen lösen wir damit aus?**

Oft genug überwiegt der neue Ärger den eigentlichen Nutzen. Manchmal ist **Nichtstun** schlicht die bessere Wahl; manchmal liegt die Lösung nicht im Aktionismus, sondern darin, einen Schritt zurückzutreten und **wegzulassen**. Bevor die KI ihre finale Antwort `S*` ausgibt, durchläuft sie drei Prüfsteine nach Laozi:

- **Den Normalzustand erkennen (*Wu yi guan fu*)**: Ist das aktuelle Problem wirklich ein Fehler im System – oder einfach der normale, unvermeidliche Preis der Sache?
- **Auf Nebenwirkungen achten (*Fan zhe dao zhi dong*)**: Selbst wenn `S*` genial klingt – löst es das Problem wirklich, oder stopfen wir nur ein Loch, um woanders ein neues aufzureißen? (Wie zehn neue Genehmigungsstufen gegen einen kleinen Fehler, die am Ende nur noch blind abgenickt werden.)
- **Weglassen, wenn es kein Allheilmittel gibt (*Wei dao ri sun*)**: Lässt sich ein Problem durch echtes Umdenken lösen, gehen wir den Hegel-Weg. Erzeugt jeder neue Ansatz aber nur ebenso viel neuen Ärger, wählen wir den Laozi-Weg: ehrlich zugeben, dass es keine perfekte Lösung gibt, keine neuen Regeln erfinden und stattdessen nur unnötigen Ballast abschneiden.

---

Kurz zusammengefasst die Arbeitsteilung:

- **Hegel** ist aktiv und vorwärtsgewandt: Mit Kritik und *Aufhebung* gräbt er das eigentliche Problem aus und schärft die Lösung.
- **Laozi** ist zurückhaltend und bremsend: Mit *Wu Wei* und Reduktion zerstört er die Allmachts-Illusion und erinnert daran, wann ein Schritt zurück die klügere Entscheidung ist.

---

## Beispiel aus der Praxis: „5 Tage Japan“

**Du fragst die KI:** *„Ich fliege zum ersten Mal nach Japan, habe 5 Tage frei und möchte Tokio, Kyoto und Osaka sehen. Kannst du mir eine Route zusammenstellen?“*

Eine normale KI antwortet fast garantiert mit *„Kein Problem! Hier ist eine kompakte, aber entspannte Klassiker-Route“* – inklusive frühem Shinkansen, Gepäckversand und Gabelflug. Sie tut so, als ließen sich „5 Tage + 3 Städte + entspannt“ einfach durch geschicktes Optimieren unter einen Hut bringen. Mit diesem Skill klingt die Antwort ganz anders:

> **Eigentliches Anliegen `Q*`**: Klare Absage an „entspannt drei Städte in 5 Tagen“ – das ist zeitlich ein **unmögliches Dreieck**, das sich mit Routenoptimierung nicht austricksen lässt. Dass du Tokio, Kyoto und Osaka nennst, heißt aber nicht, dass du unbedingt Punkte auf der Landkarte abhaken musst – dahinter steckt der Wunsch nach **Abwechslung** (moderne Megacity *und* traditionelles Altstadt-Flair).
>
> **Durchdachte Lösung `S*`**: **Streich den Ortswechsel quer durchs Land und hol dir die Abwechslung über „eine feste Basis + kurzen Tagesausflug“** – bleib alle 5 Tage in Tokio (kein Hotelwechsel, kein Shinkansen-Stress), genieß die Großstadt und fahr für einen Tag eine Stunde mit dem Nahverkehrszug nach **Kamakura** oder **Kawagoe**. Dort bekommst du alte Tempel, historische Gassen und ein ganz ähnliches Gefühl wie in Kyoto. Maximal **ein** Tagesausflug, pro Tag nur ein fester Ankerpunkt – der Rest bleibt bewusst frei.
>
> ---
>
> #### Der Denkprozess dahinter
>
> 1. **Erst die Fakten**: Tokio Richtung Kansai (Kyoto/Osaka) frisst mit Packen, Auschecken, Umsteigen und neuem Hotel realistisch jeweils einen halben Tag. Rechnet man An- und Abreise zum Flughafen dazu, geht bei 5 Tagen mehr als ein Drittel der eigentlichen Urlaubszeit für Transfers drauf.
> 2. **Fragendialektik (`Q` vs. `¬Q` → `Q*`)**
>    - **`Q`**: Tokio, Kyoto und Osaka in 5 Tagen sehen und es trotzdem entspannt halten.
>    - **`¬Q`**: 5 Tage sind viel zu kurz – such dir eine einzige Stadt aus (z. B. nur Tokio intensiv) statt alles im Schnelldurchlauf abzugrasen.
>    - ***Aufhebung***: Die Fehlannahme aus `Q` („drei Städte quer durchs Land + entspannt“) wird gestrichen, der dahinterliegende Wunsch nach **Vielfalt (Moderne + Tradition)** aber bewahrt. Die Vernunft aus `¬Q` („kein Regionen- und Hotelwechsel“) bleibt bestehen, ohne die Gleichung „nur eine Stadt = eintönig“ zu akzeptieren → **`Q*`** (eine gut angebundene Basis wählen, die Abwechslung ohne Reisestress liefert).
> 3. **Lösungsdialektik (`S` vs. `¬S` → `S*`)**
>    - **`S`**: Tokio als Basis nehmen und das Programm mit Tagesausflügen vollpacken – einen Tag Kamakura (Tempel), einen Tag Hakone (Onsen), einen Tag Yokohama (Meer), für maximale Vielfalt.
>    - **`¬S`**: Komplett in Tokio bleiben, gar nichts planen und sich einfach treiben lassen.
>    - **Laozi-Check (Nebenwirkungstest)**: Wer aus Angst, Kyoto und Osaka zu verpassen, 5 Tage mit zwei oder drei Tagesausflügen vollstopft (`S`), tauscht am Ende nur „Shinkansen-Stress“ gegen „jeden Morgen früh raus für die Vorortbahn“ (klassische Problemverschiebung). Da Energie und Urlaubstage harte Grenzen sind, gilt hier **Weglassen statt Draufpacken**: ein Hotel für die ganze Zeit, höchstens **ein** historischer Tagesausflug (wie Kamakura oder Kawagoe) – und der Rest der Zeit gehört einfach dem Schlendern und Abschalten → **`S*`**.

---

## Installation

### Für normale Chat-Nutzer (Claude / ChatGPT / Gemini / Grok)

Die großen KI-Chat-Apps unterstützen inzwischen nativ den offenen **`SKILL.md` (Agent Skills)**-Standard – einfach [`SKILL.md`](./SKILL.md) (oder das Repo als `.zip`) herunterladen und direkt importieren:

- **Claude (Web / Desktop)**: Unter `Customize → Skills` (oder `Settings → Capabilities → Skills`) auf **Upload Skills** klicken, eine `.zip` mit `SKILL.md` hochladen und aktivieren.
- **ChatGPT (Web / Desktop)**: In der Seitenleiste **Skills** öffnen → auf **Add / Upload** klicken und `SKILL.md` oder `.zip` hochladen (falls native Skills im Tarif noch nicht freigeschaltet sind, unter **Project → Sources** hinterlegen); danach automatisch oder per `@` aufrufbar.
- **Gemini (Web)**: In der Seitenleiste `Customize → Skills` öffnen → **Create** wählen und `SKILL.md` hochladen; greift automatisch oder direkt per `@` / `/`.
- **Grok**: Unterstützt `SKILL.md` nativ – über `/create-skill` importieren oder in `~/.grok/skills/hegel/` ablegen.
- **Schnell testen (einzelner Chat)**: Alternativ [`SKILL.md`](./SKILL.md) einfach direkt ins Chatfenster ziehen und dazuschreiben: *„Halte dich an diese Regeln.“*

### Für Coding-Agents (Antigravity / Codex / Claude Code)

```bash
npx skills add bengaochuan/hegel-laozi-skill
```

<details>
<summary>Manuelle Installationspfade</summary>

`SKILL.md` in den Ordner `hegel/` des jeweiligen Tools legen:
- **Antigravity**: `.agents/skills/hegel/` (Projekt) · `~/.gemini/config/skills/hegel/` (Global)
- **OpenAI Codex**: `.agents/skills/hegel/` (Projekt) · `~/.agents/skills/hegel/` (Global)
- **Claude Code**: `.claude/skills/hegel/` (Projekt) · `~/.claude/skills/hegel/` (Global)

</details>

## Verwendung

Mit **`/hegel`** starten oder einfach **Hegel / Laozi** (`hegel` / `laozi` / `/laozi`) in beliebiger Sprache erwähnen – der Agent antwortet automatisch in deiner Sprache.

[MIT-Lizenz](./LICENSE)
