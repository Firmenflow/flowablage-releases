# FlowAblage Releases

Offizielle Downloads und Updates für **FlowAblage**, das lokale Datei-Sortiertool für Windows 10 und 11 von [Manuel Landeck / Firmenflow](https://www.firmenflow.de). Du wählst einen Ordner wie Downloads, siehst alle Vorschläge zuerst auf einer animierten Sortierbühne und räumst mit 1-Klick-Undo sicher auf. Regeln, Dokument-Inhaltsanalyse und optionale KI laufen lokal auf deinem PC, ohne Konto und ohne Abo.

Dieses Repository enthält ausschließlich die fertigen Windows-Pakete, Prüfsummen (`SHA256SUMS.txt`) und Update-Informationen. Der Quellcode liegt privat.

## Download

Alle veröffentlichten Versionen stehen unter [Releases](https://github.com/Firmenflow/flowablage-releases/releases).

| Variante | Datei | Für wen? |
| --- | --- | --- |
| **Setup** | `FlowAblage_<Version>_x64-setup.exe` | Installation pro Benutzer ohne Admin-Rechte, Startmenü-Eintrag und Update-Hinweis in der App |
| **Portable** | `FlowAblage-Portable-<Version>.zip` | Entpacken und `flowablage.exe` starten; Einstellungen liegen im Ordner `Data` daneben, ideal für USB-Sticks oder PCs ohne Installationsrechte |

## Prüfen (SHA-256)

Zu jedem Release gehört eine Datei `SHA256SUMS.txt` mit den Prüfsummen beider Pakete. Selbst prüfen in PowerShell (ohne Zusatz-Tool):

```powershell
Get-FileHash ~/Downloads/FlowAblage_<Version>_x64-setup.exe -Algorithm SHA256
```

Stimmt der Hash exakt überein, liegt das unveränderte Originalpaket vor.

## Windows SmartScreen

FlowAblage besitzt noch kein kommerzielles Code-Signatur-Zertifikat. Beim ersten Start kann Windows „Der Computer wurde durch Windows geschützt“ anzeigen. Hast du die Datei selbst von dieser Seite geladen, klicke auf **Weitere Informationen** und anschließend auf **Trotzdem ausführen**. Dateien aus anderen Quellen bitte nicht starten.

## Updates

Die Update-Suche ist freiwillig: Der Einrichtungs-Assistent fragt beim ersten Start danach. Ist sie eingeschaltet, fragt FlowAblage höchstens einmal alle 24 Stunden per HTTPS bei `Firmenflow/flowablage-releases` nach neuen Versionen und weist direkt in der App auf ein Update hin. Unter **Einstellungen → Über & Updates** lässt sie sich jederzeit ein- und ausschalten; einzelne Versionen können zudem übersprungen werden.

## Anbieter und Datenschutz

Manuel Landeck, Firmenflow · Persönlich mit Manu · Wesel & Niederrhein  
[Website](https://www.firmenflow.de) · [Impressum](https://www.firmenflow.de/impressum) · [Datenschutz](https://www.firmenflow.de/datenschutz)
