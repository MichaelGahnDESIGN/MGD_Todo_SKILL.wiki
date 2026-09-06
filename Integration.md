# Integration — MGD ToDo SKILL mit anderen Skills

Der `/todo`-Skill ist darauf ausgelegt, nahtlos mit den anderen MGD-Skills zusammenzuarbeiten.

---

## Mit `/dev` (MGD-DEV-Skill)

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Vor jedem Deploy: kritische offene Todos prüfen.
>
> ```
> /todo                  # Kritische/Hohe Todos anzeigen
> /dev                   # Deploy nur wenn nichts Kritisches offen
> ```
>
> Empfehlung: Im DEV-Skill-Workflow nach dem Preflight `/todo` als optionalen Check einbauen.

Repo: [MGD-DEV-Skill](https://github.com/MichaelGahnDESIGN/MGD-DEV-Skill)

---

## Mit `/playtest` (MGD-AI-PlayTest-Skill)

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Nach jedem Playtest: neue Bugfix-Todos importieren.
>
> ```
> /playtest              # Playtest durchführen → Test-Todo.md wird gefüllt
> /todo-sync             # Neue offene Checkboxen aus Test-Todo.md importieren
> /todo                  # Übersicht der neuen Todos
> ```

Repo: [MGD-AI-PlayTest-Skill](https://github.com/MichaelGahnDESIGN/MGD-AI-PlayTest-Skill)

---

## Mit `/projectclean` (MGD-ProjectClean-Skill)

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Am Release-Ende: Todos exportieren für Release-Notes.
>
> ```
> /todo-export           # Markdown-Liste aller offenen Todos
> /projectclean           # Aufräumen, Backup, Doku aktualisieren
> ```
>
> Der Export kann direkt in den Changelog / Release-Notes eingefügt werden.

Repo: [MGD-ProjectClean-Skill](https://github.com/MichaelGahnDESIGN/MGD-ProjectClean-Skill)

---

## Mit Playwright / E2E-Tests

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Nach einem fehlgeschlagenen Testlauf Todos eintragen:
>
> ```
> /todo-add "E2E: Service-Worker-Test schlägt auf webkit fehl"
> # Dialog: Kategorie playtest, Priorität mittel
> ```
>
> Oder via `/todo-sync` wenn Playwright-Ergebnisse in einer `.md`-Datei dokumentiert sind.

---

## Mit Claude Superpower

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Direkt aus einer Superpower-Finding ein Todo anlegen:
>
> ```
> /todo-add "Sicherheitslücke: CORS-Header fehlen auf /api/assets"
> # Dialog: Kategorie sicherheit, Priorität kritisch
> ```

---

## Mit ChatGPT Codex

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```bash
> # Todos anzeigen
> codex --instructions .codex/commands/todo.md "/todo"
>
> # Neues Todo hinzufügen
> codex --instructions .codex/commands/todo.md "/todo-add Mein neues Todo"
>
> # Sync aus Projekt-Quellen
> codex --instructions .codex/commands/todo.md "/todo-sync"
> ```

---

## Empfohlener Workflow

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```
> Playtest → /todo-sync → Todos prüfen → Feature bauen → /todo-close → /dev
> ```
>
> 1. **Playtest** → Bugfix-Liste entsteht
> 2. **`/todo-sync`** → Todos landen in der HTML
> 3. **Todos prüfen** → `/todo` gibt Prioritäten
> 4. **Feature bauen** → Todos werden abgearbeitet
> 5. **`/todo-close TNNN`** → Erledigtes markieren
> 6. **`/dev`** → Deploy mit sauberem Todo-Stand
>
> Alle paar Monate zusätzlich **`/todo-cleanup`**, damit sich erledigte Todos nicht endlos stapeln.
