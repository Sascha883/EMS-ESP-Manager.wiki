# Heizstab (novolto P2300 / P3000)

Regelt einen novolto-Heizstab über dessen **lokale MQTT-API** (Broker von Home Assistant) – mit PV-Überschuss, fester Leistung oder aus. Funktioniert auch **ohne Wärmepumpe**.

> [!WARNING]
> Experimentell – Anlage beobachten, Nutzung auf eigene Gefahr.

## Heizstab vorbereiten
1. Mit dem Hotspot des Heizstabs („novolto-…“) verbinden → `http://192.168.2.1/expert`
2. `mqtt.broker_uri = mqtt://IP-von-HA:1883` eintragen
3. Benutzer/Passwort für Mosquitto eintragen
4. Heizstab neu starten

Doku des Herstellers: https://docs.novolto.de/

## Als Gerät hinzufügen
*Integration hinzufügen → EMS-ESP Manager → **Heizstab (novolto) – im Netzwerk suchen***

- Sucht den Heizstab am MQTT-Broker; optional **im Heimnetz** (Web-Konfiguration Port 80, Modbus Port 502), bis ca. 45 s.
- Alternativ Base-Topic (Standard: Seriennummer) oder Web-Adresse von Hand eintragen.
- Meldet sich der Heizstab am Broker, schlägt HA ihn auch automatisch unter **„Entdeckt“** vor.

Bedienung danach über **EMS-EHS → Heizstab** (Übersicht · Regelung · System · Logs) oder im Wärmepumpen-Panel unter *EMS-Regelung → Erweiterte Ansicht (Testmodus)*. Die Adresse `/heizstab` bleibt direkt erreichbar.

## Betriebsarten

| Betriebsart | Verhalten |
|---|---|
| **PV-Überschuss** | Leistung = Überschuss + aktuelle Heizstab-Leistung − Reserve, in **50-W-Schritten**, mit Mindestleistung und Abschaltverzögerung |
| **Feste Leistung** | konstante Leistung |
| **Aus** | Heizstab aus |

**Optional:** Freigabe-Signal (`binary_sensor` / `switch` / `input_boolean`) und **Akku-Mindestladestand**.

**Temperatur:** Maximaltemperatur und Hysterese werden in den Heizstab geschrieben – er regelt die Temperatur selbst.

## Sicherheit
Der Heizstab wird **ausgeschaltet**, wenn
- der Überschusswert fehlt oder veraltet ist,
- die Regelung ausgeschaltet wird,
- Home Assistant beendet wird,
- die Integration bzw. der Heizstab-Eintrag gelöscht wird.

Ein fehlgeschlagenes Ausschalten wird nachgeholt.

> [!TIP]
> Bei einem langsam aktualisierenden Zählersensor kann die PV-Regelung schwingen. Möglichst einen Leistungswert mit kurzem Intervall (≤ 10 s) verwenden.
