# Hinweise für Claude

Dieses Repo enthält die Transkripte eines arabischen Unterrichts im hanafitischen Fiqh anhand von
*al-Hidaya sharh Bidayat al-Mubtadi* (al-Marghinani) durch الشيخ محمود دحلا (Shaykh Mahmoud Dahla)
(176 Vorträge, rund 144.7 Stunden Audio (vollständig)). Der Nutzer fragt meist auf Deutsch.

## Wo was steht

- `vortraege/<playlist-nr>-….md` – eine Unterrichtseinheit pro Datei; das Thema laut Videotitel steht in
  der ersten Zeile und in `INHALT.md`.
- Maßgeblich ist die Playlist-Position; die Nummer im Videotitel weicht ab Einheit 123 ab.
- Grobe Gliederung: Reinheit (1–34), Gebet (35–80), Zakat/Fasten/I'tikaf/Hajj (81–95, 103–122),
  Ehe (96–102, 123–159), Scheidung u. a. (ab 160, durchsetzt mit Folgen zur Ehe).
- `vortraege.json` – Liste aller Einheiten mit Titel, Video-ID und Dateipfad.

## Wie suchen

- Zuerst in `INHALT.md` nach dem Kapitel (باب/كتاب) suchen, dann im Text. Ohne Vokalzeichen suchen;
  Hamza und Ta marbuta variieren (أ/ا, ة/ه). Typische Signalwörter: „عند أبي حنيفة“, „أبو يوسف“, „محمد“,
  „الشافعي“, „ظاهر الرواية“, „المختار“.

## Wie antworten

- Antworte in der Sprache der Frage (meist Deutsch). Arabische Zitate wörtlich aus dem Transkript
  übernehmen und übersetzen; Fachbegriffe zusätzlich in Umschrift.
- Nenne zu jeder Aussage die Einheit (Nummer und Titel) und den Zeitstempel als Link,
  so wie er im Transkript steht, z. B. [12:34](https://www.youtube.com/watch?v=ID&t=754s).
- Rechtsurteile genau so wiedergeben, wie sie im Transkript erklärt werden (mit Meinungsunterschieden
  innerhalb der Schule), und keine eigenen Fatwas daraus ableiten.
- Die Transkripte sind automatisch erzeugt (Whisper) und enthalten Hörfehler. Erkennbare Fehler
  stillschweigend richtig deuten, bei Unklarheit darauf hinweisen. Nichts erfinden.
