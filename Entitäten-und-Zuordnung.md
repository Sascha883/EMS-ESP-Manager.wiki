# Entitäten und Zuordnung

## Entitäten des Managers (Gerät „EMS-ESP“)

Zusätzlich zu den Werten, die EMS-ESP selbst per MQTT-Discovery anlegt, legt der Manager je Gateway diese Entitäten an:

| Typ | Entität |
|---|---|
| **Sensor** | Systemzustand · Installierte Firmware · Neueste Firmware · Update-Fortschritt · Hardware · EMS-Bus · Anzahl EMS-Geräte · Netzwerkanschluss · WLAN-Signal · Laufzeit seit Neustart · Freier Speicher · Bus-Log · Erkannte Anlage |
| **Binärsensor** | Firmware-Status (Update verfügbar) |
| **Taste** | EMS-ESP neu starten · Alle Werte neu abrufen · Updates prüfen · Update installieren · Version installieren · Log leeren · Gateway-Sensoren anlegen |
| **Auswahl** | Version auswählen · Bus-Mitschnitt · Log-Level · Tx-Modus (Senden) · Sprache der EMS-ESP-Werte |
| **Schalter** | Analogsensoren |

Damit lassen sich z. B. Firmware-Updates oder ein Neustart des Gateways auch in eigenen Automationen nutzen.

## Automatische Zuordnung

Das Panel findet die passenden Entitäten automatisch – egal, welches **Entity-ID-Format** im EMS-ESP eingestellt ist:

| Format im EMS-ESP | Beispiel |
|---|---|
| Einzelinstanz, MQTT-Namen (Standard) | `sensor.thermostat_hc1_summermode` |
| Mehrfachinstanzen | `sensor.ems_esp_thermostat_hc1_summermode` |
| Langnamen (v3.4) | `sensor.thermostat_hc1_summer_mode` |
| v3.5 / 3.6-kompatibel (Warmwasser) | `sensor.boiler_wwcurtemp` |
| In HA umbenannt / nach Gerät benannt | `sensor.warmepumpe_summer_mode` |

- Jede Zuordnung wird auf **Lesen/Schreiben** geprüft.
- **Fehlende Werte** lassen sich mit einem Klick in HA anlegen.
- Beim **UI 800** liefert EMS-ESP 3.8.x einige Werte (Sommer-/Winterumschaltung, Heizbetrieb bis, Kühlstart, Verzögerungen) nur für die ganze Anlage statt pro Heizkreis – das Panel nutzt dann automatisch diese Werte.
- Die geänderte Betriebsart aus EMS-ESP 3.9-dev (Sommer/Auto/Winter) wird unterstützt.
- Mehrere EMS-ESP-Gateways werden getrennt geführt (eigener Zwischenspeicher und eigene angelegte Werte je Gateway).

## Eigene Zuordnung

**EMS-EHS → Bosch → System → Zuordnung** (Samsung: Reiter Samsung → System). Die Panel-Felder sind gruppiert nach Heizung, Warmwasser, Wärmepumpe und Energie. **Eigene Zuordnungen haben immer Vorrang** und bleiben bei Updates erhalten.

<img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-zuordnung.png" width="480">
