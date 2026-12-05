# AeroPress Logbuch

Progressive Web App (PWA) für Grundrezepte und Brühversuche mit der AeroPress – inkl. Stoppuhr, offline nutzbar.

**App:** https://airiis94.github.io/Aeropress_Log/

## Auf dem Android-Handy installieren
1. Obigen Link in **Chrome** öffnen.
2. Menü **⋮ → „App installieren“** (bzw. „Zum Startbildschirm hinzufügen“).
3. Die App erscheint mit eigenem Icon im App-Drawer und läuft ohne Browserleiste, auch offline.

## Updates
- Jeder Push auf `main` wird per GitHub Actions automatisch auf GitHub Pages veröffentlicht.
- Beim Deploy wird der Commit-Hash in `sw.js` geschrieben. Dadurch erkennt die installierte App die neue Version,
  sobald sie (mit Internet) geöffnet wird oder wieder in den Vordergrund kommt, und zeigt unten den Hinweis
  **„Neue Version verfügbar – tippen zum Aktualisieren“**.
- Die Logbuch-Daten liegen im `localStorage` des Geräts und bleiben bei Updates erhalten.
  Zur Sicherheit regelmäßig über „JSON sichern“ exportieren.
