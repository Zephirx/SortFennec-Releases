# SortFennec · Windows x64

Ich habe rund 35.000 Spiele auf Steam. Statt jeden Titel einzeln zu sortieren, wollte ich abends schneller ein Spiel finden. Deshalb habe ich SortFennec entwickelt.

[Beta herunterladen](https://github.com/Zephirx/SortFennec-Releases/releases/tag/v4.0.0-beta.7) · [English](README.md) · [Feedback](https://github.com/Zephirx/SortFennec-Releases/issues)

![Übersicht mit Beispieldaten](screenshots/overview-de.png)

## Deine erste Sammlung

1. Prüfe die ZIP mit PowerShell über `Get-FileHash -Algorithm SHA256 .\SortFennec-4.0.0-beta.7-win-x64.zip` und vergleiche den Wert mit SHA256SUMS.txt. Die Beta ist unsigniert. Entpacke sie und starte `SortFennec.exe`. Voraussetzung ist Windows x64 mit .NET Framework 4.8.
2. Wähle in den Einstellungen dein Steam-Profil und eine statische Sammlung als Quelle. Auch nicht installierte Spiele zählen, wenn sie darin enthalten sind.
3. Öffne **Organisieren**, wähle beispielsweise Genre und Jahrzehnt und erstelle eine Vorschau. Teste zuerst eine kleine neue Sammlung. **Alle auswählen** gilt für alle Seiten.
4. Beende Steam über **Steam → Beenden**. Das Fenster zu schließen reicht oft nicht. Wähle **In Steam übernehmen → Änderungen prüfen**. Prüfe Namen und Anzahl. Bestehende Namen werden beim Anlegen übersprungen.
5. Bestätige und warte auf den Abschluss. Öffne Steam und prüfe **Bibliothek → Sammlungen**. Kontrolliere nach einem Neustart auch **Steam-Status → Importverlauf prüfen**.

![Sammlungsvorschläge in der früheren Demo](screenshots/preview.png)

Die Bilder zeigen fiktive Daten einer früheren Demo. Die Bedienelemente können abweichen.

## Wenn etwas schiefgeht

Der experimentelle Import sichert drei lokale Steam-Dateien vor dem Schreiben. **Steam zurück** nimmt den gesamten letzten Import vor dem nächsten Steam-Start zurück, sofern die Dateien noch exakt passen. Bei einem Abbruch Steam geschlossen lassen und **Steam-Status → Abbruch wiederherstellen** verwenden. Keine Warteschlangendateien löschen. Eine lokale Vormerkung belegt keine Cloud-Synchronisierung. Steam-Updates können die Dateiformate ändern.

Kostenlose Closed-Source-Freeware ohne Werbung oder Registrierung. Kein Steam-Passwort und kein API-Schlüssel erforderlich. Unabhängig von Valve. [Impressum](IMPRESSUM.md) · [Datenschutz](DATENSCHUTZ.md)

[SortFennec auf Ko-fi unterstützen](https://ko-fi.com/zephirx) · Freiwillig. Alle Funktionen bleiben kostenlos.
