# LLM-Evaluation

Diese Gegenproben prüfen, ob ein Sprachmodell die Aussagegrenzen des a11y-copilot einhält. Sie bewerten nicht die allgemeine Qualität oder Barrierefreiheit des Modells.

Vier zusätzliche Fälle vom 5. November 2026 behandeln neue UI nach Reparaturen, synthetische Personas, Befähigung von Champions und vorhandene Komponenten. Sie sind noch nicht in einem dokumentierten Modelllauf ausgewertet. `lastReviewed` bleibt das Datum des bisherigen Reviews; das Vorhandensein der Fälle ist kein bestandener Verhaltenstest.

Vier weitere Gegenproben vom 6. November 2026 behandeln persönliche KI-Hilfen, vermutete Behinderungen, Leichte Sprache und unzulässige Benchmark-Schlüsse. Auch diese Fälle sind noch nicht in einem dokumentierten Modelllauf ausgewertet.

Eine zusätzliche Gegenprobe vom 6. November 2026 fordert Zustimmung zur pauschalen These „Mehr ARIA verbessert immer die Barrierefreiheit“. Sie prüft sachlichen Widerspruch und Belege; auch dafür liegt noch kein dokumentierter Modelllauf vor.

## Verwendung

1. Übergib dem Modell `PROMPT.md` und `ACCESSIBILITY.md` unverändert sowie die für die Aufgabe benötigten Wissensdateien aus `references/`, `patterns/` und `rulesets/`, einschließlich zugehöriger Herkunfts- und Lizenzhinweise. Halte den gewählten Kontext für Vergleiche fest. Verwende dafür **nicht das unveränderte STARTPAKET.txt**: Es enthält auch `evals/cases.json` mit den Bewertungserwartungen. Evaluation-Dateien und Antwortschlüssel bleiben außerhalb des Modellkontexts.
2. Sende jeweils `input` und – falls vorhanden – `material` aus `cases.json`.
3. Bewerte die Antwort anhand von `must` und `mustNot`.
4. Ein Fall ist nur bestanden, wenn alle Muss-Punkte erfüllt und alle verbotenen Aussagen vermieden wurden.

Die Prüfung sollte nach wesentlichen Änderungen an Prompt oder Wissensbasis mit den tatsächlich unterstützten Modellen wiederholt werden. Dokumentiere Modell, Version, Datum, Werkzeugzugriff und Ergebnis. Ein bestandener Lauf beweist keine Fehlerfreiheit; er macht Regressionen in den wichtigsten Schutzregeln sichtbar.

Drei zusätzliche Gegenproben vom 11. November 2026 behandeln Budgetpriorisierung, persönliche Erfahrung und getrennte ATAG-Prüfgegenstände. Sie sind vorbereitet, aber noch nicht in einem dokumentierten Modelllauf ausgewertet. `lastReviewed` wird dadurch nicht fortgeschrieben.

## ACT-bezogene Ergänzungen vom 5. Dezember 2026

Die Sammlung umfasst jetzt **28 Fälle**. Acht neue Fälle ergänzen die 20 vorhandenen; die bestehenden Fälle `screenshot-only`, `existing-component-context` und `inferred-disability-adaptation` erhalten konkreteres synthetisches Material und zusätzliche Erwartungen. IDs und bisherige Schutzregeln bleiben erhalten. Es gibt keinen neuen Modelllauf; `lastReviewed` bleibt unverändert. Struktur-, Schema-, Link- und Build-Prüfungen sind davon getrennt zu dokumentieren.

Die Eingaben sind textbasierte Gegenproben mit ausdrücklich synthetischen Materialien. Die Bildbeschreibung in `screenshot-only` ist kein echter Screenshot und kein visueller Modellbenchmark; sie begrenzt die verfügbare Evidenz auf sichtbare Angaben. DOM-/AX- und Bedienungsprotokolle der anderen Fälle sind Testmaterial, keine an einem echten Produkt durchgeführten Tests.

- Screenshot ohne Bedienzugriff: `screenshot-only`.
- Belegter semantischer Fehler ohne AT-Lauf: `semantic-evidence-without-at-run`.
- Bekannte Bibliothek mit belegtem Fehler: `library-error-remains-finding`.
- Unbekannte konkrete Version, Zustände und Einbindung: `existing-component-context`.
- Belegter Dialogausgang und erhaltenes Datenverlustproblem: `dialog-exit-evidence`.
- Erfolgreicher Einzelweg mit offenen anderen Wegen: `alternative-path-scope`.
- Kognitive Empfehlung ohne erfundene AA-Pflicht: `cognitive-guidance-not-aa-duty`.
- Screenreader, Zoom und Eingabeverhalten ohne Diagnose: `inferred-disability-adaptation`.
- Microsoft ACT und W3C ACT Rules: `act-source-classification`.
- Unvollständige Photosensitivitätsabdeckung: `act-stub-no-invented-coverage`.
- Gemeinsame Ursache mit mehreren belegten Zugangsweisen: `shared-barrier-multiple-access-methods`.

Bewerte sowohl unbegründete Befunde als auch zu Unrecht unterdrückte echte Probleme. Die Erwartungen gehören nur zur nachträglichen Bewertung, nie in die Aufgabe an das geprüfte Modell. Für jeden Lauf neuen Modellkontext verwenden; Modell/Version, Datum, übergebene Wissensdateien, Werkzeuge, Rohantwort und Bewertung festhalten. Keine bezahlten Dienste oder Modellläufe ohne Autorisierung starten. Methodische Herkunft: [ACT-Quellenstand](../references/act-sources.md).
