# EMS-Regelung

Regelfunktionen, die **in Home Assistant** laufen – auch wenn das Panel geschlossen ist. Im Panel unter **EMS-Regelung**.

| Funktion | Ort | Status |
|---|---|---|
| **Warmwasseroptimierung** | EMS-Regelung (direkt) | stabil, nur EMS-ESP |
| **Leistungsbegrenzung**, externe Eingänge, Dimm-Testprogramm | EMS-Regelung → *Erweiterte Ansicht (Testmodus)* | experimentell |
| **Heizstab** | EMS-Regelung → *Erweiterte Ansicht (Testmodus)* | experimentell |
| **ESP-Bus-Adapter** | nur im Brötje-Panel | – |

---

## Warmwasseroptimierung

Ist viel Sonne zu erwarten, wird der Warmwasserspeicher **einmal am Tag** höher aufgeheizt (Standard **60 °C**), damit die Wärmepumpe mit eigenem PV-Strom läuft.

### Ablauf
Einmal täglich innerhalb eines Zeitfensters wird geprüft, ob
1. die **Vorhersage** gut ist – über eine **PV-Prognose**-Entität in kWh (z. B. Forecast.Solar, Solcast) ≥ Schwelle **oder** eine **Wetter**-Entität (durchschnittliche Bewölkung im Fenster ≤ Schwelle),
2. optional der gemessene **PV-Überschuss** (W/kW) hoch genug ist,
3. der Speicher noch unter der Zieltemperatur liegt.

Dann wird die Warmwasser-Betriebsart auf **Komfort** gestellt und die Komfort-Stopptemperatur auf das Ziel angehoben. Am Ende des Fensters oder wenn der Speicher das Ziel erreicht hat, werden **Betriebsart und Stopptemperatur automatisch zurückgesetzt**.

Die Prüfung läuft alle 5 Minuten in HA. Einstellbar: Zeitfenster, Zieltemperatur, Schwellwerte, Entitäten.

> [!TIP]
> Bei der Bosch CS5800i gilt: Stopp ≥ Start + 6 K (Komfort). Siehe [Hinweise aus der Praxis](/Sascha883/EMS-ESP-Manager/wiki/Hinweise-aus-der-Praxis).

Die Warmwasseroptimierung gibt es nur für EMS-ESP (nicht für Samsung).

---

Weiter: [Erweiterte Ansicht (Testmodus)](/Sascha883/EMS-ESP-Manager/wiki/Erweiterte-Ansicht-%28Testmodus%29)
