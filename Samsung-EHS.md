# Samsung EHS

Für Samsung-EHS-Wärmepumpen (Mono/Split) mit RS485-Adapter und der HACS-Integration [EHS Sentinel](https://github.com/echoDaveD/EHS-Sentinel).

## Voraussetzungen
- EHS Sentinel installiert und verbunden, für Einstellungen im **Steuermodus**.
- Einrichtung: *Integration hinzufügen → EMS-ESP Manager → **Samsung EHS (EHS Sentinel)*** → bestätigen.
- Die frühere Integration „Samsung EHS Panel“ wird ersetzt und kann danach entfernt werden.

## Panel „Samsung EHS“
**Gleiches Panel wie bei Bosch**, Farben nach dem Samsung-Bedienteil (hell, Samsung-Blau), eigener Seitenleisten-Eintrag `/samsung-ehs`.

- Startseite mit **Zone** (Verschiebung der Heizkurve, Ein/Aus) und **Warmwasser** (Eco / Standard / Power, Solltemperatur)
- Systemübersicht, **Energie** mit Arbeitszahl (Tageswerte aus den EHS-Sentinel-Tageszählern)
- **Extra-Warmwasser** über „Forced DHW“, Dauer aus FSV 3052
- **Heizkurve** nach dem Samsung-Wassergesetz (FSV 2011/2012/2021/2022, Min/Max 1031/1032)

### Servicemenü → Anlageneinstellungen
Alle wichtigen **FSV-Werte**:

| FSV | Bereich |
|---|---|
| 10xx | Grenzwerte |
| 20xx | Heizkurve |
| 30xx | Warmwasser |
| 40xx | Heizung & Zuheizer |
| 50xx | PV / Smart Grid / Outing |

Dazu Betrieb: Flüstermodus, Zone 2, Leistungsbegrenzung.

### Diagnose
- Monitorwerte (Hydraulik, Verdichter, Drücke, Abtauung), Fehlercodes
- **Verbindung & Protokoll** von EHS Sentinel: Verbindungsstatus, Paketzähler, Neu verbinden, Protokoll mit Filter, Paket-Log

## Reiter „Samsung“ auf der Seite EMS-EHS
Menü **Übersicht · Werte · System · Bus · Logs**:
- **Übersicht** – EHS Sentinel, Wärmepumpe, Fachbetrieb, Versionen, Kiosk
- **Werte** – Umschalter Einstellungen / Messwerte (Betrieb, FSV 10xx–50xx direkt bedienbar, Messwerte mit Suche)
- **System** – Verbindung, Zuordnung, Versionen, [WP-Auswertung](/Sascha883/EMS-ESP-Manager/wiki/WP%E2%80%90Auswertung)
- **Bus** – Paketzähler
- **Logs** – EHS-Log

## Nicht bei Samsung
- Warmwasseroptimierung (nur EMS-ESP)
- Bosch-Menüpunkte ohne Samsung-Gegenstück werden automatisch ausgeblendet.

Die Heizstab-Regelung ([Heizstab (novolto)](/Sascha883/EMS-ESP-Manager/wiki/Heizstab-%28novolto%29)) ist auch bei Samsung verfügbar.
