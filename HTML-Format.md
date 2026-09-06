# HTML-Format — TODO.html Struktur

Alle Todos sind `<tr>`-Zeilen in `<tbody id="todoBody">`. Das Format ist bewusst einfach gehalten — KI-Agenten können es direkt editieren.

## Zeilen-Struktur

> [!TIP]
> **🤖 FÜR KI-AGENTEN**
>
> ```html
> <tr data-status="offen"
>     data-prio="hoch"
>     data-kategorie="features"
>     data-unterkategorie="sozial"
>     data-erstellt="2026-09-01T14:30">
>   <td class="id-col">T001</td>
>   <td class="titel-col">Mein Todo</td>
>   <td><span class="badge k-cat">Features</span> <span class="crumb-sep">›</span> <span class="badge k-subcat">Sozial</span></td>
>   <td><span class="badge p-hoch">Hoch</span></td>
>   <td><span class="badge s-offen">Offen</span></td>
>   <td class="quelle-col">PlayTest v0.1.4</td>
>   <td class="notizen-col">Optionale Notiz</td>
>   <td class="datum-col">2026-09-01</td>
> </tr>
> ```
>
> Erledigte Zeile — zusätzlich `class="row-done"`, `data-erledigt` und das Erledigungsdatum in der Datumsspalte:
> ```html
> <tr class="row-done" data-status="done" data-prio="hoch" data-kategorie="wartung"
>     data-erstellt="2026-06-16T09:00" data-erledigt="2026-08-20T17:12">
>   ...
>   <td><span class="badge s-done">✓ Erledigt</span></td>
>   ...
>   <td class="datum-col">2026-06-16<span class="datum-erledigt">✓ 2026-08-20</span></td>
> </tr>
> ```

---

## IDs

`TNNN`, ohne Bindestrich: `T001`, `T002`, … `T199`, `T1200`. Fortlaufend, **nie wiederverwendet** — auch nicht, nachdem ein Todo erledigt oder aufgeräumt wurde. Sonst zeigen alte Querverweise („siehe T042") plötzlich auf ein fremdes Todo.

> [!WARNING]
> Vor Version 1.0.0 lauteten IDs `T-NNN` (mit Bindestrich). Eine Datei in diesem Altformat nicht von Hand anfassen — `/todo-migrate` aufrufen.

---

## data-Attribute

| Attribut | Pflicht | Werte |
|---|---|---|
| `data-status` | ja | `offen` · `progress` · `done` |
| `data-prio` | ja | `kritisch` · `hoch` · `mittel` · `niedrig` |
| `data-kategorie` | ja | Freitext-Slug, frei wählbar |
| `data-unterkategorie` | nein | Freitext-Slug innerhalb der Kategorie; Attribut ganz weglassen, wenn ungenutzt |
| `data-erstellt` | ja | `YYYY-MM-DDTHH:MM` |
| `data-erledigt` | nur bei `done` | `YYYY-MM-DDTHH:MM` |

---

## data-status Werte

| Wert | Badge-Klasse | Anzeige | Effekt |
|---|---|---|---|
| `offen` | `s-offen` | Offen | — |
| `progress` | `s-progress` | In Arbeit | — |
| `done` | `s-done` | ✓ Erledigt | `row-done` am `<tr>`: durchgestrichen, gedimmt |

---

## Kategorien sind Freitext

Seit 1.0.0 gibt es **keine feste Liste** mehr. Anlegen, was zum Projekt passt: „Sicherheit", „Datenschutz", „Features", „Wartung". Jede Kategorie kann optional eine Unterkategorie haben.

Die Filter-Dropdowns füllen sich beim Öffnen der Datei automatisch aus den tatsächlich vorkommenden Werten — es muss nirgends eine Liste gepflegt werden.

Für Badges gibt es genau zwei Klassen: `k-cat` (Kategorie) und `k-subcat` (Unterkategorie). Die Farbe kennzeichnet die Ebene, nicht den konkreten Wert.

> [!WARNING]
> Die alten wertgebundenen Klassen `k-app`, `k-editor`, `k-backend`, `k-infra`, `k-ux`, `k-playtest`, `k-doku` sind mit 1.0.0 entfallen.

---

## Zeitstempel

Zwei Zeitpunkte, weil „seit wann offen" und „seit wann erledigt" verschiedene Fragen sind:

- **`data-erstellt`** — wann das Todo angelegt wurde. Die sichtbare Datumsspalte zeigt davon das Datum.
- **`data-erledigt`** — wann es erledigt wurde. Nur bei `data-status="done"`. Daran hängt das Aufräumen.

**Rückwärtskompatibilität:** Fehlt `data-erstellt`, gilt der Text der Datumsspalte. Fehlt `data-erledigt` bei einer erledigten Zeile, hat sie kein bekanntes Erledigungsdatum und wird vom Aufräumen **nie** erfasst.

Aus migrierten Altdateien lässt sich `data-erledigt` nicht rekonstruieren — dort stand nie ein Erledigungsdatum. Solche Zeilen bleiben also liegen. Das ist Absicht: lieber eine alte Zeile zu viel behalten als eine fälschlich entfernen.

---

## Notizen: kurz oder ausklappbar

Reiner Text reicht:

```html
<td class="notizen-col">Kurzer Hinweis</td>
```

Für mehr Kontext eine ausklappbare Langbeschreibung — die Kurzfassung bleibt beim Überfliegen sichtbar:

```html
<td class="notizen-col"><details><summary>Kurzbeschreibung</summary>Langbeschreibung mit Belegen, Datei:Zeile-Referenzen, Entscheidungsgründen…</details></td>
```

---

## Ansichten in der HTML

| Knopf | Wirkung | Ändert die Datei? |
|---|---|---|
| **🗂 Gruppieren** | Baum nach Kategorie › Unterkategorie statt flacher Liste | nein |
| **✓ Erledigte ausblenden** | blendet alle `done`-Zeilen aus, zusätzlich zu Suche und Filtern | nein |
| **🧹 Aufräumen** | entfernt erledigte Todos, deren Erledigung mehr als einen Monat zurückliegt | ja, per Download |
| **↺ Reset** | setzt Suche, Filter, Sortierung und Ausblenden zurück | nein |

> [!IMPORTANT]
> Eine im Browser geöffnete HTML kann sich nicht selbst überschreiben. „🧹 Aufräumen" entfernt die Zeilen in der Ansicht und lädt danach eine bereinigte `TODO.html` herunter — **die muss die bestehende Datei ersetzen**. Wer das umgehen will, nimmt `/todo-cleanup`.

---

## Keine externen Abhängigkeiten

Die Datei ist vollständig self-contained: inline CSS, inline JavaScript, keine CDN-Links, keine Schriftarten von außen. Sie funktioniert offline und per Doppelklick.

Prüfen lässt sich das so:

```bash
grep -cE 'src="http|href="http.*\.css' TODO.html   # muss 0 ergeben
```
