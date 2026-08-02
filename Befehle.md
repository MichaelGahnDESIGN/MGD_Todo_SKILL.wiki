# Befehle — MGD ToDo SKILL

## `/todo`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Zeigt alle offenen Todos sortiert nach Priorität (Kritisch → Hoch → Mittel → Niedrig).
>
> Ausgabe:
> ```
> 📋 TINTLING TODO — Stand: 2026-06-16
> 14 Offen | 1 In Arbeit | 6 Erledigt | 21 Gesamt
>
> Kritisch  —
> Hoch      T-004  Freunde-System (Backend + UI)         [App-Feature]
> Hoch      T-005  Crafting-System Phase 2 — Editor-UI   [Editor-Feature]
> Mittel    T-006  Forschung-Tab: Demnächst-Badge        [App-Feature]
> ...
> ```

---

## `/todo-add <titel>`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Fügt ein neues Todo zur TODO.html hinzu. Generiert automatisch die nächste freie ID (T-NNN).
>
> ```
> /todo-add "Stripe Webhook-Signatur testen"
> ```
>
> Interaktiver Dialog fragt nach:
> - Kategorie: `app` / `editor` / `backend` / `infra` / `ux` / `playtest` / `doku`
> - Priorität: `kritisch` / `hoch` / `mittel` / `niedrig`
> - Notizen (optional)
> - Quelle (z. B. `PlayTest v0.1.4`, `Manuell`)
>
> Ergebnis in der HTML:
> ```html
> <tr data-status="offen" data-prio="hoch" data-kat="backend">
>   <td class="id-col">T-022</td>
>   <td class="titel-col">Stripe Webhook-Signatur testen</td>
>   ...
> </tr>
> ```

---

## `/todo-close <id>`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Markiert ein Todo als erledigt. Das Todo bleibt in der HTML — wird nie gelöscht.
>
> ```
> /todo-close T-004
> ```
>
> Ändert:
> - `data-status="offen"` → `data-status="done"`
> - Badge-Klasse → `s-done`, Text → `✓ Erledigt`
> - `class="row-done"` auf dem `<tr>` → Durchstreichung + gedimmte Farbe

---

## `/todo-update`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Interaktives Aktualisieren von Status und/oder Notizen.
>
> 1. Listet alle offenen Todos
> 2. Fragt nach ID (oder Stichwort)
> 3. Neuer Status: `offen` / `progress` / `done`
> 4. Notiz ergänzen? (optional)

---

## `/todo-pfad <pfad>`

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Setzt den Pfad zur TODO.html für das aktuelle Projekt. Gespeichert in `PROJEKT/TODO/.todo-config`.
>
> ```
> /todo-pfad PROJEKT/TODO/TODO.html
> /todo-pfad /absoluter/pfad/zur/TODO.html
> ```
>
> Standard-Fallback wenn keine Config existiert: `PROJEKT/TODO/TODO.html`.

---

## `/todo-sync`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Scannt Projekt-Quellen nach neuen Todos und schlägt Import vor:
>
> 1. `PlayTest/Test-Todo.md` — offene Checkboxen (`- [ ]`)
> 2. `AI/CODEX-TASKS/*.md` — Aufgaben aus Überschriften
> 3. `PROJEKT/TODO/*.md` — manuelle Todo-Dateien
>
> Für jeden Fund:
> ```
> Neues Todo gefunden: „Sammel-Cooldown verifizieren" (PlayTest v0.0.81)
> Hinzufügen? [y/n/alle]
> ```

---

## `/todo-debug`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Validiert die TODO.html und gibt Diagnose aus:
>
> ```
> ✔ HTML-Struktur: OK
> ✔ Keine doppelten IDs
> ✔ Alle <tr> haben data-status, data-prio, data-kat
> ✔ Alle Badge-Klassen bekannt
> → Nächste freie ID: T-022
> → Statistik: 14 Offen | 1 In Arbeit | 6 Erledigt | 21 Gesamt
> ```

---

## `/todo-export`

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — Gibt alle offenen Todos als Markdown-Tabelle aus:
>
> ```markdown
> | ID    | Titel                              | Prio   | Kategorie    | Status |
> |-------|------------------------------------|--------|--------------|--------|
> | T-004 | Freunde-System (Backend + UI)      | Hoch   | App-Feature  | Offen  |
> | T-005 | Crafting-System Phase 2 (Editor)   | Hoch   | Editor       | Offen  |
> | T-006 | Forschung-Tab: Demnächst-Badge     | Mittel | App-Feature  | Offen  |
> ...
> ```
