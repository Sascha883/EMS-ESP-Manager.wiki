# Hinweise aus der Praxis (Bosch CS5800i / UI 800)

Erfahrungen aus Entwicklung und Betrieb an einer Bosch Compress CS5800i mit UI 800 und EMS-ESP 3.8.x.

### Tx-Modus nicht auf „Auto“ lassen
Ab EMS-ESP 3.8.2 ist „Auto“ Standard. Bei der CS5800i wählte die Automatik nach einem Neustart teils falsch (Bus-Status „Sendefehler“, Regler nicht erkannt). Fest **EMS+** (oder EMS) funktioniert. Einstellbar unter *EMS-EHS → Bosch → Logs* oder über die Auswahl „Tx-Modus (Senden)“.

### Warmwasser Start-/Stopptemperatur
Die Wärmepumpe erzwingt **Stopp ≥ Start + 6 K** (Komfort) bzw. **+ 7 K** (Eco, Eco+) und hebt zu kleine Werte **ohne Meldung** an. Beim Absenken zuerst die **Start-**, dann die **Stopptemperatur** ändern.

### „Temp.-diff. für Beladung“
`comfdiff` / `ecodiff` / `ecoplusdiff` ist das **Ladedelta** (Vorlauf über Warmwassertemperatur), nicht der Abstand zwischen Start und Stopp.

### Programmzeiten
Der Regler beantwortet Leseanfragen nur in seinen 24-Byte-Blöcken; geschrieben wird immer das **komplette Wochenprogramm** – genau wie es das Display macht.

### Aktuelles Niveau (Heizen/Absenken)
EMS-ESP meldet es beim UI 800 teils falsch. Das Panel ermittelt es deshalb aus den gelesenen Programmzeiten.

### Uhrzeit
Hat das Gateway keinen Internetzugang, läuft die EMS-ESP-Uhr weg. Unter *EMS-EHS → Bosch → System → Uhrzeit* lässt sie sich von Home Assistant übernehmen.

### Externe Eingänge
Je Eingang nimmt die Wärmepumpe nur die Funktionen an, die auch das UI 800 für diesen Eingang anbietet. Details und Testergebnisse: [Erweiterte Ansicht (Testmodus)](/Sascha883/EMS-ESP-Manager/wiki/Erweiterte-Ansicht-%28Testmodus%29).
