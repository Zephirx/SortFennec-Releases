# SortFennec · Windows x64

**SortFennec legt viele Sammlungen in einem Durchgang direkt in deiner Steam-Bibliothek an.**

Ich habe rund 35.000 Spiele auf Steam. Statt jeden Titel einzeln zu sortieren, wollte ich abends schneller ein Spiel finden. Deshalb habe ich SortFennec entwickelt.

Sort smarter. Play more. · Deutsch und Englisch · Kostenlos, Closed Source, ohne Werbung und Konto.

**[Beta herunterladen](https://github.com/Zephirx/SortFennec-Releases/releases/tag/v4.0.0-beta.8)** · [English](README.md)

## Deine erste Sammlung

1. Prüfe die ZIP gegen `SHA256SUMS.txt`: `Get-FileHash -Algorithm SHA256 .\SortFennec-4.0.0-beta.8-win-x64.zip`. Entpacke sie und starte `SortFennec.exe` (Windows x64, .NET Framework 4.8). Die Beta ist unsigniert, Windows SmartScreen kann warnen. `--demo` zeigt erfundene Spiele.
2. Prüfe unter **Einstellungen** den Profilnamen und wähle eine statische Steam-Sammlung als Quelle. Sie darf nicht installierte Spiele enthalten.
3. Wähle unter **Organisieren** Kategorien und erstelle eine Vorschau. Dabei wird nichts geschrieben. Beginne mit einer kleinen neuen Sammlung.
4. Beende Steam über **Steam → Beenden**. Das Fenster zu schließen reicht meist nicht.
5. Wähle **In Steam übernehmen → Änderungen prüfen**, kontrolliere Profil, Namen und Anzahl und bestätige. Vorhandene Namen werden übersprungen. **Alle auswählen** gilt für alle Seiten.
6. Öffne Steam und prüfe **Bibliothek → Sammlungen**. Nutze nach einem weiteren Neustart **Steam-Status → Importverlauf prüfen**.

## Speichern, übernehmen, zurücknehmen

- **Lokal in SortFennec** speichert eine Liste nur in SortFennec. Steam sieht sie nicht.
- **In Steam übernehmen** ändert drei lokale Steam-Dateien, nachdem sie gesichert wurden.
- **Steam zurück** nimmt den letzten Import zurück. Nutze es vor dem nächsten Steam-Start. Hat Steam die Dateien geändert, entferne unerwünschte Sammlungen direkt in Steam.
- Nach einem Abbruch Steam geschlossen lassen und **Steam-Status → Abbruch wiederherstellen** verwenden.
- Lösche keine Warteschlangendateien, um einen Import zu erzwingen.

## Wichtig zu wissen

Der Import ist experimentell. Er nutzt beobachtete, nicht dokumentierte Steam-Dateiformate, die ein Steam-Update ändern kann. Ein erfolgreicher lokaler Schreibvorgang belegt keine Cloud-Synchronisierung. Valve hat dieses Verfahren nicht freigegeben. Abschnitt 4 des [Steam-Nutzungsvertrags](https://store.steampowered.com/subscriber_agreement/german/#4) beschränkt nicht autorisierte Drittsoftware und Automation; ob du SortFennec nutzt, entscheidest du. Zu VAC oder Kontosicherheit gibt es keine Zusage.

Sicherungen liegen unter `%LOCALAPPDATA%\ShelfPilotPrivate32`. Sie enthalten deine Sammlungsdaten.

Unabhängige Software von Ebersbach Media, ohne Verbindung zu Valve. [Feedback](https://github.com/Zephirx/SortFennec-Releases/issues) · [Datenschutz](DATENSCHUTZ.md) · [Impressum](IMPRESSUM.md) · [Auf Ko-fi unterstützen](https://ko-fi.com/zephirx) (freiwillig, alle Funktionen bleiben kostenlos)
