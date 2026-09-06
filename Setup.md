# Setup — Installation und Konfiguration

> [!NOTE]
> **👤 FÜR ENTWICKLER**
>
> - Claude Code (CLI) oder ChatGPT Codex
> - Git-Projekt (oder beliebiger Ordner)
> - Moderner Browser für die TODO.html

---

## Der schnelle Weg

Ist der Skill installiert, richtet ein einziger Befehl das Projekt ein:

```
/todo-setup
```

Er legt `PROJEKT/TODO/TODO.html` an, setzt den Projektnamen, entfernt die Beispielzeilen der Vorlage und schreibt den Pfad in `.todo-config`. Alles Weitere unten ist der manuelle Weg.

---

## Schritt 1: Skill installieren

> [!NOTE]
> **👤 FÜR ENTWICKLER**
>
> ### Option A — Global als Git-Klon (empfohlen)
>
> ```bash
> git clone https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL.git ~/.claude/skills/todo
> ```
>
> Updates später mit einem Einzeiler:
> ```bash
> git -C ~/.claude/skills/todo pull
> ```
>
> ### Option B — Global als Dateikopie
>
> ```bash
> mkdir -p ~/.claude/skills/todo
> curl -o ~/.claude/skills/todo/SKILL.md \
>   https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD_Todo_SKILL/main/SKILL.md
> ```
>
> Danach ist `/todo` in jeder Claude-Code-Session verfügbar.
>
> ### Option C — Projekt-lokal
>
> ```bash
> mkdir -p .claude/commands
> curl -o .claude/commands/todo.md \
>   https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD_Todo_SKILL/main/SKILL.md
> ```
>
> ### Option D — ChatGPT Codex
>
> ```bash
> mkdir -p .codex/commands
> curl -o .codex/commands/todo.md \
>   https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD_Todo_SKILL/main/SKILL.md
> ```

> [!WARNING]
> `.claude/commands/todo.md` und `.codex/commands/todo.md` sind **Kopien der SKILL.md**. Wer den Skill aktualisiert, muss sie mitziehen — sonst laufen sie auseinander und der Agent arbeitet nach einer alten Anleitung.

---

## Schritt 2: TODO.html anlegen

```bash
mkdir -p PROJEKT/TODO
curl -o PROJEKT/TODO/TODO.html \
  https://raw.githubusercontent.com/MichaelGahnDESIGN/MGD_Todo_SKILL/main/todo/TODO.template.html
```

Oder aus einem lokalen Klon:
```bash
cp ~/.claude/skills/todo/todo/TODO.template.html PROJEKT/TODO/TODO.html
```

> [!IMPORTANT]
> Die Vorlage enthält drei Beispiel-Todos (Kategorie „beispiel"), die das Zeilenformat zeigen — eines davon erledigt, damit sich das Aufräumen ausprobieren lässt. **Nach dem Kopieren alle drei löschen**, sonst stehen Platzhalter in der Liste und das erste echte Todo bekommt `T004`. `/todo-setup` erledigt das automatisch.

---

## Schritt 3: Pfad konfigurieren

```
/todo-pfad PROJEKT/TODO/TODO.html
```

Oder von Hand: `PROJEKT/TODO/.todo-config` anlegen, eine Zeile mit dem Pfad zur HTML.

---

## Erster Einsatz

```
/todo                          # Übersicht
/todo-add "Mein erstes Todo"
/todo-close T001
/todo-debug                    # Strukturprüfung
```

---

## Bestehendes Projekt aktualisieren

Läuft im Projekt schon eine `TODO.html`? Dann einmalig:

```
/todo-migrate
```

Der Befehl erkennt selbst, auf welchem Stand die Datei ist:

| Stand | Erkennungsmerkmal | Was passiert |
|---|---|---|
| **Altformat** (vor 1.0) | IDs `T-NNN` oder `data-kat` | vollständige Migration |
| **1.0er Stand** | `TNNN` + `data-kategorie`, aber kein `data-erstellt` | Kopf, Fuß und Skript erneuern, Zeitstempel nachtragen |
| **Aktuell** | `data-erstellt` und `btnCleanup` vorhanden | nichts |

Er legt vorher eine Sicherung an (`TODO.html.vor-migration-<datum>`) und ist wiederholbar gefahrlos.

> [!WARNING]
> Ältere Installationen legten Wrapper unter `~/.claude/commands/todo*.md` ab. Die gehören nicht zum dokumentierten Setup und lehren teilweise noch das Altformat — `/todo-add` würde damit wieder `T-NNN`-IDs schreiben. Prüfen und entfernen:
> ```bash
> grep -lE "T-[0-9]{3}|data-kat\"" ~/.claude/commands/todo*.md
> ```
> Alle Unterbefehle stehen in der SKILL.md, die Wrapper werden nicht gebraucht.

---

## Erledigte aufräumen

Erledigte Todos sammeln sich an. Drei Wege:

| Ziel | Mittel | Ändert die Datei? |
|---|---|---|
| Nur gerade nicht sehen | Knopf „✓ Erledigte ausblenden" | nein |
| Alte loswerden, im Browser | Knopf „🧹 Aufräumen" | ja, per Download |
| Alte loswerden, per Agent | `/todo-cleanup` | ja, direkt |

> [!IMPORTANT]
> Eine im Browser geöffnete HTML kann sich **nicht selbst überschreiben**. Der Aufräum-Knopf entfernt die Zeilen in der Ansicht und lädt danach eine bereinigte `TODO.html` herunter — die muss die bestehende Datei ersetzen, sonst sind die Zeilen beim nächsten Öffnen wieder da.

Beide Wege erfassen nur Zeilen mit gesetztem `data-erledigt`.

---

## HTML im Browser öffnen

Doppelklick genügt, oder `open PROJEKT/TODO/TODO.html`. Suche, Filter, Sortierung, Gruppieren und Aufräumen laufen vollständig lokal — kein Server nötig.

---

## Tipps

- **Offene nie löschen** — auf `done` setzen und den Grund in die Notiz schreiben. Erledigte dürfen nach Frist raus.
- **Keine Secrets** — keine Passwörter, Tokens, Zugangsdaten oder personenbezogenen Daten in Todos.
- **Committen** — TODO.html versionieren, dann sieht man in Git, wann was erledigt wurde.
- **IDs** sind fortlaufend und werden nie wiederverwendet, auch nicht nach dem Aufräumen.
- **Kategorien** sind Freitext, optional mit Unterkategorie. Der Knopf „🗂 Gruppieren" zeigt sie als Baum.
