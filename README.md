# FlowSort Releases

Offizielle Downloads und Updates für **FlowSort**, das lokale Datei-Sortiertool für Windows 10 und 11 von [Manuel Landeck / Firmenflow](https://www.firmenflow.de). Du wählst einen Ordner wie Downloads, siehst alle Vorschläge zuerst auf einer animierten Sortierbühne und räumst mit 1-Klick-Undo sicher auf. Regeln, Dokument-Inhaltsanalyse und optionale KI laufen lokal auf deinem PC, ohne Konto und ohne Abo.

Dieses Repository enthält ausschließlich die fertigen Windows-Pakete, Prüfsummen (`SHA256SUMS.txt`) und Update-Informationen. Der Quellcode liegt privat.

## Download

Alle veröffentlichten Versionen stehen unter [Releases](https://github.com/Firmenflow/flowsort-releases/releases).

| Variante | Datei | Für wen? |
| --- | --- | --- |
| **Setup** | `FlowSort_<Version>_x64-setup.exe` | Installation pro Benutzer ohne Admin-Rechte, Startmenü-Eintrag und Update-Hinweis in der App |
| **Portable** | `FlowSort-Portable-<Version>.zip` | Entpacken und `flowsort.exe` starten; Einstellungen liegen im Ordner `Data` daneben, ideal für USB-Sticks oder PCs ohne Installationsrechte |

## Prüfen (SHA-256)

Zu jedem Release gehört eine Datei `SHA256SUMS.txt` sowie eine Prüfsummen-Tabelle in den Release-Notizen. Selbst prüfen in PowerShell (ohne Zusatz-Tool):

```powershell
Get-FileHash ~/Downloads/FlowSort_<Version>_x64-setup.exe -Algorithm SHA256
```

Stimmt der Hash exakt überein, liegt das unveränderte Originalpaket vor.

## Windows SmartScreen

FlowSort besitzt noch kein kommerzielles Code-Signatur-Zertifikat. Beim ersten Start kann Windows „Der Computer wurde durch Windows geschützt“ anzeigen. Klicke auf **Weitere Informationen** und anschließend auf **Trotzdem ausführen**.

## Updates

FlowSort fragt höchstens einmal alle 24 Stunden per HTTPS bei `Firmenflow/flowsort-releases` nach neuen Versionen und weist direkt in der App auf ein Update hin. Diese Prüfung lässt sich unter **Einstellungen → Über & Updates** jederzeit abschalten; einzelne Versionen können zudem übersprungen werden.

## Anbieter und Datenschutz

Manuel Landeck, Firmenflow · Persönlich mit Manu · Wesel & Niederrhein  
[Website](https://www.firmenflow.de) · [Impressum](https://www.firmenflow.de/impressum) · [Datenschutz](https://www.firmenflow.de/datenschutz)
