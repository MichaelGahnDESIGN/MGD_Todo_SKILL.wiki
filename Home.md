# MGD ToDo SKILL — Wiki

Willkommen im Wiki des **MGD ToDo SKILL** — dem universellen Todo-Management für Claude Code und ChatGPT Codex.

## Seiten

- [[Befehle]] — alle `/todo-*` Befehle im Detail
- [[HTML-Format]] — Struktur der TODO.html und data-Attribute
- [[Integration]] — Zusammenspiel mit anderen MGD-Skills
- [[Setup]] — Installation und Konfiguration

## Schnell-Referenz

| Befehl | Funktion |
|--------|---------|
| `/todo-setup` | Projekt einmalig einrichten |
| `/todo` | Übersicht offener Todos nach Priorität |
| `/todo-add <titel>` | Neues Todo hinzufügen |
| `/todo-close <id>` | Todo als erledigt markieren |
| `/todo-update` | Status interaktiv aktualisieren |
| `/todo-doku [Thema]` | Living Documentation, TODO und lokalen Graphify-Index abgleichen |
| `/todo-pfad <pfad>` | Pfad zur TODO.html setzen |
| `/todo-debug` | HTML validieren + Statistik |
| `/todo-migrate` | Bestehende Datei auf aktuellen Stand bringen |
| `/todo-cleanup` | Alte erledigte Todos entfernen |
| `/todo-sync` | Aus Projekt-Quellen importieren |
| `/todo-export` | Markdown-Export aller offenen Todos |
| `/info` | Projekt-Status-Schnappschuss: Git-Zustand, Todo-Statistik, optionaler Live-Check |

## Aktueller Stand

Version **1.4.0** — siehe [Release](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/releases/tag/v1.4.0) und [CHANGELOG.md](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/blob/v1.4.0/CHANGELOG.md).

- **Seit 1.4.0:** `/todo-doku` für den gemeinsamen Dokumentationsabgleich; projektlokale Codex-Installation als `$todo-doku` unter `.agents/skills/`. Das Release enthält auch die bereits integrierten Befehle `/wissen` und `/wissen-ansehen`.
- **Seit 1.2.0:** `/info` — kompakter Projekt-Status-Schnappschuss (Git, Todos, optionaler Live-Check)
- **Seit 1.1.0:** Zeitstempel an jedem Todo, erledigte aus- und einblenden, alte erledigte aufräumen
- **Seit 1.0.0:** IDs `TNNN` statt `T-NNN`, Kategorien und Unterkategorien als Freitext, Gruppieren-Ansicht

> [!IMPORTANT]
> Bestehende Projekte einmalig `/todo-migrate` aufrufen lassen — der Befehl erkennt selbst, auf welchem Stand die Datei ist, und macht nur das Nötige.

## Living Documentation gemeinsam aktuell halten

`/todo-doku [Thema]` hält zusammengehörige Änderungen an der kanonischen
Projektdokumentation, passenden Todo-Aufgaben und dem lokalen Graphify-Index
konsistent. Der Agent prüft zuerst Projektregeln und bestehende Änderungen;
Commits, Pushes und Deployments führt der Befehl nicht automatisch aus. Die
Details stehen in [Befehle](/Befehle#todo-doku-thema).

## Warum eine HTML-Datei?

- Kein Server, kein Framework, kein CDN — nur eine HTML-Datei im Repo
- Im Browser sortierbar, filterbar, durchsuchbar
- Versionierbar: Änderungen landen in Git, die Geschichte bleibt erhalten
- KI-editable: einfaches HTML, das Claude Code und Codex direkt bearbeiten

## Verwandte Repos (MGD Skills)

| Skill | Beschreibung |
|-------|-------------|
| [MGD-DEV-Skill](https://github.com/MichaelGahnDESIGN/MGD-DEV-Skill) | Release, Sync, Backup, Deploy, Tests |
| [MGD-AI-PlayTest-Skill](https://github.com/MichaelGahnDESIGN/MGD-AI-PlayTest-Skill) | Live-Playtest aus Erstnutzer-Perspektive |
| [MGD-ProjectClean-Skill](https://github.com/MichaelGahnDESIGN/MGD-ProjectClean-Skill) | Abschluss- und Aufräum-Workflow |
| [MGD-AI-Project-Updater-Skill](https://github.com/MichaelGahnDESIGN/MGD-AI-Project-Updater-Skill) | Staging, Docker, Update-Workflows |
| [MGD-AI-Basic-Projektordner](https://github.com/MichaelGahnDESIGN/MGD-AI-Basic-Projektordner) | Projektordner-Vorlage für KI-Agenten |
