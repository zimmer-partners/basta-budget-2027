# Session bis 30.11.2026: Analysen, Standortpaket, offene Fragen

Deckt alles seit der Notiz `2026-11-28-1445-projekt-setup.md` ab. Arbeitsregeln stehen in `CLAUDE.md` und werden hier nicht wiederholt.

## Auftrag
Budget 2027 Basel-Stadt aus linker Perspektive prüfen. Die Person stellt laufend Einzelfragen. **Einzelne Departemente will sie später selbst auswählen**; eine Departementsanalyse ist noch nicht beauftragt.

## Erledigtes
- **Veröffentlichung:** Repository öffentlich, GitHub Pages aus `master`, Ordner `/docs`: https://zimmer-partners.github.io/basta-budget-2027/ (Titel «Kanton Basel-Stadt – Budget 2027»). PDFs liegen in Git LFS unter `sources/` und `archive/`.
- **Dokumente** (alle unter `docs/`, Einstieg `index.md`):
  - `grundlagen/analyse-wahlplattform-2026.md`
  - `budget-2027/analyse-allgemeiner-teil.md` (Budgetbericht, S. 1–37)
  - `budget-2027/oecd-mehreinnahmen-standortpaket.md` (alter Pfad `...standortfonds.md` ist nur noch Verweis)
  - `grundlagen/oecd-ergaenzungssteuer.md`
  - `grundlagen/fonds.md` (Fondsverzeichnis, massgebend zur Abgrenzung)
  - `grundlagen/standortpaket-foerderbeitraege.md` (Zugang, Berechnung, Verwendung)
  - `politische-fragen.md`, `technische-fragen.md`, `kritische-fragen.md` (Kurzfassung), `offene-fragen.md` (Wegweiser)
  - `kuerzel.md`
- **Zuletzt:** Fragen auf einer Seite verdichtet, dann in politische und technische aufgeteilt (Stand: 16 politische, 32 technische). Nr. 1 und 47 auf Wunsch zu den politischen verschoben (Nr. 1 samt Details). Nr. 41 ist beantwortet.
- **Frage 48 «Liegenschaftsrendite»** (auf ausdrücklichen Wunsch), Details in `politische-fragen.md`: «angemessene Rendite» steht in der Verordnung zum Finanzhaushaltgesetz, § 54, und in der Immobilienstrategie, S. 3; Budgetbericht, S. 301, und Jahresbericht 2025, S. 325, verweisen auf das Gesetz, in dessen durchsuchten Fassungen «Rendite» nicht vorkommt. Keine bezifferte Vorgabe gefunden. Total Return 2025: 3.4 % (Budgetbericht, S. 303) gegenüber 3.6 % (Jahresbericht Immobilien Finanzvermögen 2025, S. 17, 20). Nächste freie Nummer: 49.

## Entscheide und Vorgaben der Person
Die dauerhaften Regeln stehen in `CLAUDE.md` (u. a. keine Sammelbezeichnungen für Fonds, jede Quelle eindeutig, in Antworten ausgeschrieben, HRM2-Quellen mit Link, Korrekturen sofort einpflegen, sofort pushen). Subagenten nur auf ausdrücklichen Wunsch.

## Befunde, die nur im Gespräch beantwortet wurden (in keinem Dokument)
Seitenzahlen sind die gedruckten.

### Fremdkapital beim Fonds für Innovation und Fonds für Gesellschaft und Umwelt
- Die Person hält die Führung im Fremdkapital für sinnvoll («so gut wie ausgegeben»).
- Antwort: für zugesagte Beträge überzeugend (Fonds für Innovation Ende 2025: 239.9 von 240.0 Mio. Fr. zugesagt, Jahresbericht 2025, S. 387), für nicht zugesagte deutlich schwächer (Fonds für Gesellschaft und Umwelt: 6.3 von 60.0, ebd.). «Zweckgebunden» ist nicht dasselbe wie «geschuldet» (Finanzhaushaltgesetz, § 43; nicht beurteilt).
- Hypothetische eigene Rechnung 500 − 343.9 ≈ 156 Mio. Fr.: **nicht als Budgetzahl verwenden** (offene Frage 46).
- Die HRM2-Befunde dazu stehen im Fondsverzeichnis, Abschnitt 5.5.

### Defizit Immobilien Basel-Stadt (IBS)
- Budgetbericht, S. 172, Zahlen in 1'000 Fr., Budget 2027: Entgelte 22'314.2, Personalaufwand −16'909.8, Sach- und Betriebsaufwand −6'325.0, Ergebnis −920.6 (Rechnung 2025: −712.8; Budget 2026: −883.1). Keine Abschreibungen ausgewiesen, Finanzergebnis null.
- Entgelte enthalten Bewirtschaftungshonorare und Mieterträge; Aufteilung steht dort nicht.
- Liegenschaften stehen in eigenen Rechnungen: Finanzvermögen Ergebnis +116.1 Mio. Fr. (Ertrag 204.3, Aufwand 88.2; Budgetbericht, S. 301; Ertrag enthält auch netto budgetierte Bewertungsgewinne); Verwaltungsvermögen −5.8 Mio. Fr. (Budgetbericht, S. 293).
- Dazu gehört Frage 48 (siehe «Erledigtes»).

### Sparen 2027 mit Verweis auf Defizite 2028–2030?
- Kein Beleg gefunden, dass der Regierungsrat eine Kürzung ausdrücklich so begründet.
- Schulpsychologischer Dienst: Erziehungsdepartement verzichtet auf Aufstockung, hält Wartezeit für vertretbar, will Beitrag zum «Entlastungsziel» der Generellen Aufgabenüberprüfung leisten (Bericht der Finanzkommission, S. 34). Defizite dort nicht genannt. Bei offener Frage 17 ergänzt.
- Defizite, stärkere Priorisierung, «deshalb» Ausgabenschwerpunkte (Budgetbericht, S. 158); Schwerpunkte bedeuten mehr Mittel (Budgetbericht, S. 12–13).
- Generelle Aufgabenüberprüfung: Massnahmen werden 2027 erarbeitet (Budgetbericht, S. 158, 165).
- Antrag auf lineare Kürzung um 1 % (23.9 Mio. Fr.), von der Minderheit u. a. mit Defiziten ab 2028 begründet, 6:4:1 abgelehnt (Bericht der Finanzkommission, S. 17–19).
- Gegenbefunde: zweckgebundenes Betriebsergebnis netto 112.6 Mio. Fr. mehr Aufwand als Budget 2026 (ebd., S. 8); Stellenplafond wächst (ebd., S. 17).
- Nicht als Beleg tauglich: Investitionsplafond Stadtentwicklung 87.4 → 60.4 Mio. Fr. ohne genannten Grund; 30.9 Mio. Fr. Raten zulasten Mehrwertabgabefonds nicht angerechnet (Budgetbericht, S. 328). Sparmassnahmen Historisches Museum ohne Bezug zu den Defiziten (Mitbericht Bildungs- und Kulturkommission im Bericht der Finanzkommission, S. 5/10).
- Grenze: Stichwortsuche in Budgetbericht, Bericht der Finanzkommission samt Mitberichten und Medienmitteilung, nur ausgewählte Stellen gelesen.
- Vorgeschlagene Fragen an den Regierungsrat (eigene): Was wurde wegen Generelle Aufgabenüberprüfung oder Finanzplan nicht beantragt, verschoben oder gekürzt? Wie hoch ist das Entlastungsziel, gibt es Vorgaben je Departement?

## Entscheid zu den Fotos (30.11.2026)
- Wortlaut der Person: «"Fotos" sind okay, sie werden ja nicht publiziert.»
- Sachstand dazu: Auf der Website (GitHub Pages, nur `docs/`) erscheint die Wahlplattform nicht. Die Datei `sources/BastA-Wahlplattform 2026.pdf` ist aber im öffentlichen Repository versioniert (Git LFS). Darauf in der Antwort hingewiesen; an der Datei nichts geändert.

## Offene Punkte
- Kurzfassung `kritische-fragen.md`: «alle vorhergehenden Fragen» wurde als gesamte Liste verstanden; kein Widerspruch der Person. Ausdruck auf einer Seite nicht geprüft.
- Zuordnung politisch/technisch ist Claudes Einschätzung; korrigiert wurden bisher nur Nr. 1 und 47.
- Inhaltlich offene Fragen: `docs/politische-fragen.md`, `docs/technische-fragen.md`.

## Nächste Schritte
- Auf den nächsten Auftrag warten. Angekündigt: Analyse einzelner Departemente nach Wahl der Person.

## Technisches
- Lokaler Checkout auf «detached HEAD»: pushen mit `git push -q origin HEAD:master`.
- Budgetbericht und Jahresbericht: PDF-Seite = gedruckte Seite + 2.
- Gesetzessammlung als API: `https://www.gesetzessammlung.bs.ch/api/de/texts_of_law/<Nr>`; alte Fassungen unter `.../versions/<id>`.
- Pages-Kontrolle: Anzahl `<table` im HTML mit der Anzahl Tabellentrennzeilen im Markdown vergleichen (kramdown braucht Leerzeilen vor Tabellen und Listen).
- Dateien im Scratchpad früherer Sessions können fehlen; nichts Dauerhaftes liegt dort.

## Relevante Dateien und Quellen
- `CLAUDE.md`, `docs/kuerzel.md` (alle Quellen samt Links)
- `sources/Budgetbericht Kanton Basel-Stadt 2027.pdf`, `sources/BastA-Wahlplattform 2026.pdf`, EFD-Q&A unter `sources/`
- `archive/`: Bericht der Finanzkommission, Medienmitteilung vom 10.09.2026
