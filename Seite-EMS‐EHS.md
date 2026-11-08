# Seite „EMS-EHS“

Die Seite **EMS-EHS** (`/ems-ehs`) ist die zentrale Einstellungs- und Diagnoseseite des Managers. Sie wird bei jedem Hersteller angelegt und enthält je eingerichtetem Gerät einen Reiter:

| Reiter | Inhalt |
|---|---|
| **System & Panel** | Version & Panel, Kiosk, Fachbetrieb, laufende Log-Aufzeichnungen |
| **Bosch** | Einstellungen und Diagnose für EMS-ESP (ab v1.23 – ersetzt das frühere Dashboard „EMS-ESP“) |
| **Samsung** | Einstellungen für Samsung EHS, siehe [Samsung EHS](/Sascha883/EMS-ESP-Manager/wiki/Samsung-EHS) |
| **Heizstab** | Übersicht · Regelung · System · Logs, siehe [Heizstab (novolto)](/Sascha883/EMS-ESP-Manager/wiki/Heizstab-%28novolto%29) |

Der ESP-Bus-Adapter hat seine eigene Seite `„Hersteller“ EHS` (`/ems-bsb`), siehe [ESP-Bus-Adapter (BSB)](/Sascha883/EMS-ESP-Manager/wiki/ESP%E2%80%90Bus%E2%80%90Adapter-%28BSB%29).

---

## Reiter „Bosch“

Aufbau wie bei „Brötje EHS“ – vier Menüpunkte **Übersicht · Werte · System · Logs**. Die zuletzt geöffnete Unterseite wird gemerkt.

### Übersicht
- Status, EMS-Bus, Netzwerkanschluss (LAN/WLAN), WLAN-Signal, Laufzeit, erkannte Anlage.
- **Firmware**: installierte und neueste Version, Updates prüfen und installieren, **Wechsel auf ältere stabile Versionen** direkt aus HA (mit Fortschrittsanzeige).
- **Werkzeuge**: Gateway-Sensoren anlegen (BBQKees E32 V2.2), alle Werte neu laden, EMS-ESP neu starten.
- **Sprache der EMS-ESP-Werte** umschalten (z. B. Deutsch) – Entitäts-IDs bleiben gleich.

<img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/ha-system.png" width="480">

### Werte
Umschalter **Einstellungen / Messwerte** – alle Werte aller EMS-Geräte, automatisch erzeugt und direkt bedienbar. Nach einer Eingabe gilt eine Schonfrist von 10 s, damit der Wert nicht vom nächsten Abruf überschrieben wird.

### System
Oben vier **Status-Kacheln** (WP-Auswertung, Zuordnung, MQTT, Uhrzeit), darunter aufklappbare Bereiche:

| Bereich | Inhalt |
|---|---|
| **WP-Auswertung** | nur mit Wärmepumpe am EMS-Bus – siehe [WP-Auswertung](/Sascha883/EMS-ESP-Manager/wiki/WP%E2%80%90Auswertung) |
| **Zuordnung** | Panel-Felder ↔ HA-Entitäten, gruppiert nach Heizung, Warmwasser, Wärmepumpe, Energie – siehe [Entitäten und Zuordnung](/Sascha883/EMS-ESP-Manager/wiki/Entit%C3%A4ten-und-Zuordnung) |
| **MQTT** | alle MQTT-Einstellungen des EMS-ESP (Broker, Discovery, Entity-ID-Format, Sendeintervalle) mit Statusanzeige |
| **Uhrzeit** | EMS-ESP-Zeit im Vergleich zu HA, Zeitserver (NTP), Zeitzone, „Uhrzeit von Home Assistant übernehmen“ |

<img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/ha-mqtt.png" width="480">

### Logs
**Bus-Log** – Live-Mitschnitt der EMS-Telegramme:
- Log-Level und **Tx-Modus** einstellbar, Bus-Mitschnitt (watch) ein/aus.
- Download als Textdatei (mit Manager-Version und Geräteliste) – ideal für [Fehlermeldungen](/Sascha883/EMS-ESP-Manager/wiki/Fehlerbehebung-und-FAQ).
- Aufzeichnungen sind **nach jedem HA-Neustart aus** und müssen bewusst eingeschaltet werden.

<img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/ha-buslog.png" width="480">

---

## Reiter „System & Panel“
- **Version & Panel** – Manager- und Panel-Version.
- **Kiosk** – Kiosk-Adresse, siehe [Wand-Tablet und Kiosk](/Sascha883/EMS-ESP-Manager/wiki/Wand%E2%80%90Tablet-und-Kiosk).
- **Fachbetrieb** – Kontaktdaten für die Info-Seite.
- **Log-Aufzeichnungen laufen** – Hinweis oben, wenn Bus-, EHS-, Heizstab- oder BSB-Log aktiv sind; einzeln oder alle ausschalten (nur Admin).

> [!TIP]
> Seit v1.22.4 schreibt der Sensor „Bus-Log“ nur noch bei Zustandsänderung in die Datenbank (vorher ~1 Eintrag pro Sekunde). Lange Aufzeichnungen belasten die HA-Datenbank also nicht mehr.
