# Briefe von Flocke

Ein kleines Werkzeug für Wichtelbriefe: Text schreiben, Bild dazu,
und das Tool setzt daraus ein druckfertiges PDF (A4, zwei A5-Briefe, nur Vorderseite).

- Läuft komplett im Browser, auch auf dem Handy.
- Briefe, Bilder und Archiv bleiben im Browser des jeweiligen Geräts (IndexedDB).
  Abgleich zwischen Geräten automatisch über ein privates GitHub-Repository (Token nur im Browser)
  oder von Hand über „Archiv sichern / laden“.
- Bilder per Gemini: Bildidee aus dem Brief, Aquarellbild. Den API-Schlüssel trägt man unter ⚙ ein; er bleibt im Browser.
- Drucken: einseitig, 100 % / tatsächliche Größe. Danach an den gestrichelten Linien schneiden (zwei Karten 19,6 × 13,45 cm).
- Die Rückseite mit Ausmalbild ist abgeschaltet (`MIT_RUECKSEITE` in index.html).

Enthaltene Bibliotheken: jsPDF 2.5.1 (MIT, `lib/`), Schrift Caveat (SIL OFL, `fonts/`).
