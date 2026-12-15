# Bens Video-Arbeit (QuietGrind)

Bei jeder Arbeit an Videos, Animationen, Stimmen, Sound oder TikTok-Inhalten gilt immer:

- Starte mit dem Skill `content-fabrik` und arbeite die Stationen mit den Agenten `fabrik-*` ab.
- Nutze die vorhandenen Skills, bevor du etwas selbst schreibst: `remotion-*` (Videos aus Code, Untertitel, Render), `elevenlabs-*` (Stimme, SFX, Musik, Transkript), `canvas-design`, `theme-factory`, `algorithmic-art`, `frontend-design`.
- ElevenLabs kostet Bens Credits: nur nach seinem ausdrücklichen OK zum fertigen Entwurf. Entwürfe mit Gratis-Stimme (Kokoro, Piper).
- Höchstens 1–2 fertige Videos pro Tag. Die Trend-Recherche am Morgen liefert nur Ideen und baut nichts.
- Fabrik-Ansicht live halten: Nach jedem Schritt (Trends, Experte, Skript, Stimme, Animation, Schnitt, Prüfer, Abgabe) den Stand in die Datenbank des Artifacts schreiben (slug 8caf2b71-e0ef-4061-87be-91a43266fc43, Dokument `fabrik/state`): `db_get` für die Version, dann `db_write` op `update` mit `ifVersion` und nur den geänderten Feldern (`updated`, `stations` mit fertig/arbeit/dran/wartet/fehler, `bubble`, `handover`, `ideas[].status` neu/prod/fertig, `skript`, `video`, `log` neuester Eintrag zuerst). Die HTML-Seite dafür nicht neu veröffentlichen.
- Nie selbst posten. Fertiges MP4 + Caption nur bereitlegen.
- Ben schreibt Deutsch und kennt sich mit Technik wenig aus: einfach erklären, keine Fachbegriffe ohne kurze Erklärung.
- Bens Regeln und bisherige Filme: `/mnt/project-files/obsidian-ki-videos/KI VIDEOS/`.
- Gibt es ein deutlich besseres Werkzeug für die Aufgabe, schlag es kurz vor, statt es ungefragt zu installieren.
