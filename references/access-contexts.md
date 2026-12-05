# Aufgaben und Zugangsweisen untersuchen

Diese informative Arbeitshilfe ergänzt [ACCESSIBILITY.md](../ACCESSIBILITY.md), ohne neue Normpflichten zu setzen. Sie adaptiert ausgewählte Gedanken aus Microsofts Accessibility Considerations Toolkit; [Quellenstand und Abweichungen](act-sources.md) sowie [Lizenz- und Herkunftshinweise](act-notices.md) gehören dazu. Sie ist kein Originalmodul des Toolkits.

## Themen nach Aufgabe auswählen

Beginne mit dem Ziel, dem konkreten Ablauf und dem verfügbaren Material. Wähle nur die Abschnitte, deren Auslöser vorkommen. Eine einfache Beschriftungsfrage braucht keine vollständige kognitive Evaluation. Bei einem mehrstufigen Antrag können Eingabe, nichtvisuelle Rückmeldung, Unterbrechung und Zahlenverständnis zusammen relevant sein. Halte bei begrenztem Review relevante ausgelassene Themen samt Grund fest; priorisiere mögliche Blockaden zentraler Aufgaben vor weniger folgenreichen Details.

Die folgenden Zugangsweisen sind Prüfbedingungen, keine Personas. Eine Person kann sie kombinieren oder wechseln. Screenreader, Zoom, langsame Eingabe oder fehlerhafte Spracherkennung belegen weder Diagnose noch allgemeine Fähigkeiten. Nutze geäußerte Präferenzen und beobachtete Produktbedingungen, keine vermuteten Defizite. Die Fragen liefern zunächst Hypothesen; [Evidenz und Aussagegrenzen](testing.md#evidenz-und-aussagegrenzen) entscheiden, was bereits als Befund gelten kann.

- [Sprachsteuerung und alternative Eingaben](#sprachsteuerung-und-alternative-eingaben)
- [Nichtvisuelle Orientierung und Rückmeldung](#nichtvisuelle-orientierung-und-rückmeldung)
- [Vergrößerung und begrenzter Bildausschnitt](#vergrößerung-und-begrenzter-bildausschnitt)
- [Gedächtnis, Aufmerksamkeit und Wiederaufnahme](#gedächtnis-aufmerksamkeit-und-wiederaufnahme)
- [Sprache und Verständlichkeit](#sprache-und-verständlichkeit)
- [Numerische Informationen](#numerische-informationen)
- [Wechselwirkungen und gemeinsame Befunde](#wechselwirkungen-und-gemeinsame-befunde)

## Sprachsteuerung und alternative Eingaben

**Untersuchungsfrage:** Lassen sich Terminwahl, Korrektur und Bestätigung über die vorgesehenen Sprachbefehle erledigen, und bleibt ein Prozess ohne gesprochene Eingabe vollständig nutzbar?

**Aufgabe und Auslöser:** Einen Termin buchen, Daten korrigieren oder eine Liste sortieren, wenn die Bedienung über Sprachbefehle, Diktat oder eine alternative Eingabe erfolgt. Relevant sind sichtbare Beschriftungen, dynamische Namen, reine Ziehaktionen, automatische Feldwechsel und Zeichen-Shortcuts. Prüfe getrennt auch einen Ablauf, der selbst gesprochene Eingaben verlangt.

**Mögliche Barriere:** Ein sichtbares „Termin buchen“ hat einen abweichenden zugänglichen Namen; wiederholte „Bearbeiten“-Aktionen sind schwer zuzuordnen. Diktat löst Shortcuts aus oder verliert Text beim Feldwechsel. Die einzige Alternative zum Ziehen erfordert eine andere Eingabemethode. Eine Sprachverifikation kann ohne Sprache oder nach wiederholter Nichterkennung nicht abgeschlossen werden.

**Benötigte Evidenz:** Sichtbarer Text und berechneter Name im konkreten Zustand, implementierte Eingabeereignisse, angebotene Alternativwege sowie tatsächliche Befehls- und Diktatprotokolle mit Produkt, Sprache, Plattform und Konfiguration. Ein Namensvergleich kann einen semantischen Befund belegen; Erfolg oder Scheitern eines Sprachbefehls erfordert die entsprechende Ausführung.

**Geeignete Prüfung:** Im gewählten Sprachsteuerungssystem Aktionen anhand ihrer Beschriftung erreichen, auslösen und korrigieren. Nummern- oder Rastersteuerung, falls vorhanden, gesondert untersuchen und zusätzlichen Aufwand festhalten. Text diktieren, korrigieren und nach Validierung erneut eingeben. Sortieren über eine alternative Aktion bis zum Ergebnis durchspielen. Sprachabhängige Prozesse ohne Sprache sowie nach Nichterkennung über den angebotenen Ersatzweg abschließen. Tastatur- oder Schalterbedienung bei Bedarf separat prüfen, nicht aus Sprachsteuerung ableiten.

**Mögliche Maßnahme und Abnahme:** Stabile sichtbare Beschriftungen mit passenden zugänglichen Namen, unterscheidbare Aktionen, eine zugängliche Sortieraktion ohne Ziehen und steuerbare Eingabe ohne unbeabsichtigten Feldwechsel. Für Sprachverifikation einen gleichwertigen nichtsprachlichen Ablauf vorsehen. Abnahme beispielsweise: „Terminwahl, Korrektur und Bestätigung sind über die dokumentierten Sprachbefehle erreichbar; Diktat bleibt nach einer Fehlermeldung erhalten.“

**Aussagegrenze:** Ein Icon ohne sichtbaren Text ist nicht automatisch ein WCAG-Verstoß. Ein funktionierendes Nummernraster behebt nicht automatisch eine anwendbare Label-in-Name-Abweichung. Ein erfolgreicher Maus- oder Tastaturweg bestätigt keine Sprachbedienung. Normative Zuordnung gesondert anhand von [WCAG 2.5.3](https://www.w3.org/TR/WCAG22/#label-in-name), [2.1.4](https://www.w3.org/TR/WCAG22/#character-key-shortcuts) oder den tatsächlich einschlägigen Eingabekriterien prüfen.

## Nichtvisuelle Orientierung und Rückmeldung

**Untersuchungsfrage:** Lassen sich Aufgabe, relevante Beziehungen, Ergebnis und Korrekturweg ohne visuelle Auswertung über die vorgesehenen Navigations- und Ausgabepfade ermitteln?

**Aufgabe und Auslöser:** Ein Suchergebnis finden, einen Antrag korrigieren oder eine Tabelle vergleichen, wenn Inhalte nicht visuell ausgewertet werden. Relevante Auslöser sind visuelle Gruppen, dynamische Ergebnisse, wechselnde Dialoginhalte und ausschließlich grafische Information.

**Mögliche Barriere:** Zugehörigkeit von Hinweis und Feld geht verloren; der neue Ergebnisstand ist nicht programmatisch verfügbar; eine visuell markierte Auswahl fehlt als Zustand. Reine Tab-Navigation lässt relevante nichtinteraktive Inhalte ununtersucht.

**Benötigte Evidenz:** DOM, berechnete Namen, Rollen, Zustände und Beziehungen im Accessibility Tree vor und nach der Aktion. Für tatsächliche Ausgabe zusätzlich ein protokollierter Lauf mit benanntem Browser und Screenreader; für Braille die konkrete Ausgabeumgebung.

**Geeignete Prüfung:** Den vollständigen Pfad über passende strukturelle Navigation und sequenzielles Lesen untersuchen, nicht nur Controls durchtabben. Auf Mobilgeräten Touch-Erkundung und Wischfolge separat prüfen. Bei Statusänderungen Ausgabe, Zeitpunkt, Unterbrechung und anschließende Orientierung erfassen. Braille und Sprachausgabe nicht als austauschbare Nachweise behandeln.

**Mögliche Maßnahme und Abnahme:** Sinnvolle Gruppen und Beziehungen programmatisch verfügbar machen, entscheidende Zustände synchron halten und Rückmeldungen passend zum Ablauf zugänglich anbieten. Abnahme beispielsweise: „Nach dem Filtern sind Trefferzahl und ausgewählter Filter ermittelbar; das nächste Ergebnis lässt sich aus dem aktuellen Kontext erreichen.“

**Aussagegrenze:** Ein korrekt berechneter Name ist keine mitgehörte Ansage. Ein eindeutiger fehlender Name braucht dagegen nicht erst einen Screenreader-Lauf, um als semantischer Befund festgehalten zu werden. Eine vorhandene Überschrift bestätigt weder den gesamten Pfad noch alle Navigationsweisen. Übersprungene Ebenen nach Inhalt und Beziehungen beurteilen, nicht allein als universellen Verstoß. Ausführliche Prüfroutinen: [Testing](testing.md#screenreader-orientierte-prüfung).

## Vergrößerung und begrenzter Bildausschnitt

**Untersuchungsfrage:** Bleiben Feld, Hinweis, Fokus und Ergebnis bei der vorgesehenen Vergrößerung auffindbar und zusammen nutzbar, auch wenn der Bildausschnitt bewegt wird?

**Aufgabe und Auslöser:** Fehler korrigieren oder einen Preis bestätigen, während nur ein kleiner Teil der Oberfläche sichtbar ist. Besonders relevant sind entfernte Rückmeldungen, Sticky-Bereiche, Popups, Nachladen und bewegte Inhalte.

**Mögliche Barriere:** Das betroffene Feld und sein Hinweis liegen weit auseinander; ein Fokuswechsel verlässt den betrachteten Ausschnitt; ein Popup verschwindet beim Schwenken. Reflow allein beantwortet diese Orientierungsfragen nicht.

**Benötigte Evidenz:** Zoomart, Ausgangsviewport, resultierender CSS-Viewport, Ausschnitt, Fokusposition und Zustände vor und nach der Aktion. Browserzoom mit Layoutänderung und Bildschirmvergrößerung mit Ausschnittsbewegung getrennt dokumentieren.

**Geeignete Prüfung:** Bestehende [Zoom- und Reflow-Prüfung](visual-accessibility.md#vergrößerung-und-reflow) ausführen. Ergänzend mit der vorgesehenen Bildschirmvergrößerung Hinweis und Feld auffinden, Fokus verfolgen und Popups bedienen. Bei kombinierter Vergrößerung und Sprachausgabe prüfen, ob visuelle Position und ausgegebener Kontext zusammenpassen.

**Mögliche Maßnahme und Abnahme:** Hinweise im Aufgabenkontext platzieren, Ergebnisse auffindbar halten, unnötige Positionssprünge vermeiden und Fokus sichtbar erhalten. Abnahme beispielsweise: „Nach Validierung lässt sich der Fehler vom aktuellen Feld aus finden und korrigieren; das Popup bleibt während der vorgesehenen Bedienung nutzbar.“

**Aussagegrenze:** Position oder Größe allein belegen keine Unauffindbarkeit. 320 CSS-Pixel ersetzen keinen ausgeführten Bildschirmvergrößerungstest. Keine pauschale Pflicht zu Linksbündigkeit, Audiofeedback oder einer bestimmten Zoomsoftware ableiten.

## Gedächtnis, Aufmerksamkeit und Wiederaufnahme

**Untersuchungsfrage:** Ist nach einer Unterbrechung erkennbar, welche Angaben gespeichert sind, was bereits versendet wurde und wie der Vorgang ohne Datenverlust fortgesetzt werden kann?

**Aufgabe und Auslöser:** Einen mehrstufigen Antrag nach einem Anruf, einer Recherchepause, einem Gerätewechsel oder erneuter Anmeldung fortsetzen. Relevante Auslöser sind verschwindende Hinweise, über mehrere Schritte verteilte Angaben, Unterbrechungen und Timeouts.

**Mögliche Barriere:** Frühere Entscheidungen müssen erinnert werden; nach der Rückkehr bleibt unklar, was gespeichert oder bereits abgeschickt wurde. Ein Hinweis verschwindet vor seiner Verwendung. Ein wiederholter Klick erzeugt einen zweiten Vorgang, weil das Ergebnis des ersten nicht erkennbar ist.

**Benötigte Evidenz:** Zustandsfolge einschließlich bereits eingegebener Daten, Speicher- und Versandstatus, Hinweise, Unterbrechungszeitpunkt, Sessionverhalten und tatsächlicher Rückkehr. Anforderungen und Prototypen liefern zunächst erwartetes Verhalten, keinen bestandenen Produkttest.

**Geeignete Prüfung:** An einer festgehaltenen Stelle unterbrechen, zurückkehren und den nächsten Schritt ohne Erinnerung an versteckte Angaben ermitteln. Zurücknavigation, Fehlerkorrektur, Timeout und erneute Anmeldung durchspielen. Nutzerforschung für Verständnis und Belastung ergänzen, statt einen universellen Gedächtnisumfang oder eine simulierte Diagnose anzunehmen.

**Mögliche Maßnahme und Abnahme:** Entscheidungen und Hinweise am Verwendungsort verfügbar halten, Speicherung und Versand unterscheiden, Wiederaufnahme mit verständlichem Status und Korrekturmöglichkeit ermöglichen. Sensible Daten nur im vereinbarten Datenschutzkonzept erhalten. Abnahme beispielsweise: „Nach erneuter Anmeldung zeigt der Entwurf die gespeicherten Angaben und den nächsten offenen Schritt; Fortsetzen verschickt ihn nicht erneut.“

**Aussagegrenze:** Fortschrittsanzeige, Zusammenfassung oder Ablenkungsreduktion sind nicht pauschal WCAG-AA-Pflichten. Ein konkretes Timing-, Fehler- oder Authentifizierungsproblem kann dennoch normativ relevant sein. Die anwendbaren Kriterien einschließlich Ausnahmen prüfen; eine Usability-Empfehlung nicht allein wegen fehlender WCAG-Zuordnung verwerfen.

## Sprache und Verständlichkeit

**Untersuchungsfrage:** Benennt der Text im jeweiligen Schritt die Aktion und ihre Folgen eindeutig, bleiben Begriffe konsistent und notwendige Erklärungen erreichbar?

**Aufgabe und Auslöser:** Einen Vertragszustand verstehen, einen Fehler beheben oder eine Einstellung wählen. Unklare Abkürzungen, wechselnde Begriffe, doppelte Verneinungen, nur bildlich dargestellter Text und unklare Konsequenzen lösen die Untersuchung aus.

**Mögliche Barriere:** „Nicht deaktivieren“ lässt die Wirkung offen; dieselbe Sache heißt erst „Entwurf“, später „Anfrage“. Eine vereinfachte Fassung entfernt eine wesentliche Bedingung. Vorlese- oder Schreibhilfen erreichen den Text nicht.

**Benötigte Evidenz:** Vollständiger relevanter Text mit Kontext und Aktion, Zielgruppe, notwendige Fachbegriffe, bestehende Erklärungen und Rückmeldungen. Für behauptetes Verständnis tatsächliche Untersuchung mit Menschen; für Vorleseverhalten ein ausgeführter Test.

**Geeignete Prüfung:** Gewünschte Aktion und Konsequenz aus dem Text bestimmen, Begriffe über den Ablauf vergleichen, notwendige Bedingungen mit der Originalfassung abgleichen. Erklärung und Fehlerhilfe mit den relevanten Zugangsweisen erreichen. Lese- und Eingabehilfen im Zielsystem prüfen, sofern im Auftrag relevant.

**Mögliche Maßnahme und Abnahme:** Präzise Handlungslabels, konsistente Begriffe und erreichbare Erklärungen verwenden; komplexe Informationen strukturieren, ohne ihren Inhalt zu verfälschen. Abnahme beispielsweise: „Die Bestätigung benennt eindeutig, ob gespeichert oder verbindlich abgeschickt wird; dieselbe Aktion wird in allen Schritten gleich bezeichnet.“

**Aussagegrenze:** Nötige Fachsprache ist für ein Fachpublikum nicht automatisch eine Barriere. Kein starres Wortschatzlimit und keine Pflicht zu Symbolen oder Erklärungen innerhalb eines Klicks behaupten. Kurze Sätze belegen keine geprüfte Leichte Sprache. Siehe [Content und Medien](content-and-media.md).

## Numerische Informationen

**Untersuchungsfrage:** Kann die anstehende Mengen-, Preis- oder Terminentscheidung mit eindeutigen Einheiten und nachvollziehbaren Vergleichswerten getroffen und vor Bestätigung korrigiert werden?

**Aufgabe und Auslöser:** Angebote vergleichen, Mengen bestellen oder einen Termin auswählen. Relevante Auslöser sind wechselnde Einheiten, unterschiedliche Preiszeiträume, mehrdeutige Datumsangaben, Prozentwerte ohne Bezugsgröße und notwendiges Kopfrechnen.

**Mögliche Barriere:** „9,90 monatlich“ wird mit „99 jährlich“ ohne vergleichbare Summe dargestellt; „03/04“ ist ohne Formatkontext mehrdeutig. Eine automatische Umrechnung entfernt den für die Aufgabe benötigten exakten Wert. Eine grafische Zusammenfassung ist nicht nichtvisuell verfügbar.

**Benötigte Evidenz:** Werte, Einheiten, Währung, Zeitraum, Locale, Rundungsregel, Berechnungsweg und Entscheidungszeitpunkt. Für die Aussprache von Zahlen oder Einheiten zusätzlich tatsächliche Ausgabe protokollieren.

**Geeignete Prüfung:** Vergleich oder Bestellung mit festen Beispielwerten vollständig durchspielen; Summen unabhängig nachrechnen, Einheit und Bezugszeitraum prüfen, Extremwerte und Fehlerkorrektur berücksichtigen. Werte kopieren und mit passenden Hilfsmitteln auslesen. Prüfen, ob vor Bestätigung alle relevanten Kosten und Folgen verständlich verfügbar sind.

**Mögliche Maßnahme und Abnahme:** Vergleichbare Gesamtsummen und explizite Einheiten anzeigen, Datum ausschreiben, relevante Berechnungen anbieten und Ergebnisse nachvollziehbar erläutern. Exakte Werte erhalten; Wörter oder Grafiken nur ergänzen. Abnahme beispielsweise: „Beide Tarife zeigen ihren Jahresgesamtpreis einschließlich gleicher Kostenbestandteile; Änderungen der Menge aktualisieren die prüfbare Gesamtsumme vor Bestätigung.“

**Aussagegrenze:** Zahlen, Mathematik und Fachnotation sind nicht an sich Mängel. Aus einem Rechenfehler oder einer Präferenz keine Dyskalkulie oder Intelligenz ableiten. Unterstützung ist aufgabenbezogen; eine Empfehlung zum Preisvergleich allein ist kein belegter WCAG-Verstoß.

## Wechselwirkungen und gemeinsame Befunde

**Untersuchungsfrage:** Welche gemeinsame Ursache betrifft mehrere Zugangsweisen, und erhält die geplante Maßnahme Orientierung und Bedienung auch beim Wechsel oder Kombinieren dieser Wege?

**Aufgabe und Auslöser:** Einen Fehler nach Unterbrechung mit Vergrößerung und Sprachausgabe korrigieren oder eine dynamische Aktion per Sprachsteuerung erreichen. Relevant sind Wechsel von Zugangsweise oder Kanal sowie Maßnahmen, die andere Wege beeinträchtigen können.

**Mögliche Barriere:** Eine „Reparatur“ verschiebt Fokus zum Fehler, entfernt dadurch den aktuellen Kontext und erschwert die Wiederaufnahme. Eine ständig sprechende Live-Region überlagert die Rückmeldung. Nur bei Hover verfügbare Hilfe ist über mehrere Eingabewege nicht erreichbar.

**Benötigte Evidenz:** Derselbe Ablauf, dieselbe Stelle und dieselbe Zustandsänderung mit getrennt dokumentierten Beobachtungen je Zugangsweise. Unterschiede bei Ursache, Aufgabe oder Maßnahme nicht vorschnell zusammenfassen.

**Geeignete Prüfung:** Gemeinsame Inspektionen einmal ausführen; ergänzend nur die fehlenden Kombinationen untersuchen. Beispielsweise nach Validierung Feld, Fehler, Fokus und Ansage gemeinsam verfolgen. Eine erfolgreiche Alternative nur für den tatsächlich getesteten Weg bewerten.

**Mögliche Maßnahme und Abnahme:** Rückmeldung und Orientierung abgestimmt erhalten. Befunde gleicher Ursache, Stelle und Maßnahme zusammenführen und alle belegten betroffenen Zugangsweisen am gemeinsamen Befund behalten. Ungeprüfte Auswirkungen separat markieren. Abnahme beispielsweise: „Die Fehlerhilfe ist im vergrößerten Ausschnitt erreichbar und programmatisch dem Feld zugeordnet; der dokumentierte Ausgabepfad vermittelt sie ohne Verlust der Eingabe.“

**Aussagegrenze:** Ein gemeinsamer Befund bedeutet nicht gleiche Wirkung für alle Personen. Ein erfolgreicher Einzelweg oder eine einzelne Kombination belegt weder alle Alternativen noch die Barrierefreiheit des gesamten Prozesses.
