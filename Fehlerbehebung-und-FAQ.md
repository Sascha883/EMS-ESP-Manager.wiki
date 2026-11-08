# Fehlerbehebung und FAQ

### Panel zeigt nach einem Update noch die alte Version
Browser-Cache leeren bzw. **Strg + F5**. Auf Tablets die App/Seite einmal komplett schließen. Die Panel-Version steht unter *EMS-EHS → System & Panel*.

### Panel zeigt „Demo“ oder „WebSocket: Token ungültig“
Der langlebige Zugriffstoken fehlt oder ist ungültig → [Wand-Tablet und Kiosk](/Sascha883/EMS-ESP-Manager/wiki/Wand%E2%80%90Tablet-und-Kiosk).

### Werte fehlen im Panel („n. v.“)
1. Prüfen, ob EMS-ESP mit aktivierter **HA-Discovery** an MQTT angebunden ist.
2. *EMS-EHS → Bosch → System → Zuordnung* öffnen – fehlende Werte lassen sich dort mit einem Klick anlegen oder von Hand zuordnen.
3. *Übersicht → Werkzeuge → Werte neu laden*.

### „EMS-ESP nicht erreichbar“ / „Benutzer hat keine Admin-Rechte“
IP-Adresse prüfen; der Benutzer muss im EMS-ESP **Admin** sein. Zugangsdaten ändern über *Geräte & Dienste → EMS-ESP Manager → ⋮ → Neu konfigurieren*.

### Bus-Status „Sendefehler“, Regler nicht erkannt
Tx-Modus fest auf **EMS+** stellen, siehe [Hinweise aus der Praxis](/Sascha883/EMS-ESP-Manager/wiki/Hinweise-aus-der-Praxis).

### Datenbank wächst stark
Seit v1.22.4 schreibt der Sensor „Bus-Log“ nur bei Zustandsänderung, und alle Log-Aufzeichnungen sind nach einem HA-Neustart aus. Laufende Aufzeichnungen zeigt *EMS-EHS → System & Panel* an – dort ausschalten.

### WP-Auswertung ist leer
Recorder muss aktiv sein und die Werte im Verlauf speichern. Bei Bosch erscheint die Auswertung nur mit Wärmepumpe am EMS-Bus.

### Wärmepumpe bleibt nach einem Test gesperrt
Der Manager stellt Test-Änderungen auch nach einem Neustart zurück und wiederholt nicht bestätigte Bits. Prüfen unter *Service → Externer Eingang*, ob ein Eingang noch invertiert ist; im Zweifel am UI 800 kontrollieren.

---

## Fehler melden

Bitte ein [Issue](https://github.com/Sascha883/EMS-ESP-Manager/issues) anlegen mit:

- Version des EMS-ESP Managers und von EMS-ESP
- Regler / Wärmepumpe (z. B. UI 800, CS5800i)
- Screenshot der betroffenen Seite
- Bei fehlenden Werten: Ausgabe dieser Vorlage (*Entwicklerwerkzeuge → Template*):
  ```
  {{ integration_entities('mqtt') | select('search', 'thermostat|boiler') | list }}
  ```
- Bei Bus-Themen: Download aus **Bus-Log** (enthält Manager-Version und Geräteliste)
- Bei Leistungsbegrenzung / Eingängen: Protokoll des Funktionstests bzw. Dimm-Testprogramms
