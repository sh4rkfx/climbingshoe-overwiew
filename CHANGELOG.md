# Changelog

Alle Änderungen am Kletterschuh-Navigator. Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionen nach [Semantic Versioning](https://semver.org/lang/de/). Die Versionen 1.0.0 bis 1.2.0 sind nachträglich aus der Git-Historie zusammengestellt.

Neue Version: einen Abschnitt `## [x.y.z] – JJJJ-MM-TT` oben einfügen. Nach dem Merge auf `main` erzeugt `.github/workflows/release.yml` den Tag `vx.y.z` und ein GitHub-Release mit diesem Abschnitt.

## [1.2.0] – 2026-11-17

### Geändert
- Filterleiste neu: Suche und Knopf „Filter (n)“, Neuheiten als Schalter, Marken-Chips (mobil wischbar); „Alle Marken“ entfällt (#2).
- Aktive Filter als entfernbare Kärtchen, Trefferzahl „x von 133“, „Alle Filter löschen“ nur bei aktiven Filtern.
- Filter-Fenster (mobil von unten, Desktop zentriert) mit Chips für Niveau, Leisten und Gummi sowie 1–5-Leisten mit Farbskala; schließt mit Esc oder Klick auf den Hintergrund.
- Farben: Auswahl in Creme statt Orange, Orange nur für Hauptaktion und Links, Gold für Neuheiten.
- Das Format der Filter-Adressen bleibt gleich; bestehende Links funktionieren weiter.

### Behoben
- Solange das Filter-Fenster offen ist, bleibt der Tastaturfokus darin und der Hintergrund ist gesperrt.

## [1.1.0] – 2026-11-17

### Hinzugefügt
- Neuheiten: Badge „neu“ bzw. „angekündigt“ am Modellnamen und Filter „Nur Neuheiten“ (#1).
- Teilbare Links: Suche, Filter und Sortierung stehen im Teil hinter `#` der Adresse und werden beim Öffnen wiederhergestellt.
- Quellenlink zur Herstellerseite im Direktvergleich (71 Modelle).
- Neue Marken Black Diamond und Simond, Äquivalenz-Matrix mit 12 Spalten.
- Neue Gummi-Filter: Xtreme Friction, Black Diamond, Sonstige/k. A.

### Geändert
- Datenstand November 2026: 133 statt 109 Modelle. Sortiment, Verschluss und Gummi aller Marken gegen die Herstellerkataloge geprüft.

Sortiment, Verschluss und Gummi aller Marken gegen die Herstellerkataloge geprüft (La Sportiva USA, Scarpa, Tenaya, Mad Rock, Black Diamond: Shop-Produktdaten; Boreal: Shop-API; Red Chili: Produktdatenblätter; Ocún, evolv: Katalogseiten; Pressemitteilungen von La Sportiva, Edelrid und Ocún).

- **Neue Marken:** Black Diamond (6 Modelle), Simond (3 Modelle)
- **Neu/überarbeitet 2026:** Scarpa Blackbird, Furia Air · Tenaya Aruma · evolv Zenist · Mad Rock Villain, Remora Pro · Red Chili Voltage 3, Magnet Lace · Ocún Jett · La Sportiva Skwama Lite, HyperEZ
- **Angekündigt:** La Sportiva Solution / Solution Comp (Frühjahr 2027)
- **Ergänzt:** u. a. La Sportiva Kubo, Mandala, Mantra · Scarpa Chimera, Vapor S, Reflex VS · evolv Phantom Pro LV, Rave, Yosemite Bum LV · Mad Rock Drone 2, D2.ONE, Shark 3, Talaria, RedLine Strap · Boreal Synergy 2.0, Indo, Ballet · Ocún Sigma, Iris, Jett Crack · Red Chili Voltage Lace/X, Magnet, Ventic Air, Sausalito
- **Entfernt (nicht mehr im Herstellerkatalog bzw. nicht belegbar):** La Sportiva Aragon · Scarpa Furia S, Maestro · evolv Oracle, Agro, Defy · Mad Rock Haywire, Drifter, Flash 2.0 (Shark 2.0/Drone HV → Nachfolger) · Boreal Diabolo, Kintaro · Ocún Oxi · Red Chili Atomyc 2, Amp (Voltage 2 → Voltage 3)
- **Korrigiert:** u. a. La Sportiva Genius (Schnürung), Solution (1 Klettriemen), Finale (XS Edge), Skwama Lite (FriXion Black), HyperEZ (FriXion XF 2.0) · Mad Rock Phoenix (Leder-Schnürschuh, kein Aggressiv-Klett), Rover (Einsteiger), Drone CS (Xtreme Friction) · Red Chili Mystix (Schnürung), Fusion/Charger (RX-1), Spirit (3 Klettriemen), Sensor (aggressiv) · Boreal Crux (technischer Allrounder statt Einsteiger) · UnParallel Newtro VCS (steif & aggressiv)
- **Fußnoten bereinigt:** nicht belegbare Modellnamen entfernt (u. a. Mad Rock Lyra/Agama/M5/Weaver, Boreal Marduk, Red Chili Matador, evolv Supra/Eldo)

## [1.0.0] – 2026-07-14

### Hinzugefügt
- Erste Version: interaktive Vergleichs-App für 109 Kletterschuhe von 10 Herstellern als einzelne HTML-Datei, ohne Build und ohne Abhängigkeiten.
