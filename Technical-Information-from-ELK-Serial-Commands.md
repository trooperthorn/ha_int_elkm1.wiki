### Areas (Partitions)
* The control supports up to 8 independent partitions (Areas)[cite: 1].
* Arming state, entry/exit delays, and alarm trip states are tracked per Area[cite: 1].
* Command execution (`disarm`, `arm_home`, `arm_away`, `arm_night`, `arm_vacation`, `trigger`) must be sent directly to the specific `Area` instance[cite: 1].

### Zones (1 to 208)
* Main board provides 16 on-board zones, expandable to 208 via hardwire expanders (`ELK-M1XIN`) or wireless receivers (`ELK-M1XRFTW`)[cite: 1].
* Zone Status Evaluation:
  * **Logical Status**: `0 = Normal`, `1 = Trouble`, `2 = Violated`, `3 = Bypassed`.
  * **Physical Status**: `0 = Unconfigured`, `1 = Open`, `2 = EOL Supervised Normal`, `3 = Shorted`[cite: 1].
* Zone Definitions:
  * `01 - 02`: Burglar Entry/Exit (Delay 1 / Delay 2)[cite: 1].
  * `03`: Burglar Perimeter Instant (Windows/Doors)[cite: 1].
  * `04 - 07`: Burglar Interior (Motion, Follower, Night, Night Delay)[cite: 1].
  * `09 - 10`: Fire Alarm / Fire Verified[cite: 1].
  * `17 - 25`: Environmental 24-Hour (Carbon Monoxide, Freeze, Water, Heat)[cite: 1].

### Keypads (1 to 16)
* LCD keypads (`ELK-M1KP`) contain internal temperature sensors[cite: 1].
* The integration reads temperature data by iterating over enrolled keypad elements rather than querying the main panel board[cite: 1].

---

## 2. Status & Boolean Evaluation Matrix

Because `elkm1_lib` delivers payload fields as diverse primitive types (integers, strings, booleans), strict sanitization is necessary:

| Raw Value Received | Safe Interpretation Helper | Resulting Entity State |
| :--- | :--- | :--- |
| `alarm_state = '0'` | `str(val) not in ("0", "False", "")` | `STATE_DISARMED` |
| `alarm_state = '1'` | `str(val) not in ("0", "False", "")` | `STATE_ALARM_TRIGGERED` |
| `armed_mode = "Armed Stay"` | `"stay" in mode or "home" in mode` | `STATE_ARMED_HOME` |
| `armed_mode = "Armed Night"`| `"night" in mode` | `STATE_ARMED_NIGHT` |
| `logical_status = 2` | `logical_val == 2 or physical_val in (1, 3)` | `ON` (Binary Sensor Open)[cite: 1] |
| `logical_status = 0` | `logical_val == 2 or physical_val in (1, 3)` | `OFF` (Binary Sensor Closed)[cite: 1] |

---

## 3. Integration Troubleshooting Matrix

| Symptom | Underlying Cause | Corrective Action |
| :--- | :--- | :--- |
| Control panel entity shows `Triggered` while physically disarmed. | Raw `alarm_state` evaluated as truthy non-empty string `'0'`. | Cast to string and verify `str(alarm_state) not in ("0", "False", "")`. |
| Disarming or arming via UI produces no socket activity. | Methods target `self.coordinator` which lacks dispatch routines. | Update methods to invoke `self.area.disarm(code)`, `self.area.arm_home(code)`, etc. |
| Group sensors fail with `AttributeError: 'ElkZoneGroupSensor' object has no attribute 'config_entry'`. | Missing explicit assignment in `__init__`. | Add `self.config_entry = config_entry` in `ElkZoneGroupSensor.__init__`. |
| `panel_temperature` returns `null` in attributes. | Main board lacks temperature sensor. | Expose keypad sensor temperature values via `_get_primary_temperature()`. |
| `elkm1.alarmo_auto_setup` service missing from developer tools. | Helper file not initialized during startup. | Add `await async_setup_alarmo_auto_config(hass)` inside `async_setup_entry` in `__init__.py`. |