# Setup — Installation und Konfiguration

> [!NOTE]
> **👤 FÜR ENTWICKLER**
>
> - Claude Code (CLI) oder ChatGPT Codex
> - Git-Projekt (oder beliebiger Ordner)
> - Moderner Browser für die TODO.html

---

## Schritt 1: TODO.html anlegen

```bash
mkdir -p PROJEKT/TODO
curl -o PROJEKT/TODO/TODO.html \
  https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD-ToDo-SKILL/main/todo/TODO.template.html
```

Oder aus einem lokalen Klon:
```bash
cp path/to/MGD-ToDo-SKILL/todo/TODO.template.html PROJEKT/TODO/TODO.html
```

---

## Schritt 2: Skill installieren

> [!NOTE]
> **👤 FÜR ENTWICKLER**
>
> ### Option A — Global (Claude Code, empfohlen)
>
> ```bash
> mkdir -p ~/.claude/skills/todo
> curl -o ~/.claude/skills/todo/SKILL.md \
>   https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD-ToDo-SKILL/main/SKILL.md
> ```
>
> Danach ist `/todo` in jeder Claude-Code-Session verfügbar.
>
> ### Option B — Projekt-lokal (Claude Code)
>
> ```bash
> mkdir -p .claude/commands
> curl -o .claude/commands/todo.md \
>   https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD-ToDo-SKILL/main/SKILL.md
> ```
>
> ### Option C — ChatGPT Codex
>
> ```bash
> mkdir -p .codex/commands
> curl -o .codex/commands/todo.md \
>   https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD-ToDo-SKILL/main/SKILL.md
> ```
>
> Nutzung:
> ```bash
> codex --instructions .codex/commands/todo.md "/todo"
> ```

---

## Schritt 3: Pfad konfigurieren

> [!NOTE]
> **👤 FÜR ENTWICKLER**
>
> ```
> /todo-pfad PROJEKT/TODO/TODO.html
> ```
>
> Oder manuell: Erstelle `PROJEKT/TODO/.todo-config` mit dem Pfad (eine Zeile).

---

## Schritt 4: Ersten Einsatz

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```
> /todo-debug     # Validierung, Statistik
> /todo-add "Mein erstes Todo"
> /todo           # Übersicht
> ```

---

## HTML im Browser öffnen

```bash
open PROJEKT/TODO/TODO.html     # macOS
start PROJEKT/TODO/TODO.html    # Windows
xdg-open PROJEKT/TODO/TODO.html # Linux
```

Alle Funktionen (Suche, Filter, Sortierung) laufen lokal ohne Server.

---

## `.gitignore` anpassen

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Die Config-Datei sollte ignoriert werden:
>
> ```gitignore
> PROJEKT/TODO/.todo-config
> ```
>
> Die `TODO.html` selbst sollte **committed** werden (Versionierung der Todos).

---

## Tipps

- **Nie löschen**: Todos nur als `done` markieren — die Geschichte bleibt in Git
- **Secrets**: Niemals Passwörter, Tokens oder PII in Todos
- **Committen**: Nach jedem `/todo-add` oder `/todo-close` committen
- **IDs**: Fortlaufend (T-001, T-002, …), nie wiederverwendet
- **Custom-Kategorien**: Eigene `data-kat`-Werte möglich, nur die Badge-CSS-Klasse muss ergänzt werden
