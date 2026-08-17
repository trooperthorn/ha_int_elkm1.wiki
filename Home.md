# Elk-M1 Control Integration for Home Assistant

[![HACS Custom Repository](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/default)
[![Validate with pytest](https://github.com/trooperthorn/Ha-ELKm1/actions/workflows/test.yml/badge.svg)](https://github.com/trooperthorn/Ha-ELKm1/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A native, high-performance Home Assistant custom component for the **Elk Products M1 Gold / M1EZ8** security and automation controller. 

This integration moves complex zone counting, status aggregations, security summaries, and vocabulary translations from frontend YAML templates directly into asynchronous Python backend coordinators and sensors.

---

## Features

* **Dynamic UI-Driven Grouping:** Zone aggregation sensors (`Open Doors`, `Open Windows`, `Active Motion`) automatically query Home Assistant's Entity Registry. Reclassifying an entity via the UI's **"Show as"** dropdown immediately updates group counts without touching code or ElkRP2.
* **Direct Hardware Polling:** Zone state evaluation bypasses stale partition bitmasks by directly inspecting live physical ($1 = \text{Open}, 3 = \text{Short}$) and logical ($2 = \text{Violated}$) loop states.
* **Native Service Responses:** `elkm1.get_security_summary` returns structured JSON response payloads directly to scripts and automations for pre-arming checks and Text-to-Speech warnings.
* **Unified Device Binding:** All partition, zone, group, and diagnostic entities attach to a centralized **Elk-M1 Control Panel** device via `DeviceInfo`.
* **Hardware Voice Translation:** Decodes ASCII voice command payloads (`sw` / `dm`) from the panel and fires rich `elkm1_voice_announcement` events onto the Home Assistant bus.

---

## Directory Structure

```text
custom_components/elkm1/
├── __init__.py          # Component setup, unload logic, and custom service registrations
├── binary_sensor.py     # ElkZoneBinarySensor (per-zone live hardware states)
├── const.py             # Domain identifiers, configuration keys, and default constants
├── coordinator.py       # ElkDataUpdateCoordinator and elkm1_lib integration
├── data.py              # ElkRuntimeData dataclass
├── entity.py            # Base ElkEntity with centralized DeviceInfo binding
├── manifest.json        # Requirements, integration domain, and dependencies
├── sensor.py            # Dynamic ElkZoneGroupSensor and diagnostic metrics
└── services.yaml        # Service definitions and UI schemas for the Automation Editor
```

---

## Installation

### Manual Installation
1. Download the latest release from the repository.
2. Copy the `custom_components/elkm1` directory into your Home Assistant `<config>/custom_components/` folder.
3. Restart Home Assistant.
4. Go to **Settings > Devices & Services > Add Integration**, search for **Elk-M1**, and follow the configuration flow.

---

## Configuration & Architecture

### Live Status Evaluation Logic
Zone openness is evaluated continuously against raw hardware loops:

`Zone Open == (logical_status == 2) OR (physical_status IN [1, 3])`



### Dynamic Entity Registry Sensors (`sensor.py`)
`ElkZoneGroupSensor` automatically queries the Home Assistant `entity_registry` to discover binary sensors associated with the config entry and filters them by device class:

```python
# sensor.py setup registration
entities = [
    ElkPanelTemperatureSensor(coordinator, config_entry, "panel_temperature"),
    ElkPanelCommunicationStatusSensor(coordinator, config_entry, "panel_comm_status"),
    ElkLastUserSensor(coordinator, config_entry, "last_user"),
    
    # Dynamically aggregates entities where device_class or "Show as" == "window"
    ElkZoneGroupSensor(
        coordinator, config_entry, "windows_count", "Open Windows", 
        "mdi:window-closed", "window"
    ),
    
    # Dynamically aggregates entities where device_class or "Show as" == "door"
    ElkZoneGroupSensor(
        coordinator, config_entry, "doors_count", "Open Doors", 
        "mdi:door-closed", "door"
    ),
]
```

#### Exposed Sensor Attributes
| Entity ID | State | `open_entities` Attribute |
|---|---|---|
| `sensor.open_doors` | `1` | `"Back Door"` |
| `sensor.open_windows` | `2` | `"Main Bedroom Window, Office Window"` |
| `sensor.active_motion` | `0` | `"None"` |

---

## Services Reference

All actions support the Home Assistant UI Visual Editor via `services.yaml`.

| Service | Parameters | Description | Returns Response Data |
|---|---|---|:---:|
| `elkm1.get_security_summary` | *None* | Returns live partition readiness and open zone lists. | **Yes** |
| `elkm1.arm_away` | `code` *(int)* | Arms the partition in Away mode. | No |
| `elkm1.arm_stay` | `code` *(int)* | Arms the partition in Stay mode. | No |
| `elkm1.arm_night` | `code` *(int)* | Arms the partition in Night/Instant mode. | No |
| `elkm1.disarm` | `code` *(int)* | Disarms the partition. | No |
| `elkm1.bypass_zone` | `zone_number`, `code` | Bypasses a specific zone. | No |
| `elkm1.unbypass_zone` | `zone_number`, `code` | Unbypasses a specific zone. | No |
| `elkm1.speak_phrase` | `phrase_number` *(int)* | Commands Elk to speak a 3-digit vocabulary ID. | No |
| `elkm1.display_message` | `area`, `line1`, `line2`, `beep`, `timeout` | Writes custom ASCII text to physical keypads. | No |

---

## Automation Examples

### 1. Pre-Arming TTS Validation Check
Verify system readiness and announce open zones through smart speakers prior to arming:

```yaml
alias: "Security: Pre-Arm Validation"
trigger:
  - platform: state
    entity_id: input_boolean.arm_house_requested
    to: "on"
action:
  - action: elkm1.get_security_summary
    response_variable: elk_summary
  - if:
      - condition: template
        value_template: "{{ not elk_summary.is_ready_to_arm }}"
    then:
      - action: tts.speak
        target:
          entity_id: media_player.hallway_speaker
        data:
          message: >-
            Cannot arm system. The following {{ elk_summary.total_faulted }} 
            zones are open: {{ elk_summary.faulted_zone_names | join(', ') }}.
      - action: input_boolean.turn_off
        target:
          entity_id: input_boolean.arm_house_requested
    else:
      - action: elkm1.arm_away
        data:
          code: !secret elk_pin
```

### 2. Mirror Hardware Voice Announcements to Media Players
Capture voice events broadcasted by the panel's audio bus:

```yaml
alias: "Security: Mirror Elk Voice Announcements"
trigger:
  - platform: event
    event_type: elkm1_voice_announcement
action:
  - action: tts.speak
    target:
      entity_id: media_player.living_room_speaker
    data:
      message: "{{ trigger.event.data.message }}"
```

---

## CI & Testing

Automated testing runs through `pytest` and `pytest-asyncio`. Manifest dependencies are dynamically resolved during CI execution.

### GitHub Actions Workflow (`.github/workflows/test.yml`)

```yaml
name: Testing & Validation

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  pytest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest pytest-cov pytest-asyncio
          jq -r '.requirements[]' custom_components/elkm1/manifest.json | xargs pip install
          
      - name: Run Pytest with Coverage
        run: |
          pytest tests --cov=custom_components/elkm1 --cov-report=term-missing
```















Welcome to the ha_int_elkm1 wiki!

Copy info from Gemini to ensure we get as best of data read as possible.


If you are using Alarmo as the primary "brain" for your home security logic, adding these advanced Elk commands bridges a massive gap between Home Assistant's software ecosystem and your hardwired hardware.

Because Alarmo typically prefers to manage its own states, timers, and bypasses internally, the physical Elk-M1 panel can easily fall out of sync if it rejects a command or doesn't know why Alarmo triggered. Here is how these specific features directly supercharge Alarmo's usability:

1. Virtual Zone Triggering (zt) - The Game Changer
This is the single most valuable feature for Alarmo users. Alarmo is fantastic at grouping non-Elk entities into security zones. For example, if your UniFi cameras detect a person in the backyard, or a Home Assistant-native water sensor detects a leak, Alarmo will trigger its own internal alarm state.

However, Alarmo cannot natively fire the physical sirens wired to your Elk panel, nor can it alert the central station monitoring your Elk system. By implementing the zt command as a service, you can configure an Alarmo Action to trigger a "dummy" hardwired zone on the Elk panel. This instantly forces the Elk panel into a full hardware alarm, bridging your modern smart home sensors directly into your legacy central station dialer.

2. Force Arming (a9, a:) - Fixing the Sync Issue
Alarmo has an excellent built-in feature to force-arm the system and automatically bypass open sensors (like a cracked window).

The problem arises when Alarmo sends a standard "Arm" command to the Elk panel while a zone is open. The Elk panel will silently reject the command for safety reasons. Home Assistant thinks the house is armed, but the physical panel is disarmed. By exposing the Elk's native Force Arm commands, you can configure Alarmo to use elkm1.arm_away_force instead of the standard arming service, ensuring the Elk hardware perfectly mirrors Alarmo's bypass logic.

3. Alarm Memory (AM) - Preventing Silent Failures
If the Elk panel was previously triggered, it holds an "Alarm Memory" state that must be cleared via a keypad before it allows itself to be armed again. If you attempt to arm via Alarmo while the Elk has an active alarm memory, the command drops into a black hole.

By exposing the AM state to Home Assistant, you can build a condition into Alarmo (or a Node-RED flow) that checks this attribute. If true, the automation can automatically send a command to clear the memory before sending the arming command, ensuring a smooth, error-free arming process every time you leave the house.

4. Entry/Exit Timers (EE) - Unified Dashboard Experience
Alarmo runs its own entry and exit countdown timers. If you arm the system using Alarmo via a wall-mounted tablet, the dashboard countdown works perfectly. But if Joanie arms the system using the physical Elk keypad by the garage door, Alarmo doesn't know a countdown has started; it only knows the state changed after the timer expires.

By capturing the Elk's EE broadcasts, you can create a unified dashboard experience. Regardless of whether the system is armed via Home Assistant or a physical keypad, your UI can instantly intercept the timer event and display the exact seconds remaining.

To get started on Phase 1 and intercept these broadcasts, we need to look at how the underlying library is handling the incoming serial stream. Are you already using custom callback handlers in the integration to catch specific ASCII strings, or will we need to map the AM and EE protocol definitions into the elkm1_lib library itself first?