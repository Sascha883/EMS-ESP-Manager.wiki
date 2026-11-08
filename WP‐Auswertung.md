# WP-Auswertung (mit PDF-Bericht)

Bewertet die Wärmepumpe (bzw. bei Brötje den Heizkessel) aus dem **Verlauf von Home Assistant** – ohne zusätzliche Hardware, ohne Cloud. Die Auswertung läuft komplett im Browser.

## Wo zu finden

| Hersteller | Ort |
|---|---|
| **Bosch** | EMS-EHS → Bosch → **System → WP-Auswertung** (nur mit Wärmepumpe am EMS-Bus) |
| **Samsung** | EMS-EHS → Samsung → System |
| **Brötje** | `„Hersteller“ EHS` → System (als **Kessel-Auswertung**) |

## Zeitraum
**24 h** (Vorauswahl), **7 Tage** oder **30 Tage**. Voraussetzung: Recorder aktiv und die Werte sind im Verlauf vorhanden.

## Was ausgewertet wird

**Wärmepumpe (Bosch, Samsung)**
- Taktung: Verdichterstarts, Laufzeit je Start, Kurzläufe, **Taktung je Außentemperatur**
- Abschaltgründe, Abtauungen
- Kältekreis, Spreizung, Durchfluss
- Arbeitszahl, Zuheizer-Anteil
- Störungscodes

**Heizkessel (Brötje / BSB)**
- Brennerstarts und -laufzeiten, Modulation
- Trinkwasserladungen
- Solar

## Bewertung
Jeder Punkt wird mit **OK / Prüfen / Kritisch** bewertet, mit Hinweisen zur Fehlersuche und Optimierung.

Zusätzlich listet der Bericht alle **Einstellwerte** der Anlage mit Hinweisen und zeigt **Änderungen im Zeitraum** – praktisch, um zu sehen, ob eine Änderung der Einstellung etwas gebracht hat.

## Download
- **PDF** (A4, im Browser erzeugt, ohne fremde Bibliotheken) – z. B. für den Fachbetrieb
- **CSV** mit den Rohdaten

> [!NOTE]
> Die Bewertung ist eine Hilfe zur Einschätzung und ersetzt keine Prüfung durch einen Fachbetrieb.
