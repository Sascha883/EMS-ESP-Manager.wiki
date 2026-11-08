<p align="center"><img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/banner.png" alt="EMS-ESP Manager" width="100%"></p>

# EMS-ESP Manager – Wiki

**Aktuelle Version: v1.23.0** · Panel 2027.01.16 · ESP-Bus-Adapter-Firmware 2.4.0 (Zeitprogramme/Regler-Uhr ab 2.6.0) · Home Assistant ab 2025.2

Der EMS-ESP Manager ist eine Custom-Integration für Home Assistant. Damit bedienst du deine Heizung bzw. Wärmepumpe komplett aus Home Assistant – ohne YAML und ohne die Weboberflächen der Gateways.

| Hersteller / Gerät | Anbindung |
|---|---|
| **Bosch / Buderus** (EMS-Bus) | [EMS-ESP](https://github.com/emsesp/EMS-ESP32)-Gateway, z. B. von BBQKees |
| **Samsung EHS** (Mono/Split) | HACS-Integration [EHS Sentinel](https://github.com/echoDaveD/EHS-Sentinel) mit RS485-Adapter |
| **Brötje, Elco, Baxi, Atlantic …** (Siemens-Regler am BSB/LPB) | ESP-Bus-Adapter (ESPHome, z. B. BSB-Atom) oder BSB-LAN |
| **Heizstab novolto** P2300/P3000 | lokale MQTT-API über den Broker von Home Assistant |

<p align="center"><img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/vorschau.gif" alt="Vorschau des Panels" width="560"></p>

## Schnellstart

1. [Installation](/Sascha883/EMS-ESP-Manager/wiki/Installation) über HACS
2. [Einrichtung](/Sascha883/EMS-ESP-Manager/wiki/Einrichtung) – Hersteller wählen, Gateway verbinden
3. Panel **„Bosch EHS“** bzw. **„Samsung EHS“** in der Seitenleiste öffnen → [Bedien-Panel](/Sascha883/EMS-ESP-Manager/wiki/Bedien%E2%80%90Panel)
4. Optional: [Wand-Tablet und Kiosk](/Sascha883/EMS-ESP-Manager/wiki/Wand%E2%80%90Tablet-und-Kiosk)

## Inhalt

**Grundlagen**
- [Installation](/Sascha883/EMS-ESP-Manager/wiki/Installation) · [Einrichtung](/Sascha883/EMS-ESP-Manager/wiki/Einrichtung) · [Wand-Tablet und Kiosk](/Sascha883/EMS-ESP-Manager/wiki/Wand%E2%80%90Tablet-und-Kiosk)

**Bedienung**
- [Bedien-Panel](/Sascha883/EMS-ESP-Manager/wiki/Bedien%E2%80%90Panel) – Heizen, Warmwasser, Programmzeiten, Energie, Service
- [Seite EMS-EHS](/Sascha883/EMS-ESP-Manager/wiki/Seite-EMS%E2%80%90EHS) – Bosch-Einstellungen (Übersicht · Werte · System · Logs), System & Panel
- [WP-Auswertung](/Sascha883/EMS-ESP-Manager/wiki/WP%E2%80%90Auswertung) – Bewertung der Wärmepumpe mit PDF-Bericht

**Funktionen**
- [EMS-Regelung](/Sascha883/EMS-ESP-Manager/wiki/EMS%E2%80%90Regelung) – Warmwasseroptimierung mit PV-Strom
- [Erweiterte Ansicht (Testmodus)](/Sascha883/EMS-ESP-Manager/wiki/Erweiterte-Ansicht-%28Testmodus%29) – Leistungsbegrenzung, externe Eingänge, Dimm-Testprogramm
- [Heizstab (novolto)](/Sascha883/EMS-ESP-Manager/wiki/Heizstab-%28novolto%29)
- [Samsung EHS](/Sascha883/EMS-ESP-Manager/wiki/Samsung-EHS)
- [ESP-Bus-Adapter (BSB)](/Sascha883/EMS-ESP-Manager/wiki/ESP%E2%80%90Bus%E2%80%90Adapter-%28BSB%29)

**Referenz**
- [Entitäten und Zuordnung](/Sascha883/EMS-ESP-Manager/wiki/Entit%C3%A4ten-und-Zuordnung)
- [Hinweise aus der Praxis](/Sascha883/EMS-ESP-Manager/wiki/Hinweise-aus-der-Praxis) (Bosch CS5800i / UI 800)
- [Fehlerbehebung und FAQ](/Sascha883/EMS-ESP-Manager/wiki/Fehlerbehebung-und-FAQ)
- [Versionen](/Sascha883/EMS-ESP-Manager/wiki/Versionen) · [Lizenz](/Sascha883/EMS-ESP-Manager/wiki/Lizenz)

> [!NOTE]
> Kein offizielles Projekt von EMS-ESP, BBQKees, Bosch, Buderus, Samsung, Brötje oder anderen Herstellern; es besteht keine Verbindung zu diesen Unternehmen. Hersteller- und Produktnamen sind Marken ihrer Inhaber und werden nur verwendet, um anzugeben, mit welchen Geräten die Integration zusammenarbeitet. Nutzung auf eigene Gefahr – Änderungen an Wärmepumpen-Parametern nur mit Fachkenntnis.
