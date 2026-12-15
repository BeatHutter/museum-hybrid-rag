# Evaluation

**English** · [Deutsch](#deutsche-fassung)

> A German version follows below. · Eine deutsche Fassung folgt weiter unten.

Every change to content preparation, search or prompts was measured against a fixed test set before it was adopted. This document describes the test set, the metrics and the results from the first version to the MVP (as of 16 November 2026). The test questions contain material from the archive and are therefore not published.

## Test set (ground truth)

99 test cases in four suites:

| Suite | Test cases | What is checked |
| --- | ---: | --- |
| Text search | 30 | 13 questions about names and addresses, 8 topical questions, 4 multi-part questions with partial knowledge, 5 questions without evidence in the archive |
| Intent detection | 40 | Knowledge question, photo search, both, question about the collection, greeting, off-topic; plus the search mode (name or topic) |
| Photo search | 14 | Buildings, places, an event, a subject, two searches by photographer, and 2 searches without matching photos |
| Dialogue | 15 | Follow-up questions in 5 conversations of three turns each |

For questions about names and addresses, a script determined the expected pages by scanning all PDFs for verbatim occurrences, including spelling variants. It works independently of the system's search, so that the system is not graded against its own logic. For topical questions, the key pages were selected by hand. Questions without evidence were checked to have no match in the archive. For photo searches, the expected inventory numbers were defined from the catalogue.

## Metrics

- **Recall (text search):** share of the expected pages that the search returns. Passages spanning several pages count for every expected page they cover.
- **Precision (text search):** share of the returned pages that are expected.
- **Questions without evidence:** the system must answer "no information" and must not invent an answer.
- **Partial knowledge:** for multi-part questions, the answer must state which part is not covered.
- **Recall@10 and precision@5 (photo search):** share of the expected pictures among the first ten results, and share of correct pictures among the first five.
- **Intent detection and dialogue:** share of questions or conversation turns that are routed correctly.

## Results: first version and MVP

| Metric | First version | MVP |
| --- | ---: | ---: |
| Text search: recall for names and addresses | 77.3 % | 98.7 % |
| Text search: precision for names and addresses | – | 93.5 % |
| Text search: recall for topics | 45.0 % | 79.4 % |
| Text search: questions without evidence answered with "no information" | 4 of 5 | 5 of 5 |
| Text search: gaps named correctly in multi-part questions | – | 4 of 4 |
| Photo search: correct pictures among the top 10 | 29.9 % | 100.0 % |
| Photo search: share of correct pictures among the top 5 | 33.3 % | 95.0 % |
| Photo search: searches without matches answered correctly | 0 of 2 | 2 of 2 |
| Intent detection | 33 of 40 | 40 of 40 |
| Follow-up questions in dialogue | 13 of 15 | 15 of 15 |

"First version" is the state of 28 and 29 October 2026, measured with the same test set as the MVP. The runs in this table use OpenAI gpt-4o-mini.

**Photo search re-measured and repaired (18 and 19 November 2026).** The photo figures were first measured on 29 October 2026 (94.2 % among the top 10, 95.0 % among the top 5, 2 of 2). The next day, the unified planner and the name correction were added, and the photo suite was not re-run. A re-measurement on 18 November gave 85.8 %, 86.7 % and 1 of 2. There were three causes: "Photos of <person>" was read as "taken by", so pictures showing the person were missing; the name correction turned an unknown full name into a similar local name; and a building query searched only for the exact compound word. The fixes of 19 November: without a clear signal such as "taken by", the search shows both groups; a name is corrected only if the whole name is similar; and fixed word rules decide whether a term is searched exactly (names, streets) or with related words (general terms such as mill or post). The table shows the values after these fixes. For one building query, the expected list was corrected from 22 to 9 pictures: the 13 removed pictures mention only a street name, a postcard, a bus or a person's job title and do not show the building. With the old list, the values would be 99.2 % and 95.0 %. With 12 photo queries, 100 % means that every query finds its expected pictures among the top ten, not that the search is flawless.

## Larger collection: 88 publications (15 December 2026)

In mid-December 2026 the collection grew from 24 to 88 publications. All texts were processed again, the reranker was replaced by a cross-encoder (Cohere Rerank 5 Pro), and every passage received an additional context for the search. The test set was revised at the same time: expected passages from the new publications were added, some expected passages were reassigned, and 4 questions without evidence were added. It now has 103 test cases.

| Metric | MVP, 24 publications | Today, 88 publications |
| --- | ---: | ---: |
| Text search: recall for names and addresses | 98.7 % | 93.5 % |
| Text search: precision for names and addresses | 93.5 % | 91.7 % |
| Text search: recall for topics | 79.4 % | 61.9 % |
| Text search: questions without evidence answered with "no information" | 5 of 5 | 9 of 9 |
| Text search: gaps named correctly in multi-part questions | 4 of 4 | 4 of 4 |
| Photo search: correct pictures among the top 10 | 100.0 % | 97.2 % |
| Photo search: share of correct pictures among the top 5 | 95.0 % | 96.7 % |
| Intent detection | 40 of 40 | 40 of 40 |
| Follow-up questions in dialogue | 15 of 15 | 15 of 15 |

**The columns are not directly comparable,** because the collection and the test set changed together. For topics, recall only counts pages defined in advance. In a larger collection, more passages fit a question, and those outside the list do not count. A second language model (Gemini 3.8 Flash) therefore judged every passage returned for the topical questions, without knowing the system variant: of 120 passages, 90 fit the question (75 %), 27 partly and 3 not at all. In a sample of 12 passages checked by hand, 11 judgements matched. The lower recall for names remains an open point.

**Photo search:** the lower value comes from one of twelve queries. The test searches there with a more general word than the chat and finds 6 of 9 expected pictures; the chat finds all 9. Behind it is a known weakness of the photo search: general words such as "Post" (post office) do not always find German compound words such as "Postgebäude" (post office building). Today, hand-maintained word rules cover the most common cases. A general approach, splitting compound words and then reranking, will be compared with the current search once enough real questions from the tests are available.

## Step by step: what moved the numbers (text search)

| Step | Recall names | Recall topics | No evidence |
| --- | ---: | ---: | ---: |
| First version | 77.3 % | 45.0 % | 4 of 5 |
| Text cleaning, paragraphs across pages | 86.6 % | 48.5 % | 4 of 5 |
| Context header per passage (contextual retrieval) | 86.6 % | 57.6 % | 4 of 5 |
| Exact name search with word boundaries and variants | 98.7 % | 60.4 % | 4 of 5 |
| LLM reranker | 98.7 % | 83.6 % | 4 of 5 |
| Relevance threshold | 98.7 % | 81.8 % | 5 of 5 |
| Answer prompt with named gaps (MVP) | 98.7 % | 79.4 % | 5 of 5 |

The last two steps traded a little recall for topics for reliability: weakly supported pages are dropped, and the system no longer speculates. For a museum, an honest "no information" is worth more than a few percentage points of recall.

A model comparison during development showed the same recall for the larger gpt-4o, but only 2 of 5 correct answers to questions without evidence, compared with 4 of 5 for gpt-4o-mini at the time. The project therefore stayed with the smaller model.

## Limitations

- **Small test set:** 103 cases cover the most important question types, but not the full range of real questions. The cases were compiled by the developer.
- **No broad user test yet:** the MVP has passed technical and functional testing. Tests with people from the society and the village are the next step.
- **Variability of language models:** answers can vary between runs. Critical behaviour such as the "no information" answer was checked over several runs.
- **Retrieval, not answer quality:** most metrics measure whether the right pages and pictures are found. The wording of the answers was checked by hand, not scored automatically.

## Next steps

- User tests with a broader group and analysis of the log: which questions remain open, where answers are rated poorly.
- Extend the test set with real questions from the tests.
- Error analysis based on the Langfuse traces and user feedback: read traces, name failure types, fix the most frequent ones first.

---

## Deutsche Fassung

# Evaluation

Jede Änderung an Aufbereitung, Suche oder Prompts wurde vor der Übernahme gegen ein festes Testset gemessen. Dieses Dokument beschreibt das Testset, die Messgrössen und die Ergebnisse vom ersten Wurf bis zum MVP (Stand 16.11.2026). Die Testfragen enthalten Inhalte aus dem Archiv und werden deshalb nicht veröffentlicht.

## Testset (Ground Truth)

99 Testfälle in vier Suiten:

| Suite | Testfälle | Was geprüft wird |
| --- | ---: | --- |
| Textsuche | 30 | 13 Fragen zu Namen und Adressen, 8 Sachfragen, 4 mehrteilige Fragen mit Teilwissen, 5 Fragen ohne Beleg im Archiv |
| Absichtserkennung | 40 | Wissensfrage, Fotosuche, beides, Frage zum Bestand, Begrüssung, themenfremd; dazu der Suchmodus (Name oder Thema) |
| Fotosuche | 14 | Gebäude, Orte, ein Ereignis, ein Motiv, zwei Suchen nach Fotografen und 2 Suchen ohne passende Fotos |
| Dialog | 15 | Folgefragen in 5 Gesprächen mit je drei Schritten |

Bei Fragen zu Namen und Adressen ermittelte ein Skript die erwarteten Seiten, indem es alle PDFs nach wörtlichen Vorkommen samt Schreibvarianten durchsuchte. Es arbeitet unabhängig von der Suche des Systems, damit das System nicht an seiner eigenen Logik gemessen wird. Bei Sachfragen wurden die Kernseiten von Hand ausgewählt. Bei Fragen ohne Beleg wurde geprüft, dass das Archiv tatsächlich nichts dazu enthält. Für die Fotosuchen wurden die erwarteten Inventarnummern aus dem Katalog festgelegt.

## Messgrössen

- **Trefferquote (Recall, Textsuche):** Anteil der erwarteten Seiten, die die Suche liefert. Abschnitte über mehrere Seiten zählen für jede erwartete Seite, die sie abdecken.
- **Präzision (Textsuche):** Anteil der gelieferten Seiten, die erwartet sind.
- **Fragen ohne Beleg:** Das System muss mit «keine Angaben» antworten und darf keine Antwort erfinden.
- **Teilwissen:** Bei mehrteiligen Fragen muss die Antwort sagen, welcher Teil nicht belegt ist.
- **Recall@10 und Precision@5 (Fotosuche):** Anteil der erwarteten Bilder unter den ersten zehn Treffern und Anteil richtiger Bilder unter den ersten fünf.
- **Absichtserkennung und Dialog:** Anteil der Fragen oder Gesprächsschritte, die richtig zugeordnet werden.

## Ergebnisse: erster Wurf und MVP

| Messgrösse | Erster Wurf | MVP |
| --- | ---: | ---: |
| Textsuche: Trefferquote bei Namen und Adressen | 77.3 % | 98.7 % |
| Textsuche: Präzision bei Namen und Adressen | – | 93.5 % |
| Textsuche: Trefferquote bei Sachthemen | 45.0 % | 79.4 % |
| Textsuche: Fragen ohne Beleg mit «keine Angaben» beantwortet | 4 von 5 | 5 von 5 |
| Textsuche: Lücken bei mehrteiligen Fragen korrekt benannt | – | 4 von 4 |
| Fotosuche: richtige Bilder unter den ersten 10 | 29.9 % | 100.0 % |
| Fotosuche: Anteil richtiger Bilder unter den ersten 5 | 33.3 % | 95.0 % |
| Fotosuche: Suchen ohne Treffer korrekt beantwortet | 0 von 2 | 2 von 2 |
| Absichtserkennung | 33 von 40 | 40 von 40 |
| Folgefragen im Dialog | 13 von 15 | 15 von 15 |

«Erster Wurf» ist der Stand vom 28. und 29.10.2026, gemessen mit demselben Testset wie das MVP. Die Läufe in dieser Tabelle nutzen gpt-4o-mini von OpenAI.

**Fotosuche nachgemessen und repariert (18. und 19.11.2026).** Die Fotowerte wurden zuerst am 29.10.2026 gemessen (94.2 % unter den ersten zehn, 95.0 % unter den ersten fünf, 2 von 2). Am Tag danach kamen der vereinigte Planer und die Namenskorrektur dazu, und die Foto-Suite lief nicht erneut. Eine Nachmessung am 18.11. ergab 85.8 %, 86.7 % und 1 von 2. Es gab drei Ursachen: «Fotos von <Person>» wurde als «fotografiert von» gelesen, sodass Bilder fehlten, auf denen die Person zu sehen ist; die Namenskorrektur machte aus einem unbekannten vollen Namen einen ähnlichen Namen aus dem Dorf; und eine Gebäudeanfrage suchte nur nach dem genauen zusammengesetzten Wort. Die Behebungen vom 19.11.: Ohne klares Signal wie «fotografiert von» zeigt die Suche beide Gruppen; ein Name wird nur korrigiert, wenn der ganze Name ähnlich ist; und feste Wortregeln entscheiden, ob ein Begriff exakt (Namen, Strassen) oder mit verwandten Wörtern gesucht wird (allgemeine Begriffe wie Mühle oder Post). Die Tabelle zeigt die Werte nach diesen Behebungen. Bei einer Gebäudeanfrage wurde die Soll-Liste von 22 auf 9 Bilder korrigiert: Die 13 entfernten Bilder erwähnen nur einen Strassennamen, eine Postkarte, ein Postauto oder eine Berufsbezeichnung und zeigen das Gebäude nicht. Mit der alten Liste lägen die Werte bei 99.2 % und 95.0 %. Bei 12 Fotoanfragen heisst 100 %, dass jede Anfrage ihre erwarteten Bilder unter den ersten zehn findet, nicht dass die Suche fehlerfrei ist.

## Grösserer Bestand: 88 Schriften (15.12.2026)

Mitte Dezember 2026 wuchs der Bestand von 24 auf 88 Schriften. Alle Texte wurden neu aufbereitet, ein Cross-Encoder (Cohere Rerank 5 Pro) löste den bisherigen Reranker ab, und jeder Abschnitt bekam für die Suche eine zusätzliche Einordnung. Gleichzeitig wurde das Testset überarbeitet: Soll-Stellen aus den neuen Schriften kamen dazu, einzelne Soll-Stellen wurden neu zugeordnet, und 4 Fragen ohne Beleg wurden ergänzt. Es umfasst jetzt 103 Testfälle.

| Messgrösse | MVP, 24 Schriften | Heute, 88 Schriften |
| --- | ---: | ---: |
| Textsuche: Trefferquote bei Namen und Adressen | 98.7 % | 93.5 % |
| Textsuche: Präzision bei Namen und Adressen | 93.5 % | 91.7 % |
| Textsuche: Trefferquote bei Sachthemen | 79.4 % | 61.9 % |
| Textsuche: Fragen ohne Beleg mit «keine Angaben» beantwortet | 5 von 5 | 9 von 9 |
| Textsuche: Lücken bei mehrteiligen Fragen korrekt benannt | 4 von 4 | 4 von 4 |
| Fotosuche: richtige Bilder unter den ersten 10 | 100.0 % | 97.2 % |
| Fotosuche: Anteil richtiger Bilder unter den ersten 5 | 95.0 % | 96.7 % |
| Absichtserkennung | 40 von 40 | 40 von 40 |
| Folgefragen im Dialog | 15 von 15 | 15 von 15 |

**Die Spalten sind nicht direkt vergleichbar,** weil sich Bestand und Testset gleichzeitig geändert haben. Bei Sachthemen zählt die Trefferquote nur vorher festgelegte Seiten. In einem grösseren Bestand passen mehr Stellen zu einer Frage, und jene ausserhalb der Liste zählen nicht mit. Deshalb beurteilte ein zweites Sprachmodell (Gemini 3.8 Flash) jede gelieferte Stelle zu den Sachfragen, ohne die Systemvariante zu kennen: Von 120 Stellen passen 90 zur Frage (75 %), 27 teilweise und 3 nicht. In einer von Hand geprüften Stichprobe von 12 Stellen stimmten 11 Urteile überein. Offen ist die tiefere Trefferquote bei Namen.

**Fotosuche:** Der tiefere Wert stammt von einer der zwölf Anfragen. Der Test sucht dort mit einem allgemeineren Wort als der Chat und findet 6 von 9 erwarteten Bildern; der Chat findet alle 9. Dahinter steht eine bekannte Schwäche der Fotosuche: Allgemeine Wörter wie «Post» finden zusammengesetzte Wörter wie «Postgebäude» nicht immer. Heute decken handgepflegte Wortregeln die häufigsten Fälle ab. Ein allgemeiner Weg, zusammengesetzte Wörter zerlegen und danach ein Reranker, wird mit der heutigen Suche verglichen, sobald genug echte Fragen aus den Tests vorliegen.

## Schritt für Schritt: was die Zahlen bewegt hat (Textsuche)

| Schritt | Trefferquote Namen | Trefferquote Themen | Ohne Beleg |
| --- | ---: | ---: | ---: |
| Erster Wurf | 77.3 % | 45.0 % | 4 von 5 |
| Textbereinigung, Absätze über Seiten hinweg | 86.6 % | 48.5 % | 4 von 5 |
| Kopfzeile pro Abschnitt (Contextual Retrieval) | 86.6 % | 57.6 % | 4 von 5 |
| Wortgenaue Namenssuche mit Wortgrenzen und Schreibweisen | 98.7 % | 60.4 % | 4 von 5 |
| LLM-Reranker | 98.7 % | 83.6 % | 4 von 5 |
| Relevanzschwelle | 98.7 % | 81.8 % | 5 von 5 |
| Antwort-Prompt mit benannten Lücken (MVP) | 98.7 % | 79.4 % | 5 von 5 |

Die letzten beiden Schritte tauschten etwas Trefferquote bei Sachthemen gegen Verlässlichkeit: Schwach belegte Seiten fallen weg, und das System spekuliert nicht mehr. Für ein Museum ist ein ehrliches «keine Angaben» mehr wert als ein paar Prozentpunkte Trefferquote.

Ein Modellvergleich während der Entwicklung zeigte für das grössere gpt-4o dieselbe Trefferquote, aber nur 2 von 5 richtigen Antworten auf Fragen ohne Beleg, gegenüber 4 von 5 bei gpt-4o-mini zu jenem Zeitpunkt. Das Projekt blieb deshalb beim kleineren Modell.

## Grenzen

- **Kleines Testset:** 103 Fälle decken die wichtigsten Fragetypen ab, aber nicht die ganze Breite echter Fragen. Zusammengestellt hat sie der Entwickler.
- **Noch kein breiter Nutzertest:** Das MVP hat das technische und funktionale Testing durchlaufen. Tests mit Personen aus Verein und Dorf sind der nächste Schritt.
- **Schwankungen von Sprachmodellen:** Antworten können von Lauf zu Lauf leicht abweichen. Kritisches Verhalten wie die Antwort «keine Angaben» wurde über mehrere Läufe geprüft.
- **Suche, nicht Antwortqualität:** Die meisten Messgrössen prüfen, ob die richtigen Seiten und Bilder gefunden werden. Die Formulierung der Antworten wurde von Hand geprüft, nicht automatisch bewertet.

## Nächste Schritte

- Nutzertests mit einem breiteren Kreis und Auswertung des Protokolls: welche Fragen offen bleiben, wo Antworten schlecht bewertet werden.
- Das Testset mit echten Fragen aus den Tests erweitern.
- Fehleranalyse anhand der Langfuse-Traces und der Rückmeldungen: Traces lesen, Fehlerarten benennen, die häufigsten zuerst beheben.
