# AeroPress Logbuch

Progressive Web App (PWA) für Grundrezepte und Brühversuche mit der AeroPress – inkl. Stoppuhr, offline nutzbar.

**App:** https://airiis94.github.io/Aeropress_Log/

## Auf dem Android-Handy installieren
1. Obigen Link in **Chrome** öffnen.
2. Menü **⋮ → „App installieren“** (bzw. „Zum Startbildschirm hinzufügen“).
3. Die App erscheint mit eigenem Icon im App-Drawer und läuft ohne Browserleiste, auch offline.

## Bedienung
- Oben das Grundrezept wählen – die Anleitung bleibt immer sichtbar. Den Röstgrad der Bohnen wechselst du selten über den Knopf rechts oben.
- Auf einen Wert tippen (Kaffee, Wasser, Temperatur, Mahlgrad, Kontaktzeit, Methode, Milch), um ihn nur für diesen Versuch zu ändern.
  Geänderte Werte werden orange markiert und auch in den Schritten ersetzt; alles andere bleibt Standard.
- Stoppuhr, Bewertung und Notiz direkt darunter, dann „Versuch speichern“. In der Versuchsliste steht genau, was vom Grundrezept abwich.

- **Wasser mischen:** Eine kompakte Zeile unter den Werten zeigt, wie viel kaltes Wasser zur aufgekochten Menge muss –
  nebeneinander für **Leitung** und **Karaffe** (Zimmertemperatur). Beide folgen automatisch dem Monat (Richtwerte
  Deutschland: Leitung 6–18 °C, Zimmer 20–24 °C) oder werden fest eingestellt. Formel: kalt = Kochmenge × (Kochtemp − Ziel) / (Ziel − Kalttemp).
  Einstellungen per Tipp auf die Zeile oder ganz unten.

- **Favoriten & Bibliothek:** Vor dem Speichern ☆ antippen → der Versuch erscheint als Favorit auf der Startseite („Laden“ übernimmt
  seine Einstellungen). Alle Versuche liegen in der **Bibliothek** (Symbol oben rechts), gruppiert nach Rezept und filterbar.
- **Statistik:** Vergleich aller Rezepte (Ø-Note, Anteil ≥ 4/5, nach wie vielen Versuchen erstmals gut) und je Rezept
  Sweet Spot, Tendenzen (Korrelation von Mahlgrad, Temperatur, Zeit, Verhältnis mit Note/Bitterkeit/Säure) sowie
  Heatmaps je Variable und Mahlgrad × Temperatur.

## Updates
- Jeder Push auf `main` wird per GitHub Actions automatisch auf GitHub Pages veröffentlicht.
- Beim Deploy wird der Commit-Hash in `sw.js` geschrieben. Dadurch erkennt die installierte App die neue Version,
  sobald sie (mit Internet) geöffnet wird oder wieder in den Vordergrund kommt, und zeigt unten den Hinweis
  **„Neue Version verfügbar – tippen zum Aktualisieren“**.
- Die Logbuch-Daten liegen im `localStorage` des Geräts und bleiben bei Updates erhalten.
  Zur Sicherheit regelmäßig über „JSON sichern“ exportieren.
