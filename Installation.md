# Installation

## Voraussetzungen

| | |
|---|---|
| **Home Assistant** | 2025.2 oder neuer (eigenes Integrations-Logo ab 2026.3) |
| **EMS-ESP** (Bosch/Buderus) | 3.7 oder neuer (getestet mit 3.8.x), Zugang mit **Admin**-Benutzer |
| **Samsung EHS** | statt EMS-ESP: HACS-Integration **EHS Sentinel** mit RS485-Adapter (Steuermodus für Einstellungen) |
| **MQTT** | MQTT-Integration in Home Assistant, EMS-ESP mit aktivierter HA-Discovery |
| **Verlauf** | Recorder aktiv (Standard) – für Tageswerte, Warmwasser-Verlauf und [WP-Auswertung](/Sascha883/EMS-ESP-Manager/wiki/WP%E2%80%90Auswertung) |
| **Brötje / BSB** (optional) | ESP-Bus-Adapter mit BSB-Atom-Firmware ab 1.2 (Zeitprogramme ab 2.6.0) oder BSB-LAN |
| **Heizstab** (optional) | novolto P2300/P3000 im Netz, Mosquitto-Broker in HA |

## Über HACS (empfohlen)

1. HACS → ⋮ → **Benutzerdefinierte Repositories**
2. Adresse `https://github.com/Sascha883/EMS-ESP-Manager`, Typ **Integration** → Hinzufügen.
3. „EMS-ESP Manager“ suchen und installieren.
4. Home Assistant **neu starten**.

## Manuell

1. ZIP aus den [Releases](https://github.com/Sascha883/EMS-ESP-Manager/releases) herunterladen und entpacken.
2. Den Ordner `ems_esp_manager` nach `config/custom_components/` kopieren.
3. Home Assistant neu starten.

## Update

1. Über HACS aktualisieren – oder manuell **immer den kompletten Ordner** `custom_components/ems_esp_manager` ersetzen (keine Einzeldateien).
2. Home Assistant neu starten.
3. Panel einmal neu laden (**Strg + F5**) bzw. Browser-Cache leeren, damit das neue Panel (2027.01.16) geladen wird.

Zuordnung, Heizkreis-Namen, Kiosk-Schlüssel, Programmzeiten und die Einstellungen der EMS-Regelung bleiben beim Update erhalten.

> [!TIP]
> Von älteren Versionen (vor v1.23): Falls im Ordner noch vorhanden, alte Dateien `bosch-ui800.html` und den Ordner `samsung/` löschen. Die Integration „Samsung EHS Panel“ wird nicht mehr gebraucht und kann entfernt werden.

## Deinstallation

**Einstellungen → Geräte & Dienste → EMS-ESP Manager → Löschen.** Vor dem Löschen nimmt der Manager selbst zurück, was er an der Anlage verstellt hat:
- aktive Dimmung und Test-Rücksetzungen der Leistungsbegrenzung,
- Warmwasseroptimierung (Betriebsart/Stopptemperatur),
- Heizstab wird abgeschaltet.

Danach den Eintrag in HACS entfernen und neu starten.

Weiter: [Einrichtung](/Sascha883/EMS-ESP-Manager/wiki/Einrichtung)
