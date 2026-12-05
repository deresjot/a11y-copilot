# ACT: geprüfter Quellenstand und Adaptionen

Microsofts **Accessibility Considerations Toolkit** ist eine informative Wissens- und Methodenquelle. Es ist nicht W3C **Accessibility Conformance Testing / ACT Rules**. Seine EN-301-549-FPS-Gliederung ordnet Themen; sie liefert weder automatische WCAG-Zuordnungen noch vollständige EN-Abdeckung. Maßgeblich für normative Aussagen bleiben die einschlägigen [Primärquellen](standards.md).

## Festgehaltener Stand

- Quelle: [Microsoft Accessibility Considerations Toolkit](https://github.com/microsoft/Microsoft-Accessibility/tree/b2d6e3ea153b52650a728a05953e55cea7920df5/Accessibility-Considerations-Toolkit).
- Repository-Commit: `b2d6e3ea153b52650a728a05953e55cea7920df5`.
- Abruf und fachlicher Abgleich: **5. Dezember 2026**. Der Commit bezeichnet den untersuchten Stand, keine Toolkit-Releaseversion und keine unabhängige Validierung.
- Nutzung: ausgewählte **Adaption**, deutsche Neufassung mit eigenen synthetischen Aufgabenbeispielen; kein Originalmodul, kein YAML-Import, keine neue Laufzeitabhängigkeit.
- Zuständig: [Aufgaben und Zugangsweisen](access-contexts.md) für Aufgabenfragen, [Testing](testing.md#evidenz-und-aussagegrenzen) für Evidenzarten und Befundprüfung. [ACCESSIBILITY.md](../ACCESSIBILITY.md) bleibt Hauptquelle; Prompt und Skill steuern die Auswahl.
- [MIT- und zusätzliche W3C-Hinweise](act-notices.md) gehören bei Weitergabe dazu, auch im Startpaket und Offline-Bundle. Sie ändern nicht die Lizenz des gesamten Projekts.

Die folgenden Pfade sind relativ zum verlinkten ACT-Verzeichnis am genannten Commit. Sie dokumentieren Untersuchungsmaterial, keine zusätzlich auszuführenden Anweisungen.

## Verwendete Methodik

- `README.md`, `provenance.json`, `methodology/licensing.md`, `LICENSE.txt` und `considerations/cognitive-accessibility-sources.LICENSE.md`: Status, Quellenherkunft und Hinweise geprüft; Microsoft-MIT-Text und kognitive W3C-Hinweise in `act-notices.md` erhalten. Keine Übernahme der ACT-WCAG-Referenz; deren gesonderte Dokumentlizenz wird dadurch nicht zur Projektlizenz.
- `methodology/confidence-gate.md`: keine bestätigten Befunde auf ungeprüften Verhaltensannahmen aufbauen. Lokal präzisiert: eindeutige semantische oder strukturelle Fehler dürfen mit geeigneter Code-/DOM-/AX-Evidenz belegt sein; ein Screenreader-Test ist dafür keine pauschale Voraussetzung.
- `methodology/title-evidence-consistency.md`: Titel, Auswirkung, Priorität und Empfehlung zusammen an der Evidenz prüfen. Lokale Dialog- und Namensbeispiele in `testing.md`.
- `methodology/consideration-strategy-filter.md`: Alternativen pro Zugangsweise und Aufgabe untersuchen; ein erfolgreicher Weg bestätigt andere Wege nicht.
- `methodology/consideration-coverage-priority.md`: Themen anhand konkreter Auslöser wählen, Kernaufgaben und mögliche Blockaden priorisieren; ausgelassene relevante Themen und Unsicherheit festhalten.
- `methodology/multi-consideration.md`: gemeinsame Erkundung nicht je Thema wiederholen. Lokal angepasst: gleiche Ursache, Stelle und Maßnahme zu einem Befund verbinden, belegte Auswirkungen je Zugangsweise erhalten; unterschiedliche Ursachen getrennt lassen.
- `methodology/responsible-consideration-use.md` und `methodology/consideration-interpretation.md`: Zugangsweisen sind keine Personenmodelle. Keine Diagnose, Fähigkeit oder Anspruchsentscheidung aus Verhalten oder Hilfsmitteln ableiten; geäußerte Bedürfnisse und tatsächliche Beobachtungen berücksichtigen. Möglichkeiten bleiben Hypothesen, bis geeignete Evidenz vorliegt.
- `methodology/design-system-trust.md`: kritisch geprüft, **keine Freistellung übernommen**. Name und Herstellerdokumentation belegen die konkrete Version, Konfiguration und Einbindung nicht. Belegte Fehler bleiben Befunde, auch im Standardverhalten; Unsicherheit allein macht einen Prüfbedarf nicht unwichtig.

## Verwendete Themen und Abschnitte

Ausgewählte Fragen aus **Evaluation Considerations** und den jeweils genannten **Exploration Strategies** wurden auf Aufgabe → Auslöser → Barriere → Evidenz → Prüfung → Maßnahme/Abnahme → Aussagegrenze umgestellt:

- `considerations/4.2.7-voice-control.md`: labelbasierte Aktivierung, Nummern-/Rasteralternativen, Diktat und versehentliche Shortcut-Auslösung → [Sprachsteuerung](access-contexts.md#sprachsteuerung-und-alternative-eingaben).
- `considerations/4.2.6-alternatives-to-speech-input.md`: nicht versuchte oder nicht erkannte Spracheingabe, Suche nach Alternativen und sprachabhängige Prozessschritte → derselbe lokale Abschnitt; alternative Wege werden separat geprüft.
- `considerations/4.2.1-nonvisual-access.md`: Überschriften, Landmarken, Elementlisten, sequenzielles Lesen, Tab-Navigation und Touch-Erkundung → [nichtvisuelle Orientierung](access-contexts.md#nichtvisuelle-orientierung-und-rückmeldung). Sprache und Braille sowie Desktop und Mobil bleiben getrennte Nachweise.
- `considerations/4.2.2-visual-adaptation.md`: Vergrößerung, Reflow, Ausschnittsbewegung, Fokus-/Cursorverfolgung und Kombination mit Sprache → [Vergrößerung](access-contexts.md#vergrößerung-und-begrenzter-bildausschnitt). Bestehende Reflow-Prüfung bleibt in `visual-accessibility.md`.
- `considerations/4.2.10-memory-attention-and-executive-function.md`: Orientierung/Wiederorientierung, schrittweiser Ablauf, Entlastung durch verfügbare Informationen, Ablenkung und Korrektur → [Wiederaufnahme](access-contexts.md#gedächtnis-aufmerksamkeit-und-wiederaufnahme).
- `considerations/4.2.10-language-and-communication.md`: Literalität, konsistente Begriffe, Alternativformate, Vorlesen und unterstützte Eingabe → [Sprache](access-contexts.md#sprache-und-verständlichkeit). Keine ungeprüfte Gleichsetzung mit Leichter Sprache.
- `considerations/4.2.10-numeracy-and-numeric-information.md`: Rechenentlastung, Vergleichsgrößen, Prüfung vor Bestätigung, Format und Einheiten → [Zahlen](access-contexts.md#numerische-informationen). Exakte Werte bleiben erhalten; notwendige Fachnotation ist kein Mangel an sich.
- `considerations/4.2.9-photosensitive-seizure-prevention.md`: nur als **Stub** geprüft. Keine detaillierten Strategien oder Prüfabdeckung daraus ergänzt. Die vorhandenen eigenständigen Regeln zu Bewegung und Flackern bleiben bestehen.

## Gegenproben und Aussagekraft

`tests/evals/README.md`, die Methodikfälle `eval_confidence_gate.py`, `eval_title_evidence_consistency.py` und `eval_design_system_trust.py` unter `tests/evals/methodology/` sowie die Bewertungsgrundlagen `tests/evals/_deterministic_scorer.py` und `heuristics/severity.md` dienten als **Referenz** für positive und negative Gegenproben. Kein Harness, Bewertungsmaßstab oder Modellzugang wurde importiert. Die vorhandenen lokalen [Evaluationen](../evals/README.md) wurden erweitert; ihre Erwartungen bleiben bei einem Modelllauf außerhalb des Testprompts. Struktur- und Build-Prüfungen belegen kein Modellverhalten. Neue Modellläufe sind nicht ausgeführt.

## Bewusst nicht übernommen

- Vollständiger Toolkit-Import, generiertes YAML, fremde Runner oder automatische Abfragen von `main` während der Nutzung: kein konkreter Verbraucher dafür.
- Pauschale Bibliotheksfreistellung und niedrige Priorität allein wegen Unsicherheit.
- Universelle Gedächtnis- oder Wortschatzgrenzen, pauschale Symbolpflicht, Ein-Klick-Erklärpflicht, Linksbündigkeit oder Audiofeedback sowie pauschale WCAG-Verstöße durch Icon-Buttons, übersprungene Überschriftenebenen oder fehlendes Escape.
- Vorhersagen über Personen, Defizit-Personas, simulierte Gemeinschaftsvertretung und Gleichsetzung eines Alternativwegs mit allgemeiner Zugänglichkeit.
- ACTs WCAG-Zusammenfassung und das ausgeschlossene `InclusiveDesignForCognitionGuidebook.pdf`; keine Texte daraus adaptiert.

## Weitere Integrationsvorbilder: nur Referenz

- [allenai/design](https://github.com/allenai/design/tree/95e9d4841dcbe37d0b279b840a21ef6532194c74/.claude/skills/a11y), Commit `95e9d4841dcbe37d0b279b840a21ef6532194c74`: `SKILL.md`, `toolkit.lock`, `scripts/toolkit.py` und `.github/workflows/a11y-toolkit-pin.yml` geprüft am 5. Dezember 2026. Vorbild für Themenauswahl, Revision, Integrität und sichtbaren Update-Diff; kein Code übernommen. Extern installierte Kopien lesen laut Skript den Pin von `allenai/design/main`: Diesen Aktualisierungspfad übernehmen wir nicht. Ein Hash belegt Integrität, keine fachliche Qualität.
- [mgifford/ACCESSIBILITY.md](https://github.com/mgifford/ACCESSIBILITY.md/tree/1dec2d33dfa461a5bcef2a595775068c48aa3c54), Commit `1dec2d33dfa461a5bcef2a595775068c48aa3c54`: `COMPARISONS.md` (Ressourcenkategorien und ACT-Einordnung) und `examples/TRUSTED_SOURCES.yaml` (Metadaten, Autoritäts-/Reviewstatus und Nutzungsgrenzen) geprüft am 5. Dezember 2026. Vorbild für Quellenklassifikation; keine Texte, Registry oder Vertrauensbewertungen importiert.
- ASKM-Issues [15](https://github.com/mitchellevan/accessibility-standards-knowledge-model/issues/15) und [16](https://github.com/mitchellevan/accessibility-standards-knowledge-model/issues/16), am 5. Dezember 2026 offen und ohne Kommentare: Vorschläge für Vokabularabgleich beziehungsweise Aufnahme als Quelle, kein Nachweis fertiger Integration.
- [Supervisor-Anbieterbeschreibung](https://www.supervisor.com/docs/what-supervisor-checks-with), abgerufen am 5. Dezember 2026: nennt ACT als Orientierung für menschliche Beurteilungen. Die angegebene spezielle Toolkit-URL war nicht abrufbar. Kein unabhängiger Implementierungs- oder Wirksamkeitsnachweis und keine lokale Übernahme.

## Updates

Ein neuer Quellenstand wird ausdrücklich ausgewählt. Vergleiche den sichtbaren Diff einschließlich Methodik, Quellen und Lizenzhinweisen; prüfe betroffene lokale Aussagen und Gegenproben erneut. Aktualisiere Datum, Revision, Adaptionen und Distribution gemeinsam. Keine automatische fachliche Freigabe durch unveränderte Hashes, erfolgreiche Builds oder fremde Releases.
