# Changelog

Alle wesentlichen Änderungen an diesem Repository. Das Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), die Versionsnummern folgen [Semantic Versioning](https://semver.org/lang/de/). Bis der Code vollständig veröffentlicht ist, bleiben die Versionen unter 1.0.0.

## [Unreleased]

### Geändert

- Datenschutzerklärung (17.12.2026): Aufbewahrung bei OpenAI (bis zu 30 Tage zur Missbrauchskontrolle) ergänzt, Vertragspartner auf OpenAI Ireland Ltd. berichtigt.
- Datenschutzerklärung, Projektseite, README und Dokumentation (16.12.2026): Tracing mit Langfuse als Entscheid für die Testphase beschrieben, mit Hinweis auf den US CLOUD Act. «Keine Weitergabe» heisst jetzt «Kein Verkauf, keine Werbung».
- Tracing mit Langfuse (15.12.2026): Jeder Schritt einer Anfrage ist nachvollziehbar, Bewertungen hängen am Trace. Cloud in der EU statt wie geplant selbst betrieben, Löschung nach rund 25 Tagen. Datenschutzerklärung, README und Architektur nachgeführt.
- Rückmeldungen im Web-Chat (15.12.2026): Nach dem Daumen lassen sich freiwillig Gründe antippen und ein Kommentar schreiben. Bei bewerteten Antworten wird der Antworttext mitgespeichert und wie die Fragetexte nach 90 Tagen gelöscht. Datenschutzerklärung ergänzt.
- Bestand von 24 auf 88 Schriften erweitert (15.12.2026): 3'101 Textabschnitte und 9'729 Namen im Register, Texterkennung für Scans. Den bisherigen Reranker (gpt-4o-mini) löst Cohere Rerank 5 Pro über OpenRouter ab, und jeder Abschnitt bekam für die Suche eine zusätzliche Einordnung. Teilfragen werden einzeln gesucht. Das Testset wurde überarbeitet und umfasst 103 Testfälle; die neuen Messwerte stehen neben jenen des MVP, mit Erklärung, warum sie nicht direkt vergleichbar sind. Projektseite, Datenschutzerklärung (Cohere als weiterer Empfänger), README und Dokumentation nachgeführt.
- Antwortmodell (06.12.2026): Die Antworten formuliert jetzt Google Gemini 3.1 Flash-Lite über OpenRouter, mit gpt-4o-mini als Rückfall. Planung, Reranking und Embeddings bleiben bei OpenAI. Grundlage ist ein Vergleich von gpt-4o-mini, Gemini 3.1 Flash-Lite und Claude Haiku 5.5 auf dem Testset: Gemini war am schnellsten und am vollständigsten. Anfragen gehen nur an Anbieter, die keine Daten speichern. Datenschutzerklärung, Projektseite, README und Architektur nachgeführt.
- Projektseite DE und EN neu gestaltet im gemeinsamen Auftritt mit der Lab-Seite (01.12.2026): Schrift IBM Plex Sans vom eigenen Server, sieben Abschnitte statt zwölf, neuer Abschnitt mit Screenshots aus Web-Chat und Telegram, ausführlicher Ablauf einer Suche, Einordnung der Messwerte, neun Grundsätze zu Sicherheit und Governance (neu: Themengrenze und Red Teaming vor dem Public Go-live), Tech-Stack als Liste. Datenschutzerklärung zu den Screenshots ergänzt.
- Originalfotos aus der Museumsdatenbank (30.11.2026): 1'557 der 1'786 Fotoeinträge zeigen jetzt das Originalfoto (vorher 492), die übrigen einen Platzhalter mit Titel und Beschreibung. Die Fotosuche wurde danach erneut gemessen, die Werte sind unverändert (100 % unter den ersten 10, 95.0 % unter den ersten 5, 2 von 2 Suchen ohne Treffer korrekt). Projektseite DE und EN entsprechend nachgeführt, Stand 01.12.2026.
- Projektseite, Datenschutzerklärung, README und Dokumentation: KI-Hinweis im Chat und Löschung der Fragetexte nach 90 Tagen sind umgesetzt (vorher als geplant beschrieben).
- Fotosuche repariert (19.11.2026): 100 % richtige Bilder unter den ersten 10, 95.0 % unter den ersten 5, 2 von 2 Suchen ohne Treffer korrekt (vorher 85.8 %, 86.7 %, 1 von 2). Bei einer Gebäudeanfrage wurde die Soll-Liste von 22 auf 9 Bilder korrigiert, weil 13 Bilder das Gebäude nicht zeigen; mit der alten Liste lägen die Werte bei 99.2 % und 95.0 %. Details in `documentation/evaluation.md`.

### Korrigiert

- Umfang des Testsets wieder korrekt mit 99 Testfällen (30 Textsuche, 40 Absichtserkennung, 14 Fotosuche, 15 Dialogschritte). Die Änderung auf 98 in Version 0.4.0 war ein Zählfehler.
- Fotosuche mit dem aktuellen Code nachgemessen (18.11.2026): 85.8 % richtige Bilder unter den ersten 10, 86.7 % unter den ersten 5, 1 von 2 Suchen ohne Treffer korrekt. Die bisher veröffentlichten Werte (94.2 %, 95.0 %, 2 von 2) stammten vom 29.10.2026, vor dem vereinigten Planer. Ursachen und Behebung sind in `documentation/evaluation.md` beschrieben.

## [0.4.0] – 2026-11-18

### Hinzugefügt

- Dokumentation unter `documentation/`, jeweils Englisch und Deutsch in einer Datei: Architektur, elf wichtige Designentscheide, Evaluation (Testset, Messgrössen, Ergebnisse Schritt für Schritt, Grenzen) und eine Übersicht der rechtlichen Punkte bei KI-Projekten mit Archivmaterial.
- Projektseite: Links auf die Evaluation und die rechtliche Übersicht.

### Geändert

- Projektseite: Grundsatz 5 nennt die Regeln vor der Öffnung (Persönlichkeits- und Urheberrechte), Roadmap entsprechend nachgeführt; keine Zahl zum Rate Limiting mehr.
- README: Übersicht der Dokumente im Repository.

### Korrigiert

- Umfang des Testsets: 98 statt 99 Testfälle (30 Textsuche, 40 Absichtserkennung, 13 Fotosuche, 15 Dialogschritte), auf der Projektseite und im README.

## [0.3.0] – 2026-11-17

### Hinzugefügt

- README: Abschnitt «Governance» mit den Grundsätzen des Projekts und eine Übersicht, welche Dateien im Repository liegen und was als Nächstes folgt.
- README: Messgrösse «Lücken bei mehrteiligen Fragen korrekt benannt» und Angabe zum Testset (99 Testfälle in vier Suiten).

### Geändert

- Projektseite auf Deutsch und Englisch neu aufgebaut: Projektpräsentation mit Stand 16.11.2026, Ablauf einer Suche von A bis Z, Ergebnisse vom ersten Wurf bis zum MVP, acht Governance-Grundsätze, Erkenntnisse und Roadmap.
- README: Status auf «MVP im Testbetrieb» nachgeführt; Ausgangslage nennt die Museumsdatenbank MuseumPro statt einer Excel-Liste.
- Protokoll korrekt als pseudonym statt anonym beschrieben (README und Datenschutzerklärung).
- Projektseite: neue Kontakt-Adresse im Fuss und auf den Datenschutzseiten.

## [0.2.0] – 2026-11-14

### Hinzugefügt

- Ausformuliertes README auf Englisch und Deutsch: Zweck, Funktionsweise, Messergebnisse, Technik.
- Lizenz (MIT) für den Code.
- Dieser Changelog.
- Hinweise zum Melden von Sicherheitslücken (`SECURITY.md`).

### Geändert

- Projektseite: Kennzahlen zur Evaluation an die gemessenen Werte angeglichen (99 Testfälle in vier Suiten; «5/5 Gegenfragen ohne erfundene Antwort» statt einer nicht gemessenen Prozentangabe).

## [0.1.0] – 2026-11-13

### Hinzugefügt

- Erste Veröffentlichung mit Platzhalter-README.
- Projektseite auf Deutsch und Englisch im Ordner `docs/`.
