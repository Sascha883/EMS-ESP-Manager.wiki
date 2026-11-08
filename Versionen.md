# Versionen

Ausführliche Notizen je Version: [Releases](https://github.com/Sascha883/EMS-ESP-Manager/releases) und Ordner [`docs/`](https://github.com/Sascha883/EMS-ESP-Manager/tree/HEAD/docs) im Repository.

## v1.23.0 – aktuell
Panel **2027.01.16** · ESP-Bus-Adapter-Firmware **2.4.0** (Zeitprogramme/Regler-Uhr ab **2.6.0**) · Home Assistant ab 2025.2

Fasst alle Änderungen seit dem Pre-Release v1.17.1 zusammen (Zwischenstände v1.17.2 – v1.22.10).

**Neu**
- **Bosch-Einstellungen** als Reiter „Bosch“ auf der Seite EMS-EHS (ersetzt das Dashboard „EMS-ESP“) – Menü Übersicht · Werte · System · Logs → [Seite EMS-EHS](/Sascha883/EMS-ESP-Manager/wiki/Seite-EMS%E2%80%90EHS)
- **WP-Auswertung mit PDF-Bericht** für Bosch, Samsung und Brötje, Vorauswahl 24 h → [WP-Auswertung](/Sascha883/EMS-ESP-Manager/wiki/WP%E2%80%90Auswertung)
- **Erweiterte Ansicht (Testmodus)** für Leistungsbegrenzung und Heizstab → [Erweiterte Ansicht (Testmodus)](/Sascha883/EMS-ESP-Manager/wiki/Erweiterte-Ansicht-%28Testmodus%29)
- **Externe Eingänge 1–4** aus dem Panel einstellen und testen, **Dimm-Testprogramm**
- Brötje: **Zeitprogramme** HK 1–3 + Trinkwasser, **Regler-Uhr**, ESPHome-Adapter koppeln mit API-Schlüssel
- **Energie – Details** mit Woche · Monat · Jahr
- **Ein Einstellungs-Menü** für alle Geräte, Sichtbarkeit je Gerät; Seite EMS-EHS bei jedem Hersteller

**Verbessert / behoben**
- Keine Datenbank-Flut mehr durch den Sensor „Bus-Log“
- Alle Log-Aufzeichnungen sind nach jedem HA-Neustart aus
- Sicheres Löschen der Integration (Dimmung, Tests, WW-Optimierung, Heizstab werden zurückgenommen)
- Mehrere EMS-ESP-Gateways sauber getrennt
- Bosch- und Brötje-Zuordnung getrennt
- Code-Review aller Module

**Update-Hinweis:** kompletten Ordner `custom_components/ems_esp_manager` ersetzen, HA neu starten, Browser-Cache leeren.

## Meilensteine

| Version | Inhalt |
|---|---|
| **v1.23** | GitHub-Release, Bosch-Reiter, WP-Auswertung, Testmodus |
| v1.20 – v1.22 | Brötje-Zeitprogramme & Uhr, Energie-Details, ein Einstellungs-Menü, Log-Aufzeichnungen aus |
| v1.19 | Einheitliche Menüs, externe Eingänge, Dimm-Testprogramm |
| v1.18 | ESP-Bus-Adapter koppeln (Firmware 2.4.0) |
| v1.17 | Adapter-Firmware über WLAN |
| v1.16 | Rechtliche Bereinigung, Brötje-Servicemenü |
| v1.15 | Brötje/BSB als eigenes Dashboard |
| v1.14 | ESP-Bus-Adapter (BSB/LPB) |
| v1.13 | Samsung EHS, Heizstab als Gerät, Leistungsbegrenzung |
| v1.12 | Diagnose, NTP, Logo, Kiosk, Heizstab |
| v1.11 | Zuordnung, Anlagenprofil, Warmwasseroptimierung |
| v1.5 – v1.10 | Grundlagen: Panel, Dashboard, Firmware, Programmzeiten |
