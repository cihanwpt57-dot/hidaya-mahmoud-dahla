# إتقان الفقه الحنفي: الهداية – Shaykh Mahmoud Dahla – Transkripte

Automatische Transkripte der YouTube-Playlist
[إتقان الفقه الحنفي: الهداية شرح البداية للمرغيناني | الشيخ محمود دحلا](https://www.youtube.com/playlist?list=PLSfhlQ01CKZxQNiMC2-ElwzQ-TGbMD_IQ)
(Kanal سيكرز عربية للعلوم الشرعية): Unterricht im hanafitischen Fiqh anhand von *al-Hidaya sharh Bidayat al-Mubtadi*
von al-Marghinani, durch الشيخ محمود دحلا (Shaykh Mahmoud Dahla), auf Arabisch.

- **176 Vorträge, rund 144.7 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Unterrichtseinheiten in Playlist-Reihenfolge (Thema laut Videotitel), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Einheit**, `vortraege/<nr>-….md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 20 Einheiten zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Einheit (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `transcribe.py` (Kaggle-Skript) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

**Nummerierung und Reihenfolge:** Die Dateinummer ist die Playlist-Position (1–176). Die Nummer im
Videotitel weicht ab Einheit 123 deutlich ab (der Kanal zählt bis 183, einige Folgen fehlen oder sind
geteilt), und gegen Ende stehen einige Folgen nicht in Titelreihenfolge. Grobe Gliederung laut Titeln:
Reinheit (1–34), Gebet (35–80), Zakat, Fasten, I'tikaf und Hajj (81–95 und 103–122), Ehe (96–102, 123–159),
Scheidung und Verwandtes (ab 160, durchsetzt mit weiteren Folgen zur Ehe).

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, Kaggle mit 2× Tesla T4
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Der vorgelesene Text der
  Hidaya, Namen, Fachbegriffe und Zitate sind gelegentlich fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
