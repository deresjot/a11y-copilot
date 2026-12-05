# So nutzt du den a11y-copilot

Mit dem a11y-copilot gibst du deiner KI Fachwissen und Quellen für eine konkrete Frage zur Barrierefreiheit mit. Du kannst die Dokumente auch selbst lesen. Die KI kann dir beim Planen, Verbessern und Prüfen helfen. Der Copilot startet selbst keine Tests; ob eine vorgeschlagene Änderung hilft, prüfst du anschließend im echten Produkt.

## Schritt 1 von 5: Sag, was du brauchst

Zum Beispiel: Prüfe dieses Formular. Oder: Verbessere diese Fehlermeldung. Eine Aufgabe pro Chat ist am einfachsten.

Du kannst auch bei einer Alltagssituation anfangen:

- Kann jemand das Formular per Sprachsteuerung ausfüllen und Fehler korrigieren?
- Kann jemand den Antrag nach einer Pause fortsetzen, ohne Angaben neu eingeben zu müssen?
- Sind Preise und Zeiträume so erklärt, dass sich zwei Angebote vergleichen lassen?

Weitere Fragen findest du in [Aufgaben und Zugangsweisen](references/access-contexts.md). Beschreibe die konkrete Situation; aus Screenreader-Nutzung, Vergrößerung oder Eingabetempo lässt sich keine Diagnose ableiten.

## Schritt 2 von 5: Kopiere das Startpaket

Wähle auf der Website **„Startpaket kopieren“**. Füge den Text als erste Nachricht in einen neuen KI-Chat ein.

Das Startpaket enthält die Anweisung, die fachliche Grundlage und alle Vertiefungen gemeinsam als Text. Es verbindet deine KI nicht mit dieser Website. Externe Quellen und dein eigenes Projekt sind nicht enthalten.

**So übergibst du das Wissen:** Kopiere das Startpaket und füge es in deinen KI-Chat ein. Ist der Text für deinen Chat zu lang? Lade [STARTPAKET.txt](STARTPAKET.txt) herunter und hänge diese Datei im Chat an, sofern dein KI-Werkzeug Dateianhänge unterstützt. Eine heruntergeladene Datei allein ist noch nicht bei der KI angekommen. Akzeptiert dein Werkzeug weder das ganze Paket noch einen Dateianhang, füge die [Arbeitsgrundlage](ACCESSIBILITY.md) und die für deine Aufgabe benötigten Vertiefungen aus der Wissensbasis einzeln ein. Diese Teilübergabe enthält nur die von dir ausgewählten Inhalte.

Arbeitet die KI direkt in deinem Code-Projekt? Gib ihr zusätzlich [SKILL.md](SKILL.md) und [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Schritt 3 von 5: Zeige die echte Stelle

Sende den Text, Code, Screenshot oder Link. Schreibe dazu, was eine Person dort tun möchte. Nutze möglichst anonymisierte Ausschnitte und beachte die Datenregeln deines KI-Dienstes. Zum Beispiel:

> Nach einem Fehler soll die Person das Formular korrigieren können. Ihre Eingaben dürfen nicht verloren gehen.

## Schritt 4 von 5: Lies zuerst das Ergebnis

Die Antwort soll sofort zeigen:

- **Geprüft:** Was wurde angesehen?
- **Geändert:** Was ist jetzt anders?
- **Offen:** Was muss noch geprüft werden?

Die Startanweisung fordert eine kritische Selbstprüfung: Annahmen hinterfragen, wichtige Aussagen belegen, Gegenargumente und Grenzen nennen. Das garantiert keine richtige Antwort. Prüfe die Belege und widersprich bei Fehlern.

## Schritt 5 von 5: Teste den ganzen Weg

Probiere die Änderung im echten Produkt aus. Teste bekannte Fehler nach und prüfe neue sowie betroffene bestehende Bedienelemente, einschließlich Abbruch und Rückkehr. Nutze passende Tests: zum Beispiel Tastatur, Zoom, kleinen Bildschirm oder Screenreader.

Halte fest, was geprüft wurde. Prüfe auch Inhalt und Bedeutung. Nicht ausgeführte Tests bleiben offen.

## Aus einem Problem eine Projektaufgabe machen

Beispielauftrag nach dem Startpaket: „Menschen können einen Inhalt bearbeiten, verlieren aber beim Speichern die Orientierung. Untersuche mit dem bereitgestellten Material den Ablauf. Trenne Beobachtungen und offene Fragen. Beschreibe erwartetes Verhalten, eine umsetzbare Aufgabe und Abnahmekriterien. Ordne Nutzerwirkung und geschätzten Aufwand getrennt ein. Nenne, wie die Korrektur nachgetestet werden kann.“

Liefere nur die tatsächlich belegbaren Teile. Ohne Zugriff auf das Produkt entsteht ein Prüf- oder Umsetzungsauftrag, kein ausgeführter Test. Die [Projektarbeit](references/project-work.md) vertieft das Vorgehen; bei Redaktionswerkzeugen zusätzlich [Autorensysteme](references/authoring-tools.md) heranziehen.
