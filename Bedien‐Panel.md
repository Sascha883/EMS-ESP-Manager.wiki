# Bedien-Panel (Bosch EHS / Samsung EHS)

Eigene Touch-Oberfläche im Stil eines Wärmepumpen-Bedienteils – als Eintrag in der Seitenleiste oder als [Kiosk-Adresse](/Sascha883/EMS-ESP-Manager/wiki/Wand%E2%80%90Tablet-und-Kiosk) für ein Wand-Tablet. Bosch und Samsung nutzen dasselbe Panel mit derselben Menüführung; Samsung in eigenen Farben (hell, Samsung-Blau). Menüpunkte ohne Gegenstück beim jeweiligen Hersteller werden automatisch ausgeblendet.

| Startseite | Heizen |
|:---:|:---:|
| <img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-start.png" width="380"> | <img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-heizen.png" width="380"> |
| **Warmwasser** | **Systemübersicht** |
| <img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-warmwasser.png" width="380"> | <img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-system.png" width="380"> |

## Heizen
- Betriebsart **Aus / Auto / Manuell**, Wunschtemperatur per Rolle.
- **Heizkurve** mit Soll- und Ist-Linie, Vorlauf-Soll und aktuelles Niveau (Heizen/Absenken) auf der Heizkreis-Kachel.
- Sommer-/Winterumschaltung; Kühlfunktionen ein-/ausblendbar.

## Warmwasser
- Betriebsart, **Extra-Warmwasser**, Start-/Stopptemperaturen.
- **Verlauf der Warmwassertemperatur** (Soll/Ist, heute) aus dem HA-Verlauf.

## Programmzeiten
- Heizkreis 1 und Warmwasser **lesen und schreiben** (Telegramme `0x02C3` und `0x02FF` – kennt EMS-ESP selbst nicht).
- Geschrieben wird immer das komplette Wochenprogramm, genau wie am Display.
- Das aktuelle Niveau wird aus den gelesenen Programmzeiten ermittelt (EMS-ESP meldet es beim UI 800 teils falsch).

| Programmzeiten Warmwasser | Heizkurve |
|:---:|:---:|
| <img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-schaltzeiten.png" width="380"> | <img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-heizkurve.png" width="380"> |

## Energie
- **Energie Monitoring** mit Tageswerten („Heute“) und Gesamtwerten, Anteil Umweltwärme und **Arbeitszahl**.
- *Mehr… → Energie – Details*: **Woche · Monat · Jahr** (Ring, Register, Blättern, Vergleich zum Vorzeitraum) aus der HA-Langzeitstatistik.
- Zähler in Wh oder MWh werden korrekt in kWh umgerechnet.

<img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-energie.png" width="380">

## Service
- **Diagnose** und **Übersicht Kältekreislauf** (Temperaturen, Drücke, Kompressor, Ventilator, Expansionsventile – umschaltbar auf Bosch-Bezeichnungen).
- **Geräte am EMS-Bus** mit Softwarestand, Bus-ID und Produkt-ID (*Service → Info*).
- **Störung und Wartungsmeldung zurücksetzen** direkt im Panel.
- **Externer Eingang** – siehe [Erweiterte Ansicht (Testmodus)](/Sascha883/EMS-ESP-Manager/wiki/Erweiterte-Ansicht-%28Testmodus%29).

<img src="https://github.com/Sascha883/EMS-ESP-Manager/raw/HEAD/docs/images/panel-kaeltekreis.png" width="380">

## EMS-Regelung
Menüpunkt im Panel für die Regelfunktionen, die in Home Assistant laufen – siehe [EMS-Regelung](/Sascha883/EMS-ESP-Manager/wiki/EMS%E2%80%90Regelung).

## Einstellungen / System
- **Internet**: Verbindungsstatus (`Verbunden (ws)` / `Demo`).
- **Fachbetrieb**: Kontakt aus *Konfigurieren*.
- Versionen von Manager und Panel.
