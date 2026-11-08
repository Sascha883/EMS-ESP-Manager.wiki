# Einrichtung

## Gerät hinzufügen

**Einstellungen → Geräte & Dienste → Integration hinzufügen → „EMS-ESP Manager“.** Zuerst fragt der Assistent: **Welche Heizung?**

| Auswahl | Was passiert |
|---|---|
| **Bosch / Buderus (EMS-ESP)** | IP-Adresse oder Hostname des EMS-ESP (z. B. `192.168.178.42` oder `ems-esp.local`), Benutzer und Passwort eines **EMS-ESP-Admins** (ab Werk `admin` / `admin`). Admin-Rechte sind nötig für Firmware-Update und Neustart. Das Gateway wird per Zeroconf meist automatisch unter „Entdeckt“ vorgeschlagen. |
| **Samsung EHS (EHS Sentinel)** | Nur bestätigen – die Werte kommen aus EHS Sentinel. Siehe [Samsung EHS](/Sascha883/EMS-ESP-Manager/wiki/Samsung-EHS). |
| **Heizstab (novolto) – im Netzwerk suchen** | Sucht den Heizstab am MQTT-Broker (optional zusätzlich im Heimnetz, bis ca. 45 s). Siehe [Heizstab (novolto)](/Sascha883/EMS-ESP-Manager/wiki/Heizstab-%28novolto%29). |
| **ESP-Bus-Adapter** (Brötje, Elco, Baxi …) | Sucht ESPHome-Adapter, BSB-LAN aus der HA-Integration und auf Wunsch jedes BSB-LAN im Heimnetz. Siehe [ESP-Bus-Adapter (BSB)](/Sascha883/EMS-ESP-Manager/wiki/ESP%E2%80%90Bus%E2%80%90Adapter-%28BSB%29). |

Wer mehrere Anlagen hat, fügt die Integration mehrfach hinzu (z. B. Bosch + Samsung, oder zwei EMS-ESP-Gateways – diese werden sauber getrennt geführt).

Weitere Aktionen am Eintrag:
- **Neu konfigurieren** – IP/Benutzer/Passwort des EMS-ESP ändern.
- **Anmeldung erneuern** – erscheint automatisch, wenn die Zugangsdaten nicht mehr gültig sind.

## Konfigurieren (ein Menü für alle Geräte)

Ab v1.21 gibt es **ein** Einstellungs-Menü für alle Geräte des Managers: *Geräte & Dienste → EMS-ESP Manager → Konfigurieren*.

| Bereich | Einstellungen |
|---|---|
| **je Gerät** (Bosch, Samsung, ESP-Bus-Adapter, Heizstab – auch 2. und 3. Gerät) | Sichtbarkeit in der Seitenleiste: **alle / nur Administratoren / aus** |
| **Fachbetrieb** (für alle Geräte) | Name, Adresse, Telefon – erscheint im Panel unter *System → Fachbetrieb*. Leer lassen, wenn nicht gewünscht. |
| **Wandtablet / Zugriff von außen** (für alle Geräte) | Langlebiger Zugriffstoken aus HA, Kiosk-Adresse, neuen Kiosk-Schlüssel erzeugen. Siehe [Wand-Tablet und Kiosk](/Sascha883/EMS-ESP-Manager/wiki/Wand%E2%80%90Tablet-und-Kiosk). |

## Was danach in der Seitenleiste erscheint

| Eintrag | Adresse | Inhalt |
|---|---|---|
| **Bosch EHS** | `/bosch-ehs` | [Bedien-Panel](/Sascha883/EMS-ESP-Manager/wiki/Bedien%E2%80%90Panel) für Bosch/Buderus |
| **Samsung EHS** | `/samsung-ehs` | gleiches Panel im Samsung-Design |
| **EMS-EHS** | `/ems-ehs` | [Seite EMS-EHS](/Sascha883/EMS-ESP-Manager/wiki/Seite-EMS%E2%80%90EHS) mit den Reitern System & Panel, Bosch, Samsung, Heizstab – wird bei jedem Hersteller angelegt |
| **„Hersteller“ EHS** (z. B. Brötje EHS) | `/ems-bsb` | Dashboard für den ESP-Bus-Adapter |
| – | `/heizstab` | Heizstab-Seite (ohne eigenen Seitenleisten-Eintrag, erreichbar über EMS-EHS → Heizstab) |

Bestehende Installationen gelten nach dem Update automatisch als Bosch. Frühere Adressen (z. B. `/samsung-hmi`) leiten weiter, Lesezeichen und Kiosk-Links funktionieren also weiter.

Weiter: [Bedien-Panel](/Sascha883/EMS-ESP-Manager/wiki/Bedien%E2%80%90Panel)
