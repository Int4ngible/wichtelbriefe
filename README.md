# Briefe von Flocke

Ein kleines Werkzeug für Wichtelbriefe: Text schreiben, Bild und Ausmalbild dazu,
und das Tool setzt daraus ein druckfertiges PDF (A4, zwei A5-Briefe, Rückseite mit Ausmalbildern).

- Läuft komplett im Browser, auch auf dem Handy.
- Briefe, Bilder und Archiv bleiben im Browser des jeweiligen Geräts (IndexedDB).
  Abgleich zwischen Geräten automatisch über ein privates GitHub-Repository (Token nur im Browser)
  oder von Hand über „Archiv sichern / laden“.
- Bilder per Gemini: Bildidee aus dem Brief, Aquarellbild, Ausmalbild. Den API-Schlüssel trägt man unter ⚙ ein; er bleibt im Browser.
- Drucken: beidseitig über die lange Kante, 100 % / tatsächliche Größe.

Enthaltene Bibliotheken: jsPDF 2.5.1 (MIT, `lib/`), Schrift Caveat (SIL OFL, `fonts/`).
