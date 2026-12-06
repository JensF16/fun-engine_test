# Arbeitsanweisungen für KI-Agenten

Diese Regeln gelten für jede KI (Claude Code, Codex, Cursor usw.), die in diesem Repository arbeitet. Sie sind verbindlich.

## Projekt

- Das gesamte Projekt steckt in einer Datei: `index.html` (Spielesammlung mit Menü, u. a. Suppenküche Aalen, Snake, Schach).
- Sprache für Texte im Spiel, Commits und PRs: **Deutsch**.
- DEV-Modus zum Testen: `index.html?dev` (keine Ranglisten, Suppenküche ohne Speichern, Ausbauten und Markttag einstellbar, Zeitraffer).
- Keine Annahmen treffen: Bei Unklarheiten nachfragen, bevor etwas umgesetzt wird.

## 1. Branches

Jede Änderung passiert auf einem eigenen Branch, nie direkt auf `main`. Der Präfix richtet sich nach dem Inhalt:

| Präfix | Wann |
|---|---|
| `fix/{branchname}` | **ausschließlich** Bugfixes, keine neuen Funktionen, keine Balance- oder Verhaltensänderungen |
| `feat/{branchname}` | neue Features, auch gemischt mit Fixes und Änderungen |
| `chore/{branchname}` | Änderungen am Kern bzw. an der Architektur (Struktur, Refactoring, Speicherformat, Build, Repo-Setup, diese Anweisungen) |

- `{branchname}`: kurz, kleingeschrieben, Wörter mit `_` getrennt, keine Umlaute (z. B. `feat/suppenkueche_balance`, `fix/snake_highscore`).
- Wenn unklar ist, welcher Präfix passt: nachfragen.
- Kommt auf einem `fix/` Branch doch ein Feature dazu, wird das gemeldet und der Branch nach Rücksprache als `feat/` weitergeführt.

## 2. Commits auf dem Branch

- Mehrere kleine Commits sind ausdrücklich erwünscht: ein Commit pro abgeschlossenem Schritt.
- Jeder Commit hat einen eigenen kleinen Changelog:
  - Titelzeile: `Bereich: Kurzbeschreibung` (z. B. `Suppenküche: Tablett kostet 300 / 600 €`)
  - Darunter Stichpunkte, was sich geändert hat. Bei gemischten Commits mit den Abschnitten `Fixed:`, `Changed:`, `New:`.
  - Bei sehr kleinen Commits reicht die Titelzeile.

## 3. Pull Request und gemeinsame Commit-Message

Am Ende wird ein Pull Request nach `main` erstellt. Er wird **per Squash gemergt**, alle Commits des Branches werden also zu einem einzigen Commit zusammengefasst. Gemergt wird durch den Repo-Inhaber, nicht durch die KI.

### PR-Titel

`vX.Y: Kurzbeschreibung`

- Die Version ist die nächste Minor-Version nach der letzten auf `main` (siehe `git log main`, z. B. nach `v0.12` folgt `v0.13`).

### PR-Beschreibung

Die Beschreibung enthält die gemeinsame Commit-Message für den Squash. Sie fasst **alle** Änderungen des Branches zusammen (nicht die einzelnen Commits auflisten, sondern den Endstand gegenüber `main` beschreiben; Zwischenstände, die später wieder geändert wurden, fallen weg).

Aufbau:

```markdown
## Worum geht es?
Zwei bis drei Sätze zum Ziel der Änderung.

## Fixed
- Stichpunkt pro behobenem Fehler

## Changed
- Stichpunkt pro geänderter Funktion oder geändertem Wert (bei Werten: neu (vorher alt))

## New
- Stichpunkt pro neuer Funktion

## Testen
- Testlink: https://raw.githack.com/JensF16/fun-engine_test/{branch}/index.html
- DEV-Modus: https://raw.githack.com/JensF16/fun-engine_test/{branch}/index.html?dev
- Was wie geprüft wurde und worauf beim Testen zu achten ist

## Hinweise zum Merge
- Bitte per **Squash** mergen. Die Squash-Message besteht aus den Abschnitten Fixed, Changed und New.
- Auswirkungen auf bestehende Spielstände, offene Punkte
```

Regeln für Fixed, Changed, New:

- Nur diese drei Abschnitte, in dieser Reihenfolge.
- Stichpunktartig, ein Punkt pro Änderung, kurz und aus Sicht der Spielenden formuliert.
- Leere Abschnitte weglassen (ein reiner `fix/` Branch hat nur `Fixed`).

## 4. Link zum Testen

Am Ende jeder Arbeit (nach dem Push) wird ein Link zur geänderten Version ausgegeben, im Chat und in der PR-Beschreibung:

```
https://raw.githack.com/JensF16/fun-engine_test/{branch}/index.html
```

- `{branch}` ist der vollständige Branchname inkl. Präfix, z. B. `https://raw.githack.com/JensF16/fun-engine_test/feat/suppenkueche_balance/index.html`.
- Zusätzlich den Link mit `?dev` angeben, wenn der DEV-Modus beim Testen hilft.
- raw.githack cached Branch-Links einige Minuten. Für einen garantiert aktuellen Stand zusätzlich den Link mit dem Commit-Hash angeben: `https://raw.githack.com/JensF16/fun-engine_test/{commit-sha}/index.html`.

## Ablauf in Kürze

1. Aufgabe klären, bei Unklarheiten nachfragen.
2. Branch `fix/`, `feat/` oder `chore/` von aktuellem `main` erstellen.
3. In kleinen Commits mit eigenem Changelog arbeiten.
4. Pushen, PR mit Titel `vX.Y: …` und zusammengefasster Message (Fixed, Changed, New) erstellen.
5. Testlink ausgeben.
