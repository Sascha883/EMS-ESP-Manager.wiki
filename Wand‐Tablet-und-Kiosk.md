# Wand-Tablet und Kiosk

Das Panel lässt sich ohne HA-Anmeldung auf einem Wand-Tablet öffnen (z. B. Safari oder Fully Kiosk). Dazu braucht es einen **langlebigen Zugriffstoken aus Home Assistant**. Die Integration legt diesen Token **nicht** selbst an – er ist deine Freigabe, dass das Panel auf HA zugreifen darf.

## Einrichten

1. In HA unten links auf das **Profil** → Reiter **Sicherheit** → **Langlebige Zugriffstoken** → **Token erstellen** (Name z. B. „Bosch-Panel“).
2. Den angezeigten **langen Text** kopieren (beginnt mit `eyJ…`, wird nur einmal angezeigt) – nicht den Namen.
3. **Einstellungen → Geräte & Dienste → EMS-ESP Manager → Konfigurieren** → Bereich *Wandtablet / Zugriff von außen* → Feld **„Langlebiger Zugriffstoken aus HA“** einfügen → **Absenden**. Der Token wird beim Speichern geprüft; ungültige oder kurzlebige Token werden mit Hinweis abgelehnt.
4. **Konfigurieren** erneut öffnen und die **Kiosk-Adresse** kopieren.
5. Adresse auf dem Tablet öffnen. Im Panel unter **Einstellungen → Internet** sollte **„Verbunden (ws)“** stehen.

Die Kiosk-Adresse hat die Form `http://homeassistant.local:8123/api/ems_esp_manager/panel?key=…` (bei Samsung zusätzlich `&vendor=samsung`).

> [!IMPORTANT]
> **„Neuen Kiosk-Schlüssel erzeugen“** erstellt **keinen** Token, sondern nur einen neuen geheimen Teil der Kiosk-Adresse (`?key=…`) – z. B. wenn ein Tablet verloren ging. Danach die neue Adresse kopieren. Die Kiosk-Adresse nur auf eigenen Geräten verwenden.

Die Kiosk-Adresse verwendet immer den Token aus **Konfigurieren**; ist dieser ungültig, versucht das Panel zusätzlich den Token aus seinen eigenen Einstellungen.

## Fehler „WebSocket: Token ungültig“ / Status „Demo“

Home Assistant ist erreichbar, lehnt den Token aber ab → Schritte 1–4 mit einem neuen Token wiederholen.

Test im Netzwerk:
```bash
curl -H "Authorization: Bearer DEIN_TOKEN" http://homeassistant.local:8123/api/
```
Erwartet: `{"message":"API running."}`
