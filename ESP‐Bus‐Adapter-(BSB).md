# ESP-Bus-Adapter (BSB / LPB)

Für Heizungen mit **Siemens-Albatros-Reglern** (LMS, LMU, RVS, RVA …) am BSB/LPB – z. B. **Brötje, Elco, Baxi, Atlantic, ATAG, Weishaupt, CTC** und weitere.

## Adapter
| Adapter | Hinweis |
|---|---|
| **ESPHome-Adapter** (z. B. BSB-Atom) | BSB-Atom-Firmware **ab 1.2** (API-Aktion `bsb_get`, Schalter „BSB-Bus-Mitschnitt“); Zeitprogramme und Regler-Uhr ab **2.6.0** |
| **BSB-LAN** | aus der HA-Integration „BSB-LAN“ oder direkt im Heimnetz (JSON-Schnittstelle `/JI`) |

## Einrichtung
*Integration hinzufügen → EMS-ESP Manager → **ESP-Bus-Adapter***

- **Adapter suchen:** ESPHome-Geräte mit BSB-Werten oder der Aktion `bsb_get`, BSB-LAN aus HA und auf Wunsch jedes BSB-LAN im Heimnetz (Port 80, bis ca. 30 s). Gefundene Adapter erscheinen automatisch unter „Entdeckt“.
- BSB-LAN mit Passkey: `192.168.178.88/1234`
- **ESPHome-Adapter koppeln** mit API-Schlüssel; die Suche nutzt Port 6053 (keine Fehlerkennungen). Der Schlüssel bleibt beim Firmware-Update erhalten.

## Dashboard „Hersteller EHS“
Eigenes Dashboard unter `/ems-bsb` im Stil des Bosch-Bedienfelds, Name je nach gewähltem Hersteller (z. B. **„Brötje EHS“**, „Elco EHS“). Hersteller wählbar unter *EMS-Regelung → ESP-Bus-Adapter → Hersteller*.

- Kacheln: Wärmeerzeuger, Heizkreis 1/2, Trinkwasser, Solar, ESP-Bus-Adapter
- Menü **Übersicht · Werte · System · Bus · Logs**
- Tabellenansicht (Einstellungen, Messwerte, Info & Log) über „Wärmeerzeuger“
- [Kessel-Auswertung](/Sascha883/EMS-ESP-Manager/wiki/WP%E2%80%90Auswertung) unter System

## Funktionen
- **Regler-Erkennung:** 6224 Geräte-Identifikation, 6225 Gerätefamilie, 6226 Gerätevariante, Zuordnung der Baureihe.
- **Eigene Parametertabelle** (rund 90 Bedien-, Status- und Diagnosewerte, mit Ausweich-IDs je Gerätefamilie) und **Parameter-Scan**.
- **ID-Suchlauf und Anlernen:** fragt ganze ID-Bereiche ab bzw. sammelt unbekannte IDs vom Bus; der Datentyp wird vorgeschlagen, der Wert wird benannt und gilt danach wie die Tabelle (auch als Sensor).
- **Favoriten + Bus-Abfrage** (von Hand einschalten) → Sensoren im Gerät „ESP-Bus-Adapter“.
- **Bus-Mitschnitt & Log** (von Hand einschalten): alle Telegramme dekodiert, Bus-Teilnehmer, Filter, Kopieren/Herunterladen. Nach jedem HA-Neustart aus.
- **Schreiben:** bei BSB-LAN direkt (`/JS`), beim ESPHome-Adapter über dessen Entitäten.

### Zeitprogramme & Regler-Uhr (ab v1.20)
- Zeitprogramme **Heizkreis 1/2/3 und Trinkwasser** als Wochenübersicht mit Tagesbalken.
- Tag antippen → bis zu **3 Phasen** in 10-min-Schritten, übernehmen für den Tag, **Mo–Fr**, **Sa–So** oder **alle Tage**.
- Zu finden: Heizkreis → Mehr… → Programmzeiten · Trinkwasser → Mehr… → Programmzeiten · ≡ Menü → Zeitprogramme.
- **Regler-Uhr:** Datum und Uhrzeit des Reglers, Abweichung zu HA, „Uhr jetzt stellen“, Schalter **„Automatisch stellen“** (ab 1 min Abweichung, max. 1× pro Stunde).
- ESPHome-Adapter ab Firmware 2.6.0; BSB-LAN über die Parameter 0, 501 ff., 521 ff., 541 ff., 561 ff. (ungetestet).

### Firmware-Update über WLAN (ab v1.17)
*ESP-Bus-Adapter → Adapter → Firmware des Adapters*: eine `firmware.ota.bin` aus dem ESPHome Builder hochladen und installieren – mit Prüfung (OTA-Format, Gerätename, API-Schlüssel), Fortschritt und Versionskontrolle nach dem Neustart.
