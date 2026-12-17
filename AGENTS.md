# Entwicklungsrichtlinien

## Technologie
- Ausschließlich HTML, CSS und optional Vanilla JavaScript für die Website. Keine Frameworks, Bibliotheken, Jekyll-Templates, Includes zur Laufzeit oder neuen Build-Abhängigkeiten.
- Gemeinsame Gestaltung in css/werkbank.css; vorhandene Druckansicht erhalten.
- Keine zusätzlichen externen Dienste ohne ausdrückliche Abstimmung und Datenschutzprüfung.

## Vorlagen
- templates/README.md und die HTML-Vorlagen sind verbindliche Referenzen.
- Neue Seiten aus page.html bzw. blog-article.html erstellen. Platzhalter vollständig ersetzen.
- Header und Footer zuerst in den Referenzfragmenten ändern, danach in den vollständigen Vorlagen und allen bestehenden Seiten synchronisieren.
- Aktuelle Seite mit aria-current kennzeichnen. Impressum und Datenschutz müssen als direkte HTML-Links ohne JavaScript erreichbar sein.
- Bestehende URLs, Blogtexte, Codebeispiele und Gist-Einbindungen unverändert erhalten, sofern die Aufgabe keine ausdrücklich freigegebene Änderung verlangt.
- Keine vertraulichen Informationen veröffentlichen.

## Workflow und Prüfung
- Bestehende Issues und PRs vor Änderungen prüfen. Aufgaben über Issue und separaten Branch/PR umsetzen; Freigabe vor Merge, außer der Betreiber weist ausdrücklich etwas anderes an.
- Quellcode, Linkziele, unveränderte Inhalte, responsive Darstellung (320/390/768/1440 CSS-Pixel), Tastaturbedienung und Druckansicht soweit betroffen prüfen.
- Live-URLs nach Veröffentlichung prüfen. Nicht ausgeführte Browser-/Live-Tests ausdrücklich als offen dokumentieren.
