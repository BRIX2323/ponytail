---
name: content-fabrik
description: Bens Content-Fabrik für TikTok-Kurzvideos. Nutzen, wenn ein neues Video von der Idee bis zum fertigen MP4 gebaut werden soll („mach ein neues Video“, „Fabrik starten“).
---
# Content-Fabrik

Sechs Stationen wie am Fließband, plus eine tägliche Trend-Station davor. Jede Station ist ein Agent in `.claude/agents/`:

0. **fabrik-trends**: läuft jeden Morgen 6:57 (Berlin) automatisch, 5–10 Ideen → Ben gibt frei → weiter an fabrik-skript

1. **fabrik-ideen**: 3 Ideen → Ben wählt (oder Empfehlung nehmen, wenn Ben „mach einfach“ sagt)
2. **fabrik-skript**: Hooks, Skript, Storyboard, Caption → Ben kurz zeigen
3. **fabrik-animation**: HTML-Film mit `__frame(t)`
4. **fabrik-schnitt**: Gratis-Stimme/SFX, Render, MP4
5. **fabrik-pruefer**: Prüfliste; bei ❌ zurück an die zuständige Station (höchstens 2 Runden)
6. **fabrik-desktop**: Dateien bereitlegen, Obsidian aktualisieren

Regeln, die immer gelten:
- Keine ElevenLabs-Credits ohne Bens OK zum fertigen Entwurf.
- Höchstens 1–2 fertige Videos pro Tag. Die Trend-Recherche am Morgen liefert nur Ideen und baut nichts.
- Nichts posten oder veröffentlichen; Ben lädt selbst hoch.
- Ben schreibt Deutsch; Video-Texte englisch (Kanal QuietGrind).
- Haltepunkte für Ben: nach Station 1 und nach Station 5. Dazwischen durchlaufen lassen.
