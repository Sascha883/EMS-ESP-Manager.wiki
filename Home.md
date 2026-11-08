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

1. [[Installation]] über HACS
2. [[Einrichtung]] – Hersteller wählen, Gateway verbinden
3. Panel **„Bosch EHS“** bzw. **„Samsung EHS“** in der Seitenleiste öffnen → [[Bedien-Panel]]
4. Optional: [[Wand-Tablet und Kiosk|Wand-Tablet-und-Kiosk]]

## Inhalt

**Grundlagen**
- [[Installation]] · [[Einrichtung]] · [[Wand-Tablet und Kiosk|Wand-Tablet-und-Kiosk]]

**Bedienung**
- [[Bedien-Panel]] – Heizen, Warmwasser, Programmzeiten, Energie, Service
- [[Seite EMS-EHS|Seite-EMS-EHS]] – Bosch-Einstellungen (Übersicht · Werte · System · Logs), System & Panel
- [[WP-Auswertung]] – Bewertung der Wärmepumpe mit PDF-Bericht

**Funktionen**
- [[EMS-Regelung]] – Warmwasseroptimierung mit PV-Strom
- [[Erweiterte Ansicht (Testmodus)|Erweiterte-Ansicht-Testmodus]] – Leistungsbegrenzung, externe Eingänge, Dimm-Testprogramm
- [[Heizstab (novolto)|Heizstab-novolto]]
- [[Samsung EHS|Samsung-EHS]]
- [[ESP-Bus-Adapter (BSB)|ESP-Bus-Adapter-BSB]]

**Referenz**
- [[Entitäten und Zuordnung|Entitaeten-und-Zuordnung]]
- [[Hinweise aus der Praxis|Hinweise-aus-der-Praxis]] (Bosch CS5800i / UI 800)
- [[Fehlerbehebung und FAQ|Fehlerbehebung-und-FAQ]]
- [[Versionen]] · [[Lizenz]]

> [!NOTE]
> Kein offizielles Projekt von EMS-ESP, BBQKees, Bosch, Buderus, Samsung, Brötje oder anderen Herstellern; es besteht keine Verbindung zu diesen Unternehmen. Hersteller- und Produktnamen sind Marken ihrer Inhaber und werden nur verwendet, um anzugeben, mit welchen Geräten die Integration zusammenarbeitet. Nutzung auf eigene Gefahr – Änderungen an Wärmepumpen-Parametern nur mit Fachkenntnis.
