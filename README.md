# Sonoff Smart Climate - Home Assistant Blueprint

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.10.0+-blue.svg)](https://www.home-assistant.io/) [![Blueprint](https://img.shields.io/badge/Blueprint-automation-orange.svg)](https://www.home-assistant.io/docs/automation/using_blueprints/) [![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Intelligent control of Sonoff TRVZB thermostats with external temperature sensors — Zigbee2MQTT & ZHA, multi-TRV sync, window detection, and failsafe refresh.

## Features

- **Z2M + ZHA** — auto-detects the right entities for both
- **One or many thermostats / sensors** — average temperature, synced setpoints
- **Failsafe refresh** — re-pushes before the TRVZB ~2h external-timeout
- **Fallback** — switches to the internal sensor if external sensors fail
- **Unit conversion** — °F / K → °C
- **Skip when off** — optional; avoids waking a TRV that is turned off
- **Window detection** — pauses the zone on opening and starts restoring it when the last contact closes
- **Battery-friendly** — updates only when values change (+ rare failsafe push)

## Requirements

- Home Assistant **2024.10.0+**
- Sonoff **TRVZB** (firmware 1.2.1+) via Zigbee2MQTT or ZHA
- External temperature sensor(s)
- Optional: window/door contacts

## Installation

1. **Settings** → **Automations & Scenes** → **Blueprints** → **Import Blueprint**
2. Paste:
   ```
   https://github.com/EyJunge1/ha-sonoff-smart-climate/blob/main/blueprint.yaml
   ```
3. Preview → Import

## Usage

1. Create an automation from the blueprint
2. Select thermostat(s) and temperature sensor(s)
3. Optional: enable window detection / tweak settings
4. Save & activate

Related entities (`external_temperature_*`, sensor select / ZHA switch) are found automatically.

## Examples

**Single thermostat**
```yaml
alias: Bedroom Thermostat
use_blueprint:
  path: EyJunge1/blueprint.yaml
  input:
    thermostats:
      - climate.bedroom_thermostat
    temp_sensors:
      - sensor.bedroom_temperature
```

**Zone with windows**
```yaml
alias: Living Room Zone
use_blueprint:
  path: EyJunge1/blueprint.yaml
  input:
    thermostats:
      - climate.living_room_radiator_1
      - climate.living_room_radiator_2
    temp_sensors:
      - sensor.living_room_temperature
    enable_window_detection: true
    window_sensors:
      - binary_sensor.living_room_window
```

With **Synchronize Target Temperature** enabled (default), the first active TRV in the configured order supplies the group's mode and setpoint. Opening any contact pauses heating. Once every contact reports closed, all TRVs resume together, including any individually switched off before ventilation. If all were off, they stay off. Disable synchronization to restore only previously active TRVs with their individual settings.

Use one automation per zone; no extra helpers are needed. Temporary scenes store each TRV's settings until Home Assistant reports the requested mode and setpoint (mode only if no valid setpoint was available). Offline TRVs retry on reconnection or the 30-second heartbeat without resetting already restored peers. A contact reporting `unknown` or `unavailable` blocks a pending restore.

If a TRV reconnects after its peers have resumed heating, it uses the first active restored peer's current target and mode when synchronization is enabled. Reopening a window during a partial restore also updates the group snapshot from that peer.

Update the blueprint with windows closed and heating in its normal state. By default Home Assistant clears dynamic scenes on restart or scene reload, so check the heating manually if that happens during ventilation.

For restart recovery, set **Persistent Window Memory** (`window_memory`) to a dedicated Text helper (`input_text`) per zone instead of scenes. Start empty, set minimum length 0 and maximum 255, and omit `initial` so HA restores its last value. Never share or edit it during ventilation. The encoded entity IDs and settings must fit in the helper. Invalid or oversized memory stops the run with an error before heating is paused. The helper clears after all restores are confirmed.

## FAQ

**Sensor unavailable?** Ignored. If all fail → internal sensor. Recovers automatically. Optional `max_sensor_age_minutes` (default `0`, disabled) also excludes stale values. Set it above your sensor's normal reporting interval. It measures the last report to HA, not when the physical measurement was taken.

**TRV drops to internal after ~2h?** Needs regular external updates. Blueprint re-pushes every 45 min by default. On Z2M, set `force_update: true` on the room sensor if HA never sees unchanged reports:

```yaml
'0xYOUR_SENSOR_IEEE':
  homeassistant:
    temperature:
      force_update: true
```

**TRV wakes from off?** Keep **Skip Updates When Thermostat Is Off** enabled (default).

**Z2M vs ZHA entities**

| | Temperature input | Mode |
|--|--|--|
| Z2M | `number.*_external_temperature_input` | `select.*_temperature_sensor_select` |
| ZHA | `number.*_external_temperature_sensor_value` | `switch.*_external_temperature_sensor` |

## How it works

1. **Window** (priority) — while open, heating is forced `off` and all other logic is blocked. HA waits up to 3 seconds for the group to switch off. A quick close with unconfirmed off reports allows another 5 seconds. Restore confirmation waits up to 3 seconds per TRV per attempt.
2. **Average** — valid external temps (°F/K converted), ignore TRV’s own sensor
3. **Mode + push** — external/internal (Z2M options or ZHA switch), write average
4. **Sync** — on dial change, match setpoints across TRVs. Runs are queued. If another active setpoint changed while waiting, the older run skips synchronization rather than overwriting the newer input.

Triggers: `interval` (30s), `ha_start`, `sensor_change`, `target_temp_change`, `thermostat_state`, `window_change`.

## Local checks

Run `python -m unittest -v` with PyYAML and Jinja2 installed. These tests render blueprint templates with simulated states; they do not execute Home Assistant actions or verify Zigbee delivery.

## License

MIT — see [LICENSE](LICENSE).
