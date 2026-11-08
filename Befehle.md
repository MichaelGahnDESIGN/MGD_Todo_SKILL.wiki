# Befehle — MGD ToDo SKILL

Alle Befehle stehen in der [SKILL.md](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/blob/main/SKILL.md). Diese Seite fasst sie mit Beispielen zusammen.

| Befehl | Kurz |
|---|---|
| [`/todo-setup`](#todo-setup) | Projekt einmalig einrichten |
| [`/todo`](#todo) | Übersicht offener Todos |
| [`/todo-add`](#todo-add-titel) | Neues Todo anlegen |
| [`/todo-close`](#todo-close-id) | Todo als erledigt markieren |
| [`/todo-update`](#todo-update) | Status und Notizen interaktiv ändern |
| [`/todo-doku [Thema]`](#todo-doku-thema) | Living Documentation, TODO und lokalen Graphify-Index synchronisieren |
| [`/todo-pfad`](#todo-pfad-pfad) | Pfad zur TODO.html setzen |
| [`/todo-debug`](#todo-debug) | Struktur prüfen, Statistik |
| [`/todo-migrate`](#todo-migrate) | Bestehende Datei auf aktuellen Stand bringen |
| [`/todo-cleanup`](#todo-cleanup) | Alte erledigte Todos entfernen |
| [`/todo-sync`](#todo-sync) | Aus Projekt-Quellen importieren |
| [`/todo-export`](#todo-export) | Markdown-Export |
| [`/info`](#info) | Projekt-Status-Schnappschuss |

---

## `/todo-doku [Thema]`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Hält fachlich zusammengehörige Dokumentationsstände
> aktuell: erst die kanonische Living Documentation, dann passende Todos und
> zum Schluss den lokalen Graphify-Index.

Der Agent liest zuerst Projektregeln und vorhandene Änderungen, sucht passende
Fachseiten und Todo-IDs und kennzeichnet bestätigte Entscheidungen, Vorschläge
und offene Fragen getrennt. Ein Todo wird nicht allein deshalb geschlossen,
weil eine Doku aktualisiert wurde. Graphify wird über den Projektbefehl lokal
neu aufgebaut; generierte Dateien werden nicht von Hand editiert. Secrets,
ausgeschlossene Ordner und private Backups bleiben unberührt. Es gibt keine
automatischen Commits, Pushes oder Deployments.

Die vollständige, portable Anweisung liegt im Repository unter
[`skills/todo-doku/SKILL.md`](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/blob/main/skills/todo-doku/SKILL.md).

Seit [v1.4.0](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/releases/tag/v1.4.0)
ist der Befehl Bestandteil des veröffentlichten Pakets. In Claude Code
`/todo-doku [Thema]` verwenden; in Codex den projektlokalen Skill mit
`$todo-doku` oder im Skill-Selektor aufrufen. Die geprüfte Installation steht
im [README](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/blob/v1.4.0/README.md#installation).

---

## `/todo-setup`

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Richtet ein Projekt einmalig ein. In jedem neuen Projekt der erste Befehl.
>
> Legt `PROJEKT/TODO/TODO.html` aus der Vorlage an, setzt den Projektnamen im Titel, **entfernt die Beispielzeilen der Vorlage** und schreibt den Pfad in `.todo-config`.
>
> Existiert bereits eine Datei, wird nichts überschrieben — der Befehl prüft stattdessen den Stand und schlägt bei Bedarf `/todo-migrate` vor.

---

## `/todo`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Zeigt alle offenen Todos sortiert nach Priorität (Kritisch → Hoch → Mittel → Niedrig).
>
> Ausgabe:
> ```
> 📋 PROJEKT TODO — Stand: 2026-09-01
> 14 Offen | 1 In Arbeit | 6 Erledigt | 21 Gesamt
>
> Kritisch  —
> Hoch      T004  Freunde-System (Backend + UI)      Features › Sozial
> Hoch      T005  Crafting Phase 2 — Editor-UI       Features › Editor
> Mittel    T006  Forschung-Tab: Demnächst-Badge     Features
> ```

---

## `/todo-add <titel>`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Fügt ein neues Todo hinzu und vergibt die nächste freie `TNNN`-ID.
>
> ```
> /todo-add "Stripe Webhook-Signatur testen"
> ```
>
> Der Dialog fragt nach:
> - **Kategorie** — Freitext. Bereits vorhandene werden zur Wiederverwendung angezeigt, neue sind jederzeit möglich.
> - **Unterkategorie** — optional, Freitext innerhalb der Kategorie.
> - **Priorität** — `kritisch` / `hoch` / `mittel` / `niedrig`
> - **Notizen** — kurz reicht; bei Bedarf als ausklappbare Langbeschreibung.
> - **Quelle** — z. B. `PlayTest v0.1.4`, `CODEX-TASKS`, `Manuell`
>
> Setzt `data-erstellt` auf den aktuellen Zeitpunkt. `data-erledigt` bleibt weg, solange das Todo offen ist.
>
> Ergebnis in der HTML:
> ```html
> <tr data-status="offen" data-prio="hoch" data-kategorie="backend"
>     data-erstellt="2026-09-01T14:30">
>   <td class="id-col">T022</td>
>   <td class="titel-col">Stripe Webhook-Signatur testen</td>
>   ...
> </tr>
> ```

---

## `/todo-close <id>`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Markiert ein Todo als erledigt. Das Todo bleibt in der Datei.
>
> ```
> /todo-close T004
> ```
>
> Ändert:
> - `data-status="offen"` → `data-status="done"`
> - **`data-erledigt` auf den aktuellen Zeitpunkt** — ohne diesen Wert wird die Zeile vom Aufräumen nie erfasst
> - Datumsspalte bekommt `<span class="datum-erledigt">✓ YYYY-MM-DD</span>`
> - Badge-Klasse → `s-done`, Text → `✓ Erledigt`
> - `class="row-done"` am `<tr>` → Durchstreichung, gedimmte Farbe

---

## `/todo-update`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Interaktives Ändern von Status, Kategorie und Notizen.
>
> 1. Listet die offenen Todos
> 2. Fragt nach ID oder Stichwort
> 3. Neuer Status: `offen` / `progress` / `done`
> 4. Kategorie oder Unterkategorie ändern? (optional)
> 5. Notiz ergänzen? (optional, auf Wunsch als Langbeschreibung)

---

## `/todo-pfad <pfad>`

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Setzt den Pfad zur TODO.html für das aktuelle Projekt, gespeichert in `PROJEKT/TODO/.todo-config`.
>
> ```
> /todo-pfad PROJEKT/TODO/TODO.html
> /todo-pfad /absoluter/pfad/zur/TODO.html
> ```
>
> Fallback ohne Config: `PROJEKT/TODO/TODO.html`.

---

## `/todo-debug`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Validiert die Datei und gibt Diagnose aus:
>
> ```
> ✔ HTML-Struktur: OK
> ✔ Keine doppelten IDs
> ✔ Alle <tr> haben data-status, data-prio, data-kategorie
> ✔ Alle Zeilen haben data-erstellt
> ✔ Keine Altformat-Reste (T-NNN, data-kat)
> ✔ Alle Badge-Klassen bekannt
> → Nächste freie ID: T022
> → 14 Offen | 1 In Arbeit | 6 Erledigt | 21 Gesamt
> → 5 Kategorien, 3 Unterkategorien
> ```
>
> Findet der Befehl Altformat-Reste oder fehlende Zeitstempel, schlägt er `/todo-migrate` vor.

---

## `/todo-migrate`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Bringt eine bestehende TODO.html auf den aktuellen Stand. Legt vorher eine Sicherung an und ist wiederholbar gefahrlos.
>
> Der Befehl bestimmt zuerst, auf welchem Stand die Datei ist:
>
> | Stand | Erkennungsmerkmal | Was passiert |
> |---|---|---|
> | **Altformat** (vor 1.0) | IDs `T-NNN` oder `data-kat` | vollständige Migration |
> | **1.0er Stand** | `TNNN` + `data-kategorie`, aber kein `data-erstellt` oder kein `id="btnCleanup"` | Kopf, Fuß und Skript erneuern, `data-erstellt` nachtragen |
> | **Aktuell** | `data-erstellt` **und** `btnCleanup` vorhanden | nichts, nur Stand melden |
>
> Diese Unterscheidung ist der Kern: eine Datei aus 1.0.x sieht strukturell korrekt aus, hat aber weder Zeitstempel noch die neuen Knöpfe.
>
> **`data-erledigt` wird nicht rekonstruiert** — in Altdaten gab es kein Erledigungsdatum. Erledigte Altzeilen bleiben ohne dieses Attribut und werden vom Aufräumen nie erfasst.

---

## `/todo-cleanup`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Entfernt erledigte Todos, deren Erledigung länger zurückliegt. Das Gegenstück zum Knopf „🧹 Aufräumen", aber direkt an der Datei — ohne Browser, ohne Download.
>
> ```
> /todo-cleanup             # Standard: älter als ein Monat
> /todo-cleanup 3monate
> /todo-cleanup 2026-01-01
> ```
>
> Ablauf: Sicherung anlegen → Kandidaten sammeln → **zur Bestätigung vorlegen** → entfernen → Zeilenzahl prüfen → `/todo-debug`.
>
> Zeilen ohne `data-erledigt` werden nie erfasst. Entfernte IDs werden **nicht** neu vergeben.

---

## `/todo-sync`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Scannt Projekt-Quellen nach neuen Todos und schlägt den Import vor:
>
> 1. `PlayTest/Test-Todo.md` — offene Checkboxen (`- [ ]`)
> 2. `AI/CODEX-TASKS/*.md` — Aufgaben aus Überschriften
> 3. `PROJEKT/TODO/*.md` — weitere Todo-Dateien
>
> Für jeden Fund:
> ```
> Neues Todo gefunden: „Sammel-Cooldown verifizieren" (PlayTest v0.0.81)
> Vorgeschlagene Kategorie: playtest
> Hinzufügen? [y/n/alle]
> ```

---

## `/todo-export`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Gibt alle offenen Todos als Markdown-Tabelle aus, für Commits, PRs oder Release-Notes. Kategorie und Unterkategorie als Breadcrumb:
>
> ```markdown
> | ID   | Titel                            | Prio   | Kategorie          | Status |
> |------|----------------------------------|--------|--------------------|--------|
> | T004 | Freunde-System (Backend + UI)    | Hoch   | Features › Sozial  | Offen  |
> | T005 | Crafting Phase 2 — Editor-UI     | Hoch   | Features › Editor  | Offen  |
> | T006 | Forschung-Tab: Demnächst-Badge   | Mittel | Features           | Offen  |
> ```

---

## `/info`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Kompakter Projekt-Status-Schnappschuss: Git-Zustand,
> Todo-Statistik und optional ein Live-Check, alles in wenigen Zeilen zum
> Überfliegen. Ergänzt `/todo` (Fokus auf die Aufgabenliste) um den
> Gesamtblick auf das Repo.
>
> ```
> /info
> /info https://example.com
> ```
>
> Ablauf:
> 1. **Git-Zustand** — Branch, `git status --short` (sauber oder
>    zusammengefasst, keine volle Liste bei vielen Dateien), letzter Commit
>    (Kurzhash, Betreff, relative Zeit), Abgleich mit dem
>    Remote-Tracking-Branch (`git rev-list --left-right --count HEAD...@{u}`).
>    Kein Tracking-Branch/kein Remote → dieser Teilsatz entfällt einfach,
>    kein Fehler.
> 2. **Todo-Statistik** — dieselbe Logik wie am Ende von `/todo-debug`
>    (Offen / In Arbeit / Erledigt / Gesamt, Kategorien-Anzahl). Keine
>    TODO.html vorhanden → Abschnitt entfällt.
> 3. **Optionaler Live-Check** — nur bei erkennbarer Live-URL (Argument,
>    `package.json`-Feld o. ä.): einfacher Statuscode-Check per `curl`.
>    Keine erkennbare URL → wird nicht geraten, Abschnitt entfällt.
>
> Beispielausgabe:
> ```
> 📍 Branch: main (im Sync mit origin/main)
> 📝 Git: sauber (keine offenen Änderungen)
> 🕒 Letzter Commit: a1b2c3d "release(v0.18.2): ..." (vor 2 Std.)
> ✅ Todos: 12 Offen · 3 In Arbeit · 71 Erledigt (86 gesamt, 9 Kategorien)
> ```
