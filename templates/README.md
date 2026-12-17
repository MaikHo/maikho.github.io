# HTML-Templates

Diese Dateien sind **Kopiervorlagen zur Entwicklungszeit**, keine Includes und keine Laufzeitkomponenten. Die Website bleibt statisches HTML mit lokalem CSS und optionalem Vanilla JavaScript.

| Vorlage | Verwendung |
| --- | --- |
| page.html | Neue Unterseite |
| blog-article.html | Neuer Blogartikel |
| header.html | Referenz für Hauptnavigation |
| footer.html | Referenz für rechtliche Links |
| project-card.html | Neue Projektkarte |

## Vorgehen

1. Passende vollständige Vorlage kopieren, Platzhalter ersetzen und unter der gewünschten öffentlichen URL speichern.
2. Die noindex-Markierung der Vorlage auf der fertigen öffentlichen Seite entfernen, sofern sie indexiert werden soll.
3. Aktuellen Navigationspunkt mit aria-current="page" kennzeichnen; bei Blogartikeln aria-current="location" für den Blogbereich verwenden.
4. Bei Änderungen an Navigation oder Footer zuerst die Referenz und danach beide vollständigen Vorlagen sowie sämtliche bestehenden HTML-Seiten synchronisieren. Die Fragmente werden nicht automatisch eingebunden.
5. Links, responsive Darstellung, Tastaturnavigation und insbesondere Impressum/Datenschutz ohne JavaScript prüfen. Keine bestandene Browserprüfung behaupten, wenn nur Quellcode geprüft wurde.
6. Über einen separaten Pull Request zur Freigabe vorlegen.

Die alte URL /blog/Template.html bleibt als Verweis erhalten. Die Vorlagen enthalten keine privaten Angaben und keine externen Skripte. HTML-Fragmente sind keine eigenständigen öffentlichen Inhaltsseiten; sie werden nicht in der Hauptnavigation verlinkt.
