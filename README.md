# a11y-copilot

`a11y-copilot` hilft dir, digitale Angebote zugänglicher zu planen, zu gestalten und zu prüfen. Du findest hier Fachwissen, Quellen und Fragen für konkrete Aufgaben: etwa ein Formular verbessern, einen Antrag nach einer Pause fortsetzen oder Preise verständlich erklären. Du kannst selbst nachlesen oder das Wissen einer KI zusammen mit deiner Aufgabe und dem betroffenen Material mitgeben.

Die KI kann damit Texte, Gestaltung, Code und Nutzungsschritte analysieren, Anforderungen und Lösungen vorschlagen und – mit dem nötigen Zugriff – Änderungen umsetzen und verfügbare Tests ausführen. Das Ergebnis muss anschließend im echten Produkt geprüft werden. Der Copilot garantiert weder Barrierefreiheit noch Konformität, ersetzt keinen vollständigen Audit oder Tests mit Menschen und leistet keine Rechtsberatung.

Ich pflege das Toolkit, weil eine überzeugend klingende Antwort noch lange keine fachlich richtige Antwort ist. Gerade bei Accessibility werden Best Practices regelmäßig zu angeblichen WCAG-Pflichten erklärt, Toolergebnisse mit Audits verwechselt und ARIA-Reparaturen vorgeschlagen, obwohl das zugrunde liegende HTML falsch ist. Der Copilot soll solche Abkürzungen schwieriger machen.

[Sebastian Jansen](https://www.sebastianjansen.com/)

## So benutzt du a11y-copilot

Für eine einzelne Aufgabe kopierst du das **Startpaket** als gemeinsame Textdatei [STARTPAKET.txt](STARTPAKET.txt) in einen neuen KI-Chat. Alternativ kannst du die Paketdatei als Kontext anhängen. Stelle danach deine konkrete Frage und gib den betroffenen Code, den Nutzungspfad und bekannte Rahmenbedingungen mit. Bitte bei normativen Aussagen um die genaue Quelle und teste die vorgeschlagene Lösung anschließend im echten Produkt.

Das Startpaket enthält die Anweisung, die fachliche Grundlage und alle Vertiefungen gemeinsam als Text. Es verbindet deine KI nicht mit dieser Website. Externe Quellen und dein eigenes Projekt sind nicht enthalten.

**So übergibst du das Wissen:** Kopiere das Startpaket und füge es in deinen KI-Chat ein. Ist der Text für deinen Chat zu lang? Lade [STARTPAKET.txt](STARTPAKET.txt) herunter und hänge diese Datei im Chat an, sofern dein KI-Werkzeug Dateianhänge unterstützt. Eine heruntergeladene Datei allein ist noch nicht bei der KI angekommen. Akzeptiert dein Werkzeug weder das ganze Paket noch einen Dateianhang, füge die [Arbeitsgrundlage](ACCESSIBILITY.md) und die für deine Aufgabe benötigten Vertiefungen aus der Wissensbasis einzeln ein. Diese Teilübergabe enthält nur die von dir ausgewählten Inhalte.

Eine vollständige Anleitung mit kopierbaren Prompt-Beispielen steht in [TUTORIAL.md](TUTORIAL.md).

In Codex, Claude Code oder vergleichbaren agentenfähigen Werkzeugen kann [SKILL.md](SKILL.md) als Einstieg verwendet werden. Der Skill lädt die fachliche Hauptquelle und zieht abhängig von der Aufgabe die passende Vertiefung hinzu. Eine Rollenwahl gibt es absichtlich nicht. Ein Formularproblem kann gleichzeitig Semantik, Content, Fokus, visuelle Gestaltung und Fehlermanagement betreffen.

## Teil des gemeinsamen Webauftritts

Die öffentliche Copilot-Unterseite ist Teil des Webauftritts von [sebastianjansen.com](https://www.sebastianjansen.com/), keine unabhängige Designinsel. Die Hauptseite mit ihrem a11y-copilot-Teaser ist die verbindliche Referenz für Absender, Sprache, visuelle Grundelemente, Navigation, Footer, responsive Verhalten und Release-Kommunikation. Teaser und Unterseite müssen denselben Zweck, dieselben Einstiege und denselben fachlichen Stand vermitteln. Änderungen an Oberfläche oder Markdown-Kern werden deshalb immer an beiden Berührungspunkten auf der professionellen Hauptdomain geprüft.

## Was im Repository liegt

Die Entscheidungshilfe [KI und Selbstbestimmung](references/ai-and-self-determination.md) behandelt persönliche Hilfen, KI im Team, zugängliche KI-Produkte und die Grenzen von Benchmark-Aussagen.

[ACCESSIBILITY.md](ACCESSIBILITY.md) ist die fachliche Hauptquelle und enthält unter „Arbeitsweise und Antwort“ die gemeinsamen Regeln für Belege, konkrete Kurzantworten und den Abschluss einer Aufgabe. [PROMPT.md](PROMPT.md) ist die direkt verwendbare Startanweisung für einen KI-Chat; [SKILL.md](SKILL.md) steuert die auftragsbezogene Anwendung im Agent-Werkzeug. [references/](references/) enthält Vertiefungen und führt zu WCAG, WCAG-EM, HTML, WAI-ARIA, APG und weiteren Primär- beziehungsweise Methodenquellen. [patterns/](patterns/) behandelt konkrete Komponenten, wenn eine allgemeine Regel nicht ausreicht. [`rulesets/`](rulesets/) trennt fachliche Standardprofile von versionierten Werkzeugadaptern. [`evals/`](evals/) enthält Gegenproben für die wichtigsten Aussagegrenzen der KI. Die öffentliche Einstiegsseite liegt in [index.html](index.html). Eine technische und redaktionelle Zusammenfassung für die Weitergabe an andere Systeme steht in [HANDOFF.md](HANDOFF.md).

Diese Aufteilung ist bewusst klein. Das Fachwissen soll nicht noch einmal im Skill, im README oder in Rollenpaketen gepflegt werden. Wenn eine Aussage geändert wird, gehört die Änderung in die Hauptquelle oder in genau eine zuständige Vertiefung.

Die Arbeitshilfe [Aufgaben und Zugangsweisen](references/access-contexts.md) hilft dir, die Situation der Menschen mitzudenken: Lässt sich ein Formular per Sprachsteuerung ausfüllen? Bleibt eine Fehlermeldung bei starker Vergrößerung auffindbar? Kann jemand nach einer Pause weiterarbeiten? Daraus lassen sich Anforderungen, mögliche Verbesserungen und passende Prüfungen ableiten.

Ausgewählte Anregungen stammen aus Microsofts Accessibility Considerations Toolkit. Ich habe sie fachlich geprüft, angepasst und mit eigenen Beispielen ergänzt. Sie helfen, mögliche Barrieren zu untersuchen; sie sind keine zusätzlichen verbindlichen Anforderungen. [Quellen und Grenzen](references/act-sources.md) sowie [Lizenz- und Herkunftshinweise](references/act-notices.md) machen die Auswahl nachvollziehbar.

## Lokal starten und bauen

Das Projekt hat keine Laufzeit- oder Paketabhängigkeiten. `npm start` stellt es lokal unter `http://127.0.0.1:4180` bereit. `npm run build` erzeugt aus denselben lokalen Dateien den statisch deploybaren Ordner `dist/`. Die Ruleset-Konfiguration beschreibt Adapter, installiert aber bewusst keine Prüfengine; das konsumierende Projekt protokolliert seine tatsächliche Engine-Version und die ausgeführten Regel-IDs.

Dieser Ordner ist die kanonische Quelle für die fachlichen Markdown-Dateien, Referenzen und Patterns. `npm run sync:portfolio` überträgt genau diese Inhalte und den daraus generierten Markdown-Bundle in die Portfolio-Integration. Liegt diese nicht direkt daneben, wird ihr `source`-Ordner über `A11Y_COPILOT_PORTFOLIO_SOURCE` angegeben. `npm run sync:app` übernimmt umgekehrt die dort zentral geprüfte UI-Integration einschließlich gemeinsamer Styles und lokaler Dokumentseiten. `npm run sync` führt beide Richtungen in definierter Reihenfolge aus. Die eigenständige Anwendung bleibt auch ohne diesen optionalen Entwicklungsabgleich vollständig lauffähig.

## Fachliche Grundlage

Der universelle Kern basiert auf [WCAG 2.2](https://www.w3.org/TR/WCAG22/), dem [HTML Standard](https://html.spec.whatwg.org/), [WAI-ARIA](https://www.w3.org/TR/wai-aria-1.2/), [ARIA in HTML](https://www.w3.org/TR/html-aria/) und den Ressourcen des W3C/WAI. Die [WCAG-2.2-Quickref](https://www.w3.org/WAI/WCAG22/quickref/) dient als filterbarer Arbeitszugang; normativ maßgeblich bleibt der dort verlinkte WCAG-Text. [WCAG-EM 2.0](https://www.w3.org/TR/wcag-em-2/) liefert den informativen methodischen Rahmen für umfassende Evaluationen. Der [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) und [Inclusive Components](https://inclusive-components.design/) dienen als informative Pattern- und Designreferenzen. Für automatisierte Regressionstests werden die offiziellen Dokumentationen von [Playwright](https://playwright.dev/docs/accessibility-testing) und [axe-core](https://github.com/dequelabs/axe-core) herangezogen.

WCAG 2.2 ist die Zielbasis für Webinhalte. Für Non-Web-Dokumente, Software und andere ICT bestimmt das Toolkit zuerst den Artefakttyp und den anwendbaren Norm-, Plattform-, Vertrags- und Rechtsrahmen. [WCAG2ICT](https://www.w3.org/TR/wcag2ict-22/) ist dafür eine informative Auslegungshilfe, kein eigener Konformitätsstandard. Bei EN 301 549 werden veröffentlichte Normfassung, Harmonisierung im EU-Amtsblatt und konkrete rechtliche oder vertragliche Verbindlichkeit getrennt ausgewiesen.

Welche Aussage normativ ist, entscheidet die jeweilige Primärquelle, nicht dieses Repository und nicht die LLM. Standards wie EN 301 549 und rechtliche Vorgaben wie BITV oder BFSG werden getrennt eingeordnet. Das Toolkit leistet keine Rechtsberatung.

## Was das Ergebnis bedeutet

Der Copilot kann Ausschlussrisiken analysieren und daraus Entscheidungen, Anforderungen, Gestaltungshinweise, Inhaltsregeln, Implementierungen, Testpläne, Befunde und Maßnahmen für den Betrieb ableiten. Belastbare Aussagen müssen benennen, was tatsächlich untersucht und getestet wurde. Ein automatisierter Lauf deckt nur einen Teil möglicher Barrieren ab; eine einzelne Kombination aus Browser und assistiver Technologie steht nicht für alle Plattformen; eine Stichprobe belegt keine ungeprüften Bereiche.

Das Projekt wird von [Sebastian Jansen](https://sebastianjansen.com/) gepflegt. Der German-UPA-Vortrag [„Normale Nutzer gibt’s nicht! Ein Plädoyer für Barrierefreiheit“](https://germanupa.de/sites/default/files/2021-11/15-11-12vortragblinddatewudmucfinal_0.pdf) war ein inhaltlicher Impuls. Texte, Bilder und Folien daraus wurden nicht übernommen.

## Lizenz

Dieses Repository ist derzeit öffentlich, aber es ist noch keine Lizenz festgelegt. Ohne eine Lizenz gelten die gesetzlichen Standardrechte; die öffentliche Sichtbarkeit räumt keine freie Weiterverwendung ein. Eine passende Open-Source-/Open-Content-Lizenz muss bewusst gewählt und als `LICENSE` ergänzt werden.

Die Startseite verwendet lokale Dateien der Schriftfamilie Neue Machina aus sebastianjansen.com. Die Nutzungs- und Distributionsrechte für diese Fontdateien müssen ausdrücklich geprüft werden; eine spätere Projektlizenz schließt sie nicht automatisch ein. Bis zur Klärung sollte auch die öffentliche Repository-Sichtbarkeit bewusst bewertet werden.

Für die ausgewählten ACT-Adaptionen gelten zusätzlich die [MIT- und W3C-Hinweise](references/act-notices.md). Sie ändern nicht die Lizenzlage des übrigen Projekts.

Die Wortmarke verwendet lokal **Kiwi Soda** von jeti unter [CC BY 4.0](font/KiwiSoda-LICENSE.txt). Die erforderliche Namensnennung und die Herkunft der Fontdatei sind im Repository dokumentiert.

## KI-Prüflauf Barrierefreiheit

Der [Prüfauftrag mit Testübersicht](references/ai-test-run.md) verbindet die Wissensbasis mit vorhandenen automatisierten Tests, fachlicher Befundbewertung und Retests. Der Copilot selbst ist keine Prüfengine. Tests führt der eingesetzte KI-Assistent nur mit dem nötigen Projekt- und Werkzeugzugriff aus; manuelle Prüfungen und Tests mit Menschen bleiben erforderlich.

## Vom Projektproblem zur überprüfbaren Lösung

Die [Projektarbeit](references/project-work.md) verbindet Nutzungsszenarien, Konzeption, Gestaltung, technische Umsetzung und Projektsteuerung. Sie hilft, Anforderungen in bearbeitbare Aufgaben mit Abnahmekriterien zu übersetzen, Nutzerwirkung und Aufwand getrennt zu priorisieren und Ergebnisse wieder in die Wissenspflege einfließen zu lassen. Persönliche Erfahrung, heuristische Bewertung, beobachtete Nutzung und normative Nachweise bleiben unterscheidbar. Das sind auftragsbezogene Arbeitshilfen, keine zusätzlichen Pflichtformulare.
