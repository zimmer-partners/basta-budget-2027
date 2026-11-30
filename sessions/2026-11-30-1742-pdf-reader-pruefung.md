# Session 30.11.2026: Prüfung der Library `pdf-reader`

Folgt auf `2026-11-30-1627-wohnen-bodenerwerb.md`. Für die inhaltliche Arbeit am Budget (Befunde, offene Punkte, nächste freie Fragennummer **53**) gilt weiterhin jene Notiz mit ihren Vorgängern. Arbeitsregeln stehen in `CLAUDE.md`.

## Auftrag
Die Library der Person, die dieses Projekt führt, https://github.com/zimmer-partners/pdf-reader, prüfen:
1. Lässt sie sich hier einbauen?
2. Erkennt sie die gedruckten Seitenzahlen in den PDFs des Budgetberichts korrekt, oder braucht es ein neues Plugin?

## Stand
- Prüfung abgeschlossen, Bericht im Gespräch gegeben. **Am Projekt nichts eingebaut oder geändert.**
- Skill `superpowers:brainstorming` läuft sinngemäss in der Klärungsphase: noch kein Entwurf, keine Spec, nichts freigegeben.
- **Offene Frage an die Person:** Was ist das Hauptziel: (a) Zahlen und Tabellen zuverlässig auslesen oder (b) die Dokumente mit richtigen Seitenangaben durchsuchen und lesen? Danach Entwurf vorlegen.

## Vorgeschlagene Wege
1. **In `pdf-reader` erweitern (empfohlen):** Seitenerkennung als austauschbarer Baustein, Seite an Blöcken und Hinweisen speichern, Tabellenfehler beheben. Für (a) nötig.
2. **Zusatz nur in diesem Projekt:** öffentliche Stufen selbst ausführen, ohne `VectorFigureStage`, Seite über `FlowItem::$pageIndex` behalten. Such- und Lesehilfe, keine Zahlenquelle. Genügt vorerst für (b).
3. **Nur Seitenzuordnung** «PDF-Seite → gedruckte Seite», weiter mit `pdftotext`.

Bis auf Weiteres gilt für Zahlen `pdftotext -layout` und Sichtprüfung.

## Befunde
Geprüft: Commit `4d17b8c` (Version 1.0.0), PHP 8.5.12 (verlangt `^8.4`), Poppler 26.10.0. MIT-Lizenz, zur Laufzeit nur PHP, `mbstring` und Poppler. Seitenangaben unten: «S.» = gedruckte Seite des Budgetberichts, sonst «PDF-Seite».

### Einbau
- Standardlimit `maxPages` 100: Budgetbericht (368 PDF-Seiten) wird abgelehnt. Lauf mit angehobenen Limits: 22 s.
- `pdfimages` überschritt das fest eingebaute Limit (`PDFIMAGES_MAX_OUTPUT_BYTES`, 1 MB): keine Bildhinweise.
- Vektorsuche scheiterte auf PDF-Seiten 1 und 368 (mehr als 8 MB).
- Fliesstext und Überschriften auf den geprüften Stellen gut lesbar.

### Zahlen
Eigene Zählung: Zahlen mit Dezimalpunkt oder Tausendertrennzeichen, Vergleich der Häufigkeiten mit `pdftotext` (ohne `-layout`). Ganze Zahlen ohne Trennzeichen sind nicht erfasst; das Mass sagt nichts über die richtige Zuordnung.

| Lauf | Fehlend von 18 534 | Tabellenblöcke |
|---|---|---|
| Standardprofil | 9624 | 256 |
| ohne `VectorFigureStage` | 52 | 508 |
| zusätzlich ohne `TableDetector` | 52 | 0 |

- Dass die Verluste fast ganz an `VectorFigureStage` liegen, ist durch Weglassen belegt. **Vermutung, ungeprüft:** schattierte oder umrahmte Tabellen gelten als Grafik. Die 52 Reste nur angelesen.
- S. 303, Tabelle «Kennzahlen»: **Im Standardlauf ersetzt durch «Grafik im PDF, Seite 305»** (die Fussnoten bleiben). **Ohne `VectorFigureStage`** steht nur die Spalte 2023 bei den Zeilenbeschriftungen, die übrigen Werte liegen ausserhalb der Tabelle. Im Gespräch hatte ich das zweite fälschlich dem Standardlauf zugeschrieben.
- Zusätzlich ohne `ColumnBandSplitter` (geänderte Wegwerfkopie): Zeilenfolge auf den geprüften Seiten eher erhalten, auf S. 303 trotzdem keine Tabelle. Die Staatsbeitragstabelle auf S. 354 zerfällt in diesem Lauf teils in Absätze.
- Tabelle der Erfolgsrechnung S. 15, gleicher Lauf: Wertezeilen korrekt, zweite Kopfzeile verschoben.

### Seitenzahlen
- Library erkennt keine gedruckten Seitenzahlen: kein Feld in `Document`/`TextBlock`.
- `RunningHeaderRemover` lässt beim Budgetbericht Kolumnentitel stehen: auf 218 PDF-Seiten stand die Zeile noch wörtlich in Textblöcken (eigene Zählung, Standardlauf, inkl. Inhaltsverzeichnis).
- Grafikhinweise nennen die **PDF-Seite** (Gefahr falscher Zitate).
- Eine `StructureStage` allein genügt nicht (kein Platz für die Seite im Ergebnis). `FlowItem` kennt `pageIndex`; Absätze oder Tabellen über Seitenumbrüche sind noch zu klären. Laut `CLAUDE.md` der Library: geändertes Rohdatenschema = neue Hauptversion.
- Testskript (häufigster Abstand PDF-Seite − Zahl am Rand, oberste/unterste 12 % der Seite, erstes oder letztes Wort):
  - Budgetbericht: 360 von 368 passen zum Abstand 2, ohne Vorgabe. Ohne Kandidat: PDF-Seiten 1–3, 8–10, 367, 368; 8–10 visuell geprüft, ohne Zahl. Die Zahl steht oben im Kolumnentitel.
  - Bericht der Finanzkommission: PDF-Seiten 1–72 «Seite n/72»; Mitbericht der Bildungs- und Kulturkommission mit **neuer Zählung** «Seite n/10» (PDF-Seiten 75 und 82 geprüft: 3/10, 10/10).
  - BastA-Wahlplattform (Entwurf): Skript wählt falschen Abstand 10 statt 0. Ab S. 10 Ziffern gesperrt («1 0»); weitere Ursachen ungeklärt.
  - Q&A des Eidgenössischen Finanzdepartements: «n/5» auf allen 5 Seiten; Skript erkannte das Format nicht.
- Anforderungen an einen Erkenner: Position berücksichtigen, gesperrte Ziffern, «n/N», neu beginnende Zählungen; fehlende Zahlen nicht erfinden.

## Technisches
- Klon und Testskripte lagen im Scratchpad der Session und sind **nicht** gesichert. Neu: Repo klonen; Laufzeit ohne `composer install` mit eigenem PSR-4-Autoloader (`PdfReader\` → `src/`).
- Angehobene Limits: `ReaderSettings(maxPages: 500, conversionBudgetSeconds: 600, vectorBudgetSeconds: 600)`, `PopplerPdfTextExtractor(timeoutSeconds: 300, maxTextBytes: 50_000_000, maxLayoutBytes: 100_000_000, layoutTimeoutSeconds: 300)`, `php -d memory_limit=4G`. Erforderlich nachgewiesen ist nur `maxPages`.
- Läufe ohne einzelne Stufen: `PdfTextExtractor::extractLayout()`, `StructureDraft::fromLayout()`, Stufen aus `Profile::standard()->withoutStage(...)` selbst anwenden. Für den Standardlauf zusätzlich `extractVectorRegions()` mit `withVectorRegions()`.
- `CLAUDE.md` der Library: `git flow`, TDD, Corpus-Vergleich bei Änderungen an Heuristiken, vor Push fragen. Gilt bei Arbeit in jenem Repo.

## Relevante Dateien
`sources/`, `archive/` (geprüfte PDFs), `docs/kuerzel.md`. Diese Session hat nur diese Notiz hinzugefügt.
