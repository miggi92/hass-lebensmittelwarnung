# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden hier dokumentiert.
Dieser Abschnitt wird automatisch bei jedem Release aus den Commit-Messages
erzeugt.
## v0.0.15

[compare changes](https://github.com/miggi92/hass-lebensmittelwarnung/compare/v0.0.14...v0.0.15)

### 📚 Dokumentation

- Changelog für v0.0.14 aktualisiert ([69424ff](https://github.com/miggi92/hass-lebensmittelwarnung/commit/69424ff))
- Installationsanleitung auf Marketplace umgestellt ([01a418b](https://github.com/miggi92/hass-lebensmittelwarnung/commit/01a418b))

### ⚙️ CI

- Manifest-Version beim Release mit auf main committen ([ca5d039](https://github.com/miggi92/hass-lebensmittelwarnung/commit/ca5d039))

## v0.0.14

[compare changes](https://github.com/miggi92/hass-lebensmittelwarnung/compare/v0.0.13...v0.0.14)

### 🐛 Bugfixes

- Feed-Abruf mit eigenem User-Agent statt Chrome (403 Forbidden) ([5f7bf4b](https://github.com/miggi92/hass-lebensmittelwarnung/commit/5f7bf4b))

### 📚 Dokumentation

- Changelog für v0.0.13 aktualisiert ([de9bb46](https://github.com/miggi92/hass-lebensmittelwarnung/commit/de9bb46))

## v0.0.13

[compare changes](https://github.com/miggi92/hass-lebensmittelwarnung/compare/v0.0.12...v0.0.13)

### 🐛 Bugfixes

- Event meldet jede neue Meldung, auch mehrere aus einem Abruf ([e4b931b](https://github.com/miggi92/hass-lebensmittelwarnung/commit/e4b931b))
- Feedparser-Requirement kompatibel zur HA-Vorgabe ([1194af1](https://github.com/miggi92/hass-lebensmittelwarnung/commit/1194af1))

### 📚 Dokumentation

- Changelog für v0.0.12 aktualisiert ([0a613c3](https://github.com/miggi92/hass-lebensmittelwarnung/commit/0a613c3))

## v0.0.12

[compare changes](https://github.com/miggi92/hass-lebensmittelwarnung/compare/v0.0.11...v0.0.12)

### ✨ Features

- Watchlist-Sensor für Stichwörter in Meldungen ([84b73c8](https://github.com/miggi92/hass-lebensmittelwarnung/commit/84b73c8))
- Watchlist kann zusätzlich eine Produktliste (z.B. Grocy) prüfen ([452cd8c](https://github.com/miggi92/hass-lebensmittelwarnung/commit/452cd8c))

### 🐛 Bugfixes

- Produktbezeichnung als Titel, wenn der Feed eine leere Vorlage liefert ([7a417ee](https://github.com/miggi92/hass-lebensmittelwarnung/commit/7a417ee))

### 📚 Dokumentation

- Changelog für v0.0.11 aktualisiert ([d506457](https://github.com/miggi92/hass-lebensmittelwarnung/commit/d506457))
- Watchlist und Beispiel-Automation für Watchlist-Treffer im README ([fb41882](https://github.com/miggi92/hass-lebensmittelwarnung/commit/fb41882))

## v0.0.11

[compare changes](https://github.com/miggi92/hass-lebensmittelwarnung/compare/v0.0.10...v0.0.11)

### ✨ Features

- Event für neue Meldungen, Kalender, Diagnose und weitere Sensoren ([361725b](https://github.com/miggi92/hass-lebensmittelwarnung/commit/361725b))

### 🐛 Bugfixes

- Bei einzelnen Feed-Fehlern letzte Meldungen behalten statt unavailable ([20ed2bf](https://github.com/miggi92/hass-lebensmittelwarnung/commit/20ed2bf))

### 📚 Dokumentation

- Changelog für v0.0.10 aktualisiert ([42ab3a9](https://github.com/miggi92/hass-lebensmittelwarnung/commit/42ab3a9))
- **agents:** Neue Plattformen und Entscheidungen dokumentiert ([ea2cd8c](https://github.com/miggi92/hass-lebensmittelwarnung/commit/ea2cd8c))

## v0.0.10

[compare changes](https://github.com/miggi92/hass-lebensmittelwarnung/compare/v0.0.9...v0.0.10)

### ✨ Features

- ✨  added agents file ([e7b9aa4](https://github.com/miggi92/hass-lebensmittelwarnung/commit/e7b9aa4))

### 📚 Dokumentation

- Changelog für v0.0.9 aktualisiert ([8a30a4c](https://github.com/miggi92/hass-lebensmittelwarnung/commit/8a30a4c))

## [0.0.9] - 2026-09-11

### 📚 Dokumentation

- Changelog für v0.0.8 aktualisiert


## [0.0.8] - 2026-09-11

### ✨ Features

- added country


### 📚 Dokumentation

- Changelog für v0.0.7 aktualisiert


## [0.0.7] - 2026-09-11

### 🐛 Bugfixes

- Milestone-Release löst Publish-Workflow nicht aus


## [0.0.6] - 2026-09-11

### ✨ Features

- Release-Beschreibung mit generiertem Changelog befüllen

- Release automatisch beim Schließen eines Milestones erstellen


### 📚 Dokumentation

- Changelog für v0.0.5 aktualisiert


## [0.0.5] - 2026-09-11

### ✨ Features

- added installation and sponsors

- Changelog per git-cliff automatisiert erzeugen


### 🐛 Bugfixes

- fixed screenshot path


### 📚 Dokumentation

- added badges

- added config

- added screenshots

- PR-Template hinzugefügt


### 🔧 Sonstiges

- update english texts


## [0.0.4] - 2026-09-11

### 🐛 Bugfixes

- Content-Type mit charset beim Bild-Abruf bricht Auslieferung


## [0.0.3] - 2026-09-09

### ✨ Features

- Meldungsart-Auswahl, Reconfigure und Sensoren pro Datei


### 🐛 Bugfixes

- CODEOWNERS-Format und lokale Brand-Icons für HACS


### 🔧 Sonstiges

- Versionsschema auf Patch-Increment umstellen (0.0.3)


## [0.0.2] - 2026-09-09

### ✨ Features

- added icons

- added logo

- added logo


### 🐛 Bugfixes

- fixed version number


### 🔧 Sonstiges

- Renamed icon

- update homeassistant and version


## [0.0.1] - 2026-09-09

### ✨ Features

- init sensors and parse logic


### 🔧 Sonstiges

- init custom component



