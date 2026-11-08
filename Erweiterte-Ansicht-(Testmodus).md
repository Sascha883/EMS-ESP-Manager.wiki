# Erweiterte Ansicht (Testmodus)

> [!WARNING]
> Die Funktionen auf dieser Seite sind **experimentell** und greifen **aktiv in die Regelung der Wärmepumpe** ein. Anlage beobachten, Nutzung auf eigene Gefahr. Die §14a-Dimmung durch den Netzbetreiber läuft weiterhin über die Steuerbox am Klemmeneingang – der Manager ersetzt sie nicht.

**Panel → EMS-Regelung → Erweiterte Ansicht (Testmodus).** Vor dem Öffnen erscheint ein Hinweis, der einmal je Sitzung bestätigt werden muss. Hier liegen:
- [Leistungsbegrenzung (Dimmung)](#leistungsbegrenzung-dimmung)
- [Externe Eingänge 1–4](#externe-eingänge-14)
- [Funktion anlernen](#funktion-anlernen)
- [Dimm-Testprogramm](#dimm-testprogramm)
- Heizstab → siehe [Heizstab (novolto)](/Sascha883/EMS-ESP-Manager/wiki/Heizstab-%28novolto%29)

Gilt für Bosch/Buderus-Wärmepumpen am EMS-Bus (entwickelt an einer CS5800i mit UI 800).

---

## Leistungsbegrenzung (Dimmung)

Die Wärmepumpe wird über den EMS-Bus gedimmt – **ohne Relais**.

| Weg | Prinzip |
|---|---|
| **Weg A** | Ein **externer Eingang** (am UI 800 auf Leistungsbegrenzung/EVU eingestellt, unbeschaltet) wird per Software umgeschaltet: EMS-ESP `hpinNopt`, Invertier-Bit. Dimmung **an = invertiert Ja**, **aus = Nein**. Ein dauerhaft invertierter Eingang wird abgelehnt. |
| **Weg B** | Leistungsgrenze direkt in W über EMS-ESP `hppowerlimit` – nur, wenn die Wärmepumpe den Wert beantwortet. Ist er nicht lesbar, wird nichts geschrieben. |

**Auslösen:** manuell, über einen Auslöser (`binary_sensor` / `switch` / `input_boolean`) und mit automatischem Ende.

**Funktionstest** mit Protokoll: Werte, Rohtelegramme `0x486` / `0x484` / `0x4A7`, Schreib- und Rücklesetest, Kompressorleistung. Weg A misst erst inaktiv (30 s), dann aktiv, und erkennt „Kompressor aus = Sperre“. Anzeige im Panel, Kopieren/Herunterladen.

---

## Externe Eingänge 1–4

**Service → Externer Eingang.** Die Funktion jedes Eingangs direkt aus dem Panel einstellen – wie am UI 800:

- EVU-Sperrzeit 1–3
- Kompressor / Zuheizer / Heizen / Kühlen / Warmwasser sperren
- PV (Smart Grid), Überhitzungsschutz, Druckwächter
- Logik invertieren
- Begrenzungswert (Eingang 1 und 4)

Das Menü je Eingang zeigt zuerst die Punkte, die auch das UI 800 anbietet; der Rest liegt in der Expertenansicht. Geschrieben wird über EMS-ESP `hpinNopt` (1 Byte je Menüpunkt im Telegramm `0x486`). **„Übernommen“** erscheint erst, wenn die Wärmepumpe die Änderung auf dem Bus bestätigt hat.

**Funktionen testen:** schaltet jede Funktion um → wartet auf die Bestätigung → stellt nach 3 s zurück. Protokoll mit Rohtelegrammen.

---

## Funktion anlernen

**Service → Externer Eingang → Funktion anlernen.** Schneidet den EMS-Bus mit, während du die Funktion **am UI 800** änderst:

Ausgangszustand → 30 s Ruhephase → Anlernfenster → Endzustand

Angezeigt werden neue Schreibzugriffe des UI 800 und geänderte Bytes, bei `0x486` mit Zuordnung „Eingang n: Funktion“. **Schreibt nichts in die Wärmepumpe.**

---

## Dimm-Testprogramm

**Leistungsbegrenzung → Dimm-Testprogramm.** Probiert an einem freien Eingang (Standard: Eingang 2) die Eingangsfunktionen nacheinander aus und wertet die Kompressorleistung aus.

**Ablauf je Schritt**
1. Warten, bis der Kompressor läuft (≥ 300 W)
2. Grundlast messen (60 s)
3. Funktion setzen, Eingang aktiv (invertiert) für 5 min
4. Zurückstellen, Erholung bis ≥ 70 % der Grundlast (max. 15 min)

**Einstellbar:** zu prüfende Funktionen (EVU 1–3, Kompressor, Heizen, Warmwasser, PV, Begrenzungswert; Standard EVU 1–3 + Kompressor + Heizen) und die **Leistungsverringerung während des Tests** (`power_reduction`, Standard 30 %).

**Ergebnis je Schritt:** *gedimmt* (≥ 15 % weniger) / *gesperrt* / *keine Reaktion* – mit Empfehlung.

**Sicherheit**
- Abbrechen jederzeit möglich.
- Rückstellung auch nach einem HA-Neustart; nicht bestätigte Bits werden alle 30 s erneut geschrieben (max. ca. 1 h).
- Während des Tests sind „Dimmung ein/aus“ und das Schalten der Eingänge gesperrt.
- Beim Löschen der Integration werden Dimmung und Test-Rücksetzungen zurückgenommen.

### Bisherige Erkenntnisse (CS5800i / UI 800)
- Je Eingang nimmt die Wärmepumpe nur die Funktionen an, die das UI 800 für diesen Eingang anbietet.
- **EVU-Sperrzeit 1** und **Heizbetrieb sperren** wirken als **harte Sperre** (Kompressor aus nach 20–80 s, Wiederanlauf nach ca. 7,5 min) – auch mit eingestellter Leistungsverringerung.
- Der **PV-Eingang hebt die Leistung an** und eignet sich nicht zum Dimmen.
- Eine echte Dimmung über eine Eingangsfunktion wurde bisher nicht gefunden.

Ergebnisse von anderen Anlagen sind willkommen – bitte als [Issue](https://github.com/Sascha883/EMS-ESP-Manager/issues) mit dem Protokoll des Testprogramms.
