# HTML-Format — TODO.html Struktur

Alle Todos sind `<tr>`-Zeilen in `<tbody id="todoBody">`. Das Format ist bewusst einfach gehalten — KI-Agenten können es direkt editieren.

## Zeilen-Struktur

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```html
> <tr data-status="offen"
>     data-prio="hoch"
>     data-kat="app">
>   <td class="id-col">T-001</td>
>   <td class="titel-col">Mein Todo</td>
>   <td><span class="badge k-app">App-Feature</span></td>
>   <td><span class="badge p-hoch">Hoch</span></td>
>   <td><span class="badge s-offen">Offen</span></td>
>   <td class="quelle-col">PlayTest v0.1.4</td>
>   <td class="notizen-col">Optionale Notiz</td>
>   <td class="datum-col">2026-06-16</td>
> </tr>
> ```
>
> Erledigte Zeile (zusätzlich `class="row-done"`):
> ```html
> <tr class="row-done" data-status="done" data-prio="hoch" data-kat="infra">
>   ...
>   <td><span class="badge s-done">✓ Erledigt</span></td>
>   ...
> </tr>
> ```

---

## data-status Werte

| Wert | Badge-Klasse | Anzeige | CSS-Effekt |
|------|-------------|---------|-----------|
| `offen` | `s-offen` | Offen | — |
| `progress` | `s-progress` | In Arbeit | — |
| `done` | `s-done` | ✓ Erledigt | `row-done` auf `<tr>`: gedimmt + Durchstreichung |

---

## data-prio Werte

| Wert | Badge-Klasse | Farbe |
|------|-------------|-------|
| `kritisch` | `p-kritisch` | Rot |
| `hoch` | `p-hoch` | Orange |
| `mittel` | `p-mittel` | Gold |
| `niedrig` | `p-niedrig` | Grau |

---

## data-kat Werte

| Wert | Badge-Klasse | Bedeutung |
|------|-------------|-----------|
| `app` | `k-app` | App-Feature (Flutter/Mobile) |
| `editor` | `k-editor` | Editor-Feature (Web-Editor) |
| `backend` | `k-backend` | Backend / API |
| `infra` | `k-infra` | Infrastruktur / DevOps |
| `ux` | `k-ux` | UX / Design / Polishing |
| `playtest` | `k-playtest` | Test-Aufgaben |
| `doku` | `k-doku` | Dokumentation |

---

## IDs

> [!TIP]
> **🤖 FÜR KI-AGENTEN** — IDs sind fortlaufend (`T-001`, `T-002`, …) und werden **nie wiederverwendet**.
> Auch erledigte Todos behalten ihre ID. `/todo-debug` zeigt die nächste freie ID.

---

## Regeln

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> - **Nie löschen**: Todos nur als `done` markieren
> - **Keine Secrets**: keine Passwörter, Tokens, Keys in Todos
> - **Self-contained**: die HTML braucht kein CDN, keinen Server
> - **Committen**: TODO.html versionieren — Git-History zeigt wann was erledigt wurde
