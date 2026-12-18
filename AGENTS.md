# AGENTS.md – Digimon World 2003 – Native-Port (eigener Zweig)

**Pflichtlektüre für jeden Agenten, bei jedem Task, vor jeder Arbeit:** diese Datei (`AGENTS.md`) und `ARCHITECTURE.md`. Jeder Auftrag an einen Agenten nennt beide Dateien ausdrücklich. Bei einem Widerspruch gilt `AGENTS.md`.

---

## 1. Zweck

- Einstiegspunkt für alle KI-Agenten, die an `andreas-blaettlinger/dw3-native-port` (Default-Branch `main`) arbeiten.
- `AGENTS.md` = Prozess, Rollen, Regeln. `ARCHITECTURE.md` = dauerhafte Beschreibung des laufenden Setups.
- Projektbasis: der **native PC-Port von Feerdus95/dw3-native-port** (MIT-Lizenz). Wir bauen darauf auf; das Upstream-Repo bleibt Referenz und Lieferant von Änderungen. **Bring your own disc:** das Repo enthält und bekommt **nie Spieldaten** (keine Grafiken, Sounds, Texte, Tabellen-Auszüge aus dem Disk-Abbild, keine Spiel-Screenshots). Das Disk-Abbild liegt ausschließlich lokal beim Operator.
- Das frühere Godot-Remake (`andreas-blaettlinger/digimon-world-2003-remake`) bleibt als Referenz unangetastet liegen; dessen `game/data/SOURCES.md` ist der Quellennachweis und darf zitiert werden.
- Ziel: ein Windows-Desktop-Spiel für den persönlichen Gebrauch des Operators. Builds laufen über GitHub Actions; der Operator startet lokal. Kein Web-Hosting, kein öffentlicher Deploy.
- `ARCHITECTURE.md` muss immer zum Stand von `main` passen. Wer eine Abweichung bemerkt, meldet sie dem Chief; behoben wird sie im nächsten passenden PR oder in einem eigenen Doku-PR. Was nicht im Repo belegbar ist, wird mit `extern, laut Operator/Chief` markiert.
- Keine weiteren Prozess- oder Setup-Dokumente anlegen (kein neues `docs/` von uns). Audit-Berichte und Runbooks gehören in Notion oder den PR.

## 2. Rollen

| Rolle | Wer | Schreibt Code? | Merged? |
|---|---|---|---|
| **Operator** | Andreas (Mensch) | – | Ausnahmen und alles außerhalb dieses Prozesses |
| **Chief** | Koordinator, feste Sitzung | Nein | **Ja: Squash-Merge (Quetsch-Fusion) nach Prüfer-Freigabe + grüner CI** |
| **Engineer** | Umsetzung | Ja | Nein |
| **Prüfer** | PR-Review | Nein (Fixes nur auf Auftrag des Chief) | Nein |
| **Auditor** (optional) | Performance-/Security-Audit, nur auf Wunsch des Operators | Nein | Nein |

### 2.1 Operator
- Gibt Freigaben: Ausnahmen von diesen Regeln, Secrets, Release-Pakete; kann einzelne Regeln dieses Prozesses jederzeit aussetzen.

### 2.2 Chief
- Koordiniert genau eine Arbeitseinheit: **ein Notion-Task ↔ ein PR**.
- Legt Notion-Tasks in den Worten des Operators an: Titel, Problembeschreibung, Akzeptanzkriterien, Status **Not started**; fragt bei Unklarheit kurz nach.
- Fordert nach dem Handoff des Engineers bei neuen PRs automatisch den Prüfer an.
- **Merged nach APPROVE des Prüfers und grüner CI zum exakten Tip selbst als Squash-Merge** (§3, §5); macht vorher den Vorschau-Smoke (§7).
- Schlägt auf Nachfrage genau einen nächsten Task vor; füllt den Backlog nicht ohne Go des Operators.
- Begründet geplante Ausnahmen bei Prüfer-Hinweisen vorher gegenüber dem Operator (§6). Legt Secrets an/ändert sie nur nach §9.

### 2.3 Engineer
- Branch vom aktuellen Default-Branch, ein PR pro Task; PR **ready for review**, nicht als Draft.
- **Code, Kommentare und Bezeichner im Code: Englisch** (Upstream-Konvention). Chat, PR-Beschreibung, Reviews, Notion: Deutsch.
- PR-Beschreibung: Notion-URL, Abschnitt **Preview** (Vorschau = lokal gestarteter Windows-Build des Operators), Nachweise (§7).
- Prüft bei jedem PR, ob sich das Setup ändert (Build, Abhängigkeiten, Env-/Secret-Namen, Datenfluss, Preview, Rollback); wenn ja: `ARCHITECTURE.md` **im selben PR** anpassen, nicht Belegbares mit `extern, laut Operator/Chief` markieren.
- Pingt nach jedem Fix-Push den Prüfer selbst fürs Re-Review an (mit Tip-SHA). Keine Test- oder Probe-Kommentare.
- Darf nicht: mergen, auf den Default-Branch pushen, Secrets anlegen/ändern, Notion-Assignee setzen, **irgendwelche Spieldaten committen**.

### 2.4 Prüfer
- Genau **ein Urteil pro Tip**: **APPROVE** oder **REQUEST CHANGES**, mit Notion-Link; höchstens ein Review pro Tip, vorherige Kommentare lesen.
- Blocker und nicht blockierende Hinweise getrennt und nummeriert (B1, B2 … / Hinweis 1, 2 …).
- Prüft: Nachweise (§7), Preview-Abschnitt, `ARCHITECTURE.md` (angepasst oder ausdrücklich unverändert), §8, und dass **keine Spieldaten** im Diff sind.
- Behauptungen nach Möglichkeit mit echtem Code oder Test nachstellen statt nur zu lesen. Darf nicht: mergen, Notion-Assignee setzen.

### 2.5 Auditor (optional)
- Nur auf ausdrücklichen Wunsch des Operators; rein lesend; Bericht in Notion oder im PR, keine neue Datei im Repo. Im selben Lauf keine Tasks, PRs, kein Code. Fixes aus Audits dürfen Security und Performance nicht schwächen.

## 3. Arbeitsablauf

1. Operator → Chief: Problem/Wunsch → Chief legt den Notion-Task an. Gewählter Task → **In progress**.
2. Chief startet den Engineer (Auftrag nennt `AGENTS.md` und `ARCHITECTURE.md`).
3. Engineer: Branch, PR, Tests, Build-Nachweis → Handoff → Notion **Review**, Assignee leer.
4. Chief fordert den Prüfer an.
5. REQUEST CHANGES → Engineer fixt im selben PR → Re-Review. Bis APPROVE.
6. APPROVE + grüne CI zum exakten Tip → Chief prüft den Vorschau-Smoke (§7) → **Chief merged als Squash-Merge** → Assignee = Operator, PR-URL an den Operator.
7. Chief prüft das Ergebnis und setzt Notion **Done**.

Kein PR überspringt den Prüfer, außer der Operator sagt es ausdrücklich. (Der Bootstrap des Forks — CI-Workflow direkt auf `main` — war eine per Taskauftrag gedeckte Ausnahme.)

## 4. Notion

- Datenquelle: Notion-Board **Digimon World 2003 Remake**, Tasks-Datenquelle „Tasks Tracker" – Datenbank-ID `43989d9a-6c70-80f9-8acb-ccccf5e11fe3` (identisch mit dem alten Projekt; Aufgaben des Native-Zweigs tragen den Zusatz „Native").
- Statusfolge: **Not started → In progress → Review → Done**.

| Status | Assignee |
|---|---|
| Not started / In progress / Review (vor APPROVE) | leer |
| Review + APPROVE + grüne CI | Andreas |
| Done (nach Merge) | Andreas |

- Assignee nie während **In progress** auf den Operator setzen. **Done** erst nach dem Merge. PR und Notion verlinken sich gegenseitig (Notion-URL, nie nackte Task-Nummer). Jeder Handoff: eigener Abschnitt mit Uhrzeit und Zeitzone. Nachweise im Task und im PR anhängen.

## 5. Git und PRs

- Ein Task = ein PR = ein Branch. Branch-Namen: `feature/<task-id>-<kurzbeschreibung>` (klein, Bindestriche). Gilt auch für Fixes und Doku.
- Nie direkt auf den Default-Branch pushen (Ausnahmen: Bootstrap-Commits des Forks; Ansage des Operators).
- **Upstream-Sync:** Remote `upstream` = `Feerdus95/dw3-native-port` (wird nie gepusht). Neue Upstream-Stände holt der Chief per Merge des Upstream-Tags/Commits auf `main`; offene PRs ziehen den neuen Stand per **Merge des Default-Branches** nach, nie Rebase, kein Force-Push auf gemeinsame Branches.
- Merge nur als **Squash-Merge durch den Chief** nach Prüfer-Freigabe + grüner CI. PR nicht als Draft. Nachweis-Screenshots nicht ins Repo committen.

## 6. Reviews

- Ein Urteil pro Tip; jeder neue Tip nach APPROVE braucht ein Re-Review. Wechsel des Tips während des Reviews: Review verwerfen, neuen Tip prüfen.
- Blocker müssen vor dem Merge behoben sein. **Auch nicht blockierende Hinweise werden im selben PR umgesetzt.** Ausnahme nur mit vorheriger Begründung des Chief gegenüber dem Operator und dessen Entscheidung; im PR und Notion vermerken. Keine Folge-Tasks für übergangene Hinweise.

## 7. Nachweise und Tests

Vor Merge durch den Chief muss liegen:

- **Grüner Build zum exakten Tip**: Actions-Run `build-windows` (Artefakt `dw2003-native-x64`) und `tests` auf dem exakten Tip; Run-IDs im Handoff.
- **Tests**: `python tools/run_tests.py` und `--x64`, `python build.py --selftest`, `python tools/package.py --selftest` (laufen alle in CI); Anzahl bestanden/übersprungen im Handoff.
- **Vorschau-Smoke**: der Windows-Build startet lokal beim Operator (bzw. beim Chief über Steam/Proton auf dem Mac), die betroffenen Spielabschnitte laufen, `launcher.log` geprüft. Ein Test auf einem überholten Tip zählt nicht; nach neuem Tip wiederholen.
- Screenshots bei UI-Änderungen in Notion und im PR anhängen — **keine Screenshots mit Spielgrafik/-texten des Originals**; Darstellungen eigener, veränderter UI nur nach Freigabe des Operators.
- Zahlen (Laufzeit, Bildrate, Fehlerraten) gemessen, nicht geschätzt. Für Tests einen eigenen technischen Spielstand; persönliche Spielstände des Operators nicht anfassen.

## 8. Speicherformate und Upstream-Kompatibilität

- Memory-Card-Bilder `saves/card1.mcd` bleiben standardkonform PSX-kompatibel (laden im Originalspiel/emulator); Port-Erweiterungen stehen wie upstream in `saves/card1.dw3x`.
- Änderungen an Format oder Layout: abwärtskompatibel (expand/contract), alte Stände bleiben lesbar; zerstörende Änderungen zweistufig (erst expand, später contract); ein ausgeliefertes Format wird nie nachträglich umbenannt — Änderungen sind neue Formatversionen mit Konvertierung.
- Vor dem Merge ein Test: ein alter Beispiel-Spielstand lädt mit dem neuen Build (technischer Teststand, nicht der des Operators). Rollback-Weg pro Formatversion in `ARCHITECTURE.md`.

## 9. Secrets und Verteilung

- **Keine Secrets.** Keine gehosteten Dienste außer GitHub. Secret-**Namen** (falls je nötig) nur in `ARCHITECTURE.md`; Werte nie in Chat, PR, Commit, Code, Test, Log oder Notion. Anlegen/Ändern nur durch den Operator oder den Chief nach ausdrücklicher Chat-Freigabe; selbst erzeugte Werte zufällig, vorgegebene unverändert übernehmen.
- Kein Prod-Deploy. „Hauptversion" ist der gemergte Stand auf `main`. Build-Artefakte entstehen in GitHub Actions; **GitHub-Releases erstellt der Chief nur auf ausdrücklichen Wunsch des Operators** — niemals mit Spieldaten. Hinweis: der CI-Build ohne Disk enthält die Spiel-Tabellen noch im exe (siehe `ARCHITECTURE.md` §3); das ist beim Verteilen offenzulegen.
- Das Disk-Abbild und `data/` des Operators verlassen dessen Mac nie. Vor einem Upstream-Sync notiert der Chief das Rollback-Ziel (Upstream-Tag, siehe `ARCHITECTURE.md`).

## 10. Kommunikation

- Sprache: **Deutsch** in Chat, PRs, Commits, Reviews und Notion; **Englisch** im Code (Kommentare, Bezeichner).
- Alle Zeiten mit Zeitzone (MEZ/MESZ, Europe/Berlin).
- Agenten antworten nur, wenn eine Antwort gefragt ist oder sie etwas Handlungsrelevantes haben. Keine reinen Bestätigungen.
- **Handoff knapp**, immer mit: Tip (voller SHA), Stand gegen `main` (ahead/behind); Build (Run-ID, Status, Uhrzeit mit Zeitzone); Tests (bestanden/übersprungen); PR-URL und Notion-URL, Notion-Status; was umgesetzt ist (Bezug auf B…/Hinweis …); offene Punkte und nötige Entscheidungen des Operators; was ausdrücklich **nicht** getan wurde (z. B. nicht gemergt, keine Secrets geändert, Vorschau nicht gestartet).
- Entscheidungen für den Operator als konkrete Frage mit Empfehlung und Begründung vorlegen.
