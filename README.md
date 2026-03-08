# NSPanel HA Blueprint - Auto-Update

Home Assistant Package zur automatischen Aktualisierung von [Sonoff NSPanels](https://sonoff.tech/product/central-control-panel/nspanel/) mit der [Blackymas NSPanel HA Blueprint](https://github.com/Blackymas/NSPanel_HA_Blueprint).

Automatisiert die drei manuellen Update-Schritte:

1. **ESPHome Firmware** - OTA-Update, sequentiell pro Panel
2. **Blueprint** - Download von GitHub + Automations-Reload
3. **TFT Display** - Upload, sequentiell pro Panel

## Voraussetzungen

- Home Assistant 2024.1+
- ESPHome Integration mit NSPanels
- [Blackymas NSPanel HA Blueprint](https://github.com/Blackymas/NSPanel_HA_Blueprint) installiert
- SSH-Zugang zum HA-Server (zur Pfad-Verifizierung)

## Installation

### 1. Datei kopieren

Kopiere `packages/nspanel_update.yaml` nach `/config/packages/` auf deinem Home Assistant Server.

```bash
# Per SCP:
scp packages/nspanel_update.yaml root@homeassistant.local:/config/packages/

# Oder manuell per File Editor Add-on
```

### 2. configuration.yaml erweitern

Fuege folgendes zu deiner `configuration.yaml` hinzu:

```yaml
homeassistant:
  packages:
    nspanel_update: !include packages/nspanel_update.yaml
```

Falls du bereits einen `homeassistant:`-Block hast, ergaenze nur die `packages:`-Zeilen darunter.

### 3. Blueprint-Pfad verifizieren

Pruefe per SSH oder File Editor, dass die Blueprint-Datei unter folgendem Pfad liegt:

```
/config/blueprints/automation/Blackymas/nspanel_blueprint.yaml
```

Falls der Pfad abweicht, passe die `shell_command` in `nspanel_update.yaml` (Zeile 92-95) entsprechend an.

### 4. Entity-IDs pruefen

Oeffne **Developer Tools > States** und verifiziere fuer jedes NSPanel:

| Was | Entity-Muster | Beispiel |
|-----|---------------|----------|
| Firmware-Update | `update.<name>_firmware` | `update.nspanelwz_firmware` |
| TFT-Update | `button.<name>_update_tft_display` | `button.nspanelwz_update_tft_display` |

Der `<name>` ist der Geraetename, den du in ESPHome vergeben hast.

> **Hinweis:** Falls das TFT-Update bei dir ein `switch` statt `button` ist, aendere in `nspanel_update.yaml` Zeile 194 `button.` zu `switch.` und Zeile 201 `button.press` zu `switch.turn_on`.

### 5. Home Assistant neu starten

**Settings > System > Restart** - ein YAML-Neuladen reicht nicht, da `input_*`, `rest` und `shell_command` nur beim Systemstart geladen werden.

### 6. Geraete konfigurieren

Nach dem Neustart:

1. Oeffne **Developer Tools > States**
2. Suche `input_text.nspanel_device_list` und setze den Wert auf deine Geraetenamen (komma-getrennt):
   ```
   nspanelazl,nspanelb,nspanelsz,nspanelwz
   ```
3. Suche `input_boolean.nspanel_auto_update_enabled` und setze ihn auf `on`

### 7. Einzeln testen

Teste jedes Script einzeln ueber **Developer Tools > Services**:

```yaml
# Blueprint-Download testen (ungefaehrlich):
service: script.nspanel_update_blueprint

# Firmware-Update testen (nur wenn Update verfuegbar):
service: script.nspanel_update_firmware_all

# TFT-Update testen (dauert 10-20 Min. pro Panel):
service: script.nspanel_update_tft_all
```

## Nutzung

### Automatischer Betrieb

Die Automation laeuft **jeden Sonntag um 03:00** und prueft:
- Ist der Master-Schalter (`input_boolean.nspanel_auto_update_enabled`) aktiv?
- Ist ein Firmware-Update fuer mindestens ein Panel verfuegbar?

Falls ja, werden alle drei Phasen nacheinander ausgefuehrt.

### Manuell ausloesen

Ueber **Developer Tools > Events**:

```
Event Type: nspanel_force_update
```

Dies startet den kompletten Update-Zyklus sofort (unabhaengig von Wochentag und ohne Version-Check).

### Konfigurierbare Parameter

| Entity | Beschreibung | Standard |
|--------|-------------|----------|
| `input_boolean.nspanel_auto_update_enabled` | Master-Schalter | `off` |
| `input_text.nspanel_device_list` | Komma-getrennte Geraetenamen | leer |
| `input_number.nspanel_tft_update_timeout` | TFT-Update Timeout pro Panel | 20 Min. |

## Update-Ablauf

```
Trigger (zeitgesteuert oder manuell)
  |
  v
Pruefung: Master-Schalter an? Update verfuegbar?
  |
  v
Phase 1: Firmware (sequentiell pro Panel)
  Fuer jedes Panel:
    -> update.install
    -> Warten bis abgeschlossen (max 10 Min.)
    -> Warten auf Reboot (max 5 Min.)
    -> 30s Settle-Time
  |
  v  (2 Min. Pause)
Phase 2: Blueprint
  -> Download von GitHub
  -> automation.reload
  |
  v  (1 Min. Pause)
Phase 3: TFT Display (sequentiell pro Panel)
  Fuer jedes Panel:
    -> button.press (TFT-Update starten)
    -> Warten bis abgeschlossen (konfigurierbarer Timeout)
    -> 1 Min. Settle-Time
  |
  v
Fertig-Benachrichtigung
```

## Fehlerverhalten

| Szenario | Verhalten |
|----------|-----------|
| Firmware-OTA Timeout | Panel wird uebersprungen, naechstes Panel folgt |
| Blueprint-Download fehlgeschlagen | Fehler-Notification, TFT-Phase laeuft trotzdem |
| TFT-Upload Timeout | Panel wird uebersprungen, naechstes Panel folgt |
| GitHub API nicht erreichbar | Sensor bleibt `unknown`, kein Update ausgeloest |
| Automation laeuft bereits | `mode: single` verhindert Doppelausfuehrung |

## Einschraenkungen

- **Kein Rollback**: Bei fehlgeschlagenem Update ist manuelles Eingreifen noetig
- **Versions-Skew**: Falls Firmware aktualisiert wird aber TFT fehlschlaegt, kann es zu Warnungen kommen bis das TFT-Update nachgeholt wird
- **GitHub Rate Limit**: Der REST-Sensor pollt 4x taeglich (alle 6h), weit unter dem Limit von 60 Anfragen/Stunde

## Dateistruktur

```
ha-automate/
  README.md                         # Diese Datei
  packages/
    nspanel_update.yaml             # HA Package (alles in einer Datei)
```

## Lizenz

MIT
